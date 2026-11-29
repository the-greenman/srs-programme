# Containers and sections: one model

Design document, version 7, 2026-11-29. **Approved by the owner on 2026-11-29**, decision by decision
(see below). Nothing here is in force until the flip (part J). The next steps are units 1 and 2.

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

## Decisions

All made by the owner on 2026-11-29.

| # | Decision | Ruling | Part |
|---|---|---|---|
| | RFC-057 is withdrawn. No hidden behaviour. | Ruled | |
| | A coherent model with reviewed differences, not byte-identical output. | Ruled | G4 |
| | One nesting edge, and one home that the model's shape guarantees. | Ruled | B3 |
| | A migration that warns and never asks; the repository can be put right safely afterwards. | Ruled | G |
| | Nothing is built that would not outlast the migration. | Ruled | J |
| | One way per goal is balanced against structure that needs no enforcement. | Ruled | Principles |
| | The system is a graph. A tree is a representation for an export, not the system's shape. | Ruled | Principles |
| D1 | A successor to charter decision rfc-decision-0750c62f (what a Container is). | Approved | H |
| D2 | Remove `containerType`. | Approved | B5 |
| D3 | The child declares the edge (`home`), where RFC-034 had the parent declare it. | Approved | B3 |
| D4 | Only containers have a home. A record has a path when it has an obvious place. | Approved | B3 |
| D5 | A document is a list of parts in the manifest, extending `renderedPresentations`. | Approved: manifest now. Documents as records is noted as a possible later step. | B6 |
| D6 | Shape-deciding parameters have no default. A section can list unplaced and detached containers. | Approved | C |
| D7 | Drop the "View fits a record" test. | Approved | D |
| D8 | RFC-050 is absorbed and marked superseded. | Approved | H |
| D9 | The closed list of output differences. | Approved as the starting list | G4 |
| D10 | The RFCs stay "proposed" until the flip. | Approved | I |
| D11 | The rollout units and rules. | Approved | J |
| D12 | The old renderer stays in the engine, inside the migration code. | Approved | K4 |
| D13 | A record may have several insides. | Ruled: the graph is not denied to make a tree simpler | B2 |
| D15 | Common capabilities are not a list. They are read from the charter's Pattern Grid: three axes, each in two contexts, each with two poles and a motion. | Directed by the owner; part M is a first reading, not yet tested |
| D14 | One consistent way to identify parts of the system: one filter per kind of thing, regularised in this revision. | Approved: the system is put before the part | L |

Left for RFC 1: whether `identityInstanceId` stays a separate pointer.

## Principles

The four parts of a section follow the charter's four elements. Each part is tested against its
element's principle.

| Part | Element | Principle | Test |
|---|---|---|---|
| select | Fire | Change preserves what it replaces. | A filter removes items from view and never from the data. What it removes is reported. |
| order | Earth | Structure is declared, never inferred. | The order is named: the outline, a field, or the sequence rule. |
| nest | Water | Connection is explicit and carried, never implied or dropped. | Every record under another is there because a nest source names the connection. |
| present | Air | Meaning is stated once and validated against its statement. | Every View and heading is named once. A name that does not resolve is an error. |

Six rules apply throughout. Part M shows where each comes from in the charter:

1. No parameter switches on something it does not name.
2. A parameter that decides the shape of the output has no default.
3. Text and JSON are two prints of one tree.
4. **A graph, not a tree.** The system is a multidimensional graph. A record can be listed in any
   number of containers, anchor any number of containers, and stand in any number of relations. A tree
   is a representation that fits an export or a menu. Only one thing here is a tree: `home`, where a
   container lives. No rule is added to make a tree view simpler.
5. **The system before the part.** Features arrive from real use, one case at a time. When several of
   them turn out to serve one goal, the system takes priority: they are replaced by one way, even
   where each worked for its own case.
6. **Shape before rule.** Where the model's shape can make a wrong state impossible to write, it does,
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
| A13 | A neighbourhood view of one record | The record in the centre, with its parents, children, siblings and other relations around it, as TheBrain shows a thought |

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

> An **inside** of record X is a container whose `anchorInstanceId` is X.

- The anchor is a top-level entry of its own container, as today.
- When X's inside is shown under X, X's own entry in that container is left out, and entries under it
  move up one level, because X is already shown. When the container is rendered in its own right, X is
  an ordinary entry.
- A record may have several insides: a meeting has its agenda and its minutes. They are told apart by
  the containers' names, and shown in name order. Nothing limits their number, so nothing is checked.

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
  { "name": "core-case-reader", "title": "The core case", "preamble": "…",
    "parts": [ { "compositionId": "…", "containerId": "…" },
               { "compositionId": "…", "containerId": "…" } ] }
]
```

- This extends today's `renderedPresentations` (RFC-015 [N+31]), which lists Compositions without a
  container. It is one list, renamed.
- A document renders its parts in order as one output, under the document's own `title` and
  `preamble`. A part's `containerId` is omitted when its Composition needs no container.
- The other properties of a `renderedPresentations` entry (`format`, `outputPath`, `isDefault`) stay.
- `replaces` holds the id of a Composition the document took the place of in a migration, so an old
  link to that Composition opens the document.

The manifest also says what a link opens:

```json
"open": { "container": "<browse>", "record": "<record>",
          "byAnchorType": { "<type>": "<composition>" } }
```

A link in any output names a record or a container and nothing else. `open` says which Composition
shows it: `byAnchorType` for a container whose anchor has that Type, else `container`; `record` for a
record. All three are named, so opening a link is never a viewer's guess.
- A caller may still render any Composition on any container.

The manifest is repository configuration, above both layers, so it may name both. A container does not
name a Composition (layer rule 5).

### B7. Root

`manifest.rootContainerId` names the root. The root has no `home`. Setting the root checks that.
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
| The root has a `home`; an anchor that is not a top-level entry of its own container | Error |
| Two sections with one id in a Composition | Error |
| A name that does not resolve (View, Type, relation, Composition, container) | Error |
| Two containers with one name in one home, or two detached containers with one name | Error |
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
               "as": "full",
               "heading": { "field": "<title field id>", "else": "identity",
                            "hideWhenSameAsSectionTitle": true },
               "empty": { "section": "hide" } }
}
```

### C1. select (Fire)

| Parameter | Values | Default | Meaning |
|---|---|---|---|
| `items` | `records`, `containers` | none, required | What the section lists. |
| `scope` | for records: `entries`, `tree`, `repository`, `given`. For containers: `unplaced`, `detached`. | none, required | `entries`: the rendered container's own entries. `tree`: `scope(C)`. `given`: the one record passed to the render. `unplaced`: the containers whose home is the rendered container and that have no position in it. `detached`: every container with no home, apart from the root. |
| `where` | a record filter (part L) | match all | Records only. |

- `select` gives the **starting items**: the top level of the section.
- With scope `entries` and a nest list that contains `outline`, the starting records are the top-level
  entries. Otherwise every entry is a starting record.
- A container section lists only what the outline cannot show: unplaced and detached containers. A
  placed container is reached through its anchor, by `inside`, and in no other way. A container item
  is a link: its title, its description, and where it opens (part E). A container section has no
  `where`, `nest`, View or heading.
- Every item a filter removes is counted in a diagnostic.
- `container-subset` and `discovery-query` become one thing: a scope and a filter.

### C2. order (Earth)

| Parameter | Values | Default | Meaning |
|---|---|---|---|
| `by` | `outline`, `field`, `sequence`, `type`, `title` | none, required | `outline`: entry order. `field`: by `fieldId`, compared as text, empty values first, ties by entry order. `sequence`: `precedes`, then creation time ([N+12]). `type`: by Type, then by heading. `title`: for containers. |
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
| `of` | `home`, `any` | Open an inside only in the container it lives in, or wherever the record is shown. Required. |
| `which` | `all`, or a container name | Which of the record's insides. `all` takes them in name order. Required. |
| `label` | `title`, `none` | With `title`, each inside is under a lead line that carries its container's title, as a `follow` has its lead line. With `none`, the entries follow one another. Required with `inline`. |
| `as` | `inline`, `link` | Show the inside's entries here, or one link row to it. Required. |
| `depth` | a number, `"all"` | How many levels of inside to open: an entry of an opened inside that has its own inside is opened too, by this same source, until the depth is used up. Required with `inline`. |
| `where`, `removed`, `order` | as above | Filter and order the inside's entries. `order` is required with `inline`. |
| `nest` | a nest list | Applies to every entry of the inside, beside the further levels `depth` opens. Required with `inline`; may be `[]`. |
| `alsoListed` | `nest-only`, `both` | See the rules below. Required with `inline`. |

**`follow`**

| Parameter | Values | Meaning |
|---|---|---|
| `relation`, `direction` | a relation type; `forward` or `inverse` | Both required. Both directions need two entries. |
| `depth` | a number, `"all"` | How many hops of this same relation to follow. Required. |
| `label` | text, or `"none"` | The group's lead line. Required. |
| `where`, `removed`, `order` | as above | Filter and order the targets. `order` is required. With `by: outline`, targets that are entries of the container being rendered take its entry order, and the others follow in sequence order. |
| `view` | a View id | Overrides the section's View for the targets. |
| `nest` | a nest list | What appears under each target, apart from further hops. Required; may be `[]`. |
| `alsoListed` | `nest-only`, `both` | See the rules below. Required. |

Rules for all sources:

- **Nothing is inherited.** A target or an inside entry gets the section's `present`, and only the
  nest list written in its own `nest`.
- **Reached twice under one record:** rendered once, by the first source in the list. A diagnostic
  names the second.
- **Listed and also reached:** a record can be in a list (the starting records, or the entries of an
  opened inside) and also be placed under another record of that list by a `follow` or an inline
  `inside`. `alsoListed`, required on those, says what happens. `both`: it renders in both places.
  `nest-only`: it renders only under that record, and the entries under it in the outline go with it.
  A record leaves its listed place only when the record it moves under is itself rendered. Where two
  listed records reach each other, the first in list order keeps its place.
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
| `as` | `full`, `link` | `full`: each record with its heading, fields and links. `link`: each record as one link row. Required. A navigation is a section printed with `link`. |
| `view.default` | a View id, or `baseline` | The View for a record with no entry in `byType`. Required. |
| `view.byType` | map of Type to View id or `baseline` | Per-type View. |
| `heading.field` | a field id | The heading field. Optional. |
| `heading.else` | `identity`, `none` | What a record gets when its Type does not carry `field`, or `field` is not set. Required. |
| `heading.inBody` | boolean, default `false` | Whether the heading field is also printed as a field row. |
| `heading.hideWhenSameAsSectionTitle` | boolean, required | Today's [N+38]. |
| `links` | a list of `{relation, direction, label}`, or `{all: true, limit: n}` | Label rows for related records, ordered by label and then by instance id. `all` shows every relation, in both directions, by its installed label. It shows at most `limit` rows per relation and direction, then a row with the count of the rest. It leaves out relations a `follow` in the same section already shows. |
| `places` | boolean, default `false` | Adds link rows to the record's inside and to each container that lists it. |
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

Unchanged: `themeRef`, `themeVariants`, `aiGuidance`, `exportConfig.format`, `tags`.

Removed: `containerType`, `navigationLinks` (no corpus uses it and the renderer never read it), the
section `order` number.

### C7. What the schema offers for each scope

The schema gives each scope only the choices that apply, so a wrong combination cannot be written.

| `items`, `scope` | `order.by` | nest sources |
|---|---|---|
| records, `entries` | `outline`, `field`, `sequence`, `type` | `outline`, `inside`, `follow` |
| records, `tree` or `repository` | `field`, `sequence`, `type` | `inside` with `of: any`, `follow` |
| records, `given` | none | `inside` with `of: any`, `follow` |
| containers, `unplaced` or `detached` | `title` | none; `present` holds only `empty.section` |
| the targets of a `follow` | `outline`, `field`, `sequence`, `type` | `inside` with `of: any`, `follow` |
| the entries of an `inside` | `outline`, `field`, `sequence`, `type` | `outline`, `inside`, `follow` |

One thing is left to render time: a section whose scope needs a container, rendered with none, is an
error.

### C8. The cases written out

| Case | `scope` | `order.by` | `nest` |
|---|---|---|---|
| A0 Browse | `entries` | `outline` | `[outline, inside of any as link]`, `links: all` with a limit; plus the sections of part E |
| A1 Flat list | `entries` | `field` | `[]` |
| A2 Ordered outline | `entries` | `outline` | `[outline]` |
| A3 Drill-down | `entries` | `outline` | `[outline, inside of home as link]`; each link opens that container as its own page |
| A4 Reused part | `entries` | `outline` | `[outline, follow uses forward depth 1, nest [inside of any as inline depth 1]]` |
| A5 Card index | `entries` | `outline` | `[]`, with `view.byType` giving each Type its card |
| A6 Mixed-type page | `entries` | `outline` | `[]`, with `view.byType` |
| A7 Query list | `repository` | `field` | `[]` |
| A8 Part-of document | `entries`, no section title | `outline` | `[follow contains forward depth all, order by outline]`, rendered on the root. Each Part is a level-2 heading with its sections below. This is how the spec document would be written new. The migration does not produce it (G3); re-authoring it is ordinary later work. |
| A9 Layered content | `entries` | `outline` | `[outline, follow about forward depth 1, nest [inside of any as inline depth 1]]` |
| A10 Navigation | `entries` | `outline` | `[outline, inside of home as inline depth all]`, with `present.as: link` (part E) |
| A11 Export | not a section | | Folders come from `home` and `name`. Each file is one record by its Type's View. The exporter states where it puts a record that has no single path. |
| A12 Several containers | a document with two parts (B6) | | Each part is an ordinary Composition on its own container. |
| A13 Neighbourhood | `given` | none | The core `record` page gives the centre, its relations and its places. Not yet expressible in full: see C9. |

A3 and A5 are one page seen two ways. A4 and A9 are one shape with different relations.

### C9. What the neighbourhood view still needs (A13)

A13 was added on 2026-11-29, after approval, at the owner's request. It tests the graph principle: a
record with many parents, shown from where it stands and not from a root. The data model already
allows it. A viewer draws it from the output tree of the `record` page.

| Around the record | Where it comes from |
|---|---|
| Children | The entries of its insides, and its forward `contains` targets |
| Parents | The anchors of the containers that list it, and its inverse `contains` sources |
| Other relations | Every relation that is not part-of |
| Siblings | The other entries of the containers that list it |

Three things are not yet expressible. They are section parameters and output, so they are settled in
RFC 2 and RFC 3, and they change no decision above.

1. **Siblings.** No parameter asks for the other entries of the containers that list a record.
2. **Part-of relations apart from the rest.** `links` and `follow` treat every relation alike. Relation
   types already carry a category. A filter by category would let a view put part-of relations above
   and below, and the others to the side.
3. **Two sources of children.** A record's children come from containers (its insides) and from
   relations (`contains`). A document shows them as two nest sources, one after the other. The
   neighbourhood view needs a stated rule for a record that is a child both ways.

The viewer itself is separate work after the flip.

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

New rule: **navigation is a document.** `manifest.navigation` names it. It is an ordinary Composition
on the root container whose section has `present.as: link`. It uses `select`, `order` and `nest` like
any other. What each link opens is the manifest's `open` (B6).

A viewer shows two things from the manifest, and nothing it works out for itself: the navigation, and
the list of documents.

**The core package ships four Compositions.**

| Composition | What it shows |
|---|---|
| `browse` | One container as a page. Its entries in outline order, each with heading, baseline fields and its relations as links. A link into every entry that has an inside (`inside of any as link`). Then "Also here": the unplaced containers whose home is this one. |
| `record` | One record as a page (`scope: given`): its fields, its relations as links, and `places`. |
| `navigation` | The home tree from the root, as links (A10). |
| `unfiled` | "Detached containers": every container with no home, apart from the root. "Unfiled records": every record that is an entry of no container, ordered by Type. |

Every behaviour in the four is a parameter of part C. Together they give every record and every
container in a valid repository a page that can be reached: through the navigation, or through the
`unfiled` document.

`unfiled` is the repository's to-do list. In today's corpora it would hold 161 records and 48
containers in muDemocracy, 319 and 34 in srs-programme, and every RFC and decision of the spec. Its
size per repository is a number the rollout reports (J3).

**No setup.** `srs repo init` and the migration both write `navigation`, `open`, and the documents
`browse` (on the root) and `unfiled`, all naming the core Compositions. A repository whose manifest
lacks them gets a validation warning, and a viewer says so and shows nothing in their place.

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
(J4, unit 5; K5).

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
| An anchor listed in several other containers (30) | If the root is a candidate, sets `home` to the root. Otherwise, if exactly one candidate has a home chain to the root, sets it to that one. Otherwise leaves it unset. | The choice, or detached with the candidates. |
| Two containers on one anchor | Nothing. A record may have several insides. | |
| A container with no anchor and no declared parent | Leaves `home` unset. | Detached. |
| A container with no `name` (most of them) | Derives one from the title, and adds a short id where two would clash in one home. | Each derived name. |
| Entries | Unchanged. | |

These rules run in rounds. Each round reads the homes as the round before left them, and the rounds
stop when one changes nothing, so the result does not depend on the order of the files. A home that
would close a loop is not set. A child declared by two parents is treated as having several
candidates.

Simulated on the two largest corpora:

| | muDemocracy | srs-programme |
|---|---|---|
| Homes set: declared / one candidate / chosen among several | 19 / 58 / 7 | 15 / 98 / 0 |
| Detached containers | 48 | 34 |
| Unplaced containers | 13 | 3 |
| Records in the navigation tree (today) | 1,340 (1,356) | 2,260 (2,368) |

They matter most in muDemocracy, whose root's anchor also anchors a second container that lists the
same seven areas. Without the rule that prefers the root, navigation from that root would reach 25
records. The figures above were simulated with an earlier form of that rule and are to be re-run in
unit 1. In srs-programme 20 containers have two or three candidates that all lead to the root.
They stay detached and leave the menu until someone chooses. Every one of them is still reached from
a page that lists its anchor, and from `unfiled`.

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
| `titleFieldId` (325 sections) | `heading`, plus the `contains` follow of C3, placed first in the nest list. Its `order` is the section's own (`outline` for arranged sections). `alsoListed` is `nest-only` for container sections and `both` for discovery sections, as today. It is written for every such section, whether or not its records have `contains` children today (about 45 do), so that the result does not depend on the repository and a child added later still shows. An author may delete it. |
| every migrated section | `heading.hideWhenSameAsSectionTitle: true`, as today |
| `containerScope: subtree` (conformance fixtures only) | `scope: entries`, nest `[outline, inside of home as inline depth all]` (difference 16) |
| Composition `depthOffset`, `rootTypeRefs` | `headingBase`, `appliesTo` |
| Composition title (today a fallback chain) | `title: container`; for a split Composition, G3 |
| no `titleFieldId` | `heading.else: identity`, `inBody: true`, as today |
| `renderViewId`, `typeDispatch` | `view.default`, `view.byType` (part D) |
| `relationsPresentation.include` | `present.links`; `directions: both` becomes two entries |
| `emptyBehavior` | `empty.fields`, the meaning the engine honours; `empty.section: hide` |
| `required` | `empty.section: placeholder` |
| section `order` | List order |

### G3. Container ids written into Compositions

164 sections name a container. The rule is mechanical and keeps every section title:

1. A Composition's sections are grouped into runs that name the same container. Sections that name no
   container join the run before them, or the run after them when they come first.
2. A Composition with one run keeps its id. Its container ids are removed, and a document pairs it
   with the container.
3. A Composition with several runs is split into one Composition per run. The first keeps the original
   id, and the others take ids derived from it. Each part has `title: none`. The original's title and
   preamble move to the document.
4. Each `renderedPresentations` entry becomes a document with the parts its Composition produced. A
   document records the Composition id it replaced, so an existing link to that Composition opens the
   document.

Each part keeps every other property of the original (`appliesTo`, `headingBase`, theme,
`exportConfig`, `aiGuidance`, tags), and the package lists the new ids.

Seven Compositions in the four corpora simulated have several runs, with 2 to 12 parts each. The
spec's own two documents become nine parts each. Their output changes only by difference 4, which
moves 8 headings in the spec. Re-authoring them in the shorter form of A8 is ordinary later work,
outside the rollout.

A package cannot ship a document. So a split package Composition's title and preamble live in the
manifest of each repository that uses it, and the package's next version carries the parts only.

The rule depends only on the Composition, so it gives the same result in every repository that
installs a package (J2). The documents are written only where the containers exist. A repository that
installed a package naming another repository's containers (14 sections in srs-programme) keeps the
parts and gets no document for them.

### G4. The closed list of differences

The comparison (J3) passes for a corpus when every difference belongs to a line here.

| # | Difference | Why |
|---|---|---|
| 1 | A missing View is a validation error, not a silent baseline. | Principle Air. |
| 2 | A discovery section with no scope renders the repository, even when a container is passed. | Today's narrowing depended on the caller. |
| 3 | A discovery section with explicit scope and no container is an error. | Today it renders the whole repository (srs-rust#1732). |
| 4 | Below the first level, `contains` children take the section's order, as the first level does today, not always the default rule. | One order per source. |
| 5 | A `contains` child removed by a type filter promotes its children at every level. | One rule everywhere. |
| 6 | A heading field that is carried but empty gives no heading; an ineligible field falls to `heading.else`. | One heading rule. |
| 7 | A View that today "does not fit" renders the rows it can, not the baseline. | Part D. |
| 8 | Navigation shows a container's entries in its own order and depth, only inside its home, and no longer merges them with `contains` children. | Part E. |
| 9 | Tier 0 notes appear in JSON. | One tree. |
| 10 | The JSON shape changes to the tree of part F. | One tree. Compared through a mapping (J3). |
| 11 | A container's scope follows `home`. It grows wherever a home is set and was not declared before, for export, for `find --container` and for membership tests. Each case is in the migration report. | B4. |
| 12 | Orphan entries and loops are validation errors, not repaired on load. | B9. |
| 13 | The document title comes from `title`, not from a five-step fallback. | C6. |
| 14 | A part that pointed at a container the repository does not have is in no document. | G3. |
| 15 | A record reached today only through `contains` from the navigation, and listed in no container, is reached through `unfiled`. A container with several possible homes leaves the menu until one is chosen. | Part E, G1. |
| 16 | A child container with no position is not rendered inline at the end of its parent. It is listed under "Also here". | No inferred placement. |

Any other difference means the design gains a parameter or this list gains a line. The owner decides.
The list lives in the rollout ledger, so adding a line does not reopen a frozen RFC.

One thing is not a difference and must hold: **reach**. Every record and container a reader can get
to from the navigation today has a page they can get to after.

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

Four, each sized for one review:

1. **Common capabilities.** Parts L and M: how things are named, filtered, scoped and walked, and
   where each property lives. The other three depend on it. Blueprints and Protocols adopt it when
   they are next revised.
2. **Container model.** Part B, G1.
3. **Section model.** Parts C, D, F, G2–G4.
4. **Documents, navigation and browsing.** B6, part E, the four core Compositions.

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

- The rules of G2 and G3 depend only on the Composition. So the migration transforms installed
  packages where they sit, and every repository gets the same result, with the same derived ids. This
  uses the registry's existing transform for bundles, and needs no way to fetch new packages.
- Each first-party package publishes the transform of its latest version as its next version,
  upstream. A check confirms that the published version equals the transform.
- The four core Compositions ship in a new core bundle, which is compiled into the engine as the core
  bundle is today.
- A third-party package is transformed the same way. Nothing is refused.
- A `.srsj` archive at revision 12 opens read-only, migrated in memory, offline, as archives do today.

### J3. The comparison

For each corpus, at a fixed commit, it renders every document and the navigation, in text and JSON:

- once with the pinned revision 12 build;
- once with the new engine on a migrated copy.

The clock is fixed and ties are ordered, so a second run gives no difference. JSON is compared after
mapping the old shape onto the tree.

The output is a **difference report** per corpus: every difference, with the document, the place in
it, and the G4 line it is put under. A person reviews the report and signs it. A difference under no
line is unexplained. The signed report is kept, and a later run must match it.

It reports four numbers per corpus: unexplained differences, which must be zero; unsigned differences,
which must be zero; reach, which must hold; and the size of `unfiled`, which is information. It runs in
CI from unit 1 and stays after the flip as the regression test for rendering.

### J4. Units

One at a time. Each ends merged. Main stays releasable on revision 12 until unit 7. The ledger is the
parent issue of the holon, in the srs repository. srs-programme holds a pointer to it and no copy.

| # | Unit | Done when |
|---|---|---|
| 0 | Revision 12 everywhere | Every corpus is at 12 and the release gate is green. (Blocked today by one bad date in a muDemocracy record.) |
| 1 | The comparison | It runs in CI over every corpus. With no new engine yet it compares the pinned build with itself and reports zero. It records today's reach. |
| 2 | The three RFCs | Reviewed, frozen, proposed. The owner ruling is recorded. |
| 3 | Schemas and spec text, staged | Under `docs/schema/staged/`. Not in force. |
| 4 | Engine, prepared. Six ledger rows, each merged on its own (K3): staged loading; the index and container operations; the renderer; the validator; the migration; the write guard. | No release calls the new modules. The comparison does. |
| 5 | Consumers, prepared | srs-web, srs-vscode and the spec repository's scripts read the new shapes when the engine reports revision 13, and today's shapes otherwise. First-party packages have their next versions staged. |
| 6 | Every corpus signed | For each corpus: migrated on a copy, 0 validation errors, difference report signed, reach holds. One ledger row each. |
| 7 | The flip | Engine: one change wires the new modules, bumps to 13 and moves the old renderer into the migration code, then one release. Then one PR per repository moving pin and data together, each with its migration report. Repositories served together by one relay move together. The spec repository's PR also promotes the staged schemas, accepts the three RFCs and folds them. Done when every row is done. |
| 8 | Clean-up | Old RFC texts marked, the 66 prior-text passages removed, superseded decisions linked, the consumers' revision 12 branches removed, the ledger closed. Each repository's detached and unplaced containers and its `unfiled` list are that repository's own work afterwards. They are warnings and block nothing. |

### J5. Rules

1. No RFC is opened before this document is approved.
2. Nothing takes effect before unit 7.
3. A unit is not started or it is merged.
4. Adding a unit, or a line to G4, is the owner's decision.
5. If the rollout stops at a unit boundary before 7, main works on revision 12 and the ledger says
   what is left.
6. **Rollback in unit 7:** a repository's PR is reverted and its pin returns to the last revision 12
   build, which is kept. Repositories served by one relay share a pin, so they roll back together. The migration is one-way, so a repository is not reverted after later
   commits; it is fixed forward.

### J6. The ledger's rows

srs spec; srs-context; srs-programme; clerk handbook; muDemocracy.org; semanticops.com (source and
examples); srs-web help; greenmans_creation; the-organization-context; livewyer-insight; the LTH
repositories; party-utility; the conformance fixtures; the gallery; the engine's test fixtures; and the
consumers srs-web and srs-vscode.

Old clones below revision 11 are out of scope. They migrate by the existing ladder when next opened.

---

## K. Implementation

Read from the engine at srs-rust `1c2f2250`, srs-web `9949130` and srs-vscode `073da23`.

### K1. Lookups

`home` and the anchor both sit on the child, so "the children of P" and "the container anchored on X"
are reverse lookups.

- **Today's cost.** The engine has no index. It answers both anchor questions by loading every
  container with all its entries. On srs-programme (148 containers, 3,837 entry files) that scan is
  about 7 ms of a 140 ms command. The rest is the catalog.
- **The index.** One map built from the container heads, which the store already reads one small file
  each: container to home, anchor and name, with the two reverse maps. It is one more field in the
  store's read memo, which is dropped on any write. That covers the CLI, the WASM binding and the MCP
  server with no new invalidation.
- **What gets slower.** Render reads only declared children today. It will read the index on every
  render. Scope becomes an index lookup where it was a subtree walk.
- **What RFC-034 wanted and loses.** A container's scope can no longer be computed from that container
  and its descendants alone. An export of P needs the index.

### K2. What crosses containers

The parent stores nothing about the child, so nothing is stored twice. These operations need a rule:

| Operation | Today | Rule |
|---|---|---|
| Delete a container that is a home | Rewrites the parents' child lists | Refused while it has children, unless the caller asks to detach them. |
| Delete a record that anchors a container | Refused | Unchanged. |
| Remove an entry that is a child's anchor (three operations can) | Not noticed | Allowed. The result carries a warning that the child is now unplaced. The result type gains a place for it. |
| Set `home` or `name` | No equivalent | The home exists, makes no loop, and the name is free in it. |
| Set the root | A pointer only | The new root has no `home`. The old root becomes detached. |
| Copy a container | The copy shares its children | The copy has the entries, no children and no `home`. It is detached, under a new name, until someone places it. |
| Create a container with a `home` | No equivalent | Checked as setting `home` is. |
| Git merge | Two parents adding one child both succeed | Two homes for one container conflict in one field of one file. A loop made by a merge is found at validation. |
| Additive merge between repositories | A new container waits for its children | A container whose home is absent arrives detached, with a warning. |
| Export a slice of P | Follows child lists | Follows `home` through the index. The slice's top container has its `home` removed. |
| Several repositories in one registry | No reference crosses | `home` is local to one repository. |

### K3. Size

| Where | What changes |
|---|---|
| Engine | About 1,900 lines in 96 files name the old model. `containerType` alone is set in 202 places. |
| Renderer | 4,746 lines apart from tests. About 2,900 change: projection 800, entries and recursion 870, selection 430, relations 325, the rest 475. About 1,800 lines of leaf formatting stay, and must first be made shareable. 229 tests, 13,000 lines, are rewritten or retired. |
| Loading | The engine cannot open a revision 13 repository at all today: its types refuse unknown fields, it validates against one schema set, and it refuses unknown revisions. Unit 5 starts with a staged way to load. |
| MCP, CLI, WASM | Tool inputs refuse unknown fields, so `containerType` and `childContainerIds` become errors for every caller. Two CLI flags go. 26 WASM exports touch containers, rendering or navigation. |
| srs-web | The client types; three readers of the output JSON; `sectionContainerId` in 11 files; `rootTypeRefs` in 8; the essay snapshot (K5). |
| srs-vscode | The tree view and four commands. |
| Spec scripts | Five, including the container-literal check and its allowlist, which are deleted. |

The six rows of unit 4 are: staged loading; the index and the container operations of K2; the
renderer; the validator; the migration; the write guard.

### K4. The migration

The registry supports what G1 and G2 need: rewriting containers, the manifest and Composition files
from the raw tree, derived ids, a transform for package bundles, and a result that can carry the
report. Three things are new:

- **Splitting one Composition into several files** and writing documents. No migration has done this.
- **Two renderers in one binary (D12).** A migration checks itself by rendering before and after. For
  this one the "before" side needs the old types and renderer, and "equal" becomes "equal apart from
  the signed report". The earlier migrations' checks need the old renderer too, for any old file
  climbing the ladder. So the old renderer is not deleted at the flip. It moves into the migration
  code and stays while revision 12 files can be opened. The WASM file is 8.6 MB today and will grow;
  the amount is to be measured in unit 4.
- **The cost of the check.** It renders every Composition on every container: about 3,600 renders for
  srs-programme, done twice.

### K5. Risks

1. **The MCP write guard.** A guarded session is confined to a container and its declared children.
   With `home` on the child, a session could enlarge a guarded scope, or leave it, by writing a
   different container. The guard must treat setting `home`, on create or update, as a write to both
   the old and the new home, and as an addition for a scope that allows only additions. Homes set by
   the migration enlarge guarded scopes; the migration report lists each scope that grew. This is its
   own row in unit 4.
2. **Callers of the MCP tools and the CLI.** The removed inputs become errors. Each error names the
   replacement, and the release notes list them.
3. **The essay snapshot in srs-web.** It builds a container whose children are existing containers
   that live elsewhere: essay, draft, comments, references. One home cannot say that. A document with
   several parts may be the right form. It needs a look at the data before RFC 3 is frozen.
4. **Consumers during the flip.** srs-web and srs-vscode read both shapes for the length of unit 7,
   chosen by the revision the engine reports. Those branches are removed in the clean-up.

---

## L. One way to identify things (D14)

An early query construct was removed because it had no consistent language. Since then filters have
grown back one case at a time. Records are filtered in five different forms today:

| Where | Form |
|---|---|
| `find`, discovery sections | `DiscoveryQuery`: one type, one tag, lifecycle in three forms, tier, text, field filters |
| Container sections | `typeFilter`: a list of `namespace/name` strings |
| `record list` | Type namespace and name, a container, one tag |
| The instance index | Tier and one tag |
| The tree resource | One type string, one relation type |

A Type is named three ways (an id, a namespace and name pair, a `namespace/name` string). Some tests
take one value and others a list. Exclusion exists for lifecycle states and inside field filters only.
"In this container" means different things in different places. Relations have a separate family of
filters with no shared form.

This design would have added more: a `where` on every nest source, a test for unfiled records, and a
filter by relation category. So it defines the filters once, for the whole system.

### L1. Naming one thing

| Thing | Named by |
|---|---|
| A record | Its instance id |
| A container | Its id; in a path, its `name` |
| A Type | By the reference kinds already decided (rfc-decision-c8704763): pinned (type id and version) where an exact version is meant, lineage (type id) otherwise. The `namespace/name` form is for display and is not stored. Compositions store name keys today, in 97 `typeDispatch` maps and 62 type filters, and the migration rewrites them. |
| A field | Its field id (RFC-053) |
| A relation type | Its `namespace/key` |

### L2. The record filter

One definition, used wherever records are filtered.

| Test | Matches a record when |
|---|---|
| `types` | Its Type is one of these |
| `tags` | It has one of these tags |
| `lifecycleStates` | Its state is one of these |
| `tier` | It is of this tier |
| `text` | Its content matches (today's `contentMatch`) |
| `fields` | Every field filter holds (RFC-056, unchanged) |
| `filed` | It is, or is not, an entry of some container |
| `not` | It does not match the record filter given here |

Two rules make it regular. Every test that takes values takes a list and matches any of them. Tests
are joined by "and", and exclusion is always written with `not`.

### L3. The relation filter

One definition, used wherever relations are chosen.

| Test | Matches a relation when |
|---|---|
| `types` | Its relation type is one of these |
| `categories` | Its relation type's category is one of these |
| `direction` | It is seen from the record as `forward` or `inverse` |
| `not` | It does not match the relation filter given here |

A `follow` names exactly one relation type and one direction, because it carries one connection.
`present.links`, the neighbourhood view (C9), `neighbours`, the tree and `relation list` take the
filter.

### L4. The container filter

| Test | Matches a container when |
|---|---|
| `anchorTypes` | Its anchor's Type is one of these |
| `tags` | It has one of these tags |
| `placed`, `detached` | It has, or lacks, a position; a home |
| `lists` | It lists this record |
| `not` | It does not match the container filter given here |

Used by `container list` and the tools. A section lists containers only through its two scopes (C1).

### L5. Scope is not a filter

A filter says which things match. A scope says where to look: one container's entries, its tree, the
repository. They are never mixed, so "in this container" has one meaning, set by the scope.

### L6. Where each is used

| Place | Today | Becomes |
|---|---|---|
| `select.where`, every nest source's `where` | `typeFilter`, `DiscoveryQuery`, or nothing | The record filter |
| `find`, `record list`, the tree resource, export slices | Four forms | The record filter, with a scope |
| `present.links`, `neighbours`, `relation list`, the tree | Four forms | The relation filter |
| `container list` | Its own | The container filter |

### L7. Implementation and migration

- Each filter is one schema definition and one matcher in the engine. The copy of `DiscoveryQuery`
  inside `composition.json`, and the script that keeps the copies equal, go.
- The migration rewrites every stored query: the single forms become lists, the three ways of naming
  a Type become one, `excludeLifecycleStates` becomes `not`, and `containerId` becomes a scope.
  No output changes.
- The inputs of `find` and the MCP tools change once, in the revision that already changes them (K5).
- It is part of RFC 2 and adds no rollout unit.

---

## M. The foundation: three axes in two contexts (D15)

**Status: a first reading.** It was written on 2026-11-29 after approval. It has not been reviewed, and
the orthogonality tests of the Synthetic Logic practice guide have not been run. RFC 1 tests it by
classifying every rule it touches.

### M1. Why this part exists

Compositions, Blueprints, Protocols, `find`, export and navigation each rebuilt the same capabilities,
because the capabilities were never named directly. A list of them would be one more analysis. The
charter already holds a complete lens, built by Foundational Synthesis: the Pattern Grid, four
elements by three levels. This part reads the capabilities from it.

### M2. The structure

It has the three levels of the markers work in muDemocracy (claim C-203):

1. **Axes.** Opposite cells of the grid form six axes.
2. **Poles.** The two cells of an axis. Each has a preference, "this over that".
3. **Motion.** What happens between the poles: which governs by default, and when the other does.

The six axes are three, each applied in two contexts. Opposite cells share a modality, and the charter
names what each modality means.

| The axis | Fire–Air context | Earth–Water context |
|---|---|---|
| **Cardinal:** where authority is anchored | Versioning ↔ Reference | Attribution ↔ Repository |
| **Fixed:** the stability core | Succession ↔ Conformance | Identity ↔ Assertion |
| **Mutable:** where change is legal | Description ↔ Governance | Containment ↔ Portability |

The two contexts are the two diagonals of the element lens (Internal ↔ External by Individual ↔
Collective). Fire–Air runs from the internal and individual to the external and collective: what is
done and what is stated. Earth–Water is the other diagonal: what a thing is and what it is joined to.

Rule, from the markers: nothing is added as a single item. A capability that fits no pole is a pole
misnamed, or a reason to deepen an axis.

### M3. The six, with what this design found on each

| Axis | Poles and their preferences | In the system | Motion |
|---|---|---|---|
| Versioning ↔ Reference | Increment over edit. Declared strength over convenient reach. | A definition's version. A pinned or lineage reference to it. | Semantic integrity over practical expression. Found: Compositions store name keys; the hidden recursion reached by convenience. |
| Attribution ↔ Repository | Stated over assumed. Catalog over circumstance. | Who made or set a thing. The manifest: documents, navigation, `open`. | Office over testimony; testimony fills gaps and is promoted only by verification. Found: "the first Composition in list order" was circumstance. A home the migration works out is testimony, and the owner's review of the report promotes it. |
| Succession ↔ Conformance | Successor over overwrite. One way over many. | Successors, supersession, lifecycles. Validity and completeness. | Reliability over renewal; renewal only as explicit supersession at a declared boundary. This is the rollout's shape: one flip. |
| Identity ↔ Assertion | Identifier over label. Statement over side-effect. | Ids. Relations and what is said of a record. | Evolution over continuity, until the first full public release. Found: "no hidden behaviour" is the Assertion preference. This work is the last large evolution before that release. |
| Description ↔ Governance | One name over many. Migration over drift. | Types, fields, Views, filters. Migrations and the rollout. | Shared coherence over local autonomy. Found: five filter forms, three ways to name a Type. "The system before the part" is this motion. |
| Containment ↔ Portability | Declaration over location. Preserve over recognize. | Containers, `home`, scope. Export, slices, packages. | Portability over possession. Found: nesting inferred from where an anchor sat. "A graph, not a tree" is this motion: the tree belongs to the export. |

### M4. Where the capabilities sit

| Capability | Where |
|---|---|
| Naming a thing | Identity (pole) |
| Pointing at a thing | Reference (pole) |
| Filter | Description (pole): a test of what a thing is said to be |
| Scope | Containment (pole) |
| Pairing a definition with content | Repository (pole), carried by an axis object: the document part |
| Valid and complete | Conformance (pole), in two forms: the thing in itself, and the thing in its context |
| Order | Not a pole. A property of an axis object: the entry of a record in a container |
| Walk | Not a pole. Motion: from a thing, along what is asserted of it, to other things |

### M5. Poles, axis objects, motion

A property belongs to a pole, to the object that sits between two poles, or to the motion.

| Poles | The axis object between them |
|---|---|
| Record, container | Outline entry |
| Record, record | Relation |
| Composition, container | Document part |
| Field, View | Field row |
| Type, Composition | A `byType` entry |

Several defects this design removes were one mistake: an axis property stored on a pole.

| Defect | The property | Stored on | Now |
|---|---|---|---|
| A Composition names a container | This template on that container | The Composition | The document part |
| `childContainerIds` | This container in that one | The parent | See below |
| A section's `order` number | Position among sections | The section | Position in the list |
| A placement value (a module's minutes in one session) | A property of the use | The reused part | The relation or the entry |

`home` is the one case kept on a pole on purpose. It describes an axis, and it is stored on the child
so that one home is a matter of shape. Position stays on the axis object, the parent's entry for the
anchor. K2 lists what follows from the relationship being in two places.

### M6. What is thin or missing

Laid on the grid, this design is full on Earth and Air and thin elsewhere. The practice guide reads a
thin row or column as something not yet found. RFC 1 answers these:

| Cell | The question the design does not yet answer |
|---|---|
| Versioning | How are a container, a Composition and a document versioned? The migration splits Compositions and gives no version rule. |
| Succession | What is the successor of a container, or of a document? Records have successors; containers do not. |
| Governance | Which changes to a container or a document need a migration, and which are ordinary edits? |
| Attribution | Who is recorded as having set a `home`, by hand or by migration? |
| Portability | What must an export preserve of `home`, insides and documents, and what may it only recognize? |

T3 gives the same result from a second lens. Almost everything the design names is on the input side
(find, read, select) and the settled side. The write operations of K2 were added by the
implementation study, as engineering. They are a third of the system and belong in RFC 1.

### M7. The check for the same form at every level

Each capability is checked twice: one definition, and the same form wherever it appears.

| Capability | Levels where it appears | Same form today? |
|---|---|---|
| Order | Sections, field rows in a View (RFC-041 `order` numbers), Protocol stages, outline entries | No: three use numbers, one uses position |
| Empty | A section, a field | Split by this design; to be written alike |
| Filter | Records, fields within a record, relations, containers | Made alike by part L |
| Valid and complete | A field value, a record, a relation type, a Blueprint | No: RFC-048 covers one, in draft |

---

## Open question

Settled in RFC 1, and it does not block the rollout.

**`identityInstanceId`.** It equals the anchor in 241 of 269 containers that set it. Should it stay a
separate pointer, or become the anchor except at the root?

## Evidence

- Coherence review and rulings: srs-programme finding a0051778, vignette 383a2928.
- Census of 27 corpora, 176 Compositions, 362 sections; edge counts and the migration simulated on
  four corpora:
  `/tmp/claude-1000/-home-greenman-dev-lth/99f6b6d6-8bfe-4295-95be-dc53ff347070/scratchpad/census/`,
  and `edges.py` and `rv_*.py` beside it.
- Five review rounds and an implementation study. Blocking findings: 12 on draft 1, 4 on draft 2, 3
  on draft 3, 2 on draft 4. This draft answers those and has not been reviewed itself.
- Bugs filed: srs-rust#1732, srs-rust#1733, srs#1058.
- Engine: `render_service.rs:3043` (the hidden switch), `repository_navigation_service.rs`,
  `tree_service.rs:364`, `migration_registry_service.rs`.
