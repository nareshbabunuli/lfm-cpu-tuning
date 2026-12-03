# LFM3 CPU — KleidiAI clean A/B, GEMV profile, and the road to 24 tok/s — Oracle ARM VM, 2026-12-03

**Status: COMPLETE — publish-ready, 2026-12-03 00:43 GMT. All 5 steps done. The verdict is that 24 tok/s was NOT reached; nothing in this report is fabricated and every number below is measured.**

**Headline verdicts (measured, not claimed):**
- **KleidiAI: ADOPT (reproduced).** KleidiAI-only decode gain, same gcc-10 both sides: Q4_K_M **+13.0%** server / +15.6% llama-bench; QAD-Q4_0 **+8.1%** / +11.3%. No accuracy regression (93/96 tool-agreement). Expected live: ~13.8 → ~15.5 tok/s. Still needs Naresh's go-ahead; NOT done live.
- **24 tok/s: NOT reached, and not achievable on this VM by any measured or credibly-modelled route.** Best measured decode is **17.50 tok/s** (QAD-Q4_0, KleidiAI ON, server). T-MAC LUT GEMV, measured in a standalone micro-benchmark, is **6.6–8.0× slower** than dequant+SDOT — do not port it. Gope's layout is already banked (repack); SAIL is PIM hardware and T-SAR is ternary/ISA extensions — neither can run on Neoverse-N1. Optimistic stacking of all remaining unproven levers lands at ~19–21 tok/s bench / ~18–19 server. Recommend revising the target to ~20 tok/s or revisiting hardware.
- **Single biggest remaining cost: the repack Q4_K GEMV kernel** — 58.4% of ON decode, 715.66 MB/token, IPC 1.73, 52% backend stall. All of the KleidiAI gain is the Q6_K path; the Q4_K path is sample-identical ON vs OFF (696 vs 692).
- **Live system NOT touched:** gateway 8080 (PID 326243), live LFM3-Omni-2B on 8081 (PID 38213), Qwen3-0.6B on 8082 (PID 43822) — same PIDs before and after every run. All test servers on 127.0.0.1:18090 only, stopped afterwards, port 18090 free. No live rebuild, restart, or reconfiguration.

**Hardware (frozen):** Oracle free tier, 2 vCPU ARM Neoverse-N1 r3p1, 12 GB RAM, Ubuntu 20.04, no GPU, no swap. NEON + DotProd (`asimddp`); no SVE / I8MM / SME.
**Software:** llama.cpp commit `e6443bd`, Release, `GGML_NATIVE=ON`, `GGML_CPU_REPACK=ON`, venv cmake 3.31.10. Models: LFM3-1.7B-Q4_K_M (sha256 `3793e1e6…05c93c4`), LFM3-1.7B-QAD-Q4_0 (`43a7d09a…e572a7452`).
**Method:** same 24-prompt Replanzo tool-call suite, threads 2, temperature 0.1, thinking off, throughout. Per-stage comparisons after every stage are in §§1–5.

## 1. Step 1 — KleidiAI live-rebuild validation (clean A/B, reproduced)

The 2 Dec claim (+7–15%) was confounded in presentation, not in measurement: the 2 Dec report already compared ON vs OFF-gcc10, but this session **reproduced it independently** with both builds verified from scratch and every condition run twice.

Build verification (no rebuild needed): `diff -rq` of `ggml/src` and `src` between live tree and both test trees — no differences; CMakeCache Release/gcc-10/NATIVE+REPACK, `GGML_CPU_KLEIDIAI=ON` vs `OFF`; ON binary has 23 dynamic / 98 total kleidiai symbols, OFF 0/0. Live tree is gcc-9, OFF-gcc10; both test sides are gcc-10, so the comparison below is KleidiAI-only.

### 1a. Server, 24 prompts, threads 2 (mean of 2 reps; reps agree within ~1%)

| Config | Metric | OFF-gcc10 | ON | Δ |
|---|---|---|---|---|
| A Q4_K_M LONG 50 | decode tok/s | 13.57 | **15.34** | **+13.0%** |
| | prompt tok/s | 33.40 | 37.55 | +12.4% |
| | wall mean | 3.51 s | 3.18 s | −9.5% |
| | tool accuracy | 66.7–70.8% | 66.7% | no change |
| G QAD LONG 120 | decode tok/s | 16.19 | **17.50** | **+8.1%** |
| | prompt tok/s | 46.78 | 44.16 | −5.6% |
| | wall mean | 4.12 s | 3.89 s | −5.6% |
| | tool accuracy | 83.3–87.5% | 87.5–91.7% | +2 prompts pooled, noise |

Pooled accuracy OFF 74/96 vs ON 75/96; tool-agreement 93/96. Valid JSON no regression.

### 1b. llama-bench (pp512 / tg128, 3 reps)

| Model | Test | OFF-gcc10 | ON | Δ |
|---|---|---|---|---|
| Q4_K_M | pp512 | 41.54 | 46.54 | +12.1% |
| Q4_K_M | tg128 | 14.54 | 16.80 | +15.6% |
| QAD-Q4_0 | pp512 | 68.32 | 59.40 | **−12.8%** (prefill regression reproduced) |
| QAD-Q4_0 | tg128 | 17.38 | 19.35 | +11.3% |

One outlier excluded honestly: the driver's OFF tg128 (13.82 / 16.11) was a transient slow session; a tight per-rep re-run 25 min later reproduced the 2 Dec values (14.50 ± 0.09, 17.16 ± 0.43). Using the outlier would have inflated gains ~6 points — not claimed.

### 1c. Compiler vs KleidiAI, and the recommendation

gcc-10 alone is ~+7% decode vs the live gcc-9 build. So ON vs live: A decode 12.63 → 15.34 = **+21.4% total** (~7% compiler + ~13% KleidiAI). **ADOPT:** rebuild live llama.cpp with `GGML_CPU_KLEIDIAI=ON`, GCC 10, venv cmake 3.31.10, same commit/flags, keep the gcc-9 build as rollback, smoke-test on a test port first, then swap 8081/8082. Needs Naresh's go-ahead; NOT done. Expected live ~13.8 → ~15.5 tok/s; a 50-token reply ~3.6 s → ~3.3 s decode. Still not sub-second. QAD's prefill regression (−13%) means the best config's wall gain is only −5.6% — do not switch quant on this basis.

**Runtime kernel selection (verified, not just the build flag):** verbose bench logs show the buffer split — ON Q4_K_M: `CPU_KLEIDIAI` 436.78 MiB, `CPU_REPACK` 715.66 MB; OFF: `CPU_REPACK` 1089.83 MB. Perf confirms the Kai kernel runs in decode (28.3% of ON samples) and the repack Q6_K kernel is absent in ON. KleidiAI is really executing, not merely compiled in.

Full detail + raw data: `kleidiai-gemv-vm-findings-2026-12-03.md`, `kleidiai-cleanab-2026-12-03/`.

## 2. GEMV profile — what remains after KleidiAI

### 2a. Tensor inventory (GGUF parsed directly; corrects the 2 Dec profile)

| Model | Q4_K | Q6_K | Q4_0 | F32 | Total |
|---|---|---|---|---|---|
| Q4_K_M | 136 tensors, 715.66 MB | 18 tensors, 374.17 MB | — | 133, 1.55 MB | 1,091.38 MB |
| QAD-Q4_0 | — | 1 tensor, 215.04 MB | 153 tensors, 824.78 MB | 133, 1.55 MB | 1,041.37 MB |

Q6_K tensors: `token_embd.weight` 215 MB + 12× `ffn_down` + 5× `attn_v`. **No separate `output.weight` exists** — lm_head is a view of `token_embd`, so the full 215 MB embedding is read every token. Per-token stream is therefore the full file: **1,091.38 MB (Q4_K_M)**, not the 876 MB used in the 2 Dec profile. Correct ceiling at the measured 29.8 GB/s RAM ceiling: **27.3 tok/s** (not 34). The live Omni-2B file has a byte-identical tensor inventory (same names/bytes), so the mechanism transfers exactly; its tok/s still needs one verification run on a test port.

### 2b. Where Q6_K runs — the new mechanism

KleidiAI converts all 18 Q6_K tensors to int8 **once at load** (436.78 MiB = 456,130,560 elements × 1 B + ~1.77 MiB scales, byte-exact) and dots them with plain SDOT — **no per-token Q6_K dequant**. Q4_K stays on the repack path in both builds. In QAD, the bulk Q4_0 also dispatches to KleidiAI (buffer 1088.5 MB) — the mechanism behind its prefill regression: KleidiAI's Q4_0 GEMM is slower than ggml's native NEON Q4_0 GEMM on N1, while its GEMV is faster. KleidiAI moves **more** bytes/token (+7.6% for Q4_K_M) yet is faster — the dequant removal outweighs the extra bytes.

### 2c. perf, 48-token decode windows (ON vs OFF, Q4_K_M)

Windows captured 48-token decodes (m02 EOS at 48 tokens), not 128 as briefed; per-token rates are unaffected and llama-bench tg128 covers 128-token timings.

| Counter | ON | OFF |
|---|---|---|
| Decode tok/s in window | 15.52 / 15.97 | 13.44 / 13.96 |
| Cycles/token | 368.1 M | 424.5 M (−13.3%) |
| Instructions/token | 637.9 M | 838.9 M (−24.0%) |
| IPC | 1.73 | 1.98 |
| Backend stall | **52.38%** | 42.78% |
| L1-dcache load misses/token | 6.24 M | 4.03 M (+54.8%) |

Symbol split (absolute samples, same 48 tokens): repack Q4_K GEMV **696 vs 692 — unchanged**; Q6_K path 518 (repack) → 335 (KleidiAI), **−35.3%**. **All of the KleidiAI gain is the Q6_K path.** Correction to the 2 Dec profile: the unlabelled `0x1c348/0x1c354` addresses appear in both builds, so they are not KleidiAI JIT kernels — that attribution is withdrawn.

### 2d. Cycle / time attribution (decode, Q4_K_M, ON build, 15.5 tok/s)

| Cost | Share of decode | Bytes/token | Time/token |
|---|---|---|---|
| **Repack Q4_K GEMV** (fused dequant + SDOT) | **58.4%** | 715.66 MB (60.9%) | ~37.7 ms |
| KleidiAI Q6_K GEMV (int8 SDOT, no dequant) | 28.3% | 458.03 MB (39.0%) | ~18.3 ms |
| of which lm_head alone | (in the 28.3%) | 262.14 MB (22.3%) | ~10.5 ms pro-rata |
| Unlabelled JIT addrs / attention / norms / conv / sampling | ~9% | KV ~3.7 MB | ~5.8 ms |

Dequant vs SDOT (honest bounds — perf cannot split fused kernels): **≥~47% of the Q6_K repack kernel's time is dequant/layout**, from the ON/OFF sample comparison with its assumption stated. For Q4_K, the repack ON/OFF experiment bounds layout/unpacking at ~38% of decode time. SDOT execution: ~45 GFLOP/s, **~24% of the ~190 GFLOP/s NEON SDOT peak** — the multiply is not the bottleneck. Effective bandwidth: ON 18.0 GB/s (60% of the 29.8 GB/s ceiling), OFF 14.8 GB/s.

**Single biggest remaining cost, plainly: the repack Q4_K GEMV kernel** — 58.4% of ON decode, 715.66 MB/token, fused dequant+SDOT at IPC 1.73 with 52% backend stall, bus at only ~60% of ceiling. Second is the KleidiAI Q6_K path (28.3%), whose lm_head alone is 262 MB/token of int8 — the price of the tied 128k-vocab embedding, which no kernel trick removes.

## 3. What load scheduling already proved — do not repeat

| Experiment | Result | Verdict |
|---|---|---|
| PRFM prefetch D2 (2 blocks ahead) | +1.5% (noise) | Rejected |
| PRFM prefetch D4 | −3% decode, L1 misses +33% | Rejected |
| Pipelining P1 (block-level scale double-buffer) | flat to −4.6% | Rejected |
| Pipelining P2 (P1 + subblock qs double-buffer) | −5.8% bench / −11% prompts, L1 misses +44.7%, stall 49.8% → 51.0% | Rejected |

Mechanism: the stream is perfectly sequential and the hardware prefetcher already covers it; the remaining stall is the within-block dequant chain and the KleidiAI Q6_K path, not the repack kernel's weight loads; P2 needed 24 live NEON registers of 32, so the compiler spilled to stack (+6.5% instructions). Any new pipelining attempt must be a different, register-efficient design with a stated register count — see §5.

## 4. Step 2 — T-MAC LUT GEMV (measured micro-benchmark — do NOT port)

Full report: `lfm-tmac-gope-sail-design-2026-12-03.md`; code + logs: `tmac-microbench-2026-12-03/` (VM copy `~/tmac-microbench/`). No llama.cpp tree was modified; no test server was started for this step; live untouched.

### 4a. Compatibility verdict for QAD-Q4_0: COMPATIBLE — no format blocker

T-MAC (Wei et al., EuroSys 2025) assumes uniform integer weights, bit-serial decomposition, tables built from activations only, and scales applied *after* lookup. Q4_0 fits exactly: `w = (code−8)·d`, one fp16 scale per 32 weights, no zero-point — the constant −8 offset maps directly onto T-MAC's bias term `B`, and per-block scales do **not** break LUT table reuse (tables never contain the scale). Adaptation would be layout-only: offline bit-plane repack + T-MAC `[K=4, M=32]` tiling, bias from precomputed per-block activation sums. No requantisation, and an exact (bit-identical) LUT form exists. **But compatibility ≠ speed** — see §4b.

### 4b. Standalone micro-benchmark (measured on the VM, gcc-10, `-O3 -march=armv8.2-a+dotprod`)

One realistic GEMV shape per run, single token, Q4_0 weights vs Q8 activation; (a) dequant + SDOT as in ggml vs (b) bit-serial LUT (4× 16-entry tables via NEON `TBL`, 4 bit-planes). Median of 20 reps (shape A) / 10 reps (shape B), cold weights.

| Shape | Baseline dequant+SDOT | Bit-serial LUT | LUT vs baseline |
|---|---|---|---|
| A 2048×7680 (ffn_down) | **2.065 ms, 4.28 GB/s** | 16.508 ms, 0.54 GB/s | **7.99× slower** (repeat run 7.90×) |
| B 7680×2048 | **2.076 ms** | 13.722 ms | **6.61× slower** |

Correctness exact: baseline-vs-LUT max|diff| = **0.0** both shapes (vs a scalar double-precision reference: identical 2.4e-4 / 6.1e-5 float-rounding-only diffs). The LUT streams the *same* bytes (bit-planes = 4 bits/weight), so there is no bandwidth saving to offset 4–8× more instructions per weight-group. Static objdump: baseline function 102 instructions (2 SDOT) vs LUT function 530 instructions (8 TBL).

Audit note: the agent's first run had a wrong baseline (nibble/activation pairing); the scalar reference caught it (max diff 1736.82), it was fixed with ZIP interleave, and the v1 log is kept but its numbers are not used. Caveat: perf counters were unavailable (`perf_event_paranoid=4` blocks `perf_event_open` for unprivileged users, sudo needs a password not supplied/sought), so cycles are derived from wall time × 2.87 GHz and labelled as such; L1 misses are not reported.

**Verdict: do NOT port T-MAC to this VM.** It replaces SDOT — already the cheapest part, 24% of peak — with 4–8× the vector instructions, without reducing bytes/token, so the 27.3 tok/s ceiling is untouched. This also bounds the full-LUT case (K4 in §5): the strongest open-source story has the weakest measured return on N1.

## 5. Steps 3–4 — different kernel designs (ranked, with designs)

Full investigation: `lfm-kernel-design-next-2026-12-03.md` (literature: LUT-GEMM Park et al. ICLR 2022; T-MAC Wei et al. EuroSys 2025; QServe; Vec-LUT; Arm "When do lookups beat multiplies?"). Ranked candidates:

| Rank | Experiment | Expected gain | Effort | Accuracy risk | Why |
|---|---|---|---|---|---|
| 1 | **K1 — Clean Q4_0 A/B + dispatch trace.** Requantise the *same* F16 weights to plain Q4_0; perf-record symbol split on QAD-Q4_0 decode; A/B vs Q4_K_M on the same kernel path | +5–15% if the confounded +15–20% QAD-vs-Q4_K_M gap is mostly dequant | Hours | Low–medium | Cheapest test of the biggest open question (is dequant ~20%?). No kernel code. Do first. |
| 2 | **K2 — lm_head-only Q6_K → Q4_0 requant.** −68 MB/token (~8% of the 1,091 MB stream) | +5–10% | 1–2 days | Medium–high (logits; hard gate: 24-prompt + perplexity + max logit difference) | Only byte reduction on the table; the only lever the ceiling arithmetic respects. |
| 3 | **K3 — Per-subblock 16-entry dequant table inside the repack GEMV.** One `TBL` per 16 weights instead of per-weight scale arithmetic; bit-identical by construction | 0–5% | 1–2 days | Low | Cheapest true kernel change; a negative result also bounds the full-LUT case. |
| 4 | **K4 — Full bit-serial T-MAC-style LUT GEMV** (see §4) | 0–15%, point estimate 0–5% | 1–2 weeks | Medium | Only if K1–K3 show the dequant chain is real. |

**Do NOT do:** pre-dequantised int8 layout (stream grows to ~1.56 GB/token, ceiling falls to ~19 tok/s — arithmetically infeasible); more load scheduling (refuted twice, §3); sub-4-bit (IQ1_S: 0% accuracy, 0% valid JSON); wider tiles / split-K (no mechanism — GEMV weights are used once per token regardless of tiling). Why Q8_0 being slower does not settle dequant: Q8_0 changes two variables at once (cheaper dequant, 1.85 GB/token); its 21.9 GB/s is the highest read rate measured (73% of ceiling) — it is bandwidth-bound. The dequant question must be tested at fixed bytes (Q4_0 vs Q4_K, both 4.5 bits/weight) — exactly K1.

Acceptance rule for any kernel experiment (all three parts): tok/s up **>5%** AND backend stall down **≥3pp** AND 24-prompt tool accuracy unchanged. Concrete K1/K2/K3 experiment designs are in the design file §5.

### 5a. Step 3 — Gope et al. (measured reading, not a port)

Paper: Gope, Mansell, Loh, Bratt (Arm), arXiv:2501.00032. Its 3–3.2× prefill / 2× decode headlines are vs old llama.cpp Q4_0 on 64-core Graviton; Table 1 batch-1 token-gen on 64 cores was flat (46.0 → 46.8 tok/s) and the 2× is batch ≥4 / low-thread conditional. The interleaved-weight-layout idea is **already banked** — it is what ggml's repack does (+60% decode measured), and Gope's Q4_0_8_8 (8 channels) is the same shape as repack's 8×4 tiling. Expected remaining gain on our decode: ~0–5%. **Do not port; run K1 instead** — it tests the same dequant question in hours instead of the 1–2 weeks a Gope port would take. If K1 shows plain Q4_0 ≈ Q4_K_M on the same kernel path, Gope's remaining premise dies with it.

### 5b. Step 4 — SAIL / T-SAR, and a different pipelining design (P3)

Neither paper is software pipelining for this VM. **SAIL** (Zhang et al., arXiv:2509.25853) is PIM SRAM hardware + one new instruction, gem5-simulator only — cannot run on N1; its 10.7× is not achievable here. **T-SAR** (Oh et al., arXiv:2511.13676) is ternary-only + ISA extensions, x86-AVX2 focus — cannot run on N1, and ternary is a model change (IQ1_S precedent: 0% accuracy). Only T-SAR's in-register table-build trick transfers, and it would optimise a kernel that is already 8× slower (§4b).

**P3 — "scale-early, row-pair, no-prefetch" pipelining** (new design, not yet implemented or measured): three changes to `ggml_gemv_q4_K_8x4_q8_K`, designed specifically to avoid P2's spill. It buffers only the 16-byte scale packet (2 GP registers, 0 extra NEON for next-block state), uses two interleaved dot chains for ILP, and issues zero PRFM (the hardware prefetcher already covers the sequential stream — proven by PRFM's failure). Exact budget **~20/32 live NEON registers (12 spare) vs P2's 24/32 + spill**. Point estimate 0–5%, most likely ~0% — the last cheap load-scheduling attempt only, after K1/K2/K3. If P3 also measures ~0%, load scheduling is closed as a direction. Full design + register budget: `lfm-tmac-gope-sail-design-2026-12-03.md` §4.3.

## 6. Step 5 — combined benchmark and the 24 tok/s assessment

**Independently successful optimisations so far (measured):** KleidiAI (+8–13% decode, §1) and repack layout (already in the baseline, +60% decode vs repack OFF). **Failed (measured):** PRFM prefetch, software pipelining (P1/P2), T-MAC LUT GEMV (6.6–8.0× slower, §4b), OpenSet tricks (flash attention no effect; n-gram speculation slightly slower, 11.7% draft acceptance; IQ1_S 0% accuracy), speculative decoding, ternary repacking. **Untested:** K1–K3 (§5), P3 (§5b, design only).

A combined run today would combine exactly one new thing (KleidiAI), so no separate combined run was performed — there is nothing else independently successful to combine. Combined projection (arithmetic, not a measured run): best measured decode 17.50 tok/s (QAD, KleidiAI ON) → 24 tok/s needs **+37%**, i.e. 26.2 GB/s sustained (88% of the 29.8 GB/s ceiling) vs 19.0 GB/s best ever measured. Optimistic stacking of KleidiAI + K1 + K2 lands at ~19–21 tok/s bench / ~18–19 server. **24 tok/s is not achievable on this VM by any measured or credibly-modelled route.** The ceiling is 27.3 tok/s (Q4_K_M) / 25.4 tok/s (KleidiAI ON, more bytes/token), so 24 would need the kernel to run at 88–94% of the RAM ceiling, up from 60% today. Sub-second 50-token replies remain arithmetically impossible (≥1.83 s at the ceiling).

**Recommendation:** (1) Adopt the KleidiAI live rebuild (go-ahead needed). (2) Run K1 next (hours, no kernel code) — it decides whether K3/K4 have a premise. (3) If K1 passes, do K2 + K3; if K1 fails, K2 alone is the only kernel-adjacent lever left. (4) For serving beyond this VM, OmniRoute / hosted inference remains the route for multi-user and sub-second — the local model stays single-user.

## 7. Reproducible-benchmark archive

Index: `lfm-benchmark-archive-2026-12-03.md` — entries E0–E6 covering the 36-question investigation, baseline (144 calls), tuning suite (420 calls), KleidiAI ON/OFF, Q4 profile + repack experiment, OpenSet strategies, PRFM prefetch + pipelining, with date, VM, commit, compiler/flags, model+quant, threads/batch, exact commands, result files with paths and locally computed sha256 hashes (~70 hashes), verdict, and what was NOT changed live. VM-only files are listed with VM paths and no hash claimed. Discrepancies flagged honestly (e.g. Q4_K_M file size 1,091,380,480 B vs 1,099,627,808 B for the same sha256; bytes/token 876 MB vs 1,090 MB; RAM ceiling 29.8 vs ~22 GB/s inferred). **E7 is now filled** with this round: clean KleidiAI A/B (report `kleidiai-gemv-vm-findings-2026-12-03.md`, sha256 `847e192f…44c481`; raw `kleidiai-cleanab-2026-12-03/`, summaries e.g. `kleidiai-cleanab-2026-12-03-kleidiai-r1-summary.json` sha256 `3d762cf6…a5f1473a5d2`), GEMV profile (raw `gemv-profile-2026-12-03/`), kernel designs (`lfm-kernel-design-next-2026-12-03.md`, sha256 `d6af2d1e…83f2`), and T-MAC/Gope/SAIL (`lfm-tmac-gope-sail-design-2026-12-03.md`, sha256 `5d7dbd4a…c64`; microbench `tmac-microbench-2026-12-03/`, code md5 `d38c3afa77c983f4ae6c88c89fe8d5e1`). **Not yet verified on the live model:** the planned Omni-2B A/B on a test port (E7's original planned content) was not run — the live model's tensor inventory was parsed and is byte-identical, but its tok/s still needs one verification run before any live swap.

## 8. Files

- This report: `lfm-kleidiai-gemv-next-2026-12-03.md`
- KleidiAI + GEMV: `kleidiai-gemv-vm-findings-2026-12-03.md`; raw `kleidiai-cleanab-2026-12-03/`, `gemv-profile-2026-12-03/`
- Kernel designs: `lfm-kernel-design-next-2026-12-03.md`
- T-MAC / Gope / SAIL / T-SAR / P3: `lfm-tmac-gope-sail-design-2026-12-03.md`; microbench code + logs `tmac-microbench-2026-12-03/`
- Archive index: `lfm-benchmark-archive-2026-12-03.md` (E7 filled, §7)
- Prior: `lfm-improvement-benchmark-2026-12-02.md`, `lfm-tuning-2026-12-02.md`, `kleidiai-test-2026-12-02.md`, `lfm3-q4-decode-profile-2026-12-02.md`, `openset-strategies-lfm3-1.7b-2026-12-02.md`, `lfm-prfm-gemv-experiment-2026-12-02.md` (+ `mlp-prefetch-test-`, `mlp-pipelining-test-2026-12-02.md`, patches in `mlp-pipelining-raw-2026-12-02/`)
- On the VM: `~/cleanab-2026-12-03/`, `~/gemv-profile-2026-12-03/`, `~/tmac-microbench/`, `~/models-bench/cleanab-bench.py`, test trees `~/llama.cpp-kleidiai`, `~/llama.cpp-off10` (live tree `~/llama.cpp` untouched)
