# Housing Main LLC — Financing & Cash Flow Structure

Structure for the capital stack and a two-year monthly cash flow.

**Cooper Brambel** (Main Street Capital) handles bank financing and builds the
model. He does this across all of our entities and projects, so his Housing Main
work sits alongside a lot of structurally similar material for other companies —
see the scoping note in `document-register.md` before pulling anything of his.

> Nothing below is filled in. This is the spec for what the model needs and
> what it has to produce, not a record of what Cooper has built.

## Why timing matters more than totals

Two years at monthly granularity means the model turns on *when* money moves.
A correct total with a wrong draw schedule produces the wrong interest carry and
the wrong peak equity requirement — which is the number that determines whether
this is fundable.

The structural feature of this project: **four buildings, one shared site.**
Roads, drainage, and utilities largely get built before the first building can
open. So the site cost lands early, entirely, before any revenue exists. If the
buildings phase, building A is carrying infrastructure that buildings B through
D will use. That's a cash flow problem, not a cost problem, and it's invisible
in a total-project-cost number.

## Inputs required

| # | Input | Source | Status |
|---|-------|--------|--------|
| 1 | Total project cost by section | `budget-rollup.md` | Not started |
| 2 | Firm vs. allowance vs. range split | `budget-rollup.md` | Not started |
| 3 | Site infrastructure cost, isolated | `budget-rollup.md` §A | Not started |
| 4 | Per-building cost, by building | `budget-rollup.md` §B | Not started |
| 5 | Land cost and closing date | Operating agreement / P&S | Not started |
| 6 | Capital contributed to date, by partner | Operating agreement | Not started |
| 7 | Ownership and profit split | Operating agreement | Not started |
| 8 | Construction schedule by building | TBC | Not started |
| 9 | Phasing plan — all at once, or sequenced | Joe / Rob | Not started |
| 10 | Unit count and mix | Hammond plans | Not started |
| 11 | Rent assumption by unit type | Joe | Not started |
| 12 | Operating expense assumption | Joe | Not started |

## Outputs required

| # | Output | Why |
|---|--------|-----|
| 1 | Monthly cash flow, months 1–24 | The core deliverable |
| 2 | Peak equity requirement and the month it occurs | How much cash, and when |
| 3 | Sources and uses | First thing a lender asks for |
| 4 | Construction interest and reserve | Feeds `budget-rollup.md` §D |
| 5 | Loan sizing under LTC and LTV | Usually the real cap on the project |
| 6 | Debt service at stabilization | |
| 7 | DSCR at stabilization | The covenant that typically binds |
| 8 | Break-even occupancy | |
| 9 | Downside case | See below |

## Draw schedule

Costs don't land evenly. Site work and foundations hit early; finishes trail.
With four buildings, build this per building plus a site line.

| Month | Phase | Site draw | Bldg A | Bldg B | Bldg C | Bldg D | Total | Cumulative |
|-------|-------|-----------|--------|--------|--------|--------|-------|------------|
|       |       |           |        |        |        |        |       |            |

## Assumption register

Everything here is an assumption, not a fact. When one changes, the model gets
re-run.

| # | Assumption | Value | Set by | Confidence | Notes |
|---|------------|-------|--------|------------|-------|
| 1 | Site work start | TBC | | | |
| 2 | Site work duration | TBC | | | |
| 3 | Building starts, by building | TBC | | | Sequenced or concurrent |
| 4 | Construction duration per building | TBC | | | |
| 5 | Winter shutdown allowance | TBC | | | Maine — a lost season is carry paid for nothing |
| 6 | Certificate of occupancy, by building | TBC | | | |
| 7 | First revenue month | TBC | | | |
| 8 | Lease-up pace | TBC | | | |
| 9 | Stabilized occupancy | TBC | | | |
| 10 | Rent by unit type | TBC | | | |
| 11 | Annual rent growth | TBC | | | |
| 12 | Operating expense ratio | TBC | | | |
| 13 | Property tax post-completion | TBC | | | Reassessed on improvements, not the land rate |
| 14 | Insurance | TBC | | | |
| 15 | Utilities — owner or tenant paid | TBC | | | |
| 16 | Maintenance and replacement reserve | TBC | | | |
| 17 | Management fee | TBC | | | Self-managed by Upward, or a fee line |
| 18 | Construction loan rate | TBC | | | Fixed or floating |
| 19 | Construction loan term | TBC | | | Must cover the full build plus lease-up |
| 20 | Loan-to-cost | TBC | | | |
| 21 | Permanent loan rate and amortization | TBC | | | |
| 22 | Equity split Joe / Rob | TBC | | | From operating agreement |
| 23 | Overrun funding obligation | TBC | | | Who funds an overrun, in what proportion |
| 24 | Grants or subsidy | TBC | | | Depends on what the housing is |

## Cases to run

- **Base** — assumptions as written.
- **Downside** — the two that actually hurt: construction runs long and costs
  come in over. Both raise interest carry while pushing revenue right.
- **Rate sensitivity** — if the construction loan floats, two years is fully
  exposed.
- **Phasing comparison** — all four at once versus sequenced. Concurrent is
  cheaper per unit and faster to revenue; sequenced lowers peak equity. Which
  one is right depends entirely on how much cash is available, and the model is
  how that gets decided.

The question the downside case has to answer: at what combination of delay and
overrun does this stop clearing debt service, and how much cash does it take to
hold it there?

## Open questions

- [ ] Which lender, and have they seen the project?
- [ ] Will they lend to Housing Main LLC directly, or want an established
      borrower and guarantees?
- [ ] Personal guarantees — from whom, joint or several?
- [ ] Does the loan cover all four buildings, or one facility per phase?
- [ ] What DSCR covenant does the model need to clear?
- [ ] Any subsidy or program financing in play?
