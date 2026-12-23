# LLM Inference Platform with SLOs

A private, self-hosted LLM serving platform on Kubernetes: an open-weights model behind an
OpenAI-compatible API, on a dedicated inference node pool, sized from measured memory usage.
Observability, SLOs and autoscaling are being added week by week.

> **Status:** Week 1 of 6 — cluster and model serving working. See [Roadmap](#roadmap).

---

## Why this project exists

**The problem.** A regulated organisation (a bank, hospital or insurer) wants an AI assistant for
its staff, but its data cannot leave its own environment. Sending prompts to a hosted API is not
an option, so it has to run an open-source model itself.

Running the model is the easy part. Running it **reliably** is the hard part:

- LLM servers fail in ways ordinary web services don't — they run out of memory as context grows,
  and they queue requests long before CPU looks busy.
- "Is it fast enough?" needs a precise answer: time to first token (TTFT) and tokens per second,
  measured against agreed targets (SLOs).
- Scaling on CPU doesn't work for LLMs; the right signal is queued requests or KV-cache pressure.

This project builds the platform layer that answers those problems, using the same tools and
patterns that production inference teams use, on a laptop at zero cost.

## What it demonstrates

| Area | What's here |
|---|---|
| Kubernetes | Multi-node cluster with simulated node pools (`pool=system`, `pool=inference`), scheduling with nodeSelector, probes, resource requests and limits |
| Model serving | llama.cpp `llama-server` serving Qwen2.5-0.5B-Instruct (GGUF, Q4_K_M) through `/v1/chat/completions` |
| Capacity planning | Memory limits set from measured peak usage after a deliberate OOMKill experiment |
| Reproducibility | Pinned node image digest; cluster and workloads defined in Git |
| Decision records | Every design choice written down with options, reasoning and trade-offs ([`docs/decisions.md`](docs/decisions.md)) |
| Coming next | Helm, Argo CD GitOps, Prometheus/Grafana/OpenTelemetry, SLO burn-rate alerts, KEDA autoscaling, k6 load tests, vLLM on GPU |

## Architecture

**Today**
```
Mac (Apple Silicon) → OrbStack Linux VM → kind cluster (Kubernetes v1.37)
  ├─ ai-control-plane
  ├─ ai-worker    pool=system      (platform components, from week 3)
  └─ ai-worker2   pool=inference   llm-server pod (llama.cpp + Qwen2.5-0.5B)
                                       ▲
                       Service llm-server :8080 (ClusterIP)
```

**Target (end of week 6)**
```
GitHub repo ──► Argo CD (app-of-apps) ──► kind cluster
   pool=system:    Argo CD, Prometheus, Grafana, Alertmanager, OTel Collector, KEDA
   pool=inference: llm-server replicas, scaled by KEDA on queue depth  ◄── k6 load tests
```

## Quick start

Requires: OrbStack or Docker Desktop (8 GB RAM allocated), `kind`, `kubectl`.

```bash
# 1. Create the cluster (1 control plane + 2 labelled workers)
kind create cluster --config cluster/kind.yml --name ai
kubectl get nodes -L pool

# 2. Deploy the model server onto the inference node
kubectl apply -f apps/llm-server.yaml
kubectl get pods -o wide -w          # wait for 1/1 Running on ai-worker2

# 3. Talk to it
kubectl port-forward svc/llm-server 8080:8080
curl -s http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Explain Kubernetes in one sentence."}],"max_tokens":60}'

# Built-in chat UI: http://localhost:8080

# 4. Tear down
kind delete cluster --name ai
```

## Findings so far

Measured on a 16 GB Apple Silicon MacBook, 8 GB allocated to the container VM, CPU only.

**1. A 512Mi memory limit is OOMKilled during model load.**
The pod reached `Running`, then was killed by the kernel (exit 137) a few seconds into
`load_model`, and entered `CrashLoopBackOff`.

**2. Memory must be sized for startup peak, not steady state.**

| Measure (cgroup) | Value |
|---|---|
| Peak during startup (`memory.peak`) | ~1,172 MiB |
| Steady state, idle (`memory.current`) | ~712 MiB |
| Limit chosen for now | 1,536 MiB |

The startup peak includes the page cache from downloading and reading the model file. The server
also defaulted to the model's full 32,768-token context, which sizes the KV cache; context length
is a direct memory-vs-capability trade-off.

**3. The model is re-downloaded on every container restart** (~8.5 s each), because it lives in the
container's temporary filesystem. This drives the model-storage decision (PVC vs init container).

**4. Concurrency is fixed by server slots.** llama-server started with 4 slots; a 5th concurrent
request waits in a queue. Queue time adds directly to TTFT, which is why autoscaling will use
queue depth rather than CPU.

**5. Prompt caching distorts naive benchmarks.** Repeating the same prompt reused 35 of 36 prompt
tokens from cache, so load tests must use varied prompts.

**Baseline throughput:** ~5.8 tokens/sec generation (single request, untuned). This is the
"before" number for the week 5 tuning and autoscaling work.

## Design decisions

Recorded in [`docs/decisions.md`](docs/decisions.md):

- **D-000** Cluster shape and Kubernetes version
- **D-001** Keeping the inference node dedicated (taints and tolerations)
- **D-002** Memory requests and limits for the model server *(in progress)*
- Upcoming: model storage, autoscaling signal, Helm values, Argo CD layout, SLO windows,
  llama.cpp vs vLLM comparison

## Roadmap

| Week | Focus | Status |
|---|---|---|
| 1 | Cluster, model serving, metrics | 🟡 In progress |
| 2 | Hand-written Helm chart; CI lint with SHA-pinned actions | ⬜ |
| 3 | Argo CD GitOps (app-of-apps, self-heal); kube-prometheus-stack | ⬜ |
| 4 | Dashboards as code, OTel Collector, SLOs and burn-rate alerts, postmortem | ⬜ |
| 5 | k6 load tests, saturation point, KEDA autoscaling before/after | ⬜ |
| 6 | vLLM on GPU (Kaggle) vs CPU; `make up` rebuild; demo and write-up | ⬜ |

## Repository layout

```
01-llm-inference-platform/
├── README.md          ← this file
├── REQUIREMENTS.md    use case, functional/non-functional requirements, done criteria
├── DESIGN.md          architecture, components, open decisions
├── TASKS.md           week-by-week checklist
├── cluster/kind.yml   kind cluster definition (pinned node image, node-pool labels)
├── apps/              Kubernetes manifests (llm-server Deployment + Service)
└── docs/
    └── decisions.md   architecture decision records
```

## Security notes

- GGUF model format (data only), downloaded from the official publisher's Hugging Face organisation.
- The service is ClusterIP-only and reached through `kubectl port-forward` bound to localhost.
- Known gaps, addressed later in the portfolio: no API key, permissive CORS, unpinned server image
  tag, no NetworkPolicy. See the AI supply-chain security project.

---

Part of the [AI platform projects](../README.md).
