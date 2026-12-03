# PRFM + software-pipelining experiment in the repack GEMV kernel — LFM3-1.7B, Oracle ARM VM, 2026-12-02

**Verdict: NOT PROVED — DO NOT ADOPT. The 24–25 tok/s target was not reached by either
half of this experiment. Best decode stays ~16–17 tok/s.**

**Important note on provenance:** this experiment was *already implemented and benchmarked
earlier tonight* (prefetch 21:46–22:16 GMT, pipelining 22:59–23:41 GMT), before this
task was issued at 23:59 GMT. I did **not** re-run the builds — re-running them would
have repeated ~2 hours of VM work for the same numbers. Instead I independently
verified the prior runs against their raw data (bench JSON, perf stat output, 24-prompt
summaries — see §5) and consolidated both halves into this one verdict report, because
the task brief treated the pipelining half as "not yet implemented". It was implemented,
tested, and it failed. The two prior reports remain the primary records:
`mlp-prefetch-test-2026-12-02.md` and `mlp-pipelining-test-2026-12-02.md`.

**Live system NOT touched:** gateway 8080 (PID 326243), live LFM3-Omni-2B-Q4_K_M on
127.0.0.1:8081 (PID 38213), Qwen3-0.6B on 8082 (PID 43822) — same PIDs before and after
every run, verified again at the end of this verification (see §6). All test servers
ran on 127.0.0.1:18090 only and were stopped; port 18090 verified free afterwards.

## 1. What was supposed to be proved

From the 36-question investigation (`lfm3-cpu-investigation-questions.pdf`, Q12 p8,
Q26–Q28 pp12–13, Q19–Q20, Q31–Q35): decode is GEMV-bound, the repack kernel
`ggml_gemv_q4_K_8x4_q8_K` burns 59.19% of decode cycles, only ~23–35 cache lines are
in flight vs 136 the two Neoverse-N1 cores can track (68/core), backend stall 52.41%,
bus only 62% used (18.4 GB/s of a 29.8 GB/s ceiling), baseline 16.84 tok/s.
Hypothesis: software prefetch (`PRFM PLDL1KEEP`, 1–2 Q4_K blocks ahead) **combined with**
software pipelining (load block *i+1* while dotting block *i*) inside that kernel would
raise memory-level parallelism ~1.5×, to **24–25 tok/s** (ceiling 27.3 tok/s).
Acceptance rule (Q34/Q35): adopt only if tok/s rises **and** backend stall falls
**and** 24-prompt tool accuracy is unchanged. Sub-second 50-token replies remain
arithmetically impossible even at the ceiling (≥1.83 s).

## 2. The two halves — do not confuse them

| Experiment | What it actually was | When | Verdict |
|---|---|---|---|
| **Prefetch (D2 / D4)** — the "earlier rejected one" | `__builtin_prefetch` (PRFM PLDL1KEEP) for the weight block 2 or 4 blocks ahead at the top of the block loop in `ggml/src/ggml-cpu/arch/arm/repack.cpp`, 18 cache lines for the Q4_K block + 5 for Q8_K. Compile-time distance macro. No pipelining, no register double-buffering. | 21:46–22:16 GMT | **Rejected.** D2 +1.5% (inside noise), D4 −3% |
| **Software pipelining (P1 / P2)** — the "newer, deeper" one | True pipelining: P1 double-buffers block *b+1*'s per-block scales (d/dmin/q8_d/bsums, ~6 NEON regs) while dotting block *b*; P2 adds subblock-level double-buffering of `q8_qs` (4 regs) + c=0 `q4_cols` (8 regs). Guarded by `-DGGML_MLP_PIPE=1/2`; `#else` branch is the original code verbatim. | 22:59–23:41 GMT | **Rejected.** P1 flat to −4.6%, P2 −5.8% bench / −11% on Q4_K_M prompts |

Both were run on the same test tree lineage (llama.cpp commit e6443bd, Release,
`GGML_NATIVE=ON`, `GGML_CPU_REPACK=ON`, `GGML_CPU_KLEIDIAI=ON`, gcc-10), same model
(LFM3-1.7B-Q4_K_M, `~/models-bench/`), same 24-prompt Replanzo suite, threads 2.

## 3. Baseline reproduced

| Run | llama-bench decode tg128 | Prefill pp512 | Server decode (A, Q4_K_M LONG 50) |
|---|---|---|---|
| 36-question investigation | 16.84 tok/s | 46.99 tok/s | 15.60–16.32 tok/s |
| Prefetch-test session (baseline) | **16.48 tok/s** (16.65 / 16.31) | 46.92 | 14.88 tok/s, 66.7% acc |
| Pipelining-test session (baseline) | **16.02 / 15.78 tok/s** | 46.85 | 15.13 tok/s, 66.7% acc |

Session-to-session spread is ~3–4%; all deltas below are same-session comparisons.
Perf baseline (fresh): backend stall 52.41% (investigation) / 49.27% (prefetch session) /
49.80% (pipelining session), IPC 1.71–1.82. The absolute stall % is window-dependent;
the within-session delta is what counts.

## 4. Results — every variant

### 4a. Prefetch (test tree `~/llama.cpp-mlp` on the VM)

| Condition | Baseline | D2 (2 blocks ahead) | D4 (4 blocks ahead) |
|---|---|---|---|
| llama-bench decode tg128 | 16.48 tok/s | 16.55 / 16.73 tok/s (flat) | **16.03 / 16.09 tok/s (−3%)** |
| A Q4_K_M LONG 50, server | 14.88 tok/s, 66.7% | **15.12 tok/s (+1.6%)**, 66.7% | — (bench + perf only) |
| D QAD SHORT 50, server | 17.73 tok/s, 58.3% | 18.00 tok/s (+1.5%), 58.3% | — |
| G QAD LONG 120, server | 17.23 tok/s, 91.7% | 17.07 tok/s (−0.9%), 91.7% | — |
| Effective bandwidth (A) | 16.2 GB/s | 16.5 GB/s | — |

Perf stat, same 128-token decode, same script (D4 vs baseline): decode 15.55 → 14.82
tok/s (−4.7%), IPC 1.82 → 1.86, backend stall 49.27% → 48.09% (−1.2 pp, flat),
**L1-dcache load misses 860.1M → 1,140.5M (+33%)**, L1D refills +33%, bus_access_rd
flat (5.236G → 5.253G). Accuracy gate passed exactly (72/72 same tool-correct
verdict; prefetch cannot change the math, and it didn't) — but the speed gate failed:
tok/s did not rise.

Build verification: the D2 binary's `ggml_gemv_q4_K_8x4_q8_K` contains 6 `PRFM
PLDL1KEEP` sites; the baseline binary contains 0.

### 4b. Software pipelining (test tree `~/llama.cpp-pipe` on the VM)

| Build | llama-bench decode tg128 | A Q4_K_M LONG 50 | D QAD SHORT 50 | G QAD LONG 120 |
|---|---|---|---|---|
| Baseline (clean, no define) | 16.02 / 15.78 tok/s | 15.13 tok/s, 66.7% | 17.89 tok/s, 58.3% | 17.16 tok/s, 91.7% |
| P1 — block-level scale double-buffer | 15.55 / 15.82 (−2.9% / +0.3%) | 14.43 tok/s (**−4.6%**), 66.7% | 17.84 tok/s (−0.3%), 62.5% | 17.16 tok/s (0.0%), 91.7% |
| P2 — P1 + subblock qs double-buffer | 15.10 / 14.87 tok/s (**−5.8% / −5.8%**) | 13.47 tok/s (**−11.0%**), 66.7% | 17.87 tok/s (−0.1%), 58.3% | 17.17 tok/s (+0.1%), 91.7% |

Prefill flat in all three builds (46.79–47.04 tok/s), as expected — the patch only
touches the decode GEMV. Accuracy and valid-JSON unchanged in both variants
(the ±1-prompt move in P1 condition D is run-to-run noise). Outputs are **72/72
byte-identical** to baseline for both P1 and P2 — the kernel math is provably
unchanged; this is a pure timing change, and the timing change is negative.

Perf stat, same 128-token decode (P2 vs baseline): generation 15.37 → 13.78 tok/s
(**−10.3%**), instructions 100.2G → 106.7G (**+6.5%**), IPC 1.80 → 1.75,
backend stall 49.80% → **51.01% (+1.2 pp, worse)**, **L1-dcache load misses
851.7M → 1,232.4M (+44.7%)**, l1d_cache_refill +46.4%, bus_access_rd flat
(5,257.0M → 5,251.7M), derived bandwidth 16.8 → 15.0 GB/s.

### 4c. Summary table — target vs achieved

| Variant | Decode tok/s (bench) | Δ vs baseline | Backend stall Δ | Accuracy Δ | Meets acceptance rule? |
|---|---|---|---|---|---|
| D2 prefetch | 16.55–16.73 | +0–2% (noise) | not measured | 0 | No — tok/s flat |
| D4 prefetch | 16.03–16.09 | −3% | −1.2 pp (flat) | 0 | No — slower |
| P1 pipelining | 15.55–15.82 | −3% to 0% | not measured | 0 | No — flat to slower |
| P2 pipelining | 14.87–15.10 | **−5.8%** | **+1.2 pp (worse)** | 0 | No — slower, stall up |

**Target was 24–25 tok/s. Best achieved: ~16.7 tok/s. NOT PROVED.**

## 5. Why both halves failed (mechanism, with evidence)

1. **The stream is perfectly sequential and the hardware prefetcher already covers
   it.** Each GEMV walks one tensor's buffer front-to-back; Neoverse-N1's stream
   prefetchers detect that and fetch ahead on their own. Software PRFM duplicates
   work already done, adding instruction and LSU traffic without adding
   outstanding loads.
2. **The remaining stall is not in the repack kernel's weight loads.** The untouched
   KleidiAI path carries 25.7% of cycles and 78% of cache misses (Q6_K tensors,
   374 MB/token, including the 215 MB lm_head), and the within-block dequant chain
   (scales must be decoded before the SDOTs that use them) is serial inside every
   block. Prefetching the *next* block cannot shorten the *current* block's
   dequant chain.
3. **Register pressure is the pipelining killer.** P2's double buffer needs 24 live
   NEON registers on top of accumulators, scales and bias state in a 32-register
   file. The compiler spills to the stack: +6.5% instructions, +45% L1 traffic in
   the hottest loop, for the same weights. The stall went *up*, not down.
4. **More look-ahead hurts.** D4: L1 refills +33%, decode −3–5%. P2: L1 misses
   +44.7%, decode −6–11%. Lines are fetched, then evicted before use, or the
   prefetch queue contends with demand loads.

## 6. KleidiAI-kernel fallback — assessed, not rewritten

The brief said: if repack pipelining proves impractical, try the same treatment
inside the KleidiAI dotprod kernel. It was assessed and **not** attempted, for a
checked reason: that kernel already contains the treatment. It is hand-written
ARM assembly (`kai_matmul_clamp_f32_qsi8d32p1x4_qsi4c32p4x4_1x4_neon_dotprod_asm.S`,
149 lines); its inner sub-block loop (`label_4`) already interleaves the next
sub-block's loads (`ldr q27/q24/q23/q22` RHS, `ldr q26/q21` LHS) with the current
sub-block's 8 SDOTs, and the loop-back issues the next iteration's loads while the
previous SDOTs drain. It already uses v16–v30, so a second look-ahead buffer would
have to spill into callee-saved v8–v15 (with save/restore cost) — the same
register-pressure mechanism that just made repack slower. Rewriting it would be a
multi-hour job with a real risk of breaking a hand-tuned kernel, to test a mechanism
that has now failed twice on this hardware. Honest prior: negative.

## 7. Independent verification done for this report (2026-12-02 ~23:59–00:05 GMT)

I re-checked the prior runs against their raw artefacts rather than trusting the
summaries:

- **Bench JSON:** parsed `pipe-base/p1/p2-llamabench.log` — decode tg128
  16.02/15.78, 15.55/15.82, 15.10/14.87 tok/s; prefill 46.85/47.04/46.79 tok/s.
  Matches the pipelining report exactly.
- **24-prompt summaries:** parsed `pipe-*-summary.json` — A 15.13 / 14.43 / 13.47
  tok/s, all 66.7% accuracy; G 17.16 / 17.16 / 17.17 tok/s, all 91.7%. Matches.
- **Perf stat raw files:** `mlp-perf-pipe-p2.txt` (23:31 GMT) — backend stall
  51.01%, IPC 1.75, L1 misses 1,232,375,638, bus_access_rd 5,251,676,385.
  `mlp-perf-mlp-d4.txt` (22:14 GMT) — backend stall 48.09%, IPC 1.86, L1 misses
  1,140,546,175, cache-miss rate 4.167%. Both match their reports exactly.
- **VM state:** test trees `~/llama.cpp-mlp` (2 `__builtin_prefetch` sites in
  `arch/arm/repack.cpp`) and `~/llama.cpp-pipe` (5 `GGML_MLP_PIPE` sites) exist;
  `~/llama.cpp-pipe/build-base/bin/llama-bench` (clean baseline) exists.
- **Live untouched:** gateway PID 326243, live Omni-2B PID 38213, Qwen PID 43822
  all still running with their original PIDs; port 18090 has no listener.
  (Note: `ss` also shows a Python process on 127.0.0.1:18081, PID 274879 — that is
  not a test server on 18090 and not a live service; it was not touched.)
- **Disk:** 9.9 GB free at end (was ~11 GB; the extra `llama.cpp-pipe` build dir
  cost ~1 GB). `~/llama.cpp-pipe` and `~/llama.cpp-mlp` left in place for
  reproducibility.

One reproducibility caveat carried over from the pipelining report:
llama-server's RUNPATH is the absolute path `~/llama.cpp-pipe/build/bin`, not
`$ORIGIN`. A saved `llama-server-base` wrapper therefore now loads the *current*
(P2) libraries from `build/bin/`. The true baseline binaries live only in
`~/llama.cpp-pipe/build-base/bin/` and in the saved `pipe-base-*` results. Do not
re-run `llama-server-base` expecting baseline numbers.

## 8. What was tried and rejected (complete list)

- PRFM distance 2 in repack GEMV — +0–2%, inside noise. Rejected.
- PRFM distance 4 in repack GEMV — −3% decode, +33% L1 misses. Rejected.
- P1 block-level scale double-buffering — flat to −4.6%. Rejected.
- P2 subblock qs double-buffering — −5.8% bench, −11% on Q4_K_M prompts,
  +44.7% L1 misses, stall up. Rejected.
- KleidiAI-kernel rewrite — assessed, not attempted (treatment already present
  in hand-written assembly; same register-pressure failure mode). Not attempted.

## 9. What remains on the table

- The 36-question investigation's ~1.5× / 24–25 tok/s hypothesis for "software
  prefetch + software-pipelined repack GEMV" is now tested and refuted for
  load-scheduling approaches. 24–25 tok/s is not reachable by moving loads
  around in this kernel.
- Remaining measured levers: the **KleidiAI live rebuild** (still needs Naresh's
  go-ahead; +7–15% decode measured, live Omni-2B not yet verified) and the
  **fine-tune for accuracy** (best config already measured: QAD-Q4_0 + LONG
  prompt + max_tokens ~120 = 91.7% tool accuracy). A genuinely different kernel
  design (not load scheduling) would be multi-day work with no measured promise.
- Still unmeasured: the exact split of the remaining ~50% backend stall between
  the KleidiAI Q6_K path and the within-block dequant chain (perf cannot split
  them inside the fused GEMV kernel); whether QAD-Q4_0 goes through a different
  kernel than Q4_K (inferred from unchanged D/G numbers, not dispatch-traced).

## Files

- This report: `~/workspace/replanzo-voice-bot/lfm-prfm-gemv-experiment-2026-12-02.md`
- Prior primary reports: `~/workspace/replanzo-voice-bot/mlp-prefetch-test-2026-12-02.md`,
  `~/workspace/replanzo-voice-bot/mlp-pipelining-test-2026-12-02.md`
- Patches: `~/workspace/replanzo-voice-bot/mlp-prefetch.patch`,
  `~/workspace/replanzo-voice-bot/mlp-pipelining-raw-2026-12-02/mlp-pipelining-p1.patch`,
  `~/workspace/replanzo-voice-bot/mlp-pipelining-raw-2026-12-02/mlp-pipelining-p1p2.patch`
- Patch scripts: `~/workspace/replanzo-voice-bot/apply-p1.py`,
  `~/workspace/replanzo-voice-bot/apply-p2.py`
- Raw data: `~/workspace/replanzo-voice-bot/mlp-pipelining-raw-2026-12-02/`
  (`pipe-base/p1/p2-summary.json`, `pipe-base/p1/p2-results.jsonl`,
  `pipe-base/p1/p2-llamabench.log`, `mlp-perf-pipe-base2.txt`,
  `mlp-perf-pipe-p2.txt`); prefetch raw: `mlp-base/d2-results.jsonl`,
  `mlp-base/d2-summary.json`, `mlp-base/d2-bench.log`, `mlp-perf-mlp-base.txt`,
  `mlp-perf-mlp-d4.txt`, `mlp-perf-call-mlp-base.json`, `mlp-perf-call-mlp-d4.json`
- On the VM: test trees `~/llama.cpp-mlp` (prefetch, D2 config in source) and
  `~/llama.cpp-pipe` (pipelining, `repack.cpp.orig` is the pre-patch copy);
  results in `~/models-bench/mlp-*` and `~/models-bench/pipe-*`; build logs
  `~/mlp-d2-build.log`, `~/mlp-d4-build.log`, `~/pipe-{base,p1,p2}-build.{log,out}`
