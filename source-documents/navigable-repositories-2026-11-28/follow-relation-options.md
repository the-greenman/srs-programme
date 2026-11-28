# How a section follows a relation: options investigated

Research, 2026-11-28, for exercise `810f45b4` ("How does a section follow a relation to the part a member uses?").
Example: the LTH prototype repository (local), extended with a layered example in the same shape as the training
course. A meeting holds agenda items in order. Each item carries its own minutes, audience and outcome (the
placement) and is `about` a part (a work package or a page). Work package W-001 anchors its own container of tasks
and is discussed in two meetings with different minutes and outcomes. This is example content only, not LTH's record.

## What a solution must do

| # | Criterion | Why |
|---|---|---|
| 1 | Placements in the parent's arranged order | a running order belongs to the session or meeting |
| 2 | The placement's own values beside the part | the same module at 10 minutes here, 15 there |
| 3 | The same part in several places, even twice in one parent | reuse without copying |
| 4 | The part's own container beneath it | a module's components, a work package's tasks |
| 5 | Bounded depth, no cycles | parts that use parts |
| 6 | Paths and inverse edges | evidence drill-down: derived-from claim, then incoming evidences |
| 7 | Meaning stays in relations; the tree makes no false claim | RFC-034 [R4], RFC-042 [R13] |
| 8 | One way over many | the removal ruling's Conformance cell (rfc-decision-4f1e12e5) |
| 9 | No content ids in a package | RFC-050 |
| 10 | Per-type views and filters on parts | participant and trainer guides |
| 11 | Simple for an agent to author | the standard is for first-time users and third parties |
| 12 | Every reader gets it from one render path | srs-web, exports and agents alike |

## The facts that constrain the choice

- **The return trigger is met.** `relation-query` was removed on 2026-08-22 because no section used it. The trigger for
  bringing it back is "a composition need neither live variant expresses", and parts by reference is one. The ruling
  also says a return "re-enters as an evidence-shaped design": the old design is not revived as it was.
- **The old design doesn't fit anyway.** `relation-query` listed the neighbours of one literal instance
  (`fromInstanceId`). It didn't run per member, didn't nest, and named content in a package, which RFC-050 now forbids.
- **RFC-042 [R13]** lets a Composition present a parent-child shape that differs from `contains` "through declared
  child containers alone". Rendering a part under the item that uses it is such a shape, so any option that does this
  without a declared child container needs [R13] amended, in the same RFC.
- **RFC-050 Alt B** rejected using `anchorInstanceId` as a nesting edge. An option may still use [R19] to find a part's
  container once a declared relation has reached the part.
- **RFC-032 [R5]**: a reference-mode field value is "a value, not a Relation".
- **The renderer already follows one relation.** In structured mode (`titleFieldId` set) it recurses through a
  record's `contains` children, hard-coded and unbounded.
- **`relationsPresentation` (RFC-027)** already names relation types and directions per member, validates them
  against installed definitions, and applies to every section source. Today it renders only a row of labels.
- **A bug found on the way:** the renderer drops integer, number and boolean values (`value_to_text_owned`), so
  placement values such as minutes never render.

## The options

### A. An option on the container-subset section

`"follow": {"relationType": "...", "direction": "forward", "target": "record" | "container", "depth": 1}` on an
arranged `container-subset` section.

Meets 1 to 5, and 10 to 12; 6 with a path form. It needs the [R13] amendment. It adds a second relation vocabulary
beside `relationsPresentation`, which names the same things (relation type and direction), so it fails 8 unless the
two are merged.

### B. A `relation-query` section source, revived per member

A third source variant that, for each member of a container, lists its relation targets. It is a source, so it
selects instead of nesting. To nest it would have to become a child section per member, which no section model has.
It fails 1, 2 and 4 without new nesting machinery, fails 8 (a third way), and its old form fails 9. **Rejected.**

### C. Declared child containers per placement

Each placement anchors its own container holding the part, declared through `childContainerIds`. It fits [R13] as
written, but `childContainerIds` is an unordered, deduplicated set (RFC-034 [R3]). It can't hold the same part twice,
and it moves the placement's meaning out of relations into arrangement. In practice it means one container per agenda
item. It fails 3, 7 and 11. **Rejected** (srs-context 8ec35fce, points 1 and 2).

### D. A reference field and a View that expands it

The agenda item gets a field `about` (datatype `ref`, mode `reference`, rangeType page), and a View renders the
referenced record in place. It meets 1 to 4 and needs no [R13] change, because a field is not a parent-child shape.
But a reference value is not a Relation (RFC-032 [R5]): neighbours, the context read, evidence and the graph don't see
it, and a package that models `uses` as a relation (muDemocracy does) would have to model it twice. It fails 6, 7 and
8. Keep it for the meta-model's own references.

### E. `relationsPresentation` entries that expand in place

`{"relationType": "org.lth.vault/about", "directions": "forward", "expand": {"viewId": "...", "container": true, "depth": 1}}`.
The existing per-member relation declaration gains a rendering choice: show the targets in place, instead of a row of
labels.

It meets 1 to 6 and 10 to 12. Inverse and `both` already exist, so evidence drill-down comes from two entries. It
meets 8: it extends a mechanism every section source already has, with no new source variant and no second relation
vocabulary. It meets 9: no content id. It needs the [R13] amendment, and its RFC must answer RFC-050 Alt B: the edge is
the declared relation; [R19] only finds the part's container.

### F. Strata declared on the Blueprint (the protocol thread)

Exercise `e936c7bf`: a document type declares its layers, and the engine answers "what this rests on, by stratum". It
answers *which path to drill*, not *how a page shows it*. A drill-down composition built on strata still needs E (or
A) to render the path. It complements E rather than replacing it: strata can supply the default `expand` entries for a
document type.

### G. Use `contains` as the "uses" edge (today's workaround)

Tested on a copy of the prototype. It renders well on today's engine: each item in order with its own outcome and
audience, the part beneath, the part's tasks beneath that, and W-001 reused in both meetings. The validator raises
nothing about two `contains` parents. But `contains` drives the structural tree, so W-001 then appears under an agenda
item (3 places in the tree instead of 2), and the tree claims the item is *made of* the work package. The part's
container has to be duplicated as `contains` edges, depth is unbounded, and only `contains` can be followed. It fails
5, 6 and 7. **A workaround for prototypes, never the standard.**

## Spike

Option E was built on a throwaway srs-rust branch (`spike/relation-expand`, local worktree, not pushed): **324 lines in
3 files, about 175 of them code and 100 tests.** It renders both meetings with each item's own fields, then the part in
place, then the part's tasks. `directions: both` gives the inverse drill-down: W-001 shows the agenda items that
discuss it, and the cycle guard stops their edges back to W-001. Tests: 2 new, the full srs-repository suite passes
(1945).

What it taught:
- **Only about 50 lines depend on where the option is declared.** The core (targets, then render in place, then the
  part's container) takes a list of targets plus `{viewId, container, depth}`. So A and E are one mechanism with two
  possible homes. E gets direction, inverse and both, relation-type resolution and validation for free from RFC-027.
- **Placement of nested blocks needs a rule.** Expanded targets, the part's own container members and the structured
  `contains` children can land at the same heading level and can't be told apart.
- **Order of targets.** RFC-027 rows sort by label. That is fine for one part per placement, but wrong for several
  parts, and inverse sources with the same title ("Fire escape" twice) need context.
- **Depth and cycles need render state.** The spike added a path stack to the render context.
- **Targets ignore `typeFilter`, `exclude` and field filters.** A participant guide needs filters to apply to parts too.
- **The part's container is found by scanning.** A real version needs an anchor index ([R19]).
- **JSON projection was skipped.** The real change must keep the projected JSON and the markdown in step.
- **Schema:** `RelationPresentationEntry` is closed (`additionalProperties: false`, `deny_unknown_fields`), so `expand`
  is a spec change, not a local extension.

## Recommendation

**E: `relationsPresentation` entries gain `expand`**, in one RFC that also:

1. amends RFC-042 [R13], so that a Composition may present a parent-child shape through a relation the section
   declares, as well as through declared child containers; the shape stays a presentation, not a claim;
2. answers RFC-050 Alt B: the nesting edge is the declared relation, and [R19] only finds the reached part's container;
3. records the return of `relation-query`'s capability under rfc-decision-4f1e12e5, as an evidence-shaped design
   inside an existing mechanism, not a third source variant;
4. sets the rules the spike found missing: where expanded blocks sit relative to the member's own rows and its
   `contains` children; the order of targets (arranged, where the target is a member of a known container, else by
   label); how `viewId` interacts with `typeDispatch`; that section filters (`typeFilter`, `fieldFilters`) bind
   expanded targets and their containers; depth and cycle behaviour with a diagnostic; JSON projection parity.

Why E over A: one relation vocabulary instead of two (one way over many), direction and inverse already defined and
validated, and it works under every section source, discovery-query included. A remains the fallback if the RFC review
prefers the declaration on the source. The code is the same either way.

Not chosen: B (a third source that doesn't nest), C (can't place a part twice, and moves meaning into arrangement), D
(a value the graph can't see), G (a false claim in the structural tree). G stays acceptable only in local prototypes.

F (strata) is complementary. Once a Blueprint declares its strata, it can supply a document type's default `expand`
entries, so a drill-down composition is derived rather than hand-written. The shared RFC with the protocol holon's
Unit D should say so.

Separately: file the bug that drops integer, number and boolean values from rendered compositions. Placement values
depend on it.
