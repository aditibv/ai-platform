# Project 1 — LLM Inference Platform with SLOs: Requirements

## Use case
A regulated company (bank, hospital, insurer) wants a private AI assistant for its staff.
Data cannot leave its environment, so it runs an open-source model itself. This project builds the
platform that serves the model reliably, measures it against SLOs, and scales on the right signals.

## Skills and tools
| Area | Where it shows up |
|---|---|
| Helm | My own chart for the model server |
| Argo CD / GitOps | App-of-apps; everything deployed from Git |
| Prometheus / Grafana / OpenTelemetry | Metrics, dashboards as code, OTel Collector |
| SLOs and error budgets | TTFT and availability SLOs, burn-rate alerts |
| GitHub Actions | Chart lint/test, image builds |
| Model serving | llama.cpp now, vLLM on GPU for the benchmark |

## Functional requirements
- FR1: Serve a chat model through an OpenAI-compatible API (`/v1/chat/completions`).
- FR2: Run on Kubernetes, on a dedicated "inference" node pool.
- FR3: Deploy only through Git (Argo CD); no manual `kubectl apply` after week 3.
- FR4: Expose and collect model metrics (queue, tokens, latency, cache usage).
- FR5: Dashboards for time to first token (TTFT), tokens/sec, queue depth, error rate.
- FR6: Alert when the error budget burns too fast (multi-window burn rate).
- FR7: Autoscale model replicas on a load signal that suits LLMs (not CPU).
- FR8: Repeatable load test that finds the saturation point.
- FR9: One benchmark on a real GPU (Kaggle) with vLLM, compared to CPU.

## Non-functional requirements
- NFR1: Rebuild from zero with one command (`make up`) in under 20 minutes.
- NFR2: Fits on a 16 GB+ MacBook; cost $0.
- NFR3: No secrets in Git.
- NFR4: Every design choice recorded in `docs/decisions.md`.

## Out of scope (for now)
Authentication and rate limiting (Project 3), training (Project 2), mTLS and signing (Project 4).

## Done when
- [ ] `make up` brings up cluster + platform from nothing
- [ ] Argo CD shows everything Synced/Healthy
- [ ] Grafana dashboard live under load
- [ ] SLO burn-rate alert fires during an induced failure, with a written postmortem
- [ ] Benchmark report: CPU saturation curve, autoscaling before/after, GPU comparison
- [ ] 3-minute demo recording and write-up on the website

## Tools
OrbStack or Docker Desktop (4+ CPUs, 8+ GB RAM given to it), kind, kubectl, helm, k9s,
argocd CLI, k6, Python 3.11+, git. Model: `Qwen/Qwen2.5-0.5B-Instruct-GGUF`.

