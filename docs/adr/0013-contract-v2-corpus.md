# ADR-0013 — Cut `contract-v2`: the 18-scenario corpus

- **Status:** Accepted
- **Date:** 2026-07-30

## Context

[ADR-0012](0012-freeze-contract-v1.md) froze the vendored conformance corpus as
`contract-v1` (15 scenarios) for the 0.5.0 release, and set the rule that a new
scenario means a new contract version rather than an in-place edit.

The toolkit's corpus has since grown to 18. `firmware-update-success` and
`firmware-update-failure` landed in toolkit 0.4.3/0.4.4, and
`refused-authorization` in toolkit 0.4.5. None of the three was in the contract.

That gap turned out to matter. Three detection rules disagreed with the OCPP 1.6
specification here for as long as they did in the toolkit (#92, fixed in #93,
released in 0.5.4), and the harness stayed at 15/15 the whole time, because no
pinned fixture exercised a `FirmwareStatusNotification` status, a non-`Invalid`
`idTagInfo`, or any of the 22 connector-status transitions the old matrix flagged
wrongly. The contract was green while both implementations were wrong in the same
way, and later while they were wrong in *different* ways. Verifying #93 needed an
ad-hoc probe of 97 traces across both engines, which proves a point in time but
guards nothing afterwards.

The three missing scenarios land precisely on those blind spots.

## Decision

**Cut `contract-v2` (OCPP 1.6J): 18 scenarios, regenerated against toolkit
`0.4.5`.** The harness gate becomes 18/18, and `studio ci` reports 18 scenarios.

`contract-v2` is a **strict superset** of `contract-v1`. Regenerating all 18 from
the published toolkit 0.4.5 reproduces v1's 15 fixtures and goldens byte for byte;
every scenario v1 pinned, v2 pins identically, with three added. So this is an
additive widening of coverage, not a revision of anything previously asserted.

`contract-v1` is not kept side by side in the tree. ADR-0012's "never edited in
place" is satisfied by history: the `v0.5.4` tag's tree carries the v1 corpus, so
every released Studio stays pinned to a reproducible reference, which is the
consequence ADR-0012 named. Vendoring both versions at once would double the
embedded test data for no reachable consumer.

## Consequences

- The gate now covers the firmware statuses and the non-`Invalid` authorization
  refusals it previously never reached, so the class of divergence #92 describes
  is caught by CI rather than by someone reading the spec against two codebases.
- The corpus is still a **sample**, and the contract docs now say so. 18 scenarios
  do not cover the 81 ordered connector-status pairs, or most of the
  `AuthorizationStatus` and `FirmwareStatus` cross-products. The lesson from #92 is
  that a green harness is evidence, not proof; when a rule changes, widen the
  corpus.
- Regeneration is now expected to be a byte-identical no-op for existing files,
  which makes an unintended fixture change a visible signal rather than noise.
- This ADR refines ADR-0012's versioning half by cutting the next version under
  its rule; it does not supersede it, and ADR-0012 stands as the record of the v1
  freeze.
- It does not answer #94, which asks whether a rule correction that leaves every
  golden matching needs a version bump at all. "A new scenario" is named
  explicitly by ADR-0012, so this cut is the unambiguous case; the ambiguous one
  stays open.
