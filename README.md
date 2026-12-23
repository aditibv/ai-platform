# AI Platform — personal infrastructure projects

A set of connected, hands-on projects building the infrastructure behind private AI:
serving models reliably, training them on shared hardware, routing traffic through a gateway,
and securing the whole supply chain. Everything runs locally on a laptop, at no cost.

**The scenario:** an organisation that handles sensitive data (a bank, hospital or insurer) wants
AI it runs itself, because its data can't leave its own environment. These projects build the
platform that makes that work.

| # | Project | Folder | What it covers | Status |
|---|---------|--------|----------------|--------|
| 1 | LLM inference platform with SLOs | [`01-llm-inference-platform`](01-llm-inference-platform) | Kubernetes, model serving, Helm, Argo CD, Prometheus/Grafana/OTel, SLOs, KEDA, load testing | **In progress** |
| 2 | Multi-tenant ML training platform | [`02-ml-training-platform`](02-ml-training-platform) | PyTorch on Kubernetes, Kueue, Kubeflow Trainer, checkpointing | Not started |
| 3 | LLM gateway in Go | [`03-go-llm-gateway`](03-go-llm-gateway) | Go, concurrency, token-based rate limiting, load-aware routing, tracing | Not started |
| 4 | Securing the AI supply chain | [`04-ai-supply-chain-security`](04-ai-supply-chain-security) | SPIFFE/SPIRE, Vault, cosign, model signing, Kyverno, NetworkPolicy | Not started |

## How each project is organised
- `README.md` — overview, how to run it, findings (added as each project progresses)
- `REQUIREMENTS.md` — the use case, what it must do, and how I'll know it's done
- `DESIGN.md` — architecture, components, and open design decisions
- `TASKS.md` — week-by-week checklist
- `docs/decisions.md` — every decision: options considered, choice, reasoning, trade-offs

## Principles
1. **Runs on a laptop, for free.** Apple Silicon MacBook, kind for Kubernetes; free cloud GPU hours only for GPU benchmarks.
2. **Build → measure → tear down.** Results are captured as evidence in the repo; everything rebuilds from Git.
3. **Real numbers only.** Every figure in a write-up comes from a measurement saved in the repo.
4. **Decisions are written down.** What was chosen, what was rejected, and why.
5. **Personal accounts and hardware only.** No employer code, data or systems.

## Order
1 → 3 → 2 → 4. 
