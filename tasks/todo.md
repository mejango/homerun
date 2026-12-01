# SDK 6.10.2: leaner polling from the SDK (2026-11-17)

Rule: the SDK owns send, sign and poll logic; Homerun owns UI. Bump `@bananapus/nana-sdk-core` 6.3.1 to 6.10.2 and adapt, without casts and without a retry stacked on the SDK's own 429 retry.

- [x] Install 6.10.2 with Node 26 and npm 12 so the lockfile is real.
- [x] Read the SDK changelog 6.3.1 to 6.10.2; adapt every breaking or behavior change that touches Homerun.
- [x] Remove any Homerun retry that stacks on the SDK's single 429 retry for indexer queries.
- [x] Prefer the SDK's version of anything Homerun copies locally when the swap is small and safe; list the rest.
- [x] `npm run check` exits 0; browser suites on ports 3200-3210; budgets raised only by the measured amount.

## Plan refinement

- **Objective:** Homerun runs on SDK 6.10.2 and so gets its leaner polling (held write read once a poll, one Safe service read a look, hidden tabs quiet, a rate-limited indexer query retried once and no sooner than Retry-After), with no user flow redesigned. Success is the full gate and the browser suites green on the new version.
- **System fit:** The SDK owns the indexer request loop, the held-write follower and Safe service reads; Homerun's `Providers.tsx` query defaults, the Bendystraw relay route and its components consume them. Contracts, deploy scripts and the static prototype are unaffected.
- **Reuse and simplicity:** Reuse the SDK's retry and follower as shipped; delete Homerun retries or local copies they make redundant instead of adding adapters. No new abstraction is planned.
- **Evidence and unknowns:** The SDK changelog and installed dist at 6.10.2 are the authority, plus Homerun source at origin/main e49a734. Unknown until installed: which type or behavior changes reach Homerun, and how far route bundles move. Live request counts are not measured.
- **Verification:** `npm run check` (lint, wallet:check, check:indexer, node tests, vitest, build, budgets, contract tests) until it exits 0, then `npm run test:suites` against a local build. Tests that drove a held-write view by faking `setInterval` are moved to a focus event, since the follower now uses `setTimeout`.
- **Resource budget:** One worktree, one install, one pass over compile and test failures; stop and report instead of forcing it if a flow needs a redesign rather than an adaptation.

## Review

- The bump compiles and passes as is: no type error, no test change needed. Homerun follows held writes only through the SDK's `useHeldWrite` and `useReviewedRun`, and no test fakes `setInterval` to drive one (the one `setInterval` fake drives Homerun's own Center payment follow).
- No Homerun retry stacks on the SDK's 429 retry: the relay asks the indexer once (`retryDelaysMs: []`) and the query default (`retryRead`) never retries a 429. A rate-limited read now costs 2 upstream requests (was 3).
- One adaptation: the relay dropped the indexer's `Retry-After`, so the browser's one retry would come after about a second whatever the indexer asked. The relay now passes it on (`retryAfterOf`), failing-first test in `test/bendystraw-proxy.test.ts`.
- Local copy left in place: `prepareProjectPayQuote` (src/lib/project-pay-quote.ts) ranks routes by protected minimum, then reserved count; the SDK's `prepareBestUserPay` (6.8.0) ranks by previewed beneficiary count first and can run each route. Swapping changes which route a payer gets, so it is its own change.
- Budgets unchanged; every route stays under its existing limit.
- Browser suites, run by hand on 3200 (dev: browser 28 of 28, create 48 of 48, a11y 68 states, shop), 3202 and 3203 (intent), 3204 (Center build: center, startup): all pass.
- Not verified: live request counts against the real indexer and Safe service; a held Safe proposal's slow pace and the hidden-tab pause in a real browser (SDK tests own them).

# One caret for every dropdown (2026-11-16)

Rule: every native dropdown `<select>` in the app shows one inset caret, never the browser arrow flush against the edge. One global rule owns it; no call site opts in or out.

Found at origin/main 85a583a: `src/components/select-controls.css` already draws the caret, but only under seven page wrapper classes and `dialog.modal-dialog`, so a select outside those wrappers shows the browser arrow, and a more specific sheet can undo its padding. `select-caret` (TransactionReviewDialog) is defined nowhere. `demo-project-shop.css` carries a second copy of the caret.

- [x] Make the rule global (`select:not([multiple]):not([size])`), unlayered and `!important`, tuned only through `--select-padding-right` and `--select-chevron-inset`.
- [x] Delete the second copy in `demo-project-shop.css` and the dead `select-caret` class.
- [x] Source gate: the rule exists, is imported by `globals.css`, and no sheet or component under `src` or `web` sets `appearance` on a select or uses an important padding or background utility on one.
- [x] Render create, project, account, home and the review dialog at 1280 and 390 wide; look at the screenshots.
- [x] `npm run check`.

## Plan refinement

- **Objective:** No dropdown in Homerun shows the browser default arrow; the caret sits about 12px from the right edge, vertically centred, and text never runs under it. Native selects stay native. Success is seen in screenshots at desktop and 390px and held by a source test.
- **System fit:** `globals.css` (root layout) imports `select-controls.css`, so the rule reaches every Next route and every dialog; Tailwind utilities sit in a layer and lose to it; the static prototype under `web/` loads its own sheets, which already draw their own carets, and is not changed. No wallet, read or submit path is touched.
- **Reuse and simplicity:** Reuse the existing sheet, its SVG and its two custom properties (already used by the two inline selects); widen its selector instead of adding a class to 26 call sites; delete the duplicate caret and the dead class.
- **Evidence and unknowns:** Source read at 85a583a; the only Content-Security-Policy headers are `frame-ancestors` (next.config.ts), so a `data:` background image is allowed. Selects behind a connected wallet or a live project cannot all be opened locally; the global selector covers them by construction, and the rendered check covers the reachable ones.
- **Verification:** A vitest source gate (failing first against the scoped selector), a Playwright pass over the reachable pages that reads each select's computed appearance, padding and caret position plus screenshots, then `npm run check` until it exits 0.
- **Resource budget:** One sheet, one test, one render script in the scratchpad; replan only if a select on a dark surface or an overlay select renders wrong with the shared caret.

## Review

- At origin/main the reachable selects already had the caret (same computed values before and after); the change closes the wrapper-scoped gap and makes the rule impossible to undo from another sheet.
- Rendered at 1280 and 390: home, create (approval policy; the network select through a markup probe), the demo project (chain, currency, shop editor dialog), projects, account, plus a probe of bare, utility-classed, disabled, dialog and contract-panel selects with a long option. Caret 12px in, centred, text cut before it.
- `npm run check` exits 0: vitest 2990 of 2990, build, budgets, 88 contract tests.
- Not rendered: selects behind a connected wallet or a live project, and the review dialog's "Pay on" select (covered by the probe and the global selector). In forced-colors mode a background image is not drawn, so a dropdown there shows no caret.

# Lean network: fewer repeated reads (2026-11-16)

Rule: a page loads what it needs once, then refreshes about every 30 seconds or on a user action. Faster polling only in a short bounded window after a sent transaction. No read that protects money or correctness changes.

Audit, by requests per minute per open tab (origin/main):

1. A rate-limited indexer read: up to 18 upstream requests for one read (relay retries 3, browser SDK retries the relay 3, React Query retries once), and the relay hides the 429 as a 502.
2. Pay quote (ProjectPayment): every 15 s while an amount is entered.
3. Sticky holder state (StickyHolder): every 20 s.
4. Activity (ProjectActivity): one indexer read on every return to the tab, however fresh.
5. Already within the rule, left alone: payer addresses 30 s, bridge movements 60 s, account lists 60 s, Center payment follow (2 s, 30 tries, paused hidden, after a send), Safe execution wait (5 s for 60 s after a send), INCOME launch proof recheck (10 s on failure, a proof read), refreshIndexedProject (three passes after a confirmed transaction).

- [x] Relay: no server-side retry (the browser already retries the relay), and an indexer 429 is answered as 429 after one request; server reads never retry a 429.
- [x] Query default: one retry, none for a 429; drop the explicit `retry: 1` copies so the default owns it.
- [x] Pay quote and Sticky state poll every 30 s and refresh on return to the tab; one shared owner for the cadence, gated by a source test.
- [x] Activity refreshes on return only when its answer is older than 30 s.
- [x] `npm run check`.

## Plan refinement

- **Objective:** Fewer RPC and indexer requests per open Homerun tab without changing what any pre-wallet check, authority read or proof read asks. Success is the audit items above done with a failing-first test each and the full gate green.
- **System fit:** Reads are owned by React Query defaults in `Providers.tsx`, the Bendystraw relay route and each component's `useQuery`; the SDK (6.3.1, not bumped) owns the indexer and RPC request loops. Submit paths re-read on their own (`prepareProjectPayQuote`, `verify`) and are untouched.
- **Reuse and simplicity:** Reuse the SDK's `isRateLimited` and `requestBendystraw`'s `retryDelaysMs`, and React Query's `refetchInterval` and `refetchOnWindowFocus`. One new small module holds the cadence and the retry rule; redundant `retry: 1` options are deleted.
- **Evidence and unknowns:** Read from source at origin/main 87bcc7b and the installed SDK dist. The browser SDK still retries a 429 from the relay twice, which only an SDK change removes; live request counts are not measured.
- **Verification:** vitest cases for the relay (one upstream request, 429 passed through), the retry rule, the poll cadence gate, and the activity return refresh; then `npm run check` until it exits 0.
- **Resource budget:** One worktree, one pass over the listed files, no browser suites unless the gate runs them; replan if a consumer of a slowed query turns out to gate a write on its freshness.

## Review

- `npm run check` (Node 26.13.0) exits 0: lint, wallet:check, check:indexer, node tests, vitest 2988 of 2988, build, route budgets, 88 contract tests. The first build stopped once on Next's own security-upgrade notice for 16.4.2 and passed on rerun with no change.
- wallet-boundaries.json: the FundOperatorActions Web Locks site moved up one line with the deleted option.
- Still open in the SDK: the browser request loop asks the relay again twice on a 429 (250 ms, 750 ms), so a rate-limited read costs 3 upstream requests where it cost up to 18.

# SDK core 6.3.0: the SDK keeps lost-lock outcomes, shared lines (2026-11-11)

Brief: scratchpad sm/adopt-630-brief.md; API and deletion map: scratchpad pr298-final-body.md.

- [x] Pin @bananapus/nana-sdk-core 6.3.0 (Node 26, npm 12).
- [x] Admin listing: `listLater` and its fresh lock become `keepOutcome([lock], note, note)` (listing is idempotent, so `later` applies it whatever another tab did).
- [x] Relayr launch: the `lapsed` keep becomes `payRelayrReviewed`'s `onUnsent` with `attemptScoped`; it matches the attempt (salt, bundle, payment count, `payment-signing`) and merges into the latest record (closes Codex pass 1's Medium). A proven revert is chain evidence, saved unfenced.
- [x] Shared lines: `REVIEW_STOPPED_LINE` from the SDK; SDK fixed-line errors (`LOCK_LOST_LINE`, `CONFIRMATION_QUEUED_LINE`) shown through `errorLine`.
- [x] Fixture excludes `:settled-by` and `:outcome-by`.
- [x] Regressions through the SDK path with `lapsingLocksForTests`; each fails with its fix undone.
- [x] Gates, Codex until MERGE (pass 3: MERGE).

## Plan refinement

- **Objective:** No client-side keep or reconcile code: the SDK keeps a wallet outcome past a lapsed lock, and Homerun only says how to write its own record.
- **System fit:** The SDK owns retaking locks and when to retry; Homerun's `onUnsent` and note stay plain fenced writes. The `relayrPay` test mock models `payRelayrReviewed`'s unsent rule once, with the real `keepOutcome`.
- **Reuse and simplicity:** `keepOutcome`, `attemptScoped`, `errorLine` and the SDK lines; no local constants for SDK wording.
- **Evidence and unknowns:** 6.3.0 .d.ts and dist in node_modules.
- **Verification:** lapsing-lock regressions (admin listing past another tab's routine lock; Relayr refusal with nobody, an unrelated other-tab save, and a cleared launch); full `npm run check`, browser suites in CI.
- **Resource budget:** One worktree; stop and report if an SDK behavior blocks a gate.

## Review

- Gates (Node 26): lint, wallet:check, check:indexer, test, tsc, build, budget, test:contracts pass; test:live 2978 of 2979 (the SDK bug below). Budget for 6.3.0: /create/recover 407 to 410 (408.7), /op:11 523 to 525 (523.9), startup idle /create 442 to 445 (443.1 in CI).
- Codex pass 2 (Medium, one lease lapse): closePlan's new fence sat after the settlements retired, so a lapse left a plan whose recovery reads `retired: 'settled'` as unfinished. Fixed: check before retiring, and the clear goes through `keepOutcome` (later only while the saved plan is unchanged). Regression with `lapsingLocksForTests`, failing on the previous code.
- SDK 6.3.0 bug, reported, not worked around: `useReviewedRun.js` follow filter (dist ~640-653) returns false for an intent call whose earlier success is unacknowledged with the hold clear, before the exact-call match. A remounted form with a recovery namespace gets neither `held` nor `sendAgainAction` and every later send is refused ("This went through while you were away."). `reviewed-action-gates.test.tsx` "a payment that went through while the user was away..." fails on it; it passes without the namespace.

# SDK core 6.2.0 adoption: run wrapper, lock fencing, shared confirming line (2026-11-10)

Brief: scratchpad sm/ADOPTION_BRIEF.md; SDK #295 (fencing) and #296 (run wrapper) bodies; fencing map's homerun section. Read against the released 6.2.0 types in node_modules.

- [x] Pin @bananapus/nana-sdk-core 6.2.0 (Node 26, npm 12). Homerun uses core's review/react, not nana-sdk-react.
- [x] Wrapper: `txPhaseOf` maps `stopped` (shown as idle today); `clear()` calls `runner.dismiss()`; `onDismissedSettled` refreshes reads; `busy` from `runner.busy`; `TxSendOptions.locks` reaches the run.
- [x] inFlight gap: `send` encodes its calls before taking the flag, and frees it in `finally` on every path. Failing-first test.
- [x] Fence the 7 journal saves (await the lock right before each write): project-admin note/prune, shop persist, launch persist (bound journal: FundDeploy writes it unlocked), FUND ruleset intent, INCOME global draft, Sticky created.
- [x] `locks` through `relayrPay`, `prepareForwardedTx`, and `withForwarderAuthorizationLock`'s `execute(assertAvailable, locks)`; every locked `tx.send` passes its lock.
- [x] Stale comment in test/runtime/write-recovery-fixture.ts:6.
- [x] Confirming line: TX_STATUS_LINES.pending is the SDK's HELD_CONFIRMING_LINE.
- [x] Gates: `npm run check`, typecheck, browser suites; draft PR.

## Plan refinement

- **Objective:** Homerun runs on SDK 6.2.0: a stop after a sent step shows its outcome, a thrown encode never wedges the send, every journal write under a browser lock refuses once the lock is lost, and the confirming line matches the SDK's.
- **System fit:** The SDK owns run status, dismissal and the wallet/signature fences (`locks`); Homerun owns its journals, so each locked save checks its own handle right before writing. Post-wallet evidence writes (hashes, receipts, polled records) stay unfenced as in the SDK.
- **Reuse and simplicity:** `assertHeld`/`assertLocksHeld` from core, no local lock code; the wrapper drops its own reset for `runner.dismiss()`; the confirming line is the SDK's constant.
- **Evidence and unknowns:** Released 6.2.0 .d.ts in node_modules; the fencing map's line numbers checked against origin/main bd3ff4c.
- **Verification:** Failing-first tests for `stopped`, the inFlight throw, and a lost lock refusing each fenced save; full `npm run check` plus typecheck and browser suites.
- **Resource budget:** One worktree, tsc to find call sites of each signature change; replan if a save has no lock handle in reach.


## Review

- Gates (Node 26): lint, wallet:check, check:indexer, test, build, budget, test:contracts all pass. test:live passes. `safe-hold.test.ts` "shows a proven success only once the hold settles it" first failed because test/runtime/write-recovery-fixture.ts counted 6.2.0's `:settled-by` settlement history as an active write (Codex pass 1); the fixture now excludes it. An earlier note blamed the SDK's `safe` flag at useReviewedRun.js:305; that was wrong.
- Lapses after the wallet returned: a Relayr launch refusal whose save lost the launch lock is kept and applied under a fresh lock only if the saved record is still the sending attempt; an adopted Safe proposal whose account note lost the project lock is listed under a fresh lock. Fences on chain-proven saves (shop confirm, Sticky created, ruleset submission, launch statuses) re-derive from chain after reload, covered by the existing recovery tests.
- Budget: SDK 6.2.0 raised /create/recover 405 to 407, /create/success 262 to 264, /op:11 520 to 523 (recorded in check-client-budgets.mjs). Startup idle: /create 439 to 442 (440.2 measured; recorded in test/startup-downloads.mjs).
- SDK 6.3.0 will keep lost-lock outcomes itself (coordinator, approved by jango): the Relayr launch keep (`lapsed` in runRelayrLaunch) and the admin `listLater` re-note are interim and are deleted in the 6.3.0 follow-up. Codex pass 1 (Medium): the `lapsed` keep compares the full saved record, so a late 4001 is dropped when another tab saved an unrelated status; 6.3.0 matches on attempt identity and merges into the latest record, so it is left for that follow-up.

# State machines wave 3: adopt the SDK owners, delete local copies (2026-11-09)

Brief: scratchpad sm/BRIEF3.md; SDK signatures and settled differences: sm/sdk.md rounds 1 and 2. Builds against the packed SDK tarball; no package.json or lockfile change until publish.

- [x] homerun-4: TxPhase from runner.status; the held step is `held` (was `submitted`); a confirming Safe execution reads `pending` (SDK `receipt`).
- [x] homerun-12: TxProgress on useStartOnce.
- [x] The inline pending lines in confirm-dialog statuses read TX_STATUS_LINES.pending.
- [x] homerun-5: useSavedAttempt `clear` / `completion` replaces the hand-written gates.
- [x] homerun-7: the Relayr launch journal on RelayrLaunchJournal, its phase groups and advanceRelayrLaunch.
- [x] Review dialog queue on createReviewQueue; FeeBuybackNotice on useFeeBuybackReview; useMobileWallet from the SDK.
- [x] Signa isSettledPayment / isFollowedPayment: switch written, then pinned core 6.1.0 and Signa 0.5.0 once published (lockfile integrity matches the registry).
- [x] Re-evaluate homerun-6, 8, 14 to 17, 19, 24, 26 against the SDK owners.
- [x] Gates against the tarball, draft PR on main (#75 merged).

## Plan refinement

- **Objective:** Homerun runs on the SDK's shared machines with its local copies deleted; no behavior change beyond sdk.md's settled differences.
- **System fit:** The SDK owns run status, start-once, saved-attempt clearing, the review queue, the fee review and the launch journal; Homerun keeps labels, rendering and its session shape. Signa owns passkey payment statuses.
- **Reuse and simplicity:** Every item is a deletion onto an SDK export; no local wrapper unless it adapts Homerun's display vocabulary. Any SDK gap is reported, not worked around.
- **Evidence and unknowns:** SDK source at .worktrees/sm-sdk (PR #293) and the packed tarball in node_modules; existing suites prove behavior is kept. Signa 0.5.0 is unpublished, so its switch cannot typecheck here until the bump.
- **Verification:** Existing UI and node suites, plus tests for the settled differences; full gate set against the tarball, with webpack cache moved aside.
- **Resource budget:** One item per commit, tsc to find each rename site; replan if an SDK export does not fit Homerun's use.

## Review

- Done: homerun-4, 5, 7, 12 (start-once), the review queue, fee review, mobile wallet, Signa predicates, and the shared pending line in the FUND launch and holder dialogs.
- Kept variants: the bridge pending line names the destination chain; the Center payment table separates Signa's `pending` from `confirming`; FundAssetWithdrawals and ProjectPayerAddresses say what is being verified.
- Skipped: homerun-6, 8, 14 to 17, 19, 24, 26 have no SDK owner beyond what this wave adopted, so each would be a bug-free money-path rewrite. homerun-12's single phase prop gives no deletion.
- SDK gaps: `useStartOnce` returns nothing, so "Review again" cannot tell its own start; `useSavedAttempt.clear` has no mode where a revert and an authenticated success both clear (FundDeploy setup, ProjectPayerAddresses).

# State machines wave 1: reset on reopen, passkey polling, explicit unions (2026-11-09)

Discovery: scratchpad sm/homerun.md (36 machines). Brief: scratchpad sm/BRIEF.md.

- [x] homerun-1 FIX: opening the pay card resets a confirmed payment (test: pays, closes with Done, and pays again).
- [x] homerun-2 FIX: Review move resets a settled earlier move and its verification.
- [x] homerun-3 FIX: a successful poll clears the poll failure; a stopped poll says so and Check payment status restarts it; one local settled-status rule until Signa exports one.
- [x] DERIVE/UNION items where behavior-preserving and worth it; others named with reasons in the PR.
- [x] SDK requests (homerun-4, 5, 7, 20, 21, 22) and Signa predicates written up in the report.
- [x] Gates: lint, wallet:check, check:indexer, node tests, vitest, build, budget, tsc; browser suites on a fresh port.

## Plan refinement

- **Objective:** A payer can pay or move again after a confirmed one without reloading; the passkey card never shows a stale poll failure next to a confirmed payment; implicit state named with the SDK vocabulary where cheap.
- **System fit:** The SDK runner (useReviewedRun via useReviewedAction) owns the tx phase; components own when a dialog opens. Opening resets a settled tx, as FundOperatorActions.openReview and jbm PayPanel do. Signa owns payment statuses; Homerun only reads them.
- **Reuse and simplicity:** Reuse tx.reset and the existing openReview rule; no new hook for two call sites. One local settled-status helper in center-payment.ts replaces four inline lists until Signa exports isSettledPayment.
- **Evidence and unknowns:** Bugs read from origin/main eaa0102; each fix lands with a test that fails first. Signa 0.4.0 bundles isSettledPayment but does not export it.
- **Verification:** New vitest regressions per fix, full `npm run check` parts one at a time on Node 26.12 + npm 12, browser suites on a fresh port.
- **Resource budget:** One worktree with CoW node_modules; refactors only where tests cover them; replan if a refactor needs user-visible changes.

## Review

- Fixes with failing-first tests: homerun-1 (pay again), homerun-2 (move again), homerun-3 (poll failure cleared, stopped check shown), homerun-25 (reached steps survive reload).
- Refactors: settledPayment one home; useOnConfirmed replaces ten receipt-once effects (bridge verify and StickyHolder keep theirs).
- Not done, with reasons in the PR: homerun-6, 8, 10, 11, 12, 14 to 17, 19, 24, 26. SDK requests: homerun-4, 5, 7, 20, 21, 22, Signa isSettledPayment/isFollowedPayment.
- Gates on Node 26.12.1, npm 12: lint, wallet:check, check:indexer, node tests, vitest 2946/2946, build, budget, typecheck, test:contracts, browser suites 7/7 (test:create timed out once on first compile, passed on rerun).

# Signa 0.4.0: one client package, refused payments review again (2026-10-20)

- [x] Replace `@bananapus/nana-sdk-connect` with `@me.jango/signa@^0.4.0` (lockfile hand-edited, npm ci unchanged); imports to `/core`, `/react`, `/wagmi`; docs.
- [x] Use the SDK `PayFailure` Signa 0.4.0 attaches to a reverted status and to `RestClientError`; delete Homerun's revert-data rebuild.
- [x] `refused`: terminal, its reason shown once, Review again clears and prepares a fresh payment at once (same nonce, at most one runs). `unknown` after a send: Check payment status retires it through Signa (refused, or the submission that claimed it, which is followed).
- [x] Copy: "Continuing at Signa…" match, connector named "Signa account".
- [x] Gates on Node 24, Codex pass (UX with safety), PR, CI, merge.

# Pay minimum: SDK 3.4.1, failure reason, adjustable minimum (2026-10-20)

Ruling (jango): get the payer the most tokens possible; when a payment fails, say why and let the payer adjust their minimum. Mirrors jbm feat/pay-minimum-failure-reason.

- [x] 1. Bump @bananapus/nana-sdk-core 3.1.0 -> 3.3.0 -> 3.4.1 (hand-edit the lockfile's three fields, prove with npm ci).
- [x] 2. prepareProjectPayQuote takes an optional slippageBps (default prepareUserPay's 100); the minimum and metadata stay the SDK's.
- [x] 3. useSafeTx gains jbm's `onFailure(error)`. External pay: decodePayFailure on a simulation/wallet failure, and show its message (3.4.1: no receipt-block replay; a mined revert shows "The payment reverted." with Review again, which re-quotes and re-simulates at the latest block); a shortfall offers jbm's "Allowed decrease" field and "Review again", which re-quotes with that tolerance and runs the payment again.
- [x] 4. Passkey pay: read Signa's `payFailure` (decimal strings) from a reverted status's observation/status or an error; show its message instead of "The payment reverted onchain."; a shortfall offers the same field, and "Review again" clears the record and re-prepares with that slippage (Homerun quote + Signa prepare_pay slippageBps). No payFailure: today's lines.
- [x] 5. Sticky stake: a TERMINAL_UNDER_MIN failure says what it would have returned against the minimum.
- [x] 6. Tests, gates on Node 24 (lint, vitest, node tests, build, budget, tsc, browser suites), screenshot of the failure state, PR, two Codex passes. No merge until Signa ships.

## Plan refinement

- **Objective:** Homerun's pay card sends SDK 3.3.0's quote-based minimum; a failed pay names its reason; a shortfall lets the payer loosen the minimum and retry, in both wallet and passkey flows, matching jbm; the happy path is unchanged.
- **System fit:** SDK owns the minimum (prepareUserPay) and reason text (decodePayFailure); Signa owns passkey preparation and returns payFailure; Homerun wires the tolerance and retry. Holds, approvals, Safe paths and journals are unaffected.
- **Reuse and simplicity:** Reuse prepareUserPay's slippageBps, decodePayFailure, jbm's payRetrySlippageBps and AllowedDecreaseField (copied verbatim, SDK candidate), TxConfirmDialog children/error. New: one onFailure option, one optional parameter.
- **Evidence and unknowns:** SDK source at juice-sdk-v4 feat/pay-minimum-quote-and-failure-reason; published 3.3.0 d.ts re-read after install. Unknown: Signa payFailure placement; center-wallet 0.3.7 keeps a status's `observation` but drops error bodies (only `code` survives), so error-body payFailure only reaches Homerun if the client carries it.
- **Verification:** Unit tests for the quote slippage, decoding and retry wiring in both flows, Sticky shortfall line; full gates on Node 24; rendered screenshot of the failure state.
- **Resource budget:** One worktree, edits in project-pay-quote, ProjectPayment, CenterProjectPayment, useSafeTx, StickyHolder and one lib helper; replan if 3.3.0's API differs from source.

## Review

- PR mejango/homerun#53 (draft). Gates on Node 24: lint, indexer, node 340/340, vitest 3030/3030, build, budgets (/create CSS 20, /op:11 JS 508), tsc, all 7 browser suites.
- Codex pass 1: 6 P2s. Fixed: retry state bound to payment inputs and account, queued retry bound to its payment, attempt numbering for late explanations, passkey retry for the owning wallet only. Kept: receipt-block replay (jbm parity), center-wallet 0.3.7 drops error bodies (needs a client release). Pass 2: no new defects.
- Aligned with jbm's pay-minimum.ts (copied verbatim, a candidate to move into the SDK): no-tokens line, no retry at the limit, closing drops the tolerance.
- SDK 3.4.1 round: pay-minimum.ts deleted for payRetrySlippageBps / PAY_DEFAULT_SLIPPAGE_BPS / PAY_MAX_SLIPPAGE_BPS; replay dropped; passkey and field capped at 4950 after rounding; the hold releases on a canonical revert so Review again sends at once. useSafeTx exposes `reverted` (receipt, hold settlement without a receipt, Safe registry failure) as Sticky does; signaPayFailure validates reason, flags and uint256 bounds.
- Codex passes 3 to 6 found P1 (reorg double-pay, owner-accepted SDK risk) and P2s, all fixed; pass 7 at a52ea4a: SHIP. Gates at a52ea4a: lint, tsc, vitest 3026/3026, node 340/340, build, budgets, indexer, browser suites 7/7.
- Cross-client round (jbm #138 reference): canonical revert lines are the SDK's HELD_FAILED_LINE (settledLine), not "try again in a few minutes"; the onSettled tracked-hash guard is main's and stays (SDK identity fix queued). Codex passes 8 to 11 (UX weighed with safety) found stale or doubled failure lines: a Safe failure keeps its registry line, a mined revert belongs to the payment it sent, a decoded shortfall survives close and reopen, the Sticky stake shows one line scoped to chain, wallet and amount. Pass 12 at 1162558: SHIP. follow-redirects 1.16.1 (audit:prod clean).
- Signa live (main c64a0ab, #18 and #19): @bananapus/nana-sdk-connect 0.6.0 (resolves @me.jango/signa 0.3.8; lockfile hand-edited, npm ci unchanged). Signa's client owns payFailure validation (known reason, uint256 amounts, the SDK's own message), so Homerun's copy is gone; the SDK re-decodes a served shortfall for zeroFill and adjustable, which Signa no longer serves. Codex on the bump: SHIP.

# Homerun client reconciliation

- [x] Install the official reconciled SDK 2.25.0 and align shared runtime/security dependencies with current Juicebox.
- [x] Reuse shared SDK policy for activity, review and receipts; preserve FUND/INCOME launch journals and Center wallet boundaries.
- [x] Reconcile wallet restore, RPC pacing, bounded read freshness and visible payment/error phases with supported sibling behavior.
- [x] Regress identity changes during final checks, wrapped payment proof, recovery and exact activity grouping.
- [ ] Run unit/component, lint, registry, type/build, browser and dependency gates; record results and limitations.

## Plan refinement

- **Objective:** Bring every applicable Homerun client capability to current Juicebox/Revnet/SDK behavior, while retaining its financial models and Center wallet.
- **System fit:** SDK owns shared transaction evidence and review rules; Homerun owns product-specific checks, journals and UI. Display/preparation reads may be reused briefly, while final account/chain guards, simulation and canonical receipts establish execution and recovery.
- **Reuse and simplicity:** Start from origin/main 195b07b, reuse SDK 2.24.5 exports and shared extractions coordinated by the root agent. Refactor duplicated policy before behavior changes; avoid new product features or a UI framework.
- **Evidence and unknowns:** Current siblings and their regression tests are the adapter reference; old shared checkouts are not. Installed dependencies must physically match the lock. SDK extraction APIs are being coordinated; no unpublished runtime is presumed released.
- **Verification:** Target payment identity races, wrapper receipt proof, Safe proposal/execution distinction, activity links/keys, cache freshness and wallet restore; then lint, indexer registry, model tests, Vitest, build/typecheck, all browser suites and dependency audit. Root schedules heavy gates.
- **Resource budget:** One writer owns Homerun and a read-only reviewer compares adapter gaps. Reuse existing suites and fixtures, serialize builds/browser runs, avoid directory swaps, and replan if a journal migration or authority change becomes necessary.

## Plan refinement

- **Objective:** Preserve duplicate-proposal prevention together with each product's durable recovery when a Safe already holds the reviewed call; close final wallet identity races.
- **System fit:** Shared SDK owns proposal identity and exact call proof; the React adapter reports existing proposals without entering the write pipeline; each product journal adopts known proposal facts using its existing snapshot/prerequisite bounds, and only canonical execution releases its lock.
- **Reuse and simplicity:** Reuse existing journals and verifiers through explicit adoption methods; keep beforeWrite exclusive to new writes. Use original proposal calldata, never freshly stamped calldata, and never relax snapshot ordering to make adoption pass.
- **Evidence and unknowns:** The current early return skips beforeWrite in admin/shop/INCOME/Sticky/FUND paths. Latest-block markers can exclude an already-mined execution; adoption must retain exact proposal/call identity and the owning product's established lower bound.
- **Verification:** Regress queue adoption without wallet writes, storage reload/locks, exact call mismatch, prerequisite ordering, and account/chain/view-as changes after asynchronous beforeWrite, then run full application gates against the physical SDK preview.
- **Resource budget:** Delegate journal owners/tests to the existing reviewer, keep hook changes here and coordinate component wiring with the UI owner; avoid schema migrations unless existing validated facts cannot represent known proposals.

## Verification progress

Qualified local SDK preview (before public release): `sha512-znySEtMoxnrcJAKNuidcxDRLk8jN7EYjFiHy431uw7P9znnuGqBpnU0y8Cln18hdtyFBrtqM0036x0+lBCMG5g==`. Node 26.7.0 and npm 12.0.1; install and a fresh physical `npm ci` both passed. No dependency directory substitutions.

- Full controlled Vitest: 154 files, 2,840 tests passed (`--maxWorkers=4`); the first unconstrained run exposed a Node-environment setup guard, outdated intent/mocked query fixtures, and a timeout cascade. Those were fixed before the clean full run.
- Model suite: 340 tests passed; TypeScript, full lint, 17-document indexer registry, dependency tree and production audit passed (zero advisories).
- Production build and all six browser suites passed: project browser 28/28, Create 48/48, accessibility 68 states with zero automated violations, shop at 1440/390/320px, intent publication/deployment, and Center sign-in/retry/reload/disconnect. The final published dependency gate remains pending. Shared Safe lifecycle follow-up retains known proposals through reverted or unproven execution and later service outages; its six-file regression set passed all 136 tests. A subsequent admin phase-boundary regression passed all 15 focused tests.
- Source architecture ownership is enforced by 19 automatically discovered tests. CI and Docker derive npm from packageManager, matching the locally tested toolchain.

Logs are retained under `/private/tmp/homerun-*-qualified*.log`; browser server diagnostics are under `test-results/`. No external deployment, wallet transaction or service mutation was performed.

## Plan refinement

- **Objective:** Close every remaining signature/submission race in Homerun after the final awaited wallet or journal preparation, including published intents and paid deployment.
- **System fit:** Wallet-core owns synchronous live account/connector/chain/view-as/route identity. Callers capture reviewed identity and supply operation-specific Safe/Center eligibility; SDK owns the typed unsent Relayr outcome and rollback classification.
- **Reuse and simplicity:** Reuse the existing reviewed account assertion, view-as guard and Safe connector owner. Acquire a wallet client before the final synchronous guard; invoke its writer immediately afterward. Keep chainless message signatures chainless.
- **Evidence and unknowns:** Census found the main hook, forwarder typed signature, Relayr payment, CreatePreview publication signature and DeployChains paid/setup sends. Center operations use SDK Connect's session identity adapter. A new SDK preview will carry RelayrPaymentNotSentError before app tests consume it.
- **Verification:** Regress account/connector/chain/Safe/view-as changes during wallet acquisition and journal persistence; prove no signature/send and preserve prior submitted payments. Run affected suites and type/lint, then final release graph/build gates.
- **Resource budget:** Parent owns wallet-core and Relayr; existing child owns publication/deployment adapters. Separate hydration owner handles delayed hydration only. Serialize physical dependency installs and final builds; avoid broad retests until changed boundaries pass.

## Final source verification

- Qualified preview 3 physically installed: `sha512-ViaQFhNfQ3kg1/pOdlM69wafbdx4a3ZUhZ5Bd7yrJolFPbDV9dmZrXTL+bMpH6Lptt+0EyVW3v4XwoFbEbH10Q==`. The official release pin and clean-install/full/build gate remain pending.
- Final wallet census: main hook/forwarder/payment 109 focused tests; wallet acquisition 7 tests; intent publication, deployment and Center 87 tests (36 new authority races). Final Relayr marker and payment recovery suites pass 187 tests against preview 3, including no-send refusals after the asynchronous marker and preserving prior reverted payment history. Logs: `/private/tmp/homerun-final-wallet-gates.log`, `/private/tmp/homerun-wallet-core-final.log`, `/private/tmp/homerun-preview3-payment.log`.
- [Delayed hydration evidence](homerun-delayed-hydration.md): five failed-before DOM cases; seven passing hydration/mount cases, 76 affected component tests and 108 persistence-scope tests. Server metadata and explicit null bindings survive delayed hydration. These cases join the final aggregate suite.

## Plan refinement

- **Objective:** Prevent a wallet-returned error from granting Relayr's local pre-send rollback authority, including SDK-branded errors containing nested rejection codes.
- **System fit:** The app's synchronous guard alone can prove non-invocation; SDK owns both normalizing wallet errors and classifying persisted payment outcomes. Existing post-submission receipt/recovery authority stays unchanged.
- **Reuse and simplicity:** Consume the new SDK relayrWalletPaymentError at the actual wallet catch instead of creating another local neutralization rule. Preserve ordinary wallet rejection and ambiguous payment presentation.
- **Evidence and unknowns:** Preview 3 exports the local refusal class; the final review identified that a wallet could return that same brand. Preview 4 will provide the shared normalization boundary and is required before verification.
- **Verification:** Regress wallet-returned typed errors with ordinary and nested rejection causes, asserting the sent payment remains unresolved; retain existing local guard rollback and real wallet rejection tests, then types and focused lint.
- **Resource budget:** Change only the payment catch/import and focused boundary regressions; wait for the qualified physical SDK artifact and defer aggregate checks to the final official release gate.

## Wallet error boundary review

The actual wallet-call catch now consumes the SDK neutralizer before rejection classification. Local synchronous pre-send refusals keep their typed outcome. A wallet-returned typed error, including one whose hidden cause contains rejection code 4001, remains unresolved for both first and prior payments. Qualified preview 4 was physically installed (`sha512-DeJMW245XZq1QUs+0zzgE8E8ETah+s+D7QxJoh0KG5uTzyrQh3Jn3EWDRh69f/hi6mTOBCMR1txt8TWUf0RoMA==`); 208 payment/controller/ownership tests, TypeScript, focused lint and diff checks pass. Logs: `/private/tmp/homerun-preview4-payment.log`, `/private/tmp/homerun-preview4-typecheck.log`, `/private/tmp/homerun-preview4-lint.log`. The dependency still explicitly names a local preview; official release gates remain outstanding.

## Plan refinement

- **Objective:** Qualify the complete frozen Homerun source and all final regression tests before the official SDK pin.
- **System fit:** The full suite combines shared-rule adapters, product authority/recovery, wallet guards and delayed hydration; the root will compare every published SDK payload file to the tested preview before carrying this evidence forward.
- **Reuse and simplicity:** Run the existing aggregate Vitest suite with four workers against the physical preview 4 graph; avoid duplicate full runs if the published SDK payload is byte-identical.
- **Evidence and unknowns:** Earlier full and browser runs passed before the final bounded fixes; the final aggregate count must come from this run. Official package identity and clean-install/build evidence remain pending.
- **Verification:** Record the actual full suite result, preserve logs, then wait for the official dependency pin and physical clean install before production build/browser scheduling. Investigate any failure before claiming the source remains qualified.
- **Resource budget:** Root reserves this four-worker unit slot; no concurrent heavy build/browser work and no new source changes unless a regression fails.

## Frozen-source aggregate result

The final preview 4 aggregate passed all **156 files and 2,912 tests** with `--maxWorkers=4` on Node 26.7.0/npm 12.0.1 (`/private/tmp/homerun-preview4-full.log`). This includes every late wallet, Safe recovery and delayed hydration regression. No source correction was needed. Carrying this qualification to the official pin requires the root's byte-for-byte SDK payload comparison; the official physical clean install and production build are still pending.

## Official release qualification

The root verified published SDK **2.25.0** matches preview 4 in all 762 payload files and tarball integrity (`sha512-DeJMW245XZq1QUs+0zzgE8E8ETah+s+D7QxJoh0KG5uTzyrQh3Jn3EWDRh69f/hi6mTOBCMR1txt8TWUf0RoMA==`). The manifest and lock now name the exact registry release. Final physical clean install, static/type/dependency gates, then the focused commit and PR are authorized; hosted CI will provide final production/browser/container/contract gates while the root coordinates other local builds. Root owns merge after required checks pass.

Official `npm install` and a fresh physical `npm ci` passed. Final full lint, TypeScript, 17-document indexer registry, installed dependency graph and production audit passed (zero advisories). Logs: `/private/tmp/homerun-official-{install,ci,lint,types,indexer,dependencies,audit}.log`. The final SDK is the exact registry version `2.25.0`; no preview file dependency remains. Hosted production/browser/container/contract gates remain pending and are not represented as completed local checks.

## Plan refinement

- **Objective:** Restore the existing contract-test workspace bootstrap under pinned npm 12 without changing application install or contract behavior.
- **System fit:** The bootstrap checks out protocol revisions and verifies dependency versions through the existing deployment owner. Its dependency fetch policy must permit those checkouts' transitive Git packages; runtime wallet and recovery authority are unaffected.
- **Reuse and simplicity:** Add npm's command-scoped `--allow-git=all` only to the bootstrap installs and retain `--ignore-scripts`. Reuse the revision/package pins and verification already in script/deploy.mjs; do not relax global or frontend npm configuration.
- **Evidence and unknowns:** PR 39 job 113137964933 failed with EALLOWGIT for @zksync/contracts at commit 446d391d34bdb48255d5f8fef8a8248925fc98b9. Installed npm 12 config defines allow-git none by default and root permits only direct package.json Git references, so transitive protocol dependencies need all.
- **Verification:** Run existing prepare-workspace tests and scoped lint, then rerun required hosted CI on the follow-up commit. The failed job is the concrete regression; final contract/build/browser results remain pending.
- **Resource budget:** One bootstrap flag and explanatory comment; no new application or contract source, no broad local dependency workspace, and hosted CI remains the final exact-head gate.

The four existing workspace-bootstrap tests, scoped ESLint and diff checks pass after the npm 12 compatibility fix. On the first official-package PR revision, Test and build, Container smoke, Forge format and Production dependency audit passed; Forge setup hit the documented npm fetch policy before contract tests ran. All required checks must pass on the follow-up revision before merge.

## Plan refinement

- **Objective:** Qualify Homerun against the additive shared SDK home-chain collector/review release, then pin the normal published SDK 2.26.0 package without changing existing Sticky split behavior.
- **System fit:** SDK owns collector routing and transaction decoding; Homerun retains its existing same-chain Sticky distributor detection, launch/recovery journals and wallet boundaries. No collector is treated as deployed before verified configuration exists.
- **Reuse and simplicity:** Reuse the current shared decoder, existing Sticky helpers and focused suites. Prefer a dependency-only application change; keep collector rules and addresses out of local copies.
- **Evidence and unknowns:** Start from origin/main 3f292b9 on the isolated codex/sticky-home-sdk-20261009 branch. The user has merged the release PR and core 2.26.0 is now available from npm. Compare its runtime payload to the qualified preview and its integrity to the release record before carrying preview results forward; neither package qualification nor registry publication proves contract deployment readiness.
- **Verification:** Review the decoder and same-chain consumers; run focused review/Sticky and architecture-ownership tests, source/model gates, TypeScript, lint, indexer checks and a production build with Node 26.7.0/npm 12.0.1. After release confirmation, install the exact registry version and check the lock/dependency graph; investigate any payload mismatch before carrying preview evidence forward.
- **Resource budget:** One agent owns the dependency and application gates; a read-only reviewer traces imports and classification. Back up the ignored SDK directory before preview substitution, leave manifests/locks untouched until registry publication, and avoid unrelated contract/browser suites. No commit, push, merge or deployment is authorized for this task.

### Home-chain SDK consumer qualification

- [x] Review the shared decoder integration and existing same-chain Sticky behavior.
- [x] Qualify the SDK payload with focused suites and required application gates.
- [x] Pin published SDK 2.26.0 and verify physical package/lock identity.
- [x] Record actual results and unresolved release evidence.

The preview compatibility review found no application change necessary. Homerun consumes the shared review decoder directly; `isStickySplit` retains same-chain distributor semantics, and collector deployment defaults remain empty until verified deployment configuration exists. The focused transaction-review/Sticky/architecture suites passed 236 tests in 17 files; the split-editor suites passed another 68 tests in two files. All 340 model/source tests, full lint, the 17-document indexer registry check, the production build and separate TypeScript check passed. The model suite's first sandboxed run hit loopback `EPERM` in six server cases; the full rerun with loopback access passed without a source change. The published-package comparison below binds these preview results to the installed release.

The core feature PR #196 and user-merged version PR #197 are complete; core 2.26.0 is now published. The preview tarball SHA-256 is `9f4e801d2d7f1089cc8dbf1612455c773bc187e81b912bdcc90c72e62ed97c8a`. Qualification logs are retained as `homerun-home-sdk-{focused,splits,model-unsandboxed,lint,indexer,build,types}.log` in the local temporary evidence directory. The original installed 2.25.0 SDK was restored after preview qualification; the normal registry install below replaces it. No commit, push, merge, deployment or wallet operation was performed.

The normal npm 12 registry install changed exactly one package. The manifest, lock and installed SDK now agree on exact version **2.26.0**, with release integrity `sha512-7V9wFoBtteL0Y7jTzTO5qwfYMcBCKZ+W5C8JEXVadqf8iZ+fuAi5jg6qZzBWvrDFHHRRC7K6Ed2ZpevdXV/79g==`. All 761 installed `dist` files match the qualified preview byte-for-byte; package metadata differs only in `version`, including unchanged exports and dependency declarations. The only changed lock entries are the root core pin and core's own version/URL/integrity; the unrelated dependency graph is unchanged. Against this physical registry install, all **304 focused tests in 19 files** and TypeScript pass again. The identical runtime/declaration payload supports carrying forward the earlier build, model/source, lint and indexer results without repeating them. Installed dependency identity and whitespace checks pass. The package comparison and final logs are retained as `homerun-home-sdk-official-{equivalence.json,install.log,focused.log,types.log}`. Hosted checks remain the final PR gate.

## Ordinary wallet-write recovery and bridge readiness — 2026-10-09

The implementation and final-review refinements follow the checked cross-client plan at `/Users/jango/Documents/jb/v6/evm/.worktrees/sdk-sticky-adversarial-20261009/tasks/ordinary-write-recovery-20261009.md`. The root authorized this task's local commit after independent review and the unaffected final gates; publication, push and deployment remain outside this commit's authority.

- **Objective:** Keep an uncertain wallet submission from becoming a second write after reset, remount, reload, a changed quote or another browser tab.
- **System fit:** The shared SDK owns ordinary durable write records and canonical receipt/finality proof. Existing domain journals retain their ownership through the explicit typed `durableRecovery` callbacks; arbitrary `beforeWrite` callbacks never bypass ordinary recovery. Bridge mint availability consumes the shared readiness result.
- **Evidence and authority:** Account/chain/call identity and mounted-generation checks remain at the wallet boundary. Saved UUID attempts and exact record comparisons protect asynchronous hash saves, receipt recovery and cleanup. A failure releases an attempt only with its saved submission identity and canonical finalized proof; an unknown historical failure never authorizes a retry.
- **Recovery:** Linked ruleset completion, resume and closing use the owner lock and exact captured submission; original Safe proposal hashes remain saved. One shared prewallet helper restores only its exact failed reservation after persistence/readback failure, retaining replaced or unreadable records. Ordinary pending receipt data stays hidden until shared proof succeeds.
- **Verification and learning:** Regressions enforce reset/remount/reload uncertainty, storage failure, cross-tab coordination, stale proofs, same-clock retry UUIDs, known hash persistence failures, canonical/finalized outcomes, manual Safe positive recovery, and reservation rollback before wallet invocation. The independent final reviewer found and rechecked the linked-ruleset completion and reservation-readback repairs, then reported no unresolved concrete source finding.
- **Resource budget:** Qualification used the physically installed SDK preview and the prescribed Node/npm profile. Root coordinated the two heavy slots; the complete browser runner and its Center build completed in the assigned slot. No Forge, deployment, audit workaround or unrelated source work was performed.

### Final local qualification

- [x] Freeze and independently review all 21 changed production files.
- [x] Run full lint, the 17-document offline indexer registry check and preliminary types.
- [x] Run all 340 model/source tests and unfiltered Vitest coverage: **157 files, 3,000 tests passed** with `--maxWorkers=2`.
- [x] Build production and run the prescribed post-build typecheck.
- [x] Run the complete `npm run test:suites`: all six scripts passed, including 28 main browser checks, 48 native Create checks, 68 accessibility states with zero automated WCAG 2 A/AA violations, three shop viewports, the intent workflow and the Center workflow/build. All fixture ports were released.
- [ ] Complete the production dependency audit after explicit approval of the external metadata request.
- [ ] Verify the published SDK payload, update the official pin and qualify the physical clean install, then complete root-coordinated release/hosted gates.

Final qualification used **Node 26.7.0/npm 12.0.1**, `CI=true`, `NEXT_TELEMETRY_DISABLED=1`, `NODE_OPTIONS=--no-experimental-webstorage`, and the physical package **2.27.0-preview.adversarial.4006a0bca708**, built from SDK commit `930f89f2f2cd06afaced3d5fddfd466b29edd24e`. This is a local, unpublished preview; the manifest and lock deliberately remain pinned to **2.26.0** pending root's publication/equivalence gate. Earlier `9ee3` preview results are historical evidence only.

Coverage is **80.16% statements, 78.99% branches, 79.89% functions and 84.37% lines**, with no configured coverage floor. Exact successful commands, logs, dependency provenance and remaining gates are recorded in `/private/tmp/homerun-4006-verification-manifest-20261009.json`; logs are `/private/tmp/homerun-4006-{lint,indexer,models,types,coverage,build,typecheck,browser-suites}-20261009.log`. The independently checked production patch SHA-256 is `fd25480e2d739c7b0d9e8990a7933722ca8a10909f8d8c2ef744d06ae14e893d`; its 21 source-file hashes remained unchanged through every final gate.

`npm run audit:prod` expands to `npm audit --omit=dev --audit-level=high`. Automatic approval review blocked sending production dependency metadata to the public npm registry without explicit approval. It was not retried or bypassed. The read-only local inventory is `/private/tmp/homerun-4006-production-dependencies-20261009.json`; its expected `ELSPROBLEMS` result reflects the physical preview differing from the retained official pin, not a completed registry qualification. Generated coverage output remains untracked and excluded from this task commit.

## Official SDK 2.27.0 adoption — 2026-10-09

## Plan refinement

- **Objective:** Replace Homerun's exact `@bananapus/nana-sdk-core` 2.26.0 pin with the authenticated 2.27.0 registry release, prove the locked physical install and complete release-equivalent gates, then push the existing review branch to PR #40 without merging, deploying or changing contracts.
- **System fit:** The SDK remains the one owner of reviewed-write recovery and destination-readiness rules; Homerun keeps its product journals and UI adapters, npm owns the reproducible dependency graph, and PR #40 plus exact-head GitHub checks remain the review/recovery boundary.
- **Reuse and simplicity:** Reuse the qualified preview evidence only after the root verifies published-payload equivalence, change the manifest, npm lock entries and this current release record only, leave Connect unchanged, and add no local package override, copied rule or new application behavior.
- **Evidence and unknowns:** The frozen application source at `3b3b70062e06d57e16341f86107570c8b5810f4f` passed 3,000 Vitest tests and all six browser suites against preview `2.27.0-preview.adversarial.4006a0bca708`; the authenticated official payload is equivalent and its installed identity is verified below, while generated `coverage/` remains untracked and preserved.
- **Verification:** With Node 26.7.0/npm 12.0.1, require a fresh `npm ci`, exact package/lock/installed-version assertions, lint, offline indexer check, model tests, unfiltered Vitest, production build then typecheck, all browser suites, production dependency audit, Forge format/tests/deployment/sizes and the production container smoke; after push, require every hosted PR check on the exact SHA.
- **Resource budget:** Do the three-file dependency release edit only after one shared publication-authentication gate, reuse already-qualified source evidence where byte identity permits, serialize Homerun's heavy build/browser/container work with the root's two-slot budget, and stop to replan on payload mismatch, unrelated lock churn or any first gate failure.

### Release checklist

- [x] Receive root confirmation that core 2.27.0 is published, authenticated and payload-equivalent to the qualified preview.
- [x] Update only the exact core pin, its npm lock record and this current-version release record; prove Connect and the rest of the graph are unchanged.
- [x] Run a fresh physical locked install and record exact installed version, registry URL, integrity and dependency-tree evidence.
- [x] Run every available local release-equivalent static, model, Vitest, build/type, browser, Forge and container gate after the final diff.
- [x] Inspect the final diff and working tree, preserving the untracked generated `coverage/` directory.
- [x] Obtain the hosted production audit on pushed release commit `e6aa4e1`; require it again on the corrected head through the final all-six-job gate.
- [ ] Commit and push `codex/sticky-home-sdk-20261009`, then require all PR #40 checks on that exact SHA; do not merge or deploy.

### Qualification result

The exact package and lock pin is now **2.27.0**. The official tarball SHA-256 is `e2f6c0f992a9e788e0752f1589fe7471543192d485a95837d52b34e5778f6812`, its integrity is `sha512-fVGeoj2OE1iVIIZmvFY6aQUtZKlydnJkxulreKM3wIYLm7I+rXnSdsIwqRXf5VnRUyLOCWc7NuIyKGxk8jp+wA==`, and all 769 compiled/public payload files match the reviewed preview. A fresh npm 12 locked install passed; the installed package matches the official tar directory, Core resolves to 2.27.0, Connect remains 0.5.6 and the React SDK is absent. The dependency diff is one manifest line and exactly four lock lines.

Against that physical install, full lint, the 17-document offline indexer registry, all 340 model/source tests, all **157 Vitest files and 3,000 tests**, the production build and post-build typecheck passed. All six browser suites passed: 28 main checks, 48 Create checks, 68 accessibility states with zero automated WCAG 2 A/AA violations, three shop viewports, intent and Center. Initial sandboxed model/deployment runs exposed only denied loopback binds; their exact reruns with loopback access passed without a source change.

The fresh isolated 11-repository protocol workspace passed Forge formatting, all **88** contract tests, all **25** deployment Forge tests, all **18** deployment runner tests and the contract-size build. `HomerunDeployer` is 15,417 bytes, leaving 9,159 bytes below EIP-170. The production container rebuilt from the lock and passed the hardened smoke as the `node` user with a read-only root filesystem, cache tmpfs, all capabilities dropped, no privilege escalation, loopback-only publishing, exact revision health and a successful home page; the temporary container was removed.

Both explicitly authorized local `npm run audit:prod` invocations ended with a platform turn interruption after 2.7 seconds, before npm emitted output, an exit status or a vulnerability result. This was not an automatic approval rejection and was not bypassed. PR #40's required hosted **Production dependency audit** must pass on the exact pushed SHA, together with the other five hosted jobs, before this release is qualified. Logs are retained as `/private/tmp/homerun-sdk-227-*-20261009.log`.

## Hosted Node 26 test-environment correction

- **Objective:** Make the shared Vitest browser environment survive a test's deliberate `vi.unstubAllGlobals()` cleanup so CI and local Node 26 runs exercise the same jsdom storage, React and blocked-network baselines.
- **Evidence:** Exact-head run 37948092148 passed five jobs, but Test and build failed 5 of 3,000 tests after recovery regressions temporarily replaced `localStorage` and called `vi.unstubAllGlobals()`. The shared setup registered its own baseline through `vi.stubGlobal`, so that cleanup also removed the baseline and revealed Node 26's unusable native storage accessor. The earlier local run hid this with `NODE_OPTIONS=--no-experimental-webstorage`.
- **System fit and simplicity:** Keep one owner in `test/runtime/setup.ts`; install the test environment's baseline globals directly, then let each test's temporary `vi.stubGlobal` restore to that baseline. Do not patch individual recovery tests or add a CI-only runtime flag.
- **Verification:** First reproduce the three failing files under pinned Node 26.7.0/npm 12.0.1 with the exact CI environment and no `NODE_OPTIONS`. After the focused fix, rerun those files and the full 3,000-test suite under the same environment, then lint/type/build as affected and require all six hosted jobs on the corrected exact SHA.
- **Recovery and authority:** Revert the setup-only correction if it changes browser globals outside Vitest or weakens the network blockers. Preserve untracked `coverage/`; do not merge, tag or deploy.

### Correction checklist

- [x] Reproduce the hosted failures locally without the masking Node option.
- [x] Move the shared baseline out of Vitest's temporary global-stub registry.
- [x] Pass the focused recovery files and full app gates under the exact CI environment.
- [ ] Push an exact-file follow-up and require all six hosted checks on the new SHA.

The exact no-flag reproduction failed the same 5 of 123 focused tests as CI before the correction, then passed all 123 afterward. The complete no-flag Vitest run passed all **157 files and 3,000 tests**; all 340 model tests, lint, the 17-document registry, production build, post-build typecheck and a direct lint of the setup file also pass. Run 37948092148 established that the unchanged dependency graph passes the hosted production audit; Forge, browser, format and container jobs also passed there. Its Test and build failure is superseded only after all six jobs pass on the corrected SHA.

# SDK 2.39 migration: one recovery engine (feat/sdk-239)

Brief: `ALIGN/migration-brief.md`, frozen rules `ALIGN/recovery-rule.md`, gaps `ALIGN/hr-inv.md` (scratchpad). Homerun takes `@bananapus/nana-sdk-core` 2.39.0 (2.40.0 in the end, for its wagmi-free `review/react` hooks), then deletes its own hold watcher and saved-attempt recovery.

- [x] Bump core 2.37.0 → 2.40.0 with a hand-edited single-package lock entry (`npm install --package-lock-only` reproduces it byte for byte). nana-sdk-react 53 is not added (it peers on wagmi 2 and imports wagmi 2's `useToken`); the hooks come from core's `@bananapus/nana-sdk-core/review/react`.
- [x] `src/lib/write-hold.ts`: keep `callOf`, `heldStorage`, `holds`; add the one `attempts = createSavedAttemptRecovery({ hold: holds, storage: heldStorage })`; delete `sameShownHold`, `adoptLegacyWrite`, `holdOutcome`, `recoverFromHold`, `LegacyWriteEvidence`.
- [x] `useSafeTx`: replace `useWriteHoldWatch` and its copies (`settledLine`, the went-through/no-longer-held lines) with the SDK's held-write view (`createHeldWriteView`, what `useHeldWrite` binds; `useSafeTx` builds its call at send time, so it binds the view to the handle it opens). Sends go through the view's gate (an unacknowledged success refuses until "Send it again"). Its exit resolves to whether it released. Drop `track`'s `heldOnly` discovery.
- [x] `useProjectAdminTx`: the other wallet's hold through the same view.
- [x] Saved attempts through `useSavedAttempt` / `attempts.recover`, each flow supplying `authenticate` (its domain check, read only) and `confirmRetirable` (strict journal re-read): FUND launch and multisig setup per chain (LiveCreate), INCOME launch per chain (IncomeLaunch), Sticky creation (StickyCreate), shop step (ProjectShopManagement), linked plan chains (FundOperatorActions), payers (ProjectPayerAddresses), Sticky stake legacy records (StickyHolder). Journals keep domain data only; an outcome decides every send and discard.
- [x] Discards (`discardUnsignedLaunch`, `cancelUnsubmittedLaunch`, shop cancel/abandon/restore, linked-plan close) ask `attempts.canDiscard`, never a `peek()` of held states.
- [x] Recovery reachable before builders (gap 4): the launch journal decodes without `buildFundLaunch`; a chain whose request can't be built still mounts its recovery; the linked plan loads without `rebuildPlan`, sends wait for it.
- [x] Fixed actions (single-chain rulesets and allowances): `useHeldIntents` + `HeldWritesNotice` replace `HeldIntents`; a settled-away success refreshes the project's state.
- [x] Copy from SDK constants: `SAVED_ATTEMPT_CHECK_LINE`/`_WARNING`, `checkedItLabel(next)`, `SAVED_ATTEMPT_TAB_ONLY_LINE`, `SAVED_ATTEMPT_UNREADABLE_LINE`/`_CONTINUE_ANYWAY_LABEL`, `HELD_*`. Delete `CheckRequired`, `HeldIntents`, `useLegacyAdoption`, `useWriteHoldWatch`.
- [x] Gate test `test/held-discovery-gate.test.ts` → "no app-local recovery": names the deleted helpers, `heldOnly: true`, held-state `peek()` outside `src/lib/write-hold.ts`/`project-admin-reservation.ts`, SDK storage key prefixes, copied lines; and requires every journal-owning flow to recover through `useSavedAttempt` or `attempts.recover`.
- [x] One test per hr-inv gap (1-9), driving the real SDK hold; port the scenario tests (double-send, settled-while-away, unreadable storage, stale check, wallet rejection).
- [x] Happy-path test (`test/happy-path-ux.test.tsx`, jsdom over the real hold and fake wallet; no browser suite connects a wallet): launch, pay and cash-out each take one press to one review and one wallet write with no notice, identical when run on main 4983001.
- [x] Full gate: lint, indexer, node tests, vitest, build, contracts, typecheck, every browser suite. One Codex review (max 2 rounds; blocks only send-twice, unreachable exit, lost success, regression vs main). Push, open PR, do not merge.

## Plan refinement

- **Objective:** Homerun runs every held write and every saved-attempt recovery through SDK 2.39's one engine (held-write view, `createSavedAttemptRecovery`, `useSavedAttempt`, `useHeldIntents`, `HeldWritesNotice`), closing all nine hr-inv gaps by construction, with no added step on the normal path. Out of scope: switching intent keys to the SDK builders (Homerun's namespaces are the frozen keys; Homerun has no legacy keys to pass), Relayr launch internals, contract code.
- **System fit:** Outcome (never send twice, never lose a success, always an exit) → SDK owns evidence and the decision (hold state, saved-attempt outcome, retirement, discard) → each flow owns only its domain journal (chains launched, project ids, shop progress) and two callbacks (`authenticate`, `confirmRetirable`) → `useSafeTx` keeps review, simulation, wallet authority and its receipt/Safe follower → the SDK view gates the send. Unaffected: Relayr launch journal and payment, Center payments, contracts, read paths.
- **Reuse and simplicity:** Reuse the SDK view, recovery and copy as published; delete the app copies (≈ useWriteHoldWatch, useLegacyAdoption, HeldIntents, CheckRequired, recoverFromHold/holdOutcome/adoptLegacyWrite, launch/shop held-write peeks, per-flow adoption blocks). One small display component renders the SDK's saved-attempt actions (no logic). Each flow's attempt scope is built by one function in its session module, used by recover, retire and canDiscard alike.
- **Evidence and unknowns:** Installed packages are the published tarballs (core integrity given in the brief; react verified from the registry). The bump alone fails 2 tests (2.39 records a rejected reservation marker). `useHeldWrite` can't bind a call built inside `send`; `useHeldIntents` opens handles with `safe: false`, which is fine because namespace keys omit the Safe flag. The React hooks come from core 2.40's `review/react` (no wagmi).
- **Verification:** Red-first gap tests (one per gap) and ported scenarios against the real SDK hold and fake wallet; the rewritten gate test; full `npm run check` plus `typecheck` and every browser suite; a happy-path browser comparison against the main worktree (`.worktrees/homerun-journals` at 4983001).
- **Resource budget:** One writer, no subagents. Migrate shared layers first (write-hold, useSafeTx, admin), then one flow at a time with its suite green before the next; run the full gate once at the end, browser suites serially. Replan if a flow needs an SDK change (stop and report rather than re-implement).

## Review

- Deleted: `useWriteHoldWatch` (+ its test), `useLegacyAdoption`, `HeldIntents`, `CheckRequired`, `recoverFromHold`/`holdOutcome`/`adoptLegacyWrite`/`sameShownHold`/`LegacyWriteEvidence`, the copied `settledLine`/went-through/no-longer-held lines, the launch and shop held-state peeks, and every flow's adoption block. Recovery is `useSavedAttempt` over the one `attempts` recovery; journals keep only domain data.
- Rulings: Homerun has no frozen legacy hold keys (its intents have always been its own namespaces), so none are passed. A FUND launch reopened by the user's exit or check keeps that attempt's hash as `releasedHash`, so its recovery keeps reading as retired. A legacy FUND write saved with only its nonce is moved into its hold first (`adoptSavedNonce`, the SDK's `adopt`), so the chain can still settle it as on main. An imported linked-plan file must build; this browser's own saved plan loads even when it can't (recovery first). A Safe proposal whose failure the hold proves at a final block now reopens even from a legacy hash: the hold authenticates the exact call. A check keeps the launch's salt. SDK note: `view.exit()` can report `releasedBy: "user"` when another window released the hold during the exit; `useSafeTx` shows the elsewhere line when its own exit didn't release.
- Codex review round 1 found two blockers, both fixed: a linked plan retired each chain's settlement as soon as it recorded it, so a reload lost the completion (now retired only as the plan closes, and every reload proves it again); payers retired an unauthenticated settled success (now kept with its "Check again", and creation waits). Each has a test.
- Gates on 2.40.0: lint, 17-document indexer registry, 340 node tests, 166 Vitest files / 3,014 tests, build, typecheck, 88 contract tests; all six browser suites (browser, create, a11y, shop, intent, center).
- Codex round 2 (last) found one more: a refused plan close had already followed a recorded chain's settlement, so a reload lost it. Closing now follows settlements only after every check passed; the test reloads after a refused close. No other blocking findings.

## SDK 2.41 follow-up — 2026-10-15

- [x] Bump core to 2.41.1 with a hand-edited single-package lock (`npm install --package-lock-only` reproduces it byte for byte).
- [x] `useSafeTx` sends through `useHeldSend({ follow: false })` and shows a found hold through `useHeldWrite`; the admin hook watches another reservation through `useHeldWrite`. The gate forbids `createHeldWriteView` in `src`.
- [x] Remove the app's elsewhere-release line after `view.exit()` (2.41 reports it).
- [x] Asset withdrawals key on `allowanceIntent`, with the old `asset-withdrawal` key as `legacy`. Homerun builds no redeem, burn, Safe batch or sync keys (burn is held by its exact call; `bridge-relay` is a relay; `fund-allowance` configures a ruleset).
- [x] Full gate: `npm run check`, `typecheck`, `test:suites`. Push, open PR, do not merge.

## Plan refinement

- **Objective:** Homerun binds its held writes through SDK 2.41's React hooks and the 2.41 allowance key, with no app-built view and no change on the normal path. Out of scope: salt handling (already kept after a check), contracts, Relayr.
- **System fit:** The SDK view owns the watch, exit, send gate and release reporting; `useSafeTx` keeps review, wallet authority and its own receipt and Safe follower (`follow: false`) and feeds them to the hold; flows only pass their key and legacy key.
- **Reuse and simplicity:** Use `useHeldSend`/`useHeldWrite` as published, with no app shims. Three SDK 2.41.0 view defects found here (one `apply` subscribed from both `start()` and `send()` and kept once by the listener Set; no checked read after a send; a send's own withdrawn marker read as another window's release) were fixed in 2.41.1, so the temporary shims were deleted.
- **Evidence and unknowns:** Instrumented 2.41.0 runs showed the listener count drop to 0 after a send while the view was still running; main's app-built view started after the send, which hid it. On 2.41.1 the scenarios those shims covered pass with the shims removed.
- **Verification:** The useSafeTx and Safe-proposal suites (114 tests) as the regression oracle against main; updated withdrawal key test; full `npm run check`, `typecheck`, all browser suites.
- **Resource budget:** One writer, no subagents.

## Review

- Gates on 2.41.1, with no shims (the Safe Done-then-execute, receipt RPC error, changed-amount and withdrawn-marker scenarios pass on the SDK alone): `npm run check` (lint, indexer, node tests, 166 Vitest files / 3,014 tests, build, 88 contract tests), `typecheck`, and all six browser suites pass.

## SDK 2.41.2 bump — 2026-10-15

- [x] Bump core to 2.41.2 with a hand-edited single-package lock (`npm install --package-lock-only` reproduces it byte for byte).
- [x] `send()` now waits for the view's first read: "blocks a duplicate while review is open" waits for the review to open instead of one microtask, and refuses a duplicate both before and during the review.
- [x] Full gate: `npm run check`, `typecheck`, `test:suites`. Push, open PR, do not merge.

## Plan refinement

- **Objective:** Homerun runs on SDK 2.41.2 with its duplicate-send test independent of microtask timing. Out of scope: any app behavior change.
- **System fit:** The SDK view owns the send gate and its first read; `useSafeTx` keeps its in-flight guard, which refuses a duplicate at any point of an open send.
- **Reuse and simplicity:** A version bump and one test edit; no app code changes.
- **Evidence and unknowns:** 2.41.2 was validated against Homerun by the coordinator; the only timing dependence found is this test's single `await Promise.resolve()`.
- **Verification:** The updated test, then the full `npm run check`, `typecheck` and all browser suites.
- **Resource budget:** One writer, no subagents.


# Correctness convergence, 2026-10-24

Resources: /Users/jango/Documents/jb/v6/evm/AGENTS.md, /Users/jango/Documents/jb/v6/evm/workflow/ponytail/SKILL.md, /Users/jango/Documents/jb/v6/evm/docs/PLAN_REFINEMENT.md, /Users/jango/Documents/jb/v6/evm/tasks/lessons.md and /Users/jango/Documents/jb/v6/evm/extensions/homerun/AGENTS.md apply in this isolated checkout.

## Plan refinement
- **Objective:** Enforce all five user-selected correctness rules in Homerun without contracts, Plugin, deployment or merges; all new item voting is price-based, confirmed by user.
- **System fit:** Existing shop validation/compiler, wallet-core, SDK contract-write adapter, relay signing/payment and deployment adapters own encoding and final wallet authority; preserve reviewed payload, account, chain, Safe route and durable recovery. Preserve legacy saved shop voting bytes for settlement with an explicit price-policy marker for new plans; reject obsolete plans before new authorization while permitting permission restoration.
- **Reuse and simplicity:** Reuse wallet-core and wagmi current-client acquisition, existing test renderer harness and shop validator; avoid SDK upgrades or new review UX.
- **Evidence and unknowns:** Main 848b46620b1533f6ae8aca983927fe751ebaa1a5 uses SDK3.5.2; inspect real adapter and balance/asset owners before changing semantics. Existing supply1 validator appears correct; prove reachable compilers. User confirmed always price-based, including nonzero imported custom values.
- **Verification:** Add await-race regression checks for actual hooks and adapters, all changed source gates, full unit/component tests, lint, typecheck, production build and budgets; identify external/browser limitations explicitly.
- **Resource budget:** One isolated checkout, physical locked dependency install, bounded owner/caller search, no unrelated refactor. Replan on shared SDK limitations or material findings.

- [x] Trace all five rules and implement applicable gaps.
- [x] Add durable regression coverage and run required gates.
- [x] Record source-bound results and limits.


Review evidence: New tiers always encode price-based voting, including imported nonzero custom values and direct shop creation. Legacy unmarked shop facts reconstruct historical custom-voting calldata for receipt/recovery verification, while new authorization is refused until rebuilt under the price policy; permission restoration remains available. Current price-only validation and encoding ignore obsolete hidden custom-vote fields, while historical reconstruction validates and retains their exact original units. All actual contract-write, Relayr signing/payment, publication signing and paid-deployment wallet boundaries resolve the current connector after awaited work and recheck account, chain, Safe route and reviewed payload. The new asynchronous acquisition preserves proven-unsent rollback and relay authorization expiry checks.

Applicability: Live FUND/INCOME treasury/accounting contexts and selectors are scoped to a single authenticated chain. Bridge snapshots keep each source/destination token tree separately and validate the explicit mapping before combining economic claims; no chainless custom-token treasury aggregation was found. Account/treasury RPC reads reject on failure instead of coalescing to zero. A real component regression reproduced the FUND unclaimed-credit footnote leaking the previous account during a wallet switch; the footnote now uses the same account guard as its primary balance. Existing source-bound fund-state and fund-project regression suites cover these data invariants. Supply-one reserved inventory is rejected by the shared draft validator and now also by the direct precompiled shop-creation boundary.

Final verification: Node 26.12.1, npm 12.0.1, physical locked dependencies. The frozen final source passed all 3,053 component/integration tests across 179 files with two workers, the 340-test model/unit suite, lint, production build, standalone typecheck, all 13 unchanged route budgets, and the offline persisted indexer registry check for 17 documents. The production shop browser flow passed at 1440, 390 and 320 pixels, including upload, review, save, reload, edit, remove, overflow and axe accessibility checks; the review visibly states “Price-based.” Independent configuration review approved the final price/legacy-recovery behavior, and independent wallet approval remains valid. The final plan checker and whitespace check pass.

Limits: No full multi-group browser run, contract/deployment tests, Docker smoke test, production dependency audit or live third-party schema/network check was run for these frontend-only changes. No contract source, SDK dependency, original-worktree file, push, merge, deployment or wallet transaction changed. Screenshots and complete check logs are local artifacts under /private/tmp/homerun-convergence-browser and /tmp/homerun-*-frozen.log. Earlier exploratory check failures were resolved; final source is the source described above.


# 2026-11-12: Homerun Node 26.13.1 runtime update

## Plan refinement
- **Objective:** Move all active Homerun development, CI and hosted runtime pins to Node 26.13.1 while keeping npm12.0.1 and every application dependency unchanged.
- **System fit:** The repository owns its runtime declarations, existing CI and Docker deployment. Node updates preserve application behavior, signing authority, contract source and hosting configuration. Root owns merge and deployed verification.
- **Reuse and simplicity:** Update the existing .nvmrc, Docker base tag/digest, engine metadata and active setup instructions. Reuse CI's unit, browser and container checks; add no runtime abstraction or speculative test. Historical verification records remain historical.
- **Evidence and unknowns:** Current main is a194d0d751cddc07cd87eb98b741e266f56e7232, with Node26.12.1 application runtime. Official Node release26.13.1 is a security release; Docker multi-platform digest needs fresh verification before pinning. npm12.0.1 is explicitly installed independently of the bundled npm.
- **Verification:** Check exact runtime selection, compare lock entries to prove only owning engine metadata changes, run diff whitespace review, and require the existing full GitHub CI for the exact PR head including browser suites and Linux Docker smoke. Investigate failures without weakening assertions or deadlines.
- **Resource budget:** Use isolated current-main checkout and the existing remote CI so local heavy service checks can run exclusively. Local validation is bounded metadata/source review unless CI failure requires reproduction; no dependency upgrade or contract deployment is in scope.

- [x] Read required workspace resources and repository instructions, inspect current main and runtime flow.
- [x] Update all active runtime declarations and matching Docker digest.
- [x] Prove unchanged dependency graph and review focused diff.
- [ ] Open pull request and collect exact-head CI results.

## Review
Metadata and whitespace validation passed. Comparing parsed lockfiles after normalizing only the root Node engine proves every dependency entry unchanged. Official Docker manifest digest was independently verified on 2026-11-12. Existing remote CI remains required for the exact pull request head; no local heavy checks duplicated the service test slot.

## SDK Safe proxy packed-candidate verification

## Plan refinement

- **Objective:** Verify combined SDK PR307 and PR308 against this consumer before npm publication.
- **System fit:** SDK owns transport; this isolated consumer supplies release evidence. No production edits or publishing authority is exercised.
- **Reuse and simplicity:** Reuse existing full check and exact locked dependencies, replacing only the packed SDK.
- **Evidence and unknowns:** Fresh origin/main is authoritative; combined tarball hash and full check result remain pending.
- **Verification:** Record source SHA, tarball hash, unchanged non-SDK manifests and complete repository check output.
- **Resource budget:** Prepare dependencies first, await Center exclusive gate, then run one consumer gate at a time with bounded workers and unchanged deadlines. Stop on unrelated failure for parent review.

- [x] Prepare locked dependencies and record source SHA.
- [x] Install combined candidate preserving nested dependencies.
- [ ] Run full check and report exact evidence.

## Homerun SDK release budget compatibility

## Plan refinement

- **Objective:** Keep the SDK release consumer gate green by accounting for the measured 184-byte addition on create success.
- **System fit:** SDK owns the shipped code; Homerun owns route ceilings. Parent authorized this exact adjustment and owns PR merge review.
- **Reuse and simplicity:** Reuse the route-budget script, raise only /create/success from 264 to 265 KiB, with no application change.
- **Evidence and unknowns:** Fresh main86ef189 with locked6.3.1 measures270159 bytes; combined SDK85b2e33 candidate91b1f640 measures270343, seven bytes over270336 ceiling. All other route ceilings pass.
- **Verification:** Rerun budget on the retained candidate build, retain all successful full-run tests/build/typecheck/contracts evidence, and run whitespace/plan checks before PR.
- **Resource budget:** One tiny owner edit and existing built assets suffice; no repeated full suites or broad threshold increases.

- [x] Adjust the one measured ceiling and rerun retained candidate budget.
- [ ] Open compatibility PR for parent review, no merge.

### Review

Candidate SHA25691b1f6405530cf81760b28622f572f1b9ced87ea306577078c07cf388087eb41, SDK source85b2e33; consumer source86ef1896ec03137e7e69129d522e32c455bc9141. Node26.13.1/npm12.0.1. Exact-lock npm ci, all2671 non-core package manifests unchanged, nested dependencies preserved,1939 packed files verified. Lint, wallet inventory, persisted indexer registry,340 Node tests,2980 Vitest tests in187files, production build, separate TypeScript check and88 contract tests passed. Original budget check failed by seven bytes solely on /create/success. Locked6.3.1 tar matched lock SHA512 and baseline budget passed; the candidate adds184bytes on this route. Raising its ceiling alone to265KiB makes all13 route budgets pass on the retained candidate build. No application or dependency manifest changes. PR merge remains with parent reviewer.

# Server memory hardening (2026-11-30)

Resources: `/Users/jango/Documents/jb/v6/evm/AGENTS.md`, `/Users/jango/Documents/jb/v6/evm/workflow/ponytail/SKILL.md`, `/Users/jango/Documents/jb/v6/evm/docs/PLAN_REFINEMENT.md`. Worktree `.worktrees/memory-hardening` on `fix/server-memory-hardening` from origin/main.

- [x] Check what applies: the image is node alpine (musl), the server is `node server.js` from the standalone output, NODE_OPTIONS is unset, no file in the repository imports sharp, so the sharp limits do not apply; railway.json restarts ON_FAILURE up to 3 times.
- [x] Edit the final Dockerfile stage only.
- [x] Run lint, typecheck, tests and build.
- [x] Open a PR against main, no merge, no deploy.

## Plan refinement

- **Objective:** Bound the Next server's memory in the image itself so a crawl cannot ratchet the process toward the container limit as it did on juicebox-money (1.4 GB to 8.6 GB, never released); success is a runner-stage diff of a line or two with every existing check still passing.
- **System fit:** The Dockerfile's final stage owns the server's runtime environment and Railway builds and runs it from main; application code, build stages, railway.json and the 4 GB Railway memory cap (the backstop) are unaffected.
- **Reuse and simplicity:** Add `NODE_OPTIONS=--max-old-space-size=2048` to the existing ENV line; MALLOC_ARENA_MAX is skipped because it is a glibc setting that musl ignores, and no code or abstraction is added.
- **Evidence and unknowns:** Read on origin/main: the image is node alpine (musl), the server is `node server.js` from the standalone output, NODE_OPTIONS is unset, no file in the repository imports sharp, so the sharp limits do not apply; railway.json restarts ON_FAILURE up to 3 times. Not verified here: the built Linux image, memory under load, and whether a Railway service variable named NODE_OPTIONS overrides the image value.
- **Verification:** `npm run lint`, `npm run typecheck`, `npm test` (which includes the container-definition test), `npm run test:live` and `npm run build` on Node 26.13.1; the hosted container job builds and runs the image on the PR.
- **Resource budget:** One install and one pass of the checks; a failure is rerun once on a clean origin/main tree to tell an existing failure from a new one, and anything beyond the Dockerfile needing a change triggers a replan.

### Review

Node 26.13.1, npm 12.0.1 exact-lock install. Lint, wallet boundaries, indexer registry, 340 Node tests (container-definition included), 2991 Vitest tests in 189 files, production build, typecheck and route budgets passed. A throwaway container on the same base image tag reported the flag in NODE_OPTIONS and a V8 heap limit of 2144 MB. Not verified: the full image build, memory under load, and the deployed service; merging redeploys production and stays with the owner.

## 2026-12-01: Crawler defence, ported from juicebox-money#202 (R1)

- [x] R1a `src/lib/request-limits.ts` and `test/request-limits.test.ts` are byte-identical copies of juicebox-money's: per-client token bucket (burst 240, refill 4 per second, at most 10,000 tracked clients) keyed on Railway's `X-Real-IP`, and an in-flight gate of 8.
- [x] R1b A new `src/proxy.ts` calls `clientLimit` and does nothing else; its matcher skips `/_next/` and dotted asset paths.
- [x] R1c No route here renders images or fetches media per request, so only the bucket is wired.
- [x] R1d Repository checks, then a localhost burst: one client limited with 429, a second untouched.

## Plan refinement

- **Objective:** One client can no longer take most of this server, with the same rule, thresholds and file as juicebox-money#202 so every Railway web client is built the same way (owner, 2026-12-01); visitors, wallets, link-preview bots and search engines see no change at ordinary rates.
- **System fit:** Railway's edge reaches the container directly and does not rate limit, so the app's proxy is the only place a per-client rule can run; `src/lib/request-limits.ts` owns every threshold and the path exclusions, the proxy and routes only call it, and pages, other API routes and the container definition are unaffected.
- **Reuse and simplicity:** The module and its test are copied unchanged from juicebox-money rather than rewritten, with no dependency; the shared SDK is not the home for now by the owner's decision, and no route is gated that does not render images or fetch per-request media.
- **Evidence and unknowns:** Thresholds come from juicebox-money's measured page views (9 to 16 proxied requests each, about 0.13 req/s per idle tab) and are not re-measured here; Railway documents `X-Real-IP` as the client address, a missing or malformed value is not limited, and the buckets live in one process so more replicas multiply the allowance.
- **Verification:** The copied Vitest file, this repository's lint, typecheck, tests and build, and a localhost burst from two `X-Real-IP` values where the app can run without secrets; production behaviour is confirmed only after the owner merges, since merging redeploys.
- **Resource budget:** One copied module, one copied test, the proxy and gated routes, one pull request; replan only if this toolchain forces the module to differ from the other copies.

Review (R1, port): module and test are byte-identical to juicebox-money#202. Localhost standalone: 400 requests at 40 parallel from one address gave 244 answers of 200 and 156 of 429, a second address and static assets 200. No route is gated: none renders images or fetches media.

## 2026-12-01: Crawler defence, review fixes (R2)

- [x] R2a `clientLimit` is the only owner of path selection and counts everything except `/_next/static/`; the proxy has no matcher.
- [x] R2b `X-Real-IP` is validated with `net.isIP`; anything else is not limited.
- [x] R2c A turned-away answer is readable cross-origin (`Access-Control-Allow-Origin: *`, `Retry-After` exposed).
- [x] R2d No route is gated here; the gate changes arrive only through the shared module.

## Plan refinement

- **Objective:** Close the review's findings on the six crawler defence pull requests without changing the thresholds: no path shape escapes the per-client limit, malformed addresses are not bucketed, a turned-away answer is readable cross-origin, and a gated slot cannot be held by a client that has gone.
- **System fit:** `src/lib/request-limits.ts` stays the single owner and stays byte-identical across the six clients; the proxy loses its matcher so path selection has one home, and the indexer reads remain shared and uncancelled by any one visitor, as their owner requires.
- **Reuse and simplicity:** `net.isIP`, `AbortSignal.any` and `AbortSignal.timeout` from the platform replace hand-written parsing and timers; no dependency and no new file beyond the handler-level tests the review asked for.
- **Evidence and unknowns:** The reviewer's bypass URLs were confirmed against the old rule (any dotted path returned before counting); under the new rule a cold juicebox.money home view costs 22 counted requests (13 of them optimized images) and a project view 15, so 240 and 4 per second still hold; whether Railway's edge propagates a client disconnect to the container was not observed, so the 20 second limit is the backstop.
- **Verification:** The shared test now covers malformed addresses, every path shape through the real proxy, the absent matcher, CORS headers and abort; then each repository's checks, a localhost burst including the former bypass URLs, and CI where it exists.
- **Resource budget:** One pass over six branches with the module edited once and copied; replan only if a proxy without a matcher changes an existing route's behaviour.

Review (R2): the former bypass URLs answer 429 past the burst on a localhost standalone build while a second address and `/_next/static/` do not; a malformed `X-Real-IP` is not limited; the 429 carries the CORS headers. A cold page view costs 12 to 22 counted requests (measured on juicebox.money, revnet.money and metalog.money), so the thresholds are unchanged.

## 2026-12-01: Crawler defence, gate simplified (R3)

- [x] R3a The gate is a counter with try/finally: no timeout, no abort handling, no error conversion. `unlessAborted`, `gatedResponse` and `GATED_WORK_TIMEOUT_MS` are removed; R2d above is superseded.
- [x] R3b A caller already gone at admission is not started. Gated routes read the image body inside the gate and are otherwise as they were before the gate.

## Plan refinement

- **Objective:** The render gate bounds work again and does nothing else: at most 8 in flight, the rest get 503 with `Retry-After`, and every other answer and error is what the route gave before the gate existed.
- **System fit:** `src/lib/request-limits.ts` stays the single owner and byte-identical across the six clients; the gated routes keep only the wrapper and the body read, and the shared indexer reads are untouched.
- **Reuse and simplicity:** This removes code: the abort and deadline machinery added in R2 let upstream work outlive its slot and retained a timer per admission, so it is deleted rather than patched.
- **Evidence and unknowns:** A slot is now held for as long as the route's own upstream work takes even if the client has gone; from the code that is up to about 100 seconds for a card (two indexer reads at three 15 second attempts each, a 6 second logo fetch, the render) and about a minute for revnet-money's image route, while localhost runs with early disconnects freed all slots within 0.5 to 6.5 seconds.
- **Verification:** The shared test covers shedding, release after success and after a rethrown error, a slot held while a body is still streaming, and a pre-aborted caller; route-level tests cover the same per gated route; then each repository's checks, the gate burst on the two gated clients, and CI.
- **Resource budget:** One module edit copied to six branches and one push each; capping the worst-case hold belongs in the routes and is left for the owner to decide.
