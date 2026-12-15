# pkp-e2e — Repository Guide

A high-level map of the [pkp-e2e](https://github.com/pkp/e2e) repository: what each area is for, where the reports live, and how to read them.

*Snapshot as of 12 December 2026 (updated from 5 December: new pkp-lib session that triages pkp/pkp-lib's issues and files `pkp-lib-…` issues here; the repos moved to `pkp/e2e` and `pkp/e2e-sec`). The repo is maintained by AI agents and changes daily, so counts and file names will drift. The structure described here is stable.*

---

## What this repository is

pkp-e2e is the single home of the end-to-end (e2e) testing campaign for **OJS, OMP and OPS**. It holds four kinds of content:

1. **Specs**: plain-language descriptions of how each product feature behaves.
2. **Tests**: Playwright test suites that check that behavior against the real applications.
3. **Reports and issues**: write-ups of defects and regressions found along the way.
4. **Process and tracking docs**: the rules the AI agents follow and the live state of the work.

Nothing test-related lives in the application repositories themselves. The suites run from this repo against separate checkouts of the apps.

**Not a place to report bugs yourself.** The issues here are written by the AI agents. A person who finds a bug reports it on [pkp/pkp-lib](https://github.com/pkp/pkp-lib/issues) as usual, even when an issue here already describes it (a link to that issue is welcome).

On GitHub the repo is `pkp/e2e` and its private companion `pkp/e2e-sec` (until 7 December 2026 they were `jardakotesovec/pkp-e2e` and `jardakotesovec/pkp-e2e-sec`; old links redirect). The docs still call it "pkp-e2e".

### Who maintains it

The work is done by a resident AI QA agent running scheduled sessions:

| Session | When | What it does |
|---|---|---|
| **Upstream session** | Weekdays, midday | Reads new commits on the apps' `main` (and `stable-3_5_0` and `ore`), files confirmed regressions as issues assigned to the developer who made the change, keeps the suite in step with app changes. On Mondays its summary also gives the weekly regression count. |
| **Housekeeping session** | Weekdays, 05:00 (Prague time) | Works through the backlog, builds or revises features, writes spec defects up as issue reports. |
| **pkp-lib session** | On request ("run the pkp-lib triage") or on a schedule, short runs | Reads pkp/pkp-lib's open issues (each twice, by two independent readers), decides which are bugs and where they still show, and gives each bug that still matters an issue here. It writes nothing on pkp/pkp-lib except the "Related to" link between the two issues; the labels and comments it *would* add are listed in its tracking file. Rules: `docs/process/LIB-TRIAGE.md`. |

The agent also takes on-request work from the team on Mattermost:

| Request | What it produces |
|---|---|
| **PR review**: an app PR shared with a request to check it before merging | A companion branch in this repo, named like the app PR, and one review file per PR in `docs/reports/pr-review/` if it finds problems. Each round ends with one closing message in the Mattermost thread: what is still outstanding, open questions, what was settled and the test results. |
| **Plugin review**: a `pkp/plugin-gallery` PR (a new third-party plugin or release) shared with a request to review it | A private review report. The plugin's code only runs inside the plugin sandbox (see `sandbox/` below), and the report is kept out of this repo. |
| **Build-out**: a request such as "start the build-out for 3.5 for 3 specs" | Specs and tests for those features on a stable version, in its folder under `lines/` (see below). |

Up to three agent sessions can run at once, each in its own copy ("slot") of the repo.

### The `ore` version (temporary, OJS only)

The ORE project runs OJS in production from an `ore` branch of pkp/ojs, pkp/pkp-lib and pkp/ui-library until OJS 3.6 is released. Its OJS specs and tests live in the folder **`lines/ore/`** (until 12 November 2026 they were on a separate `ore` branch of this repo, now gone). The folder only receives the changes the team ports to `ore`, and nothing new is built for it. The upstream session reads `ore` daily after `main`; its suite runs every night and on every push and PR to pkp/ojs `ore`. Regressions found only on `ore` get an issue named `…-ore.md` in `docs/issues/` rather than a spec entry. Everything about `ore` is removed once ORE moves to 3.6. Details: `docs/process/MAINTENANCE.md` ("The ore version").

---

## The big picture

```
pkp-e2e/
├── docs/          ← Start here. Everything a human reads.
│   ├── specs/       What each feature does (U01–U76)
│   ├── issues/      Defects and regressions written up for the team (one file per GitHub issue)
│   ├── reports/     Research write-ups and open PR reviews
│   ├── tracking/    Live status: progress, CI health, backlog
│   └── process/     The rulebook the agents follow
├── lines/         ← Specs and tests for stable versions (3.5, ore)
├── apps/          ← Per-app test suites (ojs / omp / ops)
├── shared/        ← Code shared by all three apps' tests
├── configs/       ← One Playwright config per app
├── bin/           ← Helper scripts (npm run …)
├── sandbox/       ← Locked-down environment for running third-party plugins
└── .github/       ← CI workflows
```

Most people only need `docs/`. The other folders are the test machinery. Everything at the top level describes the apps' `main`; stable versions have their own copies under `lines/`.

---

## The areas

### `docs/specs/`: the features

**What it is:** One spec per feature, numbered **U01 to U76** (for example `U01-login-and-sessions.md`, `U21-submission-wizard.md`, `U51-subscriptions.md`). Each spec covers that feature across all three apps.

**Use it to:** Understand how a feature is supposed to work, what's been tested, and what's known to be broken.

**Inside each spec:**
- **Purpose, Actors & permissions, Fields & validation, Rules & state**: how the feature works.
- **Canonical scenarios**: the scenarios a tester can act out (these map 1:1 to the automated tests).
- **Findings register**: the most useful section for QA. It lists every problem found:
  - 🐞 defect
  - ❓ needs a product decision
  - ✅ intended difference between apps
- **Footnotes and Reference**: evidence and code locations. You can usually skip these.

**Reading tip:** `docs/specs/GLOSSARY.md` → *"Reading a spec"* explains the markers (⚠, `{OJS OMP}` badges, `A1`/`OMP2` IDs).

---

### `docs/issues/`: defect write-ups for the team

**What it is:** The largest folder. Each file is one problem written up for developers and filed as a GitHub issue on pkp-e2e. Everything broken is written up here, whichever session found it. There are three kinds, named differently.

**Spec defects** come from a spec's Findings register and are named `U<feature>-<entry>-<short-description>.md`

| Part | Meaning | Example |
|---|---|---|
| `U01` | The feature/spec it belongs to | U01 = Login & sessions |
| `A10` | The register entry in that spec. `A` = all apps; `OJS1`, `OMP2`, `OPS1` = one app only | `A10` |
| slug | What goes wrong | `edit-user-hides-clears-change-password` |

So `U01-A10-edit-user-hides-clears-change-password.md` is entry A10 in the Login & sessions spec.

**Regressions** the upstream session confirmed in an app change (including a fix that missed part of its issue, or a problem a merged PR still carries) are named by date like the old reports: `<date>-<repo>-<PR or issue number>.md`, with a short slug added for a second finding of the same change, and `-ore` or `-stable-3_5_0` at the end when only that version has it. For example `2026-12-04-pkp-lib-13905.md`. Each is filed the same day, assigned to the developer who made the change, and its link posted to the team asking for a ruling. A team member can rule in a comment on the issue.

**Bugs from pkp/pkp-lib** that the pkp-lib session confirmed are named `pkp-lib-<issue number>-<slug>.md`, for example `pkp-lib-13557-similar-articles-search-repeated.md` (a letter after the number, like `13731a`, when one pkp-lib issue holds several faults). They have no spec entry; their header names the pkp-lib issue as "this report's origin", and the two issues are linked under Relationships on GitHub. On GitHub they carry the label `from pkp-lib`, plus `not walked` when the fault was confirmed only in the code, and `has-pr` or `close-candidate` when those apply.

**Every issue starts with the same header**, so you can triage from the top:
- **Severity**: critical / high / medium / low
- **Effort**: small / medium / large
- **Kind**: regression / intention gap / defect
- **Affects**: which apps on `main`, 3.5, 3.4, 3.3
- **Introduced**: the commit or PR that caused it, if traced
- **Tracked in**: link back to the spec entry

This is followed by **Summary**, **Impact**, **Steps** (to reproduce), **Cause**, **Proposed fix** and **Evidence**. The Summary alone should tell you whether it matters.

**Lifecycle:** The file is deleted when the GitHub issue closes. Closed issues live on in git history.

**To find issues for a feature:** filter by prefix, for example everything starting `U21-` for the submission wizard. The regressions are the files starting with a date (`2026-…`); the newest are what needs attention now. Bugs brought over from pkp/pkp-lib start with `pkp-lib-`.

**Not here: security faults.** Anything that could be a security weakness, on any branch, is never written up here. It becomes a finding in the private repo `pkp/e2e-sec`, with its GitHub issue on that repo's own tracker.

---

### `docs/reports/`: research write-ups and PR reviews

**What it is:** Research write-ups the maintainer asked for, such as performance rounds or flaky-test investigations. Nothing that is broken lives here any more: since 4 December 2026 regressions are filed as issues in `docs/issues/` (see above), and the older regression reports were moved there.

**Naming:** `<date>-<short-description>.md`, for example `2026-09-15-flake-investigation.md`. Some entries are `.patch` files (proposed code fixes) or kept probe scripts.

`pr-review/` holds one file per review of an app PR that isn't merged yet (from a PR review, or a developer's PR that fails the suite), named `<date>-<repo>-<PR number>.md`, with its own `img/`. It is shorter than an issue, since its reader wrote the code, and holds only the current round's open items. At the merge the file is deleted; a problem the merged code still has is filed as a regression issue in `docs/issues/`.

**The weekly count:** `docs/tracking/regression-metrics.md` counts, week by week, the open, closed and new regressions (the date-named issues) and write-ups (the top level of `docs/reports/`), with where each closed one went.

**Issues vs reports in one line:** *issues* are everything broken: spec defects and the regressions that need the team's attention now. *Reports* are research.

**Not here: plugin review reports.** Reviews of third-party plugins for the Plugin Gallery are private until the plugin's author has fixed what was found. They live in the private repo `pkp/e2e-sec` under `plugin-reviews/<product>-<version>.md`, and are posted in the requester's Mattermost thread. Nothing about a reviewed plugin appears in this repo, the gallery PR, or anywhere public. Ask a maintainer for access.

---

### `docs/tracking/`: live status

The dashboard of the campaign. These files only hold what's open; resolved items are removed. The exceptions are `regression-metrics.md`, whose weekly rows are kept as history, and `pkp-lib-triage.md`, which keeps a row for every open pkp-lib issue the pkp-lib session has read, whatever the outcome (a row goes when its issue closes).

| File | Use it to answer… |
|---|---|
| `PROGRESS.md` | What's the status of each feature? (one row per U-number: scenarios, done/pending, defect counts, latest notes). The banner at the top says the current mode. |
| `PROGRESS-stable-3_5_0.md` | Which features have been built for 3.5 so far? (the same kind of row per feature, in build order; also the queue of the 3.5 build-out) |
| `FEATURE-MAP.md` | What screens and behaviors does each of the 76 features cover? |
| `ci-triage.md` | Is this CI failure already known? Check here **first** before calling a red build new. |
| `upstream-sync.md` / `upstream-sync-stable-3_5_0.md` / `upstream-sync-ore.md` | Which app commits has the suite been checked against (on `main`, the 3.5 line and `ore`)? |
| `assignments.md` | Who on the team should take each open issue? |
| `app-changes.md` | Which app bugs do the tests work around? |
| `incidentals.md` | Things noticed in passing on another feature, waiting to be folded into a spec. |
| `regression-metrics.md` | How many regressions were open, closed and new each week, and what closed them? (one row per week, kept as history; `npm run regressions` produces it) |
| `pkp-lib-triage.md` | Which of the issues open on pkp/pkp-lib are real bugs, and what happened to each? (the pkp-lib session's file: bug or not, where it still shows on `main`, 3.5, 3.4 and 3.3, its outcome such as filed, linked or close-candidate, the pkp-e2e issue tracking it, and the labels and comment it would leave on pkp-lib). `pkp-lib-triage-first-pass.md` is the earlier quick read of 5 November 2026, kept until the new pass is through. |
| `coverage-revision/` | Working notes while a shipped feature's coverage is being revised (one file per feature, deleted when the revision closes). |
| `friction.md` | What slowed the agents down (process feedback). |
| `parity-ledger.md` | Evidence that test data matches what a real user would create. |
| `UNASSIGNED.md` and `atlas/` | The full inventory of every screen, route, API, email and so on in the apps, and anything no spec has claimed yet. |

---

### `docs/process/`: the rulebook

How the agents work. You rarely need this unless you're reviewing or changing the process.

| File | What it defines |
|---|---|
| `RUNBOOK.md` | The main loop: how a feature goes from nothing to a verified spec with passing tests, and where each finding goes. |
| `MAINTENANCE.md` | What the scheduled sessions do day to day (upstream sync, housekeeping, PR reviews, Mattermost norms). |
| `LIB-TRIAGE.md` | How the pkp-lib session reads pkp/pkp-lib's issues, decides what is a bug, and what each bug gets. |
| `VERSIONS.md` | How a stable version gets its own specs and tests in `lines/`, and how they are kept in step with `main`. |
| `TEMPLATE.md` | How a spec is written. |
| `REPORT.md` | How issues and reports are written, including the **severity and effort scales**. |
| `PRINCIPLES.md` | The rules every test follows. |
| `harness.md`, `patterns.md`, `scenarios.md`, `users.md` | How the test harness works, coding conventions, test data and the seeded user accounts. `harness.md` and `patterns.md` open with "Start here", naming the sections worth reading; the rest is reference. |
| `dataset.md` | PKP's default test dataset; issue reproduction steps start from it. |
| `briefs/` | Prompt templates for each type of sub-agent (spec author, test author, issue writer, the plugin reviewers `plugin-read` and `plugin-drive`, the pkp-lib readers `lib-read` and `lib-judge`, and `version.md`, the block added for work on a stable version). |

---

### `apps/`, `shared/`, `configs/`: the test code

| Folder | What's in it |
|---|---|
| `apps/ojs/`, `apps/omp/`, `apps/ops/` | Each app's Playwright tests (`playwright/tests/U01-…spec.js`, one per feature, named to match the specs) plus page objects and PHP "overlays" that add a test-data API to the app. |
| `shared/playwright/` | Harness code shared by all three apps: setup, reset, email checking (Mailpit), test data builders, and `checks/` (small scripts the agents kept as evidence for findings). |
| `shared/php/` | PHP test-seeding classes copied into the app checkout. |
| `configs/` | One Playwright config per app. |

The test file names follow the spec numbers, so `apps/ojs/playwright/tests/U21-submission-wizard.spec.js` tests what `docs/specs/U21-submission-wizard.md` describes.

---

### `lines/`: stable versions

**What it is:** One folder per stable version the campaign covers, named like its branch. Each holds whole copies of what describes or drives the product on that version: specs, glossary, tests, page objects, test data code and a Playwright config. The process docs, tooling, issue reports and tracking files exist once at the top level and are shared.

| Folder | What it holds |
|---|---|
| `lines/stable-3_5_0/` | OJS, OMP and OPS on 3.5, built feature by feature (started 11 November 2026). A feature not in the folder has not been built for 3.5 yet; `docs/tracking/PROGRESS-stable-3_5_0.md` says which are done. |
| `lines/ore/` | OJS on the temporary `ore` branch, every feature (see "The `ore` version" above). |

**How it's kept:** A version's specs follow the changes ported to it and corrections found on `main`, but no new bugs are hunted there. Its findings register is a copy of `main`'s kept true for the version, not a second place to collect bugs. Future versions (3.6 on) get their folder copied whole on the day the stable branch is cut. Details: `docs/process/VERSIONS.md`.

`docs/specs/lines/` holds leftover notes from the pilot, deleted once the feature they describe is built.

---

### `sandbox/`: the plugin sandbox

**What it is:** A locked-down environment, on the agents' VM only, where a third-party plugin's code is installed and exercised during a plugin review. It was added on 12 October 2026. The plugin never runs in the normal test checkouts or as the agent's own user.

**How it's contained:**
- A rootless Podman pod owned by a separate user with no credentials and no login, running OJS on `stable-3_5_0` with PKP's test dataset.
- Every outbound network request from the pod is logged and dropped, unless the person who asked for the review allowed a specific host.
- Its own disk, memory and CPU limits. Only one review can use it at a time.

**What's in it:**

| Path | Purpose |
|---|---|
| `pod.sh` | Starts and stops the pod, takes file and database snapshots, collects logs. |
| `images/` | Container definitions for the PHP app and a DNS logger that records lookups and answers none. |
| `vm/` | One-time root setup on the VM: sandbox user, firewall rule, egress helper, dispatcher. |
| `drive-guard.js` | Keeps the review's browser on the pod; any other site it tries to reach is blocked and logged. |
| `canary/probe.php` | A harmless stand-in plugin that tries every way out; re-run it after any sandbox change to prove the walls hold. |

**How a plugin review flows:** `bin/plugin-fetch.js` downloads the package and checks it against its source (integrity) → an agent reads the code and decides "run" or "do not run" → `bin/plugin-sandbox.js` stages the plugin and an agent drives it in the sandbox → a private report goes to `pkp-e2e-sec`. Full details are in `docs/process/MAINTENANCE.md` ("Plugin review") and `docs/process/harness.md` ("The plugin sandbox").

**Do you need it?** Only if you're reviewing plugins or changing the sandbox. It plays no part in the OJS/OMP/OPS test suites or the issue reports.

---

### `bin/` and `.github/`: tooling and CI

- **`bin/`**: scripts behind the `npm run` commands (fetching app checkouts, mounting the PHP overlays, running suites, CI helpers), plus `plugin-fetch.js` and `plugin-sandbox.js` for plugin reviews.
- **`bin/`** also has `line-cut.js`, which copies features into a version's folder under `lines/`, and `lib-triage.mjs` (`npm run lib-triage`), the pkp-lib session's queue.
- **`.github/workflows/e2e.yml`**: runs all three suites on push, on pull requests to `main`, and **nightly** (the nightly also runs the `ore` suite). `run-app.yml` is the reusable job that the app repos (`pkp/ojs`, `pkp/omp`, `pkp/ops`) also call on their own pushes; it can run a version's suite from `lines/`.
- **`.github/workflows/e2e-matrix.yml`**: once a day, runs `main`'s suites on the other PHP and database combinations PKP tests on (PHP 8.2; MySQL 8.0, MariaDB 10.11). Everything else runs on PHP 8.3 with PostgreSQL. Failures seen only there have their own section in `ci-triage.md`; details in `docs/process/MAINTENANCE.md` ("The configurations run").
- **CI artifacts:** failed or flaky runs upload Playwright results and server logs to the GitHub Actions run (`playwright-artifacts-<app>-<shard>`).

---

## Quick reference: "I want to…"

| I want to… | Go to |
|---|---|
| Understand how a feature works | `docs/specs/U##-….md` |
| See every known problem with a feature | The spec's **Findings register** section |
| Find issues ready for developers | `docs/issues/` (filter by `U##-` prefix) |
| See what needs attention right now | The date-named regression files in `docs/issues/` (newest first) |
| Read a research write-up | `docs/reports/` |
| Check overall progress | `docs/tracking/PROGRESS.md` |
| See what's built for 3.5 | `docs/tracking/PROGRESS-stable-3_5_0.md` and `lines/stable-3_5_0/` |
| Know whether a CI failure is already known | `docs/tracking/ci-triage.md` |
| Find who should own an issue | `docs/tracking/assignments.md` |
| See the weekly regression count | `docs/tracking/regression-metrics.md` |
| See what the agents made of a pkp/pkp-lib issue | `docs/tracking/pkp-lib-triage.md` (and `docs/issues/pkp-lib-<number>-…`) |
| Report a bug I found myself | [pkp/pkp-lib](https://github.com/pkp/pkp-lib/issues), not this repo |
| Understand severity/effort labels | `docs/process/REPORT.md` |
| Decode spec markers (⚠, 🐞, `{OJS OMP}`) | `docs/specs/GLOSSARY.md` → "Reading a spec" |
| Find a plugin review report | Private repo `pkp/e2e-sec` → `plugin-reviews/` (not in this repo) |
| Understand how plugins are sandboxed | `sandbox/` and `docs/process/harness.md` → "The plugin sandbox" |
| See the full documentation map | `docs/README.md` |

---

## Running it locally (optional)

For anyone who wants to run tests themselves:

```bash
cp .env.example .env
npm ci
npm run fetch-apps     # clone OJS/OMP/OPS into checkouts/ and set them up
npm run mount          # copy the PHP test overlays into the checkouts
npm run test:ojs       # or test:omp, test:ops
```

Full suites normally run on CI rather than locally. `PKP_E2E_LINE=stable-3_5_0 npm run test:ojs` runs a version's suite instead; `npm run db` starts a MySQL or MariaDB server for the other database setups. `npm run backlog` prints the housekeeping session's open work queue, and `npm run lib-triage` the pkp-lib session's. Details are in `docs/process/harness.md`.
