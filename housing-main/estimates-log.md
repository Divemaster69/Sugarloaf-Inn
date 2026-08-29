# Housing Main — Plans & Estimates Intake Log

Everything that arrives gets a row here the day it arrives, whether or not it
is priced yet. The ID column is what the budget lines point back to.

**ID format:** source-sequence — `ROB-01`, `LUM-01`, `ARCH-01`, `SUB-01`.
A revised estimate gets a new ID (`ROB-02`), not an edit to the old row. The
old row stays and gets marked superseded. That history is the audit trail.

## Log

| ID | Date in | From | Document | Plan rev priced | Scope covered | Amount | Basis | Valid until | Status | Notes |
|----|---------|------|----------|-----------------|---------------|--------|-------|-------------|--------|-------|
|    |         |      |          |                 |               |        |       |             |        |       |

**Column notes**

- **Plan rev priced** — which drawing set this number was built against. If it
  isn't stated on the estimate, ask before logging. An estimate that can't name
  its plan revision can't be trusted against a moving design.
- **Basis** — `Firm` / `Allowance` / `Budgetary` / `Not-to-exceed`. Allowances
  and budgetary numbers are placeholders, and the bank will read them as risk.
  Track how much of the total is still soft.
- **Valid until** — quote expiry. Lumber especially: a price from six weeks ago
  is not a price. Anything expired gets re-quoted before it goes to Connor.
- **Status** — `Open` / `Current` / `Superseded` / `Awarded` / `Declined`.

## Plan revisions

Track the drawing sets separately — they're what everything else gets priced
against.

| Rev | Date received | From | What changed | Estimates affected |
|-----|---------------|------|--------------|--------------------|
|     |               |      |              |                    |

## Still outstanding

What's been asked for and hasn't come back yet.

| Requested from | What | Date asked | Chase by | Notes |
|----------------|------|------------|----------|-------|
|                |      |            |          |       |
