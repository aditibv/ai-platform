# Project 3 — LLM Gateway in Go: Requirements

## Use case
Many teams share the model servers from Project 1. One noisy team must not starve the others,
and requests should go to the replica that can answer fastest, not just the next one in line.

## Skills and tools
Go · concurrency · rate limiting · load-aware routing · OpenTelemetry

## Functional requirements
- FR1: Reverse proxy for the OpenAI-compatible API, including streamed responses.
- FR2: Per-tenant rate limiting based on tokens, not requests (tenant identified by API key).
- FR3: Load-aware routing: pick the replica with the least queue / cache pressure, using its metrics.
- FR4: Handle a replica dying mid-stream gracefully.
- FR5: OpenTelemetry traces and metrics; Prometheus endpoint.
- FR6: Benchmark against plain round-robin.

## Non-functional requirements
- NFR1: Table-driven unit tests and Go benchmarks; race detector clean (`go test -race`).
- NFR2: Container image, Helm chart, deployed through Argo CD.

## Done when
- [ ] p99 latency comparison vs round-robin published
- [ ] Noisy-tenant demo: one tenant floods, others keep their latency

