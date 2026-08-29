# Housing Main LLC — Document Register

The baseline. Everything needed to understand the project, where it comes from,
and whether we have it yet.

**Nothing below has been received.** Status is `Needed` across the board until
documents actually arrive.

## How to get documents to me

**I cannot read your email.** Not "not yet" — there is no mechanism in this
session. It runs in an isolated cloud container that was given this GitHub
repository and nothing else. No mailbox, no Drive, no file share. Knowing the
address `joe@upmgt.org` doesn't grant access to it; that's an identifier for
attribution, not a key.

Two ways to actually get documents in:

1. **Attach files directly in the conversation.** Works today, no setup. PDFs,
   drawing sets, spreadsheets, scans. Best path for the Hammond plans and the
   operating agreement.
2. **Connect Gmail and Drive** at claude.ai → Settings → Connectors, then enable
   them for the session. If the tools don't appear in a session that's already
   running, start a fresh one and they'll load.

### Coverage gap — worth knowing before relying on one mailbox

Joe uses `joe@upmgt.org`. The others on this project use the Housing Maine
address. That means pulling from Joe's mailbox alone will **not** reliably
produce everything:

| Gap | Why it happens |
|-----|----------------|
| Threads Joe wasn't on | Rob, Cooper, Hammond, and Sebago corresponding with each other directly |
| Documents sent as links | Drive or Dropbox links in an email body are not files — reaching them needs access to the drive, not the mailbox |
| Large drawing sets | Civil sets and plan sets are usually too big to attach, so they go via file-transfer links, which expire |
| Anything in the shared mailbox only | Correspondence addressed to the project rather than to a person |
| Documents that never went by email | Anything handed over, portal-hosted, or downloaded from the City |

For a lender package, completeness matters — a missing condition of approval or
a superseded drawing is exactly the kind of thing that surfaces late. If a
shared Housing Maine mailbox exists, connecting that account gives better
coverage of this project than Joe's mailbox does.

## Scoping searches — read before pulling anything

**Sort by content, not by sender, label, or file name.** See `CONTACTS.md` for
the full rule; what it means for Housing Main specifically:

**Everyone central to this project also works on other things.**

- **Rob** is a partner here, a partner at Ted's, and expected on further
  projects. A thread with Rob is not a Housing Main thread.
- **Cooper Brambel / Main Street Capital** handles financing and builds models
  for all of our entities. His Housing Main work sits alongside structurally
  similar material for every other company.

So neither of the two people most likely to be on a Housing Main email can be
used to identify one.

**The Housing Main label is a starting filter, not proof.** Two ways it misleads:
material about this project sits in threads that were never labeled, and
labeled threads drift into other business — a conversation with Rob can move
between Housing Main and Ted's inside the same thread. The unit being sorted is
the content, not the message.

**Substitution is the specific risk on the financing side.** Cooper's models
look alike across entities — same layout, same line items. A model for another
project reads as entirely plausible for this one. Wrong numbers in a familiar
format are much harder to catch than an obviously wrong document.

**What actually identifies a Housing Main document:**

| Signal | Examples |
|--------|----------|
| Entity | Housing Main LLC |
| Location | Sanford, Maine; the site address; the parcel or tax map ID |
| Scale | Four buildings; the unit count once known |
| Parties | Hammond Lumber, Sebago Technics, City of Sanford |
| Approvals | Site Plan Review Committee, Sanford Planning Board, Article XVI |

Two or more of these together is a reasonable identification. One alone is not,
and the sender is never one of them.

**Before any figure enters `budget-rollup.md` or `financing-model.md`,**
corroborate it against a second signal from the table above. Anything that
can't be tied to this project from its contents comes back to Joe as a question
rather than going into the budget.

**Keyword traps:** "Main" matches both Housing Main and Main Street Capital,
plus any Main Street address. "Rob" matches Robert, Robin, and ordinary words
containing the substring.

## 1. Entity and partnership

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 1.1 | Housing Main LLC operating agreement | Joe | Needed | Ownership split, capital contributions, control, distributions. Sets the whole equity side. |
| 1.2 | Certificate of formation / filing | Maine Sec. of State | Needed | Confirms exact legal name, formation date, registered agent. |
| 1.3 | EIN assignment | Joe | Needed | Needed for banking. |
| 1.4 | Capital contribution record to date | Joe | Needed | What each partner has already put in, including the paid design fees. |
| 1.5 | Any partner loans or side agreements | Joe / Rob | Needed | Often the piece a lender finds late. |

## 2. Site control

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 2.1 | Deed or purchase and sale agreement | Joe | Needed | Establishes control and cost basis. |
| 2.2 | Title report | Closing attorney | Needed | Easements and restrictions can constrain the site plan. |
| 2.3 | Boundary and topographic survey | Sebago Technics | Needed | Base for all site design. |
| 2.4 | Tax map / parcel ID and assessment | City of Sanford | Needed | Carrying cost and post-build reassessment. |

## 3. Approvals and permitting

See `approvals-sanford.md` for the status tracker.

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 3.1 | Site plan application as submitted | Sebago Technics | Needed | What was actually proposed. |
| 3.2 | Approved site plan set, stamped | Sebago Technics | Needed | The governing drawings. |
| 3.3 | Planning Board decision with conditions | City of Sanford | Needed | **Conditions of approval are budget items.** Often overlooked. |
| 3.4 | Site Plan Review Committee comments | City of Sanford | Needed | Shows what the city pushed back on. |
| 3.5 | Subdivision approval, if applicable | City of Sanford | Needed | Depends on how the four buildings are configured. |
| 3.6 | Zoning determination / zone and dimensional compliance | City of Sanford | Needed | Density, setbacks, height, parking. |
| 3.7 | State permits — DEP stormwater, site location, wastewater | Sebago Technics | Needed | Confirm which apply. |
| 3.8 | Traffic movement permit or MDOT entrance permit | Sebago Technics | Needed | If access is on a state road. |
| 3.9 | Utility will-serve letters — water, sewer, power | Sebago Technics | Needed | Capacity is a real constraint, and connection fees are real money. |
| 3.10 | Building permits | City of Sanford | Needed | Not yet, but track the fee basis. |

## 4. Engineering and technical — Sebago Technics

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 4.1 | Full civil drawing set, current revision | Sebago Technics | Needed | Site layout, grading, utilities, drainage. |
| 4.2 | Stormwater management design and report | Sebago Technics | Needed | Frequently a major and underestimated cost. |
| 4.3 | Geotechnical / soils report | Sebago Technics | Needed | Ledge and poor soils are the classic budget-breaker in Maine. |
| 4.4 | Utility design — water, sewer, power, telecom | Sebago Technics | Needed | Off-site extensions can dominate site cost. |
| 4.5 | Site infrastructure cost opinion, if prepared | Sebago Technics | Needed | Engineer's estimate is the starting point for site budget. |
| 4.6 | Sebago proposal / contract and fee schedule | Sebago Technics | Needed | Soft cost line, plus what's still owed. |
| 4.7 | Correspondence file with Sebago | Joe's email | Needed | Open technical issues live in the email thread, not the drawings. |

## 5. Buildings — Hammond Lumber

One row per building. Fill in the identifiers once the plans arrive.

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 5.1 | Building A — plan set and revision | Hammond Lumber | Needed | |
| 5.2 | Building B — plan set and revision | Hammond Lumber | Needed | |
| 5.3 | Building C — plan set and revision | Hammond Lumber | Needed | |
| 5.4 | Building D — plan set and revision | Hammond Lumber | Needed | |
| 5.5 | Material takeoff / package price per building | Hammond Lumber | Needed | Currently a range, not a detailed takeoff. |
| 5.6 | Written scope — what each package includes and excludes | Hammond Lumber | Needed | **The most important missing document.** See below. |
| 5.7 | Design fee invoices paid to date | Joe | Needed | Establishes the refund claim. |
| 5.8 | Design fee refund terms in writing | Hammond Lumber | Needed | Published terms refund design fees against a material purchase. |
| 5.9 | Package price validity / expiry and escalation terms | Hammond Lumber | Needed | Lumber pricing moves. A stale quote is not a price. |

## 6. Construction

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 6.1 | General contractor — identified? | Joe / Rob | Needed | Not yet established who builds this. |
| 6.2 | Labor and construction estimates | TBC | Needed | Nothing on labor exists yet. The largest gap in the budget. |
| 6.3 | Subcontractor quotes — sitework, foundation, MEP | TBC | Needed | |
| 6.4 | Construction schedule by building | TBC | Needed | Drives the draw schedule and interest carry. |

## 7. Financing

| # | Document | Source | Status | Why it matters |
|---|----------|--------|--------|----------------|
| 7.1 | Two-year model for Housing Main | Cooper Brambel | Needed | **Confirm it's this project's** — see scoping note above. |
| 7.2 | Lender contact and term sheet | Cooper Brambel | Needed | Which bank, and how far along. |
| 7.3 | Loan application package as submitted | Cooper Brambel | Needed | Shows what the bank has already been told. |
| 7.4 | Sources and uses | Cooper Brambel | Needed | |
| 7.5 | Correspondence with the lender | Cooper Brambel | Needed | Open conditions live in the thread. |
| 7.6 | Appraisal | Lender | Needed | Usually sizes the loan. |
| 7.7 | Financial statements for guarantors | Joe / Rob | Needed | Lender will ask early. |
| 7.8 | Any grant, subsidy, or housing program applications | Joe | Needed | Maine has workforce and affordable housing programs; eligibility depends on what this is. |

## Priority order

If everything can't come at once, this is the order that unblocks the most:

1. **Operating agreement** (1.1) — nothing on the capital side can be structured without it.
2. **Hammond package scope, in writing** (5.6) — determines what fraction of building cost is actually covered. Everything in the budget keys off this.
3. **Planning Board decision with conditions** (3.3) — conditions of approval are unbudgeted costs until they're read.
4. **Sebago civil set and stormwater report** (4.1, 4.2) — the site cost driver.
5. **Geotech report** (4.3) — ledge risk. Cheap to know, expensive to discover.
6. **Hammond plans and takeoff ranges** (5.1–5.5) — the building side.
7. **Cooper's existing model, if one exists** (7.1) — if there's already a
   two-year model for this project, that's the baseline to build on rather than
   starting fresh. Verify it's Housing Main's before using any of it.
