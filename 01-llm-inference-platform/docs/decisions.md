# Design decisions — Project 1

## D-000: Cluster shape and Kubernetes version
**Date:** 2026-12-16
**Context:** Local kind cluster on a 16 GB Mac; 8 GB given to OrbStack.
**Options considered:**
- Kubernetes v1.37.0 (newest in kind v0.33.0) vs v1.36.4 (N-1)
- 1 control plane + 2 workers vs + 3 workers vs 3 control planes (HA)
**Decision:**
**Why:**
**Trade-off:**

## D-001: Keeping the inference node dedicated
**Date:** 2026-12-16
**Context:** A label + nodeSelector pulls the model pod onto ai-worker2 but doesn't keep other pods off it.
**Options considered:**
1. Label + nodeSelector only
2. Taint ai-worker2 + toleration on the model pod
**Decision:**
**Why:**
**Trade-off:**

