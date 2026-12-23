# CR-CON-08: CR-024 Concept Catalogue Adoption Contract

| Field | Value |
|---|---|
| CR | CR-CON-08 |
| Title | CR-024 Concept Catalogue Adoption Contract |
| Status | Proposed (this PR) |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| Date | 2026-12-23 |
| Related | dea-governance CR-024, CR-025 / EGV-013; OpenDEAM v0.4.0 ADR-0004; CR-CON-03 |

## 1. Purpose

Formally confirm the Concept catalogue's declaration adapter and referenceability semantics for the CR-024 cross-catalogue referential-integrity validator. This change records catalogue-owner decisions; it does not admit CR-024 or CR-025 / EGV-013, promote the catalogue from `proposed`, or authorise production consumption.

## 2. Owner decisions

1. **Authoritative records:** Concept declarations are record-per-file YAML under `entities/concepts/*.yaml`. The registry's discovery glob is `entities/**/*.yaml`; the Concept profile is the sole declared entity profile. Reconciliation indexes, target snapshots, dossiers and documentation are not target declarations.
2. **Identifier:** `id` is the canonical entity identifier, constrained by the registry pattern `^dea:concept-[a-z0-9-]+$`. File names are not identities.
3. **Lifecycle:** `lifecycle.status` is authoritative. The allowed states and transitions are exactly those in `reconciliation/entity-system-registry.yaml`: proposed, planned, scaffold, active, deprecated and retired. The reference-use interpretation is documented in [the Concept Catalogue Reference Contract](../docs/governance/concept-catalogue-reference-contract.md).
4. **Admission:** There is no separate record-level admission field or admission index. Admission is evidenced by the owner-governed change request in `provenance.change_history`; lifecycle status governs subsequent referenceability. The CR-024 adapter SHALL configure no separate admission field.
5. **Revision:** No published production release is declared. The immutable main revision observed for this confirmation is `9519b4198d80372219badd146927cfd170fa9d58`, labelled `unreleased`. It is a reproducibility baseline, not a production approval or release tag.

## 3. Lifecycle and referenceability

| Lifecycle | New reference | Existing historical reference |
|---|---|---|
| proposed | Prohibited | Resolve only if the pinned snapshot and declared usage policy permit it; otherwise XREF-003 |
| planned | Prohibited | Resolve only if the pinned snapshot and declared usage policy permit it; otherwise XREF-003 |
| scaffold | Prohibited | Resolve only if the pinned snapshot and declared usage policy permit it; otherwise XREF-003 |
| active | Permitted, subject to scope and relationship constraints | Permitted |
| deprecated | Prohibited for new references | Historical resolution preserved; continued use requires revalidation |
| retired | Prohibited | Historical resolution preserved only against a snapshot in which the reference was valid; current use is prohibited |

The lifecycle transition table remains owned by `reconciliation/entity-system-registry.yaml`. This CR does not alter that state machine.

## 4. Temporal and ownership constraints

- Historical references resolve against the exact immutable revision embedded in the consumer's pin.
- Later upstream changes do not retroactively invalidate rooted identity.
- Current-state differences trigger separate continued-use assessment under XREF-002, XREF-003 and XREF-004.
- References remain one-way and embedded; no catalogue back-reference register is introduced.
- Catalogue resolution is build/governance-time only; deployed runtimes do not query this catalogue.

## 5. Acceptance criteria

- [x] Authoritative declaration surface and identifier field confirmed by catalogue owner.
- [x] Lifecycle field, allowed states and transitions confirmed from the catalogue registry.
- [x] Separate admission field explicitly confirmed absent.
- [x] Referenceability and temporal semantics documented.
- [x] Current immutable repository revision recorded without representing it as a production release.
- [ ] CR-024 adoption register in `dea-governance` updated with this issue/CR evidence.
- [ ] Consumer pin manifest populated only when a consumer explicitly selects a permitted immutable baseline.
- [ ] PR merged and repository checks pass.

## 6. Evidence and status

Owner confirmation is recorded in [dea-catalog-concepts issue #11](https://github.com/technehub-labs/dea-catalog-concepts/issues/11). This CR and the linked contract are the durable catalogue-side evidence for the CR-024 adapter. The central adoption register and consumer pin manifest remain separate governance-repository actions.

The catalogue remains `proposed`; no production referenceability is implied merely by completion of this adapter confirmation.
