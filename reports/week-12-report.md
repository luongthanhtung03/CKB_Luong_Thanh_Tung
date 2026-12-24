# CKBuilder Weekly Report — Week 12

**Participant:** Luong Thanh Tung ([@luongthanhtung03](https://github.com/luongthanhtung03))
**Track:** Builders'
**Week:** 12 — 13 – 19 Dec 2026 (the programme's last week)
**Publication date:** 2026-12-24

> **Tooling.** Built with Claude Code as a pair programmer; every commit is
> co-authored. This report was drafted by Claude Code from my fact sheet and
> reviewed and edited by me.

---

## This week in one table

| | |
|---|---|
| **Focus** | ckb-session-kit 2.7.1, 2.8.0 and 2.8.1: JoyID's new testnet lock listed, deadlines for subscriptions (proven on testnet), a "return by" deadline on every demo page, live wallet checks of all six pages on testnet, keepers that find a subscription's owner past planted cells; CrowdCell #16 merged; Spark grant for ckb-cycle-tools approved and accepted |
| **Dates** | 17 Dec: session-kit 2.7.1 and 2.8.0 on npm; Spark approval accepted; CrowdCell #16 updated · 18 Dec: live wallet checks on five demo pages; /subscribe finds subscriptions on chain · 19 Dec: /listen gets the deadline (sixth page); CrowdCell #16 merged; keeper fix and docs refresh, released as 2.8.1 (pushed 24 Dec) |

## Goal for this week

Close the programme with the deadline revoke everywhere it belongs: in
subscriptions as well as sessions, and on every page of the demo, each one
checked with a real wallet on testnet. Also unblock CrowdCell's JoyID owners.

## What I did

### JoyID owners can open sessions again: ckb-session-kit 2.7.1 (17 Dec)

JoyID upgraded its testnet lock on 10 Dec, and the kit refused owners on the new
build (found by CrowdCell's maintainer in #16). I reviewed the new build (data
hash `0x7821abbf…06b7`) and listed it in `REVIEWED_OWNER_LOCK_BUILDS`, with the
review written up as evidence. On npm the same day.

### Subscriptions with a deadline: ckb-session-kit 2.8.0 (17 Dec)

`openSubscription` now takes `deadline`, with the same checks as
`openSession`: after the deadline anyone can return the subscription's funds to
its owner, with no signature. `npm run smoke:subscription-deadline` proved it on
testnet: open, one charge, a return before the deadline refused by the node as
immature, and a return after it sent by the keeper search (13,791 cycles). The
same work fixed a keeper bug: a keeper serving all owners skipped any
subscription that had been charged even once.

2.8.0 also brought to the demo:

- a **"return by" picker** (off / 1 h / 24 h / 7 d) when opening a session on
  the session page, /read, /place, /tokens and /subscribe; the status and the
  recover panel show the deadline. 144 tests check that the form offers exactly
  what the library accepts;
- a **countdown** that keeps the pay button disabled until the rate limit allows
  the next payment;
- a **CKB Place reader that follows chain reorganisations**: blocks count as
  final only 12 deep, the last 12 are re-read on each poll, so a pixel from an
  orphaned block disappears.

### Every demo page checked with a real wallet on testnet (17–19 Dec)

A new opt-in suite, `npm run e2e:live-wallet`, drives the live demo in a real
browser with a test wallet. Each page is opened with a 1 h deadline, paid or
cancelled, and closed on testnet. By 19 Dec it covered all six pages: the session
page, /read, /tokens, /place, /subscribe and /listen. After each run no session
cell is left for the test owner and every session key cell is spent.

These runs found what unit tests did not:

- on the live demo the countdown did not appear after an open or a payment, so
  the pay button looked ready too early (the library refuses an early payment,
  so no funds were at risk). Fixed the same night;
- a page's background refresh threw when the RPC dropped. It now keeps the last
  state and tries again, with three browser tests for it.

### /subscribe reads subscriptions from the chain (18 Dec)

The subscribe page used to know only the subscriptions opened in the same
browser. It now finds the owner's subscriptions on chain, across the current and
legacy deployments, so a subscription opened elsewhere can be charged, renewed or
cancelled. Checked live on testnet: opened, found from a fresh browser,
cancelled.

### /listen gets the deadline too (19 Dec)

/listen, the pay-per-minute page, was the last page without "return by". With a
deadline the page sets the 24-block rate limit and a slightly larger budget,
and the meter waits out the interval instead of sending a payment the lock would
refuse. Checked live on testnet: the meter held minute 1 until the interval
passed, paid it, then waited for the next one; the session was closed.

### Review of the week's work, and ckb-session-kit 2.8.1 (19 Dec)

A code review of everything since 2.8.0 raised five findings, all fixed:
discovery merged the same deadline across deployments, the Place reader's
finality edge, subscription state kept per subscription, discovery's caps, and
one in the library: if someone created four or more transactions under a
subscription's address before it was opened, keepers could not find its owner
and could not return it after the deadline (the owner could always take the
funds back). Keepers now read the address's history oldest first, up to 64
transactions, and stop at the opening, so the usual case still reads one. The
owner lock is still accepted only when its hash matches the one in the
subscription, so nothing can be sent elsewhere.

The README and both walkthroughs now describe the demo as it is. All of it was
released as 2.8.1 (prepared 19 Dec, pushed and tagged 24 Dec). The session lock
is unchanged since 2.8.0.

### CrowdCell #16 merged, and the Spark grant (17–19 Dec)

On CrowdCell #16 I moved the kit to 2.7.1, which lists the JoyID build its
maintainer hit, and fixed a flaky timing test. alesfer001 merged it on 19 Dec
after rerunning the session test on testnet with JoyID and 2.7.1: open, a
100 CKB pledge with no wallet prompt, close with refund. All three of my
CrowdCell pull requests (#14, #15, #16) are now on its main branch. The Spark committee approved the
ckb-cycle-tools grant (400 USD); I accepted it with all five deliverables. That
work starts on 21 Dec, after the programme.

## Evidence

| Item | Result | Link |
|---|---|---|
| ckb-session-kit 2.7.1 | On npm 17 Dec, tagged; CI green | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.7.1) · [tag v2.7.1](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.7.1) · [JoyID review](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-12-joyid-testnet-build.md) |
| ckb-session-kit 2.8.0 | On npm 17 Dec, tagged; CI and Vercel green; live demo e2e 11/11 | [npm](https://www.npmjs.com/package/ckb-session-kit/v/2.8.0) · [tag v2.8.0](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.8.0) |
| `smoke:subscription-deadline` | Return refused before the deadline, committed after (13,791 cycles) | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-17-smoke-subscription-deadline.log) · [open](https://testnet.explorer.nervos.org/transaction/0xce93dbaef114d4acbb547fbca70c31f61f82d6e27bdcf200da46bfd5b9809526) · [charge](https://testnet.explorer.nervos.org/transaction/0xffbcf148861c3b5a9a4a011d51b00c098328310541b97f51f03706c46fa45513) · [keeper return](https://testnet.explorer.nervos.org/transaction/0x676ff3e4d1633bca5667f3121a257b7c837ae546565d9e643b1a4cf8c0dc9e82) |
| Live wallet checks, deadline (17 Dec) | /read, /place, /subscribe opened, paid or cancelled, closed | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-17-live-demo-deadline.log) |
| Live wallet checks, all pages (18 Dec) | 5 passed; no session cell left, every key cell spent | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-18-live-demo-all-pages.log) · [open](https://testnet.explorer.nervos.org/transaction/0xa90de56ec21af1465e29c013dfde5bb0bf0e042d247353f876e0c9a490884875) · [pay](https://testnet.explorer.nervos.org/transaction/0x171d7b64edbbf8dbc71d2a768e96c3727b02db1bcceccc0877c91284611423de) · [close](https://testnet.explorer.nervos.org/transaction/0xc4230695477ae82725533b1375fc2605d6caaf76113d85cf31af9c637fc5c580) |
| /subscribe discovery (18 Dec) | Found on chain from a fresh browser, cancelled | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-18-live-demo-subscribe-discovery.log) · [subscribe](https://testnet.explorer.nervos.org/transaction/0x777c52b8879ea4ebbc8484c1d6c89b6cdd63f7043d0e3ce4ed26e1b9022b9359) · [cancel](https://testnet.explorer.nervos.org/transaction/0x584c525189eb9b63522c0081e4384b4bc3904aa15873925fe93633bd5cff9d1b) |
| /listen deadline (19 Dec) | Minute held until the interval passed, paid, closed | [log](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/evidence/2026-12-19-live-demo-listen.log) · [open](https://testnet.explorer.nervos.org/transaction/0x3eb1d25bbdcf6979e35ff22d388ab34914449910f4b75e9e22664d2b35ba4edc) · [minute 1](https://testnet.explorer.nervos.org/transaction/0xfb5c3743827ef77e12471c1bde7dc5069d569ee39adeaf621687e507060d1874) · [close](https://testnet.explorer.nervos.org/transaction/0x8bc0a383270652e072f6fb85b7c289c06c0c945592f15f39aa02b3a1cf29ba16) |
| Security evidence | `npm run evidence` passes over 218 committed testnet transactions | [SECURITY-EVIDENCE.md](https://github.com/luongthanhtung03/ckb-session-kit/blob/main/docs/SECURITY-EVIDENCE.md) |
| ckb-session-kit 2.8.1 | Tagged 24 Dec; 2,046 tests pass with the CKB-VM suites; CI and Vercel green | [tag v2.8.1](https://github.com/luongthanhtung03/ckb-session-kit/tree/v2.8.1) · [`00c9c0a`](https://github.com/luongthanhtung03/ckb-session-kit/commit/00c9c0a) · [run 51465911852](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/51465911852) |
| CrowdCell #16 | Merged 19 Dec after a JoyID rerun on testnet | [PR](https://github.com/alesfer001/CrowdCell/pull/16) · [`4b4a9eb`](https://github.com/alesfer001/CrowdCell/commit/4b4a9eb) · [maintainer's comment](https://github.com/alesfer001/CrowdCell/pull/16#issuecomment-7868793107) |
| Spark grant, ckb-cycle-tools | Approved and accepted 17 Dec | [t/11446/4](https://talk.nervos.org/t/11446/4) |
| Daily demo smoke tests | Green every day 19–23 Dec | [run 50479047129](https://github.com/luongthanhtung03/ckb-session-kit/actions/runs/50479047129) |
| Live demo | All pages with "return by" | [ckb-session-kit.vercel.app](https://ckb-session-kit.vercel.app) |
| Week 11 report | Published 17 Dec | [report](week-11-report.md) |

## What went wrong, and how I fixed it

**A countdown that only worked locally.** The rate-limit countdown showed in
local builds but not on the live demo, so the pay button looked ready too early.
The live wallet check caught it; fixed the same night.

**A push that broke CI.** The /subscribe discovery commit added an evidence log
without linking it from the docs, and the docs test failed in CI. Linked in the
next commit. I now run the full root suite, not just the demo's, before a push.

**Keepers blind to a planted address.** Anyone can create cells under a
subscription's address before it opens; four such transactions hid the owner
from keepers. Fixed in 2.8.1 with a bounded scan of the address's history.

## What I learned

A wallet in a real browser against the live site is a different test from the
same page in a local build. Two of this week's bugs only existed there.

A deadline is only as good as the keepers that act on it, so the keeper's view
of the chain needs the same adversarial review as the lock itself.

## Hours

| Sun 13 | Mon 14 | Tue 15 | Wed 16 | Thu 17 | Fri 18 | Sat 19 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 3 | 3 | 4 |

Total 10 hours.

## After the programme

- ckb-cycle-tools Spark grant, from 21 Dec: cycle reports on pull requests as a
  GitHub Action, and a first run in a CKB repository I do not own.
- Keep ckb-session-kit maintained; CrowdCell's maintainer has asked for a
  follow-up pull request (a notice for other wallets).
