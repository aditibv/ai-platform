# Evidence — Session 2: OOMKill experiment and first request

Environment: 16 GB Apple Silicon MacBook, OrbStack VM with 8 GB, kind v0.33.0, Kubernetes v1.37.0,
3 nodes (1 control plane, `ai-worker` pool=system, `ai-worker2` pool=inference).
Model: `Qwen/Qwen2.5-0.5B-Instruct-GGUF:Q4_K_M` on `ghcr.io/ggml-org/llama.cpp:server`, CPU only.
Raw outputs below are copied from the terminal session, 2026-12-16 and 2026-12-17.

---

## 1. Memory limit 512Mi → OOMKilled (2026-12-16)

`kubectl get pods -o wide -w` with `limits.memory: 512Mi`:

```
llm-server-86cc546495-vwnbc   0/1     ContainerCreating   0             1s     <none>       ai-worker2
llm-server-86cc546495-vwnbc   0/1     Running             0             15s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     OOMKilled           0             21s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     Running             1 (0s ago)    21s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     OOMKilled           1 (7s ago)    28s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     CrashLoopBackOff    1 (12s ago)   40s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     Running             2 (12s ago)   40s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     OOMKilled           2 (18s ago)   46s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     CrashLoopBackOff    2 (21s ago)   67s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     Running             3 (21s ago)   67s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     OOMKilled           3 (29s ago)   75s    10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     CrashLoopBackOff    3 (42s ago)   117s   10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     Running             4 (42s ago)   117s   10.244.2.2   ai-worker2
llm-server-86cc546495-vwnbc   0/1     OOMKilled           4 (47s ago)   2m2s   10.244.2.2   ai-worker2
```

Observations:
- Scheduled on `ai-worker2` — nodeSelector `pool=inference` works.
- Killed a few seconds after each start; restart back-off grows (CrashLoopBackOff).
- Never Ready (`0/1`): the readiness probe kept traffic away from the failing pod.

Last log lines before a kill (`kubectl logs --previous`):

```
warn: LLAMA_ARG_HOST environment variable is set, but will be overwritten by command line argument --host
warn: LLAMA_ARG_PORT environment variable is set, but will be overwritten by command line argument --port
0.00.001.139 I srv  llama_server: initializing ...
0.00.152.198 I cmn  common_param: common_params_print_info: verbosity = 3 (adjust with the `-lv N` CLI arg)
0.00.152.237 E gguf_init_from_file: failed to open GGUF file '' (No such file or directory)
0.00.153.507 W srv  server_setup: security: no API key is set and CORS allows all origins (see https://github.com/ggml-org/llama.cpp/pull/25655)
0.08.719.048 I srv    load_model: loading model 'Qwen/Qwen2.5-0.5B-Instruct-GGUF:Q4_K_M'
0.08.840.021 W load: control-looking token: 128247 '</s>' was not control-type; this is probably a bug in the model. its type will be overridden
```

Observations:
- ~8.5 s between start and `load_model`: the model downloads from Hugging Face on every restart
  (container filesystem is not persistent) → input to DECIDE 1 (model storage).
- The log stops during `load_model`: killed while loading weights into memory.

Image environment defaults (`docker inspect ... .Config.Env`):

```
LLAMA_ARG_HOST=0.0.0.0
LLAMA_ARG_PORT=8080
```

---

## 2. Memory limit 1536Mi → Running, measured usage (2026-12-17)

```
NAME                          READY   STATUS    RESTARTS       AGE   IP           NODE
llm-server-6b44b968bc-5dt8v   1/1     Running   2 (6m4s ago)   24h   10.244.2.2   ai-worker2
```

Server slot configuration (from logs):

```
load_model: initializing, n_slots = 4, n_ctx_slot = 32768, kv_unified = 'true'
```

cgroup memory of the container (`/sys/fs/cgroup/memory.current`, `memory.peak`):

| Measure | Bytes | MiB |
|---|---|---|
| `memory.current` (steady state, idle) | 746,496,000 | ~712 |
| `memory.peak` (startup peak) | 1,228,472,320 | ~1,172 |
| Limit | — | 1,536 |
| Request | — | 256 |

---

## 3. First request (2026-12-17)

Prompt: "Explain Kubernetes in one sentence." (`max_tokens: 60`)

Reply:

> Kubernetes is a popular open-source platform for managing containerized applications, enabling
> easy deployment, scaling, monitoring, and management of large-scale applications in a scalable,
> reliable, and cost-effective manner.

Repeat of the same prompt — usage and timings:

```json
"usage": {
    "completion_tokens": 16,
    "prompt_tokens": 36,
    "total_tokens": 52,
    "prompt_tokens_details": { "cached_tokens": 35 }
},
"timings": {
    "cache_n": 35,
    "prompt_n": 1,
    "prompt_ms": 160.258,
    "prompt_per_token_ms": 160.258,
    "prompt_per_second": 6.23993809981405,
    "predicted_n": 16,
    "predicted_ms": 2589.217,
    "predicted_per_token_ms": 172.6144666666667,
    "predicted_per_second": 5.793257189335617
}
```

Observations:
- 35 of 36 prompt tokens served from the prompt cache → repeated prompts understate TTFT;
  load tests must use varied prompts.
- Baseline generation throughput: ~5.8 tokens/sec (single request, untuned).
