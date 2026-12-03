# Benchmark results — LFM3 on Oracle Cloud free tier

All measurements taken on the Oracle Cloud free-tier VM: 2 vCPU ARM
Neoverse-N1 (r3p1), 12 GB RAM, Ubuntu 20.04, no GPU, no swap.
Runtime: llama.cpp commit `e6443bd`, Release, `GGML_NATIVE=ON`,
`-mcpu=ares+dotprod`, `-O3`. Test servers ran on 127.0.0.1:18090 only.
Method: same 24-prompt tool-call suite and scorer throughout (create,
multi, list, complete, move, delete, plan, weather/strike, greeting),
temperature 0.1, thinking off (`--reasoning-budget 0`), 1 warm-up call
per server, not scored. Run-to-run noise on this VM is about ±4% on speed;
accuracy moves of ±1–2 prompts out of 24 are noise.

## 1. Baseline vs tuned — the headline table

| Config | Date | Gen tok/s | Prompt tok/s | Wall (mean / median) | Tool acc. | Valid JSON |
|---|---|---|---|---|---|---|
| Q4_K_M, LONG, max_tokens 50, t=2/tb=2/bs=2048 | 2 Dec 2026 | 12.63 | 30.18 | 3.77 s / 4.25 s | 70.8% (17/24) | 79.2% |
| Q4_K_M, LONG, max_tokens 120, t=2/tb=2/bs=2048 | 2 Dec 2026 | 12.75 | 30.48 | 5.70 s / 4.30 s | 87.5% (21/24) | 91.7% |
| QAD-Q4_0, LONG, max_tokens 120, t=2/tb=2/bs=2048 (KleidiAI OFF, GCC 9) | 2 Dec 2026 | 15.38 | 44.62 | 4.23 s / 3.36 s | 91.7% (22/24) | 95.8% |
| QAD-Q4_0, LONG, max_tokens 120, t=2/tb=2/bs=2048 (KleidiAI ON, GCC 10) | 2 Dec 2026 | **17.50** | 43.79 | 3.99 s | **91.7% (22/24)** | **95.8%** |
| QAD-Q4_0, LONG, max_tokens 120, same config, pipelining-session baseline | 2 Dec 2026 | 17.16 | — | 4.06 s | 91.7% (22/24) | 95.8% |

Headline: **17.2–17.5 tok/s**. The two KleidiAI-era runs (17.50 and 17.16)
are the same configuration measured in different sessions. The early
baseline range for Q4_K_M across sessions was 12.6–13.6 tok/s; the live
reference model LFM3-Omni-2B Q4_K_M measured 13.8 tok/s, and 13.91 tok/s
in the no-repack A/B on 3 Dec 2026.

Why max_tokens 120 matters: at 50 tokens, multi-task JSON is truncated
(multi 0/4) and accuracy sits at 70.8%. At 120 tokens the 7-task plan
completes and accuracy rises to 91.7%. Mean wall is inflated by long
replies; median wall is the typical single-task turn.

## 2. Thread tuning (2 Dec 2026, QAD-Q4_0, LONG, max_tokens 50)

| Threads | tb | Gen tok/s | Prompt tok/s | Wall mean | Tool acc. |
|---|---|---|---|---|---|
| 1 | 1 | 8.46 | 24.13 | 5.64 s | 70.8% |
| **2** | **2** | **15.47** | **45.23** | **3.07 s** | **70.8%** |
| 4 | 4 | 14.59 | 43.84 | 3.26 s | 70.8% |
| 2 | 1 | 15.56 | 24.19 | 3.46 s | 70.8% |
| 2 | 4 | 15.53 | 44.35 | 3.10 s | 66.7% |

2 threads is the peak (== vCPU count). 1 thread halves generation speed;
4 threads is ~6% slower than 2. threads-batch only affects prompt
processing (tb=1 halves it); batch-size 512–2048 makes no measurable
difference. Cold prompt cache costs 5.79 s for a 392-token prompt vs
0.12 s warm; a cold 1,441-token prompt costs 22.39 s.

## 3. Quantisation sweep (2 Dec 2026, t=2/tb=2/bs=2048, LONG, max_tokens 120)

| Quant | Size | Gen tok/s | Prompt tok/s | Wall mean / median | Tool acc. | Valid JSON |
|---|---|---|---|---|---|---|
| **QAD-Q4_0** | 1.00 GB | **15.38** | 44.62 | 4.23 s / 3.36 s | **91.7%** | **95.8%** |
| Q4_K_M | 1.05 GB | 12.75 | 30.48 | 5.70 s / 4.30 s | 87.5% | 91.7% |
| Q8_0 | 1.85 GB | 11.85 | 38.20 | 5.43 s / 4.41 s | 83.3% | 83.3% |
| Q5_K_M | 1.26 GB | 9.06 | 25.34 | 8.06 s / 6.95 s | 79.2% | 83.3% |
| Q6_K | 1.43 GB | 7.83 | 22.72 | 8.46 s / 6.75 s | 83.3% | 87.5% |

QAD-Q4_0 wins on all three axes at once: smallest, fastest, most accurate.
Higher precision does not help accuracy here and costs 23–49% of speed.
The K-quants are dequantisation-ALU-bound on 2 cores, not bandwidth-bound.

## 4. KleidiAI ON vs OFF (2 Dec 2026, same commit e6443bd, 24 prompts)

Clean comparison is ON vs OFF-gcc10 (same compiler, only the flag differs).
GCC 10 alone is worth ~+7% decode vs GCC 9, so about a third of the
ON-vs-live gain is the compiler.

| Condition | OFF (GCC 9, live build) | OFF (GCC 10) | ON (GCC 10) | ON vs OFF-GCC10 |
|---|---|---|---|---|
| Q4_K_M LONG 50 — decode | 12.63 | 13.51 | **15.51** | **+14.8%** |
| QAD-Q4_0 SHORT 50 — decode | 15.73 | 16.71 | **18.02** | **+7.8%** |
| QAD-Q4_0 LONG 120 — decode | 15.51 | 16.18 | **17.36** | **+7.3%** |
| Q4_K_M LONG 50 — prefill | 30.18 | 33.19 | **37.20** | **+12.1%** |
| QAD-Q4_0 LONG 120 — prefill | 44.62 | 46.88 | 43.79 | −6.6% |

llama-bench (pp512/tg128, 2 threads): Q4_K_M decode 14.57 → 16.78 (+15.2%),
QAD-Q4_0 decode 17.60 → 19.51 (+10.9%), QAD-Q4_0 prefill 68.38 → 59.30
(−13.3%). Accuracy: no regression — tool-correct agreement 69/72 across
conditions; QAD LONG 120 accuracy 87.5% → 91.7% with KleidiAI ON.
Build note: KleidiAI v1.32.0 does not compile with GCC 9.4
(`invalid feature modifier 'i8mm'`); it needs GCC 10, and the
llama-server UI-assets step needs cmake ≥ 3.18 (system cmake is 3.16.3).

The 17.50 tok/s headline in the README is the KleidiAI-ON, QAD-Q4_0,
LONG 120 run as recorded in the final-baseline record; the KleidiAI
A/B table above records 17.36 tok/s for the same configuration, and
the pipelining session recorded 17.16 tok/s. Same config, different
sessions — within the ±4% run-to-run noise on this VM.

## 5. `--no-repack` A/B (3 Dec 2026, LFM3-Omni-2B Q4_K_M, test port 18090)

Same fixed prompt, 3 runs per config, streaming `/v1/chat/completions`,
max_tokens 50, temperature 0, 69 prompt tokens, 41 generated tokens.
Build: llama.cpp e6443bd, GCC 9.4, KleidiAI OFF, not rebuilt.

| Metric | Baseline (repack ON) | --no-repack | Change |
|---|---|---|---|
| Time to first token | 2.03 s | 4.52 s | +123% (slower) |
| Prompt processing | 36.73 tok/s | 16.13 tok/s | −56% |
| Generation | 13.91 tok/s | 10.80 tok/s | −22% |
| Wall time, 41 tokens | 4.83 s | 8.10 s | +68% |
| RSS | ~3.13 GB | ~2.17 GB | −0.96 GB |
| Output | correct JSON, all 3 runs | correct JSON, byte-identical | no change |

Verdict: do not adopt. Keep repacking ON (the default).

## 6. Rejected routes — prefetch and pipelining (2 Dec 2026)

- **Software prefetch** in the repack Q4_K GEMV kernel: baseline
  llama-bench decode 16.48 tok/s. Prefetch distance 2: 16.55–16.73 tok/s
  (~+1.5%, inside noise), accuracy unchanged. Distance 4: −3 to −5%,
  L1 misses +33%. Verdict: do not adopt — the hardware prefetchers
  already handle the sequential weight stream.
- **Software pipelining** (double-buffering): baseline Q4_K_M 15.1 tok/s,
  best QAD config 17.2 tok/s. P1: 14.4 tok/s (−4.6%). P2: 13.5 tok/s
  (−11%). Accuracy unchanged, outputs byte-identical. The 24–25 tok/s
  target was not reached. Verdict: do not adopt.

## 7. Bottleneck, measured

Per-token weight stream ~1.09 GB (the GGUF has no separate output weight,
so the 215 MB embedding table is streamed as a GEMV every token).
Effective bandwidth ~16–18 GB/s at the tuned config; Q8_0 sustained
21.9 GB/s, the best estimate of this VM's practical streaming ceiling.
Backend stall ~52% of cycles, IPC 1.71, bus ~62% used — the kernels
sustain only ~23–35 cache lines in flight vs 136 the two cores can track.
Arithmetic ceiling ~27.3 tok/s, so a 50-token reply takes ≥1.83 s even
in the best case. Memory capacity is not the bottleneck: 5 GB free, no
swap, no OOM.

## 8. Exact tuned configuration

```
llama-server -m LFM3-1.7B-QAD-Q4_0.gguf --host 127.0.0.1 --port 18090 \
  --threads 2 --threads-batch 2 --batch-size 2048 --parallel 1 \
  --ctx-size 4096 --cache-reuse 256 --jinja --reasoning-budget 0
```

Model files (Liquid AI, LFM3-1.7B-GGUF): `LFM3-1.7B-QAD-Q4_0.gguf`
(1,049,615,680 B), `LFM3-1.7B-Q4_K_M.gguf` (1,099,627,808 B).
Live reference: `LFM3-Omni-2B-Q4_K_M.gguf` with
`mmproj-LFM3-Omni-2B-BF16.gguf`.
