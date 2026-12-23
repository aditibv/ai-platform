# Project 2 — ML Training Platform: Tasks

## Week 1 — Baseline
- [ ] LoRA fine-tune running locally on CPU (DECIDE 1); log runs in MLflow
## Week 2 — Container and checkpoints
- [ ] Container image; checkpoints to MinIO; kill mid-run and prove resume (DECIDE 2)
## Week 3 — Distributed
- [ ] Install Kubeflow Trainer; 2-worker DDP job on kind (gloo backend)
## Week 4 — Kueue
- [ ] Two teams, a cohort, quotas; demonstrate borrowing and preemption (DECIDE 3)
## Week 5 — GPU and interruptions
- [ ] Run the same training on a Kaggle GPU; compare time per epoch
- [ ] Simulate node loss on kind (drain a node); prove the job recovers
## Week 6 — Metrics and loop
- [ ] Grafana panels: queue wait, duration, cost per run (DECIDE 4)
- [ ] Publish the trained model to Project 1; record the demo; write the case study
## Week 7 (optional) — Carbon/price-aware scheduling
- [ ] Pull IESO price/demand data; hold non-urgent jobs until a cheaper hour (DECIDE 5); report savings
