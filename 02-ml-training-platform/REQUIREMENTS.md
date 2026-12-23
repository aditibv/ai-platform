# Project 2 — Multi-Tenant ML Training Platform: Requirements

## Use case
Several teams share expensive GPUs. They need fair quotas, priority for urgent work, and jobs
that survive interruptions, without wasting money. The trained model is published to Project 1.

## Skills and tools
Running ML training jobs (PyTorch) on Kubernetes · GPU scheduling · cost-aware infrastructure

## Functional requirements
- FR1: A LoRA fine-tune of a small model, packaged as a container, tracked in MLflow.
- FR2: Checkpoints to object storage (MinIO locally); a killed job resumes from its last checkpoint.
- FR3: Distributed training with 2+ workers (PyTorch DDP) via Kubeflow Trainer.
- FR4: Kueue: two teams with quotas, borrowing within a cohort, priority and preemption.
- FR5: Metrics: queue wait time, job duration, utilisation, cost per run, shown in Project 1's Grafana.
- FR6: The finished model is published to Project 1 automatically.
- FR7 (optional twist): carbon/price-aware scheduling — non-urgent jobs wait for cheaper or cleaner
  hours using Ontario grid (IESO) data.

## Non-functional requirements
- NFR1: Free: Kubernetes parts on kind (CPU); real GPU training runs on Kaggle.
- NFR2: Be honest in write-ups about what ran on CPU vs GPU.

## Done when
- [ ] Preemption and resume demonstrated and recorded
- [ ] Quota and fairness behaviour documented with screenshots
- [ ] Training-to-serving loop works end to end

