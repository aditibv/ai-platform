# Model server metrics (llama.cpp)

Source: `/metrics` endpoint of llama-server (enabled with `--metrics`).
Raw snapshots: [`evidence/metrics-idle.txt`](evidence/metrics-idle.txt), [`evidence/metrics-under-load.txt`](evidence/metrics-under-load.txt)

## The 5 metrics I would use

| Metric | Type | What it measures | Why it matters |
|---|---|---|---|
| `llamacpp:requests_deferred` | gauge | Requests waiting for a free slot right now | Users are waiting with no first token yet. Best autoscaling signal |
| `llamacpp:requests_processing` | gauge | Requests being processed right now (max = number of slots, 4) | Shows how full one replica is. At 4, any new request will queue |
| `llamacpp:prompt_tokens_seconds` | gauge | Prompt processing speed (prefill), tokens/sec | Long or slow prompts raise time to first token (TTFT SLO) |
| `llamacpp:predicted_tokens_seconds` | gauge | Generation speed (decode), tokens/sec | Sets how long full answers take. Throughput and capacity planning |
| `llamacpp:prompt_tokens_total` | counter | Total prompt tokens processed since start | Real amount of work in tokens, not requests. Capacity and cost per request |

Counters only go up and reset when the pod restarts, so they are used as a rate over time.
Gauges show the current value.

## What I observed: 8 parallel requests, 4 slots

- Snapshot 5 s into the test: `requests_processing 4`, `requests_deferred 3`
  (8 sent, 1 already finished, 4 running, 3 waiting).
- Finish times: 3, 11, 13, 24, 30, 30, 40, 53 seconds.
- Single-request baseline: prompt ~48 tokens/sec, generation ~5.4 tokens/sec.
- Reading the prompt (prefill) is about 9x faster than generating output (decode),
  because prompt tokens are processed in parallel and output tokens one at a time.

## Checkpoint answers

**Q1. A 50-token prompt and a 4,000-token prompt arrive. Why can't a request-count metric tell them apart, and which metric can?**

A request counter adds 1 for each, so both look identical. But the work is very different:
the server must read every prompt token (prefill), so the 4,000-token prompt takes about
80x more prompt processing, uses far more KV-cache memory, and has a much longer time to
first token. Output length varies too: in my test, request 4 finished in 3 s and request 5
in 53 s, yet each counted as one request. Token-based metrics show the real load:
`prompt_tokens_total` (input side) and `tokens_predicted_total` (output side), used as rates,
plus `prompt_tokens_seconds` and `predicted_tokens_seconds` for speed.

**Q2. With more parallel requests than slots, what happened to the queue and to response time? What does that mean for an autoscaling threshold?**

With 4 slots and 8 requests, `requests_processing` stopped at 4 and the rest waited
(`requests_deferred` was 3 at the 5-second snapshot). Requests that waited finished last
(40 s and 53 s), and while they waited their users saw no first token, which hurts TTFT.
CPU is busy whether 4 or 8 requests are in the system, so it cannot show this; the queue can.
The autoscaling signal should therefore be `requests_deferred`, with a threshold of a
sustained queue above zero (for example, more than 0 for 30-60 s, to avoid reacting to brief
spikes). Scaling must start early, because a new replica has to download and load the model
before it can serve. One replica handles about 4 requests at once, so replicas needed is
roughly (processing + deferred) / 4. The exact threshold will be set in week 5 from load tests.