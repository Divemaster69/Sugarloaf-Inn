# Housing Main LLC — Estimates & Drawings Intake Log

Everything gets a row the day it arrives, priced or not. The ID column is what
budget lines point back to.

**ID format:** `HAM-` Hammond Lumber · `SEB-` Sebago Technics · `SUB-`
subcontractor · `GC-` general contractor · `CITY-` City of Sanford.
A revision gets a **new** ID, not an edit to the old row. The old row stays and
is marked superseded — that history is the audit trail.

## Estimates and quotes

| ID | Date in | From | Document | Building | Plan rev priced | Scope | Amount | Basis | Valid until | Status | Notes |
|----|---------|------|----------|----------|-----------------|-------|--------|-------|-------------|--------|-------|
|    |         |      |          |          |                 |       |        |       |             |        |       |

**Column notes**

- **Building** — `Site` for shared infrastructure, or A/B/C/D. With four
  buildings, an unlabeled estimate is an unusable estimate.
- **Plan rev priced** — which drawing set the number was built against. If the
  estimate doesn't say, ask before logging it.
- **Basis** — `Firm` / `Allowance` / `Budgetary` / `Range` / `Not-to-exceed`.
  Hammond's current takeoffs are `Range` until detailed takeoffs arrive.
- **Valid until** — quote expiry. Lumber pricing moves; a stale quote is a
  planning number, not a price.
- **Status** — `Open` / `Current` / `Superseded` / `Awarded` / `Declined`.

## Drawing sets

What everything else gets priced against.

| ID | Date in | From | Set | Building | Rev | Stamped? | What changed | Estimates affected |
|----|---------|------|-----|----------|-----|----------|--------------|--------------------|
|    |         |      |     |          |     |          |              |                    |

Track separately: Hammond's building plans (4 buildings) and Sebago's civil set
for the site. They revise on different clocks, and a change to one can
invalidate pricing built on the other.

## Outstanding requests

| Requested from | What | Date asked | Chase by | Status | Notes |
|----------------|------|------------|----------|--------|-------|
| Hammond Lumber | Written package scope — inclusions and exclusions | | | Not sent | Highest priority; see `email-hammond-takeoff-request.md` |
| Hammond Lumber | Detailed takeoffs per building | | | Not sent | Currently a range only |
| Hammond Lumber | Design fee refund terms in writing | | | Not sent | |
| Sebago Technics | Current civil set and permit status | | | Not sent | |
| Sebago Technics | Stormwater report and geotech | | | Not sent | |
| Sebago Technics | Engineer's opinion of site cost | | | Not sent | |
| TBC | Labor and construction pricing | | | Not sent | No source identified yet |
