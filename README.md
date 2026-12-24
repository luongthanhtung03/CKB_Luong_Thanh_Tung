# CKBuilder dev log — Luong Thanh Tung

My personal dev log for the [Community Keeps Building](https://nervoscatalyst.org/community-keeps-building)
Builders' track on Nervos CKB.

This repository records my learning and progress week by week, as required by the
CKBuilder Handbook reporting standards: one report per week, published
contemporaneously, with screenshots and evidence.

- **Participant:** Luong Thanh Tung
- **GitHub:** [@luongthanhtung03](https://github.com/luongthanhtung03)
- **Track:** Builders'
- **Start date:** 26 August 2026
- **Report day:** every **Saturday** *(moved from Tuesday in Week 1.5, to align with my contract start)*
- **Status:** in the cohort — contract signed, twelve-week programme running to 19 December 2026

## What I am building

From Week 2 the programme is build-first ([PLAN.md](PLAN.md)), on two open-source
projects:

- [**ckb-session-kit**](https://github.com/luongthanhtung03/ckb-session-kit) —
  browser-held self-custody sessions with scope and expiry enforced on-chain.
- [**ckb-cycle-tools**](https://github.com/luongthanhtung03/ckb-cycle-tools) —
  cycle profiling and a ckb-js-vm vs Rust comparison harness for CKB Scripts.

This repository is the dev log: the weekly reports here link to the work there.

New to CKB? [**notes/orientation.md**](notes/orientation.md) explains what this is,
from the ground up, assuming nothing.

## Weekly reports

| Week | Period | Summary | Report |
|---|---|---|---|
| 1 | 26–27 Aug 2026 | Devnet set up, a first transaction inspected, the counter Type Script | [week-01-report.md](reports/week-01-report.md) |
| 1.5 | 28 Sep – 3 Oct 2026 | The devnet work moved to public testnet | [week-01.5-report.md](reports/week-01.5-report.md) |
| 2 | 5 – 10 Oct 2026 | Both projects scaffolded with CI; session lock on testnet; pay-per-read; cycle profiling CLI and harness | [week-02-report.md](reports/week-02-report.md) |
| 3 | 12 – 17 Oct 2026 | Review fixes in both projects; lock redeployed; examples and API reference | [week-03-report.md](reports/week-03-report.md) |
| 4 | 19 – 24 Oct 2026 | CKB Place, pay-per-minute, token sessions; cycles in the browser and on pull requests | [week-04-report.md](reports/week-04-report.md) |
| 5 | 26 – 31 Oct 2026 | ckb-session-kit 1.0 and ckb-cycle-tools 1.0 / 1.1.0 on npm; security evidence; mainnet cycle atlas | [week-05-report.md](reports/week-05-report.md) |
| 6 | 2 – 7 Nov 2026 | The mentor's review answered on public testnet; session kit 2.0–2.2, cycle tools 1.2–1.3 | [week-06-report.md](reports/week-06-report.md) |
| 7 | 9 – 14 Nov 2026 | The CrowdCell pledge session run on public testnet; atlas re-run, 1,002 of 1,002 match | [week-07-report.md](reports/week-07-report.md) |
| 8 | 16 – 21 Nov 2026 | CrowdCell PR #14 approved; ckb-cycle-tools 1.4.0 with per-spawned-script profiles | [week-08-report.md](reports/week-08-report.md) |
| 9 | 23 – 28 Nov 2026 | ckb-session-kit 2.3.0–2.4.1 and ckb-cycle-tools 1.5.0–1.6.1 on npm; CrowdCell PR #15 | [week-09-report.md](reports/week-09-report.md) |
| 10 | 29 Nov – 5 Dec 2026 | ckb-session-kit 2.5.0 and ckb-cycle-tools 1.7.0–1.7.1 on npm; CrowdCell PR #14 merged, #15 approved | [week-10-report.md](reports/week-10-report.md) |
| 11 | 6 – 12 Dec 2026 | Deadline revoke: a new session lock deployed and checked on testnet, ckb-session-kit 2.6.0–2.7.0; ckb-cycle-tools 1.8.0; CrowdCell #15 merged, #16 approved | [week-11-report.md](reports/week-11-report.md) |
| 12 | 13 – 19 Dec 2026 | Deadlines for subscriptions and on every demo page, each checked with a real wallet on testnet; ckb-session-kit 2.7.1–2.8.1; CrowdCell #16 merged | [week-12-report.md](reports/week-12-report.md) |

## Where things are

| | |
|---|---|
| [PLAN.md](PLAN.md) | my twelve-week build plan |
| [plans/](plans/) | day-by-day plans, one file per week |
| [reports/](reports/) | weekly dev-log reports |
| [notes/orientation.md](notes/orientation.md) | what CKB is, in plain language |
| [notes/glossary.md](notes/glossary.md) | every term, one line each |
| [notes/](notes/) | my own notes on CKB concepts |
| [notes/findings/](notes/findings/) | issues I have found in CKB tooling |
| [docs/resources.md](docs/resources.md) | the handbook's links, grouped by level |
| [evidence/](evidence/) | command logs and raw transaction JSON |
| [exercises/](exercises/) | code — tutorials and my own Scripts |
| [screenshots/](screenshots/) | screenshot evidence, by week |

## Highlights so far

- **Both projects on npm:** [ckb-session-kit 2.8.0](https://www.npmjs.com/package/ckb-session-kit)
  and [ckb-cycle-tools 1.8.0](https://www.npmjs.com/package/ckb-cycle-tools).
- **The session lock on public testnet** since Week 2
  ([deploy transaction](https://testnet.explorer.nervos.org/transaction/0xab2e69b8b97c15bddeb80954edd6d33befcd2fe9e4243377a46f14a3e1c343d2)),
  with refusals shown on chain, not only in tests.
- **An outside project using the session kit:** [CrowdCell PR #14](https://github.com/alesfer001/CrowdCell/pull/14)
  adds session-funded pledges; approved after the maintainer's own JoyID test on testnet, merged 30 Nov 2026.
- **An outside project using the cycle tools:** the Crowns game
  [profiled and found its costliest function](https://github.com/Nervos-Community-Catalyst/CKBuilder-projects/issues/45#issuecomment-7138152489)
  with ckb-cycle-tools.
- **A mainnet cycle atlas:** 1,002 of 1,002 random mainnet transactions match the
  node's cycle count ([report](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/atlas/2026-11-24/report.md),
  [Nervos Talk](https://talk.nervos.org/t/11245)).
- **Upstream pull requests merged:** [offckb#559](https://github.com/ckb-devrel/offckb/pull/559),
  [ckb-standalone-debugger#212](https://github.com/nervosnetwork/ckb-standalone-debugger/pull/212),
  [ckb-js-vm#104](https://github.com/nervosnetwork/ckb-js-vm/pull/104) and
  [ckb-js-vm#105](https://github.com/nervosnetwork/ckb-js-vm/pull/105).
- **Week 1, in this repository:** a [counter Type Script](exercises/counter-script/)
  (23 tests, deployed to devnet), a [transaction inspector](exercises/transfer-ckb/)
  with an [annotated transaction](notes/transaction-anatomy.md),
  [four tooling issues](notes/findings/offckb-install-observations.md) (Week 1; later
  upstream issues and PRs are in the weekly reports), and [CI](.github/workflows/ci.yml).

## The standard I hold myself to

Every week produces at least one of: a **public testnet explorer link** to a
transaction I made, a **green CI run** re-proving a claim on a clean machine, a
**deployed URL** a stranger can open, or a **filed issue or pull request** in
someone else's repository.

Never a claim whose only evidence is a file in this repository.

## Running the code

The two projects have their own setup instructions in
[ckb-session-kit](https://github.com/luongthanhtung03/ckb-session-kit) and
[ckb-cycle-tools](https://github.com/luongthanhtung03/ckb-cycle-tools). The
exercises below are this repository's own code.

Everything is TypeScript. Each exercise is self-contained:

```bash
offckb node                     # terminal 1

# terminal 2 — inspect a transaction
cd exercises/transfer-ckb
npm install && npm run typecheck && npm run inspect

# terminal 2 — build, test and deploy the counter Script
cd exercises/counter-script
npm install && npm run build
npx jest tests/counter.mock.test.ts   # no node needed
npm run deploy && npm test            # needs the devnet
```

No private keys, `.env` files, or keystores are committed to this repository. The
only keys referenced anywhere are the well-known prefunded OffCKB devnet
development keys, which hold no real value, and they are redacted in the logs.
