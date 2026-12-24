# Developer onboarding for 2027

Hyawii (`HyawiiGithub`) and Simon (`TheSimonella`): start here for WP-3.6 and WP-5.2. For an active incident, use the [operator playbooks](./operator-incident-playbooks.md).

Verified against local source on 2026-12-08. Confirm each deployed revision separately. Paths below are relative to the named repository. Re-read its current contribution rules before changing it.

## First five minutes on your own machine

Prerequisites: Git, MongoDB, and a Node version supported by `AHDGame/package.json`. `AHDGame/CONTRIBUTING.md` recommends Node 20.19+ or 22.12+ and says CI uses Node 22. Allow extra time for the initial dependency install and world bootstrap.

```bash
git clone https://github.com/lakesidegamedev/AHDGame.git
cd AHDGame
git switch development
npm ci
cp .env.example .env.local
```

Before starting anything, edit `.env.local`:

- Point `MONGODB_URI` at your own local MongoDB. The example uses `mongodb://localhost:27017/a-house-divided`. Never use the live database for development.
- Set your own `AUTH_SECRET`, `ADMIN_REGISTRATION_KEY`, and `CRON_SECRET`. Keep them outside Git. `INTERNAL_API_KEY` is for server-side task scripts.
- Set `DISABLE_DEV_BACKGROUND=1` for a quiet server. It suppresses development auto-seeding and in-process cron jobs, but does not disable explicit CLI bootstrap commands.
- Check database selection: `MONGODB_DB` overrides `MONGO_DB_NAME`, which overrides the database in the URI. A copied override can silently select a different database.

For UI-only work, start with `npm run dev`. For a complete playable world on your own database, first run `npm run bootstrap:full`, then `npm run dev`. Open `http://localhost:3000` and register at `/register` with your local admin key. `npm run seed` installs only the US reference pack, not a complete world. Sources: `CONTRIBUTING.md`, `.env.example`, and the bootstrap script mapping in `package.json`.

Do not use reset as setup troubleshooting. The documented target check is `npm run reset-and-bootstrap -- --expect-db=my_local_world --check-target`; substitute your actual local database. Removing `--check-target` makes this destructive.

## A safe edit and validation loop

Read `AHDGame/CONTRIBUTING.md` and `AHDGame/AGENTS.md` first. Use a task branch from `development` and target `development`. New mechanics, balance changes, and schema changes need an issue first. Balance work needs deterministic rules/accounting tests and current read-only evidence. A world simulation is optional and requires a maintainer's explicit request.

Start with one isolated test file, from the AHDGame root:

```bash
npm run test:run -- src/lib/turn/processingLock.test.ts --maxWorkers=1 --isolate
```

This example tests lock decisions with fixtures. Substitute the specific test for your change; read its setup before running a database integration test. `test` is watch mode; `test:run` runs once. `vitest.config.ts` uses the Node environment, thread workers, `tests/setup.ts`, and isolation. Keep isolation enabled so mocks and module caches do not leak between files. An `.integration.test.ts` suffix alone does not establish database isolation.

Use tiered TypeScript evidence:

| Tier                      | Scope and action                                                                                                                                                                                                                                                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1: routine edit           | Focused behavior tests and lint on the touched source. Test success does not establish whole-project type safety.                                                                                                                                                                                                                                            |
| 2: bounded compiler check | Use an existing relevant package/project configuration when available. This AHDGame checkout has `tsconfig.json` and `tsconfig.build.json`; neither is a small domain check. If a task needs a temporary narrow config, review its include set and transitive imports first, preserve the root aliases/compiler options, and report its coverage explicitly. |
| 3: merge qualification    | Have the supervisor schedule full typecheck, verify, and build evidence as required. `tsconfig.build.json` excludes tests and scripts but still includes application source across domains; it is not a cheap substitute for a focused check.                                                                                                                |

On the shared production host, run only focused tests and targeted lint. Do not run full typecheck, full tests, `verify`, production builds, or large simulations directly, change `NODE_OPTIONS`, or increase heap limits. The current `typecheck` script already specifies a large heap; that is another reason to send it through the scheduler rather than copying it into a routine loop.

Supervisor queue template, with a registered worktree and a descriptive label:

```text
/root/bin/lakeside-check-queue enqueue --workdir <registered-worktree> --label <label> --priority normal -- npm run typecheck
/root/bin/lakeside-check-queue enqueue --workdir <registered-worktree> --label <label> --priority normal -- npm run verify
/root/bin/lakeside-check-queue enqueue --workdir <registered-worktree> --label <label> --priority normal -- npm run build
```

Request only checks relevant to the change and reuse passing evidence until its inputs change. The queue is for heavy validation. World simulations use the separate `simJobs` queue, whose production claim window is 03:00-08:00 America/New_York, and an isolated sandbox database. Sources: `/root/AGENTS.md`, its referenced `/root/.claude/CLAUDE.md`, and this assignment's stricter host execution contract.

## Codebase map by domain

All paths in this table are in AHDGame. Start at the host, follow its imports to the rules, and read the matching tests before editing.

| Domain                     | Starting points and responsibility                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Politics, bills, elections | `src/lib/billLifecycle.ts` dispatches US bills to `src/lib/turn/billLifecycle/engine.ts`. `src/lib/elections/resolution/electionResolution.ts` owns general election resolution; `src/lib/turn/electionResolution.ts` is a forwarder. The party, bills, and election adapters under `src/simulation/phases/registry/` show their turn dependencies.                                                                                                  |
| Economy and corporations   | `src/lib/turn/corporationTurn.ts` forwards to `src/lib/turn/corporation/index.ts`. Follow `src/lib/turn/corporation/producerMarketPhase.ts` into `src/lib/market/producerMarket/settlement.ts` for funded market execution, cash bindings, frozen inputs, and replayable receipts.                                                                                                                                                                   |
| ProducerMarket and NAPI    | `src/lib/market/producerMarket/rustBridge.ts` selects the backend. It attempts the enabled Linux x64 NAPI addon, then WASM, then reports no loaded backend. `rust/producer-market-napi/Cargo.toml` links the shared `producer-market-core`; `rust/producer-market-napi/src/lib.rs` exposes the Node bindings. Inspect backend and mode when comparing results or performance; a local optional addon miss does not establish the production backend. |
| Banking and settlement     | `src/lib/turn/bankingTurn.ts` coordinates bank work. `src/lib/banking/settlementJournal.ts` claims transition keys, applies guarded money legs, then projections, and records recovery progress. `src/lib/banking/health.ts` builds per-currency reconciliation and unfinished-settlement evidence.                                                                                                                                                  |
| Bonds and budget           | `src/lib/turn/bondTurn.ts` services coupons and principal with shared quote context. `src/lib/budget/fiscalYear.ts` coordinates fiscal calculations and settlement; the fiscal adapter gates year-boundary work.                                                                                                                                                                                                                                     |
| Turn engine                | `src/lib/turnSystem.ts`, `src/simulation/phases/turnPhaseRegistry.ts`, and `src/simulation/engine/turnPhaseRuntime.ts` own acquisition, orchestration, phase telemetry, timeouts, recovery, completion, and failure. See the sequence below.                                                                                                                                                                                                         |
| Data and seeds             | `src/lib/db/types/` defines persisted shapes. `src/lib/db/collections/` has established getters; `src/lib/db/repositories/` contains canonical typed handles for migrated collections. `src/lib/admin/seed/seedManifest.ts` classifies collection lifecycles; `src/lib/admin/seed/seedIndexes.ts` is the seed index entry point. CLI bootstrap is `scripts/world/bootstrap-full.ts`.                                                                 |
| Migrations                 | `src/lib/migrations/registry.ts` registers stable migration ids; `src/lib/migrations/runner.ts` records successful execution in `migrationsRun`. `scripts/run-migrations.ts` backs `migrate` and `migrate:dry-run`. Held and rollback entries are outside the automatic list and require explicit selection. Review each migration's dry-run implementation before using it.                                                                         |
| Retention                  | `src/lib/retention/policy.ts` defines archive/delete/downsample policies and protected history rows. `src/lib/retention/retention.ts` defaults to dry-run and requires successful archival before deletion. Retention is not an economy repair tool.                                                                                                                                                                                                 |
| Architecture ratchets      | `scripts/architecture/` contains contracts, including `apiReadProjections.test.ts`. `architecture:contracts` in `package.json` lists the broader gate, including seed/reset and turn projection tests. `scripts/ci/pr_governance.py` and `scripts/ci/staging-qualification.mjs` implement governance and qualification reuse, not game rules.                                                                                                        |

## Turn engine from admission to completion

The following is the registry's logical order, not a claim that every callback runs serially. Source: `src/simulation/phases/turnPhaseRegistry.ts` and its imported adapters.

1. Admission and lock acquisition in `src/lib/turnSystem.ts`: reject unsafe entry, honor pauses/holds, acquire the fenced lock, validate interrupted-turn evidence, and build context. Completed phases can be skipped during recovery; unsafe interrupted work can hold the turn for a person.
2. `expiredBannedShareholderCleanup`, then `inactiveShareholderShareRelease`: release shares before corporation work.
3. `resourceAndFinanceStart`: action/fund work, corporation processing, and dependent financial work. Follow `registry/resourceAndFinanceStart.ts` for the actual dependency barriers.
4. `financialTail`: share-price recomputation, board resolution, and bank solvency/supervision work.
5. `demographicsAndPartySetup`, then `billsCampaignsAndActivity`: turnout/party work, bill lifecycles, campaigns, and activity.
6. `electionResolutionAndGovernment`: party sweep and primaries, vote accumulation, timers/snapshots, general resolution, and government formation/confidence work. Preserve the final-vote-before-resolution dependency.
7. `electionCoverageAndSuccession`: election coverage, international organizations/alignment, and succession work.
8. `fiscalYearBoundary`: records a skip off the fiscal boundary.
9. `stateEffectsAndNationalAggregation`: policy/demographic/metric work and aggregation. The registry starts independent state work early where safe and invokes index funds inside state effects at the forex boundary. The later `indexFunds` adapter is consequently a no-op wrapper, not a second run.
10. `playerIncomeTax`, then `ledgerBalanceSnapshot` when its feature is enabled.
11. Back in `turnSystem.ts`: drain timed-out work before finalization, reconcile multiplayer federal budget invariants, determine completion status, persist the clock/log evidence and release the lock, with reporting/deferred work also managed by the processor.

The registry can start the political chain before resource work finishes and awaits it through shared promises; it also overlaps independent state work outside fiscal boundaries. Do not infer safety from the array position alone. Read the corresponding adapter and runtime before changing order or parallelism.

Production turns belong to the separate worker when `CRON_OWNER=worker`: `src/lib/turn/turnWorkerHandoff.ts` prevents inline execution in the web server. `src/app/api/cron/turn/route.ts` then returns a skipped response; the authenticated admin process route queues worker requests instead. A successful web cron response does not prove a turn advanced.

## Rules and common traps

- **Portable rules:** new or materially reworked formulas go in a neighboring `rules.ts` or `rules/`. Plain data in/out, injected RNG and turn/date, string ids. The shell owns DB, environment, time, network, notifications, and async work. See `AGENTS.md`.
- **Mongo access:** prefer the existing helper and follow its current ownership. `src/lib/db/repositories/corporations.ts` says direct `collection("corporations")` elsewhere is ratcheted out. Older contribution text allowing typed direct access is not permission to bypass a collection's migrated handle. Do not invent another repository layer.
- **Singleton reads:** use `_id: "current"` for game state. `src/lib/db/collections/gameState.ts` explains why an unfiltered `findOne({})` can return a different document.
- **Read projections:** `scripts/architecture/apiReadProjections.test.ts` ratchets unprojected fat-collection reads in player API routes, excluding admin/debug/cron subtrees. Turn projections have a separate contract at `src/simulation/engine/turnReadProjections.test.ts`. Project only needed fields; a necessary full read needs the documented `full-read(<collection>): <reason>` annotation. Do not raise a baseline to admit new debt.
- **Represented cash:** `src/lib/banking/rules/representedCashDelta.ts` rejects non-finite or numerically unrepresentable mutations. At a large stored balance, a small positive transfer can round away. Preserve guards, check matched results, and reconcile both legs; a requested amount is not proof cash moved. Use `src/lib/banking/representedCashDelta.atomic.test.ts` as an evidence starting point.
- **Numbers reconcile:** visible components must add up to the shared total, in the same units. Add reconciliation evidence when changing money, supply, demand, votes, or seats. This is a requirement in `AGENTS.md`, not UI polish.
- **Persisted state has a lifecycle:** new collections need manifest/index coverage; new fields need reset writes or explicit preservation reasons. A migration marker cannot reconstruct indexes after a reset.
- **Batch turn I/O:** avoid Mongo calls per row. Collect ids, project reads, batch writes, and measure changed turn work. Do not widen frozen architecture boundaries to hide a new violation.
- **Stage explicit files only:** never `git add .`. Inspect the diff and keep secrets, player data, generated output, and unrelated work out of the PR. In a read-only Git worker sandbox, the coordinator handles staging and commits.

## Promotion and hand-back discipline

Feature PRs squash into `development`. Promote directly `development -> main` using merge commits, never promotion squashes (the `staging` branch was removed on 2026-12-24). While a `development -> main` PR is open, freeze feature merges into development. The documented pre-merge query is:

```bash
gh pr list -R lakesidegamedev/AHDGame --base main --head development --state open
```

Required merge checks are `verify`, `dependency-review`, and `custom-rules`. Do not weaken protections or wait for unrelated advisory checks as though they were required gates. A hotfix or revert on main requires an immediate back-merge `main -> development` so the next promotion cannot resurrect the defect. Sources: the promotion doctrine in `/root/.claude/CLAUDE.md`, referenced by `/root/AGENTS.md`, and `AHDGame/CONTRIBUTING.md`.

`CONTRIBUTING.md` and `scripts/ci/pr_governance.py` name both incoming developers as maintainers who may merge their own PRs through GitHub's merge control once disclosure and checks pass. GitHub does not allow approving your own PR. This grants no authority over billing, DNS, or root infrastructure; see the [escalation boundary](./operator-incident-playbooks.md#6-escalation-boundaries).

## How the ops repositories fit

| Repository          | Role and verified deployment boundary                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LSGD-ops-dash`     | Historical/config-driven dashboard and MCP source. `README.md`, `package.json`, and `docs/SELF_HOSTING.md` describe `npm start`, `src/index.js`, the example health endpoint on loopback port 9724, and configuration layers. This is not sufficient evidence that the old checkout serves today's studio UI. The platform poller explicitly parks its old deployment row and notes remaining services. |
| `lakeside-ops`      | Canonical Keir and current studio operations source. `apps/web` owns the portal/dashboard; `apps/agent` the agent; `apps/cli`, `apps/desktop`, and `apps/ios` the clients. `README.md` distinguishes standalone from studio mode. The studio surface is `https://ops.lakesidegames.net` for tickets, kanban, scheduler, reports, and Keir.                                                              |
| `lakeside-platform` | Private fleet console at `https://console.lakesidegames.net`. `README.md` and `app/server.mjs` describe deployment, health, logs, service, and GitHub surfaces. `host/auto-deploy.sh` contains the target rows and `host/ahd-us-deploy.sh` the AHD deploy gates. Its default console listener is loopback port 9790; tests use 9791, not the serving listener.                                          |
| `ahd-docs`          | These onboarding/playbook pages and the engineering reference set; `README.md` describes the static site generator under `site-build/`. Player wiki source stays in AHDGame.                                                                                                                                                                                                                            |

The platform poller tracks AHD web from `main` and worker from `turn-worker/production`; only the worker release procedure moves that branch. It deploys the current ops web through pinned releases when `apps/web/` changes on lakeside-ops main. Keir has its own manually cut release train: `lakeside-ops/apps/agent/deploy/release.sh` manages `/opt/keir/current` and does not restart services itself. The platform console has its own main-tracking row. Changing source or merging a PR does not establish that all these runtimes changed.

For routine diagnosis, use authenticated Ops `/scheduler` and `/kanban`, and console `/`, `/history`, `/github`, and `/health`. The console's US reads do not grant US action authority. Keep tokens, environment contents, private allowlists, and raw player evidence in approved private channels; these pages name non-secret navigation and source contracts, not credentials. The platform README says error tracking is Sentry SaaS and GlitchTip was removed; older engineering references to GlitchTip or Railway describe earlier infrastructure.

## First contribution and handoff

Choose a scoped issue, reproduce it locally, follow its domain map, and attach focused evidence. For an AHDGame PR, generate the note with `npm run changelog:new -- "Title of the change"`; it now writes `content/changelog/unreleased/`. Keep the conflict disclosure and add `Affects:` for economy/turn work. The older [developer workflow](./developer-workflow.md) has useful context but its changelog destination and validation summaries predate these source contracts.

At handoff, record changed files, focused checks, actual provider/model identity, commit/PR state, and validation still owed. The coordinator must checkpoint source before leaving the task idle and then merge/rebase it or explicitly abandon and remove the worktree. A read-only Git worker reports the pending checkpoint instead of attempting Git mutations.

Related orientation: [repo operating map](./repo-operating-map.md) and [turn processor reference](./turn-processor-as-shipped.md). The latter's older strictly serial grouping, crash-consumption description, and fixed timeout summary must be checked against the current source described above.
