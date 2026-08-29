# Contacts & Entities

Cross-project reference. Most of the key people here work across more than one
venture, so material from them has to be sorted by content, not by who sent it.

> Incomplete and unverified — built from conversation, not from records.
> Correct and extend as things are confirmed.

## The sorting rule

**Sort by context and material. Never by sender, label, folder, or file name.**

This is the default for everything in this repo, not a special case for
particular people. The reasoning:

- **Senders span ventures.** The same two or three people appear across
  unrelated projects. Who sent something says nothing about which project it
  belongs to.
- **Metadata is unreliable.** Labels get applied loosely, threads get forwarded,
  file names get reused. An email labeled for one project is a starting filter,
  not proof.
- **A single thread can carry two projects.** A conversation between partners
  who share several ventures will drift between them mid-thread. So the unit
  being sorted is the *content*, not the message — one email can contain
  material for two projects, or for one project while labeled another.
- **Substitution is the real hazard.** Recurring documents — financial models
  especially — are structurally similar from one venture to the next. A
  wrong-project file doesn't look wrong, it looks right. Wrong numbers in a
  familiar format are much harder to catch than an obviously wrong document.

**In practice:** identify a document from its contents — the entity name, the
site or address, the other parties named, dates that line up. Corroborate
against a second signal before any figure enters a budget or model. Anything
that can't be tied to a project from its contents goes back to Joe as a
question rather than into the work.

## Our entities

| Entity | Notes |
|--------|-------|
| The Sugarloaf Inn | |
| The Loaf Holdings | |
| Upward Hospitality | |
| Upward (upmgt.org) | Domain suggests a management entity; confirm the exact name |
| Housing Main**e**? LLC | Sanford, Maine housing development. **Name unresolved — likely "Housing Maine", not "Housing Main".** See below. |
| Ted's | Joe and Rob are partners here. Nature of the business TBC. |

## People

| Name | Role | Spans |
|------|------|-------|
| Joe | Owner / principal. joe@upmgt.org | All entities |
| Cooper Brambel | Bank financing and financial modeling. Principal of Main Street Capital. | All entities and projects |
| Rob | Partner. Housing Main LLC, Ted's, and further projects expected. | Multiple ventures |

**Everyone above spans multiple ventures.** There is currently no contact in
this repo whose material can be safely attributed by sender alone.

### Name note — the entity

Transcribed as "Housing Main" throughout this repo, but that's probably wrong.
The project email address was described as "the Housing Maine email", and the
project is a housing development in Maine — so **"Housing Maine" is the more
likely name**, with "Main" an artifact of voice transcription.

Not changed yet, because guessing wrong makes it worse. **Confirm against the
operating agreement**, then the folder, entity references, and the repo's
project index all get renamed together.

This is not cosmetic: the wrong spelling means searches silently return nothing
rather than erroring, which reads exactly like "there's nothing there."

### Email addresses

| Who | Address |
|-----|---------|
| Joe | `joe@upmgt.org` |
| Everyone else on the project | The Housing Maine address — exact domain TBC |

Documents live across both. Pulling only from Joe's mailbox will miss threads he
wasn't on, and anything sent as a Drive or file-transfer link rather than an
attachment. See the coverage-gap table in `housing-main/document-register.md`.

### Name note — Rob

Rob goes by two names. The second has only reached me through unclear audio
transcription — rendered variously as "Robois" and "Robyor" — so I don't have a
reliable spelling and haven't guessed one. **Needs confirmation.**

Worth getting right, since a wrong spelling produces silently empty search
results rather than an error. Though by the sorting rule above, his name isn't
a valid filter anyway — it's needed for recognizing him in documents, not for
finding them.

## Vendors & professionals

| Name | Role | Scope |
|------|------|-------|
| Hammond Lumber | Building plans, drafting, material takeoffs and packages | Housing Main |
| Sebago Technics | Civil engineering, site design, permitting | Housing Main |
| City of Sanford | Approvals — Site Plan Review Committee, Planning Board | Housing Main |

## Known name collisions

Things that will produce false matches in any keyword search:

| Collision | Why it matters |
|-----------|----------------|
| "Housing Main" vs. "Main Street Capital" | Share a word; also matches any Main Street address |
| "Rob" | Common substring — matches Robert, Robin, "problem", "robust" and similar in full-text search |

## Projects in this repo

| Folder | Project |
|--------|---------|
| `housing-main/` | Housing Main LLC — four-building development, Sanford, ME |
| `purchasing/lobster/` | Sugarloaf Inn — fresh lobster meat purchasing |
