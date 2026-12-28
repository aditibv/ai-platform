# Design decisions — Project 1

Format for each: **Context** · Options considered · **Decision** · **Why** · **Trade-off** · Date

---

## D-000: Cluster shape and Kubernetes version
**Date:** 2026-12-16
**Context:** Local kind cluster on a 16 GB MacBook (Apple Silicon); 8 GB given to the OrbStack VM.
The cluster must simulate separate node pools for platform components and model serving.
**Options considered:**
- Kubernetes v1.37.0 (newest image in kind v0.33.0) vs v1.36.4 (one version older)
- 1 control plane + 2 workers vs 1 + 3 workers vs 3 control planes (HA)
**Decision:** Kubernetes v1.37.0, pinned by image digest; 1 control plane + 2 workers
(`ai-worker` = `pool=system`, `ai-worker2` = `pool=inference`).
**Why:** Two workers is the smallest shape that gives two node pools; each extra node costs
roughly 0.5–1 GB of the 8 GB budget, which is needed for the model and monitoring later.
Pinning the digest makes rebuilds reproducible.
**Trade-off:** No control-plane high availability. All nodes share one VM's CPU and memory,
so pool isolation is logical, not physical. Compatibility of v1.37 with Argo CD and KEDA
is not yet verified; revisit before installing them (week 3).

---

## D-001: Keeping the inference node dedicated
**Date:** 2026-12-16
**Context:** The label `pool=inference` and a nodeSelector pull the model pod onto `ai-worker2`,
but nothing keeps other pods off it. The pod list shows system pods (e.g. CoreDNS) can be
scheduled there and compete with the model for memory.
**Options considered:**
1. Label + nodeSelector only
2. Taint `ai-worker2` (e.g. `dedicated=inference:NoSchedule`) + toleration on the model pod
**Decision:** Option 2, implemented in week 2 together with the Helm chart.
**Why:** A nodeSelector attracts pods; only a taint repels others. Production GPU node pools
use the same pattern so expensive nodes run only the workloads meant for them.
**Trade-off:** All platform components (Argo CD, Prometheus, Grafana, KEDA) must then fit on
`ai-worker` alone. DaemonSets that must run on every node need a toleration too.

---

## D-002: Memory request and limit for llm-server (DECIDE 2)
**Date:** 2026-12-17
**Context:** Experiment: with `limits.memory: 512Mi` the pod was OOMKilled (exit 137) during
`load_model` and went into CrashLoopBackOff. With 1536Mi it runs. Measured from the container
cgroup: startup peak ~1,172 MiB (`memory.peak`), steady state ~712 MiB (`memory.current`).
The server defaulted to the model's full context: 4 slots, 32,768 tokens, unified KV cache.
**Options considered:**
- Limit: 1024Mi (below peak) / 1536Mi / 2048Mi
- Request: keep 256Mi / match steady state (~768Mi) / match peak
- Context: keep 32k default / reduce with `--ctx-size`
**Decision:** Limit 1536Mi; request 768Mi; keep the default context for now.
**Why:** The limit must cover the startup peak, not just steady state: 1536Mi gives ~31%
headroom over the measured 1,172 MiB. The request should reflect real steady usage so the
scheduler does not overpack the node; 256Mi was far below the 712 MiB actually used.
**Trade-off:** Headroom may be too small under heavy load, when all 4 slots fill the KV cache
with long prompts; re-measure during the week 5 load tests. Reducing context size would cut
KV-cache memory substantially but limits prompt length; decide once real usage is known.

---

## D-003: Where the model file lives (DECIDE 1)
**Date:** 2026-12-23
**Context:** The model downloads from Hugging Face on every container start (~8.5 s), because
it lives in the container's temporary filesystem. On 2026-12-23, after a restart, the pod could
not reach Hugging Face and failed repeatedly ("Could not establish connection" →
"failed to load model" → Error). The server cannot start without internet access.
**Options considered:**
1. Download on every start (current)
2. PersistentVolume: download once, keep it on disk (kind's local-path provisioner)
3. Init container that copies the model from an internal store into a shared volume
4. Bake the model into the container image
**Decision:** Option 2 (PersistentVolumeClaim mounted as the model cache) for this lab;
document option 3/4 as the approach for an air-gapped production environment.
**Why:** Removes the repeated download and the dependency on Hugging Face at every restart,
and makes startup faster and more predictable, which also helps autoscaling (new replicas
come up sooner). It is the simplest change that fixes the failure I observed.
**Trade-off:** A local-path volume is tied to one node, which is acceptable with a single
inference node but not with several. The first start still needs internet. A regulated
environment with no internet would need the model pre-loaded from an internal, verified
source (links to model signing in the supply-chain security project).


---

## D-004: Helm chart values — what is configurable (DECIDE 4)
**Date:** 2026-12-27
**Context:** The model server moved from a hand-written manifest to a hand-written Helm chart
(`charts/llm-server`). Each setting had to be either a value or fixed in the template.
**Options considered:** make almost everything configurable; keep almost everything fixed;
make configurable only what realistically changes between deployments.
**Decision:**
- Values: image (repository, tag, optional digest), model, replicas, memory request/limit,
  nodeSelector and tolerations, model cache size and storage class.
- Fixed: `--host 0.0.0.0`, port 8080, `--metrics`, `/health` probes, `Recreate` strategy.
**Why:** Image, model and memory change together whenever the model changes (D-002 showed
memory depends on the model). The server flags must agree with each other and with the probes
and Service, so making them configurable only adds ways to break the pod.
**Trade-off:** `replicaCount` will conflict with KEDA in week 5 (both would set replicas);
the chart will need to stop setting it once KEDA manages scaling.
**Result:** With the model cache volume (D-003), the model loads in 0.15 s after a pod restart
instead of downloading for ~8.5 s, and the server starts without internet access.