# Housing Main — Model Inputs for Connor

Connor is building the two-year model and handling the bank. Two years at
monthly granularity means the model lives or dies on *timing*, not just totals.
A correct total project cost with a wrong draw schedule produces the wrong
interest carry and the wrong peak funding need.

This file is the handoff: what he gets from us, what he sends back, and the
assumptions in between.

## What we give Connor

| # | Input | Source | Status |
|---|-------|--------|--------|
| 1 | Total project cost by category | `budget-rollup.md` | Not started |
| 2 | Firm vs. allowance split | `budget-rollup.md` | Not started |
| 3 | Construction schedule by month | Rob | Not started |
| 4 | Draw schedule — cost spread across the schedule | Joe + Rob | Not started |
| 5 | Land cost and closing date, if applicable | TBC | Not started |
| 6 | Partnership structure — capital and ownership split | Joe + Rob | Not started |
| 7 | Entity holding the project | TBC | Not started |
| 8 | Revenue assumption once occupied | Joe | Not started |
| 9 | Operating expense assumption | Joe | Not started |

## What Connor gives back

| # | Output | Why it matters |
|---|--------|----------------|
| 1 | Monthly cash flow, months 1–24 | The core deliverable |
| 2 | Peak equity requirement and its month | How much cash is needed and when |
| 3 | Sources and uses | The bank will ask for this first |
| 4 | Construction interest and reserve | Feeds lines 38–39 of the budget |
| 5 | Debt service once converted to permanent | |
| 6 | Loan sizing — LTC and LTV constraints | Often the real cap on the project |
| 7 | DSCR at stabilization | The covenant that usually binds |
| 8 | Break-even occupancy or rent | |
| 9 | Downside case | See below |

## Draw schedule

The piece most likely to be hand-waved, and the one that drives interest carry.
Costs don't land evenly: the foundation and lumber package hit early and hard,
finishes trail late.

| Month | Phase | Draw amount | Cumulative | Notes |
|-------|-------|-------------|------------|-------|
|       |       |             |            |       |

## Assumption register

Anything here is an assumption, not a fact. When one changes, the model gets
re-run — that's the point of writing them down.

| # | Assumption | Value | Set by | Confidence | Notes |
|---|------------|-------|--------|------------|-------|
| 1 | Construction start | TBC | | | |
| 2 | Construction duration | TBC | | | Maine winter matters — a season lost is carry paid |
| 3 | Certificate of occupancy | TBC | | | |
| 4 | First revenue month | TBC | | | |
| 5 | Lease-up / ramp period | TBC | | | |
| 6 | Stabilized occupancy | TBC | | | |
| 7 | Rent or revenue per unit | TBC | | | |
| 8 | Annual rent growth | TBC | | | |
| 9 | Operating expense ratio | TBC | | | |
| 10 | Property tax post-completion | TBC | | | Reassessment after build, not the land rate |
| 11 | Insurance | TBC | | | |
| 12 | Utilities — who pays | TBC | | | |
| 13 | Maintenance reserve | TBC | | | |
| 14 | Management fee | TBC | | | Self-managed by Upward, or a fee line |
| 15 | Construction loan rate | TBC | Connor | | Fixed or floating |
| 16 | Construction loan term | TBC | Connor | | |
| 17 | Loan-to-cost | TBC | Connor | | |
| 18 | Permanent loan rate and amortization | TBC | Connor | | |
| 19 | Equity split Joe / Rob | TBC | | | |
| 20 | Cost overrun assumption | TBC | | | Who funds an overrun, and in what proportion |

## Cases to run

- **Base** — the assumptions above as written.
- **Downside** — the two that actually hurt: construction runs long, and costs
  come in over. Both push interest carry up while pushing revenue right.
- **Rate sensitivity** — if the construction loan floats, the two-year window is
  fully exposed to it.

The question the downside case has to answer: at what combination of delay and
overrun does this stop clearing its debt service, and how much cash does it take
to hold it there?

## Open questions for Connor

- [ ] Which bank, and have they seen the project yet?
- [ ] What do they want in a package, and in what format?
- [ ] Will they lend to a new entity, or do they want an established borrower
      and a guarantee?
- [ ] Personal guarantees — from whom, and joint or several between the partners?
- [ ] Does the bank need appraised value before they'll size the loan?
- [ ] What DSCR covenant should the model be built to clear?
