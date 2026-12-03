# LFM3 CPU Inference Benchmarks

**▶ Live demo: https://nareshbabunuli.github.io/lfm-cpu-tuning/**

Watch the side-by-side comparison live in your browser — Baseline 12.75 tok/s vs Tuned 17.50 tok/s. Press “Run live” and the Tuned panel streams 50 real tokens from the model running on the Oracle VM (via a Cloudflare quick tunnel); the Baseline panel replays its measured speed for comparison. If the tunnel is down, the page falls back to the measured replay.

**17.5 tokens per second** — LFM3 1.7B on Oracle Cloud free tier CPU, QAD-Q4_0, running on a 2-vCPU ARM CPU with no GPU.

I measured how fast Liquid AI's LFM3 runs for real tool-calling work on the smallest
machine I had: an Oracle Cloud free-tier VM. No GPU, no paid hardware, no cloud
inference service. Just llama.cpp, two ARM cores, and a careful benchmark.

The headline is the tuned configuration, measured twice in separate sessions:
**17.50 tok/s** (KleidiAI-ON run, 2 Dec 2026) and **17.16 tok/s** (pipelining-session
baseline run, same config, 2 Dec 2026). Run-to-run noise on this VM is about ±4%,
so I report the range as **17.2–17.5 tok/s**. The earlier publish-ready record
rounded this down to a conservative 17.2 tok/s; 17.5 tok/s is the highest
measured run, not a projection.

## Hardware

- Oracle Cloud free tier: 2 vCPU ARM Neoverse-N1 (r3p1), 12 GB RAM, Ubuntu 20.04
- No GPU, no swap
- CPU flags include `asimddp` (DotProd); no SVE / I8MM / SME

## Model and runtime

- Model: **LFM3-1.7B**, QAD-Q4_0 (1.00 GB) — from Liquid AI's open-weight
  LFM3-1.7B-GGUF release. The live reference model on the same VM is
  LFM3-Omni-2B Q4_K_M, measured at 13.8–13.9 tok/s.
- Runtime: llama.cpp, commit `e6443bd`, built from source on the VM
  (Release, `-O3`, `GGML_NATIVE=ON`, `-mcpu=ares+dotprod`)
- All test servers ran on a test port only (127.0.0.1:18090). No live service
  was stopped, restarted, or reconfigured during any test.

## What I measured

A 24-prompt tool-call suite: create, multi-task, list, complete, move, delete,
plan, weather/strike, and greeting turns, scored for correct tool, correct
arguments, and valid JSON. Same prompts, same scorer, same settings every run.

| Configuration | Generation | Prompt | Median wall | Tool accuracy | Valid JSON |
|---|---|---|---|---|---|
| Baseline: Q4_K_M, LONG, max_tokens 120, threads 2 | 12.75 tok/s | 30.48 tok/s | 4.30 s | 87.5% (21/24) | 91.7% |
| Tuned: QAD-Q4_0, LONG, max_tokens 120, threads 2 (KleidiAI OFF, GCC 9) | 15.38 tok/s | 44.62 tok/s | 3.36 s | 91.7% (22/24) | 95.8% |
| **Tuned + KleidiAI ON, GCC 10: QAD-Q4_0, LONG, max_tokens 120, threads 2** | **17.50 tok/s** | 43.79 tok/s | 3.99 s | **91.7% (22/24)** | **95.8%** |

The early baseline range across sessions was 12.6–13.6 tok/s for Q4_K_M, and the
live LFM3-Omni-2B Q4_K_M reference measured 13.8 tok/s (13.91 tok/s in the
no-repack A/B, 3 Dec 2026). So the tuned config is about **+3.3 to +4.9 tok/s**
over where this started, depending on which baseline run you compare against —
roughly a 24–38% gain, with tool accuracy up from 70.8% (at max_tokens 50, where
multi-task JSON was truncated) to 91.7% at max_tokens 120.

The tuned configuration, exactly:

```
llama-server -m LFM3-1.7B-QAD-Q4_0.gguf --host 127.0.0.1 --port 18090 \
  --threads 2 --threads-batch 2 --batch-size 2048 --parallel 1 \
  --ctx-size 4096 --cache-reuse 256 --jinja --reasoning-budget 0
```

Threads 2 (equal to the vCPU count — 1 thread halves speed, 4 threads is slower),
LONG system prompt, thinking off, max_tokens 120. Keeping the prompt cache warm
matters: a cold 392-token prompt costs 5.79 s of prompt processing; warm, 0.12 s.

## What did NOT work

I tested the obvious next ideas and they all failed, so I am reporting them
instead of hiding them:

- **`--no-repack` — slower, do not use.** On LFM3-Omni-2B Q4_K_M (3 Dec 2026,
  3 runs each, same prompt): generation 13.91 → 10.80 tok/s (−22%), prompt
  processing 36.73 → 16.13 tok/s (−56%), time to first token 2.03 → 4.52 s,
  wall time 4.83 → 8.10 s (+68%). Output was byte-identical, so correctness
  was unaffected — purely a speed loss. The only benefit was ~0.96 GB less RAM,
  which does not matter on a 12 GB VM that is not memory-capacity-bound.
- **Software prefetch in the repack GEMV kernel — no gain.** +1.5% at best,
  inside the ±4% run-to-run noise; prefetch distance 4 was 3–5% slower with
  33% more L1 misses. The hardware prefetchers already handle this sequential
  weight stream.
- **Software pipelining (double-buffering) — slower.** P1 −4.6%, P2 −11% on
  Q4_K_M decode. The 24–25 tok/s target was not reached; best decode stays
  ~16–17 tok/s on this VM.
- **Higher-precision quants — slower, no accuracy gain.** Q8_0 11.85 tok/s,
  Q5_K_M 9.06 tok/s, Q6_K 7.83 tok/s, all at 79–83% accuracy vs 91.7% for
  QAD-Q4_0. The K-quant dequantisation cost dominates on 2 cores.
- **Speculative decoding / 1-bit quantisation — no.** N-gram speculation
  accepted only 11.7% of drafts; 1-bit (IQ1_S) gave 7.04 tok/s and 0% accuracy.

The bottleneck is honest and measured: each generated token streams ~1.09 GB of
weights through 2 cores, and the cores stall ~52% of cycles waiting on RAM.
Effective bandwidth at the tuned config is ~16–18 GB/s against a ~22–27 tok/s
arithmetic ceiling. A 50-token reply takes ~2.9 s of generation alone at
17.5 tok/s — sub-second replies are not possible on this hardware.

## How to reproduce

```bash
# On a 2-vCPU ARM VM (Oracle Cloud free tier, Ubuntu 20.04)
# 1. Build llama.cpp commit e6443bd, Release, GGML_NATIVE=ON.
#    For the KleidiAI build: GCC 10 (KleidiAI v1.32.0 does not build with GCC 9.4),
#    cmake >= 3.18, -DGGML_CPU_KLEIDIAI=ON.
# 2. Download LFM3-1.7B-QAD-Q4_0.gguf from Liquid AI's LFM3-1.7B-GGUF release.
# 3. Start the server on a test port with the command above.
# 4. Run the same 24-prompt tool-call suite, 3+ runs per config,
#    temperature 0.1, thinking off, max_tokens 120, and record
#    generation tok/s, prompt tok/s, wall time, and tool accuracy.
```

## Files

- `results/benchmarks.md` — the full measured tables behind this README:
  thread/batch tuning, quantisation sweep, KleidiAI ON vs OFF, prefetch,
  pipelining, and the `--no-repack` A/B, with exact configs and dates.
- `index.html` — a standalone side-by-side comparison page (Baseline vs
  Tuned) with the real measured numbers and a Replay button. No external
  dependencies; open it in any browser.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Naresh Babu Nuli.
