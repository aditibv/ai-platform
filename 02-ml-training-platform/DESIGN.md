# Project 2 — ML Training Platform: Design

## Architecture
```
team-a / team-b ──► LocalQueue ──► ClusterQueue (cohort: shared) ──► Kueue admits ──► TrainJob (Kubeflow Trainer)
                                                                                    │ workers (DDP, gloo on CPU)
                                                         MinIO (datasets, checkpoints) ◄──┘
                                                         MLflow (runs, metrics) ──► model artefact ──► Project 1
```

## Components
Kueue · Kubeflow Trainer · PyTorch (CPU locally, GPU on Kaggle) · MinIO · MLflow · Prometheus/Grafana from Project 1

## Decisions to make
- **DECIDE 1:** Which base model and dataset for the LoRA fine-tune (small enough for CPU).
- **DECIDE 2:** Checkpoint frequency: the trade-off between lost work and time spent saving.
- **DECIDE 3:** Quota design: nominal quota, borrowing limits, what happens when team A borrows and team B returns.
- **DECIDE 4:** What "cost per run" means when running locally — how will you estimate it fairly?
- **DECIDE 5 (optional twist):** How long may a "non-urgent" job wait for a cheaper or cleaner hour?
