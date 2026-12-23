# Project 3 — LLM Gateway in Go: Tasks

## Week 1 — Go and a basic proxy
- [ ] `net/http` reverse proxy that streams tokens through; context cancellation when the client disconnects
## Week 2 — Rate limiting
- [ ] Token bucket per tenant with tests (DECIDE 1); return 429 with a Retry-After header
## Week 3 — Routing
- [ ] Metrics scraper with goroutines; least-loaded routing (DECIDE 2, DECIDE 3); kill a replica mid-stream
## Week 4 — Observability
- [ ] OTel traces and metrics; Prometheus endpoint; Grafana panel per tenant
## Week 5 — Benchmark and ship
- [ ] Benchmark vs round-robin; noisy-tenant demo (DECIDE 4)
- [ ] Image, Helm chart, Argo CD; write DECIDE 5; case study
