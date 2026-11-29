# SRS clean-up inventory: summary

114 items, each listed once. Detail: `inventory.md`, `inventory.json`.

## Counts

- Phase: BEFORE 24, R13 39, R14 16, AFTER 35.
- Kind: form 29, gap 21, error 18, contract 17, process 13, placement 6, data 5, strength 5.
- Repository: spec 29, engine 33, srs-web 2, corpora 5, several 45.
- Size: S 44, M 39, L 31. Breaking 49; needing a migration 32.

## Owner questions

1. C-038, C-039 (srs-rust#1732, #1733): fix on revision 12, or land as approved differences? The inputs disagree.
2. C-013: implement RFC-055 now (it can change the baseline), or at revision 14?
3. C-024: does carry-unknown reach container entry files?
4. C-008: which of M6's five questions must revision 13 answer?
5. C-061, C-062: does a container have a version; who is recorded as setting a home?
6. C-050, C-054: the fate of `Container.namespace` and `identityInstanceId`.
7. C-003: correct RFC-050's Draft label now, or at the flip?
8. C-007: is part M adopted into the compass as read, or after its tests?
9. C-022: decisions superseded by edge only: add the state?
10. C-066, C-078: does 2a1e1590 forbid every same-version definition edit; may a Field version change its contract (srs#1030)?
11. C-073, C-077: does the inline lifecycle form go; is the `dependencyRefs` rename still pending?
12. C-080: what counts as another user depending on the spec, who declares it, where is it recorded?
13. C-081, C-109: has the return trigger for transition history fired; is in-place record editing the norm?
14. C-093, C-094, C-110: which gaps, unused capabilities and unscheduled multi-form capabilities are acted on before release?

## BEFORE: dependency order

1. Measure first: C-006, C-023 (the registers), C-012 (fixtures).
2. Independent, any order: C-001 to C-005, C-009, C-010, C-013 to C-022.
3. Then C-007 (after C-001), C-011 (after C-010), C-024 (after C-014).
4. Last C-008 (after C-007); RFC 1 waits on it.

## Judged not clean-up

- Rollout units 0 to 7: the ledger owns them.
- As ruled: field-name keys (RFC-039), reserved directory roots (RFC-038), the registry outside repositories (RFC-049).
- The revision-0 Field reader: it is the migration ladder.
- Hinges and mirrors: observations, carried by C-007.

## Did not reproduce

- The label ladder has a spec rule: RFC-020 [N+36] (C-031).
- Same-version definition edits that break records are refused since srs-rust#1484 (C-066).
- `dependencyRefs` and `packageDependencies` carry different content (C-077).
- "Two of four fixture sets": the spec repository runs the other two against the pinned CLI (C-012).
- "80 of 82 exclusions cite closed issues": srs#590 is closed. Dropped.
- "Every corpus is at 11": the spec corpus is at 12 since srs#1059.
- Design K3's "refuses unknown revisions" does not hold at the manifest gate (C-011).

## Could not verify

C-005, C-015 to C-018, C-033, C-037 to C-041, C-059, C-064, C-065, C-067, C-068, C-097, C-098, C-100, C-102; all corpus counts; anything in srs-web and srs-vscode.
