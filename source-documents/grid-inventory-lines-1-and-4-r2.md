# Pattern Grid inventory: the Cardinal lines

Lines 1 and 4: Versioning ↔ Reference (Aries–Libra) and Attribution ↔ Repository (Cancer–Capricorn).
First pass, 2026-11-29. Built from each cell outward, over the spec, the schemas, the engine and three
corpora. Counts are spec / srs-programme / muDemocracy. Placements are relative and may move.

Confidence: **firm** (clearly of this cell), **leaning** (fits here, has a neighbour), **open** (a
judgement call on current information).

## Line 1, pole 1: Versioning (increment over edit)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| Integer `version` on all ten definition kinds, and on terms and lifecycle states | Definition | Firm | |
| Package SemVer | Package | Firm | |
| New versions install beside old; records are not rewritten (RFC-014) | Package | Firm | |
| The state carve-out: only a field bound to a Lifecycle mutates in place (2a1e1590) | Record | Firm | Succession |
| `dataModelRevision`, `registryRevision` | Repository | Leaning | Governance, Repository |
| RFC "Revision N" tables | Process | Leaning | Succession |
| `updatedAt` | Record | Open | Attribution |

- **Honoured** for definitions: versions sit side by side and pins are not rewritten.
- **Reversed** for records: they are edited in place. Records whose `updatedAt` differs from
  `createdAt`: 646 of 722, 2,319 of 2,429, 1,519 of 1,813. The successor path is rare: 7 `supersedes`
  relations in the spec corpus.
- **Reversed** by ruling until public release: an upgrade may overwrite a definition at the same id
  and version with different content (e5828aa8).
- **Reversed** in the process: 36 of 70 decision records were edited after the day they were made.
- **One capability, eight forms** of "which generation": integer version; SemVer; `dataModelRevision`
  and `registryRevision`; `srsVersion` and `schemaVersion`; `typeVersion` and `extends*Version`; a
  `__v1` suffix in generated names; RFC "Revision N"; `lineage.sourceVersion`.
- **Empty:** records, notes, relations, containers, entries, source documents and the manifest have no
  version. Nothing records a state transition.

## Line 1, pole 7: Reference (declared strength over convenient reach)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| Four strengths, one form each: pinned, lineage, keyed, locator (c8704763) | Definition | Firm | |
| Resolution: highest installed version, never load order (RFC-055) | Package | Firm | Repository |
| The engine's table of 50 reference sites | Engine | Firm | |
| Relation endpoints, entry ids, `anchorInstanceId`, `rootContainerId`, a presentation's Composition id | Instance | Open | Identity, Assertion, Containment |
| `sourceRefs` | Record | Open | Attribution |

- **Honoured** on definitions: 27 lineage sites, 9 pinned, 2 locator, and the keyed strings.
- **Reversed:** Fields, Vocabularies and Lifecycles resolve by first match, not highest version.
  Relation types resolve by first live definition. Install conflicts key on the string form that the
  decision demoted to display. `PackageRef` is a locator that also carries an id and a version.
- **One capability, several forms:** `relationType` is keyed in two scopes at one site (bare 973 /
  3,302 / 3,603; `namespace/name` 0 / 2,231 / 1,249).
- **Empty:** the taxonomy says it governs every reference, yet no reference between instances,
  containers or repositories has a declared strength. The strength is stated in schema prose, not in
  anything a machine reads.

## Line 1: between the poles

| Object | What it binds | Confidence |
|---|---|---|
| The effective package set | Installed versions to lineage and keyed references | Firm; also a catalog (line 4) |
| A dependency entry | A package to a SemVer band of another | Firm |
| A package reference in the manifest | The repository to a package | Leaning; Repository |
| The import record and its reference copy | An installed definition to the published one | Open; serves line 4 as well |
| The revision gate | A binary to a corpus | Leaning; Governance |

- **Motion, as ruled:** instances pin; presentation and dispatch follow lineage or keyed; nothing else
  absorbs a version bump.
- **The boundary clause is missing from the compass.** Its row shows a dash. The clause exists only in
  a mechanism record: the axis moves toward practical expression "when established meaning remains
  recoverable and a bounded presentation, authoring, diagnostic, or review need would otherwise make
  correct information unusable".
- **An open leak:** a field id is a lineage reference, so a new Field version re-validates records
  whose Type is pinned (RFC-055, open question 1).

## Line 4, pole 4: Attribution (stated over assumed)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| `createdBy`: an actor with kind, id and name (RFC-046) | Record, note, relation | Firm | |
| `createdAt` | Record, note, relation | Leaning | Versioning |
| `sourceRefs` with role, confidence and note | Record | Leaning | Reference |
| `fieldMeta.source` | Field value | Firm | |
| `lineage` and `provenance` on definitions | Definition | Open | Versioning, Reference |
| `authored-by`, `ratifies`, `derived-from`, `evidences` relations | User space | Open | Assertion |

- **Honoured:** an actor is never inferred, and a supplied `createdBy` is refused. Use is real:
  1,965 of 2,429 srs-programme records carry it.
- **Weak:** the actor id is whatever the host passes in. Half of muDemocracy's records are
  unattributed, which is legal, and a reader sees only the absence.
- **One capability, five forms each.** "Who": the actor object; a `source` enum; `publisher` strings;
  `capturedBy`; `authored-by` relations. "From where": `sourceRefs`; `lineage`; `provenance`; import
  records; `derived-from` relations. The ruling (16b20c56) requires one shape.
- **Empty:** no `createdBy` on containers, entries, definitions, the package manifest, the repository
  manifest or registry entries. No `updatedBy` anywhere. No attribution on a state transition.

## Line 4, pole 10: Repository (catalog over circumstance)

| What | Level | Confidence | Neighbour |
|---|---|---|---|
| The manifest as descriptor: repository id, root container, package references, presentations | Repository | Firm | |
| Duplicates are fatal and never settled by precedence; enumeration is deterministic (RFC-038) | Repository | Firm | Identity |
| The registry and the repository boundary (RFC-049) | Registry | Firm | Portability |
| A package manifest's lists of definitions | Package | Firm | |
| The derived catalog in the engine | Engine | Leaning | |
| The tree itself as the authoritative set | Repository | Open | Containment |

- **The cell's own noun has two meanings.** RFC-038 removed the stored catalog and made the tree
  authoritative. The catalog is now derived. "Catalog over circumstance" then means: what the
  declared tree contains, not which file was read first.
- **Reversed:** the default presentation is "the first entry marked default". The primary package is
  loaded from a fixed path where the spec says any package root. Reserved roots are known by
  directory name.
- **One capability, four forms** of "what is installed": the manifest's package references; the
  tree's package roots; each package's own lists; the import records.
- **Empty:** there is no catalog of containers beyond the directory listing. No registry holds a
  package entry.

## Line 4: between the poles

| Object | What it binds | Confidence |
|---|---|---|
| The import record | A claim about origin, held at the boundary | Open; serves line 1 as well |
| An upgrade's proof (`provenBy`) and its consent without proof (`adopt`) | Testimony to office | Firm: the one real promotion |
| A checksum taken at capture | A source to what was read from it | Leaning |

- **Motion, as ruled:** testimony fills gaps, never contradicts authority, and is promoted into office
  only by verification.
- **Implemented:** the negative half. Attribution never decides resolution, and a mismatched id never
  overrides.
- **Not implemented:** the positive half. There are no signatures, no verified publishers and no
  stored record of a verification. Ratification exists only as relations people write.

## Across the two lines

- **A mirror.** Versioning is dense on definitions and absent on instances. Attribution is the
  reverse: present on instances and unused on definitions.
- **A hinge: the package boundary.** The effective package set, the import record, the dependency
  entry and the package reference all sit where both lines meet. On line 1 it decides what a name
  means now. On line 4 it is the catalog that holds authority and the place where a claim about
  origin is kept.
- **The same wording.** Both lines forbid circumstance in near-identical terms: resolution "never by
  order".
- **An asymmetry.** Line 1 has a full motion rule and a typed vocabulary of four strengths. Line 4
  has a principle and one actor shape, and no vocabulary for promotion.
- **The container.** It has no version, no attribution and no catalog, and references to it have no
  declared strength. On both Cardinal lines, the lines of "where authority is anchored", the
  container is the least anchored construct in the system.

## What this asks of the container design

1. Every new reference it adds (`home`, a document part's container and Composition, `open`,
   `navigation`) needs a declared strength. No vocabulary exists yet for instance references.
2. A home set by the migration is testimony. Nothing can record who set it, because a container
   carries no attribution, and nothing records its promotion.
3. A container has no version, so a change to its outline is an edit. Whether that is right is unruled.
4. The reverse index over container heads needs placing: is it catalog (declared) or circumstance
   (computed from what happens to be on disk)?

## Neighbours, by kind (added after the owner's note)

The main boundary is between cells next to each other in the sequence: Aries and Taurus, Taurus and
Gemini, and so on round to Pisces and Aries. Other kinds of neighbour are not ruled out. The blurry
placements above, sorted by the kind of neighbour involved:

| Blurry element | Cells | Kind of neighbour |
|---|---|---|
| A pinned reference is an id and a version | Versioning (1), Identity (2) | Sequence |
| Type name and namespace kept as hints beside the pin; keyed names | Identity (2), Description (3) | Sequence |
| An actor's `id` against its `name` | Description (3), Attribution (4) | Sequence |
| `createdBy` on a successor; who superseded what | Attribution (4), Succession (5) | Sequence |
| `home`, entry ids, the anchor | Containment (6), Reference (7) | Sequence |
| Relation endpoints | Reference (7), Assertion (8) | Sequence |
| `dataModelRevision` and its gate | Governance (9), Repository (10) | Sequence |
| Duplicates are fatal, never settled by precedence | Repository (10), Conformance (11) | Sequence |
| `lineage.sourceVersion`; what an export carries of a version | Portability (12), Versioning (1) | Sequence |
| `updatedAt`; `sourceRefs`; definition `lineage` and `provenance`; the effective package set; the import record | Versioning (1), Attribution (4), Reference (7), Repository (10) | Same modality: the four Cardinal cells |
| The tree as the authoritative set; a document | Repository (10), Containment (6) | Same element: Earth |
| The state carve-out; the revision gate | Versioning (1), Succession (5), Governance (9) | Same element: Fire |

Two cautions on this table. It was made from an inventory of the four Cardinal cells only, so the
Cardinal group is over-represented. And each Cardinal cell's sequence neighbours are a Mutable cell
before it and a Fixed cell after it, which have not been inventoried yet, so the sequence rows are
thin and will fill in as the other lines are done.

## Not checked

RFC bodies beyond rules and abstracts; RFC-047 beyond its abstract; srs-web and srs-vscode; the other
served repositories; whether an upgrade enforces a SemVer bump.
