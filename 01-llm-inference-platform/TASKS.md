# Project 1 — LLM Inference Platform: Tasks

Pace: 3 sessions a week, 60–90 min each. Tick boxes as you go.

## Week 1 — Cluster up, model served, metrics understood
### Session 1
- [x] Install OrbStack (or Docker Desktop); give it 4+ CPUs and 8+ GB RAM
- [x] `brew install kind kubectl helm k9s`; check each with `--version`
- [x] `git init` this folder; create the GitHub repo `ai-platform`
- [x] Write `cluster/kind.yml`: 1 control plane, 2 workers, labels `pool=system` and `pool=inference`
- [x] `kind create cluster --config cluster/kind.yml --name ai`; confirm labels with `kubectl get nodes --show-labels`
### Session 2
- [x] Run `docker run --rm ghcr.io/ggml-org/llama.cpp:server --help`; find the flags for Hugging Face download, host/port, metrics
- [x] Write `apps/llm-server.yaml`: Deployment + Service, nodeSelector `pool=inference`, readiness probe on `/health`
- [x] Set a memory limit of 512Mi on purpose; watch the OOMKill in k9s; fix it and note the value (DECIDE 2)
- [x] Port-forward; send a `curl` request to `/v1/chat/completions`
### Session 3
- [ ] Open `/metrics`; send 5 parallel requests; watch which numbers move
- [ ] Write `docs/metrics.md`: 5 metrics you'd use for SLOs or autoscaling, and why
- [ ] Write DECIDE 1 (model storage) in `docs/decisions.md`
- [ ] **Checkpoint:** answer both questions below in `docs/metrics.md`, then send for review

**Checkpoint questions**
1. A 50-token prompt and a 4,000-token prompt arrive. Why can't a request-count metric tell them apart, and which metric can?
2. With 5 parallel requests, what happened to the queue and to response time? What does that mean for an autoscaling threshold?

## Week 2 — Your own Helm chart
- [ ] `helm create` is banned: write `charts/llm-server` by hand (Chart.yaml, values.yaml, templates)
- [ ] Template the image, model, resources, nodeSelector, probes
- [ ] `helm lint`, `helm template`, install it, upgrade it, roll it back
- [ ] GitHub Actions workflow: lint + template on every PR (pin actions to commit SHAs, minimal `permissions:`)
- [ ] Record DECIDE 4

## Week 3 — GitOps with Argo CD
- [ ] Install Argo CD; create a root "app-of-apps" pointing at the repo
- [ ] Move llm-server under Argo; delete it with kubectl and watch it come back (self-heal)
- [ ] Use sync waves so monitoring installs before apps
- [ ] Install kube-prometheus-stack through Argo
- [ ] Record DECIDE 5

## Week 4 — Observability and SLOs
- [ ] ServiceMonitor for llm-server; confirm metrics in Prometheus
- [ ] Grafana dashboard as JSON in Git: TTFT, tokens/sec, queue, errors
- [ ] OTel Collector in the pipeline
- [ ] Finalise SLOs; write burn-rate rules (Sloth or Pyrra, or by hand); route alerts in Alertmanager
- [ ] Break the server on purpose; watch the budget burn; write `docs/postmortem-01.md`
- [ ] Record DECIDE 6

## Week 5 — Load testing and autoscaling
- [ ] k6 script that ramps concurrency; chart latency against concurrency; find the knee
- [ ] Install KEDA; scale on the metric you chose (DECIDE 3)
- [ ] Rerun the load test; compare before and after
- [ ] Write `docs/benchmark.md` with charts and numbers

## Week 6 — GPU comparison and wrap-up
- [ ] Run vLLM on a Kaggle GPU with the same model family; run the same load profile
- [ ] Add CPU vs GPU results to `docs/benchmark.md` (DECIDE 7)
- [ ] `Makefile` with `make up` / `make down`; time a full rebuild
- [ ] Record the 3-minute demo; write the website case study
- [ ] Write up final results and lessons learned
