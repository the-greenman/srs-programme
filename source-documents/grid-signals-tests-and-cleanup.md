# Signals, tests and clean-up: what the grid inventories ask for

Working paper, 2026-11-29. It follows the three inventories of the Pattern Grid (the Cardinal, Fixed
and Mutable lines). It reads their odd results as signals, proposes how the spec and the tools are
held together, proposes tests, and sorts the clean-up into before, during and after the container work.
Nothing here is decided.

## 1. The weird bits, read as signals

### S1. The state transition is in no cell

A state transition has no version, no actor, no id, no statement, no witness and no authorisation.
It is the one construct every inventory found missing.

- **What it is a sign of.** SRS has constructs for things (records, containers, definitions) and for
  statements (relations). It has none for an **act**. A transition, a ratification, a migration, an
  import, a save and a protocol stage are all acts, and each has been given a home of convenience or
  none.
- **Where the grid puts it.** The Fire column is action and change: Versioning, Succession,
  Governance. The grid's own decision recorded "relational Fire" as dormant in August. The capability
  list in the container design covered Earth and Air and missed Fire for the same reason.
- **It was removed on purpose, with a return trigger.** Decision 2a1e1590 removed revision and
  changelog records, to return when "a consumer needs transition history", naming the muDemocracy
  decision log. Decision 16b20c56 did the same for attribution.
- **The trigger has fired.** muDemocracy and srs-programme now express acts as relations: `ratifies`
  158 times in srs-programme, `authorised-by`, `delegates`. Protocol runs exist. The container
  migration will set homes, an act with no place to record who did it.
- **The quiet boundaries say the same thing.** The two quietest sequence boundaries are the two sides
  of Attribution: Description–Attribution and Attribution–Succession. Following the compass's own
  rule, "trace a gap forward by asking what it denies the next cell": a thin Attribution denies
  Succession its witness, so successions and transitions happen unwitnessed.

### S2. Placement as ratification

For invariants, "placement is the ratification act": the directory a record sits in is what makes it
ratified.

- The inventory called this a link between two unrelated cells. It is not: Containment and Governance
  are both Mutable, "where change is legal". It is a same-modality link, like the package boundary
  among the Cardinal cells.
- It is still a reversal. Location carries meaning, against Containment's "declaration over location"
  and Assertion's "statement over side-effect". The standard forbids for others what the spec
  repository does for itself.
- **Sign of:** the same missing act as S1. Ratifying is an act, and with no construct for one, it was
  encoded as a place.

### S3. One hinge per modality

| Modality | Hinge | What meets there |
|---|---|---|
| Cardinal: where authority is anchored | The package boundary (install and upgrade) | A version, a reference, a claim of origin, the catalog |
| Fixed: the stability core | The `superseded` obligation | An id, an asserted relation, a successor, an enforced rule |
| Mutable: where change is legal | `meta`, and the revision stamp | A name, a local difference, what travels, a migration |

Each hinge is one object where all four cells of its modality meet. Three inventories found three
hinges without being asked to. That is a sign the lens fits. These are the system's joints, and they
are where a change has to be made with most care.

### S4. The container reads differently on each pair

Unanchored on the Cardinal lines, well held on the Fixed lines, split on the Mutable lines. So the
container's problems are about authority (version, attribution, catalog, strength of reference) and
about what travels. They are not about identity or validity. The approved design works mainly on the
Mutable side. Part M's five open questions are the Cardinal side.

### S5. Ruled and unused; used and unruled

- Assertion: thousands of relations, no decision tagged.
- Conformance: the most ruled cell, and its own rule type (cross-field rules) is used nowhere.
- Portability: 7 decisions and 12 RFCs, and 0 slices, 0 readmes, 0 remote package references. The same
  four packages sit at different versions in two corpora, each by local path.

**Sign of:** work has gone where ruling is easiest. In practice, things travel between repositories by
copy and drift, which is the opposite of what Portability rules.

### S6. The flip has no mark

Rulings depend on "the first full public release". Nothing marks it. One candidate already exists and
gates nothing: `srsVersion` reads `2.0-draft` in every corpus.

### S7. The compass is missing two of its own clauses

Two axes show a dash for the boundary clause: Versioning ↔ Reference and Description ↔ Governance. A
third, Containment ↔ Portability, delegates to the second. Both clauses exist in mechanism records.

## 2. The spec and the tools as a pair

The spec states; the tools act. The compass already names an OPERATION plane (core service, adapters,
clients) and layer rule 6: "behaviour needs a contract". The inventories found where that rule is not
kept:

| In the tools, with no rule in the spec | Found by |
|---|---|
| The `contains` recursion switched on by a heading field | Coherence review |
| The container half of navigation | Coherence review |
| `excludeInstanceId` | Coherence review |
| The label ladder for records with no identity field | Fixed inventory |
| First-match resolution for Fields, Vocabularies and Lifecycles | Cardinal inventory |
| Rewrites on save: reordered values, rewritten aliases, dropped keys | Mutable inventory |
| Delete removes a record from containers and does not report it | Fixed inventory |
| What each adapter can do: about 190 operations in the CLI, 141 in WASM, 45 in MCP | Mutable inventory |

And the reverse, in the spec with nothing in the tools: Blueprint completeness, protocol stage checks,
two of the four conformance fixture sets.

What exists today to hold the pair together:
- `scripts/checks.json`: 70 checks, each tagged with a cell.
- Conformance fixtures, of which the engine runs two sets of four.
- The engine's hand-kept table of reference sites, guarded by a test.
- Schema mirrors in the engine and the editor.
- The engine's own decision records (58 ADRs). Its agent rules do not mention the grid.

## 3. Proposed mechanisms

### M1. The forms register (Conformance: one way over many)

One file in the spec, read by a check. For each capability: its one canonical form, the places that
use it, and every other form found, each with what replaces it and the boundary at which it goes.

- The counts start where the inventories found them: 8 to 11 forms per capability.
- The check is a ratchet. A new form fails the build. A count may only fall.
- Every entry carries its end. An allowlist entry with no end date is the failure the inventories
  found eight times over.

### M2. The operation register (the spec aware of the tools)

One file in the spec listing every operation the engine offers. For each: the rule it implements, its
cell, **everything it writes beyond what it names**, and which adapters expose it.

- An operation with behaviour and no rule is a finding. That is layer rule 6, made checkable.
- The engine carries a test that every operation it exposes is in the register, as it already does for
  reference sites.
- A side effect becomes a declared part of the operation, or it is removed.

### M3. Cells on engine decisions

Engine decision records and pull requests name their cell, as RFCs do.

### M4. The fixtures as the bridge

The engine runs every conformance fixture set. A rule with no fixture is listed as such.

### M5. Refinements to the compass

- The two missing boundary clauses, cited from their mechanism records.
- The three-level reading: axis, poles, motion. And the three axes in two contexts.
- A third review test beside the cell check and the layer test: **the placement test.** Does this
  property belong to a pole, to the object between two poles, or to the motion?
- The same-form check: one definition, and the same form at every level.
- The three hinges, named.
- Blurry placements recorded with a confidence and a neighbour.

## 4. The tests

| Test | Asks | Held by |
|---|---|---|
| Form | Is there one definition, and the same form at every level? | M1, automated |
| Contract | Does every behaviour have a rule, and every operation declare what it writes? | M2, automated |
| Strength | Does every reference declare its strength? | The reference-sites table, extended to instance references |
| Placement | Pole, axis object or motion? | Review; one automated case exists (a container id inside a Composition) |
| Carry | Does it survive travel: archive, slice, bundle, export? | Fixtures, M4 |
| Cell and layer | Which cell, which layer? | Exists |

## 5. Clean-up: before, during, after

**The rule for sorting.** The Identity ↔ Assertion axis flips to continuity at the first public
release. After that a breaking change carries the burden of proof. So:

- **Before:** errors, and anything the new RFCs must cite or that lets us measure.
- **During (revision 13):** breaking changes to forms that the container work already touches. They
  share its files and its migration.
- **A second boundary before release:** breaking changes to forms it does not touch.
- **After:** anything additive.

### Before the container work

| Item | Kind |
|---|---|
| Revision 12 everywhere (srs#1059 and the ten repositories) | In hand |
| The comparison in CI (rollout unit 1) | In hand |
| Add the two missing boundary clauses to the compass | Compass |
| Create the forms register and the operation register with today's counts | Mechanism |
| The engine runs all four fixture sets | Error |
| Bugs already filed: srs-rust#1729, #1732, #1733, srs#1058 | Error |
| RFC-027 [I-027-4] filters on a relation `status` that the schema does not have | Error |
| MCP advertises a revision floor of 2 while load requires 12 | Error |
| RFC-050 is marked Draft though accepted; the integration allowlist still lists RFC-042 as pending | Error |
| A container head refuses unknown keys, against the carry-unknown decision | Error; needs a ruling |
| `supersedes` edges whose targets are not in the `superseded` state (6 / 1 / 3); 4 duplicate relations in muDemocracy | Data |
| The grid decision was edited in place; record it as a correction | Process |

### During, as part of revision 13

| Item | Why here |
|---|---|
| One record filter, one relation filter, one container filter | Part L |
| A declared strength for every reference the design adds, and a vocabulary for instance references | Part M |
| Order by position for sections; the same for field rows in a View | Same files |
| A container's two names (`title`, `name`) settled | Container model |
| `containerType`, `childContainerIds`, literal container ids removed | Approved |
| The eight aliases for old names removed | A revision is the declared boundary |
| `relationType` written one way | The migration already rewrites relations' Compositions |
| The label ladder replaced by the heading rule | Section model |
| Delete and the other container operations report everything they write | Part K2 |
| Who set a home, and whether a container has a version | Part M6; needs a ruling |

### A second boundary before release

| Item | Cell |
|---|---|
| One shape for "who" and one for "from where" (five forms each) | Attribution |
| One spelling for "which generation" (eight forms) | Versioning |
| One spelling for a human-readable name (four) | Description |
| Highest-version resolution for Fields, Vocabularies and Lifecycles | Reference |
| One diagnostic shape with codes everywhere | Identity, Conformance |
| The mark for the flip | Identity ↔ Assertion |

### After

| Item | Cell |
|---|---|
| A construct for an act: transitions, ratification, attribution of change (S1, S2) | Fire, Attribution |
| Promotion of testimony: a verification that is recorded | Attribution ↔ Repository |
| Succession for containers and documents | Succession |
| Slice import, export import, MCP parity, package distribution | Portability |
| Blueprints and Protocols adopt the capabilities | Governance |
| Conformance levels for implementations | Conformance |
| The 66 prior-text passages | Rollout clean-up unit |

## 6. What needs the owner

1. Whether revision 13 widens to take the "during" list, and whether a second boundary before release
   is acceptable. The rollout's own rule fixes its unit list.
2. Whether the mark for the flip is `srsVersion` losing `-draft`.
3. Whether M1 and M2 are the mechanism wanted.
4. The container head and unknown keys: strict, or carry.
