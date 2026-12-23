# OpenDEA Concepts (dea-catalog-concepts)

> DEA catalogue for **Concepts** — OpenDEAM v0.4.0 (ADR-0004; renamed from `dea-catalog-glossary`, absorbs `dea-catalog-taxonomy`).

## Concept (`CON`)

- **Entity id:** `dea:entity-concept`
- **Allocation:** semantic-dimension (orthogonal allocator) · scope layers L1–L5
- **Catalogue status:** proposed

A canonical, definable unit of meaning (business term or classification node)
that other entities link to via `defined_by`. Merged from **Glossary Term** +
**Taxonomy Node** in v0.4.0 (ADR-0004 D2) — a queryable concept graph, not a
static glossary document. Not allocated to a layer/building block — it belongs
to the orthogonal semantic dimension.

## Relationships (from the OpenDEAM model)

- **CON → CAP** — defines (governance, 0..N:0..N)
- **CON → BO** — defines (governance, 0..N:0..N)

## Concept records

The authoritative Concept declarations are record-per-file YAML documents
under `entities/concepts/*.yaml`. The entity-system registry discovers
governed records through `entities/**/*.yaml`; its Concept profile requires
`id`, `type`, `name`, `definition`, `lifecycle` and `provenance`.

- `id` is the canonical cross-catalogue identity; file names are storage
  locators only.
- `lifecycle.status` is the authoritative individual-record lifecycle.
- Admission is evidenced by an owner-governed change request recorded in
  `provenance.change_history`; there is no separate admission field or index.
- `active` records may be referenced subject to scope and relationship
  constraints. `proposed`, `planned`, `scaffold`, `deprecated` and
  `retired` records are not eligible for new references.
- Deprecated and retired records remain part of historical resolution at
  immutable pins; later changes trigger separate continued-use assessment.

The complete lifecycle, transition, admission and cross-catalogue reference
contract is in
[Concept Catalogue Reference Contract](docs/governance/concept-catalogue-reference-contract.md).

## Allocation and conformance

This repo's `metamodel-pointer.yaml` is validated in CI against the pinned
OpenDEAM root model (`v0.4.0`) via the reusable
`validate-against-model.yml` workflow. Drift fails CI.

The entity-system registry and gate validate record identity, envelope,
relationships, lifecycle transitions and provenance. The per-type target
resolution gate checks cross-catalogue `defines` relationships against
committed target snapshots.

## Cross-catalogue consumption

Consumers reference Concept identifiers in their own artefacts and pin this
catalogue to an immutable Git revision. CR-024 validation is performed at
authoring/CI/governance time against that snapshot. The catalogue does not
maintain reverse references, and deployed runtimes do not resolve catalogue
references or depend on live catalogue availability.

The catalogue currently has status `proposed`; the existence of active
individual records does not promote the catalogue or authorise production
consumption. No published production release is declared.

## License

Apache 2.0 — see [LICENSE](./LICENSE) and [NOTICE](./NOTICE).
