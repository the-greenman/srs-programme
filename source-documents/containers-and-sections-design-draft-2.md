# Containers and sections: one model

Design document, draft 2, 2026-11-29. For the owner to approve as a whole. Nothing here is in force.
No RFC is opened until this document and its rollout (part J) are approved.

## Why now

SRS is being shown to other people. They expect to open a repository, browse it, and understand it,
before they will trust the system. Today that fails: the container and section features were added one
at a time, and together they hide behaviour and contradict each other. This work is part of being ready
for third parties. It comes before the work on exports and protocols.

**The test for the whole design:** a person who has never seen SRS opens any valid repository and can
browse and understand it with no setup.

## Summary

- **One edge between containers.** A container is the *inside* of its anchor record. The record's
  *home entry* in a parent places that inside there. `childContainerIds` and `containerType` go.
- **Home.** An outline entry is a home entry or a listing. A record has at most one home. The home
  tree gives every record a path.
- **A section states four things:** select, order, nest, present. Each follows one of the charter's
  four element principles.
- **Three ways to put something under a record,** each for a different goal: the outline's own depth,
  the record's inside, a followed relation. `contains` is one relation among others.
- **Navigation is one Composition** applied to the root container. A standard browse Composition ships
  in the core package, so every repository can be browsed.
- **It lands once:** revision 13, one migration, proven by a permanent comparison against today's
  output. Differences are allowed only from a closed list.

## Decisions for the owner

Settled in this session (2026-11-29) and built in: RFC-057 is withdrawn; no hidden behaviour; a coherent
model with reviewed differences in place of byte-identical output; the anchor and a declared home entry
as the one nesting edge; an early browse view; one revision and one migration.

Still to decide, each with a recommendation:

| # | Decision | Recommendation | Part |
|---|---|---|---|
| D1 | A successor to charter decision rfc-decision-0750c62f. It says nesting is declared through `childContainerIds`, navigation and depth follow the part-of tree, and "no new construct". | Approve the successor: nesting is declared on the parent's home entry; navigation and depth are declared by a Composition; one construct is added (the home mark) and two are removed. | B, E, H |
| D2 | Remove `containerType`. | Remove. | B5 |
| D3 | At most one container per anchor, and a nested container must have an anchor. | Yes. Two hand fixes in muDemocracy. | B2 |
| D4 | The path name sits on the home entry, not on the record. | Yes. It keeps path data off the meaning plane (layer rule 4). | B3 |
| D5 | The repository lists its documents in the manifest: pairs of Composition and container. | Yes. It replaces container ids written into Compositions. | B6 |
| D6 | Parameters that decide the shape of the output have no default. | Yes. | C |
| D7 | Drop the "View fits a record" test. | Drop it. | D |
| D8 | RFC-050 (accepted by you on 2026-10-24, never built) is absorbed here. | Yes. | C1, H |
| D9 | The closed list of output differences. | Approve G4 as the starting list. Adding a line is your decision. | G4 |
| D10 | The RFCs stay "proposed" until the flip. | Yes. The pipeline has no "accepted but not in force". | I |
| D11 | The rollout units and rules. | Approve part J. | J |

## Principles

The four parts of a section follow the charter's four elements (decision compass). Each part is tested
against its element's principle.

| Part | Element | Principle | Test |
|---|---|---|---|
| select | Fire | Change preserves what it replaces. | A filter removes records from view and never from the data. What it removes is reported. |
| order | Earth | Structure is declared, never inferred. | The order is named: the outline, a field, or the sequence rule. |
| nest | Water | Connection is explicit and carried, never implied or dropped. | Every record under another is there because a nest source names the connection. |
| present | Air | Meaning is stated once and validated against its statement. | Every View and heading is named once. A name that does not resolve is an error. |

Three rules apply to all four:

1. No parameter switches on something it does not name.
2. A parameter that decides the shape of the output has no default.
3. Text and JSON are two prints of one tree.

---

## A. What the model must cover

| # | Need | Example |
|---|---|---|
| A0 | Browse with no setup | A newcomer opens a repository and finds their way |
| A1 | Flat list | All decisions in a log |
| A2 | Ordered outline | A document with sections and sub-sections in the author's order |
| A3 | Drill-down tree | Folders of folders; open one to see its own page |
| A4 | A part reused under several parents | One module taught in three courses |
| A5 | Index of children as cards | A folder's page: each child by title and summary |
| A6 | Mixed-type page | People, pages and areas in one list, each with its own card |
| A7 | Query-driven list | Every open finding in the repository, by date |
| A8 | One document from several containers | The spec: nine Parts in one document |
| A9 | Layered content | A meeting, its agenda items, each item's tasks |
| A10 | Navigation | A site menu that matches the tree |
| A11 | Export to a file tree | One file per record, one folder per container |

---

## B. Data model

### B1. A container is a declared outline

| Property | Meaning |
|---|---|
| `containerId`, `name`, `title`, `description`, `tags` | As today. |
| `entries` | Ordered outline of record entries, each with its parent entry. |
| `anchorInstanceId` | Optional. The record this container is the inside of. |
| `identityInstanceId` | Optional. As today (see open question 1). |

An entry:

| Property | Meaning |
|---|---|
| `instanceId` | The record. |
| parent, order | Its place in the outline, as today. |
| `home` | `true` when the record lives here. Absent means a listing. |
| `name` | The path name of a home entry. Unique among the home entries of one container. |

Membership is the set of record ids in `entries`. Relations never add members (RFC-034 [R4], kept).
Order and depth are layout and make no claim about the records (RFC-043 [R5], kept).

Storage keeps RFC-051's shape. The entry file gains two optional properties, `home` and `name`.

### B2. Inside (D3)

> The **inside** of record X is the container whose `anchorInstanceId` is X.

- A record has at most one inside. Two containers with one anchor are a validation error. (One case
  today, in muDemocracy.)
- The anchor is a top-level entry of its own container. This holds in every corpus measured.
- When X's inside is shown under X, X's own entry in that container is left out, and entries under it
  move up one level. This is part of the definition, because X is already shown. When the container is
  rendered in its own right, X is an ordinary entry.

The anchor now has this one job. It no longer picks a View (B5) and it no longer places anything.

### B3. Home (D4)

- A **home entry** says "this record lives here". A **listing** says "this record also appears here".
- A record has at most one home entry in the repository. A second is a validation error.
- A record's inside goes where the record lives. If X anchors container C, and X's home entry is in
  container P, then C is nested in P at that entry. A container can be nested only through its
  anchor, so a nested container must have one.
- A record's **path** is the chain of home names from the root, ending in its own home entry's `name`.
- A record with no home entry is valid. It has no path, and anything that needs a path says so.

Why this edge and not another:

- **`childContainerIds` (RFC-034) was right in principle and wrong in form.** It was added so that
  nesting is a decision the parent declares. Without it, anchoring a new container on a record that a
  loose collection merely lists would silently enlarge that collection. But it is an unordered set,
  apart from the outline, so rendering placed children by their anchors anyway and navigation never
  read it. Authors mostly did not write it: 15 declared against 155 anchor-only links in
  srs-programme, 19 against 86 in muDemocracy.
- **The anchor alone is the wrong edge.** 30 containers are anchored on a record that several other
  containers list. A decision listed in a topic thread was not meant to pull its whole inside into
  the thread.
- **The home entry is declared by the parent, has a position, and is one place.** It keeps RFC-034's
  principle and fixes its form.

### B4. Scope

`scope(C)`, used by exports and by `select.scope: tree`, is C's own entries plus `scope` of the inside
of every home entry in C. It follows home entries only. A listing never enlarges a boundary. This
replaces `effective(C)`. A cycle is a validation error.

### B5. `containerType` is removed (D2)

It is a free string. It changes behaviour only as a fallback for picking a View and for the document
title. Two of its three values in the spec's own data disagree with their anchor, and 12 unchecked
values appear across the corpora. Its two uses become explicit in the Composition (C5, C6).

### B6. Documents (D5)

A Composition names no container (RFC-050, kept). The pairing is content, so it sits with the content:

```json
"documents": [ { "name": "spec", "compositionId": "…", "containerId": "…" } ]
```

`manifest.documents` lists the repository's documents. Rendering a document renders that Composition
on that container. A caller may still pass any Composition and any container. A Composition whose
sections need a container, given none, is an error.

This is also what a newcomer sees first: the list of documents, and the tree.

*Layer note.* The manifest is repository configuration, above both layers, so it may name both. The
container does not name a Composition; draft 1 did, and that crossed layer rule 5.

### B7. Root

`manifest.rootContainerId` names the top of the home tree. The rules for a root are checked when it is
set, which RFC-052 [R8] does not do today. Its order means navigation only because the navigation
Composition says so (part E).

### B8. Meaning stays in relations

`contains` and `precedes` are claims about records and stay the only carriers of meaning (RFC-042 [R13],
restated once). No container is required to copy them. The spec corpus's script that keeps Part
membership equal to the `contains` subtree is a convention of that repository.

### B9. Loading reports, it does not reshape

Loading never writes. An orphan entry or a loop is a validation error with a repair command. An
operation writes only the entries its caller named.

---

## C. Section model

```json
{
  "sectionId": "agenda",
  "title": "Agenda",
  "select":  { "scope": "entries", "where": { "types": ["org.lth.vault/agenda-item"] } },
  "order":   { "by": "outline" },
  "nest":    [ { "source": "outline" } ],
  "present": { "view": { "default": "baseline" },
               "heading": { "field": "<title field id>", "else": "identity" } }
}
```

### C1. select (Fire)

| Parameter | Values | Default | Meaning |
|---|---|---|---|
| `scope` | `entries`, `tree`, `repository` | none, required | `entries`: the rendered container's own entries. `tree`: `scope(C)` (B4). `repository`: every record. |
| `where` | a query | match all | Types, tags, lifecycle states, field filters. One vocabulary for every scope. |

- `select` gives the **starting records**: the top level of the section.
- With scope `entries` and nest `outline`, the starting records are the top-level entries, and deeper
  entries appear under them. With any other nest list, every entry is a starting record.
- `container-subset` and `discovery-query` become one thing: a scope and a filter.
- Every record a filter removes from an outline is counted in a diagnostic.

### C2. order (Earth)

| Parameter | Values | Default | Meaning |
|---|---|---|---|
| `by` | `outline`, `field`, `sequence` | none, required | `outline`: entry order. `field`: by `fieldId`, compared as text, empty values first, ties by entry order. `sequence`: `precedes`, then creation time ([N+12]). |
| `fieldId` | a field | required with `field` | |
| `direction` | `asc`, `desc` | `asc` | Reverses each sibling list. |

`order` applies to the starting records. Each nest source that adds records has its own `order`.
`outline` is allowed only where the records are entries of one outline (C6).

### C3. nest (Water)

`nest` is an **ordered list**, required, and may be empty. Under each record the sources render in the
order written, after the record's own fields and links. Each step down adds one level.

Three sources, each for a goal the others cannot serve:

| Source | The connection it carries | Goal |
|---|---|---|
| `outline` | The author placed this entry under that one, in this container. | Layout: a document's own shape. |
| `inside` | This record has a container of its own. | Drill-down: open a thing to see its parts. |
| `follow` | A relation says these records are connected. | Meaning: show what is related, in place. |

**`outline`**

| Parameter | Values | Meaning |
|---|---|---|
| `where` | a query | Filters the nested entries. |
| `removed` | `promote`, `drop` | What happens to the entries under a filtered-out entry. Required when `where` is set. |

**`inside`**

| Parameter | Values | Meaning |
|---|---|---|
| `of` | `home`, `any` | Open the inside only where the record lives, or wherever it is shown. Required. |
| `as` | `inline`, `link` | Show the inside's entries here, or one link row to it. Required. |
| `depth` | a number, `"all"` | How many levels of inside to open, counting nested insides. Required with `inline`. |
| `where`, `order` | as C1, C2 | Filter and order the inside's entries. `order` is required. |
| `nest` | a nest list | What appears under each entry of the inside. Required; may be `[]`. |

**`follow`**

| Parameter | Values | Meaning |
|---|---|---|
| `relation`, `direction` | a relation type; `forward` or `inverse` | Both required. Both directions need two entries. |
| `depth` | a number, `"all"` | How many hops of this same relation to follow. Required. |
| `label` | text, or `"none"` | The group's lead line. Required. |
| `where`, `order` | as C1, C2 | Filter and order the targets. `order` is required. `removed` applies as for `outline`. |
| `view` | a View id | Overrides the section's View for the targets. |
| `nest` | a nest list | What appears under each target, apart from further hops. Required; may be `[]`. |

Rules for all sources:

- **Nothing is inherited.** A target or an inside entry gets the section's `present`, and only the
  nest list written in its own `nest`.
- **Reached twice under one record:** a record that two sources would place under the same record is
  rendered once, by the first source in the list. A diagnostic names the second.
- **Reached at the top and below:** `alsoSelected`, required on `inside` and `follow`, says what
  happens to a starting record that a source also places under another starting record. `nest-only`:
  it renders only under that record. `both`: it renders in both places. With `nest-only` and two
  candidate parents, the first in section order wins.
- **Already on the open path:** a record, or a container, that is already open above is not rendered
  again. A link row takes its place, with the reason `open-path`.
- **Past the depth:** nothing is rendered. An author who wants links there declares them in
  `present.links`.
- **Levels:** a section title is at level 2 plus the Composition's `headingBase`. Starting records are
  one level below, and each nest step adds one. A group's lead line is not a step. Both prints carry
  the true level. Text cannot print a heading deeper than 6, so it prints 6 and a diagnostic says so.

`contains` has no special status. A document that follows the part-of tree says so:

```json
{ "source": "follow", "relation": "contains", "direction": "forward", "depth": "all",
  "label": "none", "order": { "by": "sequence" }, "alsoSelected": "nest-only", "nest": [] }
```

### C4. Where each filter reaches

| Written in | Applies to | Never applies to |
|---|---|---|
| `select.where` | Starting records | Anything a nest source adds |
| a nest source's `where` | What that source adds | Starting records, other sources |
| render option `exclude` | Every position in the section | Nothing is exempt |

A record removed by `exclude` promotes the entries under it, and each removal is listed in the
diagnostics.

### C5. present (Air)

| Parameter | Values | Meaning |
|---|---|---|
| `view.default` | a View id, or `baseline` | The View for a record with no entry in `byType`. Required. |
| `view.byType` | map of Type to View id or `baseline` | Per-type View. |
| `heading.field` | a field id | The heading field. Optional. |
| `heading.else` | `identity`, `none` | What a record gets when its Type does not carry `field`, or `field` is not set. Required. |
| `heading.inBody` | boolean, default `false` | Whether the heading field is also printed as a field row. |
| `heading.hideWhenSameAsSectionTitle` | boolean, default `true` | Today's [N+38]. |
| `links` | list of `{relation, direction, label}` | Label rows for related records, ordered by label and then by instance id. |
| `empty.section` | `hide`, `placeholder`, `error` | What an empty section does. Required. |
| `empty.fields` | `omit`, `placeholder` | What an empty field does. Default `omit`. |
| `compositeRenderers` | as RFC-036 | Unchanged. |

- `titleFieldId` is replaced by `heading`. It means the heading and nothing else.
- A record whose heading field is carried but empty gets no heading.
- `empty.fields` is the one place that says what an empty field does. `View.exportConfig.omitEmptyFields`
  is removed.

### C6. The Composition

| Parameter | Meaning |
|---|---|
| `title` | `container` (the rendered container's title), `none`, or literal text. Required. Replaces today's five-step fallback. |
| `preamble` | As today. |
| `headingBase` | Today's `depthOffset`. |
| `appliesTo` | Today's `rootTypeRefs`: the anchor Types this Composition is written for. Used to offer Compositions for a container, never to choose one silently. |
| `sections` | In list order. The separate `order` number is removed. |

Removed: `containerType`, `navigationLinks` (no corpus uses it and the renderer never read it).

### C7. Combinations that are not allowed

| Combination | Why | Result |
|---|---|---|
| `scope: repository` or `tree` with `order.by: outline` | No single outline | Validation error |
| `scope: repository` or `tree` with nest `outline` | Same | Validation error |
| `order.by: outline` on a `follow` | Targets are not entries of one outline | Validation error |
| `inside` with `of: home` under a `follow` target | A target is reached by relation, not by an entry | Validation error; use `of: any` |
| `scope: entries` or `tree` with no rendered container | Nothing to select from | Render error |

Every other combination is defined. `order.by: field` with nest `outline` sorts the siblings under each
parent. `scope: tree` with an empty nest gives one flat list of the whole home tree.

### C8. The cases written out

| Case | `scope` | `order.by` | `nest` |
|---|---|---|---|
| A0 Browse | `entries` | `outline` | `[outline, inside of home as link]` |
| A1 Flat list | `entries` | `field` | `[]` |
| A2 Ordered outline | `entries` | `outline` | `[outline]` |
| A3 Drill-down | `entries` | `outline` | `[outline, inside of home as link]`; each link opens that container as its own page |
| A4 Reused part | `entries` | `outline` | `[outline, follow uses forward depth 1, nest [inside of any as inline depth 1]]` |
| A5 Card index | `entries` | `outline` | `[]`, with `view.byType` giving each Type its card |
| A6 Mixed-type page | `entries` | `outline` | `[]`, with `view.byType` |
| A7 Query list | `repository` | `field` | `[]` |
| A8 Several containers | `entries` | `outline` | `[inside of home as inline depth 1, nest [outline]]`, rendered on the root; each Part's anchor is its heading |
| A9 Layered content | `entries` | `outline` | `[outline, follow about forward depth 1, nest [inside of any as inline depth 1]]` |
| A10 Navigation | `entries` | `outline` | `[outline, inside of home as inline depth all]`, printed as links (part E) |
| A11 Export | not a section | | The path comes from home (B3). Each file is one record by its Type's View. |

A3 and A5 are the same page seen two ways: a folder lists its entries, and those with an inside can be
opened. A4 and A9 are the same shape with different relations.

---

## D. Views (D7)

Today:
- A View that does not exist renders the baseline with no diagnostic. Validation checks `renderViewId`
  and not `typeDispatch`.
- The engine tests whether a View "fits" a record and falls back to the baseline if not. The spec does
  not define the test. The engine treats `compatibleTypes` as a gate, and `view.json` calls it
  informational. RFC-008 [DV-Dx3] says a mismatched View should render what it can.

New rules:
1. Every View id a Composition names must resolve. Otherwise it is a validation error.
2. There is no fit test. A View renders the rows the record's Type has. A diagnostic names each
   skipped row once per View and Type.
3. `compatibleTypes` is removed from the View. An author who wants a View for some Types only says so
   in `byType`.

*Migration.* A View used as `renderViewId` with `compatibleTypes: [T1, T2]` becomes
`byType: {T1: V, T2: V}` with `default: baseline`. This matches today for those sections.

---

## E. Navigation

Today:
- Top level: the root container's entries.
- Below: the union of `contains` targets and the members of every container anchored on the node,
  ordered by `precedes` and then creation time. The container half is in no RFC. It ignores the
  containers' own order and depth, and whether the parent declared anything.
- Which Composition opens an item: not in the payload.

New rule: **navigation is one Composition applied to the root container, printed as links.**
`manifest.navigationCompositionId` names it. It uses `select`, `order` and `nest` like any other. It
adds one parameter, `open`, a map from anchor Type to the Composition that opens such an item, with a
required `default`.

**The standard browse Composition.** The core package ships two Compositions:

- `browse`: A0 in C8. One container as a page: its entries in outline order, each with its heading and
  baseline fields, and a link into every entry that has an inside.
- `navigation`: A10 in C8, with `open.default` set to `browse`.

A repository whose manifest names these can be browsed from the root to every record that has a home.
It asks for them by name, so nothing is defaulted.

A site that wants navigation to follow the part-of tree adds the `contains` follow of C3 to its own
navigation Composition.

---

## F. One output tree

A render produces one tree. Text prints it depth-first. JSON serialises it. A node has the same level
in both.

| Node | Carries |
|---|---|
| `section` | id, title, children |
| `record` | instance id, Type, heading, field rows, link rows, children |
| `group` | the lead line of a `follow`: relation, direction, label, children |
| `link` | a reference without content: target, label, reason (`inside`, `open-path`, `declared`) |

A Tier 0 note is a `record` node with a body and no fields, in both prints. Today notes are missing
from JSON. Diagnostics name nodes by their position in the tree.

This replaces `ProjectedRecord.relations` and the flat section lists. Every JSON consumer changes
(part J, unit 6).

---

## G. Migration

One migration, `12 → 13`, one entry in the engine's registry. It reads the raw tree, as migrations do
today. New ids are derived from old ids, never from the clock, so two checkouts migrated apart agree.

### G1. Containers

| Today | Becomes |
|---|---|
| `containerType` | Removed. |
| A `childContainerIds` edge | The child's anchor entry in the parent is marked home. If the anchor is not in the parent, the entry is added at the end. |
| An anchor-only link with one candidate parent (about 290) | Marked home in that parent. |
| A container with several candidate parents (30) | **Listed for a decision.** No entry is marked. |
| A record in exactly one container, anchoring nothing | Marked home there. |
| A record in several containers | No home. Valid; someone may choose later. |
| A home entry's `name` | From the container's `name` for an anchor; else from the record's identity value, made unique. |
| A declared child with no anchor (1, muDemocracy) | **Hand fix before the flip.** |
| Two containers on one anchor (1, muDemocracy) | **Hand fix before the flip.** |

### G2. Sections

| Today | Becomes |
|---|---|
| `container-subset` | `scope: entries` |
| `typeFilter` | `select.where.types`, and the same `where` with `removed: promote` on the migrated nest sources |
| discovery-query, `repository` | `scope: repository` |
| discovery-query, with containers | `scope: entries`, with the container moved to a document (G3) |
| discovery-query, no scope and no container (24 sections) | `scope: repository` (difference 2 in G4) |
| `ordering.source: arranged` | `order.by: outline`, nest `[outline]` |
| `ordering` absent, or `rule` | `order.by: sequence` |
| `ordering.fieldId` | `order.by: field` |
| `titleFieldId`, in a section whose records have `contains` children (about 45) | `heading`, plus the `contains` follow of C3. `alsoSelected` is `nest-only` for container sections and `both` for discovery sections, as today. |
| `titleFieldId`, elsewhere (about 280) | `heading` only. No follow is written, because there is nothing to follow. |
| no `titleFieldId` | `heading.else: identity`, `inBody: true`, as today |
| `renderViewId`, `typeDispatch` | `view.default`, `view.byType` (part D) |
| `relationsPresentation.include` | `present.links`; `directions: both` becomes two entries |
| `emptyBehavior` | `empty.fields`, the meaning the engine honours |
| `required` | `empty.section: placeholder` |
| section `order` | List order |

### G3. Container ids written into Compositions

164 sections name a container. Each Composition falls into one of three cases.

| Case | Rule |
|---|---|
| Every literal section names the same container | The ids are dropped. A document (B6) pairs the Composition with that container. Mechanical. |
| The sections name different containers, all nested under one parent | The sections become one or more sections on the parent that select the anchors and open their insides (A8). Section titles come from the anchors' headings (difference 6 in G4). **Reviewed per Composition.** |
| Anything else | One Composition per container, each with a document. **Reviewed per Composition.** |

Compositions in released packages are not migrated in place (J2).

### G4. The closed list of differences

The comparison (J3) passes for a corpus when every difference belongs to a line here.

| # | Difference | Why |
|---|---|---|
| 1 | A missing View is a validation error, not a silent baseline. | Principle Air. |
| 2 | A discovery section with no scope renders the repository, even when a container is passed. | Today's narrowing depended on the caller. |
| 3 | A discovery section with explicit scope and no container is an error. | Today it renders the whole repository (srs-rust#1732). |
| 4 | Below the first level, `contains` children take the declared order, not always the default rule. | One order per source. |
| 5 | A `contains` child removed by a type filter promotes its children at every level, by the stated rule. | Same rule everywhere. |
| 6 | A document built from several containers takes its part headings from the anchors, at the levels C3 gives. | G3. |
| 7 | A heading field that is carried but empty gives no heading; an ineligible field falls to `heading.else`. | One heading rule. |
| 8 | A View that today "does not fit" renders the rows it can, not the baseline. | Part D. |
| 9 | Navigation shows a container's entries in the container's own order and depth, only where the parent declared a home, and no longer merges them with `contains` children. | Part E. |
| 10 | Tier 0 notes appear in JSON. | One tree. |
| 11 | The JSON shape changes to the tree of part F. | One tree. It is compared through a mapping (J3). |
| 12 | Scope for exports follows home entries. The spec root's scope gains its nine Parts. | B4. |
| 13 | Orphan entries and loops are validation errors, not repaired on load. | B9. |
| 14 | The document title comes from `title`, not from a five-step fallback. | C6. |

Any other difference means the design gains a parameter or this list gains a line. The owner decides.

---

## H. What happens to existing rules

| Source | Fate |
|---|---|
| **rfc-decision-0750c62f** (what a Container is; charter) | **Successor needed (D1).** Kept: a declared selection, no meaning of its own. Changed: the carrier of nesting; who decides navigation and depth; one construct added. |
| rfc-decision-0118e938 (layer rule 4) | Stands. D4 and B6 are written to respect it. |
| rfc-decision-8aed3412 (nesting carried by containers) | Superseded: nesting is declared in `nest`. |
| rfc-decision-cd27c096 (navigation below follows `contains`) | Superseded by part E. |
| rfc-decision-4f1e12e5 (relation-query removed) | Stands. `follow` is a nest source and does not select. |
| RFC-008 | Restated in C1, C5 and D. [DV-Dx3] becomes the rule. |
| RFC-009 anchor; I-64 | Anchor restated in B2. I-64 retired. |
| RFC-013, RFC-052 root | Kept. Checked when set. |
| RFC-020 [N+1], [N+37], [N+38] | Replaced by `heading`. |
| RFC-027 | Replaced by `present.links` and `follow`. |
| RFC-034 | [R1], [R4] kept. `childContainerIds` and `effective` replaced by B3 and B4. |
| RFC-042 [R13] | Restated once in B8. [R12], [R20]–[R25] replaced by C and E. |
| RFC-043 [R1]–[R7], [R13] | Kept. [R8]–[R12], [R19] replaced by C2, C3, B2 and E. |
| RFC-050 | Absorbed (D8): Compositions name no container. Its `children` scope becomes `inside`. Marked superseded. |
| RFC-051 | Kept. The entry file gains `home` and `name`. |
| RFC-054 (Draft, Composition title) | Folded into C6. |
| RFC-056 | Kept, as part of `where`. |
| RFC-057 | Withdrawn 2026-11-29. Its cycle and depth rules carry into C3. |
| The 66 "prior text, in force until revision 8" passages | Removed in the clean-up unit. No corpus is below 11. |

---

## I. The RFCs (D10)

Three, each sized for one review:

1. **Container model.** Part B, G1.
2. **Section model.** Parts C, D, F, G2–G4.
3. **Navigation and documents.** B6, part E, the core `browse` and `navigation` Compositions.

They are reviewed to zero blocking findings and frozen, and their status stays **proposed**. The
project's check fails any accepted RFC that is not yet folded into the spec, and the only escape is the
allowlist. So acceptance happens in the flip, with the fold, in one change. One recorded owner ruling
says the three are approved in substance and wait for the flip.

---

## J. Rollout

### J1. What went wrong before, and what this rollout does about it

| Past failure (evidence) | This rollout |
|---|---|
| Acceptance closed the tracker and work stopped (RFC-048, RFC-050; decision 05c3ddcb on 051 and 052) | The RFCs are not accepted until the flip. The ledger's last line is the clean-up. |
| Status in several places that disagreed (RFC-051 "in progress" in three) | One ledger. Other status lines are updated only from it, in the flip and the clean-up. |
| An owner ruling never carried out (RFC-050 under a stale label) | Every decision is in this document. Later decisions arise only from G1, G3 and G4, and each is a ledger row. |
| "Temporary" allowances that never expired | None are created. |
| Two-readings text piling up | One revision. Old text is replaced. |
| Revisions stacked, scope moved mid-flight | Revision 12 lands everywhere first. The unit list is fixed at approval. |
| Release and migration deadlocked | The reader and the migration land in one change (decision a8e833f1). Every corpus is migrated on a copy first. |
| Consumers as checkboxes | Each consumer is a ledger row with its own test. |
| "Same output" proved by hand | A permanent comparison in CI (J3). |
| Progress invisible during a long build | The ledger shows a difference count per corpus, falling to "listed only". |

Kept from the revision 11 rollout, which crossed every corpus in four days: one release plan, a frozen
RFC text during delivery, the pin and the data moving in one PR per repository.

### J2. Packages

A released package's Compositions are the same in every repository that installs it, so they cannot be
migrated per corpus.

- Each first-party package (core, governance, argument, programme and the others in use) is
  re-authored once, upstream, as a new version in the new model. That is unit 5.
- The corpus migration upgrades installed packages to those versions and migrates only the
  repository's own Compositions.
- A repository that installs a package with no revision 13 version is refused, with a message naming
  the package.
- A `.srsj` archive at revision 12 opens read-only, migrated in memory, as archives do today.

### J3. The comparison

For each corpus, at a fixed commit, it renders every document, every Composition on each container it
applies to, and the navigation, in text and JSON:

- once with the pinned revision 12 build;
- once with the new engine on a migrated copy.

The clock is fixed and ties are ordered, so a second run gives no difference. Text is compared
directly. JSON is compared after mapping the old shape onto the tree. Every difference is assigned to
a G4 line, or counted as unexplained. The number of unexplained differences per corpus is the ledger's
measure. It runs in CI from unit 2 and stays after the flip as the regression test for rendering.

### J4. Units

One at a time. Each ends merged. Main stays releasable on revision 12 until unit 7.

| # | Unit | Done when |
|---|---|---|
| 0 | Revision 12 everywhere | Every corpus is at 12 and the release gate is green. (Blocked today by one bad date in a muDemocracy record.) |
| 1 | Browse view on today's model | A browse Composition and a navigation that reaches it work in the repositories being shown to people. A newcomer can open each one and find their way. |
| 2 | The comparison | It runs in CI over every corpus. With no new engine yet, it compares the pinned build with itself and reports zero. |
| 3 | The three RFCs | Reviewed, frozen, proposed. The owner ruling is recorded. |
| 4 | Schemas and spec text, staged | Under `docs/schema/staged/`. Not in force. |
| 5 | Packages re-authored | Each first-party package has a revision 13 version, staged. |
| 6 | Engine and consumers, prepared | The new renderer, validator and migration are merged as modules that nothing calls in a release. The comparison calls them. srs-web and srs-vscode read the new tree behind the same switch. Unexplained differences: zero for every corpus. Every G1 and G3 decision is settled. |
| 7 | The flip | Engine: one change wires the new modules, bumps to 13 and deletes the old path, then one release. Then one PR per repository moving pin and data together, each a ledger row. The spec repository's PR also promotes the staged schemas, accepts the three RFCs and folds them. Done when every row is done. |
| 8 | Clean-up | Old RFC texts marked, the 66 prior-text passages removed, superseded decisions linked, the ledger closed. |

### J5. Rules

1. No RFC is opened before this document is approved.
2. Nothing takes effect before unit 7.
3. A unit is not started or it is merged.
4. Adding a unit, or a line to G4, is the owner's decision.
5. If the rollout stops at a unit boundary before 7, main works on revision 12 and the ledger says
   what is left.
6. **Rollback in unit 7:** a repository's PR is reverted and its pin returns to the last revision 12
   build, which is kept. The migration is one-way, so a repository is not reverted after later
   commits; it is fixed forward.

### J6. The ledger's rows

srs spec; srs-context; srs-programme; clerk handbook; muDemocracy.org; semanticops.com (source and
examples); srs-web help; greenmans_creation; the-organization-context; livewyer-insight; the LTH
repositories; party-utility; the conformance fixtures; the gallery; the engine's test fixtures; and the
consumers srs-web and srs-vscode.

Old clones below revision 11 are out of scope. They migrate by the existing ladder when next opened.

---

## Open questions

Neither blocks approval. Both are settled in RFC 1.

1. **`identityInstanceId`.** It equals the anchor in 241 of 269 containers that set it. Should it stay
   a separate pointer, or become the anchor except at the root?
2. **Home for records in several containers.** The migration leaves them without a home. Should
   validation warn about a record with no home, so that the browse view reaches everything?

## Evidence

- Coherence review and rulings: srs-programme finding a0051778, vignette 383a2928.
- Census of 27 corpora, 176 Compositions, 362 sections, and the edge counts:
  `/tmp/claude-1000/-home-greenman-dev-lth/99f6b6d6-8bfe-4295-95be-dc53ff347070/scratchpad/census/`
  and `/tmp/claude-1000/-home-greenman-dev-lth/99f6b6d6-8bfe-4295-95be-dc53ff347070/scratchpad/edges.py`.
- Two reviews of draft 1 (12 blocking findings, all addressed here).
- Bugs filed: srs-rust#1732, srs-rust#1733, srs#1058.
- Engine: `render_service.rs:3043` (the hidden switch), `repository_navigation_service.rs`,
  `tree_service.rs:364`, `migration_registry_service.rs`.
