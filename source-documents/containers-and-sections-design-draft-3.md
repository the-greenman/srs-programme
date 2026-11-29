# Containers and sections: one model

Design document, draft 3, 2026-11-29. For the owner to approve as a whole. Nothing here is in force.
No RFC is opened until this document and its rollout (part J) are approved.

## Why now

SRS is being shown to other people. They expect to open a repository, browse it, and understand it,
before they will trust the system. Today that fails: the container and section features were added one
at a time, and together they hide behaviour and contradict each other. This work is part of being ready
for third parties. It comes before the work on exports and protocols.

**The test for the whole design:** a person who has never seen SRS opens any valid repository and can
browse and understand it with no setup.

## Summary

- **A container names its home.** One field holds its parent container, so it cannot have two. The
  home tree is the folder tree. `childContainerIds` and `containerType` go.
- **The anchor has one job.** It says "this container is the inside of that record".
- **A section states four things:** select, order, nest, present. Each follows one of the charter's
  four element principles.
- **Three ways to put something under a record,** each for a different goal: the outline's own depth,
  the record's inside, a followed relation. `contains` is one relation among others.
- **A document is a list of parts,** each a Composition on a container. Compositions name no container.
- **Everything can be reached.** The core package ships a browse view that shows the tree, and also
  what sits outside it.
- **It lands once:** revision 13, one migration that asks no questions, proven by a permanent
  comparison against today's output. Differences are allowed only from a closed list.

## Decisions for the owner

Settled in this session (2026-11-29) and built in:
- RFC-057 is withdrawn.
- No hidden behaviour.
- A coherent model with reviewed differences, not byte-identical output.
- One nesting edge, and one home that the model's shape guarantees.
- A migration that warns and never asks; the repository can be put right safely afterwards.
- An early browse view.
- One revision and one migration.
- One way per goal is balanced against structure that needs no enforcement.

Still to decide, each with a recommendation:

| # | Decision | Recommendation | Part |
|---|---|---|---|
| D1 | A successor to charter decision rfc-decision-0750c62f (what a Container is). | Approve it. What it keeps and what it changes is in part H. | H |
| D2 | Remove `containerType`. | Remove. | B5 |
| D3 | The child declares the edge (`home`), where RFC-034 had the parent declare it. | Yes. It is an authored statement, and it makes one home a property of the shape. | B3 |
| D4 | Only containers have a home. A record has a path when it has an obvious place. | Yes. It avoids a rule to enforce and 2,000 records to decide. | B3 |
| D5 | A document is a list of parts in the manifest, extending today's `renderedPresentations`. | Yes. It makes the migration of container ids mechanical. | B6 |
| D6 | A section can select containers as well as records. | Yes. Browse needs it to show what has no place yet. | C1 |
| D7 | Drop the "View fits a record" test. | Drop it. | D |
| D8 | RFC-050 (accepted by you on 2026-10-24, never built) is absorbed here. | Yes. | H |
| D9 | The closed list of output differences. | Approve G4 as the starting list. Adding a line is your decision. | G4 |
| D10 | The RFCs stay "proposed" until the flip. | Yes. The pipeline has no "accepted but not in force". | I |
| D11 | The rollout units and rules. | Approve part J. | J |

## Principles

The four parts of a section follow the charter's four elements. Each part is tested against its
element's principle.

| Part | Element | Principle | Test |
|---|---|---|---|
| select | Fire | Change preserves what it replaces. | A filter removes items from view and never from the data. What it removes is reported. |
| order | Earth | Structure is declared, never inferred. | The order is named: the outline, a field, or the sequence rule. |
| nest | Water | Connection is explicit and carried, never implied or dropped. | Every record under another is there because a nest source names the connection. |
| present | Air | Meaning is stated once and validated against its statement. | Every View and heading is named once. A name that does not resolve is an error. |

Four rules apply throughout:

1. No parameter switches on something it does not name.
2. A parameter that decides the shape of the output has no default.
3. Text and JSON are two prints of one tree.
4. **Shape before rule.** Where the model's shape can make a wrong state impossible to write, it does,
   and no check is needed. This is balanced against one way per goal: a shape is not chosen if it
   creates a second way to say one thing. What the shape guarantees and what is still checked is
   listed in B9.

---

## A. What the model must cover

| # | Need | Example |
|---|---|---|
| A0 | Browse with no setup | A newcomer opens a repository and finds their way to everything in it |
| A1 | Flat list | All decisions in a log |
| A2 | Ordered outline | A document with sections and sub-sections in the author's order |
| A3 | Drill-down tree | Folders of folders; open one to see its own page |
| A4 | A part reused under several parents | One module taught in three courses |
| A5 | Index of children as cards | A folder's page: each child by title and summary |
| A6 | Mixed-type page | People, pages and areas in one list, each with its own card |
| A7 | Query-driven list | Every open finding in the repository, by date |
| A8 | One document following the part-of tree | The spec: nine Parts, each with its sections |
| A9 | Layered content | A meeting, its agenda items, each item's tasks |
| A10 | Navigation | A site menu that matches the tree |
| A11 | Export to a file tree | One folder per container, files inside |
| A12 | One document from several containers | A reader with its references |

---

## B. Data model

### B1. A container is a declared outline

| Property | Meaning |
|---|---|
| `containerId`, `title`, `description`, `tags` | As today. |
| `name` | The container's name in a path. |
| `entries` | Ordered outline of record entries, each with its parent entry. Unchanged. |
| `anchorInstanceId` | Optional. The record this container is the inside of. |
| `home` | Optional. The id of the container this one lives in. |
| `identityInstanceId` | Optional. As today (open question 1). |

Membership is the set of record ids in `entries`. Relations never add members (RFC-034 [R4], kept).
Order and depth are layout and make no claim about the records (RFC-043 [R5], kept). Entries and their
storage (RFC-051) do not change at all.

### B2. Inside

> The **inside** of record X is the container whose `anchorInstanceId` is X.

- The anchor is a top-level entry of its own container, as today. It reads as the container's cover.
- When X's inside is shown under X, X's own entry in that container is left out, and entries under it
  move up one level, because X is already shown. When the container is rendered in its own right, X is
  an ordinary entry.
- A record has at most one inside. Two containers with one anchor are a validation error. There is one
  case today, and it is the muDemocracy root.

The anchor has this one job. It no longer picks a View and it no longer places anything.

### B3. Home (D3, D4)

- `home` holds one container id. A container therefore has at most one parent, and no rule is needed
  to keep it so.
- The **root** is the container the manifest names. It has no `home`.
- A container with no `home` that is not the root is **detached**. That is valid and gives a warning.
- **Position.** A container sits in its home where its anchor is listed. A container that has a home
  but no anchor, or whose anchor is not listed in its home, is **unplaced**: valid, with a warning.
  It is still shown (part E).
- **Path.** A container's path is its home's path and then its `name`.
- **Records have no home.** A record has a path when it has an obvious place: it anchors a container,
  or it is an entry of exactly one container. A record listed in several containers has no single
  path, and is reached through any of them.

Why this edge:

- **`childContainerIds` (RFC-034) was right in principle and wrong in form.** It was added so that
  nesting is an authored decision. Without it, anchoring a new container on a record that a loose
  collection merely lists would silently enlarge that collection. But it is an unordered set, apart
  from the outline. Rendering placed children by their anchors anyway, navigation never read it, and
  authors mostly did not write it (15 declared against 155 anchor-only links in srs-programme, 19
  against 86 in muDemocracy).
- **The anchor alone is the wrong edge.** 30 containers are anchored on a record that several other
  containers list. Listing a decision in a topic thread was not meant to pull its inside into the
  thread.
- **`home` is authored, single, and on the thing it describes.** A file has one folder for the same
  reason. Creating a container with `home: P` does enlarge P without editing P. That reverses one
  clause of RFC-034, and it is not the coincidence RFC-034 feared, because the container names P.

### B4. Scope

`scope(C)`, used by exports and by `select.scope: tree`, is C's own entries plus the scope of every
container whose `home` is C. Listing a record never enlarges a boundary. This replaces `effective(C)`.

### B5. `containerType` is removed (D2)

It is a free string. It changes behaviour only as a fallback for picking a View and for the document
title. Two of its three values in the spec's own data disagree with their anchor, and 12 unchecked
values appear across the corpora. Both uses become explicit in the Composition (C5, C6).

### B6. Documents (D5)

A Composition has no field that can hold a container id, so it cannot name content (RFC-050's rule,
made a matter of shape). The pairing is content, and sits in the manifest:

```json
"documents": [
  { "name": "core-case-reader",
    "parts": [ { "compositionId": "…", "containerId": "…" },
               { "compositionId": "…", "containerId": "…" } ] }
]
```

- This extends today's `renderedPresentations` (RFC-015 [N+31]), which lists Compositions without a
  container. It is one list, renamed.
- A document renders its parts in order as one output. A part's `containerId` is omitted when its
  Composition needs no container.
- A caller may still render any Composition on any container.

The manifest is repository configuration, above both layers, so it may name both. A container does not
name a Composition (layer rule 5).

### B7. Root

`manifest.rootContainerId` names the root. The root has no `home`, and its anchor anchors nothing else.
Its order means navigation only because the navigation Composition says so (part E).

### B8. Meaning stays in relations

`contains` and `precedes` are claims about records and stay the only carriers of meaning (RFC-042 [R13],
restated once). No container is required to copy them.

### B9. What the shape guarantees, and what is still checked

| Guaranteed by shape | How |
|---|---|
| A container has one home | One field |
| A Composition names no container | No field for it |
| A record appears once in a container | Entries are keyed by record, as today |
| Sections have one order | Their order in the list; the `order` number is removed |
| Order and nest fit the scope | The schema offers only the choices that apply (C7) |
| A shape-deciding parameter is stated | Required in the schema |

| Still checked | Result |
|---|---|
| A loop in the home chain | Error |
| Two containers on one anchor | Error |
| A name that does not resolve (View, Type, relation, Composition, container) | Error |
| Two containers with one name in one home | Error |
| A detached or unplaced container | Warning |
| An orphan entry or a loop inside an outline | Error, with a repair command; loading never rewrites |

---

## C. Section model

```json
{
  "sectionId": "agenda",
  "title": "Agenda",
  "select":  { "items": "records", "scope": "entries",
               "where": { "types": ["org.lth.vault/agenda-item"] } },
  "order":   { "by": "outline" },
  "nest":    [ { "source": "outline" } ],
  "present": { "view": { "default": "baseline" },
               "heading": { "field": "<title field id>", "else": "identity" },
               "empty": { "section": "hide" } }
}
```

### C1. select (Fire)

| Parameter | Values | Default | Meaning |
|---|---|---|---|
| `items` | `records`, `containers` | none, required | What the section lists. |
| `scope` | for records: `entries`, `tree`, `repository`. For containers: `children`, `repository`. | none, required | `entries`: the rendered container's own entries. `tree`: `scope(C)`. `children`: the containers whose home is the rendered container. |
| `where` | a query | match all | Records: types, tags, lifecycle states, field filters, `filed` (is an entry of some container). Containers: tags, anchor types, `placed`, `detached`. |

- `select` gives the **starting items**: the top level of the section.
- With scope `entries` and a nest list that contains `outline`, the starting records are the top-level
  entries. Otherwise every entry is a starting record.
- A container item is shown as a link: its title, its description, and where it opens (part E). It
  has no `nest` and no View.
- Every item a filter removes is counted in a diagnostic.
- `container-subset` and `discovery-query` become one thing: a scope and a filter.

### C2. order (Earth)

| Parameter | Values | Default | Meaning |
|---|---|---|---|
| `by` | `outline`, `field`, `sequence`, `title` | none, required | `outline`: entry order. `field`: by `fieldId`, compared as text, empty values first, ties by entry order. `sequence`: `precedes`, then creation time ([N+12]). `title`: for containers. |
| `fieldId` | a field | required with `field` | |
| `direction` | `asc`, `desc` | `asc` | Reverses each sibling list. |

`order` applies to the starting items. Each nest source that adds records has its own `order`.

### C3. nest (Water)

`nest` is an **ordered list**, required for record sections, and may be empty. Under each record the
sources render in the order written, after the record's own fields and links. Each step down adds one
level. The section's list applies to every record of the outline it renders, at every depth.

Three sources, each for a goal the others cannot serve:

| Source | The connection it carries | Goal |
|---|---|---|
| `outline` | The author placed this entry under that one, in this container. | Layout: a document's own shape. |
| `inside` | This record has a container of its own. | Drill-down: open a thing to see its parts. |
| `follow` | A relation says these records are connected. | Meaning: show what is related, in place. |

Two of them can reach the same records in a repository that copies its `contains` tree into
containers, as the spec corpus does. They still answer different questions, and an author picks the
one that matches what the document means.

**`outline`**

| Parameter | Values | Meaning |
|---|---|---|
| `where` | a query | Filters the nested entries. |
| `removed` | `promote`, `drop` | What happens to the entries under a filtered-out entry. Required with `where`. |

**`inside`**

| Parameter | Values | Meaning |
|---|---|---|
| `of` | `home`, `any` | Open the inside only in the container it lives in, or wherever the record is shown. Required. |
| `as` | `inline`, `link` | Show the inside's entries here, or one link row to it. Required. |
| `depth` | a number, `"all"` | How many levels of inside to open. Required with `inline`. |
| `where`, `removed`, `order` | as above | Filter and order the inside's entries. `order` is required with `inline`. |
| `nest` | a nest list | Applies to every entry of the inside. Required with `inline`; may be `[]`. |

**`follow`**

| Parameter | Values | Meaning |
|---|---|---|
| `relation`, `direction` | a relation type; `forward` or `inverse` | Both required. Both directions need two entries. |
| `depth` | a number, `"all"` | How many hops of this same relation to follow. Required. |
| `label` | text, or `"none"` | The group's lead line. Required. |
| `where`, `removed`, `order` | as above | Filter and order the targets. `order` is required. |
| `view` | a View id | Overrides the section's View for the targets. |
| `nest` | a nest list | What appears under each target, apart from further hops. Required; may be `[]`. |

Rules for all sources:

- **Nothing is inherited.** A target or an inside entry gets the section's `present`, and only the
  nest list written in its own `nest`.
- **Reached twice under one record:** rendered once, by the first source in the list. A diagnostic
  names the second.
- **Listed and also reached:** a record can be in a list (the starting records, or the entries of an
  opened inside) and also be placed under another record of that list by a `follow` or `inside`.
  `alsoListed`, required on those two sources, says what happens. `nest-only`: it renders only under
  that record. `both`: it renders in both places. With `nest-only` and two candidate parents, the
  first in list order wins.
- **Already on the open path:** a record or container that is already open above is not rendered
  again. A link row takes its place, with the reason `open-path`.
- **Past the depth:** nothing is rendered. An author who wants links there declares them in
  `present.links`.
- **Levels:** a section title is at level 2 plus `headingBase`, and starting records are one level
  below it. A section with no title puts its starting records at the section's level. Each nest step
  adds one. A group's lead line is not a step. Both prints carry the true level. Text cannot print a
  heading deeper than 6, so it prints 6 and a diagnostic says so.

`contains` has no special status. A document that follows the part-of tree says so:

```json
{ "source": "follow", "relation": "contains", "direction": "forward", "depth": "all",
  "label": "none", "order": { "by": "sequence" }, "alsoListed": "nest-only", "nest": [] }
```

### C4. Where each filter reaches

| Written in | Applies to | Never applies to |
|---|---|---|
| `select.where` | Starting items | Anything a nest source adds |
| a nest source's `where` | What that source adds | Starting items, other sources |
| render option `exclude` | Every position in the section | Nothing is exempt |

A starting record removed by `select.where` or by `exclude` promotes the entries under it. Each
removal by `exclude` is listed in the diagnostics.

### C5. present (Air)

| Parameter | Values | Meaning |
|---|---|---|
| `view.default` | a View id, or `baseline` | The View for a record with no entry in `byType`. Required. |
| `view.byType` | map of Type to View id or `baseline` | Per-type View. |
| `heading.field` | a field id | The heading field. Optional. |
| `heading.else` | `identity`, `none` | What a record gets when its Type does not carry `field`, or `field` is not set. Required. |
| `heading.inBody` | boolean, default `false` | Whether the heading field is also printed as a field row. |
| `heading.hideWhenSameAsSectionTitle` | boolean, default `true` | Today's [N+38]. |
| `links` | `all`, or a list of `{relation, direction, label}` | Label rows for related records, ordered by label and then by instance id. `all` shows every relation by its installed label. |
| `empty.section` | `hide`, `placeholder`, `error` | What an empty section does. Required. |
| `empty.fields` | `omit`, `placeholder` | What an empty field does. Default `omit`. |
| `compositeRenderers` | as RFC-036 | Unchanged. |

- `titleFieldId` is replaced by `heading`. It means the heading and nothing else.
- `empty.fields` is the one place that says what an empty field does. `View.exportConfig.omitEmptyFields`
  is removed.

### C6. The Composition

| Parameter | Meaning |
|---|---|
| `title` | `container` (the rendered container's title), `none`, or literal text. Required. Replaces today's five-step fallback. |
| `preamble` | As today. |
| `headingBase` | Today's `depthOffset`. |
| `appliesTo` | Today's `rootTypeRefs`: the anchor Types this Composition is written for. It is used to offer Compositions for a container, never to choose one silently. |
| `sections` | In list order. |

Removed: `containerType`, `navigationLinks` (no corpus uses it and the renderer never read it), the
section `order` number.

### C7. What the schema offers for each scope

The schema gives each scope only the choices that apply, so a wrong combination cannot be written.

| `items`, `scope` | `order.by` | nest sources |
|---|---|---|
| records, `entries` | `outline`, `field`, `sequence` | `outline`, `inside`, `follow` |
| records, `tree` or `repository` | `field`, `sequence` | `inside`, `follow` |
| containers, `children` or `repository` | `title` | none |
| inside a `follow` | `field`, `sequence` | `inside` with `of: any`, `follow` |
| inside an `inside` | `outline`, `field`, `sequence` | `outline`, `inside`, `follow` |

One thing is left to render time: a section whose scope needs a container, rendered with none, is an
error.

### C8. The cases written out

| Case | `scope` | `order.by` | `nest` |
|---|---|---|---|
| A0 Browse | `entries` | `outline` | `[outline, inside of any as link]`, `links: all`; plus the sections of part E |
| A1 Flat list | `entries` | `field` | `[]` |
| A2 Ordered outline | `entries` | `outline` | `[outline]` |
| A3 Drill-down | `entries` | `outline` | `[outline, inside of home as link]`; each link opens that container as its own page |
| A4 Reused part | `entries` | `outline` | `[outline, follow uses forward depth 1, nest [inside of any as inline depth 1]]` |
| A5 Card index | `entries` | `outline` | `[]`, with `view.byType` giving each Type its card |
| A6 Mixed-type page | `entries` | `outline` | `[]`, with `view.byType` |
| A7 Query list | `repository` | `field` | `[]` |
| A8 Part-of document | `entries`, no section title | `outline` | `[follow contains forward depth all]`, rendered on the root. Each Part is a level-2 heading with its sections below, as today. |
| A9 Layered content | `entries` | `outline` | `[outline, follow about forward depth 1, nest [inside of any as inline depth 1]]` |
| A10 Navigation | `entries` | `outline` | `[outline, inside of home as inline depth all]`, printed as links (part E) |
| A11 Export | not a section | | Folders come from `home` and `name`. Each file is one record by its Type's View. The exporter states where it puts a record that has no single path. |
| A12 Several containers | a document with two parts (B6) | | Each part is an ordinary Composition on its own container. |

A3 and A5 are one page seen two ways. A4 and A9 are one shape with different relations.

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
`byType: {T1: V, T2: V}` with `default: baseline`.

---

## E. Navigation and browsing

Today:
- Top level: the root container's entries.
- Below: the union of `contains` targets and the members of every container anchored on the node,
  ordered by `precedes` and then creation time. The container half is in no RFC. It ignores the
  containers' own order and depth.
- Which Composition opens an item: not in the payload.
- What sits outside the tree is not shown anywhere. In the spec corpus that is 195 records, including
  every RFC and every decision.

New rule: **navigation is one Composition applied to the root container, printed as links.**
`manifest.navigationCompositionId` names it. It uses `select`, `order` and `nest` like any other. It
adds one parameter, `open`: a map from anchor Type to the Composition that opens such an item, with a
required `default`.

**The core package ships three Compositions.**

| Composition | What it shows |
|---|---|
| `browse` | One container as a page. Its entries in outline order, each with heading, baseline fields and all its relations as links. A link into every entry that has an inside, with the path of where that inside lives. Then "Also here": the unplaced containers whose home is this one. |
| `navigation` | The home tree from the root, as links. `open.default` is `browse`. |
| `unfiled` | "Detached containers": every container with no home, apart from the root. "Unfiled records": every record that is an entry of no container, grouped by Type. |

Together they reach every record and every container in a valid repository.

**No setup.** `srs repo init` and the migration both write `navigationCompositionId` and the documents
`browse` (on the root) and `unfiled`. A repository that names neither gets a validation warning, and a
viewer shows the core `browse` under a visible label that says it was not asked for.

A site that wants navigation to follow the part-of tree adds the `contains` follow of C3 to its own
navigation Composition.

---

## F. One output tree

A render produces one tree. Text prints it depth-first. JSON serialises it. A node has the same level
in both.

| Node | Carries |
|---|---|
| `part` | the document part: Composition, container, title, children |
| `section` | id, title, children |
| `record` | instance id, Type, heading, field rows, link rows, children |
| `group` | the lead line of a `follow`: relation, direction, label, children |
| `link` | a reference without content: target record or container, label, reason (`inside`, `container`, `open-path`, `declared`) |

A Tier 0 note is a `record` node with a body and no fields, in both prints. Today notes are missing
from JSON. Diagnostics name nodes by their position in the tree.

This replaces `ProjectedRecord.relations` and the flat section lists. Every JSON consumer changes
(J4, unit 6).

---

## G. Migration

One migration, `12 → 13`, one entry in the engine's registry. It reads the raw tree, as migrations do
today. It asks nothing. It writes a **report** of everything it decided and everything it left for a
person, and every item in the report can be changed afterwards with the repository valid throughout.
New ids are derived from old ids, never from the clock.

### G1. Containers

| Today | The migration | In the report |
|---|---|---|
| `containerType` | Removes it. | |
| A `childContainerIds` edge | Sets the child's `home`. | Unplaced, if the child's anchor is not listed in the parent (13 in muDemocracy, 3 in srs-programme). |
| An anchor listed in exactly one other container (about 290) | Sets `home` to that container. | Every home set this way, for review. |
| An anchor listed in several other containers (30) | Leaves `home` unset. | Detached, with the candidates. |
| A container with no anchor and no declared parent | Leaves `home` unset. | Detached. |
| A container with no `name` (most of them) | Derives one from the title, and adds a short id where two would clash in one home. | Each derived name. |
| Entries | Unchanged. | |

One thing must be fixed by hand before migrating, because the migration cannot choose: the muDemocracy
root's anchor also anchors a second container. Until it is fixed, browsing from that root reaches 25
records where today's navigation reaches 1,356.

### G2. Sections

| Today | Becomes |
|---|---|
| `container-subset` | `items: records`, `scope: entries` |
| `typeFilter` | `select.where.types`, and the same `where` with `removed: promote` on the migrated nest sources |
| discovery-query, `repository` | `scope: repository` |
| discovery-query, with containers | `scope: entries`, with the container moved to a document part (G3) |
| discovery-query, no scope and no container (24 sections) | `scope: repository` (difference 2) |
| `ordering.source: arranged` | `order.by: outline`, nest `[outline]` |
| `ordering` absent, or `rule` | `order.by: sequence` |
| `ordering.fieldId` | `order.by: field` |
| `titleFieldId`, in a section whose records have `contains` children (about 45) | `heading`, plus the `contains` follow of C3, placed first in the nest list. `alsoListed` is `nest-only` for container sections and `both` for discovery sections, as today. |
| `titleFieldId`, elsewhere (about 280) | `heading` only. No follow is written, because there is nothing to follow. |
| no `titleFieldId` | `heading.else: identity`, `inBody: true`, as today |
| `renderViewId`, `typeDispatch` | `view.default`, `view.byType` (part D) |
| `relationsPresentation.include` | `present.links`; `directions: both` becomes two entries |
| `emptyBehavior` | `empty.fields`, the meaning the engine honours; `empty.section: hide` |
| `required` | `empty.section: placeholder` |
| section `order` | List order |

### G3. Container ids written into Compositions

164 sections name a container. The rule is mechanical and keeps every section title:

1. A Composition's sections are grouped into runs that name the same container. Sections that name no
   container join the run before them.
2. A Composition with one run keeps its id. Its container ids are removed, and a document pairs it
   with the container.
3. A Composition with several runs is split into one Composition per run. A document lists them as
   parts, in order.
4. Each `renderedPresentations` entry becomes a document with the parts its Composition produced.

A package Composition that holds one repository's container ids is split the same way, upstream (J2).
The documents are written only in the repository that owns the containers. Other repositories that
install the package lose sections that pointed at containers they never had (14 in srs-programme).

### G4. The closed list of differences

The comparison (J3) passes for a corpus when every difference belongs to a line here.

| # | Difference | Why |
|---|---|---|
| 1 | A missing View is a validation error, not a silent baseline. | Principle Air. |
| 2 | A discovery section with no scope renders the repository, even when a container is passed. | Today's narrowing depended on the caller. |
| 3 | A discovery section with explicit scope and no container is an error. | Today it renders the whole repository (srs-rust#1732). |
| 4 | Below the first level, `contains` children take the declared order, not always the default rule. | One order per source. |
| 5 | A `contains` child removed by a type filter promotes its children at every level. | One rule everywhere. |
| 6 | A heading field that is carried but empty gives no heading; an ineligible field falls to `heading.else`. | One heading rule. |
| 7 | A View that today "does not fit" renders the rows it can, not the baseline. | Part D. |
| 8 | Navigation shows a container's entries in its own order and depth, only inside its home, and no longer merges them with `contains` children. | Part E. |
| 9 | Tier 0 notes appear in JSON. | One tree. |
| 10 | The JSON shape changes to the tree of part F. | One tree. Compared through a mapping (J3). |
| 11 | Export scope follows `home`. It grows wherever a home is set and was not declared before, and each case is in the migration report. | B4. |
| 12 | Orphan entries and loops are validation errors, not repaired on load. | B9. |
| 13 | The document title comes from `title`, not from a five-step fallback. | C6. |
| 14 | A section that pointed at a container the repository does not have is gone. | G3. |

Any other difference means the design gains a parameter or this list gains a line. The owner decides.

One thing is not a difference and must hold: **reach**. The number of records and containers a reader
can get to from the root may not fall for any corpus.

---

## H. What happens to existing rules

**rfc-decision-0750c62f, what a Container is (charter). Successor needed (D1).**

| Its clause | In the successor |
|---|---|
| A named, declared selection of instances; no meaning of its own; no Fields | Kept. |
| Membership is declared; `contains` is not a membership rule | Kept. |
| Nesting is declared through `childContainerIds` | Changed: declared through `home`, on the child. |
| Navigation below the root and depth in a document follow the part-of tree, not the container tree ("one tree, not two") | Changed: a Composition declares what navigation and depth follow. Following the part-of tree is one choice. The home tree is a second tree, for place, and makes no claim about meaning. |
| `DiscoveryQuery` is the computed selection that consumes the declared one (two selection constructs) | Changed in form: a section's `select` is one construct with a scope and a filter. |
| No new construct | One field is added (`home`). Two are removed (`childContainerIds`, `containerType`). |

| Source | Fate |
|---|---|
| rfc-decision-0118e938 (layer rule 4; the Container's plane is closed) | Stands. `home` and `name` are placement, not meaning. |
| rfc-decision-8aed3412 (nesting carried by containers) | Superseded: nesting is declared in `nest`. |
| rfc-decision-cd27c096 (navigation below follows `contains`) | Superseded by part E. |
| rfc-decision-4f1e12e5 (relation-query removed) | Stands. `follow` is a nest source and does not select. |
| RFC-008 | Restated in C1, C5 and D. [DV-Dx3] becomes the rule. |
| RFC-009 anchor; I-64 | Anchor restated in B2. I-64 retired. |
| RFC-013, RFC-052 root | Kept, with B7. |
| RFC-015 [N+31] `renderedPresentations` | Extended into documents (B6). |
| RFC-020 [N+1], [N+37], [N+38] | Replaced by `heading`. |
| RFC-027 | Replaced by `present.links` and `follow`. |
| RFC-034 | [R1], [R4] kept. `childContainerIds` and `effective` replaced by B3 and B4. |
| RFC-042 [R13] | Restated once in B8. [R12], [R20]–[R25] replaced by C and E. |
| RFC-043 [R1]–[R7], [R13] | Kept. [R8]–[R12], [R19] replaced by C2, C3, B2 and E. |
| RFC-050 | Absorbed (D8). Its rule becomes a matter of shape (B6); its `children` scope becomes `inside` and container items. Marked superseded. |
| RFC-051 | Kept, unchanged. |
| RFC-054 (Draft, Composition title) | Folded into C6. |
| RFC-056 | Kept, as part of `where`. |
| RFC-057 | Withdrawn 2026-11-29. Its cycle and depth rules carry into C3. |
| The 66 "prior text, in force until revision 8" passages | Removed in the clean-up unit. No corpus is below 11. |

---

## I. The RFCs (D10)

Three, each sized for one review:

1. **Container model.** Part B, G1.
2. **Section model.** Parts C, D, F, G2–G4.
3. **Documents, navigation and browsing.** B6, part E, the three core Compositions.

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
| An owner ruling never carried out (RFC-050 under a stale label) | Every decision is in this document. Later decisions arise only from G4, and each is a ledger row. |
| A migration that stops to ask | It never asks. It writes a report, and the repository is valid before anything in the report is settled. |
| "Temporary" allowances that never expired | None are created. |
| Two-readings text piling up | One revision. Old text is replaced. |
| Revisions stacked, scope moved mid-flight | Revision 12 lands everywhere first. The unit list is fixed at approval. |
| Release and migration deadlocked | The reader and the migration land in one change (decision a8e833f1). Every corpus is migrated on a copy first. |
| Consumers as checkboxes | Each consumer is a ledger row with its own test. |
| "Same output" proved by hand | A permanent comparison in CI (J3). |
| Progress invisible during a long build | The ledger shows a count of unexplained differences per corpus, falling to zero. |

Kept from the revision 11 rollout, which crossed every corpus in four days: one release plan, a frozen
RFC text during delivery, the pin and the data moving in one PR per repository.

### J2. Packages

A released package's Compositions are the same in every repository that installs it, so they cannot be
migrated per corpus.

- Each first-party package (core, governance, argument, programme and the others in use) is
  re-authored once, upstream, as a new version in the new model, by the rules of G2 and G3.
- The corpus migration upgrades installed packages to those versions, migrates the repository's own
  Compositions, and writes the repository's documents.
- A repository that installs a package with no revision 13 version is refused, with a message naming
  the package.
- A `.srsj` archive at revision 12 opens read-only, migrated in memory, as archives do today.

### J3. The comparison

For each corpus, at a fixed commit, it renders every document and the navigation, in text and JSON:

- once with the pinned revision 12 build;
- once with the new engine on a migrated copy.

The clock is fixed and ties are ordered, so a second run gives no difference. Each G4 line has a named
**normaliser**: a small function that rewrites the old output into what that line allows. A difference
that remains after all normalisers is unexplained. JSON is compared after mapping the old shape onto
the tree.

It reports two numbers per corpus: unexplained differences, which must reach zero, and reach, which
must not fall. It runs in CI from unit 2 and stays after the flip as the regression test for rendering.

### J4. Units

One at a time. Each ends merged. Main stays releasable on revision 12 until unit 7.

| # | Unit | Done when |
|---|---|---|
| 0 | Revision 12 everywhere | Every corpus is at 12 and the release gate is green. (Blocked today by one bad date in a muDemocracy record.) The muDemocracy root's duplicate anchor is fixed. |
| 1 | Browse on today's model | `browse`, `navigation` and `unfiled` work, as far as today's model allows, in the repositories being shown to people. A newcomer can open each one and find their way. |
| 2 | The comparison | It runs in CI over every corpus. With no new engine yet it compares the pinned build with itself and reports zero. It records today's reach. |
| 3 | The three RFCs | Reviewed, frozen, proposed. The owner ruling is recorded. |
| 4 | Schemas and spec text, staged | Under `docs/schema/staged/`. Not in force. |
| 5 | Packages re-authored | Each first-party package has a revision 13 version, staged. |
| 6 | Engine and consumers, prepared | The new renderer, validator and migration are merged as modules that no release calls. The comparison calls them. srs-web and srs-vscode read the new tree behind the same switch. Unexplained differences are zero and reach has not fallen, for every corpus. |
| 7 | The flip | Engine: one change wires the new modules, bumps to 13 and deletes the old path, then one release. Then one PR per repository moving pin and data together, each a ledger row, each with its migration report attached. The spec repository's PR also promotes the staged schemas, accepts the three RFCs and folds them. Done when every row is done. |
| 8 | Clean-up | Old RFC texts marked, the 66 prior-text passages removed, superseded decisions linked, the ledger closed. Detached and unplaced containers are settled per repository, in any order, at each owner's pace; they are warnings and block nothing. |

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
2. **One inside per record.** It is a check today (B9). Should a record be allowed several insides,
   shown in name order, so that no check is needed? The cost is that "open this record" no longer has
   one answer.

## Evidence

- Coherence review and rulings: srs-programme finding a0051778, vignette 383a2928.
- Census of 27 corpora, 176 Compositions, 362 sections; edge counts and the migration simulated on
  four corpora:
  `/tmp/claude-1000/-home-greenman-dev-lth/99f6b6d6-8bfe-4295-95be-dc53ff347070/scratchpad/census/`,
  and `edges.py` and `rv_*.py` beside it.
- Three review rounds. Draft 1 had 12 blocking findings and draft 2 had 4. Draft 3 answers them and
  has not yet been reviewed itself.
- Bugs filed: srs-rust#1732, srs-rust#1733, srs#1058.
- Engine: `render_service.rs:3043` (the hidden switch), `repository_navigation_service.rs`,
  `tree_service.rs:364`, `migration_registry_service.rs`.
