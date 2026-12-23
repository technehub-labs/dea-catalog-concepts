# CR-CON-09: CR-024 Business Capabilities and Business Objects Consumer Adoption

| Field | Value |
|---|---|
| CR | CR-CON-09 |
| Status | Proposed (this PR) |
| Owner | Emmanuel A. Otchere |
| Date | 2026-12-23 |
| Related | Central governance CR-024; CR-CON-04; CR-CON-05; CR-CON-06; CR-CON-08 |

## 1. Purpose

Adopt the owner-approved Business Capabilities and Business Objects immutable snapshots as target indexes for the existing Concept-owned `defines` relationships. This extends resolution of the existing one-way Concept → target relationships. It does not add target-side Concept references, reverse indexes, or new relationship records.

## 2. Owner-confirmed target declarations

### Business Capabilities

- Repository: `technehub-labs/dea-catalog-business-capabilities`
- Owner declaration: [issue #130](https://github.com/technehub-labs/dea-catalog-business-capabilities/issues/130), owner confirmation [comment](https://github.com/technehub-labs/dea-catalog-business-capabilities/issues/130#issuecomment-7984780771)
- Declaration: `entities/v1-alpha/*/capabilities-capability-*.yaml`
- Identity: `id`
- Lifecycle: `lifecycle_status`
- Admission field: none
- Bootstrap pin/current pair: `git-079b5a1a2b5cb9b02b9c6e203e1d500cf2243478` → `079b5a1a2b5cb9b02b9c6e203e1d500cf2243478`
- Canonical target population: 40 records; three candidate records are excluded from the target index.

### Business Objects

- Repository: `technehub-labs/dea-catalog-business-objects`
- Owner declaration: [issue #35](https://github.com/technehub-labs/dea-catalog-business-objects/issues/35), owner confirmation [comment](https://github.com/technehub-labs/dea-catalog-business-objects/issues/35#issuecomment-7984781500)
- Declaration: `entities/v1-alpha/*/objects-object-*.yaml`
- Identity: `id`
- Lifecycle: `lifecycle_status`; `current_state` and `state_history` are not the CR-024 lifecycle authority.
- Admission field: none
- Bootstrap pin/current pair: `git-66460446c7e250af303756ada53ccae35372c9ee` → `66460446c7e250af303756ada53ccae35372c9ee`
- Canonical target population: 74 records.

The `git-<full SHA>` labels are governance traceability labels, not published releases or semantic versions. Both target pairs are same-revision bootstrap baselines. Historical pins remain immutable; later current comparison pins require separate owner approval.

## 3. Consumer direction and scope

The authoritative relationship contract remains in `reconciliation/entity-system-registry.yaml`:

- source type: `Concept`
- relationship: `defines`
- allowed target scopes: Business Capabilities and Business Objects

Concept records own these outgoing edges. This CR does not add any relationship to a Business Capability or Business Object record and does not create a back-reference from either target catalogue.

## 4. Resolution and eligibility

`reconciliation/target-index.yaml` records each target catalogue's exact pinned and current revisions, canonical record identifiers and lifecycle states. The resolver checks each Concept-owned cross-catalogue edge against both snapshots. Only `lifecycle_status: active` is eligible for a new production reference; a resolvable non-active target produces XREF-003. Missing targets produce ES-006.

The current Concepts pilot edge to `capabilities:capability-customer-management-f3n8wb` resolves against both approved Business Capabilities snapshots. No production Concept → Business Object edge is fabricated; the Business Objects target is qualified and indexed for a future owner-governed Concept relationship when one exists.

## 5. Temporal and catalogue status boundaries

- The Concepts catalogue remains `proposed`; this consumer implementation does not promote it.
- The Concepts bootstrap pair remains `unreleased` at `dad90eb800dafc138767f58872dabaf3e73eb1ff`; the corrected contract statement identifies that approved baseline.
- The target catalogues' bootstrap labels are not release tags.
- Historical resolution is evaluated against the historical pin. Later upstream changes do not rewrite rooted identity; current differences trigger separate continued-use assessment under CR-024 XREF-002/003/004.
- No runtime catalogue lookup or catalogue back-reference is introduced.

## 6. Acceptance criteria

- [x] Business Capabilities owner declaration and same-revision immutable pair recorded.
- [x] Business Objects owner declaration and same-revision immutable pair recorded.
- [x] Target index contains canonical records only and preserves lifecycle state for both pinned/current views.
- [x] Resolver supports both declared target scopes and checks both immutable snapshots.
- [x] Non-active target lifecycle produces XREF-003.
- [x] Concepts contract and CR-CON-08 revision statements corrected to the approved `dad90eb...` baseline.
- [ ] Full Concepts workflow suite passes after merge.
- [ ] Central governance pin/adoption registers and acceptance evidence updated with consumer adoption evidence.

## 7. Explicit non-goals

- No reverse references or target-side adoption relation.
- No new Business Object relationship is invented.
- No promotion of Concepts from `proposed`.
- No current-pin advancement without a separate owner-approved revision.
- No authorization of non-active target records for new production references.
