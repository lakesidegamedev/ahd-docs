# Operator incident playbooks

WP-5.1 handoff for Hyawii (`HyawiiGithub`) and Simon (`TheSimonella`). Verified against local source on 2026-12-08. Use the [onboarding map](./developer-onboarding-2027.md) for setup, domain entry points, and the shared validation queue.

Repository-relative paths below name the repository explicitly. These procedures describe current source contracts; confirm the deployed web and worker revisions before assuming that a newer recovery feature is live. Do not paste credentials or player data into public issues.

## Start every incident with evidence

1. Record UTC time, player-visible symptom, affected world/turn, first known bad revision, and whether the problem affects web, worker, or both. Preserve the last known good revision.
2. Open `https://console.lakesidegames.net`: Deployments (`/`) for live revisions and deploy stages, `/history` for recent changes, `/health` for host/service health, and `/github` for promotion/check status. Inspect the age of cached data and any failed reads.
3. For turn/economy diagnosis, use the read-only turndiag, engine, or gamestate tools available in your operator session. `/root/AGENTS.md` and its referenced operational doctrine describe these surfaces. If a tool errors or omits the needed evidence, use a scoped source/log read through an authorized surface; absence of a result is not proof of health.
4. Name an incident lead and record observations, decisions, action results, and the next step privately. Keep repair actions separate from diagnosis. Never use a reset/bootstrap or a live database experiment to see whether it fixes the symptom.

Source navigation: `lakeside-platform/README.md` describes console pages; `lakeside-ops/README.md` identifies the current Ops surface. This document does not authorize root infrastructure changes or bypass required checks.

## 1. Turn fails or stalls

1. Read `GET /api/game/turn/status` on the affected game origin. Record `currentTurn`, `isActive`, `isProcessing`, `processingTargetTurn`, `processingPhase`, `processingHeartbeatAt`, `pauseKind`, and `pauseReason`. The public response deliberately returns `processingPhaseStatuses: null`; inspect detailed statuses through authorized diagnostics rather than assuming they are absent from storage.
2. Compare with worker health, worker revision, recent turn logs, and errors. A queued admin request is not a completed turn. With `CRON_OWNER=worker`, the web cron route returns skipped, while the admin process route queues work and can return 503 for an offline worker.
3. Classify the condition before acting:

| Observation                                                    | Action                                                                                                                                 |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Phase/heartbeat advancing                                      | Let the current holder work. A long corporation phase alone does not justify a lock reset.                                             |
| `isActive` false                                               | Read the pause reason and establish whether it was manual or protective. Resolve the cause before resuming.                            |
| Timeout reported, heartbeat still fresh                        | Treat it as potentially draining writes. The timeout does not cancel its callback; do not start a second worker or clear its lock.     |
| Heartbeat stale or holder abandoned                            | Inspect crash evidence and whether recovery is already resuming the interrupted target. Completed phases must not be blindly repeated. |
| `processingHoldReason` present in authorized state diagnostics | Follow the held-turn procedure below. Neither a stale-lock reset nor waiting another 20 minutes releases this hold.                    |

4. If new turns would worsen the incident, use the authenticated admin stop action, `POST /api/admin/turn/stop`. It prevents new turns; it does not cancel writes already in flight. Preserve the phase evidence while you investigate.
5. For a held turn, read `GET /api/admin/turn/release-hold/preview` as an authenticated admin. Save its held step names, write counts/totals, and `previewToken` privately. An `unknown` trace is not proof that the step wrote nothing. Review each held step's status and actual writes, and repair partial effects with a reviewed, scoped procedure.
6. Only after establishing the repair outcome, call `POST /api/admin/turn/release-hold` with exactly the held names in `acknowledge`, the current `previewToken`, and the justified `mode`. `rerun` clears those steps for execution; `mark-done` records them as completed by the operator. Rerunning a step that wrote or has unknown evidence also requires `confirmRepaired: true`. A 409 means refresh the evidence; do not forge the token or erase the hold fields.
7. For an ordinary stale lock without a hold, use `POST /api/admin/turn/reset-lock` only after confirming the old holder cannot still write. The route refuses a healthy lock, compares the observed lock fields, and preserves next-turn recovery evidence when needed. Respect a 409 and re-read. Never update `isProcessing` directly in Mongo to bypass these safeguards.
8. When the cause is resolved, use `POST /api/admin/turn/start` if the system was paused. If a deliberate manual retry is needed, use the authenticated single-turn admin process action, `POST /api/admin/turn/process`, and inspect its outcome before requesting more. Under worker ownership it queues work; do not use repeated web cron requests as recovery.
9. Close only after the target completes or its incomplete state is explicitly accounted for, the clock and lock agree, no held steps remain, and the next scheduled turn behaves normally. If money work was interrupted, also complete playbook 4.

Sources in AHDGame: `src/app/api/game/turn/status/route.ts`; `src/lib/turn/processingLock.ts`; `src/lib/turn/turnWorkerHandoff.ts`; `src/lib/turnSystem.ts`; `src/simulation/engine/turnPhaseRuntime.ts`; and `src/app/api/admin/turn/` routes `stop`, `start`, `process`, `reset-lock`, `release-hold`, and `release-hold/preview`.

The stale heartbeat threshold is 20 minutes, heartbeat interval 30 seconds, and an abandoned holder is immediately stale. The default phase timeout is 4 minutes, configurable through `TURN_PHASE_TIMEOUT_MS` within the source bounds; `corporationTurn` has a separate 15-minute limit. These constants are diagnostic context, not instructions to increase limits. Current recovery resumes interrupted turns and can hold unsafe work for repair; the older [turn reference](./turn-processor-as-shipped.md) describes an earlier consume-and-skip recovery model.

## 2. Deploy gets stuck or held

1. In console Deployments, identify the exact target row, desired commit, running commit, current stage, and reported reason. AHD web and worker are separate rows; Ops web, Keir, and the console also have different release paths.
2. Open `/github` and verify whether the change reached `development`, `staging`, and `main`. If a `development -> staging` promotion is open, freeze feature merges into development. Finish each hop sequentially using the required checks before starting the next.
3. For an AHD deploy hold, read the current plan and bounded logs through the console. `lakeside-platform/host/ahd-us-deploy.sh` is authoritative when its README summary differs. Common reasons:

| Reason                                                  | Next step                                                                                                                                                                                                             |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Required checks pending/red/unknown                     | Resolve the named check or API-read failure. The script reads required contexts from the main ruleset; missing `verify` cannot pass. It does not wait on every advisory check.                                        |
| Running commit is not an ancestor of target             | Find the live-only hotfix and restore ancestry through reviewed merges. Do not force the target over it.                                                                                                              |
| Busy build/deploy lock or unsafe worker window          | Inspect the active job and wait for its safe window. Worker timing is calculated relative to the configured turn minute and avoids sub-hour cron ticks; use the script's reason rather than a fixed wall-clock guess. |
| No worker running                                       | Treat as deliberate maintenance until established otherwise. The deployer refuses to start a missing worker automatically.                                                                                            |
| Cannot read game state, turn lock busy, or paused state | Diagnose turn/worker state using playbook 1. Do not clear the lock just to make a deploy eligible.                                                                                                                    |
| Dry-run mode                                            | Ask the deployment owner to review activation. Do not edit the live mode switch as routine troubleshooting.                                                                                                           |

4. If build, ship, or swap actually failed, preserve the failing stage and commit. The deployer verifies the new runtime and attempts the prior image on verification failure. Confirm whether rollback succeeded before requesting another attempt.
5. Distinguish source from activation. AHD web tracks `main`; the worker tracks `turn-worker/production`, moved by its dedicated release procedure. Ops web follows lakeside-ops main changes under `apps/web/` through pinned releases. Keir is a separate manual release train and its release script does not restart services. Do not assume a source pull updates any of these runtimes.
6. Use an allowlisted retry only after the cause is resolved and deployment authority is established. The console's US reads are read-only and US action requests are refused. Do not substitute root shell commands for a refused action.
7. Verify `/api/health`, actual web and worker revisions, worker stability, the affected user flow, and turn progress. A green merge or successful build alone is insufficient.

Sources: `lakeside-platform/host/auto-deploy.sh`, `host/ahd-us-deploy.sh`, and `README.md`; `lakeside-ops/apps/agent/deploy/release.sh` and `docs/INSTALL.md`. No builds or deployment actions are part of documentation verification.

## 3. Emergency revert or hotfix, then back-merge

1. Identify the bad revision and affected runtime. Preserve evidence and choose a source revert for a known regression or a minimal hotfix for a defect that cannot safely be reverted. Check schema compatibility: reverting code does not undo a migration or refund settled money.
2. Apply containment from playbook 1 or 4 if necessary. Prefer the normal development promotion route when it meets the incident's urgency. If an emergency must land on main, use a reviewed PR and the same required checks, not a direct push or protection bypass.
3. Add a reproduction and the smallest meaningful regression test. Create the AHDGame changelog note with `npm run changelog:new -- "Title of the change"`, preserve conflict disclosure, and explain affected players and data compatibility.
4. Have the responsible maintainer merge through GitHub after `verify`, `dependency-review`, and `custom-rules` pass. Feature work normally squashes into development; permanent-branch promotions and back-merges preserve ancestry with merge commits.
5. Immediately open and complete the back-merge chain `main -> staging -> development`, carrying the emergency change through staging into development. Keep checks green and inspect conflict resolutions so the next forward promotion cannot reintroduce the defect. Treat this as part of incident recovery, not optional later cleanup.
6. Verify the web and worker live revisions separately after the authorized release flow runs. If an operational image rollback was used for containment, reconcile the source branches as well; an image change does not repair branch history.
7. Close with the fix/revert PR, both back-merge results, focused evidence, deployment outcome, and any separate data-repair work still open.

Sources: `AHDGame/CONTRIBUTING.md`, `AHDGame/AGENTS.md`, and `/root/.claude/CLAUDE.md` promotion doctrine referenced by `/root/AGENTS.md`. Do not squash `development -> staging -> main` promotions or merge both forward hops in parallel.

## 4. Live economy, balance, or settlement anomaly

1. Record the turn, currency, affected product, expected amount, observed amount, and read timestamp. Compare the shared API total with its displayed rows. Keep account identifiers and raw evidence private. Determine whether this is display drift, an unfinished settlement, or a rules outcome before moving money.
2. Read authenticated `GET /api/admin/banking/health`. It reports per-currency pointer/cash/reserve evidence, product counters, and unfinished settlements, even when private banking is disabled. Compare this with read-only engine/gamestate observations; a completed turn or balanced shadow ledger alone does not establish correct customer balances.
3. If damage can continue, choose the narrowest understood containment. `POST /api/admin/turn/stop` stops new turns. `POST /api/admin/turn/toggle-player-transfers` toggles direct player/party transfer blocking; read `playerTransfersPaused` first, perform one action, then confirm the returned value. Blind retries of a toggle can undo containment. Corporation-action pauses are not a universal stop for money servicing.
4. Follow the relevant source path: bank transition keys and projections in `src/lib/banking/settlementJournal.ts`; funded producer receipts in `src/lib/market/producerMarket/settlement.ts`; coupon/principal settlement in `src/lib/turn/bondTurn.ts`; fiscal state in `src/lib/budget/fiscalYear.ts`. Check partial/applied/replayed/rejected outcomes and both sides of each transfer.
5. Check numerical representability, not just requested values. `src/lib/banking/rules/representedCashDelta.ts` guards against non-finite or rounded-away deltas. Preserve those guards and investigate an unmatched mutation; do not force the update or invent a balancing credit.
6. Reproduce the smallest case with deterministic rules/accounting fixtures on isolated data. For balance changes, open the required issue and attach live read-only evidence. Use the shared scheduler for owed full validation; do not launch a world simulation unless the maintainer explicitly requests one.
7. Prepare a reviewed, bounded repair with exact selection, expected before/after totals, replay/idempotency behavior, and rollback limits. Escalate ambiguous partial writes or irreversible player effects. Do not rerun an entire money phase, delete journal keys, force migrations, or run seeds/reset against the live world as a shortcut.
8. Apply only the authorized repair, re-read both sides and totals per currency, and verify unfinished settlement counts/age. Resume the intended controls once the cause is fixed, then watch the next relevant settlement/turn. Record any residual debt or pending claims explicitly.

Sources in AHDGame: the files above; `src/app/api/admin/banking/health/route.ts`; `src/lib/banking/health.ts`; `src/app/api/admin/turn/toggle-player-transfers/route.ts`; and the reconciliation/balance-change requirements in `AGENTS.md` and `CONTRIBUTING.md`.

Retention is not a repair: `src/lib/retention/policy.ts` protects history needed for balance and cost basis, and `src/lib/retention/retention.ts` archives before deletion. Preserve forensic evidence during the incident.

## 5. CI ratchet, custom-rules, or changelog block

1. Read the exact failing job, file, and current PR revision. Separate a code defect, governance disclosure/approval, invalid changelog metadata, and infrastructure failure. Do not edit baselines or rerun heavy checks until the reason is known.
2. For an architecture ratchet, fix the new violation. Route reads need projections; migrated collections need their canonical handles; persisted state needs lifecycle/reset/index coverage; portable rules cannot import ambient server dependencies. Run the specific relevant test with one worker before requesting the wider gate. `apiReadProjections` and turn projection contracts have different scopes.
3. For comment ratchets, shorten or clarify the code comments. `npm run comment:ratchet:lower` is for lowering debt after cleanup, not approving new debt. Do not regenerate frozen boundaries to make a failure disappear.
4. For `custom-rules`, inspect both `.github/semgrep.yml` and `scripts/ci/pr_governance.py` in AHDGame. Fix a security rule hit rather than suppressing it. For disclosure, restore the template's conflict section with exactly one box ticked and the required `Affects:` line for economy/turn changes.
5. Resolve approval requirements on the actual revision. Other contributors' economy/turn and CI/governance changes need the maintainer evidence specified by the governance script. Hyawii and Simon can merge their own PRs after disclosure and required checks; they cannot approve their own PR. A later economy change can invalidate prior approval. Never manufacture a maintainer approval comment.
6. For changelog failures, use `npm run changelog:new -- "Title of the change"` and inspect the generated note under `content/changelog/unreleased/`. Allowed badges are `major`, `minor`, `patch`, `hotfix`; areas are `backend`, `frontend`, `fullstack`, `engine`. Use free-text `tags` for other descriptors. Run `npm run changelog:check` after correcting the note. PR notes carry no release version.
7. If a promotion reuse decision is the issue, inspect `scripts/ci/staging-qualification.mjs` and the relevant Actions evidence. Do not fake a qualification receipt or weaken required checks. Keep the promote head frozen while the development-to-staging PR is open.
8. Attach focused evidence and have the supervisor queue full validation still required. Merge only when the required GitHub statuses pass; local checks do not replace them. If billing or organization access prevents a required check from running, escalate under playbook 6.

Sources in AHDGame: `CONTRIBUTING.md`, `AGENTS.md`, `package.json`, `scripts/ci/pr_governance.py`, `scripts/ci/staging-qualification.mjs`, `scripts/changelog/new-entry.ts`, and `scripts/changelog/check-entries.ts`.

## 6. Escalation boundaries

The task's ownership handoff gives Hyawii and Simon application/ops-stack responsibility. The verified repository governance names their GitHub accounts as developer maintainers. It does not prove access to a provider account or transfer original-owner authority over billing, registrar/DNS, or root VPS infrastructure.

| Scope                      | Hyawii and Simon                                                                                                                                                             | Escalate to original owner                                                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| AHDGame                    | Diagnose, implement, review, maintain disclosures/tests, coordinate promotions/back-merges and incident evidence within granted access.                                      | Ambiguous irreversible player impact, unavailable credentials, or an action beyond granted authority.                               |
| Ops application stack      | Maintain lakeside-ops, LSGD-ops-dash components, lakeside-platform application code, and ahd-docs; use approved authenticated diagnostics and authorized release procedures. | Root host changes, privileged allowlist expansion, or missing production access. Application ownership alone is not root authority. |
| Billing/provider ownership | Gather the failing check/provider status and describe the blocked outcome.                                                                                                   | Payment methods, subscriptions, organization billing, paid capacity/builds, and account ownership.                                  |
| Registrar and DNS          | Identify the failing hostname and observed symptom without changing routing.                                                                                                 | Registrar transfer, nameserver/DNS changes, domain renewal, and ownership verification.                                             |
| Root VPS infrastructure    | Use read-only health/log evidence through granted surfaces.                                                                                                                  | Root SSH, firewall/ports, host networking, storage, OS/systemd infrastructure, and cross-host access changes.                       |

1. Contain only within your existing authority and preserve current evidence. Do not create another privileged path when a console or API refuses an action.
2. Send one private escalation containing impact, UTC onset, affected revision/turn, verified observations, containment already applied, and the exact owner decision/action needed. Never include secret values or raw player data in public trackers.
3. Keep a recoverable artifact and a named next step under the incident/task owner. If billing blocks CI, leave the gate blocked rather than declaring success from local tests.
4. After the owner action, verify the original symptom and the specific affected service, then finish the source/branch and data follow-up. Record what remains open.
