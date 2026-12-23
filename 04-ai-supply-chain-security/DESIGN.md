# Project 4 — AI Supply-Chain Security: Design

## Trust layers
```
GitHub Actions (OIDC) ──► cosign sign image + model ──► registry / model store
admission: Kyverno verifies signatures, blocks privileged pods
runtime:   SPIRE issues identities ──► mTLS gateway ⇄ model servers
secrets:   Vault (short-lived credentials via Kubernetes or JWT-SVID auth)
network:   NetworkPolicy default-deny egress for training pods
```

## Decisions to make
- **DECIDE 1:** Trust domain name and how workloads are attested (which selectors).
- **DECIDE 2:** mTLS through Envoy sidecars or directly in the Go gateway (go-spiffe)?
- **DECIDE 3:** How to sign and verify a model file, not just a container image.
- **DECIDE 4:** Policy failure mode: block or audit-only first? How do you roll out safely?
- **DECIDE 5:** safetensors-only rule: enforce at admission, at download, or both?

## Known gotchas
- kind's default network plugin does **not** enforce NetworkPolicy — install Calico or Cilium first.
