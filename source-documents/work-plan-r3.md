# Work plan: a consistent SRS before the first outside user

2026-11-29. Written unattended, from the owner's rulings of the day. It folds together the approved
container and section design, the grid inventories, the reversal check and the clean-up inventory.

## Where things stand

**Done today**
- RFC-057 withdrawn. Container and section design approved, with parts L (filters) and M (foundation).
- The Pattern Grid inventoried on all six lines; signals, tests and reversals written up.
- Clean-up inventory: 114 items, each once, with the claimed errors re-checked against current code.
- Revision 12 landed in the spec repository: srs#1059 merged by the owner at 11:39.

**In hand** (see the log at the end for what ran unattended)
- Revision 12 in the other repositories.
- The rollout ledger.
- The compass refinement.

**Rules in force**
1. No hidden behaviour.
2. One way per goal, balanced against structure that needs no enforcement.
3. The system before the part.
4. A graph, not a tree. A tree is fitted to an export.
5. Foundations come as pairs: axis, two poles, motion. Six axes are three, each in two contexts.
6. Blurry edges are expected. Place relatively, mark confidence, name the neighbour.
7. A container is a fractal of the whole, as far as is practical.
8. The reversal rule: a nested level may take the opposite pole when a decision states it, gives its
   test and names its consequence.
9. Form and function: the forms register and the operations register.
10. Errors are fixed. Not everything is solved at once.
11. The flip to continuity is an event, another user depending on the spec. Breaking changes are made
    before it.

## The four phases

| Phase | What goes in it | Items | Breaking |
|---|---|---|---|
| **Before** | Errors; what the RFCs must cite; what lets us measure | 24 | No |
| **Revision 13** | Containers, sections, documents, navigation, and the forms they touch | 39, plus the approved design | Yes, one migration |
| **Revision 14** | Breaking changes to forms revision 13 does not touch; the version process | 16 | Yes, one migration |
| **After** | Additive work, and what needs design first | 35 | No |
| **Throughout** | Checks with every change, weekly reviews, a monthly census, a retrospective at each boundary | | No |

By kind, across all 114: form 29, gap 21, error 18, contract 17, process 13, placement 6, data 5,
strength 5. By size: 44 under a day, 39 of days, 31 that need an RFC or a design.

The full list, with evidence, test, phase and existing issue for each, is `cleanup/inventory.md`.

## Phase 0: revision 12 everywhere

The spec repository is at 12. Each other repository needs one PR that moves its pin and its data
together. None is merged by an agent.

| Repository | What moves |
|---|---|
| srs-rust, srs-vscode | Schema mirror; the governance 1.2.5 seed |
| srs-web | Bindings pin; help corpus; bundled governance seed |
| srs-context | Pin; `context/` |
| srs-programme and clerk | Pins; corpus and handbook. Merged together. |
| muDemocracy.org | Pin; `muSrs/` |
| semanticops.com | Pin; source and the meeting example |
| greenmans_creation, the-organization-context, srs-lab | Pin; corpus |

Done when every corpus is at 12 and each repository's own checks pass.

## Phase 1: before

In dependency order. Five tracks, which can run side by side because they touch different files.

**A. Measure**
- C-006 The forms register, with a ratchet check. Starting counts come from the inventories.
- C-023 The operations register, with the engine test that every operation is listed.
- C-012 The engine's tests run all four fixture sets.
- Rollout unit 1: the comparison in CI, recording today's output and reach.

**B. The compass**
- C-001 The two missing boundary clauses, cited from their mechanism records.
- C-009 The grid decision's in-place edit recorded as a correction.
- C-007 The rules ruled today: the three-level reading, three axes in two contexts, the placement
  test, the same-form check, the neighbour rule, the reversal rule. The cell-by-cell placements of
  part M are a first reading and stay out until tested.
- C-008 The container as a fractal: the table of what a container has for each cell, with the one
  reversal stated (a container is arrangement, and arrangement is edited).

**C. Errors in the spec**
- C-002 RFC-027 filters on a relation `status` the schema does not have.
- C-003 RFC-050 gains a note that it is accepted in substance and absorbed; its status changes at the flip.
- C-004 The integration allowlist drops the stale RFC-042 entry.
- C-005 The `contains` description (srs#1058).

**D. Errors in the engine**
- C-010 MCP says it supports revision 2 and up; load requires the current one.
- C-011 A repository newer than the build is not refused at load.
- C-013 Highest-version resolution for Fields, Vocabularies and Lifecycles (RFC-055, srs-rust#1660).
- C-014, C-024 A container head and a container entry carry unknown content.
- C-015 Integer, number and boolean values are dropped in rendering (srs-rust#1729).
- C-016 A protocol run accepts a stage that is not in the protocol (srs-rust#1712).
- C-017, C-018 Unverified; to be checked before any work.

**E. Data**
- C-021 Four duplicate relations in muDemocracy.
- C-022 Ten `supersedes` edges whose target is not in the `superseded` state. Each needs a look: a
  partial supersession should be `refines`.
- C-020 Four packages at different versions in two corpora.
- C-019 A look at srs-web's essay snapshot, which nests containers that live elsewhere.

## Phase 2: revision 13

The approved rollout, unchanged in shape: the comparison; four RFCs, proposed and frozen; staged
schemas; the engine prepared in six rows; consumers prepared; every corpus signed; the flip; clean-up.

What the wider scope adds to it, by RFC:

| RFC | Carries, beyond the approved design |
|---|---|
| 1. Common capabilities | The three filters. A declared strength for every reference, with a vocabulary for references between instances. Order by position. The reversal rule applied to containers. |
| 2. Container model | A container's names settled. `createdBy` on a container. Unknown content carried. What a slice and an archive carry of `home`. Container operations report everything they write. |
| 3. Section model | The eight old-name aliases removed. `relationType` written one way. The two bugs srs-rust#1732 and #1733 land as approved differences. |
| 4. Documents, navigation, browsing | What an export carries of a document. |

The standing travel rule (8948e43f) applies: each RFC states how what it introduces travels.

## Phase 3: revision 14

A second and last breaking boundary before the first outside user.

- One shape for "who" and one for "from where" (five forms each today).
- One spelling for "which generation" (eight).
- One spelling for a human-readable name (four).
- One diagnostic shape, with a code everywhere.
- One way to reach a lifecycle.
- **The spec version process:** what a spec version is, how it relates to the data revision, how a
  release is cut, and what a dependent user is promised.
- **Readiness for the flip:** the engine and the spec able to enter continuity when the event happens.

## Phase 4: after

- A construct for an act: a transition, a ratification, the attribution of a change.
- A recorded verification, so that testimony can be promoted.
- Whether `contains` stays a tree.
- Slice import, export import, MCP parity, package distribution.
- Blueprints and Protocols adopt the common capabilities.
- Conformance levels for implementations.

## Keeping it consistent: checks and retrospectives

The rules are now plain enough to check. This part says what is checked, how often, by whom, and what
is counted. It starts as soon as its pieces exist and does not wait for revision 13.

### What is counted

Each number has a target, so a check is a comparison and not a judgement.

| Measure | Today | Target |
|---|---|---|
| Forms per capability | 8 to 11 | 1 |
| Engine behaviours with no rule in the spec | 8 known | 0 |
| References with no declared strength | Every reference between instances | 0 |
| Reversals with no decision, test and consequence | 9 accidental, 3 unruled | 0 |
| Exceptions with no end (allowlist entries, aliases) | Most | 0 |
| Corpora off the current engine pin | 3 pins across 3 corpora | 0 |
| Cells of the grid with no check | To be counted at the next census | 0 |
| Detached containers and unfiled records, per corpus | From revision 13 | Falling |
| Clean-up items open, by phase | 24 / 39 / 16 / 35 | Falling |
| Days since the last grid census | 84 (2026-09-06) | Under 35 |

### With every change

Automated, in CI. A failure blocks the merge.

| Check | Catches | Exists? |
|---|---|---|
| The forms register ratchet | A new form for a capability that has one | Track A |
| The operations register | An engine operation that is not listed, or writes more than it declares | Track A |
| The reference-strength table | A reference with no strength | Exists for definitions; to extend |
| Every conformance fixture set | A rule the engine stops keeping | Two of four today |
| The comparison | A change in what a document renders | Rollout unit 1 |
| A cell named on every RFC, decision and engine decision record | Work that lands in no cell | Exists for RFCs and decisions |

And in review, for every RFC and every engine plan: the cell test, the layer test, the placement
test, the same-form check, the reversal rule, and the travel rule.

### Every week

| Review | Looks at | Reports |
|---|---|---|
| Architecture review, engine (exists) | The week's engine changes, with the twelve questions of the alignment lens (srs-rust#1737) | Findings, each with a cell and a disposition: error, register or ruling |
| Alignment review, spec (new) | The week's RFCs, decisions and spec records, with the same twelve questions | The same |
| Drift (new, small) | Pins across corpora; package versions across corpora; exceptions with no end; scripts outside the registry | A short table; a change from last week is a finding |
| The ledger | Is one unit in progress? Has any open row not moved in seven days? | A comment on the ledger |

### Every cycle, about monthly

The compass already defines this as a standing instrument: reach marking, sequence propagation and
axis-balance counts. It was last run on 2026-09-06.

1. **The census.** Re-run it. Compare each cell with the last run. A cell that stays thin is a gap to
   discuss, not a number to fill.
2. **The measures.** Record the table above. Each should have moved toward its target.
3. **The blurry edges.** Re-read the placements marked leaning or open. Move the ones that have
   become clear. A placement that keeps moving may be a hinge.
4. **The hinges.** For the three (the package boundary, the `superseded` obligation, `meta`): did
   anything change there this cycle, and was it made with care?
5. **The reversals.** Every one still has its decision, its test and its consequence. Any new
   difference between a nested level and its parent is ruled or corrected.
6. **Provisional answers.** Any question answered from the principles and not yet confirmed is put to
   the owner again, in one list.

### At every boundary

A retrospective after each revision flip, written within a week and filed in srs-programme.

- The plan against what happened: units, time, scope added, and who decided each addition.
- Every difference in output that was not on the approved list, and how it was settled.
- What was nearly lost, and what caught it.
- Which rule was hard to apply, and whether the rule or the tooling should change.
- The measures before and after.
- Changes to make to the compass, the lens and the registers.

The earlier rollouts had no such step, and their lessons were recovered three months later by reading
issue histories.

### At the trigger

When another user comes to depend on the spec: a readiness review against the version process, and a
decision record that says continuity has begun.

### Who runs what

Existing routines carry most of it: the weekly architecture review, the steward audit, the flow
keeper and the canary. Three things are new and need a brief each: the spec alignment review, the
drift table, and the monthly census run. Each is a routine that reports and does not fix.

## Questions, answered from the principles

The inventory raised fourteen. Each is answered here from a rule or a standing decision. All are
provisional until the owner confirms. None blocks the "before" phase.

| # | Question | Answer | From |
|---|---|---|---|
| 1 | srs-rust#1732 and #1733: fix on revision 12, or with revision 13? | With 13, as listed differences. | Renewal only at a declared boundary |
| 2 | Highest-version resolution now, or at 14? | Now. It is an accepted RFC not implemented. No corpus has two versions of a Field, Vocabulary or Lifecycle, so no output changes. | Errors are fixed |
| 3 | Does carry-unknown reach container entries? | Yes. | 2e0cd70a; the container as a fractal |
| 4 | Which of part M's five questions must 13 answer? | All five. Four are answered by the reversal check. The fifth, what travels, is required by a standing rule. | The reversal rule; 8948e43f |
| 5 | Does a container have a version? Who set a home? | No version; it is edited, the anchor excepted. `createdBy`, as on a record. The migration report says what it set. | The reversal rule; 16b20c56 |
| 6 | `Container.namespace` and `identityInstanceId`? | Both stay as they are. RFC 2 decides. | Not everything at once |
| 7 | RFC-050's Draft label? | A note now; the status at the flip. Marking it accepted now fails the integration check. | One ledger |
| 8 | Is part M adopted into the compass? | The rules, yes. The placements, after testing. | Blurry edges |
| 9 | Decisions superseded by edge only? | Reviewed one by one. A whole supersession gets the state; a partial one becomes `refines`. | Statement over side-effect; 4431046e |
| 10 | Same-version definition edits? | Allowed until the flip, refused after. A new version is how a Field changes its contract. | e5828aa8; increment over edit |
| 11 | The inline lifecycle form; the `dependencyRefs` rename? | One form, by reference, at 14. No rename: the two carry different content. | One way over many |
| 12 | What counts as another user, who declares it, where? | The owner declares it, as a decision record. The rest is part of the version process. | Needs the owner |
| 13 | Has the return trigger for transition history fired? | The evidence says yes. Design comes after. | Needs the owner to confirm |
| 14 | Which gaps and unused capabilities before release? | Breaking forms at 14. Gaps and unused capabilities after, unless a newcomer meets them. | The system before the part |

## The ledger

One parent issue in the srs repository. Sub-issues in order: phase 0; the five "before" tracks; the
rollout units of revision 13; revision 14; and a pointer to the "after" list. Items that already have
an issue are linked, not refiled. The clean-up inventory is attached to it.

## Unattended log, 2026-11-29

**Merged**
- srs#1059, clerk#309 (by the owner).
- srs-rust#1738, srs-vscode#171, srs-lab#44 (by the agent, under the owner's "merge when safe": green CI, no served copy, nothing deployed, no ruling pending).

**Open, waiting for the owner**

| What | Where | State |
|---|---|---|
| The compass refinement: two boundary clauses, eight rules as eight decision records, three review questions | srs#1070 | Green. A charter change. |
| The alignment-review lens for the weekly architecture review | srs-rust#1737 | Green. Then one line in the routine's brief. |
| Revision 12, held for one switch-over of the relay | srs-programme#675, srs-context#220, muDemocracy.org#522, srs-web#842, greenmans_creation#4, The-Organization-com/context#4, semanticops.com branch `chore/revision-12` | See srs#1061 for the steps. |

**Filed**
- The ledger srs#1060, with ten rows: #1061 to #1069 and srs-rust#1736.
- srs-rust#1739: the `repo-upgrade` migration fails part-way and leaves instances written twice.
- clerk#310: a test that depends on where node is installed.

**Found on the way**
- Build 705 renamed two fields in engine output with no alias. It broke the clerk, two muDemocracy checks and four srs-lab readers, one of them silently. Each now reads both spellings.
- The relay runs build 680. It reads a revision 12 repository with a warning that it may drop newer content. That is why the corpora are held.
- A decision record holds one position (srs#607). The eight rules are eight records.
- Two claims from the inventories did not reproduce: the grid decision was not edited against its own rule (the edits were migrations of form), and the label ladder has a spec rule (RFC-020 [N+36]).
- The name "placement test" was already taken in the compass. The new test is the axis test.

**Not started**
- The forms register and the operations register (track A).
- The spec and engine error fixes (tracks C and D).
- The four RFCs.
- The three new routine briefs.
