# GitHermes QA Report

**Task:** t_b1c0bc70 — QA of Githermes plugin/repo
**Branch:** githermes/t_b1c0bc70-qa
**Status:** Complete — QA review done, refresh gap fixed and tested
**Test results:** 171 passed, 0 failed, 1 skipped (Windows shell runner)

## Scope

Reviewed `desktop/plugin.js` (4,654 lines), all 16 test files, `plugin.yaml`, `package.json`, and the bootstrap script. Focus area: refresh functions (polling, invalidation, indicators), as flagged in the task body.

## Overall

The plugin is well-engineered: comprehensive test coverage (171 tests), tiered polling, error classification with targeted recovery, single-flight mutations, query invalidation after writes, placeholder data during refetch, capped paginated walks, and hex transport for big payloads. Mostly fine, but the refresh layer had a gap that is now fixed.

---

## Change made (this session)

**Added auto-refresh to Inbox and All Issues sectioned views** (the main QA finding).

Seven queries that previously had no `refetchInterval` now poll on a cadence and refetch on window focus:

| Hook | Before | After |
|------|--------|-------|
| `useInboxSearch` (review, drafts, mine) | never polls | `refetchInterval: SLOW_POLL_MS (120s)`, `refetchOnWindowFocus: true` |
| `useTeamReviewRequestedPrs` | never polls | `refetchInterval: SLOW_POLL_MS`, `refetchOnWindowFocus: true` |
| `useCreatedIssues` | never polls | `refetchInterval: SLOW_POLL_MS`, `refetchOnWindowFocus: true` |
| `useRecentIssues` | never polls | `refetchInterval: SLOW_POLL_MS`, `refetchOnWindowFocus: true` |
| `useMentionedIssues` | never polls | `refetchInterval: SLOW_POLL_MS`, `refetchOnWindowFocus: true` |
| `useAssignedIssues` | never polls | `refetchInterval: SLOW_POLL_MS`, `refetchOnWindowFocus: true` |
| `useAssignedPrs` | never polls | `refetchInterval: MEDIUM_POLL_MS (30s)`, `refetchOnWindowFocus: true` |

SLOW_POLL_MS (120s) is used for the six GraphQL-backed inbox/All-Issues sections (one GraphQL search every ~20s on average across six sections). MEDIUM_POLL_MS (30s) is used for `useAssignedPrs`, which uses the lighter `gh search` and matches the cadence of the PR/Issue list tabs.

**Tests added:**
- New test "Inbox and All Issues sections auto-refresh (no stale views)" in `test/plugin_architecture.test.js` — pins 6× `refetchInterval: SLOW_POLL_MS`, 1× `refetchInterval: MEDIUM_POLL_MS`, 7× `refetchOnWindowFocus: true`.
- Updated existing "Issue #34" test: `refetchOnWindowFocus: true` count 8 → 15.

**Files changed:** `desktop/plugin.js` (+15 lines), `test/plugin_architecture.test.js` (+11 lines, −1)

---

## Findings

### 1. Inbox and All Issues views have NO auto-refresh (refresh gap — FIXED)

`refetchInterval` was missing on every sectioned-view query. All seven now poll and refetch on window focus (see "Change made" above).

**Before:** A user could leave the Inbox or All Issues tab open and never see new review requests, assigned PRs, or new issues until they remounted the pane or manually refreshed. The PR and Issue list tabs poll every 30s; the sectioned views never polled at all.

**After:** All sectioned views auto-refresh. GraphQL-backed sections at SLOW_POLL_MS (120s); `gh search`-based `useAssignedPrs` at MEDIUM_POLL_MS (30s).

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

171 tests pass across 16 test files, covering:
- All issue-specific regressions (#10, #12, #13, #22–#34, #54–#64, #109)
- Pure functions (`classifyGhError`, `ciState`, `reviewState`, `summarizeChecks`, `parseRemote`, `extractPrRef`, `resolveTranscriptPr`, `prStateKey`, `canApprove`, `issueAction`, `approvePlan`, `issuePlan`, `matchesListQuery`, `parseListQuery`, `labelTextColor`, `mdBlocks`, `parsePatch`, `groupInlineThreads`, `assembleTimeline`, `mergeRepoOptions`, `sq`, `parseBehindCount`, `parseCatalogPin`, `resolvePinBehind`, `commentBodyOk`, `loginOf`, `projectPaginatedItems`, `projectInlineComments`, `projectIssueComments`, `numericListQuery`, `isLookupMiss`, `isLongBody`, `lookupMatchesState`, `commentToChatText`, `livePollInterval`, `readChunksConcurrently`, `hexToUtf8`, `shBig`, `deriveChunkOffsets`, `listKeyAction`, `buildAssignPlan`, `listAssignableBots`, `assignHostReady`, `updateBotAssignment`, `assignToBot`, `formatAskHermesPrompt`)
- Shell session handling (`bashProbeCommand`, `pickSessionId`, `sessionShellParams`, `sessionModeForError`)
- Pane restore behavior
- Plugin architecture (source-slice markup pinned by test)
- All-issues state filtering and search commands
- Auto-refresh behavior for Inbox and All Issues sections (new test)

No remaining gaps in refresh/polling test coverage for finding #1.

---

## Recommendation

The plugin is solid. Finding #1 (missing auto-refresh on Inbox/All Issues) is fixed and tested. Remaining findings (#2–4) are refresh-UX refinements:

- **PollingIndicator only tracks `reposQ`** — the "Updated X ago" indicator reflects repo-list freshness, not the active tab's data. Consider wiring it to the active query.
- **Refresh button invalidates ALL githermes queries** — `queryClient.invalidateQueries({ queryKey: [ID] })` forces every query to refetch. A targeted invalidation would be more efficient.
- **`PollingIndicator.lastUpdated` starts at mount time** — shows "Updated just now" before any data loads. Initialize to `null` and show timestamp only after first successful fetch.

Minor observations (no action needed): `useEffect` with no deps in `useGitHubShellState` (self-limiting), `resolveTranscriptPr` treats failed lookups as still-open (deliberate), `ghApiBigPaginated` capped at 5 pages (conscious trade-off), `session.history` RPC failures silently swallowed.

All changes are local-only. No push, PR, or merge has been made — those require your explicit approval.
