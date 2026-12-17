```
Input Tokens: 109
Output Tokens: 512
Test Model: Qwen/Qwen3-8B vLLM v0.21.0 GH200
Latency: 0.00 ms
```

| Concurrency | Generation Throughput (tokens/s) |  Prompt Throughput (tokens/s) | Min TTFT (s) | Max TTFT (s) | Success Rate |
|-------------|----------------------------------|-------------------------------|--------------|--------------|--------------|
|           1 |                           187.83 |                      18950.00 |         0.02 |         0.02 |      100.00% |
|           2 |                           372.27 |                      26700.00 |         0.02 |         0.03 |      100.00% |
|           4 |                           730.10 |                      30820.00 |         0.04 |         0.05 |      100.00% |
|           8 |                          1375.01 |                      39137.50 |         0.04 |         0.08 |      100.00% |
|          16 |                          2627.45 |                      26926.09 |         0.05 |         0.23 |      100.00% |
|          32 |                          4754.68 |                      45962.96 |         0.05 |         0.27 |      100.00% |
|          64 |                          7759.17 |                      46105.56 |         0.05 |         0.54 |      100.00% |
|         128 |                         11232.11 |                      46286.92 |         0.06 |         1.07 |      100.00% |

Qwen3-8B spusten ve vLLM 0.21.0 (v prostredi CUDA toolkit 13.0) prikazem:
vllm serve Qwen/Qwen3-8B --port 8000 --max-model-len 32768
