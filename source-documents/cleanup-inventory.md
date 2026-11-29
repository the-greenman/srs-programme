# SRS clean-up inventory

Compiled 2026-11-29 from the three Pattern Grid inventories, the signals paper and the approved containers-and-sections design, with the owner's four rulings applied. 114 items, each listed once. Spec read at srs `origin/master` 273b37b; engine at srs-rust `origin/master` 1c2f2250.

**Phase rule.** BEFORE: an error, or something the new RFCs must cite, or needed to measure. R13: a breaking change to a form the container and section work already touches, or decided to ride it (the owner accepted the signals paper's "during" list). R14: a breaking change to a form it does not touch, before public release. AFTER: additive, or needs design first.

**Kinds.** error, form, contract, strength, placement, gap, process, data. Where a finding fits two, the kind names the defect and the evidence names the rule. **Sizes.** S under a day, M days, L needs an RFC or design.

**Verification.** Every item of kind error, and each claim the brief named, carries VERIFIED, NOT REPRODUCED or UNVERIFIED. Items with no mark are tasks or findings taken from the inputs as given. Counts written a / b / c are spec / srs-programme / muDemocracy.

## Index

| Id | Phase | Repository | Kind | Size | Item |
|---|---|---|---|---|---|
| C-001 | BEFORE | srs spec | error | S | The compass shows a dash for the boundary clause of axes 1-7 and 3-9; axis 6-12 delegates to the missing… |
| C-002 | BEFORE | srs spec | error | S | RFC-027 [I-027-4] filters displayed relations on a Relation `status` that the relation schema does not… |
| C-003 | BEFORE | srs spec | error | S | RFC-050 still reads Draft (Revision 3) although the design treats it as accepted in substance and decision… |
| C-004 | BEFORE | srs spec | error | S | The integration allowlist lists RFC-042 as `pending` citing srs#559, which is closed, as are the other… |
| C-005 | BEFORE | srs spec | error | S | The `contains` relation-type description says it defines structural membership, against RFC-034 [R4] |
| C-006 | BEFORE | srs spec | gap | M | Create the forms register: per capability the one canonical form, where it is used, every other form with… |
| C-007 | BEFORE | srs spec | process | M | Add to the compass: the three-level reading (axis, poles, motion), the three axes in two contexts, the… |
| C-008 | BEFORE | srs spec | gap | L | State the principle that a container is a fractal implementation of the whole system, and list which… |
| C-009 | BEFORE | srs spec | process | S | The Pattern Grid decision was edited in place a week after it was made, though its own scope says… |
| C-010 | BEFORE | srs-rust engine | error | S | MCP advertises "supports data-model generation >= 2" while load refuses anything below the current… |
| C-011 | BEFORE | srs-rust engine | error | S | A repository at a revision newer than the build is not refused at load; it draws only a validation error… |
| C-012 | BEFORE | srs-rust engine | gap | M | The engine's own tests run two of the four conformance fixture sets (discovery, arrangement) |
| C-013 | BEFORE | srs-rust engine | error | M | Fields, Vocabularies and Lifecycles resolve to the first match in load order; relation types to the first… |
| C-014 | BEFORE | srs-rust engine | error | S | A container head is validated against the closed container schema at catalog build, so an unknown… |
| C-015 | BEFORE | srs-rust engine | error | S | Rendered Compositions drop integer, number and boolean field values |
| C-016 | BEFORE | srs-rust engine | error | M | A protocol run advance accepts a stage that is not in the protocol, ignores `dependsOn`, and checks… |
| C-017 | BEFORE | srs-rust engine | error | S | The primary package is loaded from the fixed path `package/package.json` where the spec is said to allow… |
| C-018 | BEFORE | srs-rust engine | error | M | Install conflicts are keyed on the `namespace/name` string form, which the reference-strength decision… |
| C-019 | BEFORE | srs-web | form | M | The essay snapshot builds a container whose children are existing containers that live elsewhere; one home… |
| C-020 | BEFORE | corpora | data | M | Four packages sit at different versions in srs-programme and muDemocracy (argument 1.3.0/1.4.0, governance… |
| C-021 | BEFORE | corpora | data | S | muDemocracy holds 4 duplicate relations |
| C-022 | BEFORE | corpora | data | S | `supersedes` edges whose target is not in the `superseded` state: 6 in the spec corpus, 1 in… |
| C-023 | BEFORE | several repositories | gap | M | Create the operations register: every engine operation with the rule it implements, its cell, everything… |
| C-024 | BEFORE | several repositories | error | S | A container entry file refuses unknown fields in both schema and engine |
| C-025 | R13 | srs spec | form | S | `composition.json` holds an inline copy of `DiscoveryQuery`, kept equal to `discovery.json` by a script |
| C-026 | R13 | srs spec | form | S | `navigationLinks` is in the Composition schema; no corpus uses it and the renderer never read it |
| C-027 | R13 | srs spec | gap | M | Nothing says which changes to a container or a document need a migration and which are ordinary edits |
| C-028 | R13 | srs spec | process | S | The check `part-container-membership` holds nine containers' declared members equal to a `contains` walk:… |
| C-029 | R13 | srs spec | process | M | 66 "prior text, in force until revision 8" passages remain in the spec; no corpus is below 11 |
| C-030 | R13 | srs-rust engine | form | S | Eight serde aliases still accept old names: `properties` for `meta` four times, `relationType` and `name`… |
| C-031 | R13 | srs-rust engine | contract | M | A record whose Type has no identity field is labelled by a ladder of field names (`title`, `heading`,… |
| C-032 | R13 | srs-rust engine | contract | M | Deleting a record removes it from every container and promotes its descendants, and the result reports… |
| C-033 | R13 | srs-rust engine | contract | M | Deleting a container can delete the records held only there, and rewrites its parents' child lists |
| C-034 | R13 | srs-rust engine | contract | L | A heading field (`titleFieldId`) switches on recursion over `contains`, and the renderer drops members… |
| C-035 | R13 | srs-rust engine | contract | L | Navigation below the root merges `contains` targets with the members of containers anchored on the node,… |
| C-036 | R13 | srs-rust engine | contract | S | `excludeInstanceId` is a render option with no rule in the spec |
| C-037 | R13 | srs-rust engine | error | S | A View id that does not resolve renders the baseline with no diagnostic; validation checks `renderViewId`… |
| C-038 | R13 | srs-rust engine | error | S | A discovery section with explicit scope and no container renders the whole repository |
| C-039 | R13 | srs-rust engine | error | S | Section-level `emptyBehavior: show-placeholder` is not honoured; "empty" is stated in two places… |
| C-040 | R13 | srs-rust engine | contract | M | `repo copy` takes its own lossier path: it keeps selected manifest keys, re-keys entries and carries no… |
| C-041 | R13 | srs-rust engine | contract | M | Engine behaviour hangs on the literal relation keys `contains`, `precedes` and `derived-from` |
| C-042 | R13 | srs-web | process | S | srs-web and srs-vscode will read both output shapes during the flip; the revision 12 branches must be… |
| C-043 | R13 | several repositories | form | L | Records are filtered in five forms (DiscoveryQuery, typeFilter, record list flags, the instance index, the… |
| C-044 | R13 | several repositories | form | M | Relations are chosen in four unrelated forms (`relationsPresentation.include`, neighbours, relation list,… |
| C-045 | R13 | several repositories | form | S | `container list` has its own filter form |
| C-046 | R13 | several repositories | strength | M | A Type is named three ways in filters (an id, a namespace and name pair, a `namespace/name` string), in… |
| C-047 | R13 | several repositories | strength | L | No vocabulary of strengths exists for references between instances, containers or repositories |
| C-048 | R13 | several repositories | form | M | `relationType` is written bare and as `namespace/name` at one site (bare 973 / 3,302 / 3,603; namespaced 0… |
| C-049 | R13 | several repositories | placement | M | Order is a number on sections and on View field rows (RFC-041) and a position on outline entries |
| C-050 | R13 | several repositories | form | S | A container carries `title` and `name` (both set on 0 / 33 / 19 containers) and the schema also has… |
| C-051 | R13 | several repositories | form | M | `containerType` is a free string beside the anchor's Type (2 / 3 / 10 distinct values, 12 unchecked across… |
| C-052 | R13 | several repositories | form | L | Container nesting has three forms: `childContainerIds` (15 / 19 declared links), anchor match (122 / 76 /… |
| C-053 | R13 | several repositories | placement | L | 164 sections name a container by id inside a Composition (a template naming content); a bundle carries the… |
| C-054 | R13 | several repositories | form | S | `identityInstanceId` equals the anchor in 241 of 269 containers that set it: two pointers for nearly one thing |
| C-055 | R13 | several repositories | error | M | The engine tests whether a View "fits" a record and falls back to the baseline, using `compatibleTypes` as… |
| C-056 | R13 | several repositories | form | S | A document title comes from a five-step fallback chain; a Composition has no stated title |
| C-057 | R13 | several repositories | form | L | Text and JSON output are different trees: Tier 0 notes are missing from JSON, relations hang on… |
| C-058 | R13 | several repositories | placement | S | The default presentation is "the first entry marked default": list order decides |
| C-059 | R13 | several repositories | form | S | The manifest schema has `packageRef` and `packageRefs`, and `upstreamPackage` is read with a fallback to… |
| C-060 | R13 | several repositories | contract | M | A slice drops anchor-nested containers with no declared link and a record's other memberships, and is… |
| C-061 | R13 | several repositories | gap | L | A container, a Composition and a document have no version rule; the migration splits Compositions and… |
| C-062 | R13 | several repositories | gap | M | Nothing records who set a `home`, by hand or by the migration; a container carries no attribution, and a… |
| C-063 | R13 | several repositories | placement | S | The reverse index over container heads needs placing: declared catalog, or circumstance computed from what… |
| C-064 | R14 | srs-rust engine | form | L | Diagnostics have several shapes: text beside structured, six spellings of a code, four severity lists… |
| C-065 | R14 | srs-rust engine | form | S | Record update exists in replace mode and in merge mode |
| C-066 | R14 | srs-rust engine | contract | M | A definition can be rewritten at the same version (`update_field`, `update_type`), an equal package… |
| C-067 | R14 | srs-rust engine | contract | S | Create and successor with a stated lifecycle state check that the state is reachable, not that the… |
| C-068 | R14 | srs-rust engine | form | S | `protocol import` duplicates `protocol create`, and 44 hidden `--json` flags remain |
| C-069 | R14 | several repositories | form | L | "Who" has five forms: the actor object, a `source` enum, `publisher` strings, `capturedBy`, `authored-by`… |
| C-070 | R14 | several repositories | form | L | "From where" has five forms: `sourceRefs`, `lineage`, `provenance`, import records, `derived-from` relations |
| C-071 | R14 | several repositories | form | L | "Which generation" has eight forms: integer `version`; SemVer; `dataModelRevision` and `registryRevision`;… |
| C-072 | R14 | several repositories | form | L | The human-readable name has four spellings (`name` on eight definition kinds, `title` on six constructs,… |
| C-073 | R14 | several repositories | form | M | A lifecycle is reached inline on a Type or by reference |
| C-074 | R14 | several repositories | placement | S | Protocol stages are ordered by number where outline entries and (after revision 13) sections are ordered… |
| C-075 | R14 | several repositories | strength | M | `PackageRef` is a locator that also carries an id and a version: two strengths in one reference |
| C-076 | R14 | several repositories | contract | S | The snake_case rule for `Field.name` lives only in a spec-repository script; the schema says plain string… |
| C-077 | R14 | several repositories | form | S | A bundle is written with both `dependencyRefs` and `packageDependencies`; decision 628cf6c4 lists a rename… |
| C-078 | R14 | several repositories | strength | L | A field id is a lineage reference, so a new Field version re-validates records whose Type is pinned |
| C-079 | R14 | several repositories | contract | M | `declaredExtensions` is a free string list; the engine refuses only retired values, so a declared but… |
| C-080 | AFTER | srs spec | gap | L | Nothing marks the first public release, and there is no process for a spec version update |
| C-081 | AFTER | srs spec | gap | L | SRS has no construct for an act |
| C-082 | AFTER | srs spec | placement | M | For invariants, the directory a record sits in is the ratification act: location carries meaning, against… |
| C-083 | AFTER | srs spec | process | M | 36 of 70 decision records were edited after the day they were made |
| C-084 | AFTER | srs spec | process | M | Allowlist entries carry no end: 11 allowlist files, about 552 entries in spec-language alone, and a string… |
| C-085 | AFTER | srs spec | process | S | Eleven of 72 spec-repository scripts sit outside the checks registry and CI (`convert-*`, `migrate-p4`,… |
| C-086 | AFTER | srs spec | process | S | The compass says the three doors live in `CLAUDE.md` with no guard |
| C-087 | AFTER | srs spec | form | S | The engine pin is declared three ways: a workflow variable, a URL in `ensure-srs-cli.mjs`, and a hook path… |
| C-088 | AFTER | srs spec | process | M | The spec repository is tied to one machine or build: `.mcp.json` relative paths, `hooks/pre-commit`,… |
| C-089 | AFTER | srs spec | gap | L | The spec repository's checks and allowlists travel to no other repository |
| C-090 | AFTER | srs spec | gap | L | No conformance level is declared for an implementation |
| C-091 | AFTER | srs spec | gap | M | No conformance fixture covers succession or the identity of records, and relations have warning-only structure |
| C-092 | AFTER | srs spec | gap | L | Assertion is the most used construct and the least ruled: thousands of relations, no decision tagged with… |
| C-093 | AFTER | srs spec | gap | L | Empty places the inventories list and no other item covers: a container entry has no id and carries only… |
| C-094 | AFTER | srs spec | process | M | Ruled and unused: cross-field rules on a Type (RFC-019) 0 / 0 / 0; slices 0; readmes 0 of 6 / 8 / 10… |
| C-095 | AFTER | srs-rust engine | process | S | Engine decision records (58 ADRs) and pull requests name no cell, and the engine's agent rules do not… |
| C-096 | AFTER | srs-rust engine | contract | S | Saving normalises with no migration: `fieldValues` are reordered and type hints re-stamped, and retired… |
| C-097 | AFTER | srs-rust engine | contract | M | Undeclared side effects to declare or remove: creating a relation that already exists does nothing,… |
| C-098 | AFTER | srs-rust engine | form | S | Three slugify functions |
| C-099 | AFTER | srs-rust engine | gap | M | There is no slice import in any crate |
| C-100 | AFTER | srs-rust engine | contract | L | OKF export drops lifecycle state, tags, `meta`, `fieldMeta`, `sourceRefs`, type id and version, relation… |
| C-101 | AFTER | srs-rust engine | gap | L | MCP cannot slice, archive, export or install a package, export OKF, migrate, manage a registry, delete… |
| C-102 | AFTER | corpora | data | S | srs-programme declares no extensions while using lifecycles, blueprints and a protocol; muDemocracy… |
| C-103 | AFTER | corpora | data | M | After the migration each repository has detached and unplaced containers and an `unfiled` list (simulated:… |
| C-104 | AFTER | several repositories | form | S | `srsVersion` reads `2.0-draft` in every corpus and gates nothing: the schema allows any string and the… |
| C-105 | AFTER | several repositories | process | L | Several things still depend on being allowed to evolve and must be withdrawn or re-ruled at the trigger:… |
| C-106 | AFTER | several repositories | gap | L | The positive half of "office over testimony" is not implemented: no signatures, no verified publishers, no… |
| C-107 | AFTER | several repositories | gap | M | No `createdBy` on containers, entries, definitions, the package manifest, the repository manifest or… |
| C-108 | AFTER | several repositories | gap | L | No successor mechanism for containers, documents, relations, notes or the manifest; a successor record is… |
| C-109 | AFTER | several repositories | contract | L | Records are edited in place (records whose `updatedAt` differs from `createdAt`: 646 of 722, 2,319 of… |
| C-110 | AFTER | several repositories | form | L | Seven capabilities have many forms and no scheduled reduction: "which thing is this" (8), "A stands in a… |
| C-111 | AFTER | several repositories | strength | M | References between instances that revision 13 does not touch have no declared strength: relation… |
| C-112 | AFTER | several repositories | gap | L | Packages travel between repositories by copy: no remote references, no registry package entries, and… |
| C-113 | AFTER | several repositories | gap | L | Blueprint completeness does not exist in the engine, and "valid and complete" has a different form at each… |
| C-114 | AFTER | several repositories | form | L | Blueprints and Protocols each rebuilt naming, filtering, scope and order; they adopt the common… |

## BEFORE the container work

### Srs spec (9)

**C-001.** The compass shows a dash for the boundary clause of axes 1-7 and 3-9; axis 6-12 delegates to the missing 3-9 clause.

- Cells: Versioning, Reference, Description, Governance (Containment, Portability by delegation). Kind: error.
- Where: srs spec. docs/charter/decision-compass.md:54,56,59 (origin/master 273b37b); clauses exist in srs/records/tier-2/mechanism-b77c2117.json and mechanism-6c75ed59.json.
- Test: none yet (the compass drift guard does not compare clauses with mechanism records).
- Phase: BEFORE, an error, and RFC 1 must cite both clauses. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.
- Verification: VERIFIED: both rows show a dash; both clause texts are present in the two mechanism records.

**C-002.** RFC-027 [I-027-4] filters displayed relations on a Relation `status` that the relation schema does not have and cannot carry.

- Cells: Assertion, Conformance. Kind: error.
- Where: srs spec. rfcs/rfc-027-document-view-relations-presentation.md:97,163,204 (Accepted, Revision 5); docs/agents/presentation/projection/view/relationspresentation-rfc-027.md:13; docs/schema/2.0/relation.json has no `status` and additionalProperties false; engine Relation struct has no status (srs-core/src/types/relation.rs:15-34).
- Test: idl-schema-conformance (exists, does not catch it); form.
- Phase: BEFORE, an error, and RFC 3 replaces RFC-027 so must not carry the rule forward. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none (srs#287 OPEN is adjacent: relation-layer prose rot, item 8 covers RFC-005 status semantics).
- Verification: VERIFIED.

**C-003.** RFC-050 still reads Draft (Revision 3) although the design treats it as accepted in substance and decision D8 absorbs it.

- Cells: Governance. Kind: error.
- Where: srs spec. rfcs/rfc-050-compositions-name-no-content.md:5 `**Status**: Draft (Revision 3)`; design J1 ("an owner ruling never carried out"), D8.
- Test: rfc-integration (exists; checks .md against record, not against rulings).
- Phase: BEFORE, an error in a text the new RFCs supersede and must cite. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: srs#851 OPEN.
- **Owner ruling needed:** Is the label corrected now, or only when RFC-050 is marked superseded at the flip?
- Verification: VERIFIED that the file says Draft. The acceptance ruling itself was not located; it is asserted by the design document.

**C-004.** The integration allowlist lists RFC-042 as `pending` citing srs#559, which is closed, as are the other three fold units; the allowlist's own rule requires an open issue.

- Cells: Governance, Conformance. Kind: error.
- Where: srs spec. rfcs/integration-allowlist.json (entry 042, issue srs#559, disposition pending; its $comment: pending "MUST cite a currently-open issue"); srs#559, #562, #563, #564 all CLOSED.
- Test: rfc-integration (exists; does not test that the cited issue is open).
- Phase: BEFORE, an error in the gate that decides when the new RFCs may be accepted. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none (srs#559 CLOSED is the cited issue).
- Verification: VERIFIED.

**C-005.** The `contains` relation-type description says it defines structural membership, against RFC-034 [R4].

- Cells: Assertion, Containment. Kind: error.
- Where: srs spec. srs#1058; design Evidence section.
- Test: none yet.
- Phase: BEFORE, an error, and RFC 2 restates [R4] (B1, B8). Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: srs#1058 OPEN.
- Verification: UNVERIFIED: taken from the open issue, file not re-read.

**C-006.** Create the forms register: per capability the one canonical form, where it is used, every other form with its replacement and end boundary; a ratchet check so a count may only fall.

- Cells: Conformance. Kind: gap.
- Where: srs spec. signals paper M1; owner ruling 3 (registers wanted, as form and function); counts 8 to 11 forms per capability across the three inventories.
- Test: form (this item creates it).
- Phase: BEFORE, needed to measure: it fixes today's counts before any form is removed. Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: none.

**C-007.** Add to the compass: the three-level reading (axis, poles, motion), the three axes in two contexts, the placement test, the same-form check, the three hinges, and blurry placements with confidence and neighbour; fix the Repository cell's noun ("catalog" has two meanings since RFC-038).

- Cells: all (charter). Kind: process.
- Where: srs spec. signals paper M5; design part M (status: a first reading, not reviewed); Cardinal inventory, Repository pole.
- Test: placement (this item defines it).
- Phase: BEFORE, RFC 1 classifies every rule by these tests and must cite them. Breaking: no. Migration: no. Size: M.
- Depends on: C-001. Tracking: none.
- **Owner ruling needed:** Charter text changes by owner merge; is part M adopted as read, or after the orthogonality tests are run?

**C-008.** State the principle that a container is a fractal implementation of the whole system, and list which whole-system capabilities a container has: version, attribution, succession, governance, portability, unknown-content carry.

- Cells: all twelve, on the container. Kind: gap.
- Where: srs spec. owner ruling 4; design M6 (five unanswered questions); signals S4 (unanchored, well held, split).
- Test: placement; form (same form at every level).
- Phase: BEFORE, RFC 1 and RFC 2 must cite it. Breaking: no. Migration: no. Size: L.
- Depends on: C-007. Tracking: srs#939 OPEN (adjacent: a container that can say what it is for).
- **Owner ruling needed:** How far is "as far as practical": which of M6's five questions must be answered in revision 13, and which may wait?

**C-009.** The Pattern Grid decision was edited in place a week after it was made, though its own scope says refinements are successor decisions; record the edit as a correction.

- Cells: Succession, Governance. Kind: process.
- Where: srs spec. Fixed inventory, Succession overwrites; signals paper Before list.
- Test: none yet.
- Phase: BEFORE, RFC 1 cites this decision. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.

### Srs-rust engine (9)

**C-010.** MCP advertises "supports data-model generation >= 2" while load refuses anything below the current revision (12).

- Cells: Governance, Repository. Kind: error.
- Where: srs-rust engine. srs-mcp-core/src/lib.rs:19,59 (its own copy of the constant); srs-repository/src/manifest.rs:73 (MIN_SUPPORTED = 2), :125 (declared < CURRENT refused); field_type_migration_service.rs:38 (CURRENT = 12).
- Test: contract.
- Phase: BEFORE, an error. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none (srs-rust#1734 OPEN is adjacent: it changes the error code for revisions 0 and 1, not the advertised floor).
- Verification: VERIFIED at srs-rust 1c2f2250.

**C-011.** A repository at a revision newer than the build is not refused at load; it draws only a validation error with no code. The manifest schema says a reader MUST refuse a newer corpus.

- Cells: Governance, Conformance. Kind: error.
- Where: srs-rust engine. manifest.rs:92-125 (`check_manifest` tests only `<`); validation.rs:194-221 (error diagnostic, `code: None`, and a stale 'compatibility path' message for the unreachable lower case); spec docs/schema/2.0/manifest.json dataModelRevision description ("MUST refuse it as a newer corpus"); boundary_service.rs:255 refuses `!=` for registry-served repositories only.
- Test: contract; a conformance fixture (none yet).
- Phase: BEFORE, an error, and staged loading of revision 13 (unit 4) builds on this gate. Breaking: no. Migration: no. Size: S.
- Depends on: C-010. Tracking: none.
- Verification: VERIFIED by reading the code, not by running it. Design K3 says the engine "refuses unknown revisions"; that holds for the registry path and for strict types, not for the manifest gate.

**C-012.** The engine's own tests run two of the four conformance fixture sets (discovery, arrangement). The other two (field-identity, relations) run only in the spec repository against the pinned CLI, so an engine change is not gated on them.

- Cells: Conformance, Portability. Kind: gap.
- Where: srs-rust engine. srs-rust: srs-repository/tests/discovery_conformance.rs, arrangement_conformance.rs, .github/workflows/release.yml:427-428; no reference to conformance/field-identity or conformance/relations. Spec scripts/checks.json: field-identity-conformance, relation-conformance, arrangement-storage-conformance (tier pinned-cli).
- Test: carry; contract (M4).
- Phase: BEFORE, needed to measure: the fixtures are the bridge the tests rest on. Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: none.
- Verification: VERIFIED in a narrower form. The input called it an error; all four sets do run against an engine binary, but two only at the pinned build.

**C-013.** Fields, Vocabularies and Lifecycles resolve to the first match in load order; relation types to the first live definition; a parent Type by first match. Accepted RFC-055 requires the highest installed version at every lineage site.

- Cells: Reference, Versioning. Kind: error.
- Where: srs-rust engine. srs-repository/src/package.rs:187-188 (resolve_field), :448-449 (resolve_vocabulary), :453-454 (resolve_lifecycle), :92-102 (resolve_relation_type), :230; contrast :113-133 and :179-183 (max_by_key). rfcs/rfc-055-lineage-version-resolution.md (Accepted, Revision 4), Problem 2 and Change A.
- Test: strength; a conformance fixture (none yet).
- Phase: BEFORE, an error: an accepted rule is not implemented (the signals paper had placed it at the second boundary). Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: srs-rust#1660 OPEN.
- **Owner ruling needed:** Fix before the comparison baseline is taken (it can change output where two versions are installed), or hold to revision 14 as the signals paper proposed?
- Verification: VERIFIED.

**C-014.** A container head is validated against the closed container schema at catalog build, so an unknown top-level key is fatal to the load. The owner has ruled a head must carry unknown content.

- Cells: Portability, Containment. Kind: error.
- Where: srs-rust engine. srs-repository/src/catalog.rs:1416-1419 (`validate_by_id(CONTAINER_SCHEMA_ID)` then `self.error`, fatal under [R24], catalog.rs:196-259); srs-schema/schemas/2.0/container.json:8 additionalProperties false; the Container struct already keeps unknown keys (srs-core/src/types/container.rs:50 `#[serde(flatten)] extra`); decision 2e0cd70a ("unknown instance-layer content never fails a load"; schemas stay closed except `meta`).
- Test: carry.
- Phase: BEFORE, an error against decision 2e0cd70a, and staged loading needs it. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.
- Verification: VERIFIED. Content inside `meta` is already carried; the refusal is of unknown top-level keys.

**C-015.** Rendered Compositions drop integer, number and boolean field values.

- Cells: Description, Portability. Kind: error.
- Where: srs-rust engine. srs-rust#1729; signals paper Before list.
- Test: an existing check: the J3 comparison would freeze the defect into the baseline.
- Phase: BEFORE, an error, and it distorts the comparison baseline. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: srs-rust#1729 OPEN.
- Verification: UNVERIFIED: taken from the open issue.

**C-016.** A protocol run advance accepts a stage that is not in the protocol, ignores `dependsOn`, and checks nothing beyond "active".

- Cells: Governance, Conformance. Kind: error.
- Where: srs-rust engine. srs-repository/src/protocol_run_service.rs:130-305 (Mutable inventory); srs-rust#1712.
- Test: contract.
- Phase: BEFORE, an error (use is small: 1 protocol, 0 runs across the corpora). Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: srs-rust#1712 OPEN; srs-rust#585 OPEN.
- Verification: UNVERIFIED: delegated sweep plus the open issue; code not re-read.

**C-017.** The primary package is loaded from the fixed path `package/package.json` where the spec is said to allow any package root.

- Cells: Repository, Containment. Kind: error.
- Where: srs-rust engine. srs-repository/src/store.rs:2240,2319,2372 (literal path); Cardinal inventory, Repository reversed.
- Test: contract.
- Phase: BEFORE, an error if it reproduces. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.
- Verification: UNVERIFIED: the fixed path is in the engine; the spec sentence it is said to contradict was not located.

**C-018.** Install conflicts are keyed on the `namespace/name` string form, which the reference-strength decision demoted to display.

- Cells: Reference, Identity. Kind: error.
- Where: srs-rust engine. Cardinal inventory, Reference reversed; decision c8704763.
- Test: strength.
- Phase: BEFORE, an error if it reproduces. Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: none.
- Verification: UNVERIFIED: no file or line was given and the claim was not re-read.

### Srs-web (1)

**C-019.** The essay snapshot builds a container whose children are existing containers that live elsewhere; one home cannot express that.

- Cells: Containment, Portability. Kind: form.
- Where: srs-web. design K5 risk 3; srs-web at 9949130.
- Test: carry.
- Phase: BEFORE, RFC 3 must not be frozen until the data is examined. Breaking: yes. Migration: yes. Size: M.
- Depends on: none. Tracking: none (srs-web#634 OPEN is adjacent).

### Corpora (3)

**C-020.** Four packages sit at different versions in srs-programme and muDemocracy (argument 1.3.0/1.4.0, governance 1.1.0/1.2.0, stewardship 0.1.0/0.2.0, website 0.2.1/0.6.0), every package reference local, none remote.

- Cells: Governance, Portability, Versioning. Kind: data.
- Where: srs-programme and muDemocracy corpora. Mutable inventory, Governance reversed (package references local 5/7/9, remote 0).
- Test: carry.
- Phase: BEFORE, needed to measure: J2 transforms each first-party package's latest version and checks the published version equals the transform. Breaking: no. Migration: yes. Size: M.
- Depends on: none. Tracking: none.

**C-021.** muDemocracy holds 4 duplicate relations.

- Cells: Assertion, Identity. Kind: data.
- Where: muDemocracy corpus. signals paper Before list; srs-rust#1680 (validate warns on a duplicate edge).
- Test: an existing check: repo validate (duplicate relation edge warning).
- Phase: BEFORE, needed to measure: unit 6 signs each corpus on a clean validation report. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none (srs-rust#1680 CLOSED fixed the cause).

**C-022.** `supersedes` edges whose target is not in the `superseded` state: 6 in the spec corpus, 1 in srs-programme, 3 in muDemocracy. The six in the spec join decision records, and no decision is in that state.

- Cells: Succession, Assertion. Kind: data.
- Where: spec, srs-programme and muDemocracy corpora. Fixed inventory, Succession overwrites.
- Test: none yet (the `superseded` obligation checks state-requires-edge, not the reverse).
- Phase: BEFORE, needed to measure, and unit 8 links superseded decisions. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.
- **Owner ruling needed:** For decision records: move the targets to a `superseded` state, or is the edge alone the record?

### Several repositories (2)

**C-023.** Create the operations register: every engine operation with the rule it implements, its cell, everything it writes beyond what it names, and the adapters that expose it; an engine test that every exposed operation is listed.

- Cells: Assertion, Governance, Conformance. Kind: gap.
- Where: several. signals paper M2; owner ruling 3; about 190 CLI, 141 WASM, 45 MCP operations; the reference-sites table and its guard test are the precedent.
- Test: contract (this item creates it).
- Phase: BEFORE, needed to measure: every contract item below is found or closed through it. Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: none.

**C-024.** A container entry file refuses unknown fields in both schema and engine.

- Cells: Portability, Containment. Kind: error.
- Where: several. spec docs/schema/2.0/stored-container-entry.json:12 additionalProperties false; engine srs-core/src/types/container.rs:57 deny_unknown_fields; catalog.rs classify_container_entry via container_store::parse_entry.
- Test: carry.
- Phase: BEFORE, an error if decision 2e0cd70a reaches entries. Breaking: no. Migration: no. Size: S.
- Depends on: C-014. Tracking: none.
- **Owner ruling needed:** Does carry-unknown extend to entry files? RFC-051 and RFC-043 [R1] say an entry has no other property, and the design leaves entries unchanged.
- Verification: VERIFIED that both refuse. Whether that is an error depends on the ruling asked for.

## R13: with the container and section work

### Srs spec (5)

**C-025.** `composition.json` holds an inline copy of `DiscoveryQuery`, kept equal to `discovery.json` by a script.

- Cells: Conformance. Kind: form.
- Where: srs spec. design L7; scripts/checks.json `discovery-query-defs-identical`.
- Test: an existing check: discovery-query-defs-identical (deleted with the copy).
- Phase: R13, the copy is in a schema revision 13 rewrites. Breaking: no. Migration: no. Size: S.
- Depends on: C-043. Tracking: none.

**C-026.** `navigationLinks` is in the Composition schema; no corpus uses it and the renderer never read it.

- Cells: Conformance. Kind: form.
- Where: srs spec. design C6.
- Test: form.
- Phase: R13, approved removal in a schema revision 13 rewrites. Breaking: yes. Migration: no. Size: S.
- Depends on: none. Tracking: none.

**C-027.** Nothing says which changes to a container or a document need a migration and which are ordinary edits.

- Cells: Governance. Kind: gap.
- Where: srs spec. design M6 Governance; Mutable inventory, Governance empty.
- Test: none yet.
- Phase: R13, RFC 1 must answer it for the forms it defines. Breaking: no. Migration: no. Size: M.
- Depends on: C-008. Tracking: none.

**C-028.** The check `part-container-membership` holds nine containers' declared members equal to a `contains` walk: one fact kept twice in the spec corpus.

- Cells: Containment, Assertion. Kind: process.
- Where: srs spec. Mutable inventory, Containment reversed; design B8 (no container is required to copy relations), K3 (five spec scripts change).
- Test: an existing check: part-container-membership.
- Phase: R13, spec scripts are consumers prepared in unit 5. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.

**C-029.** 66 "prior text, in force until revision 8" passages remain in the spec; no corpus is below 11. Old RFC texts, superseded decisions and retired rules (RFC-034, 042, 043 in part; RFC-050, RFC-054, RFC-057; I-64; decisions 8aed3412, cd27c096, 0750c62f) need marking and linking.

- Cells: Succession, Governance. Kind: process.
- Where: srs spec. design H, J4 unit 8.
- Test: none yet.
- Phase: R13, decided: rollout unit 8. Breaking: no. Migration: no. Size: M.
- Depends on: C-003, C-022. Tracking: none.

### Srs-rust engine (12)

**C-030.** Eight serde aliases still accept old names: `properties` for `meta` four times, `relationType` and `name` for `key`, `showPlaceholder`, `documentViews`. Decision 628cf6c4 says an old name does not linger as an accepted alias, and aliased keys are rewritten on the next save with no migration.

- Cells: Description, Conformance, Governance. Kind: form.
- Where: srs-rust engine. srs-core/src/types/lifecycle.rs:74,95,127; term.rs:50; relation_type_definition.rs:21,59; view.rs:347; srs-repository/src/repository_portability.rs:52; srs/records/tier-2/rfc-decision-628cf6c4.json.
- Test: form.
- Phase: R13, on the accepted during list: a revision is the declared boundary. Breaking: yes. Migration: no. Size: S.
- Depends on: C-006. Tracking: none.
- Verification: VERIFIED: exactly eight outside tests; the decision text was confirmed.

**C-031.** A record whose Type has no identity field is labelled by a ladder of field names (`title`, `heading`, `name`, `label`, then type name), used at 11 call sites.

- Cells: Identity, Description. Kind: contract.
- Where: srs-rust engine. srs-repository/src/record_label.rs:66-102; RFC-020 [N+36]; design C5 (`heading.else`).
- Test: contract.
- Phase: R13, on the accepted during list; the heading rule replaces it in rendering. Breaking: yes. Migration: no. Size: M.
- Depends on: C-023. Tracking: none (srs-rust#376 CLOSED introduced the present form).
- Verification: VERIFIED that the ladder exists. NOT REPRODUCED as "no rule in the spec": the code cites RFC-020 [N+36], which leaves the field names to the implementation. It is a sanctioned heuristic, not an unruled one.

**C-032.** Deleting a record removes it from every container and promotes its descendants, and the result reports only the cascaded relations. Three operations can remove an entry that is a child container's anchor without notice.

- Cells: Assertion, Containment. Kind: contract.
- Where: srs-rust engine. srs-repository/src/record_store.rs:739-809 (`remove_instance_from_all_containers`), :946-950 (DeleteRecordResult: instance_id, cascaded_relations); design K2.
- Test: contract.
- Phase: R13, on the accepted during list; K2 gives the result type a place for it. Breaking: no. Migration: no. Size: M.
- Depends on: C-023. Tracking: none.
- Verification: VERIFIED for delete_record. The promotion of descendants was not re-read.

**C-033.** Deleting a container can delete the records held only there, and rewrites its parents' child lists.

- Cells: Assertion, Containment, Succession. Kind: contract.
- Where: srs-rust engine. Fixed inventory, Assertion side effects; design K2 (delete a container that is a home).
- Test: contract.
- Phase: R13, the container operations are rewritten in unit 4. Breaking: yes. Migration: no. Size: M.
- Depends on: C-023. Tracking: none.
- Verification: UNVERIFIED: delegated sweep, not re-read.

**C-034.** A heading field (`titleFieldId`) switches on recursion over `contains`, and the renderer drops members that a `contains` ancestor will render. Neither is in an RFC.

- Cells: Assertion, Containment. Kind: contract.
- Where: srs-rust engine. srs-repository/src/render_service.rs:3043; coherence review; design C3 (`follow`, `alsoListed`), G2; RFC-057 withdrawn.
- Test: contract.
- Phase: R13, approved: no hidden behaviour. Breaking: yes. Migration: yes. Size: L.
- Depends on: none. Tracking: none (srs#1056 CLOSED was RFC-057).

**C-035.** Navigation below the root merges `contains` targets with the members of containers anchored on the node, ordered by `precedes`; tree roots are inferred from having no inbound `contains`. The container half is in no RFC, and the payload does not say which Composition opens an item.

- Cells: Containment, Assertion, Repository. Kind: contract.
- Where: srs-rust engine. repository_navigation_service.rs; tree_service.rs:203-230, :364; design part E, G4 difference 8.
- Test: contract.
- Phase: R13, approved: navigation is a document. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-052. Tracking: none.

**C-036.** `excludeInstanceId` is a render option with no rule in the spec.

- Cells: Assertion, Conformance. Kind: contract.
- Where: srs-rust engine. coherence review; MCP composition resource; design C4 (`exclude`).
- Test: contract.
- Phase: R13, the section model states it. Breaking: no. Migration: no. Size: S.
- Depends on: C-023. Tracking: none.

**C-037.** A View id that does not resolve renders the baseline with no diagnostic; validation checks `renderViewId` and not `typeDispatch`.

- Cells: Conformance, Reference. Kind: error.
- Where: srs-rust engine. design part D; G4 difference 1.
- Test: contract.
- Phase: R13, an error, but approved to change as G4 difference 1. Breaking: yes. Migration: no. Size: S.
- Depends on: none. Tracking: none (srs-rust#1544 CLOSED covered `renderViewId`).
- Verification: UNVERIFIED: from the design's implementation study; #1544 may have narrowed it.

**C-038.** A discovery section with explicit scope and no container renders the whole repository.

- Cells: Containment, Conformance. Kind: error.
- Where: srs-rust engine. srs-rust#1732; design G4 difference 3.
- Test: an existing check: the J3 comparison lists it as difference 3.
- Phase: R13, an error, but G4 line 3 is approved on the footing that revision 12 keeps it. Breaking: yes. Migration: no. Size: S.
- Depends on: none. Tracking: srs-rust#1732 OPEN.
- **Owner ruling needed:** Fix on revision 12 (the signals paper's reading, which changes the baseline) or let it land as G4 difference 3 (the approved design's reading)?
- Verification: UNVERIFIED: taken from the open issue.

**C-039.** Section-level `emptyBehavior: show-placeholder` is not honoured; "empty" is stated in two places (`emptyBehavior` on a section, `omitEmptyFields` on a View) with different meanings.

- Cells: Conformance, Description. Kind: error.
- Where: srs-rust engine. srs-rust#1733; design C5, G2 (migrates to "the meaning the engine honours"), M7.
- Test: form; contract.
- Phase: R13, an error, but G2 migrates today's behaviour as it stands. Breaking: yes. Migration: yes. Size: S.
- Depends on: none. Tracking: srs-rust#1733 OPEN.
- **Owner ruling needed:** Same question as for srs-rust#1732: fix on revision 12, or carry today's behaviour through G2?
- Verification: UNVERIFIED: taken from the open issue.

**C-040.** `repo copy` takes its own lossier path: it keeps selected manifest keys, re-keys entries and carries no protocol runs. The new manifest keys (`documents`, `open`, `navigation`) would be dropped unless it is changed.

- Cells: Portability. Kind: contract.
- Where: srs-rust engine. srs-repository/src/repository_portability.rs:363-421, :1502-1509; design B6, K2 (copy a container).
- Test: carry.
- Phase: R13, it handles the manifest and entries that revision 13 changes. Breaking: no. Migration: no. Size: M.
- Depends on: C-023. Tracking: none.
- Verification: UNVERIFIED: delegated sweep, not re-read.

**C-041.** Engine behaviour hangs on the literal relation keys `contains`, `precedes` and `derived-from`.

- Cells: Identity, Assertion. Kind: contract.
- Where: srs-rust engine. Fixed inventory, Identity reversed; design C3 (`contains` has no special status), C2 (`sequence`).
- Test: contract.
- Phase: R13, rendering and navigation lose the special case in this revision; fork and duplicate keep theirs (see the after phase). Breaking: yes. Migration: no. Size: M.
- Depends on: C-023, C-034. Tracking: none.
- Verification: UNVERIFIED: delegated sweep, sites not listed.

### Srs-web (1)

**C-042.** srs-web and srs-vscode will read both output shapes during the flip; the revision 12 branches must be removed afterwards.

- Cells: Conformance. Kind: process.
- Where: srs-web. design K5 risk 4, J4 units 5 and 8.
- Test: none yet.
- Phase: R13, decided: rollout unit 8. Breaking: no. Migration: no. Size: S.
- Depends on: C-057. Tracking: none.

### Several repositories (21)

**C-043.** Records are filtered in five forms (DiscoveryQuery, typeFilter, record list flags, the instance index, the tree resource); exclusion exists in two places only; "in this container" means different things. One record filter, with scope kept apart.

- Cells: Description, Containment. Kind: form.
- Where: several. design L (table of five forms), L2, L5, L6, L7; D14 approved.
- Test: form.
- Phase: R13, on the accepted during list; the migration already rewrites every stored query. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-006. Tracking: none (srs#726 OPEN is the discovery epic).

**C-044.** Relations are chosen in four unrelated forms (`relationsPresentation.include`, neighbours, relation list, the tree). One relation filter.

- Cells: Assertion, Description. Kind: form.
- Where: several. design L3, L6.
- Test: form.
- Phase: R13, on the accepted during list. Breaking: yes. Migration: yes. Size: M.
- Depends on: C-043. Tracking: none.

**C-045.** `container list` has its own filter form. One container filter.

- Cells: Containment, Description. Kind: form.
- Where: several. design L4, L6.
- Test: form.
- Phase: R13, on the accepted during list. Breaking: yes. Migration: no. Size: S.
- Depends on: C-043. Tracking: none.

**C-046.** A Type is named three ways in filters (an id, a namespace and name pair, a `namespace/name` string), in two strengths at one site.

- Cells: Reference, Description. Kind: strength.
- Where: several. design L (prose), L1, M3; decision c8704763 (keyed for filters and dispatch).
- Test: strength; form.
- Phase: R13, part of the record filter, which revision 13 rewrites. Breaking: yes. Migration: yes. Size: M.
- Depends on: C-043. Tracking: none.

**C-047.** No vocabulary of strengths exists for references between instances, containers or repositories. Every reference the design adds or touches needs one: `home`, a document part's container and Composition, `open`, `navigation`, `replaces`, `anchorInstanceId`, `rootContainerId`, entry ids.

- Cells: Reference. Kind: strength.
- Where: several. Cardinal inventory (Reference empty; what this asks of the container design 1); design part M; decision c8704763 covers definitions only.
- Test: strength.
- Phase: R13, on the accepted during list; these forms are the ones revision 13 writes. Breaking: no. Migration: no. Size: L.
- Depends on: C-008. Tracking: none.

**C-048.** `relationType` is written bare and as `namespace/name` at one site (bare 973 / 3,302 / 3,603; namespaced 0 / 2,231 / 1,249).

- Cells: Reference, Identity, Conformance. Kind: form.
- Where: several. Cardinal inventory, Reference; Fixed inventory, Conformance; design L1 (a relation type is named by `namespace/key`).
- Test: form.
- Phase: R13, on the accepted during list; the migration already rewrites Compositions' relation references. Breaking: yes. Migration: yes. Size: M.
- Depends on: C-006. Tracking: none (srs#171 OPEN is the relation-layer epic).

**C-049.** Order is a number on sections and on View field rows (RFC-041) and a position on outline entries.

- Cells: Conformance (same form at every level). Kind: placement.
- Where: several. design B9, M5, M7; G2 (section `order` becomes list order).
- Test: placement; form.
- Phase: R13, on the accepted during list; sections are approved, field rows share the files. Breaking: yes. Migration: yes. Size: M.
- Depends on: none. Tracking: none.

**C-050.** A container carries `title` and `name` (both set on 0 / 33 / 19 containers) and the schema also has `namespace`; most containers have no `name`. The design keeps `title` and makes `name` the path segment, and does not mention `namespace`.

- Cells: Description, Identity. Kind: form.
- Where: several. Mutable inventory, Description reversed; docs/schema/2.0/container.json properties; design B1, G1 (derived names).
- Test: form.
- Phase: R13, on the accepted during list; container model. Breaking: yes. Migration: yes. Size: S.
- Depends on: none. Tracking: none.
- **Owner ruling needed:** What happens to `Container.namespace`, which B1 does not list?

**C-051.** `containerType` is a free string beside the anchor's Type (2 / 3 / 10 distinct values, 12 unchecked across corpora), used as a fallback for View choice and title.

- Cells: Identity, Description, Governance. Kind: form.
- Where: several. design B5, D2 (approved), K3 (set in 202 places); Fixed and Mutable inventories.
- Test: form.
- Phase: R13, approved removal. Breaking: yes. Migration: yes. Size: M.
- Depends on: none. Tracking: none.

**C-052.** Container nesting has three forms: `childContainerIds` (15 / 19 declared links), anchor match (122 / 76 / 10 anchored containers with no declared link) and `contains`. Subtree scope, slices and `effective(C)` read only the declared links. `home` replaces all three.

- Cells: Containment, Reference. Kind: form.
- Where: several. Mutable inventory, Containment reversed; engine container_service.rs:744-764; design B3, B4, D3, G1.
- Test: form; carry.
- Phase: R13, approved. Breaking: yes. Migration: yes. Size: L.
- Depends on: none. Tracking: none.

**C-053.** 164 sections name a container by id inside a Composition (a template naming content); a bundle carries the Composition and not the container. An allowlist of about 52 ids keeps the check green.

- Cells: Containment, Reference, Portability. Kind: placement.
- Where: several. design B6, G3, M5; scripts/checks.json `composition-container-literal` with its allowlist; RFC-050:31.
- Test: placement (the one automated case); carry.
- Phase: R13, approved; document parts replace the literals. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-052. Tracking: srs#851 OPEN.

**C-054.** `identityInstanceId` equals the anchor in 241 of 269 containers that set it: two pointers for nearly one thing.

- Cells: Identity, Containment. Kind: form.
- Where: several. design, Open question; B1.
- Test: form.
- Phase: R13, left for RFC 1, which revision 13 delivers. Breaking: yes. Migration: yes. Size: S.
- Depends on: none. Tracking: none.
- **Owner ruling needed:** Does it stay a separate pointer, or become the anchor except at the root? (RFC 1)

**C-055.** The engine tests whether a View "fits" a record and falls back to the baseline, using `compatibleTypes` as a gate. The spec defines no such test, and RFC-008 [DV-Dx3] says a mismatched View renders what it can.

- Cells: Conformance, Description. Kind: error.
- Where: several. engine render_service.rs:2006-2022; design part D, D7; spec docs/schema/2.0/view.json `compatibleTypes`.
- Test: contract.
- Phase: R13, an error, but approved to change as G4 difference 7 (remove `compatibleTypes`). Breaking: yes. Migration: yes. Size: M.
- Depends on: none. Tracking: none.
- Verification: VERIFIED on the engine side (the gate is there). The schema's "informational" wording was not re-read.

**C-056.** A document title comes from a five-step fallback chain; a Composition has no stated title.

- Cells: Description. Kind: form.
- Where: several. design C6, G4 difference 13; RFC-054 (Draft) folded in.
- Test: form.
- Phase: R13, approved. Breaking: yes. Migration: yes. Size: S.
- Depends on: none. Tracking: srs#928 OPEN.

**C-057.** Text and JSON output are different trees: Tier 0 notes are missing from JSON, relations hang on `ProjectedRecord.relations`, sections are flat lists.

- Cells: Portability, Conformance. Kind: form.
- Where: several. design part F, G4 differences 9 and 10; K3 (srs-web has three readers of the output JSON).
- Test: form; carry.
- Phase: R13, approved: one output tree. Breaking: yes. Migration: no. Size: L.
- Depends on: none. Tracking: none.

**C-058.** The default presentation is "the first entry marked default": list order decides.

- Cells: Repository. Kind: placement.
- Where: several. Cardinal inventory, Repository reversed; design B6 (`isDefault` stays), M3.
- Test: placement.
- Phase: R13, the manifest's presentation list becomes `documents` in this revision. Breaking: yes. Migration: yes. Size: S.
- Depends on: none. Tracking: none.

**C-059.** The manifest schema has `packageRef` and `packageRefs`, and `upstreamPackage` is read with a fallback to `meta.upstreamPackage`.

- Cells: Description, Repository. Kind: form.
- Where: several. Mutable inventory, Description reversed; rfcs/rfc-014-import-tracking-package-binding.md:202.
- Test: form.
- Phase: R13, the manifest is rewritten by the 12 to 13 migration. Breaking: yes. Migration: yes. Size: S.
- Depends on: C-006. Tracking: none.
- Verification: UNVERIFIED in detail: schema and reader not re-read.

**C-060.** A slice drops anchor-nested containers with no declared link and a record's other memberships, and is refused if the boundary's identity entry has descendants. What an export must preserve of `home`, insides and documents is unanswered.

- Cells: Portability, Containment. Kind: contract.
- Where: several. Mutable inventory, line 6 table; design K2 (export a slice), M6 Portability.
- Test: carry.
- Phase: R13, the slice follows `home` in this revision. Breaking: yes. Migration: no. Size: M.
- Depends on: C-008, C-052. Tracking: none (srs-rust#1143 OPEN: RFC-043 follow-ups, slice rules).

**C-061.** A container, a Composition and a document have no version rule; the migration splits Compositions and states none. A change to an outline is an edit.

- Cells: Versioning. Kind: gap.
- Where: several. design M6 Versioning; Cardinal inventory (what this asks 3); Fixed inventory (outline edited in place).
- Test: form (same form at every level).
- Phase: R13, on the accepted during list; a version on a container is a change to a form revision 13 rewrites. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-008. Tracking: none (srs#935 OPEN: versioning standard, adjacent).
- **Owner ruling needed:** Does a container have a version, and is an outline change an edit or an increment?

**C-062.** Nothing records who set a `home`, by hand or by the migration; a container carries no attribution, and a home the migration works out is testimony with no record of its promotion.

- Cells: Attribution, Repository. Kind: gap.
- Where: several. design M3, M6 Attribution; Cardinal inventory (what this asks 2).
- Test: placement.
- Phase: R13, on the accepted during list; the migration sets about 200 homes. Breaking: yes. Migration: yes. Size: M.
- Depends on: C-008. Tracking: none.
- **Owner ruling needed:** Who is recorded as having set a home, and does the owner's signature on the migration report count as the promotion?

**C-063.** The reverse index over container heads needs placing: declared catalog, or circumstance computed from what is on disk. There is no catalog of containers beyond the directory listing.

- Cells: Repository, Containment. Kind: placement.
- Where: several. Cardinal inventory (what this asks 4; Repository empty); design K1.
- Test: placement.
- Phase: R13, the index is built in unit 4. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.

## R14: a second breaking boundary, before public release

### Srs-rust engine (5)

**C-064.** Diagnostics have several shapes: text beside structured, six spellings of a code, four severity lists beside the main one, about 80 sites with no code, one severity test that matches on a message prefix.

- Cells: Identity, Conformance. Kind: form.
- Where: srs-rust engine. Fixed inventory, Identity and Conformance; one uncoded site confirmed at srs-repository/src/validation.rs:216-221 (`code: None`).
- Test: form.
- Phase: R14, breaking for every consumer of diagnostics, and revision 13 does not touch the form. Breaking: yes. Migration: no. Size: L.
- Depends on: C-006. Tracking: none (srs-rust#1339 CLOSED did the Vec<String> payloads; srs-rust#1397 OPEN: exit code on ok:false).
- Verification: UNVERIFIED counts: delegated sweep. One uncoded site was seen directly.

**C-065.** Record update exists in replace mode and in merge mode.

- Cells: Conformance. Kind: form.
- Where: srs-rust engine. Fixed inventory, Conformance.
- Test: form; contract.
- Phase: R14, breaking for callers, and outside the container work. Breaking: yes. Migration: no. Size: S.
- Depends on: C-023. Tracking: none.
- Verification: UNVERIFIED: delegated sweep.

**C-066.** A definition can be rewritten at the same version (`update_field`, `update_type`), an equal package version is accepted on install, and no version bump is enforced.

- Cells: Versioning, Governance. Kind: contract.
- Where: srs-rust engine. srs-repository/src/package_service.rs:627, :1085; Mutable inventory, Governance reversed; decision 2a1e1590; srs-rust#1484.
- Test: contract.
- Phase: R14, refusing these is breaking for callers, and outside the container work. Breaking: yes. Migration: no. Size: M.
- Depends on: C-023. Tracking: srs-rust#1484 CLOSED (partial: refuses when records would stop conforming).
- **Owner ruling needed:** Does decision 2a1e1590 forbid every same-version edit of a definition before release, or only those that break records (what srs-rust#1484 implemented)?
- Verification: NOT REPRODUCED as stated: since #1484 a same-version edit that would invalidate records is refused. The non-breaking in-place edit remains. Code not re-read beyond the issue.

**C-067.** Create and successor with a stated lifecycle state check that the state is reachable, not that the transition is allowed.

- Cells: Governance, Succession. Kind: contract.
- Where: srs-rust engine. Mutable inventory, Governance reversed.
- Test: contract.
- Phase: R14, a stricter check is breaking for callers, and outside the container work. Breaking: yes. Migration: no. Size: S.
- Depends on: C-023. Tracking: none.
- Verification: UNVERIFIED: delegated sweep, no file given.

**C-068.** `protocol import` duplicates `protocol create`, and 44 hidden `--json` flags remain.

- Cells: Description, Conformance. Kind: form.
- Where: srs-rust engine. Mutable inventory, Description reversed.
- Test: form.
- Phase: R14, removing commands and flags is breaking for callers, and outside the container work. Breaking: yes. Migration: no. Size: S.
- Depends on: C-023. Tracking: none.
- Verification: UNVERIFIED: delegated sweep.

### Several repositories (11)

**C-069.** "Who" has five forms: the actor object, a `source` enum, `publisher` strings, `capturedBy`, `authored-by` relations. Ruling 16b20c56 requires one shape.

- Cells: Attribution. Kind: form.
- Where: several. Cardinal inventory, Attribution; signals paper second-boundary list.
- Test: form.
- Phase: R14, breaking, and revision 13 does not touch these forms. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-006. Tracking: none.

**C-070.** "From where" has five forms: `sourceRefs`, `lineage`, `provenance`, import records, `derived-from` relations.

- Cells: Attribution, Reference. Kind: form.
- Where: several. Cardinal inventory, Attribution; signals paper second-boundary list.
- Test: form.
- Phase: R14, breaking, and revision 13 does not touch these forms. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-006. Tracking: none.

**C-071.** "Which generation" has eight forms: integer `version`; SemVer; `dataModelRevision` and `registryRevision`; `srsVersion` and `schemaVersion`; `typeVersion` and `extends*Version`; a `__v1` suffix in generated names; RFC "Revision N"; `lineage.sourceVersion`.

- Cells: Versioning. Kind: form.
- Where: several. Cardinal inventory, Versioning; signals paper second-boundary list.
- Test: form.
- Phase: R14, breaking, and revision 13 does not touch these forms. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-006. Tracking: srs#935 OPEN (RFC candidate: versioning standard).

**C-072.** The human-readable name has four spellings (`name` on eight definition kinds, `title` on six constructs, `label` on terms, states and relation types, `displayLabel` on assignments and view rows), eight forms of "what this is called" in all.

- Cells: Description. Kind: form.
- Where: several. Mutable inventory, Description reversed; RFC-054:37; signals paper second-boundary list.
- Test: form.
- Phase: R14, breaking; the container's two names are the only part revision 13 takes. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-006, C-050. Tracking: none.

**C-073.** A lifecycle is reached inline on a Type or by reference.

- Cells: Conformance. Kind: form.
- Where: several. Fixed inventory, Conformance.
- Test: form.
- Phase: R14, breaking, and revision 13 does not touch lifecycles (revision 12 just did). Breaking: yes. Migration: yes. Size: M.
- Depends on: C-006. Tracking: none.
- **Owner ruling needed:** Is the inline form to go, or are both sanctioned?

**C-074.** Protocol stages are ordered by number where outline entries and (after revision 13) sections are ordered by position.

- Cells: Conformance (same form at every level). Kind: placement.
- Where: several. design M7.
- Test: placement; form.
- Phase: R14, breaking, and Protocols are outside revision 13. Breaking: yes. Migration: yes. Size: S.
- Depends on: C-049. Tracking: none (srs#914 OPEN: Blueprint, Composition and Protocol on common foundations).

**C-075.** `PackageRef` is a locator that also carries an id and a version: two strengths in one reference.

- Cells: Reference. Kind: strength.
- Where: several. Cardinal inventory, Reference reversed.
- Test: strength.
- Phase: R14, breaking, and revision 13 adds manifest keys without changing package references. Breaking: yes. Migration: yes. Size: M.
- Depends on: C-047. Tracking: none.

**C-076.** The snake_case rule for `Field.name` lives only in a spec-repository script; the schema says plain string and the engine has no rule.

- Cells: Description, Conformance. Kind: contract.
- Where: several. scripts/checks.json `field-name-convention` (srs#308); docs/schema/2.0/field.json.
- Test: an existing check: field-name-convention (spec repository only).
- Phase: R14, a pattern in the schema is breaking for outside packages, and fields are outside revision 13. Breaking: yes. Migration: no. Size: S.
- Depends on: none. Tracking: srs#236 OPEN.

**C-077.** A bundle is written with both `dependencyRefs` and `packageDependencies`; decision 628cf6c4 lists a rename of the first to the second as pending.

- Cells: Description, Reference. Kind: form.
- Where: several. srs-repository/src/package_bundle.rs:616-631; decision 628cf6c4 decision_scope; both keys are in docs/schema/2.0/package-bundle.json and package-manifest.json.
- Test: form.
- Phase: R14, a bundle key rename is breaking, and revision 13 does not change the bundle form. Breaking: yes. Migration: yes. Size: S.
- Depends on: C-006. Tracking: none (srs#855 CLOSED: RFC-044 alignment).
- **Owner ruling needed:** Is the rename still pending? In the code the two keys now carry different things (definition references; package requirements).
- Verification: VERIFIED that both are written. NOT REPRODUCED as one thing under two names: they hold different content today.

**C-078.** A field id is a lineage reference, so a new Field version re-validates records whose Type is pinned.

- Cells: Versioning, Reference. Kind: strength.
- Where: several. RFC-055 open question 1; Cardinal inventory, between the poles.
- Test: strength.
- Phase: R14, any rule that forbids it is breaking for packages, and it is outside the container work. Breaking: yes. Migration: no. Size: L.
- Depends on: C-013. Tracking: srs#1030 OPEN.
- **Owner ruling needed:** May a new version of a Field change its contract?

**C-079.** `declaredExtensions` is a free string list; the engine refuses only retired values, so a declared but unknown extension loads silently.

- Cells: Governance, Conformance. Kind: contract.
- Where: several. Mutable inventory, Governance reversed; docs/schema/2.0/manifest.json.
- Test: contract.
- Phase: R14, failing closed is breaking, and outside the container work. Breaking: yes. Migration: no. Size: M.
- Depends on: none. Tracking: srs#312 OPEN.

## AFTER

### Srs spec (15)

**C-080.** Nothing marks the first public release, and there is no process for a spec version update. The owner has ruled the Continuity flip is an environmental trigger (another user depending on the spec), not a version number. Plan the process: what the trigger is, who declares it, where it is recorded, and what a breaking change then needs.

- Cells: Identity, Assertion, Versioning, Governance. Kind: gap.
- Where: srs spec. owner ruling 2; Fixed inventory ("nothing marks the release"); compass row 2-8; signals S6.
- Test: none yet.
- Phase: AFTER, needs design first; it must exist before the trigger can be declared, so revision 14 should not close without it. Breaking: no. Migration: no. Size: L.
- Depends on: none. Tracking: none (srs#397 OPEN: establish the SRS governance process, adjacent).
- **Owner ruling needed:** What counts as "another user depending on the spec", who declares it, and where is the declaration recorded?

**C-081.** SRS has no construct for an act. A state transition has no version, actor, id, statement, witness or authorisation; ratification, migration, import and protocol stages each have a home of convenience. Acts are written as relations instead (`ratifies` 158 times in srs-programme, `authorised-by`, `delegates`).

- Cells: Versioning, Succession, Governance, Attribution. Kind: gap.
- Where: srs spec. signals S1; decisions 2a1e1590 and 16b20c56 (removed with a return trigger); every inventory's Empty list.
- Test: none yet.
- Phase: AFTER, additive, and needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: C-008. Tracking: none.
- **Owner ruling needed:** Has the return trigger of decisions 2a1e1590 and 16b20c56 ("a consumer needs transition history") fired?

**C-082.** For invariants, the directory a record sits in is the ratification act: location carries meaning, against Containment and Assertion.

- Cells: Containment, Governance, Assertion. Kind: placement.
- Where: srs spec. compass, source-of-truth map; signals S2.
- Test: placement.
- Phase: AFTER, needs the act construct first. Breaking: no. Migration: yes. Size: M.
- Depends on: C-081. Tracking: none.

**C-083.** 36 of 70 decision records were edited after the day they were made.

- Cells: Succession, Governance. Kind: process.
- Where: srs spec. Cardinal inventory, Versioning reversed.
- Test: none yet (a check on edits to ratified decisions).
- Phase: AFTER, additive: a check and a correction marker. Breaking: no. Migration: no. Size: M.
- Depends on: C-009. Tracking: none.

**C-084.** Allowlist entries carry no end: 11 allowlist files, about 552 entries in spec-language alone, and a string search found expiry mentioned in one file.

- Cells: Governance, Conformance. Kind: process.
- Where: srs spec. Mutable inventory, Governance reversed; rfcs/integration-allowlist.json; scripts/*-allowlist.json; scripts/checks.json (`composition-container-literal` does carry `expiry`).
- Test: none yet (the forms register's rule: every entry carries its end).
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: M.
- Depends on: C-004, C-006. Tracking: none (srs#427 CLOSED was an earlier instance).
- Verification: Counts are the inventory's grep estimates.

**C-085.** Eleven of 72 spec-repository scripts sit outside the checks registry and CI (`convert-*`, `migrate-p4`, `migrate-tables` and others).

- Cells: Governance. Kind: process.
- Where: srs spec. Mutable inventory, Governance reversed; scripts/checks.json.
- Test: an existing check: checks-registry-membership (covers `check-*.mjs` only).
- Phase: AFTER, additive: register or delete. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.

**C-086.** The compass says the three doors live in `CLAUDE.md` with no guard.

- Cells: Governance. Kind: process.
- Where: srs spec. Mutable inventory, Governance reversed.
- Test: none yet.
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.

**C-087.** The engine pin is declared three ways: a workflow variable, a URL in `ensure-srs-cli.mjs`, and a hook path in `.mcp.json`.

- Cells: Governance, Repository. Kind: form.
- Where: srs spec. Mutable inventory, Governance reversed.
- Test: form.
- Phase: AFTER, additive: no stored form changes. Breaking: no. Migration: no. Size: S.
- Depends on: C-006. Tracking: none.

**C-088.** The spec repository is tied to one machine or build: `.mcp.json` relative paths, `hooks/pre-commit`, `SRS_ACTOR`, a cache keyed by crate version, `docs/spec` rendered by exactly one build.

- Cells: Portability. Kind: process.
- Where: srs spec. Mutable inventory, Portability reversed.
- Test: carry.
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: M.
- Depends on: C-087. Tracking: none.

**C-089.** The spec repository's checks and allowlists travel to no other repository.

- Cells: Portability, Conformance. Kind: gap.
- Where: srs spec. Mutable inventory, Portability reversed.
- Test: carry.
- Phase: AFTER, additive, and needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: none. Tracking: none.

**C-090.** No conformance level is declared for an implementation.

- Cells: Conformance. Kind: gap.
- Where: srs spec. Fixed inventory, Conformance empty; signals After list.
- Test: none yet.
- Phase: AFTER, additive, and needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: C-012. Tracking: none.

**C-091.** No conformance fixture covers succession or the identity of records, and relations have warning-only structure. A rule with no fixture is not listed anywhere.

- Cells: Conformance, Succession, Identity, Assertion. Kind: gap.
- Where: srs spec. Fixed inventory, Conformance empty; signals M4.
- Test: carry; contract.
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: M.
- Depends on: C-012. Tracking: none.

**C-092.** Assertion is the most used construct and the least ruled: thousands of relations, no decision tagged with the cell, one draft RFC. A relation cannot point at a container, a definition or another repository, and a relation instance has no name or description.

- Cells: Assertion. Kind: gap.
- Where: srs spec. Fixed inventory, Assertion empty; signals S5.
- Test: none yet.
- Phase: AFTER, needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: none. Tracking: none (srs#171 OPEN: relation layer coherence epic).

**C-093.** Empty places the inventories list and no other item covers: a container entry has no id and carries only position; a diagnostic has no id; no container declares its Blueprint; a Protocol has no `aiGuidance` above its stages; a package has a `status` but no lifecycle; no migration path for instance data when a Type version changes; no governance over relations or records with no lifecycle; nothing marks a convention as local and no check is tagged to the 3-9 boundary; no registry holds a package entry; no travelling unit smaller than a container.

- Cells: Identity, Containment, Description, Governance, Repository, Portability. Kind: gap.
- Where: srs spec. the "Empty" and "Not implemented" lists of the three inventories.
- Test: none yet.
- Phase: AFTER, additive, and each needs design or a ruling that it is meant to be empty. Breaking: no. Migration: no. Size: L.
- Depends on: C-008. Tracking: none.
- **Owner ruling needed:** Which of these are meant to stay empty?

**C-094.** Ruled and unused: cross-field rules on a Type (RFC-019) 0 / 0 / 0; slices 0; readmes 0 of 6 / 8 / 10 packages; remote package references 0; protocol runs 0.

- Cells: Conformance, Portability, Governance. Kind: process.
- Where: srs spec. signals S5; Fixed and Mutable inventories.
- Test: none yet.
- Phase: AFTER, needs a ruling first: keep, exercise or withdraw. Breaking: no. Migration: no. Size: M.
- Depends on: none. Tracking: none.
- **Owner ruling needed:** Is an unused ruled capability kept as is, exercised in a first-party corpus, or withdrawn before release?

### Srs-rust engine (7)

**C-095.** Engine decision records (58 ADRs) and pull requests name no cell, and the engine's agent rules do not mention the grid.

- Cells: Governance. Kind: process.
- Where: srs-rust engine. signals M3.
- Test: an existing check, to be extended: pr-classification (spec repository only).
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: S.
- Depends on: C-007. Tracking: none.

**C-096.** Saving normalises with no migration: `fieldValues` are reordered and type hints re-stamped, and retired Type keys (`fieldGroups`, `repeatable`, `minItems`, `maxItems`) are accepted and dropped.

- Cells: Governance, Assertion. Kind: contract.
- Where: srs-rust engine. srs-repository/src/record_store.rs:250, :512-514; type_json.rs:66-95 (the drop is deliberate and commented).
- Test: contract.
- Phase: AFTER, additive: declare each in the operations register, or remove it. Breaking: no. Migration: no. Size: S.
- Depends on: C-023, C-030. Tracking: none.
- Verification: The Type-key drop was read and is as described; the record rewrites were not re-read.

**C-097.** Undeclared side effects to declare or remove: creating a relation that already exists does nothing, silently; a successor's relation type is taken from the lifecycle when the caller gives none; a transition can create a record and a relation; fork and duplicate always write `derived-from`; type name and namespace are stored on every typed record as derived state; the core package is merged into every repository with no statement.

- Cells: Assertion. Kind: contract.
- Where: srs-rust engine. Fixed inventory, Assertion side effects.
- Test: contract.
- Phase: AFTER, additive: each becomes a declared part of its operation. Breaking: no. Migration: no. Size: M.
- Depends on: C-023. Tracking: none (srs-rust#1680 CLOSED touched the duplicate create).
- Verification: UNVERIFIED: delegated sweep, no files given.

**C-098.** Three slugify functions.

- Cells: Description, Identity. Kind: form.
- Where: srs-rust engine. Mutable inventory, Description reversed.
- Test: form.
- Phase: AFTER, internal: no stored or public form changes if outputs agree. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.
- Verification: UNVERIFIED: delegated sweep.

**C-099.** There is no slice import in any crate.

- Cells: Portability. Kind: gap.
- Where: srs-rust engine. Mutable inventory, Portability reversed.
- Test: carry.
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: M.
- Depends on: C-060. Tracking: none.

**C-100.** OKF export drops lifecycle state, tags, `meta`, `fieldMeta`, `sourceRefs`, type id and version, relation ids and entry depth, and nests by `contains` and orders by `precedes`, not by entries. There is no OKF import.

- Cells: Portability, Containment. Kind: contract.
- Where: srs-rust engine. srs-repository/src/okf_export_service.rs; Mutable inventory, Portability reversed and line 6 table.
- Test: carry.
- Phase: AFTER, additive, and the export's shape needs design after `home`. Breaking: no. Migration: no. Size: L.
- Depends on: C-052. Tracking: srs-rust#756 OPEN (OKF import).
- Verification: UNVERIFIED: delegated sweep.

**C-101.** MCP cannot slice, archive, export or install a package, export OKF, migrate, manage a registry, delete anything, or change definitions. A repository reached only by MCP cannot be migrated or exported.

- Cells: Portability, Repository. Kind: gap.
- Where: srs-rust engine. Mutable inventory, Portability reversed; operation counts about 190 / 141 / 45.
- Test: contract (adapters column of the operations register).
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: L.
- Depends on: C-023. Tracking: none.

### Corpora (2)

**C-102.** srs-programme declares no extensions while using lifecycles, blueprints and a protocol; muDemocracy declares `ext:blueprint` and `ext:relations`, which were not found as extension records.

- Cells: Governance. Kind: data.
- Where: srs-programme and muDemocracy corpora. Mutable inventory, Governance reversed.
- Test: an existing check, once strict: declared-extensions conformance report (srs-rust#648).
- Phase: AFTER, data repair; needed before the engine fails closed. Breaking: no. Migration: no. Size: S.
- Depends on: none. Tracking: none.
- Verification: UNVERIFIED: the inventory itself did not settle whether the two names are defined extensions.

**C-103.** After the migration each repository has detached and unplaced containers and an `unfiled` list (simulated: 48 detached and 161 unfiled records in muDemocracy, 34 and 319 in srs-programme, every RFC and decision of the spec). Today 195 / 319 / 161 records are in no container.

- Cells: Containment. Kind: data.
- Where: every corpus in the ledger (design J6). design E, G1, J4 unit 8; Mutable inventory, Containment reversed.
- Test: an existing check, after the flip: repo validate warnings (detached, unplaced).
- Phase: AFTER, decided: each repository's own work after the flip; warnings block nothing. Breaking: no. Migration: no. Size: M.
- Depends on: C-052. Tracking: none.
- Verification: Simulated with an earlier form of the root rule; to be re-run in unit 1.

### Several repositories (11)

**C-104.** `srsVersion` reads `2.0-draft` in every corpus and gates nothing: the schema allows any string and the engine never tests it.

- Cells: Versioning, Governance. Kind: form.
- Where: several. spec srs/manifest.json:87; docs/schema/2.0/manifest.json:21-24 (type string, no enum); engine: written as a literal (archive.rs:640 default, agent_index_service.rs:540), compared only in diff.rs:262; tests also write "2.0" (attachment_policy_service.rs:316).
- Test: form.
- Phase: AFTER, needs design first: its meaning follows from the spec version process, now that it is not the mark for the flip. Breaking: no. Migration: no. Size: S.
- Depends on: C-071, C-080. Tracking: none.
- Verification: VERIFIED for the spec corpus and the engine. The other corpora were not opened.

**C-105.** Several things still depend on being allowed to evolve and must be withdrawn or re-ruled at the trigger: an upgrade may overwrite a definition at the same id and version (e5828aa8); a Composition title changes in place; backward compatibility is waived in the engine; the reader refuses every revision but the current one with no fallback; 18 migrations rewrite in place; RFC-048 warnings may become errors.

- Cells: Identity, Assertion, Versioning. Kind: process.
- Where: several. Fixed inventory, line 2 between the poles; Cardinal inventory, Versioning reversed.
- Test: none yet.
- Phase: AFTER, needs design first: each is decided by the spec version process. Breaking: yes. Migration: no. Size: L.
- Depends on: C-080. Tracking: none.

**C-106.** The positive half of "office over testimony" is not implemented: no signatures, no verified publishers, no stored record of a verification. The actor id is whatever the host passes in.

- Cells: Attribution, Repository. Kind: gap.
- Where: several. Cardinal inventory, line 4 between the poles; Attribution weak.
- Test: none yet.
- Phase: AFTER, additive, and needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: C-081. Tracking: none.

**C-107.** No `createdBy` on containers, entries, definitions, the package manifest, the repository manifest or registry entries; no `updatedBy` anywhere.

- Cells: Attribution. Kind: gap.
- Where: several. Cardinal inventory, Attribution empty.
- Test: form (same form at every level).
- Phase: AFTER, additive. Breaking: no. Migration: no. Size: M.
- Depends on: C-062, C-069. Tracking: none (srs#850 CLOSED: RFC-046, records, notes and relations only).

**C-108.** No successor mechanism for containers, documents, relations, notes or the manifest; a successor record is not placed in its predecessor's containers; fork swaps into one container only.

- Cells: Succession, Containment. Kind: gap.
- Where: several. Fixed inventory, Succession empty; design M6 Succession; Mutable inventory, blurry edges.
- Test: none yet.
- Phase: AFTER, additive, and needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: C-008, C-061. Tracking: none (srs#322 OPEN: record transmutation, adjacent).

**C-109.** Records are edited in place (records whose `updatedAt` differs from `createdAt`: 646 of 722, 2,319 of 2,429, 1,519 of 1,813), an update can rewrite the Type version, and nothing in the standard requires succession for records. The successor path is rare (7 `supersedes` in the spec corpus).

- Cells: Versioning, Succession. Kind: contract.
- Where: several. Cardinal inventory, Versioning reversed; Fixed inventory, Succession overwrites; decision 2a1e1590 (the state carve-out).
- Test: contract.
- Phase: AFTER, needs design first: the norm is unruled. Breaking: no. Migration: no. Size: L.
- Depends on: C-081. Tracking: none.
- **Owner ruling needed:** Is editing a record in place the intended norm, with succession reserved for named cases?

**C-110.** Seven capabilities have many forms and no scheduled reduction: "which thing is this" (8), "A stands in a relation to B" (8), "replaced by" (8), "is this right" (9), "how change is authorised" (10), "a travelling copy" (11), "what is installed" (4), plus "what this means" (6). "What is inside this" (11) is reduced in part by revision 13.

- Cells: Identity, Assertion, Succession, Conformance, Governance, Portability, Repository, Description, Containment. Kind: form.
- Where: several. the three inventories' "one capability" lists; signals paper, section 5 schedules only five of them.
- Test: form.
- Phase: AFTER, needs design first: each enters the forms register with today's count, and a reduction is scheduled from there. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-006. Tracking: none.
- **Owner ruling needed:** For these capabilities, is reduction wanted before release, or is the register's ratchet (no new form) enough?

**C-111.** References between instances that revision 13 does not touch have no declared strength: relation endpoints, `sourceRefs`, reference-valued fields. The strength is stated in schema prose, not in anything a machine reads; the engine's table covers 50 definition sites only.

- Cells: Reference. Kind: strength.
- Where: several. Cardinal inventory, Reference (open rows; empty).
- Test: strength (extend the reference-sites table and its guard test).
- Phase: AFTER, additive: declaring a strength changes no stored form. Breaking: no. Migration: no. Size: M.
- Depends on: C-047. Tracking: none.

**C-112.** Packages travel between repositories by copy: no remote references, no registry package entries, and RFC-047 (distribution and binding) is a draft.

- Cells: Portability, Repository. Kind: gap.
- Where: several. signals S5; Mutable inventory; RFC-047.
- Test: carry.
- Phase: AFTER, additive, and needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: C-020. Tracking: srs#871 OPEN.

**C-113.** Blueprint completeness does not exist in the engine, and "valid and complete" has a different form at each of four levels (field value, record, relation type, Blueprint); RFC-048 covers one, in draft.

- Cells: Conformance, Governance. Kind: gap.
- Where: several. Mutable inventory, Governance reversed; design M7.
- Test: form (same form at every level).
- Phase: AFTER, needs design first. Breaking: no. Migration: no. Size: L.
- Depends on: none. Tracking: srs#914 OPEN.

**C-114.** Blueprints and Protocols each rebuilt naming, filtering, scope and order; they adopt the common capabilities when next revised.

- Cells: Governance, Description. Kind: form.
- Where: several. design I (RFC 1), M1; signals After list.
- Test: form.
- Phase: AFTER, needs RFC 1 first; then breaking for those two kinds. Breaking: yes. Migration: yes. Size: L.
- Depends on: C-043, C-074, C-113. Tracking: srs#914 OPEN.
