# Navigable repositories: planning brief, revision 2

2026-11-28. Supersedes revision 1 (same folder) after the owner's ruling (vignette `230fe662`):

> Let's not obsess over okf. It's a test. Read only is fine. What we need at this time is a way to build a working tree
> with layered content. The stable name is handy. Let's leave out links in content for now.

## The goal

**A standard way for agents to build a working tree with layered content**, that a first-time user and a third party can
follow, and that any reader (srs-web, an agent, an Obsidian export) can open. The browser comes after the standard.

- **A working tree**: structure.md's tree of documents (front door, areas, parts, records). Every level with children is
  a document that anchors its own container. Every record has one home, and every node has a stable name.
- **Layered content**: each level shows itself in layers, and the reader opens one layer at a time.
  1. **The intro**: the level's own document (what this is, why it matters).
  2. **The index**: one card per child, in the level's own order, each card showing what its type's card View says
     (a course: title and intro; a persona: title, summary, favourite ice-cream).
  3. **The detail**: the child's own page, where it is again an intro, an index and detail.
  4. **Parts by reference**: where a page is made of reused parts (a session's modules, a module's components), the
     page shows each part in place, with the placement's own values, and doesn't copy it.

## Ruled

| | Ruling |
|---|---|
| Exports | A test of the tree, read-only. No engine OKF or Obsidian profile for now; the prototype exporter is the check |
| Links in content | Left out for now |
| Stable name | Wanted; its form is decided in Unit B |
| Edits from Obsidian | Not now (read-only) |

## What already works (prototype, 2026-11-28)

On the LTH vault taken into SRS (46 notes, 11 folders, valid): layers 1 to 3 render today with one arranged
container-subset section and a card View per type through `typeDispatch`. Child folders appear as cards through their
anchor records. The tree reads back as an Obsidian vault with the original's folders and file names once files are
named by a stable name.

## What is missing

- **Parts by reference** (layer 4): a section can't follow a relation from a member to the part it uses (SP-201).
- **Filters on the index**: `fieldFilters` on container-subset, so one tree gives a participant and a trainer view.
- **The stable name**: there's no field for it.
- **Small rendering gaps**: a View must have a field (no heading-only card), and a level repeats its title once as the
  section and once as the anchor's card.
- **One home**: no rule says which container is a record's home.
- **The recipe**: structure.md doesn't teach cards, layers, parts, names or homes, and has no checks for them.

## Units in delivery order

### Unit A. The tree recipe, on two real trees

*Answers SP-118, SP-119, SP-130. No engine change.*

- Write the recipe as a draft section of structure.md: the four layers, a card View per type, `typeDispatch` on an
  arranged section without `titleFieldId`, the anchor record as a member of its parent, one home, a stable name kept in
  a per-type field until Unit B.
- Apply it to the LTH tree (the prototype, made repeatable) and to muDemocracy's training area (its records must be
  written first: one course, one session, three modules with components).
- The check: `export_obsidian.py` as a read-only test that the tree reads as folders, folder notes and cards.
- **Done when** both trees render layers 1 to 3 in srs-web and in the export, and the draft recipe states every step an
  agent took.

### Unit B. Names and cards in the engine

*Small; one RFC.*

- A stable name: a core optional `name` field beside the core `title` (proposed), unique within its home container.
- A View may have no field views (a heading-only card).
- A rendered level shows its anchor as its intro, not again as a card.
- **Done when** the LTH tree uses the core name and the export needs no per-type field.

### Unit C. Parts by reference, and filters

*Answers SP-201, with SP-191; one RFC shared with the protocol holon's Unit D (strata).*

- A section option that follows a named relation from each member to the part it uses and renders the part (or the
  part's own container) in place, after the member's own fields, depth-limited. A relation path gives evidence
  drill-down.
- `fieldFilters` (RFC-056) on container-subset and on followed parts, keeping arranged order.
- **Done when** the training session renders its modules in running order with each placement's own length and the
  components beneath, and a participant composition hides facilitator notes.

### Unit D. One home

A written rule (a record's home is the first container that holds it in the root's outline, walked depth-first; an
anchor's home is the container it anchors) and a `repo validate` advisory for a record with two homes. A spec RFC
(directory-kind containers) only if the advisory proves too weak.

### Unit E. The standard, proven

- structure.md gains the recipe from Unit A, using the engine features from B to D.
- New checks beside the twelve: **I1** every level renders an index; **I2** every type in use has a card View; **N1**
  every node has a stable name, unique in its home; **H1** every record has one home; **T1** the tree reads back as
  folders and folder notes (the export check).
- A blueprint or skill, "build a working tree", that an agent runs from a pile of documents.
- **Done when** a cold agent, given only the guide and a document set, builds a tree that passes every check, and a
  first-time user finds a named page in it without help.

### Later

The generic browser in srs-web on the same layers; links in content; an engine export profile; edits from Obsidian.

## Decisions still open

1. **How a section follows a relation** (exercise `810f45b4`). Proposed: an option on an arranged container-subset
   section.
2. **Index of child folders** (exercise `29d232bd`). Proposed: no new mode; the existing anchor convention plus Unit B.
3. **The stable name's form** (exercise `6f98bf23`). Proposed: a core optional `name` field.
4. **A record's home** (exercise `0513d407`). Proposed: the written rule and an advisory (Unit D).
5. **Where LTH's tree lives.** Proposed: on the Hexium host, private; the scripts in srs-lab; only scrubbed fixtures in
   public repositories. Needs the vault's other maintainer.
6. **The holon's place.** Proposed: `Unit (in progress): A working tree with layered content` under semanticops.com#31,
   units A to E as sub-issues; Unit C shared with the protocol holon (#72); affirm SP-201 and SP-202.

## Measures

| Measure | Now | Target |
|---|---|---|
| Trees that render all four layers | 0 (layers 1 to 3 on LTH, prototype) | LTH and the training area |
| Sessions built from reused parts without copies | 0 | the training session (Unit C) |
| Nodes with a stable name | 0 (prototype uses a per-type field) | every node (Units B, E) |
| Records with more than one home | not measured | counted; 0 in new trees |
| Cold agent builds a tree that passes every check | not run | passes (Unit E) |
