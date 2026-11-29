# Pattern Grid inventory: the Mutable lines

Lines 3 and 6: Description ↔ Governance (Gemini–Sagittarius) and Containment ↔ Portability (Virgo–Pisces). First pass, 2026-11-29, built from each cell outward. Counts are spec / srs-programme / muSrs. Confidence: firm, leaning (has a neighbour), open.

Paths: spec = `/home/greenman/dev/semanticops/srs-worktrees/rfc-relation-expand`; engine = `/home/greenman/dev/semanticops/srs-rust/crates`. Engine findings come from two delegated sweeps and were not re-read.

## How much each cell is ruled

| Cell | Census (09-06) | Decisions tagged | RFCs naming it (of 25 with a cell line) | Checks (of 70) |
|---|---|---|---|---|
| Description | 15 | 5 | 6 | 3 |
| Governance | 14 | 8 | 2 | 11 |
| Containment | 15 | 6 | 6 | 5 |
| Portability | 11 | 7 | 12 | 2 |

## Line 3, pole 3: Description (one name over many)

| What | Level | Source | Use | Confidence | Neighbour |
|---|---|---|---|---|---|
| `Field.name`, the key of record values | Field | `docs/schema/2.0/field.json`; RFC-039 | 380 / 261 / 343 fields | Firm | Identity (RFC-053) |
| `displayLabel` on assignments and view rows | Type, View | `type.json`, `view.json` | 338 / 266 / 341 | Firm | |
| `key`, `label`, `aliases` on terms, states, relation types | Vocabulary | `term.json`; RFC-006, RFC-030 | aliases 1 / 0 / 0 | Firm | Identity |
| `title` | Container, note, manifest, package | RFC-054:37 (draft) | all containers | Leaning | Identity |
| `description`, `aiGuidance`, `instructions` | Definitions, manifest | schemas | aiGuidance 460 / 362 / 443 | Firm | Governance |
| The metamodel: the standard describing itself | Package | `srs/package/metamodel`; RFC-033, RFC-040 | 271 fields, 78 types | Leaning | Conformance |
| Views, record property rows, rendering baseline | View | RFC-036, RFC-037, RFC-041 | | Leaning | Conformance, Portability |
| `meta`, one name for the escape bag | Instance, substrate | decision 6fc7e142 | see Portability | Firm | Portability |
| Renames of record and spec terms (Composition, Governance) | Process | decisions 628cf6c4, 92d2da05 | | Firm | Governance |
| `typeName` and `typeNamespace` hints | Record | Invariant 28 | every typed record | Open | Identity, Reference |

**Honoured**
- MCP has no tool aliases.
- One label ladder serves 11 call sites (`srs-repository/src/record_label.rs:72-102`).
- Five checks keep past renames applied.

**Reversed: one thing, several names**
- The human-readable name has four spellings:
  - `name`: Field, Type, View, Composition, Blueprint, Protocol, Lifecycle, Vocabulary.
  - `title`: six constructs, per RFC-054:37.
  - `label`: Term, state, relation type.
  - `displayLabel`: assignment, view row.
- A Container carries both `title` and `name`: 0 / 33 / 19.
- The manifest schema has `packageRef` and `packageRefs`, and reads `upstreamPackage` with a fallback to `meta.upstreamPackage`.
- Eight serde aliases still accept old names:
  - `properties` for `meta`, four times (`lifecycle.rs:95,127`, `term.rs:50`, `relation_type_definition.rs:59`);
  - `relationType` and `name` for `key`;
  - `showPlaceholder`;
  - `documentViews`.
- 628cf6c4 says "the old name does not linger as an accepted alias".
- The revision-0 Field reader still accepts `valueType` (`field_json.rs:58-127`).
- `dependencyRefs` and `packageDependencies` are both written into bundles (`package_bundle.rs:620,631`). 628cf6c4 lists the first as a pending rename to the second. I did not settle which reading holds.
- One name on several things: field names with more than one id 26 / 17 / 15; type names 0 / 4 / 1.
- The snake_case rule for `Field.name` lives only in a spec-repo script (`field-name-convention`). The schema says plain string and the engine has no case rule.
- Also: three slugify functions; `protocol import` duplicates `create`; 44 hidden `--json` flags.

**One capability, forms**
- "What this is called", eight: `name`, `title`, `label`, `displayLabel`, `key`, the identity-field ladder, a file slug, `namespace/name`.
- "What this means", six: `description`, `aiGuidance`, `instructions`, a stage's `purpose`, a readme, a concept record.

**Empty**
- A relation instance has no name or description.
- A container entry has nothing.
- A Protocol has no `aiGuidance` above its stages.
- No package carries a readme: 0 of 6 / 8 / 10.

## Line 3, pole 9: Governance (migration over drift)

| What | Level | Source | Use | Confidence | Neighbour |
|---|---|---|---|---|---|
| `dataModelRevision` and 18 migrations (12 step it) | Repository | `migration_registry_service.rs:135-762` | engine 12; corpora 11 / 11 / 11 | Firm | Repository, Versioning |
| `registryRevision` | Registry | `registry.rs:10` | 1 | Firm | Repository |
| RFC pipeline: cell, decision mode, door | Process | decisions 7caca3a1, e99a9437 | 56 RFCs: cell 25, mode 25 (20 complicated, 7 complex), door 16 | Firm | |
| Decision records | Process | `srs/records/tier-2/rfc-decision-*.json` | 67; 54 cell-tagged | Firm | Succession (4431046e) |
| Checks registry | Process | `scripts/checks.json` | 70: 60 always, 8 pinned, 1 CI-only, 1 manual | Firm | Conformance |
| Allowlists | Process | 11 files | spec-language about 552 entries | Leaning | Conformance |
| Lifecycle as governance of state | Lifecycle | RFC-022, RFC-028 | records with state 121 / 369 / 452 | Leaning | Succession |
| Protocol and runs | Protocol | `protocol.json` | protocols 0 / 1 / 0; runs 0 / 0 / 0 | Leaning | Conformance |
| Blueprint | Blueprint | RFC-009, RFC-048 (draft) | 0 / 4 / 6 | Open | Containment |
| Upgrade consent: `provenBy`, `adopt` | Package | `package_install_service.rs:1393-1602` | | Leaning | Versioning, Attribution |
| `declaredExtensions` | Manifest | `manifest.json` | 8 / none / 8 | Open | Conformance |
| Level test, dormancy rule, grid operations | Charter | decisions c20fcff8, 8f5aca2c | | Firm | |

**Honoured**
- An older repository is refused at load, naming the pending migrations (`manifest.rs:125`).
- `record update` cannot set state (`record_store.rs:98-108`).

**Reversed: change by drift**
- Pins:
  - The three corpora sit on three engine builds: 680, 676 and 656. The engine head is build 695+34.
  - The engine source is at revision 12 and every corpus is at 11.
  - The pin is declared three ways: a workflow variable, a URL in `ensure-srs-cli.mjs`, and a hook path in `.mcp.json`.
- The same package sits at different versions in two corpora, with every package reference local (5 / 7 / 9, remote 0):

  | Package | srs-programme | muSrs |
  |---|---|---|
  | argument | 1.3.0 | 1.4.0 |
  | governance | 1.1.0 | 1.2.0 |
  | stewardship | 0.1.0 | 0.2.0 |
  | website | 0.2.1 | 0.6.0 |

- Normalising on write with no migration:
  - `fieldValues` reordered and type hints re-stamped (`record_store.rs:250,512-514`);
  - aliased keys rewritten on the next save;
  - retired Type keys silently dropped (`type_json.rs:71-94`).
- Definitions:
  - `update_field` and `update_type` rewrite the same version in place.
  - An equal package version is accepted.
  - No definition version bump is enforced.
- The floor is advertised as ">=2" (`srs-mcp-core/src/lib.rs:19,59`) while load requires 12. A newer repository still loads.
- Protocol runs check nothing beyond "active" (`protocol_run_service.rs:130-305`). Blueprint completeness does not exist in the engine.
- Create and successor with a stated state check reachability only, not the transition.
- Prose only:
  - The compass lists the three doors as living in `CLAUDE.md` with no guard.
  - Allowlist entries carry no expiry (a string search found 3 mentions, in one file).
  - The compass itself records 80 of 82 reachability exclusions citing closed issues.
- Eleven of 72 scripts are outside the registry and CI (`convert-*`, `migrate-p4`, `migrate-tables`, and others).
- `declaredExtensions` is a free string list. The engine refuses only retired values.
  - srs-programme declares none while using lifecycles, blueprints and a protocol.
  - muSrs declares `ext:blueprint` and `ext:relations`, which I did not find as extension records.

**One capability, ten forms** of "how change is authorised": migration with revision stamp; RFC with owner merge; decision record; door; lifecycle transition; protocol stage; upgrade consent; allowlist entry; a `ratifies` relation; a correction marker.

**Empty**
- No governance over a container's outline, or over records with no lifecycle, or over relations.
- Nothing records who authorised a transition.
- A package has a `status` but no lifecycle.
- No migration path exists for instance data when a Type version changes.

## Line 3: between the poles

**Boundary clause.** The compass row shows a dash. The clause exists in `srs/records/tier-2/mechanism-b77c2117.json`: "It moves toward Local Autonomy when a concern is genuinely presentation-owned, extension-owned, repository-local, or implementation-private. Local variation must remain behind an explicit boundary and must not produce incompatible interpretations of shared data." Layer rule 6 leans on it: "application-private behind axis 3–9's explicit-local boundary".

| Object | How the local difference is declared | Confidence |
|---|---|---|
| `meta` bag | By position in the bag. Manifest text says "Cross-system keys should be namespaced" | Firm; Portability |
| Reverse-DNS namespace | On every definition and package | Leaning; Identity |
| A local package (`mode: local`) | In the manifest's package references | Leaning; Repository |
| `declaredExtensions` | A string list, unchecked | Open |
| A migration with its revision stamp | The one sanctioned route for a shared name to change | Firm |
| An allowlist entry | A local exception, with no end date | Leaning; Conformance |
| House style (the level test) | Relocated to the style guide | Leaning |

- **Implemented:** `meta` passthrough; the namespace pattern (about 30 schema sites); migrations.
- **Not implemented:**
  - Nothing marks a convention as local.
  - `containerType` values are local vocabulary with no declaration: 2 / 3 / 10 distinct values.
  - Bare `relationType` keys are the same.
  - No check is tagged to the boundary.

## Line 6, pole 6: Containment (declaration over location)

| What | Level | Source | Use | Confidence | Neighbour |
|---|---|---|---|---|---|
| Container head and entry files (`parent`, `key`) | Container | RFC-043, RFC-051; `container_store.rs:103-120` | 20 / 148 / 133 containers; 564 / 3,846 / 2,841 entries; with parent 6 / 1,144 / 207 | Firm | |
| `childContainerIds` | Container | RFC-034 [R8], [R9] | links 0 / 15 / 19 | Firm in rule, thin in use | Reference |
| `anchorInstanceId`, `identityInstanceId` | Container | RFC-043 [R7] | 10 / 137 / 94; 1 / 144 / 50 | Leaning | Identity, Reference |
| Root container | Manifest | RFC-013, RFC-052 | 1 each | Firm | Repository |
| `contains` part-of tree | Relation | decision 0750c62f | 585 / 883 / 839 | Leaning | Assertion |
| Container scope (explicit, repository, subtree) | Composition | `srs-core/src/types/view.rs:244` | | Leaning | Reference |
| Type holds fields; composite field | Type, field | RFC-032 | not counted | Leaning | Description |
| Package holds definitions, by path arrays | Package | `catalog.rs:868-872` | 6 / 8 / 10 | Firm | Repository |
| Composition container-subset sections | Composition | RFC-008; RFC-050 (draft) | allowlist of about 52 literal ids | Leaning | Reference |
| Blueprint structure | Blueprint | RFC-048:52 | | Open | Governance |

**Honoured**
- Order comes from `key` and depth from `parent`, never from directory listing.
- File name and directory are checked against the declaration (`container_store.rs:136-155`).
- `rootInstanceIds[0]` is withdrawn.
- A definition's kind comes from the package's arrays.

**Reversed: location or inference**
- **Nesting by anchor.** A sub-container is found because its anchor is an entry elsewhere (`container_service.rs:744-764`; RFC-050:28 "positioned by anchor").

  | | spec | srs-programme | muSrs |
  |---|---|---|---|
  | Anchored containers with no declared child link | 10 | 122 | 76 |
  | Declared child links | 0 | 15 | 19 |

  Subtree scope and slices read only the declared links.
- Directory decides kind:
  - reserved roots `records`, `notes`, `typed-records` (`catalog.rs:327`);
  - `relations/` and `containers/`;
  - the `.srs/` directory, which is what makes a repository.
- For invariants, "placement **is** the ratification act" (compass, source-of-truth map).
- By ruling, navigation below the root and render depth follow `contains`. Tree roots are inferred from having no inbound `contains` (`tree_service.rs:203-230`).
- The check `part-container-membership` holds nine containers' declared members equal to a `contains` walk.
- The OKF export nests by `contains` and orders by `precedes`, not by entries.
- There is no home:
  - instances in more than one container 10 / 938 / 699;
  - records in none 195 / 319 / 161.

**One capability, eleven forms** of "what is inside this": entries; child list; anchor match; `contains`; field assignments; composite sub-fields; package path arrays; Composition sections; Blueprint; directory; slice closure.

**Empty**
- A container has no Type (by ruling).
- An entry carries only position.
- A relation cannot target a container.
- No container declares its Blueprint.

## Line 6, pole 12: Portability (preserve over recognize)

| What | Level | Source | Use | Confidence | Neighbour |
|---|---|---|---|---|---|
| Package bundle and `.srspkg`, ten kinds | Package | RFC-003, RFC-044; `package_bundle.rs:602-640` | `.srspkg` files 0 / 2 / 0 | Firm | Versioning, Reference |
| Archive `.srs` and `.srsj` | Repository | RFC-017; `archive.rs:317-347` | 0 / 1 / 0 | Firm | Repository |
| Slice | Container | RFC-026; `slice_service.rs` | slice blocks 0 / 0 / 0 | Firm, unused | Containment |
| Carry-unknown contract and `meta` | Instance | decision 2e0cd70a | records 167 / 0 / 6; relations 0 / 0 / 61; containers 0 / 0 / 4 | Firm | Description |
| Readme carried, not read | Bundle | RFC-045 | 0 | Firm, unused | Description |
| Address and registry; no declared neighbours | Registry | RFC-049 [R2], [R11] | | Firm | Reference, Repository |
| Portable query with exact result set | Composition | decision 91d52a0f; RFC-056 | | Leaning | Conformance |
| Rendered projection; seed | Projection | RFC-025; `governance-seed-drift` | | Leaning | Conformance |
| OKF export | Export | `okf_export_service.rs` | | Open | |
| CLI, WASM, MCP | Adapter | about 190 / 141 / 45 operations | | Leaning | Repository |
| Distribution and binding | Registry | RFC-047 (draft) | | Open | |

**Honoured**
- The bundle carries all ten kinds.
- Archives are verbatim and deterministic.
- Instance structs keep unknown keys (`record.rs:125`, `relation.rs:33`).

**Reversed: exists only in place, or recognised and dropped**
- There is no slice import and no OKF import in any crate.
- OKF drops lifecycle state, tags, `meta`, `fieldMeta`, `sourceRefs`, type id and version, relation ids and entry depth.
- `repo copy` takes a lossier path (`repository_portability.rs:363-421,1502-1509`): it keeps selected manifest keys, re-keys entries and carries no protocol runs.
- A rev-11 container head is checked against a strict schema, so an unknown key is fatal at load (`catalog.rs:1416-1419`). An entry denies unknown fields. 2e0cd70a says unknown instance content "never fails a load".
- MCP cannot do: slice, archive, package export or install, OKF, migrate, registry, any delete, or definition changes. A repository reached only by MCP cannot be migrated or exported.
- The registry lives outside every repository, on the operator's machine. The served-clone layout appears nowhere in the engine.
- Tied to one machine or build:
  - `.mcp.json` relative paths;
  - `hooks/pre-commit`;
  - `SRS_ACTOR`;
  - a cache keyed by crate version;
  - `docs/spec` rendered by exactly one build.
- The spec repo's checks and allowlists travel to no other repository.

**One capability, eleven forms** of "a travelling copy": bundle; `.srspkg`; `.srs`; `.srsj`; slice; copy snapshot; OKF; projection; seed; git clone; MCP read.

**Empty**
- No travelling unit smaller than a container.
- No import for two of the export forms.

## Line 6: between the poles

**Boundary clause:** "A capability that exists only in place is captivity; the exception delegates to axis 3–9's explicit-local boundary."

What happens to containment when a thing travels:

| Form | Preserved | Recognised only | Dropped |
|---|---|---|---|
| Archive | Everything, verbatim | | |
| Slice | Boundary container, declared child closure, entries with `parent` and `key` (RFC-034 [R9], RFC-043 [R18]) | Cut relations, as `externalRelationRefs` | Anchor-nested containers with no declared link; a record's other memberships; excluded entries (descendants promoted) |
| Bundle | Definitions | | All containers. A Composition naming a container id arrives without it (RFC-050:31) |
| `repo copy` | Order and depth | | Entry keys; runs |
| OKF | | Nesting, re-derived from `contains` | Entries, depth, order |

A slice also gets a new `repositoryId`, and is refused if the boundary's identity entry has descendants.

## Across the two lines, and against both companions

- **Parallel.** Each line has one pole stored in every file (Description, Containment) and one pole that lives around the repository in tools, pins, scripts and registries (Governance, Portability).
- **Difference.** Line 3's machinery is exercised (18 migrations). Line 6's is built and idle: 0 slices, 0 readmes, 0 remote references.
- **Mirror.** Cardinal was by level; Fixed was ruling against use. Here it is inside against around the repository (leaning). A second candidate is built against exercised.
- **Hinge.** Cardinal: the package boundary. Fixed: the `superseded` obligation. Here: `meta`. One decision names it (Description), another orders it carried (Portability), and it is the only implemented form of the boundary that line 6 delegates to. The revision stamp is the runner-up.
- **A chain with a missing link.** Line 6's exception rests on line 3's clause, and the compass does not carry line 3's clause.
- **The container.** Least anchored on Cardinal; well held on Fixed. Here it is the most implemented and the place where the pair's halves disagree:
  - declared membership travels, anchor nesting does not;
  - it has two names;
  - its edits are ungoverned;
  - its schema refuses unknown content.

## Blurry edges

| Blurry element | Cells | Kind |
|---|---|---|
| `Field.name` as record key beside field id; state `key` alias `name`; container `title`, `name`, `namespace`; label ladder | Identity, Description | Sequence |
| Readme; `aiGuidance` with no author; publisher strings | Description, Attribution | Sequence |
| Fork swaps into one container; successor gets no membership; copy shares child links | Succession, Containment | Sequence |
| Anchor nesting; child list; root pointer; literal container ids in Compositions | Containment, Reference | Sequence |
| `ratifies`; lifecycle obligations; stage completion criteria | Assertion, Governance | Sequence |
| Revision stamps; engine pins; `declaredExtensions`; `.srs/` marker; checks registry | Governance, Repository | Sequence |
| Render equality pin; fixtures; exact-result queries; closed-except-`meta` schemas | Conformance, Portability | Sequence |
| Bundles brought forward; `.srsj` migrated in memory; one package at two versions; core declared, not carried (a8dcbfe5) | Portability, Versioning | Sequence |
| Rename is a migration; the slice | Description–Governance; Containment–Portability | Opposite cell |
| `meta`; namespace; local package | All four Mutable | Same modality |
| Directories, marker, path arrays | Identity, Containment, Repository | Same element: Earth |
| Name-convention check; keyed names | Description, Reference, Conformance | Same element: Air |
| Preserved `createdBy`; `externalRelationRefs` | Attribution, Assertion, Portability | Same element: Water |
| Invariant placement as ratification | Containment, Governance | Other: neither adjacent nor same group |

**All twelve, from the Mutable side**
- 1–2, 4–5, 7–8: nothing new. No Mutable cell touches them.
- 3–4 and 10–11: thin.
- 2–3, 5–6, 6–7, 8–9, 9–10, 11–12, 12–1: as in the table.

**Busiest across all three inventories:** 2–3, 6–7, 9–10 and 12–1. Next: 11–12 and 8–9. Quietest: 4–5 and 3–4.

## Across all six lines

1. **The package boundary recurs.** It is the Cardinal hinge. It is where the Fixed flip bites first. Here it is where drift shows: four packages at two versions, every reference local, and the bundle unused between the corpora.
2. **Each capability has 8 to 11 forms.** Generation 8, identity 8, relation 8, replaced-by 8, is-this-right 9, called 8, authorised 10, inside 11, travelling 11.
3. **The relational and Water cells are thin on every measure.** Checks: Succession 2, Assertion 4, Attribution 1, Portability 2, against Conformance 29. Portability differs in kind: it is ruled (7 decisions, 12 RFCs) and unexercised.
4. **Two things are missing on every line.**
   - A state transition has no version, actor, id, statement, witness or authorisation.
   - Three of six axes show a dash for their boundary clause in the compass, and a fourth delegates to one of those.
5. **The container reads differently on each pair:** unanchored, well held, then split.

## Not checked

- RFC bodies beyond rules, abstracts and charter lines; RFC-047 beyond its abstract.
- Engine findings were not re-read.
- Composite-field counts.
- Whether `ext:blueprint` and `ext:relations` are defined extensions.
- Which reading of `dependencyRefs` is current.
- srs-web, srs-vscode and the other served repositories.
- The spec count of 6 packages includes the primary one.
- Allowlist entry counts are grep estimates.
