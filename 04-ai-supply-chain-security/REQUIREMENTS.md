# Project 4 — Securing the AI Supply Chain: Requirements

## Use case
Model weights are code downloaded from strangers; pickle-format files can execute code when
loaded. Secure the platform from Projects 1–3 so only trusted workloads and verified models run,
and a compromised pod can do little damage.

## Skills and tools
Workload identity (OIDC, Vault, SPIFFE) · policy-as-code admission control · supply-chain security

## Functional requirements
- FR1: STRIDE threat model of the whole platform.
- FR2: SPIFFE/SPIRE identities; mTLS between gateway and model servers; unregistered pods rejected.
- FR3: Vault issues short-lived credentials; no static secrets anywhere.
- FR4: Container images and model artefacts signed in GitHub Actions (keyless cosign via OIDC).
- FR5: Kyverno admits only verified images/models; blocks privileged pods.
- FR6: Training pods have no internet egress (NetworkPolicy).
- FR7: Red-team demo: try to deploy a poisoned model; show each layer that stops it.

## Non-functional requirements
- NFR1: Policies tested in CI (kyverno CLI).
- NFR2: Runs free on kind.

## Done when
- [ ] Threat model + ADR published
- [ ] Recorded demo of the blocked poisoned model
- [ ] Before/after blast-radius table for a compromised pod

