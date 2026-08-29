# Housing Main — Project Working File

Partnership build with Rob. Plans and estimates are starting to arrive; this
folder is where they get logged, reconciled, and turned into the numbers Connor
Cooper needs for the financing model.

> **Status: scaffolding.** Every table below is empty on purpose. Nothing in
> this folder is filled in with real figures yet — see "What's still needed."

## Who's doing what

| Who | Role on this project |
|-----|----------------------|
| Joe | Owner side. Decisions, scope, final budget of record. |
| Rob | Partner. Building plans and construction estimates. |
| Lumber yard | Materials takeoff and lumber package pricing. |
| Connor Cooper | Banking and budgets. Building the two-year model. |

## The documents

| File | What it's for |
|------|---------------|
| `estimates-log.md` | Intake register. Every plan and estimate as it arrives, with its revision and date. |
| `budget-rollup.md` | The single budget of record. One line per scope, each traced back to a source document. |
| `model-inputs-connor.md` | What Connor gets from us for the two-year model, and the assumptions behind it. |
| `email-rob-estimate-format.md` | Draft note to Rob on how estimates come in so they stay comparable. |

## Three rules that keep this from going sideways

**1. Every budget line names its source.** When the bank asks where a number
came from, the answer is a document ID in `estimates-log.md`, not a memory.
Connor is going to be asked this.

**2. Price the same revision.** Plans will revise. The moment Rob sends a new
set, the lumber takeoff priced against the old set is stale — it is a different
building. Log the revision, and never let a rev 1 takeoff sit in the model next
to a rev 3 estimate.

**3. Rob's estimate and the lumber quote overlap.** This is the most likely way
this budget ends up wrong. If Rob's construction number already carries
materials, and the lumber package is also entered as a line, the framing scope
is in the budget twice. Before anything goes to Connor, settle one question in
writing: **is the lumber package inside Rob's estimate, or alongside it?**
Mark it on every line in `budget-rollup.md`.

## What's still needed

Open items — none of these are known yet, and the model can't firm up without
them:

- [ ] **What the project actually is.** Unit count, square footage, site,
      and whether this is workforce housing, rental, or for sale. Everything
      downstream keys off this.
- [ ] **Deal structure with Rob.** Capital split, ownership split, who is on
      the note, how Rob's labor or fee is treated — contributed capital or a
      paid line in the budget. Connor cannot model equity without this.
- [ ] **Which entity holds it.** The Loaf Holdings, Upward, or a new one.
      Drives the loan application and the tax treatment.
- [ ] **Financing shape.** Construction loan size, rate, term, interest
      reserve, and whether it converts to permanent debt.
- [ ] **Timeline.** Target start and occupancy. The two-year model is a
      monthly cash flow, so these dates set the whole draw schedule.
- [ ] **Site control.** Is the land owned, under contract, or still being
      looked at? Cost basis and closing date if applicable.

## A note on this repository

This repo is **public on GitHub**. Partnership terms, loan pricing, Connor's
model, and Rob's estimates are not things to leave in a public repo. Worth
making it private before real numbers go in — that's a one-click change in the
GitHub repo settings, and it should happen before the next commit that carries
actual figures.
