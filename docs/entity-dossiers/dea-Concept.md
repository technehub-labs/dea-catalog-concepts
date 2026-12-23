# Entity dossier — dea:Concept

## Definition (from the metamodel)

An enterprise-level concept definition that anchors shared vocabulary across catalogues (entity-system layout; vocabulary target-resolution chain CR-CON-05/06).

## Use (consumption contract)

- Schema: `dea-metamodel/schemas/entities/concept.json` (metamodel projection vendored in `schemas/`).
- Authoritative declarations are record-per-file YAML documents under `entities/concepts/*.yaml`; the entity-system registry governs discovery and validation.
- Consumers reference the canonical `id` and pin this catalogue to an immutable Git revision. Reconciliation and target-index files are not Concept declarations.
- Admission is evidenced by an owner-governed change request in `provenance.change_history`; `lifecycle.status` governs referenceability after admission.
- See [Concept Catalogue Reference Contract](../governance/concept-catalogue-reference-contract.md) for lifecycle, admission and CR-024 semantics.

## Material resources

- Metamodel schema: `dea-metamodel/schemas/entities/concept.json`.
- Storage layout: `dea-metaframework/docs/entity-storage-layout.md` (shard rule + path integrity).
- Catalogue change requests: `change-requests/` (admission and vocabulary changes).
- Cross-catalogue reference policy: [CR-024 Concept Catalogue Adoption Contract](../../change-requests/CR-CON-08-cr024-concept-adoption.md).

## Grounding and admission

Concept records are introduced and changed through owner-governed catalogue change requests. Each record carries `provenance.change_history` entries identifying the CR, date and change. The change request is the durable evidence for the admission or modification; it is not a second record-level admission state.

The lifecycle state machine in `reconciliation/entity-system-registry.yaml` governs subsequent transitions. In particular, only `active` Concepts are eligible for new cross-catalogue references, subject to relationship and scope constraints. Deprecated and retired records remain available for historical resolution at immutable snapshots, but are not eligible for new references.

The catalogue-level status in `metamodel-pointer.yaml` is independent of individual record lifecycle and remains `proposed`. Active records do not, by themselves, promote the catalogue or authorise production consumption.
