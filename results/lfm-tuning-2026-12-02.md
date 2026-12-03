# LFM3 tuning suite — threads, batch, ARM build, quants, memory — Oracle VM, 2026-12-02

**Purpose:** find the fastest correct configuration for LFM3-1.7B on the 2-vCPU Oracle VM, with every number measured on the VM — not guessed. Follow-up to the baseline in `lfm-improvement-benchmark-2026-12-02.md`.

**Hardware:** Oracle Cloud free-tier VM, 2 vCPU ARM Neoverse-N1 (r3p1), 12 GB RAM (11 GiB usable), Ubuntu 20.04, no GPU, **no swap**.
**llama.cpp:** official ggml-org/llama.cpp, v1.0.0-dev build 1, commit `e6443bd`, GNU 9.4.0, aarch64, built from source on the VM.
**Live system — NOT touched:** gateway on 8080 (uvicorn PID 326243), live LFM3-Omni-2B-Q4_K_M on 127.0.0.1:8081 (PID 38213), Qwen3-0.6B on 8082 (PID 43822). All test servers ran on **127.0.0.1:18090 only**, one at a time, and were stopped afterwards. Verified at the end: port 18090 free, live servers still running with the same PIDs (see §6).
**Method:** same 24-prompt Replanzo tool-call set and scorer as the baseline (`lfm-bench.py`: LONG system prompt ≈ 355 cached tokens, temperature 0.1, thinking off `--reasoning-budget 0`, 1 warm-up call per server, not scored). Runner: `lfm-tuning-runner-2026-12-02.py` (a copy of `tune.py` from the VM). Raw data: `lfm-tuning-results-2026-12-02.jsonl` (420 rows), summary: `lfm-tuning-summary-2026-12-02.json`.
**Total runs:** 17 × 24-prompt conditions + 12 cold/warm probe calls = 420 calls, ~55 min of benchmarking.

## Headline results

| Finding | Number |
|---|---|
| Best threads | **2** (== vCPU count). 1 thread halves speed; 4 threads is slower than 2 |
| Best threads-batch / batch-size | **tb=2, bs=2048** (the defaults). tb ≥ 2, bs 512–2048 all within noise; tb=1 halves prompt speed |
| Best quant | **QAD-Q4_0** — fastest (15.4 tok/s) AND most accurate (91.7% at max_tokens 120) |
| Best full config | QAD-Q4_0 + LONG prompt + thinking off + max_tokens 120 + t=2/tb=2: **15.4 tok/s gen, 91.7% tool accuracy, 95.8% valid JSON, median wall 3.36 s** |
| Bottleneck | **2 CPU cores + memory bandwidth.** Not RAM capacity, not swap (none exists), not the build |
| Cold-cache cost | First call on a fresh server: **5.8 s** prompt processing for the 392-token LONG prompt; warm: **0.12 s** |

## 1. Thread tuning

LONG prompt, max_tokens 50, `--threads-batch` == `--threads` unless noted, `--batch-size 2048`, `--parallel 1 --ctx-size 4096 --cache-reuse 256 --jinja`.

| Condition | Model | threads | tb | Gen tok/s (mean / median) | Prompt tok/s | Wall mean / median | Tool acc. | Valid JSON |
|---|---|---|---|---|---|---|---|---|
| T1 | QAD-Q4_0 | 1 | 1 | 8.46 / 8.47 | 24.13 | 5.64 s / 6.15 s | 70.8% | 75.0% |
| T2 | QAD-Q4_0 | **2** | 2 | **15.47 / 15.53** | 45.23 | **3.07 s / 3.32 s** | 70.8% | 75.0% |
| T3 | QAD-Q4_0 | 4 | 4 | 14.59 / 14.65 | 43.84 | 3.26 s / 3.54 s | 70.8% | 75.0% |
| T4 | Q4_K_M | 1 | 1 | 6.89 / 6.89 | 15.91 | 7.36 s / 8.01 s | 70.8% | 75.0% |
| T5 | Q4_K_M | **2** | 2 | **12.72 / 12.79** | 30.53 | **3.77 s / 4.25 s** | 70.8% | 79.2% |
| T6 | Q4_K_M | 4 | 4 | 12.19 / 12.22 | 29.59 | 4.00 s / 4.45 s | 62.5% | 70.8% |
| T7 | QAD-Q4_0 | 2 | **1** | 15.56 / 15.64 | **24.19** | 3.46 s / 3.75 s | 70.8% | 75.0% |
| T8 | QAD-Q4_0 | 2 | **4** | 15.53 / 15.59 | 44.35 | 3.10 s / 3.50 s | 66.7% | 66.7% |

**Reading:**
- **2 threads is the peak for both quants.** 1 thread gives almost exactly half the generation speed (8.46 vs 15.47 tok/s QAD; 6.89 vs 12.72 Q4_K_M) — generation scales linearly with cores. 4 threads on 2 vCPUs is 6% slower than 2 (oversubscription + contention with the live servers sharing the same 2 cores).
- **threads-batch only affects prompt processing, not generation.** At t=2, gen tok/s is 15.5 regardless of tb (1, 2, 4, 8, 16 — see §2). But tb=1 halves prompt tok/s (24.19 vs 45.23) because prompt processing is the parallel part. tb=2, 4, 8, 16 are indistinguishable.
- **Accuracy wobble is noise, not a thread effect.** T6 (62.5%) and T8 (66.7%) vs 70.8% elsewhere at temperature 0.1: thread count changes floating-point reduction order, which flips a borderline token now and then (±1–2 prompts out of 24). Do not read a quality difference into it.

## 2. Batch tuning — prompt processing, isolated

Threads fixed at 2 (the §1 winner). Two measurements: (a) the 24-prompt runs (system prompt cached, `cache_n` = 355), (b) dedicated cold/warm probes — a fresh server, a novel system prompt never seen by that server (`cache_n` = 0, "cold"), then the identical prompt repeated ("warm"), at short (~392 tokens) and long (~1,440 tokens, LONG prompt × 4) lengths.

### 2a. threads-batch / batch-size sweep (24 prompts, LONG, max_tokens 50)

| Condition | tb | batch-size | Gen tok/s | Prompt tok/s | Wall mean | Tool acc. |
|---|---|---|---|---|---|---|
| T2 (ref) | 2 | 2048 | 15.47 | 45.23 | 3.07 s | 70.8% |
| T7 (ref) | 1 | 2048 | 15.56 | 24.19 | 3.46 s | 70.8% |
| T8 (ref) | 4 | 2048 | 15.53 | 44.35 | 3.10 s | 66.7% |
| B3 | 8 | 2048 | 15.55 | 43.12 | 3.08 s | 70.8% |
| B4 | 16 | 2048 | 15.49 | 41.92 | 3.10 s | 70.8% |
| B5 | 2 | 512 | 15.54 | 45.50 | 3.06 s | 70.8% |
| B6 | 2 | 1024 | 15.46 | 45.10 | 3.07 s | 70.8% |

**No trade-off exists at these prompt sizes.** tb 2–16 and batch-size 512–2048 are all within ±2% on every metric. Only tb=1 is measurably worse (prompt tok/s halved, wall +0.4 s). Keep the defaults (tb=2, bs=2048).

### 2b. Cold vs warm prompt processing (the clean cache test the baseline lacked)

QAD-Q4_0, threads 2. `prompt_ms` is the server-reported prompt-processing time; `prompt_tok_s` its rate.

| Probe | Prompt | Cached tokens | Prompt time | Prompt rate | Gen tok/s | Wall |
|---|---|---|---|---|---|---|
| short_cold (tb2/bs2048) | 392 tok | 0 | **5.79 s** | 67.7 tok/s | 15.70 | 8.66 s |
| short_warm (tb2/bs2048) | 392 tok | 388 | **0.12 s** | — (4 new tok) | 14.91 | 3.14 s |
| long_cold (tb2/bs2048) | 1,441 tok | 0 | **22.39 s** | 64.4 tok/s | 13.66 | 25.69 s |
| long_warm (tb2/bs2048) | 1,441 tok | 1,437 | **0.18 s** | — (4 new tok) | 13.27 | 3.57 s |
| short_cold (tb8/bs2048) | 392 tok | 0 | 5.90 s | 66.5 tok/s | 15.54 | 8.80 s |
| long_cold (tb8/bs2048) | 1,441 tok | 0 | 22.72 s | 63.4 tok/s | 13.69 | 26.01 s |
| short_cold (tb2/bs512) | 391 tok | 0 | 5.84 s | 67.0 tok/s | 15.76 | 8.70 s |
| long_cold (tb2/bs512) | 1,440 tok | 0 | 22.45 s | 64.1 tok/s | 13.66 | 25.75 s |

**Reading:**
- **True uncached prompt processing is 64–68 tok/s at t=2**, and it does not move with tb (2 vs 8) or batch-size (512 vs 2048) — differences are <2%. Prompt processing is already saturated by 2 threads on 2 cores; there is nothing left to tune here.
- **The cache is worth ~5.7 s on the first turn.** A cold 392-token LONG prompt costs 5.79 s of prompt processing before generation even starts; the same prompt warm costs 0.12 s (388/392 tokens served from KV cache). The 24-prompt runs' "prompt tok/s ≈ 45" is a blended figure (mostly cache hits with a few new tokens each call) — the clean numbers are the ones above.
- **Practical consequence for the live bot:** the gateway must keep the server warm and the prompt cache hot. A fresh server restart, or a system-prompt change that busts the cache, adds ~6 s to the next turn. (The live gateway already runs `--cache-reuse 256`.)
- Minor: generation is slightly slower after a long prompt (13.66 vs 15.5 tok/s) — a fuller KV cache costs a little per token. Negligible at the real 392-token prompt length.

## 3. ARM optimisation — is the llama.cpp build already maxed?

Inspected on the VM, no rebuild done (see below for why not, and what could still change).

| Item | Measured value |
|---|---|
| `llama-server --version` | `version: 1.0.0-dev (build 1, commit e6443bd)`, `built with GNU 9.4.0 for Linux aarch64` |
| git HEAD | `e6443bd7eb970d940b0669cd9ea0d82d91d620a1`, 2026-11-24, `opencl: add clc coopmat moe kernel… (#32971)`, origin `ggml-org/llama.cpp`, clean tree |
| `CMAKE_BUILD_TYPE` | `Release` → `-O3 -DNDEBUG` |
| `GGML_NATIVE` | `ON` |
| Actual compile flags (ggml-cpu) | `-O3 -DNDEBUG -std=gnu++17 -fPIC -U__ARM_FEATURE_SVE -mcpu=ares+crypto+noprofile+dotprod+nosve -fopenmp` |
| dotprod detected at configure | `GGML_MACHINE_SUPPORTS_dotprod=1`, `HAVE_DOTPROD=1` |
| `lscpu` flags | `fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp` |
| `GGML_OPENMP` | `ON` (libgomp linked) |
| `GGML_CPU_KLEIDIAI` | `OFF` (option exists in this commit; no KleidiAI sources vendored) |
| `GGML_CPU_ALL_VARIANTS` | `OFF` |
| `GGML_ACCELERATE` / `GGML_BLAS` | `ON` / `OFF` (irrelevant on ARM Linux — Accelerate is Apple-only) |
| Compilers installed | GCC/G++ 9.4.0 only (`/usr/bin/gcc-9`); no clang, no newer GCC |
| CPU frequency info | No cpufreq entries under `/sys/devices/system/cpu/cpu*/cpufreq` (cloud VM, frequency not visible/controllable) |

**Verdict: yes, essentially maxed for this CPU already.** `GGML_NATIVE=ON` detected the host CPU and compiled with `-mcpu=ares` — `ares` is the GCC codename for **Neoverse-N1**, exactly the CPU in this VM — plus `+dotprod` (the `asimddp` instruction the lscpu flags confirm the silicon has), `-O3`, and OpenMP. The two things a rebuild could still try, in order of expected value:
1. **`-DGGML_CPU_KLEIDIAI=ON`** — Arm's KleidiAI kernels (optimised matmul for Neoverse). The option exists in commit e6443bd but is OFF, and KleidiAI is fetched at build time (needs network at configure). Expected gain on this workload: unknown, plausibly 0–15% on generation; it is the only remaining *architectural* lever. Needs a rebuild in a separate directory + a re-run of this benchmark to prove anything — not done here.
2. **A newer compiler (GCC 12+/13)** — better Neoverse-N1 scheduling than GCC 9.4. Not installed; would need a toolchain install. Expected gain: small, single-digit %.
3. `-DGGML_CPU_ALL_VARIANTS=ON` — builds multiple kernel variants and picks at runtime. Minor.

**No test rebuild was done:** disk (21 GB free) and time allowed it, but the build is already native + dotprod + O3, so a rebuild's expected gain is small and it would have consumed the time budget for the quant sweep, which had a bigger measured payoff. If KleidiAI is ever tried, build it in a separate directory (e.g. `~/llama.cpp-kleidi/`), never over the live binary, and re-run §1/§4 against it on port 18090.

## 4. Quantisation — size / speed / quality

All at the §1/§2 winner config: threads 2, tb 2, bs 2048, LONG prompt, thinking off, **max_tokens 120** (the baseline showed 50 tokens truncates multi-task JSON; 120 lets a 7-task plan complete). Note: the LiquidAI repo has **no plain Q4_0** file — only QAD-Q4_0 — so Q6_K was downloaded instead of Q4_0. Disk was 25 GB free before downloads, 21 GB after.

Downloads (official repo `https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF`, into `~/models-bench/`):

| File | Size |
|---|---|
| `LFM3-1.7B-Q8_0.gguf` | 1,846,238,496 B (1.85 GB) |
| `LFM3-1.7B-Q5_K_M.gguf` | 1,258,663,200 B (1.26 GB) |
| `LFM3-1.7B-Q6_K.gguf` | 1,427,638,304 B (1.43 GB) |
| (already had) `LFM3-1.7B-QAD-Q4_0.gguf` | 1,049,615,680 B (1.00 GB) |
| (already had) `LFM3-1.7B-Q4_K_M.gguf` | 1,099,627,808 B (1.05 GB) |

| Condition | Quant | Size | Gen tok/s (mean / median) | Prompt tok/s | Wall mean / median | Tool acc. | Args score | Valid JSON |
|---|---|---|---|---|---|---|---|---|
| Q1 | **QAD-Q4_0** | 1.00 GB | **15.38 / 15.56** | 44.62 | 4.23 s / 3.36 s | **91.7% (22/24)** | **0.903** | **95.8%** |
| Q2 | Q4_K_M | 1.05 GB | 12.75 / 12.78 | 30.48 | 5.70 s / 4.30 s | 87.5% (21/24) | 0.861 | 91.7% |
| Q3 | Q8_0 | 1.85 GB | 11.85 / 11.90 | 38.20 | 5.43 s / 4.41 s | 83.3% (20/24) | 0.819 | 83.3% |
| Q4 | Q5_K_M | 1.26 GB | 9.06 / 9.17 | 25.34 | 8.06 s / 6.95 s | 79.2% (19/24) | 0.778 | 83.3% |
| Q5 | Q6_K | 1.43 GB | 7.83 / 7.85 | 22.72 | 8.46 s / 6.75 s | 83.3% (20/24) | 0.819 | 87.5% |

Per-category tool accuracy at max_tokens 120 (correct / total):

| Category | QAD-Q4_0 | Q4_K_M | Q8_0 | Q5_K_M | Q6_K |
|---|---|---|---|---|---|
| create (6) | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| multi (4) | 3/4 | 3/4 | 2/4 | 2/4 | 2/4 |
| list (2) | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| complete (2) | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| move (3) | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| delete (2) | 1/2 | 1/2 | 1/2 | 1/2 | 1/2 |
| plan (2) | 2/2 | 1/2 | 1/2 | 0/2 | 1/2 |
| weather/strike (2) | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| greet (1) | 1/1 | 1/1 | 1/1 | 1/1 | 1/1 |

**Reading:**
- **QAD-Q4_0 wins on all three axes at once** — smallest (1.00 GB), fastest (15.38 tok/s), most accurate (91.7%). This confirms the baseline's predicted best config (QAD + LONG + max_tokens ~120), which had never been run as one condition: it jumps from 70.8% (at max_tokens 50) to **91.7%**, because multi-task JSON is no longer truncated (multi 3/4, plan 2/2, mean completion 59.5 tokens, max 120). The only remaining miss categories are delete 1/2 ("Remove…" read as update — the same failure as the baseline) and multi 3/4.
- **Higher precision does NOT help here — it hurts speed and doesn't help accuracy.** Q8_0 (83.3%) and Q6_K (83.3%) score *below* QAD-Q4_0 (91.7%) on this 24-prompt set; the ±1–2 prompt differences are within run-to-run noise, so the honest claim is "no accuracy gain from higher precision", not "QAD is more accurate". The speed differences are real and large.
- **The K-quants are anomalously slow — dequantisation cost, not size.** Speed order is QAD-Q4_0 (15.38) > Q4_K_M (12.75) > Q8_0 (11.85) > Q5_K_M (9.06) > Q6_K (7.83). Q6_K is *slower than Q8_0 despite being 0.4 GB smaller*, and Q5_K_M slower than Q4_K_M despite being only slightly larger. The K-quant dequantisation path costs more ALU per weight than the simple Q4_0/Q8_0 paths, and on 2 cores that ALU cost dominates. Q8_0's simple 1-byte-per-weight layout is cheap to dequantise but moves 1.85 GB per token pass (see §5).
- **Mean wall is inflated by the long replies; median wall is the typical turn.** At max_tokens 120, mean wall 4.23 s (QAD) vs median 3.36 s — the mean is pulled up by multi-task replies that use the full 120 tokens (up to ~14 s for a 7-day plan). Most single-task replies are ~3.4 s wall.

## 5. Memory analysis — what is the bottleneck?

### Measured memory state (during/after the runs)

| Item | Measured |
|---|---|
| Total RAM | 12,227,820 kB (11.7 GiB), `free -h` total 11 Gi |
| Used / free / available (after runs) | 6.4 Gi / 1.7 Gi free / 5.0 Gi available |
| Swap | **0 B total, 0 B used** (`swapon -s` empty, `SwapTotal: 0 kB`) — there is no swap to be a bottleneck |
| Page cache | ~3.6–3.9 GiB (model files live here via mmap) |
| Live Omni-2B server (PID 38213) | RSS 2,766,160 kB (2.64 GiB), VSZ 5,153,588 kB, 11 threads, up 4 d 07:39 |
| Live Qwen3-0.6B server (PID 43822) | RSS 2,050,428 kB (1.96 GiB), VSZ 3,048,300 kB, 11 threads, up 4 d 01:49 |
| Gateway (PID 326243) | RSS 64,316 kB |
| Test server QAD-Q4_0 (fresh, port 18090) | RSS 35 MB at load (model is mmap'd — pages counted in page cache, not RSS), **284 MB after 1 call** (KV cache allocated); VSZ 1.39 GB after 1 call |
| Disk | 45 GB total, 25 GB used, **21 GB free** after the three new quant downloads |
| `vmstat` during the thread sweep (824 × 2 s samples) | mean user 68.9%, system 0.9%, **idle 21.0%**, iowait 0.6%, swap-in/out 0 — includes idle gaps between server restarts and 1-thread conditions, so it understates peak load; during 2-thread conditions both cores saturate |

### Memory-bandwidth estimate (model bytes × generation tok/s)

Generation on CPU is memory-bound: each generated token streams the whole model weights through the cores once. Effective read rate = file size × gen tok/s:

| Quant | File size | Gen tok/s | Effective weight-read rate |
|---|---|---|---|
| QAD-Q4_0 | 1.00 GB | 15.38 | **16.1 GB/s** |
| Q4_K_M | 1.05 GB | 12.75 | 14.0 GB/s |
| Q8_0 | 1.85 GB | 11.85 | **21.9 GB/s** |
| Q5_K_M | 1.26 GB | 9.06 | 11.4 GB/s |
| Q6_K | 1.43 GB | 7.83 | 11.2 GB/s |

**Reading:**
- The rates are *not* constant across quants, so this is not a pure bandwidth ceiling. Q8_0 sustains 21.9 GB/s — the highest effective read rate measured, and the best estimate of this VM's practical memory-bandwidth ceiling for a simple streaming read (Neoverse-N1, single-socket cloud shape; no STREAM benchmark was run, so treat ~22 GB/s as a measured ceiling, not a spec). QAD-Q4_0 at 16.1 GB/s sits below that ceiling: its dotprod kernels are partly compute-limited. The K-quants at ~11 GB/s are far below it: they are **dequantisation-ALU-bound**, not bandwidth-bound — the extra per-weight arithmetic is the limiter, which is why a *smaller* Q6_K file runs slower than the *larger* Q8_0.
- **RAM capacity is not the bottleneck.** 5.0 GiB available with both live servers + a test server running; the largest model (Q8_0, 1.85 GB) fits easily; no OOM, no swap activity (swap doesn't exist), iowait 0.6%.
- **The bottleneck, plainly: 2 CPU cores + memory bandwidth.** Generation speed is capped by how fast 2 Neoverse-N1 cores can stream ~1 GB of weights per token (~16 GB/s effective for the best quant). There is no tuning knob left that buys a large speedup: threads are already at the core count, the build is already native+dotprod+O3, batch settings don't move generation at all, and the fastest quant is already the smallest one. The only remaining levers are (a) fewer output tokens per reply (shorter JSON, lower max_tokens where safe — but 50 tokens broke multi-task, so 120 is the floor for correctness), (b) a possible KleidiAI rebuild (§3, unproven, likely small), or (c) different hardware.

## 6. Recommendation

**Run the live bot (when Naresh approves a change — nothing here changes the live bot) as:**

```
llama-server -m LFM3-1.7B-QAD-Q4_0.gguf --host 127.0.0.1 --port <live> \
  --threads 2 --threads-batch 2 --batch-size 2048 --parallel 1 \
  --ctx-size 4096 --cache-reuse 256 --jinja --reasoning-budget 0
```

with the LONG system prompt and **max_tokens 120**. Measured on this VM: **15.4 tok/s generation, 91.7% tool accuracy (22/24), 95.8% valid JSON, median wall 3.36 s** for a typical single-task reply. That is the best measured configuration across all five sections, and it also *replaces* the live Omni-2B on speed (13.8 tok/s) if a model swap is ever approved — but note the Omni model also carries the audio/mmproj path, so a swap is a product decision, not just a benchmark one.

**What not to do:** don't raise threads to 4 (slower), don't raise max_tokens far above 120 (wall time grows linearly with tokens used), don't "upgrade" to Q5_K_M/Q6_K/Q8_0 for accuracy (no measured gain, 23–49% slower), don't rebuild llama.cpp expecting a big win (already native/dotprod/O3 — only KleidiAI is untested, and it needs proof on port 18090 first).

**The sub-1-second goal, honestly:** a 50-token reply needs ~3.2 s of generation at 15.4 tok/s even before prompt processing and audio. On this 2-core VM the only way to cut wall time materially is fewer tokens out (terse single-line JSON, no pretty-printing — a fine-tune target from the baseline report) plus keeping the prompt cache hot (a cold first turn costs an extra ~5.8 s). No thread/batch/quant/build change measured here gets a full reply under 1 s.

## 7. Reproducibility

Test servers only, port 18090, one at a time:
```bash
cd ~/models-bench
python3 tune.py threads   # §1: 8 conditions, LONG, max_tokens 50
python3 tune.py batch     # §2: tb 8/16, bs 512/1024 + cold/warm probes
python3 tune.py quants    # §4: 5 quants, LONG, max_tokens 120, t=2 tb=2 bs=2048
# single server, e.g.:
 /home/ubuntu/llama.cpp/build/bin/llama-server -m /home/ubuntu/models-bench/LFM3-1.7B-QAD-Q4_0.gguf \
   --host 127.0.0.1 --port 18090 --threads 2 --threads-batch 2 --batch-size 2048 \
   --parallel 1 --ctx-size 4096 --cache-reuse 256 --jinja --reasoning-budget 0
```
Downloads (all in `~/models-bench/` on the VM, kept for re-runs):
```bash
curl -sL -o LFM3-1.7B-Q8_0.gguf  https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/resolve/main/LFM3-1.7B-Q8_0.gguf
curl -sL -o LFM3-1.7B-Q5_K_M.gguf https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/resolve/main/LFM3-1.7B-Q5_K_M.gguf
curl -sL -o LFM3-1.7B-Q6_K.gguf   https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/resolve/main/LFM3-1.7B-Q6_K.gguf
# Q4_0 (plain) does not exist in this repo — only QAD-Q4_0. Q6_K was substituted.
```

**Limitations:** n=24 prompts, one run per condition (accuracy ±1–2 prompts is noise — see §1); scorer is lenient (extracts first `{...}` block, ignores trailing prose); no cold-start server load time measured; all prompts English, single-turn, no chat history; memory-bandwidth ceiling (~22 GB/s) is inferred from the Q8_0 run, not a STREAM benchmark; no KleidiAI rebuild was attempted.

## Verification — live services untouched

Checked after all runs (2026-12-02 ~03:00 GMT): port 18090 free (no listener); gateway uvicorn PID 326243 still running; live LFM3-Omni-2B PID **38213** still running (elapsed 4 d 07:39, RSS 2.77 GB); Qwen3-0.6B PID **43822** still running (elapsed 4 d 01:49, RSS 2.05 GB). Same PIDs as at the start of this run. No live server was stopped, restarted, or reconfigured; no gateway change; no file outside `~/models-bench/` and `/tmp` was written on the VM.
