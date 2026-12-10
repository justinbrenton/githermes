# GitHermes QA Report

**Task:** t_b1c0bc70 - QA and remediation of Githermes plugin/repo
**Branch:** githermes/t_b1c0bc70-qa
**Status:** Remediation complete; independent review findings addressed
**Verification:** `npm test` - 177 passed, 0 failed, 1 skipped; `node --check desktop/plugin.js` - OK

## Scope

Reviewed `desktop/plugin.js`, the test suite, `plugin.yaml`, `package.json`, and the bootstrap script. Base is `main` at `757db3d`; branch HEAD is `90aeb83`, with the remediation in the working tree.

## Overall

The plugin has broad test coverage (177 passing tests out of 178; 1 skipped), tiered polling, error classification with targeted recovery, single-flight mutations, query invalidation after writes, placeholder data during refetch, capped paginated walks, and gzip-compressed hex transport for big payloads. The refresh layer had a gap, now fixed and gated on pane activity.

---

## Change made (this session)

**Added auto-refresh to Inbox and All Issues sectioned views** (the main QA finding).

Section hooks that previously had no `refetchInterval` now poll while their surface is active and refetch on focus only while active:

| Hook | Before | After |
|------|--------|-------|
| `useInboxSearch` (review, drafts, mine) | never polls | `refetchInterval: pollWhileActive(active, SLOW_POLL_MS)`, `refetchOnWindowFocus: active` |
| `useTeamReviewRequestedPrs` | never polls | `refetchInterval: pollWhileActive(active, SLOW_POLL_MS)`, `refetchOnWindowFocus: active` |
| `useCreatedIssues` | never polls | `refetchInterval: pollWhileActive(active, SLOW_POLL_MS)`, `refetchOnWindowFocus: active` |
| `useRecentIssues` | never polls | `refetchInterval: pollWhileActive(active, SLOW_POLL_MS)`, `refetchOnWindowFocus: active` |
| `useMentionedIssues` | never polls | `refetchInterval: pollWhileActive(active, SLOW_POLL_MS)`, `refetchOnWindowFocus: active` |
| `useAssignedIssues` | never polls | `refetchInterval: pollWhileActive(active, SLOW_POLL_MS)`, `refetchOnWindowFocus: active` |

SLOW_POLL_MS (120s) applies to these sections. The team section also fans out one search per team, so the call volume is higher than one per section. `useAssignedPrs` has no call site and was left without polling.

**Tests added/updated:**
- `test/plugin_architecture.test.js` covers `pollWhileActive`, pane-activity wiring for Inbox and All Issues, and rejection instead of an empty-array fallback on poll failure.
- `test/issue_state_filter.test.js` accepts the new `(state, active)` hook signatures.

**Files changed:** `desktop/plugin.js`, `test/plugin_architecture.test.js`, `test/issue_state_filter.test.js`, `QA_REPORT.md`.

---

## Findings

### 1. Inbox and All Issues views have NO auto-refresh (refresh gap — FIXED)

`refetchInterval` was missing on every sectioned-view query. The section hooks now poll while active and refetch on focus only while active (see "Change made" above).

**Before:** A user could leave the Inbox or All Issues tab open and never see new review requests or issues until they remounted the pane or manually refreshed. The PR and Issue list tabs poll every 30s; the sectioned views never polled at all.

**After:** Sectioned views auto-refresh at SLOW_POLL_MS (120s) while the pane is visible, and polling pauses when the pane is hidden.

### 2. PollingIndicator only tracks reposQ

The "Updated X ago" / "Updating..." indicator in the pane header (line 4417) is wired to `reposQ` only. It reflects repo-list freshness, not the active tab's PR/issue/inbox data. When the user clicks Refresh, the indicator may show "Updated just now" based on a stale repo query while the actual data is still fetching.

**Impact:** The refresh indicator is misleading — it doesn't track the data the user is actually viewing.

**Fix:** Either wire `PollingIndicator` to the active tab's query, or show a composite indicator that reflects any in-flight query.

### 3. Refresh button invalidates ALL githermes queries

Both the pane header (line 4418) and full page (line 4489) call `queryClient.invalidateQueries({ queryKey: [ID] })`, which invalidates every githermes query — plugin update check, session git, all lists, all details. This is a sledgehammer: clicking Refresh triggers a full refetch of everything, even queries that are still fresh.

**Impact:** Excessive `gh` calls on every manual refresh, including the plugin update check (which hits GitHub's compare API) and session git polling.

**Fix:** Invalidate only the queries relevant to the current view, or use a more targeted key prefix.

### 4. PollingIndicator `lastUpdated` starts at mount time

`lastUpdated` is initialized to `Date.now()` (line 4376). Before any data has loaded, the pane shows "Updated just now" even though nothing has been fetched. The effect only updates the timestamp when `!q.isFetching && q.data`, so a failed initial fetch leaves the timestamp at mount time.

**Impact:** False freshness signal on first load or after a failed fetch.

**Fix:** Initialize `lastUpdated` to `null` and only show a timestamp after the first successful data load.

### 5. `useEffect` with no dependency array in `useGitHubShellState`

Line 4302–4306: a `useEffect` with no deps array runs after every render until `pluginCtx` and `repoOrder` are set. It self-limits via early returns, but during mount it can run multiple times.

**Impact:** Minor — extra renders during initial mount. No functional bug.

### 6. `resolveTranscriptPr` treats failed lookups as still-open

Line 294: when `fetchPr` fails (`.catch(() => null)` returns null), the unresolved transcript ref is kept as OPEN with the comment "a failed lookup is not a merge." This is deliberate but can surface stale links to PRs that no longer exist or are closed.

**Impact:** Minor — potentially dead links in the session banner. Documented as intentional.

### 7. `ghApiBigPaginated` capped at 5 pages

Line 935: `PAGINATED_PAGE_CAP = 5` limits comment walks to ~500 items (5 pages × per_page=100). Large PR threads beyond that are truncated. Documented as intentional to avoid degrading every poll on giant threads.

**Impact:** None by design — a conscious trade-off.

---

## Test Coverage

177 tests pass across 16 test files (178 total; 1 skipped), covering:
- All issue-specific regressions (#10, #12, #13, #22–#34, #54–#64, #109)
- Pure functions (`classifyGhError`, `ciState`, `reviewState`, `summarizeChecks`, `parseRemote`, `extractPrRef`, `resolveTranscriptPr`, `prStateKey`, `canApprove`, `issueAction`, `approvePlan`, `issuePlan`, `matchesListQuery`, `parseListQuery`, `labelTextColor`, `mdBlocks`, `parsePatch`, `groupInlineThreads`, `assembleTimeline`, `mergeRepoOptions`, `sq`, `parseBehindCount`, `parseCatalogPin`, `resolvePinBehind`, `commentBodyOk`, `loginOf`, `projectPaginatedItems`, `projectInlineComments`, `projectIssueComments`, `numericListQuery`, `isLookupMiss`, `isLongBody`, `lookupMatchesState`, `commentToChatText`, `livePollInterval`, `readChunksConcurrently`, `hexToUtf8`, `shBig`, `deriveChunkOffsets`, `listKeyAction`, `buildAssignPlan`, `listAssignableBots`, `assignHostReady`, `updateBotAssignment`, `assignToBot`, `formatAskHermesPrompt`)
- Shell session handling (`bashProbeCommand`, `pickSessionId`, `sessionShellParams`, `sessionModeForError`)
- Pane restore behavior
- Plugin architecture (source-slice markup pinned by test)
- All-issues state filtering and search commands
- Auto-refresh behavior for Inbox and All Issues sections, including pane-activity gating and partial team-search failure

Polling coverage asserts per-hook active wiring, the pause helper, and team partial-failure handling.

---

## Recommendation

The plugin is solid. Finding #1 (missing auto-refresh on Inbox/All Issues) is fixed and tested. Remaining findings (#2–4) are refresh-UX refinements:

- **PollingIndicator only tracks `reposQ`** — the "Updated X ago" indicator reflects repo-list freshness, not the active tab's data. Consider wiring it to the active query.
- **Refresh button invalidates ALL githermes queries** — `queryClient.invalidateQueries({ queryKey: [ID] })` forces every query to refetch. A targeted invalidation would be more efficient.
- **`PollingIndicator.lastUpdated` starts at mount time** — shows "Updated just now" before any data loads. Initialize to `null` and show timestamp only after first successful fetch.

Minor observations (no action needed): `useEffect` with no deps in `useGitHubShellState` (self-limiting), `resolveTranscriptPr` treats failed lookups as still-open (deliberate), `ghApiBigPaginated` capped at 5 pages (conscious trade-off), `session.history` RPC failures silently swallowed.

All changes are local-only. No push, PR, or merge has been made — those require your explicit approval.

---

## Remediation addendum

The line references in the earlier Findings section are historical and may be stale. The independent QA pass found these additional issues, now fixed:

1. **Polling kept running while the pane was hidden (Important).** `InboxView` and `AllIssuesView` now receive `active`, and every section poller uses `pollWhileActive(active, interval)` plus `refetchOnWindowFocus: active`. The full-page view keeps the active default.
2. **Failed polls were replaced with empty data (Important).** Inbox and All Issues query functions now reject on failure, preserving cached rows. Sections render a failure line. The team lookup still treats a missing `read:org` scope as an intentional empty result, but transient failures reject.
3. **The polling-cost comment was inaccurate (Minor).** It now names the team fan-out.
4. **Tests covered counts, not behavior (Minor, test-only).** Added `pollWhileActive` unit cases, pane-activity wiring assertions, and error-propagation assertions.

Current verification: `npm test` - 178 tests, 177 passed, 0 failed, 1 skipped; `node --check desktop/plugin.js` - OK; `git diff --check` - clean apart from line-ending notices.
