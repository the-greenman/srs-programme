# Reversals: where a nested level takes the opposite pole

Working paper, 2026-11-29. The owner's principle: a container should be a fractal of the whole system
as far as is practical; a nested system may reverse a polarity preference; this may be what stops
infinite recursion; and a reversal must be made consciously, with its consequences understood.

This paper lists every reversal found in the three grid inventories and in the approved container
design, and sorts them: made consciously, made by accident, or not yet ruled.

## 1. The practice already exists

Three standing decisions already set a different pole for each layer, and say so.

| Decision | What it rules | The layers, and their poles |
|---|---|---|
| 5f8204bc, "Retirement has one way per layer" | How a thing is retired | Definitions: by deletion, with version history. Substrate entries: by status, because they are addressed by key. Instances: by supersession. |
| 2e0cd70a, "Carry meaning you do not recognise" | Unknown content | Instances: never fails a load, and is carried. Definitions: rejected, because they are the trust boundary. |
| 1e7c0c8e, "Retirement rules speak at two levels" | What the standard requires | The standard: says what is possible. A governed repository: adopts what is required. "A generic tool defines what is possible, not what every corpus must do with it." |

So per-layer polarity is established practice. What has been missing is a name for it and a test.

## 2. The nesting, and the pattern

The system nests in this order: the standard; a package of definitions; a repository; a container; a
record; the values and state inside a record.

| Axis | Outer levels | Inner levels |
|---|---|---|
| Change (Versioning) | Definitions: increment, never edit | Records: edited in place. State: mutates in place. |
| Naming (Identity) | Between things: ids | Inside a record: values keyed by field name. Substrate: keys. |
| Unknown content (Portability) | Definitions: rejected | Instances: carried |
| Retirement (Succession) | Definitions: deleted | Instances: superseded |
| Requirement (Governance) | The standard: possible | A repository: required |
| Shape (Containment) | Records and relations: a graph | Where a container lives: a tree |

Each row is one axis, and somewhere on the way inward it flips. Each flip is where the outer level's
machinery stops: a record is not versioned, so there are no versions of versions; a value is keyed by
name, so there are no ids of ids. That fits the owner's suggestion that reversal is what stops the
recursion. It is a reading of six cases, not a proof.

## 3. Reversals made consciously

| # | Reversal | Ruled in | Its test | Consequence, as stated or found |
|---|---|---|---|---|
| R1 | State mutates in place, inside meaning that changes only by increment or successor | 2a1e1590 | A field is state only if it is bound to a Lifecycle | Transitions leave no trace. The return trigger named then has now fired. |
| R2 | Records are edited in place; succession is possible, not required | 1e7c0c8e | The standard enables; a repository adopts | Instance history lives only in git. There is no `updatedBy`. |
| R3 | Record values are keyed by field name, not field id | 7d3dda60 | Identity is recovered through the pinned Type | "Readable keys become load-bearing." Field names with more than one id: 26 / 17 / 15. |
| R4 | Filters and dispatch follow a Type by name (keyed), while instances pin by id | c8704763 | Presentation and dispatch follow lineage or keyed; instances pin | A stated concession to practical expression. |
| R5 | Substrate entries are addressed by key and retire by status | 5f8204bc, c8704763 | Instance data cannot pin a key to a version | A key must keep resolving after it is retired. |
| R6 | Instances carry unknown content; definitions reject it | 2e0cd70a | Definitions are the trust boundary | Carried content can be schema-invalid and still load. |
| R7 | A definition can be overwritten at the same id and version | e5828aa8 | Only until the first public release | A version number alone cannot tell two contents apart. |
| R8 | An export may be a tree, though the system is a graph | Owner, 2026-11-28 and 29 | The tree belongs to the export | The OKF export drops entries, depth and order, and re-derives nesting. |
| R9 | A container lives in one home (a tree), though records are in many containers | Owner, 2026-11-29 (D3, D4) | Only `home` is a tree | The child declares the edge, so a parent's scope grows without the parent being edited. |
| R10 | `contains` gives each record one parent | The spine ruling; muDemocracy "one-home: keep it, fix the data" | A rendered tree needs one place for each record | 158 double parents had to be removed from muDemocracy. See 5.1. |

Every one of these has a ruling. R1 has an exact test. The others have a test that can be read out
of the decision, and it should be written down as one.

## 4. Reversals made by accident

Nobody ruled these. Each takes the opposite pole from its level's own rule.

| # | What happens | The rule it breaks | Status |
|---|---|---|---|
| A1 | A container head refuses unknown keys | R6: a container is instance-layer, so it carries | Owner ruled the fix, 2026-11-29 |
| A2 | Nesting is found from where an anchor sits | Containment: declaration over location | Fixed by `home` |
| A3 | A heading field switches on a recursion | Assertion: statement over side-effect | Fixed by the approved design |
| A4 | The default presentation is the first one marked default | Repository: catalog over circumstance | Clean-up |
| A5 | Fields, Vocabularies and Lifecycles resolve by first match | Reference: highest installed version | Clean-up; RFC-055 already says so |
| A6 | Eight aliases still accept old names | Description: "the old name does not linger" | Clean-up, in revision 13 |
| A7 | Delete removes a record from containers and does not say so | Assertion: statement over side-effect | Clean-up, in revision 13 |
| A8 | The engine rewrites on save: order, aliases, dropped keys | Governance: migration over drift | Clean-up |
| A9 | The grid's own decision was edited in place | Succession: successor over overwrite | Record as a correction |

One case is ruled and still sits badly. For invariants, "placement is the ratification act": a
directory decides a record's standing. It was ruled (srs#410) and guarded. It reverses Containment's
own preference inside the spec repository, and the ratification does not travel with the record. I
would treat it as conscious, with a consequence not yet named: it is an act stored as a place.

## 5. Not yet ruled

### 5.1 Two trees

The charter decision on containers says "one tree, not two": the part-of tree. The approved design
adds a second, the home tree, and makes `contains` "one relation among others".

- `contains` is a tree because a rendered document needed one place for each record. That is R10.
- Under the approved design, a document's shape is declared in `nest`. A record with two `contains`
  parents can be shown under each, as a reused part is, with the open-path rule to stop loops.
- So the reason for R10 weakens. The question is whether `contains` stays a tree.

By the principles: the system is a graph, and a tree is fitted to an export. That argues for letting
`contains` be a graph and keeping only `home` as a tree. Against it: muDemocracy's own check found
real harm from double parents, in a tool that walked `contains` with a map keyed by child.

**Proposed:** keep one parent per record for `contains` through revision 13, because tools depend on
it, and rule on it afterwards with evidence from the new renderer. State in the successor decision
that there are two trees and what each is for: part-of for meaning, home for place.

### 5.2 A container's outline is edited in place

A container has no version and no successor. Its outline changes by edit.

By the principles this is a legitimate reversal, of the same kind as R1. A container "carries no
meaning of its own" (0750c62f); its outline is arrangement. Meaning changes by increment; arrangement
may change by edit.

**Proposed test:** an edit in place is allowed for what makes no claim about the records: order,
depth, listing, `home`, `name`. It is not allowed for the anchor, because the anchor says what the
container is the inside of. Changing an anchor makes a different container.

**Consequence to accept:** a container's history lives in git, as a record's does (R2).

### 5.3 Who set a home

A container carries no attribution. The migration will set about 170 homes by inference.

By the principles: attribution is "optional, single-shaped, never authority" (16b20c56), and a
container should be a fractal of the whole as far as is practical. Records, notes and relations carry
`createdBy`. A container should carry the same, in the same shape, and no more.

**Proposed:** `createdBy` on a container, as on a record. No `updatedBy`, because nothing else has
one. A home set by the migration is reported in the migration report, and the report is the
testimony. No new machinery for promotion in this revision.

## 6. The rule, proposed for the compass

> A nested level may take the opposite pole from the level that holds it. The reversal is valid when
> a decision states it, gives the test for what it covers, and names its consequence. A reversal
> stops the outer level's machinery at that boundary: it is not repeated inside. What crosses the
> boundary between the two levels keeps the outer level's contract. A difference from the outer level
> with no such decision is an accident, and is corrected or ruled.

And the fractal check for a nested system, such as a container:

> For each cell, ask what the whole has there. The nested system has the same thing in the same form,
> or a stated reversal, or a stated reason it is not practical.

## 7. The container, run through the grid

| Cell | The repository has | The container has, or should | Kind |
|---|---|---|---|
| Versioning | A revision number | Nothing; edited in place | Reversal (5.2) |
| Identity | A repository id | An id | Same |
| Description | A title, a description | A title, a description, and one `name` | Same; two names to settle |
| Attribution | Nothing | `createdBy` | Same form as a record (5.3) |
| Succession | Migrations | Nothing | Reversal (5.2); stated |
| Containment | A root, and the set of containers | Entries, and `home` | Same, one level down |
| Reference | References by id and locator | The anchor, `home`: by id | Same; strength to declare |
| Assertion | Relations | None: a relation cannot point at a container | Not practical now; stated |
| Governance | A revision gate | Nothing | Reversal; stated |
| Repository | The manifest as catalog | The head file as catalog of its entries | Same |
| Conformance | Validation | Validation, and fixtures | Same |
| Portability | Archive; unknown content carried | A slice; unknown content carried | Same (A1 fixes it) |

Nine cells the same, three reversed, all three on the Fire column: the container does not change by
version, has no successor and no gate. That is one coherent reversal, not three: **a container is
arrangement, and arrangement is edited.**

## Not checked

Whether every decision's test is written as plainly as I have read it. The engine's behaviour for A4
to A8, which comes from sweeps that are being re-verified with the clean-up inventory.
