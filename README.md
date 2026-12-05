# Superdesk

A multi-agent options research desk that runs locally, stays paper-only, and is built to say no.

## What it is

Superdesk is a personal options research desk. A small group of intel-only bots propose and rank ideas. The desk itself runs on an NVIDIA Jetson AGX Thor on the local network. It marks a paper book, enforces a fixed set of risk rules, and never places an order.

On the paper book it will open defined-risk option spreads — the most that can be lost on a spread is known before it is opened — and up to two cash equity positions. Standard credit spreads are taken in the 21–45 days-to-expiry window. A same-day (0DTE) path exists, but as of 4 December 2026 it only logs what it would have proposed. It does not open those trades.

There is no live track record and no claim about profits. The interesting part of the desk is not how often it trades. It is how often it refuses to.

This is a research project. Nothing on this page is investment advice, a solicitation, or an offer to manage money or place trades for anyone else.

## Architecture

Intel-only seats research and rank. They do not book, and they do not talk to a broker. MacBot routes work between them. It does not research ideas itself, does not write the desk's record, and does not open a position. The Thor desk re-prices every candidate on live, executable quotes and runs every gate. The only book is a paper book. A human approval gate sits in front of every code change, not in front of each paper tick.

```mermaid
flowchart LR
  Seats["Intel-only seats<br/>ROTATION · GAMMA · DIP<br/>WHY · LONG · SHORT"] --> Route["MacBot routes"]
  Route --> Desk["Desk on NVIDIA AGX Thor<br/>re-price on live quotes<br/>run every gate"]
  Quotes["Broker API<br/>read-only quotes"] --> Desk
  Desk -->|"every gate passes"| Paper["Paper book"]
  Desk -->|"any gate fails"| No["No trade"]
  Human["Human approval gate<br/>build → independent critic → yes<br/>then install, with backup and rollback"] --> Desk
```

The seats are ROTATION, GAMMA, DIP, WHY, LONG, and SHORT. They are research seats only. The broker connection is used for read-only quotes. The desk never posts an order to it.

## Guardrails

These rules are enforced in code. A candidate that fails any of them is refused.

- Never place an order. Never POST to a broker. The desk stays disarmed.
- Never invent a price. Never decide on mid prices. Entry, take-profit, stop, and hard-close decisions use the executable (natural) price: short bid minus long ask to enter, short ask minus long bid to exit.
- Defined risk only. Credit spreads with a long leg that caps the loss. No naked short options.
- At most two open spreads, and at most two equity slots.
- Rule A: the natural credit must be at least one quarter of the strike width, at a short-leg absolute delta of 0.30 or lower.
- Value check (EV gate): the natural credit must also be greater than `|short delta| × width`. Both floors apply; whichever is higher binds.
- Standard spreads must expire in 21–45 days. Liquidity and earnings-day checks still apply.
- Equity opens also need a room-to-run score of at least 1.5R, where R is the desk's 3% stock stop. The score is the distance from entry to the nearest prior high above it, divided by that stop. The candidate highs are the prior-day, 5-session, 20-session, and 52-week highs, from completed sessions.
- Same-day (0DTE) spreads, if they were ever allowed to open, would have to be closed the same day: take profit at 50% of the credit, stop at twice the credit, last entry 09:55 PT, hard close at 12:45 PT, no early-close days. The finder that would propose them is installed in **log-only** mode. It scans SPY and QQQ every trading day, and single names on Fridays, and writes down the best candidate and why it failed. It does not call the open path.

Standing limits, in one place:

| Limit | Rule |
|---|---|
| Book | Paper only. At most 2 spreads and 2 equity slots. |
| Structure | Defined-risk credit spreads. No naked shorts. |
| Pricing | Executable (natural) prices only. Never mid. Never invented. |
| Credit | Natural credit at least 1/4 of width, and greater than short-delta absolute value times width. |
| Short strike | Absolute delta of 0.30 or lower. |
| Expiry | 21–45 days, or same-day under the 0DTE rules above. |
| Equity room | ≥ 1.5R to the nearest prior high above entry, where R is the 3% stop. |
| 0DTE finder | Log-only. 06:35–09:55 PT, every 15 minutes. No opens. |

## How a change gets in

A patch is not installed because the person who wrote it thinks it is done. The path is the same every time:

1. **Build** on a separate box. Stage the new files, write an install script and a rollback script, and run a self-test plus a dry run that must write nothing.
2. **Independent critic.** A reviewer who did not write the patch re-runs the tests, writes probes for the failure cases, and issues a verdict. The builder does not grade their own work.
3. **An explicit yes** from the operator, after the critic's verdict is in.
4. **Install** with a backup of the live files. A second install of the same patch is refused. A tampered stage file fails the self-test and rolls back. Installs are refused during the desk's live window, 06:25–13:05 PT and 16:55–17:05 PT, so a change cannot land in the middle of a tick.

### Example: the 0DTE finder, three critic rounds

Fix 14 is the same-day-spread finder, stacked on an earlier change that only made 0DTE spreads *legal to manage*. The finder shipped in log-only mode after three independent reviews on 4 December 2026.

- **Round 1 — install after small fixes.** The critic found two real gaps. First, a single bad quote on a far out-of-the-money spread could be treated as a stop and book a fake full loss; the mid was blanked as out of range, and the executable buy-back looked like a disaster. The fix: only take that path when the underlying price confirms the spread is actually in the money. Second, the finder did not honor a same-name close from earlier in the day, so it could have proposed a new same-day spread in a name just stopped. The fix: skip those names, and do not even fetch their chain.
- **Round 2 — install after small fixes.** The first two gaps were closed, and log-only mode was in. The critic then found two evidence bugs, not safety bugs. When the four-slot book was full, the logger never ran, so the week of evidence would have gone silent. And the 15-minute cadence slipped to about 20 minutes because each tick starts a few seconds late; a strict 15-minute gate skipped the scan. The fixes: in log-only mode, keep scanning after the book is full (trade mode unchanged), and allow 90 seconds of slack so a slightly early tick still counts, without allowing a double scan on a 10-minute gap.
- **Round 3 — install as is.** The critic confirmed both evidence fixes were in, matching the suggested patch. The self-test, 22 targeted tests, the 224-test desk suite, 29 deliberate-breakage checks, and nine install simulations all passed, including a window abort, a refused install on the wrong base, and an automatic rollback after a tampered file. The shipped default stayed `log_only`. Three further hardenings are listed as required before any switch to trade mode, and they were not built.

That is the point of the loop: each round caught something the previous one missed, and the desk did not start proposing 0DTE trades in order to "finish" the feature.

## What the desk actually prints

These lines are taken from real self-tests, a dry-run install simulation, and a replay of Friday's close as a proxy for the next Monday's same-day chain. Sensitive host, path, and credential detail is not included.

Self-test of the installed finder, defaulting to log-only:

```
SELFTEST_OK p14 last_entry=09:55 finder_mode=log_only universe=SPY/QQQ+fridays start=06:35 max_rows=1 per_day=1 yield_last_slot=True
```

The same install simulation's dry run, against the paper book:

```
DRYRUN done: nothing written, no opens, no closes
```

A checklist replay of the December 7 SPY and QQQ chains, captured at Friday's close, plus a live same-day META snapshot from 4 December 2026 at 06:35 PT. Nothing passed.

```
== SPY (Dec 7 chain at Fri close, proxy) spot 728.14: 70 spreads with |short delta| 0.05-0.30 tried, 0 PASS
== QQQ (Dec 7 chain at Fri close, proxy) spot 654.56: 95 spreads with |short delta| 0.05-0.30 tried, 0 PASS
SUMMARY {'SPY': (0, 70), 'QQQ': (0, 95), 'META': (0, 3), 'MRK': (0, 0), 'KHC': (0, 0)}
```

The finder itself, on those same proxy chains, also proposed nothing. Its best SPY and QQQ candidates still failed both floors; the EV gate was the tighter one:

```
SPY pairs=45 best: short=722.0 long=720.0 width=2.00 natural=0.38 |delta|=0.273 rule_a_need=0.50 ev_need=0.55 shortfall=0.17(ev) fails=natural_lt_quarter_width+ev_natural_not_positive | QQQ pairs=65 best: short=645.0 long=642.0 width=3.00 natural=0.53 |delta|=0.256 rule_a_need=0.75 ev_need=0.77 shortfall=0.24(ev) fails=natural_lt_quarter_width+ev_natural_not_positive | META pairs=3 best: short=642.5 long=637.5 width=5.00 natural=0.89 |delta|=0.286 rule_a_need=1.25 ev_need=1.43 shortfall=0.54(ev) fails=liquidity+natural_lt_quarter_width+ev_natural_not_positive
```

## The non-obvious angle

The desk is designed to say no.

Rule A and the EV gate are easy to agree with and hard to satisfy at the same time. Credit has to be large enough to pay for the risk, and the short strike has to stay far enough from the money that the spread is usually worthless at expiry. On short-dated chains those two demands almost never meet.

The replay above is the concrete case: **0 of 70 SPY spreads and 0 of 95 QQQ spreads** in the 0.05–0.30 short-delta band passed. Every one failed both the quarter-width credit floor and the EV gate. The finder's tighter scan of the same chains (45 SPY pairs, 65 QQQ pairs) also produced zero proposals. The closest misses were still short of the EV floor.

That is not a bug in the scanner. It is the system doing the job it was given. A week of log-only 0DTE scans, starting 7 December 2026, will record the same shortfall on live morning quotes, every 15 minutes, without opening a trade. The rule stays until the evidence says otherwise.

## Status

As of 4 December 2026:

- The desk is paper-only. It has no live, real-money track record, and this page makes no performance claim.
- Defined-risk credit spreads in the 21–45 day window, under Rule A, the EV gate, and a two-spread cap, are the standing open path.
- The 0DTE finder is installed in log-only mode for one week of evidence, starting 7 December 2026. On a Monday it is expected to log 14 scans (28 chain reads) between 06:35 and 09:50 PT, including when the paper book is already full, and to open nothing. A decision about whether same-day spreads may ever be proposed comes after that week, not before it.
- Three hardenings remain before any 0DTE trade mode could be considered: a tighter check on barely in-the-money bad quotes, isolation of the finder's retry budget from the rest of the tick, and a guard so the mark-and-close job still runs if an earlier step in the same tick fails.
- This repository is a public description. It does not contain the desk's source, credentials, or broker configuration.

The honest goal is a desk that can be left alone because it will refuse a bad idea, not a desk that needs to find a trade every morning.

This page describes a personal research project. It is not investment advice and not a solicitation.
