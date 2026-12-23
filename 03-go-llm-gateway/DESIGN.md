# Project 3 — LLM Gateway in Go: Design

## Architecture
```
client ──► gateway (Go)
             ├─ auth: API key → tenant
             ├─ limiter: token bucket per tenant
             ├─ router: least-loaded replica ◄── scraper polls each replica's /metrics every N s
             └─ proxy: streams response back; OTel span per request
           ──► llm-server replicas (Project 1)
```

## Decisions to make
- **DECIDE 1:** How do you count tokens before the response exists? (estimate the prompt, then reconcile afterwards?)
- **DECIDE 2:** Scrape interval vs freshness of the load signal — what happens with stale data?
- **DECIDE 3:** Routing score: queue length, cache usage, or a weighted mix?
- **DECIDE 4:** What happens when every replica is overloaded: queue, reject (429), or shed by priority?
- **DECIDE 5:** How does your design differ from Kubernetes' Gateway API Inference Extension?
