# Project 1 — LLM Inference Platform: Design

## Architecture (target, end of week 6)
```
GitHub repo ──► Argo CD (app-of-apps) ──► kind cluster
                                           │
         node pool=system ─────────────────┼──── node pool=inference
         Argo CD, Prometheus, Grafana,     │     llm-server pods (llama.cpp → vLLM on GPU)
         Alertmanager, OTel Collector,     │        ▲ scaled by KEDA (queue signal)
         KEDA                              │        │
                                           │     Service :8080  ◄── k6 load generator
```

## Components
| Component | Role | Notes |
|---|---|---|
| kind (1 control plane + 2 workers) | Local Kubernetes | Workers labelled `pool=system` / `pool=inference` to simulate node pools |
| llama.cpp `llama-server` | Model server | CPU on the Mac; OpenAI API, `/health`, `/metrics` (must be switched on) |
| Helm chart `charts/llm-server` | Packaging | Written by me, not downloaded |
| Argo CD | GitOps | App-of-apps; sync waves for install order |
| kube-prometheus-stack | Prometheus, Alertmanager, Grafana | Installed through Argo CD |
| OTel Collector | Telemetry pipeline | Scrape → process → export |
| KEDA | Autoscaling | Scales on a Prometheus query, not CPU |
| k6 | Load testing | Ramps concurrency to find the knee of the latency curve |
| vLLM (week 6) | GPU benchmark | Run on Kaggle; same API, different metric names |

## Draft SLIs and SLOs (finalise in week 4)
| SLI | Measured from | Draft target |
|---|---|---|
| Availability: non-5xx responses / all responses | Server or gateway metrics | 99.5% over 28 days |
| TTFT: share of requests whose first token arrives within X s | Server metrics / load tests | 95% < X s (**DECIDE** X after week 1 measurements) |

## Decisions to make (record each in `docs/decisions.md`)
- **DECIDE 1:** Where does the model file live? Download on every start vs PVC vs init-container cache.
- **DECIDE 2:** Memory requests and limits for the model pod — find them by causing an OOMKill first.
- **DECIDE 3:** Which metric drives autoscaling? (queued requests? KV-cache usage? tokens/sec?) And why not CPU.
- **DECIDE 4:** Helm chart values: what is configurable, what is fixed, and why.
- **DECIDE 5:** Argo CD layout: one repo or two? App-of-apps or ApplicationSets?
- **DECIDE 6:** SLO windows and burn-rate thresholds.
- **DECIDE 7:** How to compare llama.cpp and vLLM fairly when their metric names differ.

## Known gotchas
- Apple Silicon: use images with an arm64 build (llama.cpp's server image has one; most vLLM CPU images don't).
- Give the container runtime enough RAM, or pods fail in confusing ways.
- `metrics` is off by default in llama-server.
