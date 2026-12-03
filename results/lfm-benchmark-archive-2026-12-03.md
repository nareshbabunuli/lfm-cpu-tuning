# LFM3 benchmark archive — reproducible-run index, 2026-12-03

**Purpose:** every prior LFM3 speed/accuracy run on the Oracle ARM VM in
one index, so Liquid AI (or anyone re-running the work) can inspect each
run's exact setup, commands, results and raw data. Nothing in this file
is a new measurement. Hashes below were computed locally on 2026-12-03
with `sha256sum` over the files in `~/workspace/replanzo-voice-bot/`
unless a file is explicitly marked **VM-only** (exists only on the VM —
no hash is claimed for those) or **reported-only** (a hash recorded in a
report, not recomputed here).

**What was NOT changed live, in every entry:** the live gateway
(127.0.0.1:8080, PID 326243), live LFM3-Omni-2B-Q4_K_M (127.0.0.1:8081,
PID 38213) and Qwen3-0.6B (127.0.0.1:8082, PID 43822) were never stopped,
restarted, rebuilt or reconfigured by any run below. All test servers ran
on 127.0.0.1:18090 only and were stopped afterwards; port 18090 was
verified free after each run. No entry below adopts anything live — the
only adoption recommendation outstanding is the KleidiAI live rebuild
(E2), which still needs Naresh's go-ahead.

## Frozen environment (shared by E0–E6 unless an entry says otherwise)

| Item | Value |
|---|---|
| VM | Oracle Cloud free tier, 2 vCPU ARM Neoverse-N1 r3p1, 12 GB RAM (11 GiB usable), Ubuntu 20.04, no GPU, no swap |
| CPU flags | `asimddp` (DotProd) present; no SVE / I8MM / SME |
| llama.cpp commit | `e6443bd` (e6443bd7eb970d940b0669cd9ea0d82d91d620a1, 2026-11-24), official ggml-org/llama.cpp, clean tree |
| RAM ceiling (measured) | 29.8 GB/s read (2-thread streaming benchmark, `stream.c`, 2×256 MB buffers); copy 34.90 GB/s — Q4 profile |
| Models | `LFM3-1.7B-Q4_K_M.gguf` sha256 `3793e1e6e2266919d6e015287221b41100175a98eddaba92e111aed3b05c93c4`; `LFM3-1.7B-QAD-Q4_0.gguf` sha256 `43a7d09a0e9cba91b63eb7052488b9564569bddfd65754d2e426465e572a7452` (both from https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF) |
| Standard harness | 24 Replanzo tool-call prompts (c01–g01, see E1), scorer: one JSON object `{"tool": …, "args": {…}}`, temperature 0.1, threads 2, threads-batch 2, batch-size 2048, ctx 4096, cache-reuse 256, `--reasoning-budget 0`, 1 warm-up call (not scored) |
| Run-to-run noise | ~±4% on tok/s, ±1–2 prompts (of 24) on tool accuracy — any claimed gain must beat this |

## Known discrepancies between reports (do not silently reconcile)

1. **Q4_K_M file size:** the Q4 profile states 1,091,380,480 B; the tuning
   report's downloads table states 1,099,627,808 B. Both cite the same
   sha256 (`3793e1e6…05c93c4`), so this is a reporting inconsistency, not
   two files. Unresolved — treat the sha256 as the file identity.
2. **Bytes/token and ceiling — two conventions:** the Q4 profile counts
   **876 MB/token** (model minus the 215 MB embedding table, a lookup)
   → ceiling **~34 tok/s**, 50-token reply ≥ 1.47 s. The 36-question
   checklist (E0) counts **1,090 MB/token** → ceiling **~27.3 tok/s**,
   ≥ 1.83 s. Both agree sub-second is arithmetically impossible at
   Q4_K_M on this VM. Quote the convention when you quote the ceiling.
3. **RAM ceiling:** 29.8 GB/s is a dedicated streaming benchmark (E3);
   the tuning report infers "~22 GB/s" from the Q8_0 run's effective
   21.9 GB/s. The 29.8 figure is the measured ceiling; 22 GB/s is an
   inference, not a benchmark.
4. **Baseline decode varies by session:** 16.84 tok/s (E0/E3) vs 16.48
   (E5 prefetch session) vs 16.02/15.78 (E6 pipelining session) for the
   same nominal build — ~3–4% session spread. All deltas in E5/E6 are
   same-session comparisons.
5. **QAD-Q4_0 G-config accuracy:** 91.7% in E2 vs 83.3% on the E4
   re-run of the identical config — documented run-to-run noise
   (±2 prompts), not a regression.
6. **`lfm-tuning-runner-2026-12-02.py` and `tune.py` are byte-identical**
   (same sha256) — the same file under two names, not two runners.
7. **Baseline report §9 says `python3 bench.py`; the actual runner file
   is `lfm-bench.py`.** Use the file, not the report's command line.

---

## E0 — 36-question LFM3 CPU investigation (supporting analysis, 2026-12-02)

| Field | Detail |
|---|---|
| Date | 2026-12-02 (evening; PDF timestamped 21:36 GMT in workspace) |
| VM / commit / compiler | Oracle VM above; llama.cpp e6443bd; gcc-10 test build, gcc-9 live build |
| Model + quant | LFM3-1.7B Q4_K_M and QAD-Q4_0; live LFM3-Omni-2B Q4_K_M measured read-only via its own API (13.65 / 13.82 / 13.96 tok/s decode) and on the test build (16.67 / 16.91 tok/s) |
| Threads / batch | 2 / 2 / 2048 (standard harness) |
| What it did | 36 questions answered from measured data: tensor census (287 tensors: 133 f32, 136 q4_K, 18 q6_K; 1,728,801,600 params), buffer split at load (CPU_KLEIDIAI 436.78 MiB, CPU_REPACK 682.51 MiB, CPU_Mapped 205.09 MiB), repack +60% decode, KleidiAI miss split (78% of cache misses vs 16% repack), in-flight lines ~23–35 vs 136 possible, backend stall 52.41%, IPC 1.71, ceiling 27.3 tok/s (1,090 MB/token convention). Source of the PRFM/pipelining hypothesis (target 24–25 tok/s) that E5/E6 then refuted. |
| Key commands | `sudo perf stat -e task-clock,cycles,instructions,cache-references,cache-misses,stalled-cycles-backend,stalled-cycles-frontend,page-faults,L1-dcache-load-misses,bus_access_rd,l1d_cache_refill,l2d_cache_refill -p <PID> -- sleep 20` during a 128-token call; `perf record -e cache-misses`; loader-log tensor census; `grep GGML_CPU_*` on CMakeCache |
| Results | Best config then-known: QAD-Q4_0 + LONG + 120 tokens, 91.7% accuracy. Ranked levers: (1) KleidiAI live rebuild, (2) prefetch + deeper MLP in repack GEMV, (3) QAD-Q4_0, (4) fewer tokens/reply. |
| Verdict | **Supporting analysis (not a bench run).** Its 24–25 tok/s hypothesis for load scheduling was tested and refuted by E5/E6. |
| What was NOT changed live | Nothing. Live Omni-2B measured read-only via localhost:8081 API; no restart/rebuild. |
| Report + hash | `~/workspace/replanzo-voice-bot/llm-load-decode-checklist-2026-12-02.md` — `dea0a6822ca3d6314c014c9f681185c6471374f613ad903682cb5a3c91a9c66a` |
| PDF + hash | `~/workspace/your_files/lfm3-cpu-investigation-questions/lfm3-cpu-investigation-questions.pdf` — `3a71fa71e65ba29728d957fc116896a4e85ef77bbeedec781e316fb017789df6` |

## E1 — Baseline improvement benchmark, 2026-12-02

| Field | Detail |
|---|---|
| Date | 2026-12-02 (~02:00 GMT; 144 calls) |
| VM / commit / compiler | Oracle VM; llama.cpp e6443bd, GNU 9.4.0, aarch64, Release, `GGML_NATIVE=ON`; **no `llama-bench` binary on the VM — all numbers from `llama-server` timings** |
| Model + quant | LFM3-1.7B Q4_K_M and QAD-Q4_0 (shas in Frozen environment) |
| Threads / batch | 2 / 2 / 2048, ctx 4096, cache-reuse 256, temp 0.1 |
| Exact commands | `cd ~/models-bench && python3 bench.py` (runner file is `lfm-bench.py`, see discrepancy 7); single server e.g. `/home/ubuntu/llama.cpp/build/bin/llama-server -m /home/ubuntu/models-bench/LFM3-1.7B-QAD-Q4_0.gguf --host 127.0.0.1 --port 18090 --threads 2 --threads-batch 2 --parallel 1 --ctx-size 4096 --cache-reuse 256 --jinja --reasoning-budget 0`. Conditions A–F: A/B Q4_K_M LONG 50 (B = repeat of A), C Q4_K_M SHORT 50, D QAD SHORT 50, E QAD SHORT 50 thinking ON, F QAD SHORT 150. |
| Results | A 12.6 tok/s, 70.8% acc; B 12.75 tok/s, 66.7%; C 13.05, 58.3%; D 15.97, 62.5%; **E 16.07 tok/s, 0% acc** (thinking ate all 50 tokens); F 16.04, 58.3%. QAD ~27% faster than Q4_K_M. Best config *predicted* (not run): QAD + LONG + ~120 tokens. Live reference (not re-run): Omni-2B 13.8 tok/s, 4.16 s / 50 tokens. |
| Verdict | **Baseline — adopted as the reference.** Recommended next step: fine-tune on Replanzo tool-call data (not yet done). |
| What was NOT changed live | Nothing. Test port 18090 only. |
| Report + hash | `lfm-improvement-benchmark-2026-12-02.md` — `b1d6cee5a14906a9b930262212accbc78f7c259ff385805c898e5057eac8a8ca` |
| Runner + hash | `lfm-bench.py` — `4015d5c03f188c6b042a19aebdf3609bce9fbb263a411f9700a6dd8f63f452d6` |
| Raw data (local) | `lfm-bench-results.jsonl` (144 rows) — `d76c47e4360261c8dc08b99b03ab12e0fcdb93e36e66728dc36a9944cab7e87e`; `lfm-bench-summary.json` — `6bcb3ed54b0874878e03ee33f4e8e104dc3d64ce1718151d5c400004e8e60d92` |
| VM-only | Models in `~/models-bench/`; no VM-side result copies beyond the local files above are recorded. |

## E2 — Tuning suite (threads, batch, ARM build, quants, memory), 2026-12-02

| Field | Detail |
|---|---|
| Date | 2026-12-02 (~02:00–03:00 GMT; 420 calls, ~55 min) |
| VM / commit / compiler | Oracle VM; llama.cpp e6443bd, GNU 9.4.0, Release, `GGML_NATIVE=ON` (`-mcpu=ares+crypto+noprofile+dotprod+nosve`, `-O3`, OpenMP). KleidiAI OFF in this build. |
| Model + quant | QAD-Q4_0 (1.00 GB), Q4_K_M (1.05 GB), Q8_0 (1.85 GB), Q5_K_M (1.26 GB), Q6_K (1.43 GB); Q8_0/Q5_K_M/Q6_K downloaded from https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF into `~/models-bench/` |
| Threads / batch | Swept: threads 1/2/4; tb 1/2/4/8/16; bs 512/1024/2048; winner t=2, tb=2, bs=2048 |
| Exact commands | `cd ~/models-bench && python3 tune.py threads` (8 conditions, LONG, 50 tok); `python3 tune.py batch` (tb 8/16, bs 512/1024 + cold/warm probes); `python3 tune.py quants` (5 quants, LONG, 120 tok, t=2 tb=2 bs=2048). Runner local copy: `lfm-tuning-runner-2026-12-02.py` (= `tune.py`, identical hash). |
| Results | Best threads 2 (1 thread halves speed; 4 threads slower). Best config **QAD-Q4_0 + LONG + thinking off + max_tokens 120: 15.38 tok/s gen, 91.7% tool accuracy (22/24), 95.8% valid JSON, median wall 3.36 s**. Quant order: QAD 15.38 > Q4_K_M 12.75 > Q8_0 11.85 > Q5_K_M 9.06 > Q6_K 7.83 tok/s. Cold prompt 5.79 s vs warm 0.12 s (cache worth ~5.7 s). Bottleneck: 2 cores + memory bandwidth; 5.0 GiB RAM available, no swap. Q8_0 effective 21.9 GB/s (highest measured read rate). |
| Verdict | **Best config adopted as the benchmark standard** (used by E3–E6 as condition G). No live change. |
| What was NOT changed live | Nothing. No rebuild done (build already native+dotprod+O3); KleidiAI rebuild explicitly deferred to E3. |
| Report + hash | `lfm-tuning-2026-12-02.md` — `743b4353b74cbe059234df8dcfa245e7a9abe1c6e477b27ec64eb6385453f02f` |
| Runner + hash | `lfm-tuning-runner-2026-12-02.py` — `ba8222043b261294fd7c8230bce8f8dd6c7ad0fc0ffe2630d00c4f4aea95326b`; `tune.py` — same hash `ba8222043b261294fd7c8230bce8f8dd6c7ad0fc0ffe2630d00c4f4aea95326b` |
| Raw data (local) | `lfm-tuning-results-2026-12-02.jsonl` (420 rows) — `60e23aa715db0dc9ca9bf62b2cf567760cb57c2cedea75945ce921145930294a`; `lfm-tuning-summary-2026-12-02.json` — `306592334e863dd25c45e08c0e077f977b4a0f377e87299b53d263456f5035f1` |
| VM-only | `~/models-bench/LFM3-1.7B-{Q8_0,Q5_K_M,Q6_K}.gguf`; `~/models-bench/tune.py`. |

## E3 — KleidiAI ON vs OFF, 2026-12-02

| Field | Detail |
|---|---|
| Date | 2026-12-02 (~07:16–08:16 GMT) |
| VM / commit / compiler | Oracle VM; llama.cpp e6443bd for all three builds. OFF (live build): GCC 9.4.0. OFF-gcc10 and ON: GCC 10.5.0, venv cmake 3.31.10. Release, `GGML_NATIVE=ON`, `GGML_CPU_REPACK=ON`; KleidiAI v1.32.0 when ON. Clean comparison is ON vs OFF-gcc10 (same compiler). Build notes: KleidiAI fails on GCC 9 (`invalid feature modifier 'i8mm'`); system cmake 3.16.3 too old for the UI-assets step — use venv cmake 3.31.10. |
| Model + quant | LFM3-1.7B Q4_K_M and QAD-Q4_0 |
| Threads / batch | 2 / 2 / 2048, ctx 4096, cache-reuse 256, temp 0.1; conditions A (Q4_K_M LONG 50), D (QAD SHORT 50), G (QAD LONG 120) |
| Exact commands | `rsync -a --exclude=build --exclude=.git ~/llama.cpp/ ~/llama.cpp-kleidiai/`; `VC=/home/ubuntu/replanzo-voice/.venv/lib/python3.8/site-packages/cmake/data/bin/cmake; $VC -B build -DCMAKE_BUILD_TYPE=Release -DGGML_NATIVE=ON -DGGML_CPU_REPACK=ON -DGGML_CPU_KLEIDIAI=ON -DCMAKE_C_COMPILER=gcc-10 -DCMAKE_CXX_COMPILER=g++-10; $VC --build build --target llama-server llama-bench -j2` (OFF-gcc10 identical with `KLEIDIAI=OFF` in `~/llama.cpp-off10`). Runner: `kleidi-bench.py`. |
| Results | Decode ON vs OFF-gcc10: A +14.8% (13.51 → 15.51 tok/s), D +7.8%, G +7.3%; llama-bench Q4_K_M decode +15.2% (14.57 → 16.78), QAD decode +10.9% (17.60 → 19.51). Prefill: Q4_K_M +12–14%, **QAD-Q4_0 −13.3% (68.38 → 59.30 tok/s)**. Accuracy: no regression (69/72 tool-correct agreement; G 91.7% ON). GCC 10 alone ≈ +7% decode vs GCC 9. |
| Verdict | **ADOPT — pending Naresh's go-ahead (still pending as of 2026-12-03).** Rebuild live with KleidiAI ON + GCC 10, smoke-test on a test port, keep gcc-9 build as rollback. Do not switch quant on this test alone. |
| What was NOT changed live | Nothing. Live tree `~/llama.cpp` untouched; test trees only. |
| Report + hash | `kleidiai-test-2026-12-02.md` — `62365daa127af2f9bbca63f6d522186fe9397ea8ae504707a994dd00ef907bef` |
| Runner + hash | `kleidi-bench.py` — `69e08919f29801e88afbcd5ee31f5e506aca5286fcbd813d06fd770dfdc86832` |
| Raw data (local) | `kleidi-off-results.jsonl` — `c18e0d3c98099dfc46c48e0f476096c06f7fe764e92c5c766758600ca36e9d04`; `kleidi-off10-results.jsonl` — `95af3a57cb9b2a8a19774815ac6047793f795aecc9e0f3d85319e06c89e7a9df`; `kleidi-on-results.jsonl` — `480633a15fa5a56d0a2eb995a75a7cb4f57a22b8b956395b12088699b55fc22c`; `kleidi-off-summary.json` — `9b343c285d4b22dfc238c285c41a0cdc9c2665f17dcaf2062134d271`; `kleidi-off10-summary.json` — `7e5fc879f7501c6b8f302d990e10c97a26e7a323e00c73fbdfd69d091978fb53`; `kleidi-on-summary.json` — `8ba4aa3a7dc3aa0abfd59b92e4a969c94cc2264373937c9e3df8e043a0b4af7e`; `kleidi-llamabench.log` — `b6af605e283c33a690f01d40285e9b4733fa679626577e29bcf1c94c6cb74807` |
| VM-only | Build trees `~/llama.cpp-kleidiai`, `~/llama.cpp-off10`; runner `~/models-bench/kleidi-bench.py`; build logs `~/kleidi-build.log`, `~/off10-build.log`, `~/kleidi-llamabench.log`. |

## E4 — Q4 decode profile (perf) + repack experiment, 2026-12-02

| Field | Detail |
|---|---|
| Date | 2026-12-02 (~19:21–19:32 GMT) |
| VM / commit / compiler | Oracle VM; KleidiAI-ON candidate build from E3 (`~/llama.cpp-kleidiai`), llama.cpp e6443bd, GCC 10, venv cmake 3.31.10, Release, `GGML_NATIVE=ON`, `GGML_CPU_REPACK=ON`; perf 5.15.179 (`linux-tools-5.15.0-1081-oracle`) |
| Model + quant | LFM3-1.7B Q4_K_M, `~/models-bench/LFM3-1.7B-Q4_K_M.gguf` (1,091,380,480 B; see discrepancy 1) |
| Threads / batch | 2, ctx 4096, cache-reuse 256, reasoning-budget 0 |
| Exact commands | `llama-bench -m $MODEL -p 512 -n 128 -t 2 -r 3 -o json --verbose`; `-pg 1,128` variants with `--repack 1` / `--repack 0`; test server on 127.0.0.1:18090; `sudo perf stat -e task-clock,cycles,instructions,cache-references,cache-misses,stalled-cycles-backend,stalled-cycles-frontend,branch-misses,page-faults,L1-dcache-load-misses -p $PID -o perfstat-decode2.txt -- sleep 20` + 128-token call in window; `sudo perf record -F 199 -g -p $PID -o perf-decode2.data -- sleep 20`; RAM ceiling: `gcc-10 -O3 -march=native -fopenmp -o stream stream.c && ./stream` → READ 29.78 GB/s |
| Results | Prefill 46.99 tok/s; decode 16.84 tok/s (bench) / 15.71–15.73 tok/s (server). Symbol split: repack GEMV 57.8%, KleidiAI kernel 25.5%, GEMM (prefill tail) 7.1%; decode GEMV 83.3%, all matmul 91%. IPC 1.75, backend stall 51.3%, cache-miss rate 4.08%. 876 MB/token → 13.8 GB/s effective (46% of 29.8 ceiling) → ceiling ~34 tok/s. Repack ON vs OFF: decode 16.64/16.73 vs 10.40/10.44 tok/s (+60%), prefill 47.34 vs 16.62 (+185%). |
| Verdict | **Profile — no change proposed or adopted.** Establishes GEMV as the bottleneck and the 34 tok/s ceiling; recommends feeding the kernel (cheaper dequant / more loads in flight), not faster multiply. |
| What was NOT changed live | Nothing. Test port 18090 only. Caveat: the first run's perf-stat window captured model load, not decode (warm-up calls 503'd — health check broke on the first 503); the rerun (run 2) captured a real decode. |
| Report + hash | `lfm3-q4-decode-profile-2026-12-02.md` — `ab783d25334dad226f2cd6effdd773bb907b593c45cb9a603d1f84f4866f2d7a` |
| Raw data (local, `profile-q4-raw/`) | `bench-pp1-tg128.json` — `b4141b9a881eb910d6ea99f4afbd4ae88151c9745579d98ab7d04fbab27eef4a`; `bench-pp512-tg128.json` — `d2b3978405414126b5034bee4189a60e0390f2181fdc2ca953aaad7d8e9920a3`; `bench-pp512-tg128.log` — `72336db63d9f864dd7124ee9eadb99bbe449ecef3cd93ba1242fcabcdbeefbe7`; `bench-repack0.json` — `09eef6dceaf6d47b56d9e0bc8851d1782833a3ce43b0af6e8ade146de6480a93`; `bench-repack1.json` — `baa2bbeb99e10a66d3c02b531c20bd8d6331486a7f589e786647c9a54d1566ae`; `decode-128b-timings.json` — `ec21e78be59162ec0560176a70ee9da47c899fd07d54af63d1980979d50ef83b`; `decode2-128-timings.json` — `de03f126f91c118e0124587b7b2ffc02d715d1f777d08c424072debff35dcd5f`; `decode2-128b-timings.json` — `77a6fa4dcffa336aedd22f5c6c11b01ff6aeb714d9dadb321421265610424d0d`; `perf-decode.data` — `45445a4e0fc46378f4904588d6a03410e8d7fe7e5084f5727149f50cc79b939b`; `perf-decode2.data` — `44456dd82d2c4f77bd460ffd1aca30db413ba7c4ff3e361e56e9f49c73cc8a42`; `perf-report-dso.txt` — `001344fdd15f014df5ce2714cd791fe996119ec6ac7bcc7abb8154ffcf817ff3`; `perf-report-symbols.txt` — `b06c7d8ef41e13dd1e9bc1270868e22738e391c91261e16bf62ffc754d6921fe`; `perf-report2-symbols.txt` — `b9e76c5f212f373ff749f4f48a504616b81f86e6a684c71851144994643612ca`; `perfstat-decode.txt` — `0d6fcbf78e0a5b9aada6f681185c6471374f613ad903682cb5a3c91a9c66a`; `perfstat-decode2.txt` — `4987681d0e189e9d727577f3084103bff5456e1e9e4970f076aef0c998c2234d`; `perfstat-prefill.txt` — `981f3cb3a660232f751a151deffbad812f1aa9d8a7f2c97bff7f125843881913`; `prefill-1tok-timings.json` — `61a10a9ee23865c0ba108ac749a472c32602c80770b8abe28e683984582aa53a`; `run2.log` — `4d6b4aefb3b4fff6ee0b34e6194d7213aef5a7140f166ec9fb9b3e3665085c11`; `server.log` — `f38deef7eb8215e13494dc057d7662c7ad55c59a234fea368f1456416875ace8`; `server2.log` — `82ed9847b31c654852843e4d8e2da86618532be7ead22f022fed78e8c2c29a34` |
| VM-only | `~/profile-q4/` (same logs plus `run.sh`, `run2.sh`, `call.py`, `stream.c` / `stream`). |

## E5 — OpenSet strategies (flash attention, ngram speculation, IQ1_S), 2026-12-02

| Field | Detail |
|---|---|
| Date | 2026-12-02 (~17:41–17:43 GMT) |
| VM / commit / compiler | Oracle VM; `~/llama.cpp-kleidiai` build from E3 (e6443bd, KleidiAI ON v1.32.0, GCC 10.5.0, venv cmake 3.31.10) — same build for every config |
| Model + quant | LFM3-1.7B-QAD-Q4_0 (sha `43a7d09a…e572a7452`, 1001 MB), except IQ1_S run; condition G only (QAD + LONG + max_tokens 120) |
| Threads / batch | 2 / 2 / 2048, ctx 4096, cache-reuse 256, temp 0.1 |
| Exact commands | `LLAMA_SERVER=/home/ubuntu/llama.cpp-kleidiai/build/bin/llama-server OUT_PREFIX=openset-<COND> BUILD_TAG=kleidiai-on-<COND> COND=<COND> python3 openset-bench.py` with COND in `G_base, G_flash, G_ngram_mod, G_ngram_simple, G_flash_ngram, G_iq1s` (flash adds `--flash-attn on`; ngram adds `--spec-type ngram-mod` / `ngram-simple`). Draft probe: `--spec-type draft-simple --spec-draft-model ~/models-test/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf --spec-draft-threads 1` (failed: vocab incompatible). IQ1_S route: `llama-imatrix` (16 chunks, ~4 min, docs-based `calib.txt`), `convert_hf_to_gguf.py` in a Python 3.11 venv, `llama-quantize --imatrix imatrix-lfm3-17b.dat LFM3-1.7B-F16.gguf LFM3-1.7B-IQ1_S.gguf IQ1_S` (183 s). |
| Results | G_base 17.42 tok/s, 83.3% acc (re-run of E2's G: speed reproduced exactly, accuracy 20/24 vs 22/24 — noise); flash 17.35 (−0.4%), 91.7%; ngram-mod 16.94 (−2.8%), 11.7% mean draft acceptance; ngram-simple 16.77 (−3.7%); flash+ngram 17.04 (−2.2%). **IQ1_S: 7.04 tok/s, 19.03 s wall, 0% tool accuracy, 0% valid JSON** (incoherent outputs; no KleidiAI kernel for IQ1_S). |
| Verdict | **All rejected for speed.** Flash-attn harmless but buys nothing; ngram speculation net slower; IQ1_S unusable. Do not requantise from Q4_K_M/Q8_0 in this build (refused: `requantizing from type q6_K/q8_0 is disabled`). |
| What was NOT changed live | Nothing. Test port 18090 only. Side effect recorded: gateway venv gained numpy/safetensors/pyyaml/regex/tokenizers/transformers/torch (additive installs only; gateway PID 326243 not restarted). Disk went 20 GB → 11 GB free. |
| Report + hash | `openset-strategies-lfm3-1.7b-2026-12-02.md` — `ee4d528152abcd25e7c6543c84aa4dc524b51e7e7a5867ae11a960613ff14537` |
| Runner + hash | `openset-bench.py` — `973d3430a8a6a1a60d49051290e57b5aff3adcacfee4edc937ae0c4b5054d684` |
| Raw data (local) | `openset-G_base-results.jsonl` — `f43f95c3f7e3a9b84b064b787703efd82d785d8d5baf72c4977b65677373b417`; `openset-G_flash-results.jsonl` — `ae0f5dbe2e0bae8da9d4cc2fc923eaa116e39a7395173e72998a7628617f66e7`; `openset-G_flash_ngram-results.jsonl` — `2c567cbc57cb526cf152364fd00442228c8a72cfaabff0f4bca666e244eefd0d`; `openset-G_iq1s-results.jsonl` — `dd07a2622e00fe4d157e5ffb3950d426e0da112ba6b33bfa385123c24641e8b7`; `openset-G_ngram_mod-results.jsonl` — `db5d531c9174f3eb900c570e3585586c1024703abc7808a8fae8fe36e010f689`; `openset-G_ngram_simple-results.jsonl` — `d5f89c48b3e9f812d0a93b6437492a140ee8b3ebb2f35957f2599242bc0f5523`; `openset-G_base-summary.json` — `dfd9d6b57082accb5aa27b61b54b2410a4c90844bdb1a72e74f3aeec805247e1`; `openset-G_flash-summary.json` — `1cfcb48faf8a0ffdead0fa57805321fd2e2042539e608fab85ddbf63ca96c5a3`; `openset-G_flash_ngram-summary.json` — `e15a1f2bc50ca2939eea86e07ba051b25487e655681f0099fa08ef8092a44833`; `openset-G_iq1s-summary.json` — `cdf765335a988e9ab67680d86e5491a8849b7977582dbba0d8b6df985d8f1e53`; `openset-G_ngram_mod-summary.json` — `04293dc574c7b15cd0de5146aa8bc57ab4a1472ea506e7b8a9e131fc217a4924`; `openset-G_ngram_simple-summary.json` — `5ddc04ad072dbcbb8278e1153fdff8628bd213060d49dadca1c668ec1247a2fa90`; `openset-run.log` — `c75500c7ca32877564628391ed9b33fa7f2b05db64a42432dd88dd4be56a4a0c`; `openset-G_iq1s.log` — `a39da7eb90177c962ea813992d9479037fd0e214c5ed4facd2ae466137f89f7c` |
| VM-only | `~/models-bench/openset-bench.py` (originals); `~/models-bench/LFM3-1.7B-IQ1_S.gguf` (465 MB, sha256 `cc6fa8986f536dd4` — **reported-only**, not recomputed locally); `LFM3-1.7B-F16.gguf` (3.3 GB); `lfm3-17b-f16/` (HF originals, 3.3 GB); `imatrix-lfm3-17b.dat` (3.5 MB); `calib.txt`; `convert-venv/` (~1.5 GB); `convert.log`, `imatrix.log`, `imatrix16.log`, `quantize-build.log`, `imatrix-build.log`. OpenSet repo checked 2 Dec 2026: https://github.com/opensetlabs/openset-llm, commit `521d8b0`. |

## E6 — PRFM prefetch (D2/D4) + software pipelining (P1/P2) in the repack GEMV kernel, 2026-12-02

| Field | Detail |
|---|---|
| Date | 2026-12-02, prefetch 21:46–22:16 GMT; pipelining 22:59–23:41 GMT; consolidated verdict report ~23:59–00:05 GMT |
| VM / commit / compiler | Oracle VM; test trees `~/llama.cpp-mlp` (prefetch) and `~/llama.cpp-pipe` (pipelining), both copied from the E3 KleidiAI-ON tree; llama.cpp e6443bd, Release, `GGML_NATIVE=ON`, `GGML_CPU_REPACK=ON`, `GGML_CPU_KLEIDIAI=ON`, gcc-10 |
| Model + quant | LFM3-1.7B Q4_K_M (conditions A/D/G as in E3); kernel patched: `ggml/src/ggml-cpu/arch/arm/repack.cpp`, function `ggml_gemv_q4_K_8x4_q8_K` |
| Threads / batch | 2 / 2 / 2048, ctx 4096, cache-reuse 256, temp 0.1; same 24-prompt scorer (`~/models-bench/kleidi-bench.py`) |
| Exact commands | Prefetch: `__builtin_prefetch` (PRFM PLDL1KEEP) for the weight block `GGML_MLP_PREFETCH_DIST` blocks ahead (18 cache lines Q4_K + 5 Q8_K), compile-time distance macro; D4 built by a one-line literal override (`pf = b + 4`). Pipelining: rebuild with `-DCMAKE_CXX_FLAGS="-DGGML_MLP_PIPE=1"` (P1: block-level scale double-buffer, ~6 NEON regs) or `=2` (P2: + subblock `q8_qs`/`q4_cols` double-buffer, 24 live NEON regs); `#else` branch is the original code verbatim. Bench: `llama-bench -m ~/models-bench/LFM3-1.7B-Q4_K_M.gguf -pg 1,128 -t 2 -r 2 --repack 1 -o json`; perf via `/tmp/mlp-perf2.sh` (20 s window, 128-token call). |
| Results | **Prefetch:** D2 +1.5% (16.48 → 16.55/16.73 tok/s bench; A 14.88 → 15.12, D 17.73 → 18.00, G 17.23 → 17.07) — inside noise; D4 −3% bench (16.03/16.09), perf decode 15.55 → 14.82 tok/s (−4.7%), backend stall 49.27% → 48.09% (flat), **L1-dcache load misses +33%** (860.1M → 1,140.5M). **Pipelining:** P1 flat to −4.6% (bench 15.55/15.82 vs 16.02/15.78; A 15.13 → 14.43); P2 −5.8% bench (15.10/14.87), A −11.0% (13.47), perf decode 15.37 → 13.78 tok/s (−10.3%), instructions +6.5%, IPC 1.80 → 1.75, backend stall 49.80% → **51.01% (worse)**, **L1 misses +44.7%** (851.7M → 1,232.4M), bus_access_rd flat. Accuracy: 72/72 byte-identical outputs for P1 and P2; prefetch 72/72 same tool-correct verdict. Prefill flat throughout (46.79–47.37 tok/s). KleidiAI-kernel rewrite assessed, not attempted (treatment already present in hand-written assembly; same register-pressure failure mode). |
| Verdict | **NOT PROVED — DO NOT ADOPT (both halves).** Target 24–25 tok/s not reached; best decode stays ~16–17 tok/s. Load scheduling inside this kernel is refuted as a route on this hardware. |
| What was NOT changed live | Nothing. Test trees only; live PIDs verified unchanged. Disk 11 GB → 9.9 GB free (extra build dir). |
| Reports + hashes | `mlp-prefetch-test-2026-12-02.md` — `207ae02fa356792912040b38c32f937227c291eb07b8a47751101ff6c0610fcc`; `mlp-pipelining-test-2026-12-02.md` — `abd0bb307db7c7a4d0d7a4c2ae87f21134f94cb79b51c6d50e1babc3e87a909c`; consolidated `lfm-prfm-gemv-experiment-2026-12-02.md` — `18bbceaeffc14132f40f82e2d55de2039d64feb89a30020b9f3e359d086bb6e9` |
| Patches + scripts + hashes | `mlp-prefetch.patch` — `dc8d6189438b2d14224d8fd67318c4979146262d80a58d4b04ceb47fd933cbc8`; `mlp-pipelining-raw-2026-12-02/mlp-pipelining-p1.patch` — `e51aa0dbe9d6124f5474a0c60cc310420a3275ee0896a711457b150bfa024950`; `mlp-pipelining-raw-2026-12-02/mlp-pipelining-p1p2.patch` — `f3652104350e5ff8f8eb1d98c7efebd84859e50ab4fb0b7c5950c6080259ce62`; `apply-p1.py` — `2477b8f9e6f7b7aa06cdd8476b97dd808aa3d2a60cf28f41bbaacb7cfe56873c`; `apply-p2.py` — `36e94c0da8fc1ed3c805ab52a4763e6f95b59ff98f1dad40b69ef14100370f6d` |
| Raw data, prefetch (local) | `mlp-base-results.jsonl` — `f36181ad18187c872f2b86d0ab0483ed6d7cada4da03acac485d48a1233ca459`; `mlp-d2-results.jsonl` — `b63488c53b880d290f4d8fb59b7f0b3057641f12b2421e2d798119945021434b`; `mlp-base-summary.json` — `63f2f5501fdd4edcc1db8aed52682c0e3b837c6606e77c962d3064ef5df1da5f`; `mlp-d2-summary.json` — `65507d3fd2f228f5027f39052cd74f26681128de8b50f24feeb94652681baa02`; `mlp-base-bench.log` — `b23b5b95fd58f41107d4a2dd136a85eadce7794354b422c7b647e8cf41228861`; `mlp-d2-bench.log` — `1ebebd482f81d900ea9f2b5c63cd4d742ea92bf7f799bc410d7efdfa3e584397`; `mlp-perf-mlp-base.txt` — `48d65a773f6faa0a2c823f4d6d7a97b70f1d128683ae8075a09bdc92013a8103`; `mlp-perf-mlp-d4.txt` — `5ec112145bd2849bd3936b38439e6e82e17911576644fabc68cea9955eff44f1`; `mlp-perf-call-mlp-base.json` — `f1d30d3ea4a98cc5867c3e4269e61cca848997b025889cb1b811eb490387d0ba`; `mlp-perf-call-mlp-d4.json` — `97d233e110971204c5ac9f4c1fdc7068f29ca6e666e7d30f93dd008a6970cdfd` |
| Raw data, pipelining (local, `mlp-pipelining-raw-2026-12-02/`) | `pipe-base-llamabench.log` — `35a619bc5019cf55fd3394e51a0bd2b1bf759e4324164cb50b6d87b17d6c8cc8`; `pipe-base-results.jsonl` — `bd9dce4c4180c373f6eeccbb104f05b414f9fcae4796456c6dd7de5a8557ae45`; `pipe-base-summary.json` — `503ce300efe2fc4aba82d144366ae6c0e077f977b4a0f377e87299b53d263456f5035f1`; `pipe-p1-llamabench.log` — `c8b1cf2efe328610594952b87f1e3d697296443f911b64acde6c2abffaf5b8ed`; `pipe-p1-results.jsonl` — `c2ffa23e73d1a30e6a0422f846666b003f1d40565e607d211ae49795551079dc`; `pipe-p1-summary.json` — `693912cd59478e1e481aafc7bbc0da7428b1320caebdb14f08bfaf800ef5ea90`; `pipe-p2-llamabench.log` — `3d4f94bb8b4b3f6fee0b296a3b74d8ca06e7b153b245535063dc7712c91f6215`; `pipe-p2-results.jsonl` — `54043bf74f46c506675cb1c2078afaac471099f0e0c213584114a957f5e9a2e1`; `pipe-p2-summary.json` — `7fe94bc6dde94eebc9f82811649920f3018136c1ced2e6e643cb5d3208e24550`; `mlp-perf-pipe-base2.txt` — `5a54d650d782f2e6afb2a2a8c8ce4ee24bff5f572b6881b46a4fb7a866c2c735`; `mlp-perf-pipe-p2.txt` — `b46e48bf9cd29e557fd1216a7c3ffe41591e7c45103720a649b97ca262de240b` |
| VM-only | Test trees `~/llama.cpp-mlp` (D2 config in source) and `~/llama.cpp-pipe` (`repack.cpp.orig` = pre-patch copy); results in `~/models-bench/mlp-*` and `~/models-bench/pipe-*`; build logs `~/mlp-d2-build.log`, `~/mlp-d4-build.log`, `~/mlp-d2-configure.log`, `~/pipe-{base,p1,p2}-build.{log,out}`, `~/pipe-base2-build.{log,out}`; perf scripts `/tmp/mlp-perf2.sh`, `/tmp/mlp-perf-parse.py` (VM `/tmp` — ephemeral, may no longer exist). **Caveats:** D4 source was reverted to the macro form after testing, so the tree on disk is the D2 configuration; the D4 *binary* was measured but its source state is not on disk. Pipelining: llama-server's RUNPATH is absolute (`~/llama.cpp-pipe/build/bin`), so a saved `llama-server-base` wrapper loads the *current* (P2) libraries — true baseline binaries live only in `~/llama.cpp-pipe/build-base/bin/` and in the saved `pipe-base-*` results. No P1 perf-stat file exists locally (perf was run for base and P2 only). |

---

## E7 — Clean KleidiAI A/B + GEMV profile + T-MAC / Gope / SAIL designs (2026-12-03, 00:03–00:43 GMT) — FILLED

*Filled 2026-12-03 from the runs' own reports and files (not from memory).*

- **Date / VM:** 2026-12-03, Oracle free tier, 2 vCPU Neoverse-N1, 12 GB RAM, Ubuntu 20.04, no GPU, no swap.
- **llama.cpp:** commit `e6443bd`, Release, `GGML_NATIVE=ON`, `GGML_CPU_REPACK=ON`, venv cmake 3.31.10. Test trees `~/llama.cpp-kleidiai` (KleidiAI ON v1.32.0, gcc-10) and `~/llama.cpp-off10` (KleidiAI OFF, gcc-10) — source verified identical to the live tree by `diff -rq`, no rebuild needed. Live tree `~/llama.cpp` is gcc-9, KleidiAI OFF.
- **Models:** LFM3-1.7B-Q4_K_M (sha256 `3793e1e6…05c93c4`), LFM3-1.7B-QAD-Q4_0 (`43a7d09a…e572a7452`); threads 2, batch 2048, ctx 4096, cache-reuse 256, 24-prompt suite, temp 0.1, thinking off. Test servers on 127.0.0.1:18090 only.
- **Exact commands:** see `kleidiai-gemv-vm-findings-2026-12-03.md` §8 (clean A/B driver + `cleanab-bench.py`; `llama-bench -p 512 -n 128 -t 2 -r 3`; GGUF dump; `perf stat`/`perf record -F 199` on 48-token decodes) and `lfm-tmac-gope-sail-design-2026-12-03.md` (micro-benchmark `tmac-microbench.c`, gcc-10 `-O3 -march=armv8.2-a+dotprod`).
- **Results:** KleidiAI-only decode Q4_K_M +13.0% server / +15.6% bench, QAD +8.1% / +11.3%; QAD prefill −12.8% (regression reproduced); accuracy OFF 74/96 vs ON 75/96, agreement 93/96. GEMV: repack Q4_K GEMV 58.4% of ON decode, 715.66 MB/token; Q6_K path 518 → 335 samples (−35.3%) — all of the KleidiAI gain; per-token stream corrected to 1,091.38 MB, ceiling 27.3 tok/s (not 34). T-MAC bit-serial LUT micro-benchmark: **6.6–8.0× slower** than dequant+SDOT (shape A 16.508 ms vs 2.065 ms; shape B 13.722 ms vs 2.076 ms), correctness exact (max|diff| 0.0). Gope layout already banked (repack); SAIL = PIM hardware, T-SAR = ternary/ISA — neither runs on N1. P3 pipelining design only (register budget ~20/32, unmeasured).
- **Verdict:** KleidiAI **ADOPT** (live rebuild, go-ahead still needed, not done); T-MAC **REJECT** (do not port); Gope port **REJECT** (do K1 instead); 24 tok/s **NOT reached and not achievable on this VM** by any measured or credibly-modelled route (optimistic stacking ~19–21 tok/s bench).
- **What was NOT changed live:** nothing — gateway PID 326243, Omni-2B PID 38213, Qwen PID 43822 unchanged; no live rebuild/restart/reconfiguration; no test server left running; port 18090 free. **Not run:** the planned Omni-2B A/B on a test port — live-model tensor inventory was parsed (byte-identical to 1.7B Q4_K_M) but its tok/s still needs one verification run before any live swap.
- **Report paths + sha256 (computed locally 2026-12-03):**
  - `kleidiai-gemv-vm-findings-2026-12-03.md` — `847e192fac0d2a843428b758dcaa5143e964be3f9e6e5c20b45667995744c481`
  - `lfm-kernel-design-next-2026-12-03.md` — `d6af2d1ef4f108ec2a488215bfa8ad85749c827eeaa6abdeaa47af57838983f2`
  - `lfm-tmac-gope-sail-design-2026-12-03.md` — `5d7dbd4aadf642ca7b882fe8dc32facdada60d3b2d301c8391c792c15de8cc64`
  - `lfm-kleidiai-gemv-next-2026-12-03.md` (consolidated) — hash to be computed at publication; file written 2026-12-03
- **Raw data paths (local, `~/workspace/replanzo-voice-bot/`):** `kleidiai-cleanab-2026-12-03/` (8× results JSONL + summaries, e.g. `kleidiai-cleanab-2026-12-03-kleidiai-r1-summary.json` sha256 `3d762cf6b9a697538d77bf6f9d5f997b5aab5862e9ea700d9a020a5f1473a5d2`; llama-bench logs + JSON re-run; driver log; live-before/after); `gemv-profile-2026-12-03/` (`gguf-dump.py`, `gguf-tensors.json`, `gguf-omni2b.json`, verbose bench logs, `perfstat-*`, `perf-report-*-symbols.txt`, perf-call JSONs, server logs); `tmac-microbench-2026-12-03/` (`tmac-microbench.c` md5 `d38c3afa77c983f4ae6c88c89fe8d5e1`, objdump, shape A/B/repeat logs). VM-only (no hash claimed): `~/cleanab-2026-12-03/`, `~/gemv-profile-2026-12-03/` (incl. root-owned `perf-*.data`, not copied locally), `~/tmac-microbench/`.
- **Caveats:** perf windows captured 48-token decodes (EOS), not 128; driver's OFF llama-bench tg128 was a transient outlier, excluded and replaced by a tight per-rep re-run; dequant vs SDOT is a bound, not a direct split; T-MAC perf counters unavailable (`perf_event_paranoid=4`), cycles derived from wall time × 2.87 GHz.

---

## VM-only inventory (no hash claimed — these files exist only on the VM)

| VM path | What it is | From |
|---|---|---|
| `~/llama.cpp` | Live build tree (KleidiAI OFF, gcc-9) — untouched by all runs | — |
| `~/llama.cpp-kleidiai` | KleidiAI-ON test tree (e6443bd, gcc-10) | E3, E4, E5 |
| `~/llama.cpp-off10` | KleidiAI-OFF gcc-10 test tree | E3 |
| `~/llama.cpp-mlp` | Prefetch test tree (D2 config in source) | E6 |
| `~/llama.cpp-pipe` | Pipelining test tree (`repack.cpp.orig` = pre-patch) | E6 |
| `~/models-bench/` | All GGUF files (Q4_K_M, QAD-Q4_0, Q8_0, Q5_K_M, Q6_K, IQ1_S, F16), `kleidi-bench.py`, `tune.py`, `openset-bench.py`, `mlp-*` / `pipe-*` result originals, `imatrix-lfm3-17b.dat`, `calib.txt`, `convert-venv/`, `lfm3-17b-f16/` | E1–E6 |
| `~/models-bench/LFM3-1.7B-IQ1_S.gguf` | 465 MB, sha256 `cc6fa8986f536dd4` (**reported-only**) | E5 |
| `~/profile-q4/` | `run.sh`, `run2.sh`, `call.py`, `stream.c` / `stream` (RAM benchmark) | E4 |
| `~/kleidi-build.log`, `~/off10-build.log`, `~/kleidi-llamabench.log` | KleidiAI build + bench logs | E3 |
| `~/mlp-d2-build.log`, `~/mlp-d4-build.log`, `~/mlp-d2-configure.log` | Prefetch build logs | E6 |
| `~/pipe-{base,p1,p2}-build.{log,out}`, `~/pipe-base2-build.{log,out}` | Pipelining build logs | E6 |
| `/tmp/mlp-perf2.sh`, `/tmp/mlp-perf-parse.py` | Perf scripts (VM `/tmp` — ephemeral, may no longer exist) | E6 |

## Missing raw data — stated honestly

- **Prefetch D4 source state:** the D4 binary was measured, but its
  source was a one-line literal override later reverted to the macro
  form; the on-disk tree is the D2 configuration. The D4 *results*
  (bench + perf) are preserved locally; the D4 *source* is not.
- **Pipelining P1 perf-stat:** perf was run for the baseline and P2
  only; no P1 perf file exists (P1 was judged on bench + 24-prompt
  numbers, which were flat to negative anyway).
- **Q4 profile run-1 perf-stat:** captured model load, not decode
  (documented in E4); run 2 is the valid decode window.
- **KleidiAI build logs:** VM-only (`~/kleidi-build.log`,
  `~/off10-build.log`); no local copies.
- **OpenSet draft-model probe log:** the failure
  (`the target and draft vocabs are not compatible`) is quoted in the
  E5 report; no separate local log file for the probe run is listed in
  the report's Files section.
- **Live Omni-2B reference numbers** (13.65–13.96 tok/s live build;
  16.67–16.91 tok/s test build) come from the E0 checklist's API
  measurements; no raw JSONL for those three calls is in the local
  folder.
- **No local copies exist of any VM-only file above.** Do not cite a
  hash for a VM-only file unless it is marked reported-only.

## How to verify this archive

```bash
cd ~/workspace/replanzo-voice-bot
sha256sum lfm-improvement-benchmark-2026-12-02.md lfm-tuning-2026-12-02.md \
  kleidiai-test-2026-12-02.md lfm3-q4-decode-profile-2026-12-02.md \
  openset-strategies-lfm3-1.7b-2026-12-02.md mlp-prefetch-test-2026-12-02.md \
  mlp-pipelining-test-2026-12-02.md lfm-prfm-gemv-experiment-2026-12-02.md \
  llm-load-decode-checklist-2026-12-02.md
# compare against the hashes in E0–E6 above; any mismatch means the file
# changed after 2026-12-03 (this archive does not move or delete originals)
```

*Compiled 2026-12-03, local-only (no VM, no SSH). Hashes computed on
this machine on 2026-12-03; VM-only files are listed without hashes, as
stated. Companion design investigation:
`lfm-kernel-design-next-2026-12-03.md` (same folder).*
