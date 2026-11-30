# Twelve-week build plan

Built from the CKBuilder Handbook. Twelve reports, every **Saturday**, from
3 October to 19 December 2026.

New here? Start with [`notes/orientation.md`](notes/orientation.md) — what CKB is, in
plain language.

## What changed on 8 October: build first

The first version of this plan spent six weeks studying and six building. After
Weeks 1 and 1.5 — testnet transfers, a Type Script deployed with its suite passing
on testnet, a Rust script running under `ckb-debugger` — I am switching to
**building from Week 2 onwards**. The handbook counts building as progress just as it
counts study, and what I learn now comes from the problems the projects run into.

Two projects, both public, both open source, both aimed at the
[Spark programme](https://talk.nervos.org/t/ckb-eco-fund-spark-program-mini-grant-initiative/8752)
and then the
[CKB Community Fund DAO](https://talk.nervos.org/t/ckb-community-fund-dao-willing-to-back-every-ckb-buidler-up),
one Spark application during the programme (cycle tools, Week 10, agreed with the
programme manager) and the rest after it ends on 19 December:

| Project | Repository | What it is |
|---|---|---|
| **Session kit** | [`ckb-session-kit`](https://github.com/luongthanhtung03/ckb-session-kit) | Browser-held self-custody sessions: a session key created in the browser, allowed to spend only within a scope enforced on-chain (and a time limit enforced in the browser), so an app can act repeatedly without a wallet dialog every time |
| **Cycle tools** | [`ckb-cycle-tools`](https://github.com/luongthanhtung03/ckb-cycle-tools) | Cycle measurement for CKB Scripts: a per-script profiler, a ckb-js-vm vs Rust comparison harness, and the Windows toolchain fix from my Week 1 findings |

**Why not Fiber at all.** Pay-per-use over Fiber with signed access receipts
already exists as FiberLatch, a CKBuilder project now in its DAO phase. Building a
second one, even as a demo inside the session kit, would read as a duplicate. The
session kit's example is **pay-per-read** instead: 1 CKB on-chain payments into a
creator's anyone-can-pay cell, signed by a session key that can pay nobody else.
It uses only the session lock and standard CKB scripts, and no funded project
covers it.

This repository stays the dev log: the weekly reports live here and link to the work
in the two project repositories.

## What changed on 13 October: the first plan is built

By the end of Week 3, everything the first plan scheduled up to Week 8 was built
and on testnet: the session lock (Rust), sessions with no wallet dialog,
device-loss recovery, pay-per-read with server-verified unlocks, the cycle
profiler with failure-path profiling, the ckb-js-vm vs Rust harness, examples and
an API reference. Reviews from the community and an adversarial review found real
holes; each was fixed with a regression test, and the lock was redeployed.

So the remaining weeks build further on the same two ideas, aiming at things
people can see and use:

- **CKB Place** (session kit): a shared pixel board on testnet. Every pixel is a
  tiny payment signed by a session key, with no wallet popup; the board is
  rebuilt from the chain, with no server.
- **Pay-per-minute** (session kit): a player that pays its creator every minute
  while it plays, and stops when it stops.
- **Token sessions** (session kit): sessions that spend an xUDT token, not only
  CKB. A change to the lock, so it gets its own threat model and review first.
- **Cycles in the browser** (cycle tools): the web inspector shows each script
  group's cycles, by running ckb-debugger compiled to WebAssembly in the page.
- **Cycle reports on pull requests** (cycle tools): a GitHub Action that comments
  how each script's cycles changed, as gas reports do for Solidity.

## What changed on 26 October: the second plan is built

Everything the 13 October plan scheduled for Weeks 4 to 12 was built between 14 and
18 October and is live on testnet: CKB Place, the pay-per-minute player, token
sessions (with their own design, review and adversarial review), cycles in the
browser, cycle reports on pull requests, a hardening pass on both projects, and a
demo walkthrough. So the remaining weeks turn to getting the two projects used and
funded, and to two new pieces:

- **Subscriptions** (session kit): a creator charges a fixed amount once per period
  from a cell the subscriber controls, with no app or wallet online, and the
  subscriber can cancel at any time. Designed and reviewed before any code, as token
  sessions were.
- **Flamegraphs** (cycle tools): where inside a script the cycles go, per script
  group of a real transaction, in the CLI, the browser and the pull-request comment.
  It builds on ckb-debugger's own profiler rather than replacing it.
- **Adoption**: both packages at v1.0 on npm, the cycle report Action running on
  another CKB repository, a wallet compatibility table where every row is a testnet
  transaction, and issues or pull requests upstream for what the build ran into.

## What changed on 28 October: the third plan

By 27 October the plan's code was built through Week 9: subscriptions in CKB and in
tokens, the wallet table, flamegraphs in the CLI, the browser and the pull-request
comment. Both packages are on npm at 1.0.0, the cycle report Action has posted its
first public comment, and both projects are on the CKBuilder-projects tracker, each
with a mentor: quake for the cycle tools (#46), gpBlockchain for the session kit (#47).
Built ahead on 28 October: a mainnet cycle atlas (what the most-used mainnet scripts
cost, per script group) and daily browser checks of both live demos.

On 28 October the programme manager advised against applying to Spark or the
Community Fund DAO before the programme is over, and suggested spending the remaining
weeks developing the tools and introducing them to the community. Asked the same day
whether one Spark application could go in during Week 10, so that it is in review when
the programme ends, the programme manager said that was fine. So the plan has one
application before 19 December: **cycle tools to Spark in Week 10**, with the programme
work carrying on as planned. The session kit's application waits until that grant is
closed.

What fills the weeks instead:

- **Mentor feedback first** (Weeks 6 to 9). For the cycle tools, quake asked for
  integration with ckb-script-templates: generate cycles.json from existing ckb-testtool
  scenarios and profile freshly built contracts with a cargo bench style workflow. For
  the session kit, the review asked for one reproducible security evidence report.
- **Introducing the work** (both). Replies on the tracker issues, Nervos Talk posts for
  the cycle comparison and the mainnet cycle atlas, and pull requests in outside
  repositories that use the tools.
- **An outside user for the session kit.** An integration offer to CrowdCell, whose DAO
  proposal has just passed, or to LockFit, with a public answer before any integration code.
- **Upstream** (Week 9): the issues found while building, filed with a reproduction and,
  where small, a fix.
- **Grant scope stays unbuilt.** Spark funds work still ahead, so the cycle tools'
  Spark deliverables (the Action as its own repository on the GitHub Marketplace, the
  Action on an outside CKB repository, a guide and a video) wait for the grant. Before
  applying, I only ask maintainers in public whether they would take it.

## What changed on 2 November: the mentor feedback came in faster

Week 5 built what the 28 October plan spread over Weeks 6 to 8: cycles.json from
ckb-testtool tests (`ckb-cycles scan`), ckb-script-templates end to end in CI, the
cross-version check across ckb-debugger releases, and the session kit's security
evidence report, each answered on the tracker. Two security audits of both repos
followed (30 findings, all fixed) and the cycle tools went to 1.1.0 on npm.

On 2 November gpBlockchain reviewed the session kit on #47 point by point. Week 6 is
that review: owner locks allowed only in reviewed configurations (Nostr in PoW mode
and PW-Lock's anyone-can-pay path refused), tests of total outflow across several
inputs, a warning for `min_interval = 0`, payers competing for the creator's cells,
and a way past the 16-cell cap, then the same fixes on public testnet and 1.1.0. The
week also takes the forum posts and the upstream issues, so the weeks after move up:
the integration with an outside app starts in Week 8, and Week 9 is a second review
round with both mentors. Weeks 10 to 12 stay as agreed.

## What changed on 7 November: the integration moved up, the Cells workflow waits for Spark

Week 6 went past its row. On top of the mentor's review, a second reviewer attacked
both projects on #46 and #47, and the answers were built before replying: a reject
gate, a reproducibility manifest, failure paths labelled as the node runs them and
replays across the hard forks in the cycle tools; `minConfirmations`, an invariant
across lock groups and the owner-lock unlocking paths in the session kit. Five
releases went to npm (session kit 2.0.0, 2.1.0, 2.2.0; cycle tools 1.2.0, 1.3.0).
The kit side of the CrowdCell integration (`fundInSession`, tested against
CrowdCell's live scripts and on testnet) shipped in 2.1.0, so the integration pull
request moves up from Week 8 to Week 7.

Three Week 6 outputs did not happen and move to Week 7: the mainnet cycle atlas
post, the questions to the ckb-script-templates maintainers, and the upstream issues.

Cells said yes on #39 to a cycle-report workflow. Running the Action on an outside
CKB repository is one of the cycle tools' Spark deliverables (28 October), so the
workflow stays ready but unopened, and the Spark application in Week 10 cites
Cells' public answer as demand.

## What changed on 24 November: profiles for spawned scripts, Spark preparation in Week 10

Week 8 went another way than its row. ckb-debugger 1.1.2 came out on 16 November with
the `--vm-id` fix reported on #45, so the cycle tools gained a profile for each script a
spawning script starts (1.4.0, 19 November), and Crowns used it the same night. The
CrowdCell pull request was opened and approved after the maintainer's own test on
testnet, and two upstream pull requests were merged.

Two Week 8 items move. The cycles workflow in the form the template maintainers prefer
follows their answer on ckb-script-templates#45, so it moves to Week 9, next to answering
their review. The Spark preparation (a short recording, Cells' answer on #39 as demand)
moves into Week 10 with the application itself. The application stays in Week 10, and
nothing from its scope is built before.

## The weeks

| Week | Period | Session kit | Cycle tools | Public evidence |
|---|---|---|---|---|
| 1 | 26 Aug – 1 Sep | ✅ | | *[report](reports/week-01-report.md)* |
| 1.5 | 28 Sep – 3 Oct | ✅ | | *[report](reports/week-01.5-report.md)* |
| 2 | 5 – 10 Oct | ✅ Scaffold, CI; session lock on testnet; pay-per-read | ✅ Scaffold, per-group CLI, failure-path profiling, harness | *[report](reports/week-02-report.md)* |
| 3 | 12 – 17 Oct | ✅ Review fixes (errors 16–18), lock redeployed; examples, API reference | ✅ Review fixes: VM version by epoch, spoof-proof parsing, Type ID | *[report](reports/week-03-report.md)* |
| 4 | 19 – 24 Oct | ✅ Built ahead (14 – 18 Oct): CKB Place, pay-per-minute, token sessions, hardening, walkthrough | ✅ Built ahead: cycles in the browser, cycle reports on pull requests, hardening | *[report](reports/week-04-report.md)* |
| 5 | 26 – 31 Oct | ✅ v1.0 on npm; security evidence report; error 13 refused on testnet; 42 adversarial CKB-VM tests and a fuzz suite; two security audits fixed | ✅ v1.0, then 1.1.0 on npm; cycles.json from ckb-testtool tests; ckb-script-templates end to end in CI; cross-version check; mainnet cycle atlas | *[report](reports/week-05-report.md)*; npm pages; tracker issues #46, #47 with replies |
| 6 | 2 – 7 Nov | ✅ **The mentor's review (#47)**: owner locks only in reviewed configurations, outflow across inputs in CKB-VM, payers competing for cells, past the 16-cell cap, all shown on public testnet; CrowdCell said yes and the kit side was built (`fundInSession`, a session-funded pledge on testnet); a second review answered (`minConfirmations`, invariant across lock groups, owner-lock paths); 2.0.0, 2.1.0, 2.2.0 on npm | ✅ Spawning scripts; the Action for pull requests from forks; a second review answered (reject gate, manifest, failure paths, per-transaction limit, hard-fork replays); 1.2.0, 1.3.0 on npm; two ckb-debugger `--vm-id` problems reported | *[report](reports/week-06-report.md)*; replies on #45, #46, #47, #51; forum post t/11115 |
| 7 | 9 – 14 Nov | ✅ **The CrowdCell pull request** (moved up from Week 8): opt-in pledge session on 2.2.0, run with real funds on public testnet against the contracts of CrowdCell's live deployment (7 Nov), including a pledge rebuilt after losing a race; a fix for the pledge retry found by that run (follow-up branch). Opened on 17 Nov, rebased on CrowdCell's main. Three offckb issues filed 17 Nov; the CCC issue was not filed | ✅ The mainnet cycle atlas re-run with 1.3.0 (7 Nov): 1,002 of 1,002 random transactions match the node. Filed 17 Nov: the question to the ckb-script-templates maintainers, ckb-debugger flamegraph names, ckb-testtool on Windows and ESM | *[report](reports/week-07-report.md)*; testnet transactions; landed 17 Nov: CrowdCell PR #14, ckb-script-templates #45, offckb #555 – #557, ckb-js-vm #102, #103, ckb-standalone-debugger #211, forum post t/11245 |
| 8 | 16 – 21 Nov | ✅ **The CrowdCell pull request** opened on 17 Nov, rebased on CrowdCell's main (one copy of CCC), and approved on 19 Nov after the maintainer's own JoyID test on testnet: a session opened, a pledge with no wallet prompt, a pledge over the cap sent to the wallet, the session closed and its funds back, "Works nicely". Replies on #6 and #51 | ✅ ckb-debugger 1.1.2, with the `--vm-id` fix reported on #45, in the cross-version check (16 builds, 525 of 525 runs identical) and pinned in CI and the Action; a profile and flamegraph for each spawned script in the CLI and the web demo, used the same night on the Crowns game; 1.4.0 on npm (19 Nov). Upstream: offckb#559 and ckb-standalone-debugger#212 merged, ckb-js-vm#104 opened; 4 of the 7 issues filed on 17 Nov closed as completed | *[report](reports/week-08-report.md)*; CrowdCell PR #14 approval; npm 1.4.0, CI green 7 of 7 on the release commits; offckb#559, ckb-standalone-debugger#212 merged; forum post t/11245; replies on #6, #45, #51 |
| 9 | 23 – 28 Nov | ✅ **ckb-session-kit 2.3.0, 2.4.0 and 2.4.1 on npm**, the lock unchanged in all three: a hardening review of the library, its fixes and reason codes for refusals (2.3.0); `recoverSessions` returns every sweep it sent instead of throwing them away, a docs pass and an integration walkthrough (2.4.0); one recovery call sweeps every session (2.4.1). The two changes CrowdCell asked for before merging PR #14 pushed and the review answered (#14 approved, waiting to merge); a second CrowdCell pull request, #15 (a refused pledge waits for the rival pledge to commit); the second review round asked on #47 | ✅ Two fixes to 1.4.0's per-child code; `flame --map` names a stripped binary's frames from its linker map, and a binary's own .symtab names them with no `--bin`; 1.5.0 on npm. `ckb-cycles bench`, the cargo bench workflow quake asked for, and linker-map names in `report`: 1.6.0 on npm; offered on ckb-script-templates#45; the second review round asked on #46. A docs pass: 1.6.1 on npm. Crowns found its game's costliest function with 1.4.0. The mainnet cycle atlas re-run with 1.6.0: 1,002 of 1,002 transactions match the node. Upstream: ckb-js-vm#104 (LLVM 19 from the Ubuntu 26.04 archive, as the maintainer suggested) approved and merged; ckb-js-vm#105 opened for #102 | *[report](reports/week-09-report.md)*; npm ckb-session-kit 2.3.0, 2.4.0, 2.4.1 (tags v2.3.0, v2.4.0, v2.4.1), ckb-cycle-tools 1.5.0, 1.6.0, 1.6.1 (tags v1.5.0, v1.6.0, v1.6.1); CrowdCell PR #14 commit `69e2911` and reply, PR #15 opened; ckb-js-vm#104 commits `e61cee8`, `d91a92d`, `cc6ed18`, merged as `f315fd2`; ckb-js-vm#105 (`7671810`); atlas `065cfbc` and forum post t/11245; replies on #45, #46, #47 and ckb-script-templates#45 |
| 10 | 30 Nov – 5 Dec | Integration continued; short demo recordings | Cycle tools → **Spark** | Spark thread on Nervos Talk; recordings |
| 11 | 7 – 12 Dec | Docs pass; a walkthrough of the integration | Answers to the Spark review; docs pass | Spark thread replies |
| 12 | 14 – 19 Dec | Final demo | Final demo; Spark work starts if approved | Retrospective; the session kit's application written, sent when the cycle tools grant is closed |

Subscriptions follow the token sessions path: design, review, code, then an
adversarial review before anything holds funds on testnet. If they need a change to
the lock, the change gets its own threat model first. The table is the order of
work, not a deadline; when a piece is done early the next one starts.

The related-work sections exist because the Spark and DAO reviews (after the
programme) do not fund the same idea twice: recurring payments (CKAutomata), shared spend limits (QuotaCell) and
Fiber access control (FiberLatch) sit close to parts of the session kit, so each
README says plainly what those projects do and where this one differs.

The demo is redeployed to Vercel every week from Week 3, so the deployed URL always
shows the current state.

## The checkpoint, with the fallback decided in advance

**⚠ Sat 24 Oct — the session lock must compile, pass its tests, and be on testnet.**
*Fallback:* the lock is written for ckb-js-vm instead, which already works here (the
counter Script, 23 tests, green CI). The cycle tools then measure exactly that
trade-off, so the fallback costs the session kit nothing it needs.

**Met on 8 October**, sixteen days early; the fallback was not needed. The cycle
tools measured the trade-off anyway, with both versions of the lock.

## Funding, kept honest

- **One application during the programme** (28 October, agreed with the programme
  manager): cycle tools to Spark in Week 10. Every other application comes after
  19 December.
- **Spark = phase 1** (the prototype). **DAO = phase 2** (what comes after: mainnet,
  audit, maintenance). Both applications for a project are written in the same
  sitting so the two scopes stay clearly different.
- **One campaign live at a time.** If a project slips, its campaign slips with it.
- **Ask small.** The DAO quorum is 3× the amount asked for.
- **One Spark grant at a time** (28 October). Cycle tools apply first; the session kit
  applies when that grant is closed. The order holds: cycle tools in Week 10, the session kit after that.
- **Usage before audit** (28 October). A first DAO ask covers maintenance and adoption
  on testnet; an audit and a mainnet deployment are asked for once someone uses the kit.

## The standard I hold myself to

Every week produces at least one of:

- a **public testnet explorer link** to a transaction I made,
- a **green CI run** re-proving a claim on a clean machine,
- a **deployed URL** a stranger can open,
- a **filed issue, pull request or forum post** in someone else's repository.

Never a claim whose only evidence is a file in my own repository.

## Scope control

| Level | Meaning |
|---|---|
| **Floor** | The week is not a failure if only this ships |
| **Target** | What I plan for |
| **Stretch** | Only if Target came in early. Skipping it is not a miss |

Stretch is never attempted before Floor is done. **Two Floor-only weeks in a row mean
the session kit gets scoped down that Saturday.** One primary project per day, never
both. Sunday is off.

## Working habits

1. Screenshot the moment a command succeeds — do not reconstruct evidence on report day.
2. Commit small and often, so the history corroborates that the work was contemporaneous.
3. Never commit `.env`, private keys, or seed phrases.
4. I build with Claude Code as a pair programmer, and the reports say so.

## Every Saturday

1. Fill in [`reports/week-fact-sheet-template.md`](reports/week-fact-sheet-template.md)
   from the week's commits, CI runs, explorer links and deployments.
2. Write the report myself from [`reports/week-template.md`](reports/week-template.md),
   using the fact sheet as the source.
3. Revise next week if I am behind. Move work; never delete it silently.
4. Commit and push.

This plan is a scaffold, not a contract. Changes are recorded in the weekly reports.
