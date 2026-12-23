# Concept Catalogue Reference Contract

| Field | Value |
|---|---|
| Catalogue | `technehub-labs/dea-catalog-concepts` |
| Canonical catalogue entity | `dea:entity-concept` (`CON`) |
| Model basis | OpenDEAM `v0.4.0`, ADR-0004 |
| Owner confirmation | Emmanuel A. Otchere |
| Confirmation date | 2026-12-23 |
| Evidence | [CR-024 adoption issue #11](https://github.com/technehub-labs/dea-catalog-concepts/issues/11) and [CR-CON-08](../../change-requests/CR-CON-08-cr024-concept-adoption.md) |

## 1. Authoritative declaration surface

The authoritative Concept instance declarations are the record-per-file YAML documents under:

```
entities/concepts/*.yaml
```

The repository's entity-system registry discovers governed entity records through `entities/**/*.yaml`; the Concept profile is the only declared entity profile in this catalogue. The current tree contains no second Concept declaration surface. Reconciliation snapshots, target indexes, dossiers, change requests, generated reports and documentation are not entity declarations and SHALL NOT be scanned as Concept targets.

The record envelope is governed by `reconciliation/entity-system-registry.yaml`. Its Concept profile requires `id`, `type`, `name`, `definition`, `lifecycle` and `provenance`.

## 2. Canonical identity

- The canonical identifier field is `id`.
- The canonical identifier pattern is `^dea:concept-[a-z0-9-]+$`.
- Identifiers are owned by this catalogue and are resolved against the exact immutable catalogue snapshot declared by the consumer.
- A file name is a storage locator, not the entity identity. Consumers MUST reference the value of `id`.
- The catalogue does not publish reverse references to consuming artefacts.

## 3. Lifecycle authority and transition semantics

The authoritative individual-record lifecycle field is `lifecycle.status`. The allowed values and transition table are those declared in `reconciliation/entity-system-registry.yaml`:

| Status | Meaning for catalogue reference use |
|---|---|
| `proposed` | Proposed record; not eligible for new references. |
| `planned` | Planned definition; not eligible for new references. |
| `scaffold` | Structurally established but not yet active; not eligible for new references. |
| `active` | Active Concept; eligible for new references, subject to scope and relationship constraints. |
| `deprecated` | Retained for continuity and historical resolution; not eligible for new references. Existing uses require continued-use assessment and migration planning. |
| `retired` | Terminal state; not eligible for new references. Historical references remain resolvable against snapshots in which the record existed and was permitted. |

The governed transition table is:

- `proposed -> planned`
- `planned -> scaffold`
- `scaffold -> active`
- `active -> deprecated`
- `deprecated -> retired` or `deprecated -> active`
- `retired` has no outgoing transition.

No consumer may override the lifecycle state recorded by the owning catalogue. A later lifecycle change does not rewrite the result of historical resolution against an earlier immutable pin; it may trigger XREF-002, XREF-003 or XREF-004 continued-use revalidation under CR-024 and CR-025 / EGV-013.

## 4. Admission is distinct from lifecycle

This catalogue has **no separate record-level admission field or parallel admission index**. The authoritative admission act is the owner-governed change that introduces or changes a Concept record, evidenced in `provenance.change_history` by its `cr`, `date` and `change` fields. The lifecycle state then governs whether the record may be referenced.

The existing pilot admission precedent in CR-CON-03 admits the Customer and Order pilot records directly at `active`, with provenance recording the admission change. Later vocabulary additions likewise carry change-request provenance. This is not a second machine-readable admission state and MUST NOT be interpreted as one.

Accordingly, the CR-024 adapter SHALL configure no separate admission field. Referenceability is determined from the record's authoritative `lifecycle.status` at the pinned revision. An active lifecycle state is necessary for a new reference; the consumer must still respect catalogue ownership, identity scope and relationship constraints.

## 5. Catalogue-level status

The catalogue pointer currently declares `catalog.status: proposed`. This is a catalogue-level promotion state and MUST NOT be conflated with the lifecycle of an individual Concept record.

The current repository state is not a published, production-approved catalogue release. The main-branch revision observed when this decision was prepared is:

- Version label: `unreleased`
- Immutable Git revision: `dad90eb800dafc138767f58872dabaf3e73eb1ff`

This SHA identifies an immutable observed repository state; it is not represented as a release tag or as approval for production consumption. A consumer may record it as a reproducibility baseline only where its governance policy permits an unreleased proposed catalogue. No production pin is authorised by this document.

A consumer manifest MUST use full 40-character commit SHAs for both historical and current snapshots. The version label does not replace the SHA. Historical and current views remain distinct even if they temporarily resolve to the same commit.

## 6. Validation and runtime boundary

CR-024 validation is performed during authoring, CI or governance review against immutable snapshots. It MUST:

1. resolve `id` from the authoritative declaration surface;
2. evaluate `lifecycle.status` as recorded at the pinned revision;
3. apply the lifecycle/referenceability mapping above;
4. preserve the difference between historical resolution and current continued-use assessment; and
5. avoid reverse-reference writes to this catalogue.

Deployed runtimes MUST NOT perform live catalogue lookups or depend on this repository being available.

## 7. Change control

Changes to the declaration pattern, identifier field or pattern, lifecycle vocabulary, transition table, referenceability mapping, admission semantics or release policy require an owner-governed change request in this repository and corresponding evidence update in the CR-024 adoption register. The central validator may enforce the contract but does not own or redefine it.
