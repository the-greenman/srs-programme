# Pattern Grid inventory: the Fixed lines

Lines 2 and 5: Identity ↔ Assertion (Taurus–Scorpio) and Succession ↔ Conformance (Leo–Aquarius).
First pass, 2026-11-29. Built from each cell outward. Counts are spec / srs-programme / muDemocracy.
Placements are relative and may move. Confidence: firm, leaning (has a neighbour), open.

## How much each cell is ruled

| Cell | Census entries | Decisions tagged | RFCs naming it | Checks (of 70) |
|---|---|---|---|---|
| Identity | 21 | 6 | 10 | 6 |
| Assertion | 6 | 0 | 1 (a draft) | 4 |
| Succession | 6 | 2 | 0 | 2 |
| Conformance | 77 | 9 | 15 | 29 |

## Line 2, pole 2: Identity (identifier over label, outputs too)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| Ids on records, relations, containers, repositories, documents | Instance | Firm | |
| `id` on every definition kind; a field's id is stable | Definition | Firm | |
| A duplicate id is fatal | Repository | Firm | Repository |
| Field ids in generated schemas; typed diagnostic codes | Output | Firm in rule, partial in code | |
| `identityFieldId` on a Type | Type | Leaning | Description |
| `identityInstanceId`, `anchorInstanceId` | Container | Leaning | Containment |
| The Address, with a repository id | Registry | Leaning | Reference |
| A lifecycle state's id, derived from its owner and key | Substrate | Open | Description: the only id made from a name |

- **Honoured:** callers cannot set an instance id. URIs are id-based. No relation in any corpus has a
  dangling endpoint.
- **Reversed, a label does the work:**
  - Record values are keyed by field name.
  - `relationType` is a key string, and engine behaviour hangs on the literal words `contains`,
    `precedes` and `derived-from`.
  - A fallback ladder (`title`, `heading`, `name`, `label`, type name) labels any record whose Type
    has no identity field.
  - About 80 diagnostic sites carry no code, and one severity test matches on a message prefix.
  - `containerType` is a label beside the anchor's Type.
- **One capability, eight forms** of "which thing is this": a random id; an id derived from a key;
  `namespace/name`; a key string; local ids for sections and stages; a note section's name used as an
  id; a file-name slug with an id fragment; the Address.
- **Empty:** a container entry has no id of its own. Nor has a state transition, nor a diagnostic.

## Line 2, pole 8: Assertion (statement over side-effect)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| The relation: its source asserts it | Relation | Firm | |
| Membership is declared; no relation causes it (RFC-034) | Container | Firm | Containment |
| A lifecycle obligation: this state requires that relation (RFC-022) | Lifecycle | Firm | The hinge, below |
| Relation type definitions | Substrate | Leaning | Reference |
| `contains` as part-of; `precedes` as a claim | Relation | Leaning | Containment |
| Relations shown in a Composition | Composition | Leaning | Description |
| Prohibitions on relation types (RFC-048, draft) | Substrate | Open | Conformance |

- **Honoured:** an inverse relation is refused, never rewritten. Nothing migrates on load. Repair runs
  only when asked.
- **Side effects found:**
  - Deleting a record removes it from every container and promotes its descendants. Those removals are
    not in the result the caller gets back.
  - Deleting a container can delete the records held only there.
  - Creating a relation that already exists does nothing, silently.
  - A successor's relation type is taken from the lifecycle when the caller gives none.
  - A transition can create a record and a relation.
  - Fork and duplicate always write `derived-from`.
  - Type name and namespace are stored on every typed record, as derived state.
  - The renderer drops members that a `contains` ancestor will render.
  - The core package is merged into every repository with no statement of it.
- **One capability, eight forms** of "A stands in a relation to B": a relation; a reference-valued
  field; a source reference; a container entry; a child list; `extends`; lineage; `meta.derivedFrom`.
- **Empty:** no decision is tagged with this cell. A relation cannot point at a container, a
  definition or another repository. A state transition asserts nothing.

## Line 2: between the poles

| Object | What it binds | Confidence |
|---|---|---|
| The relation | Two identities to one statement | Firm; Reference |
| A record's Type pin | An identity to the contract its statements are read under | Leaning; Versioning |
| The identity field; the identity and anchor pointers | An identity to the statement that names it | Firm |
| A container entry | An identity to a declared selection | Leaning; Containment |

**Motion, as ruled.** Evolution over continuity, until the first full public release. Then: "the
temporal default reverses to Continuity… A breaking change requires an explicit version boundary,
migration and compatibility analysis, recovery evidence, and ratification… the burden of proof moves to
the proposed change."

**Nothing marks the release.** There is no flag, version or revision for it, and the engine has no
such notion.

**What the flip changes:**
- An upgrade that overwrites a definition at the same id and version becomes a refusal.
- An in-place change to a Composition's title needs a new version.
- The allowance for corrections narrows.
- Renames rest on the migration rule alone.
- RFC-048's warnings may become errors.

**What still depends on being allowed to evolve:**
- A reader that refuses every revision but the current one, with no fallback.
- 18 migrations that rewrite in place.
- Backward compatibility waived in the engine by ruling.
- Pending renames in the code.

## Line 5, pole 5: Succession (successor over overwrite)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| `supersedes` and `refines` relations; successor, fork and duplicate commands | Record | Firm | |
| The `superseded` state, with its obligation | Lifecycle | Firm | |
| One retirement per layer: deletion, status, supersession | Process | Firm | |
| Correction against refinement | Process | Firm | |
| `derived-from` | Relation | Leaning | Attribution |
| Lifecycle transitions | Lifecycle | Leaning | Versioning |
| Migrations | Repository | Leaning | Governance |

- **Use:** `supersedes` 7 / 2 / 6; `refines` 11 / 222 / 160; `derived-from` 3 / 1,095 / 870.
- **Overwrites:**
  - A record update replaces in place, and can rewrite the Type version.
  - Transitions leave no trace.
  - A container's outline is edited in place.
  - The link and the state disagree: `supersedes` targets that are not in the `superseded` state
    number 6 / 1 / 3. Six such edges join decision records, and no decision is in that state.
  - The grid's own decision was edited in place a week after it was made. Its scope says refinements
    are "successor decisions, not silent edits".
- **One capability, eight forms** of "replaced by": a `supersedes` edge; a `superseded` state; a
  definition version; a substrate status; an RFC's "Superseded" status; a "Supersedes" header line;
  `meta.derivedFrom`; a package's `deprecated` status.
- **Empty:** no successor mechanism for containers, relations, notes or the manifest. Nothing in the
  standard requires succession for records. A successor is not placed in its predecessor's
  containers. No RFC names this cell.

## Line 5, pole 11: Conformance (one way over many)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| The schemas, and the check that they match the model | Schema | Firm | |
| Invariant records; the registry of 70 checks | Process | Firm | |
| Severities; fatal against resolve-downward | Engine | Firm | Repository |
| Cross-field rules on a Type (RFC-019) | Type | Firm, and unused: 0 / 0 / 0 | |
| Conformance fixtures; the rendering baseline | Process | Leaning | Portability |
| Allowlists | Process | Leaning | Governance |

- **Two ways for one goal:**
  - Text diagnostics beside structured ones; six spellings of a diagnostic code.
  - Four severity lists beside the main one.
  - Eight aliases kept for old names.
  - A lifecycle reached inline or by reference.
  - Update in replace and in merge mode.
  - `relationType` bare and namespaced for one concept.
  - The engine runs two of the four fixture sets.
- **One capability, nine forms** of "is this right": a schema; an invariant; an RFC rule; a fixture
  scenario; a check script; an engine diagnostic; a cross-field rule; a relation-type prohibition; a
  lifecycle obligation.
- **Empty:** no conformance level is declared for an implementation. Relations have warning-only
  structure. No fixture covers succession, or the identity of records.

## Line 5: between the poles

| Object | What it binds | Confidence |
|---|---|---|
| A transition | A state to the machine that permits it | Firm |
| The `supersedes` or `refines` edge | A successor to what it replaces | Firm; Assertion |
| A migration and its revision number | A renewed corpus to the contract it must still satisfy | Firm; Governance |
| A substrate status | A retired key that keeps resolving | Firm |
| An allowlist entry with its expiry | An exception to the rule it is excused from | Leaning |

**Motion, as ruled:** reliability over renewal. "Standing contracts hold; renewal only as explicit
supersession at a declared boundary."

**Implemented:** the revision gate; versions side by side; retired relation types refused on write; the
`superseded` obligation.

**Not implemented:** every overwrite listed above. For instances the clause is left to each repository.

## Across the two lines, and against the Cardinal pair

- **Each Fixed line has a heavily ruled pole and a thin one.** Identity and Conformance are ruled.
  Assertion and Succession, the two relational cells, are thin.
- **The mirror here is ruling against use.** Assertion is the most used construct in the system and
  the least ruled: thousands of relations, no decision tagged. Conformance is the most ruled, and its
  own rule type is unused. The Cardinal mirror was by level, definitions against instances.
- **A hinge: the `superseded` obligation.** A new id, an asserted relation, a successor and an enforced
  rule meet in one object. It is rare: 1 / 4 / 5 obligations declared.
- **Where the two pairs meet:** package upgrade. It was the Cardinal hinge, and it is where the Fixed
  line's flip bites first.
- **The container, seen again.** It was the least anchored construct on the Cardinal lines. Here it is
  well held: it has an id, declared membership and 40 fixtures. It lacks only succession.
- **The two lines move differently.** Line 2 moves once, in time, with no mechanism. Line 5 has
  mechanisms, and a clause that the standard leaves to each repository.

## Blurry edges, by kind of neighbour

| Blurry element | Cells | Kind |
|---|---|---|
| Same id and version with different content; the Type pin; ids derived from a key | Versioning, Identity | Sequence |
| The identity field; the label ladder; file-name slugs; field-name keys | Identity, Description | Sequence |
| `derived-from`; transitions with no witness | Attribution, Succession | Sequence |
| Delete promotes descendants; a successor is not given its predecessor's membership; an outline edit is an overwrite | Succession, Containment | Sequence (was empty) |
| Relation endpoints; reference-valued fields; attachments | Reference, Assertion | Sequence |
| `supersedes` has the category "governance"; `ratifies` (158 in srs-programme), `authorised-by`, `delegates`; hard obligations; validity against completeness | Assertion, Governance | Sequence (was empty) |
| Duplicates fatal; the revision gate | Repository, Conformance | Sequence |
| The rendering baseline; fixtures as a travelling repository; aliases that recognise old names against refusal of old revisions | Conformance, Portability | Sequence (was empty) |
| Identity and anchor pointers; the repository id | Identity, Containment, Repository | Same element: Earth |
| The state carve-out; migrations | Versioning, Succession, Governance | Same element: Fire |
| One name and one way; typed diagnostic codes | Description, Conformance | Same element: Air |
| `authored-by` relations; `createdBy` on relations | Attribution, Assertion | Same element: Water |
| The `superseded` obligation | All four Fixed cells | Same modality |

All three sequence boundaries that were empty after the Cardinal pass now have something on them.

## Not checked

RFC bodies beyond abstracts and rules. The engine findings came from a delegated sweep and were not
re-read. srs-web, srs-vscode and the other served repositories. Whether the allowlists carry expiries,
beyond a string search.
