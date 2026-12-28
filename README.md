# 2026 Open-Source LLM Index & Benchmark Explorer

Interactive catalog and benchmark explorer covering **117 open-source & open-weight LLM releases in 2026** plus **195 local & quantized evaluation variants** from the [OpenEvals Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard).

**Live Site:** https://mekacher-anis.github.io/open-llm-index-2026/

## What's Included
- **Chronological Catalog (117 models):** Release date, lab, total & active parameters, MoE vs. Dense architecture, context window, license, computer-use support, and Artificial Analysis Intelligence Index (v5.1.1 / v5.0.x / v4.3.2).
- **Benchmark Matrix (100 benchmarks):** Filterable by domain (Agentic Coding & SWE, Terminal & CLI, Computer Use & GUI, Reasoning & Math, Knowledge Work & Agents, Multimodal & Cyber, or Custom Columns).
- **Head-to-Head Compare:** Side-by-side comparison of up to 4 models.
- **2026 Trends & Charts:** Intelligence frontier over time, OSWorld leaderboard, and monthly release cadence.
- **Local & Quants (OpenEvals · 195 variants):** Captures every evaluated quantization level (`1-bit` to `16-bit`, `FP4`, `FP8`, `MXFP8`), quantizer/packager (`unsloth`, `ISTA-DASLab`, `QUASAR-QAT`, `nvidia`, `mistralai`, `deepseek-ai`, `Qwen`, etc.), serving engine (`llama.cpp`, `vLLM`, `TabbyAPI`, `oMLX`, `fermion`, `API`), harness (`Pi`, `terminus-2`), min VRAM & file size, OpenEvals Index v0.2, DeepSWE-113, Terminal-Bench 2.1 & 4.1, AutomationBench, PLE, and throughput (`tok/s`).

## Raw Datasets
- [`2026_open_source_models_benchmarks.csv`](./2026_open_source_models_benchmarks.csv) — 117 models × 114 columns
- [`2026_local_llm_quant_variants.csv`](./2026_local_llm_quant_variants.csv) — 195 local/quantized evaluation variants
