# CKBuilder Weekly Report — Week 11

**Participant:** Luong Thanh Tung ([@luongthanhtung03](https://github.com/luongthanhtung03))
**Track:** Builders'
**Week:** 11 — 6 – 12 Dec 2026
**Publication date:** 2026-12-17

> **Tooling.** Built with Claude Code as a pair programmer; every commit is
> co-authored. This report was drafted by Claude Code from my fact sheet and
> reviewed and edited by me.

---

## This week in one table

| | |
|---|---|
| **Focus** | ckb-session-kit 2.6.0 and 2.7.0 (deadline revoke: a new session lock, reviewed, deployed and checked on testnet); ckb-cycle-tools 1.8.0 (Rust v0 names demangled in full); docs pass in both repos; CrowdCell #15 merged, #16 opened and approved; Spark application posted |
| **Dates** | 7 Dec: session-kit 2.6.0 on npm; docs pass pushed in both repos; Spark application posted; Week 10 report · 8 Dec: deadline-capable lock deployed on testnet, `smoke:deadline` and `smoke:keeper` run; CrowdCell #15 merged · 9 Dec: session-kit 2.7.0 and cycle-tools 1.8.0 on npm; CrowdCell #16 opened · 11 Dec: #16 approved by alesfer001 |

## Goal for this week

Finish the deadline revoke designed in November: a session that, after a
deadline, anyone can return to its owner, with no signature. Build it, have it
reviewed, deploy it on testnet and show every rule there. Alongside: the docs
pass, the CrowdCell follow-ups and the Spark application for the cycle tools.

## What I did

### Deadline revoke: built, reviewed, deployed on testnet, released as ckb-session-kit 2.7.0 (7–9 Dec)

A session opened with a deadline D gains a third way to spend it. After D,
anyone, with no signature, may send the session's cells back to the owner's
lock: one output, untyped, fee capped at 100,000 shannons. Owner mode and
session mode are unchanged, and sessions without a deadline behave as before.
This answers the question raised on CKBuilder-projects #51: what happens to the
funds if the owner never comes back.

- **Contract:** a return mode for every args layout, new errors 21–24, a fuzz
  model and an old/new differential test for the return path. The binary is
  9,448 bytes.
- **Library:** `openSession(..., { deadline })`, `revokeExpired`,
  `findExpiredSessions` (paged), and a keeper example
  (`examples/keeper.ts`) that returns expired sessions for anyone.
- **Review:** an adversarial code review found nothing that loses, redirects,
  burns or freezes funds. It rebuilt the contract from source and got the same
  data hash. Its three low findings, and three follow-up items, were fixed
  before release.
- **Testnet:** the new lock (data hash `0x900767d9…45652b`) was deployed on
  8 Dec and is now `TESTNET_DEPLOYMENT`. The 14 Oct lock moved to
  `TESTNET_LEGACY_DEPLOYMENTS` and its sessions stay usable in the demo.

`npm run smoke:deadline` showed each rule on testnet, all checks passing:

- A return sent before the chain's median time reached D was refused by the
  node as immature; the same transaction committed once it passed D
  (13,598 cycles).
- A return and an owner close sent 0.25 s apart: the owner close won. Either
  way the funds go to the owner.
- A "leaked" key replacing a pending return: it needed 1,095 shannons more fee,
  could take only `max_per_tx` (100 CKB), and the keeper returned the other
  150 CKB on the next block.

`npm run smoke:keeper` ran the keeper example with no owner filter: it found
two expired sessions on its own and returned both, 135 s after the deadline.

### ckb-session-kit 2.6.0 (7 Dec)

Behind a load-balanced or fallback node URL, the client's own just-sent outputs
read "unknown" from `get_live_cell`, so top-ups and subscription charges stopped
with a false `payout-busy` or `fee-busy`. 2.6.0 takes such an output as a last
resort when the node has no record of its transaction, and still never takes a
cell that reads spent. The fix was reviewed twice; the session lock is
unchanged.

### ckb-cycle-tools 1.8.0 (9 Dec)

Replaying the deadline-revoke transactions with my own tool showed what it got
wrong: generic Rust v0 names stayed mangled in flamegraphs, the CKB-VM line was
wrong for data2-only runs, and it never said which ckb-debugger it used. 1.8.0
adds a full Rust v0 demangler (generics, closures, back-references, const
generics), `ckb-cycles --version`, a line naming the ckb-debugger used and where
it was found, the VM version per hash type, and clean Windows paths. Every
deadline transaction replays to the node's cycle count.

### Docs pass in both repositories (7 Dec)

ckb-cycle-tools got `docs/API.md` for its library entry points. Both repos got a
docs test that checks links, anchors, version mentions, documented exports and
reason codes, and that the TypeScript examples compile. Both also moved to
TypeScript 5.9.

### CrowdCell: #15 merged, #16 opened and approved

alesfer001 merged #15 on 8 Dec (a refused pledge waits for the rival pledge to
commit). With #14, both of my CrowdCell pull requests are on its main branch.
On 9 Dec I opened #16, the follow-ups from #14's review on kit 2.6.0. He
approved it on 11 Dec: it covers all seven points, and tsc, the tests and the
build pass on his side. In the same review he found that JoyID had upgraded its
testnet lock to a build the kit does not list yet.

### Spark application for ckb-cycle-tools (7 Dec)

Posted on Nervos Talk: cycle reports on pull requests as a GitHub Action, and a
first run in a CKB repository I do not own
([t/11446](https://talk.nervos.org/t/11446)).

## Evidence

| Item | Result | Link |
|---|---|---|
| Deadline-capable lock | Deployed on testnet 8 Dec | [deploy tx](https://testnet.explorer.nervos.org/transaction/0x33675bdaab6590e3b6ca071c0bfc35e301850fbcfbc5792fbe74ce0859f35360) |
| `smoke:deadline` | All checks pass; return refused before D, committed after | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-08-smoke-deadline.log) · [return tx](https://testnet.explorer.nervos.org/transaction/0x33090cd787690bcae515a536aef98c39a63e7b6461a82a4a6323e5652672b278) · [key RBF](https://testnet.explorer.nervos.org/transaction/0x486daffb3bdf631f4c58590167df08a137c885aa39ec04f889b65a56f67b2402) · [keeper rebuild](https://testnet.explorer.nervos.org/transaction/0x025005c4c06f2685a7ad36d4a41d7cfdb0a9d7804f25ef2e057ef545f936ed07) |
| `smoke:keeper` | Two expired sessions returned 135 s after D | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-08-smoke-keeper.log) · [return 1](https://testnet.explorer.nervos.org/transaction/0xd4e03e7916b081abcec807ff434663737cc0c24394631339ad6f60705b685226) · [return 2](https://testnet.explorer.nervos.org/transaction/0x638008d51d396196f2079af2e542c051a133698e47e3ec1ef8295f0ba890e232) |
| ckb-session-kit 2.7.0 | On npm 9 Dec, tagged; CI green incl. the lock rebuild job | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.7.0) · [tag v2.7.0](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.7.0) · [`7a7820d`](https://github.com/luongthanhtung03/ckb-session-kit/commit/7a7820d14643d9c878217965b8e6c0af1eacd0f6) · [run 48115411922](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/48115411922) |
| ckb-session-kit 2.6.0 | On npm 7 Dec, tagged; CI green; lock unchanged | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.6.0) · [`d5faa79`](https://github.com/luongthanhtung03/ckb-session-kit/commit/d5faa79bdea3c6064583e3cd72f74c5e39679fad) · [run 47847179663](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/47847179663) |
| ckb-cycle-tools 1.8.0 | On npm 9 Dec; CI green | [npm](https://www.npmjs.com/package/ckb-cycle-tools/v/1.8.0) · [`82f6aaf`](https://github.com/luongthanhtung03/ckb-cycle-tools/commit/82f6aaf0ea5c1706f4b15fde47c0521664c2c48f) · [run 48113532942](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/48113532942) |
| Docs pass | API docs and docs tests in both repos; CI green | [cycle-tools docs/API.md](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/docs/API.md) · [session-kit `ad66a4f`](https://github.com/luongthanhtung03/ckb-session-kit/commit/ad66a4f) |
| CrowdCell #15 | Merged 8 Dec | [PR](https://github.com/alesfer001/CrowdCell/pull/15) · [`2b841c0`](https://github.com/alesfer001/CrowdCell/commit/2b841c0bcdfa7b21bd41b3b93660b745fb2f466d) |
| CrowdCell #16 | Opened 9 Dec, approved 11 Dec | [PR](https://github.com/alesfer001/CrowdCell/pull/16) |
| Spark application | Posted 7 Dec | [t/11446](https://talk.nervos.org/t/11446) |
| Daily demo smoke tests | Green all week in both repos | [session-kit](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/48888413196) · [cycle-tools](https://github.com/luongthanhtung03/ckb-cycle-tools/actions/runs/48888314835) |
| Week 10 report | Published 7 Dec | [report](week-10-report.md) |

## What went wrong, and how I fixed it

**False "busy" errors behind fallback nodes.** A node that does not hold the
client's own pending transaction reports its outputs as unknown, the same as a
spent cell. Fixed in 2.6.0 without touching the lock.

**Three low findings in the deadline review.** A session counted as returned
without evidence, a stuck subscription reported as fine, and
`findExpiredSessions` not paging. All fixed before the deploy.

**The RBF margin was far smaller than estimated.** The design assumed a leaked
key would need about 0.001 CKB more fee to replace a pending return; testnet
showed 1,095 shannons. The docs now use the measured number and rely on the
rate limit (at least 24 blocks between spends) to bound what a key can take.

**Old sessions would have disappeared from the demo.** The pages looked only
under the current deployment. They now also look under the legacy deployments.

**My own tool's blind spots.** Profiling the new lock with ckb-cycle-tools
showed mangled frame names and a silent debugger choice. Fixed in 1.8.0.

## What I learned

Running every rule on a public chain finds things a test suite cannot. The
fee a replacing transaction really needs and the time the median clock takes
to pass a deadline both came from testnet, and both changed what the docs say.

Using my own profiler on my own contract was the best review it has had: each
gap showed up the first time I needed the answer.

## Hours

| Sun 6 | Mon 7 | Tue 8 | Wed 9 | Thu 10 | Fri 11 | Sat 12 |
|---|---|---|---|---|---|---|
| 2 | 2 | 3 | 0 | 0 | 1 | 2 |

Total 10 hours.

## Next week

- List JoyID's new testnet lock build in the kit so CrowdCell #16 can rerun
  its JoyID check and merge.
- Deadlines for subscriptions, and the deadline choice in the demo pages.
- Final demo and report for the programme's last week.
