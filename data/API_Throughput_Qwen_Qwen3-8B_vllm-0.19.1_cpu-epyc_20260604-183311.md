```
Input Tokens: 114
Output Tokens: 512
Test Model: Qwen/Qwen3-8B vLLM v0.19.1 2xCPU Epyc 9655
Latency: 0.00 ms
```

| Concurrency | Generation Throughput (tokens/s) |  Prompt Throughput (tokens/s) | Min TTFT (s) | Max TTFT (s) | Success Rate |
|-------------|----------------------------------|-------------------------------|--------------|--------------|--------------|
|           1 |                            19.46 |                       1283.87 |         0.31 |         0.31 |      100.00% |
|           2 |                            38.13 |                       1151.47 |         0.33 |         0.68 |      100.00% |
|           4 |                            70.79 |                       1488.78 |         0.30 |         0.98 |      100.00% |
|           8 |                           126.40 |                       1553.23 |         0.33 |         2.01 |      100.00% |
|          16 |                           213.24 |                       1646.32 |         0.35 |         3.80 |      100.00% |
|          32 |                           284.36 |                       1675.87 |         0.34 |         7.46 |      100.00% |
|          64 |                           422.74 |                       1669.22 |         0.33 |        14.88 |      100.00% |
|         128 |                           507.25 |                       1611.62 |         0.34 |        30.80 |      100.00% |

export LD_PRELOAD="/home/michalek/vllm-0.19.1/.venv/lib/python3.12/site-packages/vllm/libs/libtcmalloc_minimal.so.4:/home/michalek/vllm-0.19.1/.venv/lib/libiomp5.so:$LD_PRELOAD"

vllm serve Qwen/Qwen3-8B --port 8000 --max-model-len 32768
