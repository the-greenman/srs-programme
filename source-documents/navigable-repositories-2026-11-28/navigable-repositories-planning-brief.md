# Navigable repositories: planning brief

Planning brief, 2026-11-28. It manages the implementation that follows the research thread **Navigable repositories:
built from parts, drilled down, read where people already are** (container `41235445`, overview `851c6244`). It is
written so that the holon can be driven by agents once the owner has settled the decisions in the last section.

## The problem

> The problem here is that it's not currently possible to create a navigable SRS repo. I need to be able to build
> content from components, and create a sensible, drill down structure that can use and reuse the data.

> The goal is to have an established standard way that we can guide agents to build repositories. This is important
> for the third party ready and first time users. Srs-web is very difficult to use, so we cannot really build any
> generic browser until we get this right.

> I'm now beginning to engage with other people. The lth/hexium data is managed in a Obsidian repo. I need to begin to
> allow our work to replace it, but the first step is going to be able to create a version of a repo browsable in
> obsidian.

(Owner, 2026-11-28; vignettes in conversation container `0dedbfed`.)

The order matters: **the standard first, the browser after.** A generic browser can only be as good as the structure it
is given, and today an agent following our guide cannot produce a repository that composes reused parts, indexes its
folders, or opens in a tool a newcomer already knows.

## What exists

The audit (thread part 1) found most of the mechanism already built and unused:

| Capability | State | Where |
|---|---|---|
| Ordered outline with depth | Done | RFC-043, `ordering.source: arranged` |
| Per-type card Views in one section | Done | View `fieldViews` (omitted = hidden), section `typeDispatch` |
| Field filters on discovery sections | Done | RFC-056 (Accepted, implemented); srs-context afe5482d resolved |
| Record to its section container | Done | RFC-043 [R19] (`anchorInstanceId`) |
| A reused record renders in each place | Done | RFC-042 [R24] |
| Child folders as index entries | Done by convention | the anchor record is also a member of the parent (structure.md already says so) |
| OKF export | Partial | `srs render okf-bundle`: ignores compositions and arranged order, homes by walk order, misplaces nested folders, drops outside links |
| Following a relation to a part | Missing | only `contains` is followed, hard-coded (srs-context 2b82780b, 8ec35fce) |
| Links from a rendered record to its page | Missing | no identifier reaches a Theme template |
| Field filters and hiding on container-subset | Partial | hiding via Views works; filters only on discovery-query |
| A heading-only card | Missing | an empty View is refused |
| A stable file name separate from the title | Missing | Obsidian links by file name |
| Single home | Missing | design note f48d489f unspecified |

## What the prototype showed

`~/dev/lth/srs-obsidian-prototype` (local only; the vault holds personal details and is not published):

1. **Vault to SRS.** The LTH vault (46 notes, 11 folders) became a repository in five seconds through the pinned CLI:
   a container per folder anchored on its folder note, a typed record per note (area, page, person), a relation per
   wiki link. `repo validate`: 0 errors, 0 warnings.
2. **The index works today.** One `container-subset` section, arranged, with `typeDispatch` to three card Views,
   renders each folder as cards in the vault's own order; a person card shows the role, a page card the summary; a child
   folder appears as its folder note's card. No engine change.
3. **The OKF export is not an Obsidian vault.** It put a nested working group's pages at the bundle root, wrote a flat
   47-line index, named files `slug-id8.md`, and so broke every wiki link in the bodies.
4. **An Obsidian profile is about 200 lines of rules.** The prototype exporter (`export_obsidian.py`) writes the same
   folders and file names as the original vault, a folder note per folder with a generated card index, relations as
   link properties. Wiki links: 172, of which 12 unresolved, all explained: six attachments and four templates not
   imported, two already broken in the original (original vault: 88 links, 7 broken).
5. **Three new facts.** Obsidian resolves links by file name, so a record needs a stable name besides its title. A View
   must have at least one field, so a heading-only card needs a hidden field. Rendering a folder repeats its title,
   once as the section and once as the anchor's card.

The exporter's header states its rules (H1 home, N1 names, F1 folder note, P1 properties, B1 body, R1 root, O1 order);
they are the proposed specification for the engine profile.

## The shape of the answer

One structure, three readers, and a standard that produces it:

1. **The structure** is structure.md's tree (front door, areas, parts, records), plus two additions: **parts by
   reference** (a member that uses a part shows it in place, with its own placement values) and **cards** (each type's
   View decides what its index entry shows).
2. **The readers** all render that one structure: srs-web (through Compositions), the OKF and Obsidian exports (through
   the same Compositions and Views, so *export equals browse*), and agents (through navigation and the agent index).
3. **The standard** is structure.md and its checks, extended with the recipes for parts, cards, homes and export, and
   proven by a cold agent building a repository from it and by a newcomer opening the export.

## Domain and problems

Domain: Semantic records (`5f433971`). Personas: Writer / argument builder, Group / organisation, AI agent.

| Problem | Layer | Answered by |
|---|---|---|
| SP-119 A repository opened for the first time reads as a data dump | affirmed | Units A, C, F |
| SP-118 Nobody can say what a repository's navigation is meant to be | affirmed | Units C, F |
| SP-130 A first-time writer does not know what to do in the editor | affirmed | Units A, F |
| SP-20 A document cannot leave the editor and return | affirmed | Unit B (out), later unit (return) |
| SP-201 A document cannot be built from reusable parts without copying them | suggested | Unit D |
| SP-202 A group's knowledge cannot be read in the tools it already uses | suggested | Units A, B |
| SP-191 Drilling down gives a graph, not a path | suggested (protocol thread) | Unit D with protocol Unit D |

SP-201 and SP-202 are suggestions; affirming them is the owner's act (decision 9).

## The holon: units in delivery order

Each unit ends with something a person uses, and names the spec or engine work it pulls.

### Unit A. LTH in Obsidian, from SRS (prototype to pilot)

*Answers SP-202, SP-130. No engine change.*

- Make the importer and exporter reusable scripts (one vault in, one vault out), with the stable name and attachments
  (vault files become SRS attachments; links to them resolve).
- Hold LTH's repository where LTH's data lives (decision 8), never in a public SemanticOps repository.
- Agree with the vault's other maintainer which folder is generated and which is still hand-written during the
  transition.
- **Done when** the exported vault opens in Obsidian with no more unresolved links than the original, every folder has
  a folder note with its index, a re-run is identical, and one LTH member other than the owner has read it.

### Unit B. The Obsidian profile in the engine

*Answers SP-202; fixes srs-context finding 35362cd7.* srs-rust `okf_export_service`:

- Homes by the arranged outline (H1), stable names (N1), folder notes from the anchor record plus a card index built
  from the section's Views (F1), relations as link properties (P1), arranged order (O1), attachments copied, link
  closure for records outside the exported container (a stub file with title and summary).
- Profiles: `okf` (today's output, corrected) and `obsidian`; field filters and hiding per profile (participant,
  published) come with Unit D.
- **Done when** the engine's `obsidian` profile reproduces the prototype exporter's output on the LTH fixture (a golden
  test on a scrubbed copy), and the `okf` profile passes the same home and order tests.

### Unit C. Links and cards in Compositions

*Answers SP-118, SP-119.* Small spec changes, one RFC:

- An identifier placeholder in the record wrapper (`{{instance-id}}`), resolved by the caller: srs-web makes a route,
  the exports a file link, plain markdown an `srs://` address.
- A View may have no field views (a heading-only card).
- The anchor of a rendered folder is its lead, not a repeated card.
- srs-web renders a folder's index as cards with working links (the first piece of the generic reader).
- **Done when** the LTH folder-index composition renders with links in srs-web and in the export, and the muSrs
  Training container renders an index of its areas.

### Unit D. Parts by reference, and filters

*Answers SP-201, with SP-191.* One RFC:

- A section option that follows a named relation from each member to its target and renders the target (or the
  target's section container) in place, depth-limited, after the member's own fields. A path of relation types gives
  evidence drill-down. It answers RFC-050 Alt B: the edge is a declared relation; the anchor only resolves the target's
  container.
- `fieldFilters` (RFC-056) on container-subset and on followed targets, keeping arranged order.
- Shared with the protocol holon's Unit D (strata): strata name which path to drill; this unit is how a page drills it.
  One RFC serves both.
- Fixture: muDemocracy's Video 1 (its records must be written first; muDemocracy.org work).
- **Done when** Video 1 renders its six modules in running order with each module-use's own length and the module's
  components beneath, a participant composition hides facilitator notes and shows only participant components, and a
  published profile keeps only cleared examples.

### Unit E. One home per record

*Answers the export's need for one path per record.* Settled by decision 5. Proposed first step: the rule H1 written
into structure.md, and a `repo validate` advisory for a record that is a member of two containers neither of which
anchors it as a view. The directory-kind RFC (design note f48d489f) only if the advisory proves too weak.

### Unit F. The standard agents follow

*Answers SP-118, SP-119, SP-130.*

- structure.md gains: the card recipe (one card View per type, `typeDispatch`, no `titleFieldId` on index sections),
  the parts-by-reference recipe, the home rule, the stable name, and the export.
- New checks beside the twelve: **I1** every folder renders an index; **I2** every type in use has a card View;
  **E1** the Obsidian export opens with a folder note per folder; **E2** the export has no unresolved link the source
  did not have; **H1** every record has exactly one home.
- A blueprint or skill, "build a navigable repository", that an agent runs from a pile of documents (the LTH vault is
  the first test set; the muSrs training is the second).
- **Done when** a cold agent, given only the guide and a document set, builds a repository that passes all checks, and
  a first-time user opens its Obsidian export and finds a named page without help.

### Later

The generic browser in srs-web built on folder notes and cards (after F); round trip from Obsidian by `srs_id`
(SP-20's return half); live sync with the vault; computed values in sessions (start times, totals).

## Decisions to take in one session

Each has an exercise in Open exercises (`7cccba8c`), except 7 to 9. None is asked piecemeal.

1. **How a section follows a relation** (exercise `810f45b4`). Proposed: A, an option on an arranged container-subset
   section, because it keeps arranged order and placement values without touching `childContainerIds`.
2. **How a rendered record links to its page** (exercise `823b8a4d`). Proposed: A, an identifier placeholder resolved by
   the caller, because each reader addresses records differently and presentation stays in the Theme.
3. **How an index shows child folders** (exercise `29d232bd`). Proposed: no new mode. The prototype showed the existing
   convention (anchor record as a member of the parent) plus card Views is enough; Unit C only allows an empty View and
   stops the repeated title.
4. **Obsidian as a profile of the OKF export** (exercise `2e05a4c8`). Proposed: A, one exporter with profiles, because
   the folder, home and link logic is shared and the prototype differs only in names, links and folder notes.
5. **A record's home** (exercise `0513d407`). Proposed: A now (rule H1, written and advised by the validator), B only if
   that fails.
6. **Edits in Obsidian** (exercise `2d38f1e7`). Proposed: A, read-only first; watch what LTH members try to edit before
   designing the return.
7. **The stable name.** A record needs a name for its file that is not its title. Options: a core optional `name`
   field like the core `title`; a per-type field; derive it from the title and freeze it at first export. Proposed: a
   core optional field, because every exporter and every reader with paths needs the same thing.
8. **Where LTH's repository and tooling live.** Proposed: LTH's repository on the Hexium host beside the vault
   (private, the group's own), the importer and exporter in srs-lab until Unit B absorbs them; only scrubbed fixtures
   enter public repositories. Needs the vault's other maintainer.
9. **The holon's place and the problems.** Proposed: one parent issue `Unit (in progress): Navigable repositories`
   under semanticops.com#31 (Third-party ready), with the units as sub-issues in the order above; affirm SP-201 and
   SP-202; Unit D shared with the protocol holon (semanticops.com#72) rather than duplicated.

## Measures

| Measure | Now | Target |
|---|---|---|
| Unresolved links, exported vault versus original | 12 vs 7 (prototype; attachments and templates not imported) | equal (Unit A) |
| Engine export equals prototype on the fixture | no profile | golden test passes (Unit B) |
| Folders that render an index with links | 0 | every folder in LTH and the muSrs training (Unit C) |
| Sessions rendered from reused parts without copies | 0 | Video 1 (Unit D) |
| Records with more than one home | not measured | counted; 0 in new repositories (Unit E) |
| Cold agent builds a repository passing all checks | not run | passes (Unit F) |
| First-time user finds a named page in the export | not run | yes, unaided (Unit F) |

## Risks

- **Privacy.** The vault names people and their roles. Only counts and scrubbed fixtures leave the LTH host; the
  prototype stays local.
- **Two masters during transition.** The vault stays the master until LTH agrees otherwise; the export is a view of the
  repository, and nobody edits the generated folders by hand. Loomio remains the group's formal decision record.
- **Building the browser early.** The temptation is to fix srs-web's reading first. The owner's order is the standard
  first; srs-web gains only what Unit C needs.
- **Over-specifying.** Units C and D are two RFCs; keep the home rule out of the spec until Unit E's advisory has been
  tried.
- **The protocol holon overlaps.** Strata and parts by reference both touch drill-down. One RFC for Unit D, owned by
  whichever holon reaches it first, cited by the other.
