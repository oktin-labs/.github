<p>
  <img src="https://raw.githubusercontent.com/oktin-labs/.github/main/profile/oktin-labs-banner.svg?v=0.1.4.5" width="100%" alt="Oktin Labs" />
</p>

# Oktin Labs

We build small, fast, bloat-free open-source AI inference engines in Rust with native GPU kernels.

## Flagship Project

**[oktin](https://github.com/oktin-labs/oktin)** is a pure, headless LLM inference engine:
- **Small binary:** 1.31 MiB (CPU-only) / 1.80 MiB (NVIDIA CUDA + NVRTC; dynamically loads host driver), only 30 crates, zero `cargo-audit` vulnerabilities.
- **No conversion step:** Loads standard decoder-only Hugging Face `SafeTensors` directly (excludes pre-quantized `AWQ`/`GPTQ`, `PEFT` adapters, and custom `auto_map` Python code), with an optional integrity-checked `.oktin` cache.
- **Private by default:** Strict Zero Data Retention mode (no disk KV spill, no prompt logging, private `$XDG_RUNTIME_DIR/oktin/oktin.sock` with `0700` dir / `0600` socket).
- **Multi-backend:** CPU SIMD (`x86_64` AVX2/AVX-512 + `ARM64` NEON/dotprod #95/#97), NVIDIA CUDA (validated on `A100 sm_80`, `L4 sm_89`, `T4 sm_75`, `RTX 2080 Ti sm_75`, `RTX 3050 sm_86`, `MX130 sm_50`; #39/#100), AMD ROCm/HIP (VRAM-resident `Q4_G64` dispatch & 8-op live HIP parity #90/#92; RX 9070 XT `117.22 tok/s` #54), Vulkan 1.3 (shader/compute-validated on Intel Arc A750, 18/18 SPIR-V + `DEVICE_LOCAL` staging + live parity), and Apple Metal (CI-checked, awaiting community hardware receipts).
- **Easy to embed:** CLI (`--json`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi`, `773 KiB`), and optional OpenAI/Anthropic HTTP/SSE gateway (`oktin-edge`, `0.48 MiB`).
- **v0.1.4.5 patch highlights:** P1–P4 CPU/CUDA/Serving roadmap (#133), BF16 `M >= 16` WMMA + GQA Split-K up to 64, native Qwen3-VL / BGE / `owl-point` workers over private `oktin-edge` IPC (#137–#142, #144), resident weight page-cache release (#143), Qwen3.5 Slice 2 (#146), streamed KV reuse fix (#147), and official Windows CUDA 12.9 Pascal (`sm_61`) release asset (#148).
- **v0.1.4.3 patch highlights:** Sub-2 MiB CUDA+NVRTC binary (`1.80 MiB`), `sm_80+` BF16 HMMA FA2 & INT8 `m16n8k32` prefill (#115), bit-exact GPU `Q4_G64` cold-load quantizer (#118), single-arch SASS-only fatbins & fused `SwiGLU -> Q8_G64` (#127, #129, #130), Qwen3.5 loader slice (#47), BF16 Split-K FlashDecoding, double-buffered `BK=32` BF16 WMMA prefill (`sm_80+` BF16 / `sm_75` FP16), Turing `GQA=4` `k8v4` FlashAttention, and CPU `dot_bf16_4x4_avx2` batched prefill.
- **v0.1.4.2 patch highlights:** CUDA/CPU hardening (#96: FlashDecoding Split-K, `sm_75+` INT8 MMA prefill, `hd128_q4` FlashAttention, 8-row NTA/AVX2 CPU saturation, Adaptive KV Guard, opt-in `--shed-noise`), fused GPU Gumbel-Max sampling & serving foundations (#101: `PagedKvAllocator`, `BlockPrefixCache` with volatile ZDR zeroization, `BatchedGraphBucketRegistry`, `ContinuousScheduler`), ROCm VRAM-resident decode & 8-op live HIP parity (#88/#90/#92), ARM64/SBC hardening (#98: `300s` microSD timeout, `3500 MiB` headroom floor, live CPU SIMD parity, multi-threaded `cpu_bw_probe`, `cpu_pool_threads` in `oktin doctor`), and decoupled non-blocking macOS releases with auto-retry (#104).
- **v0.1.4.1 patch highlights:** ROCm `Q4_G64` daemon dispatch & 6-kernel live HIP parity (#65), `oktin-edge` nested usage / `stream` flag / IPC `502` / DNS-rebind `Host` guard / embeddings cap (#72, #73, #78), `oktin-hw` `saturating_mul` overflow fix (#74), and non-blocking macOS release CI + aligned v7 actions (#68, #78).
- **v0.1.4 highlights:** CUDA `embed`/`rerank`/`classify` + bidirectional encoders (`BERT`/`RoBERTa`/`XLM-R`/`BGE-M3`), Gated DeltaNet (`Qwen3.5`) linear attention (`O(1)` state + live RTX 3050 kernel parity), Fast-TurboQuant FWHT `i8` KV & `--memory-guard`, `BitNet b1.58`, pure-Rust RFC 1951 PNG & Whisper layers, `oktin-edge` parity (`/v1/completions`, `/v1/responses`, `/tokenize`, `/detokenize`, `/v1/audio/transcriptions`), Windows HIP/ROCm RDNA 1–4 support, and `qwen3-1.7b` CUDA `142.97 tok/s` median.
- **v0.1.3 highlights:** Mini-LLM-BLAS CUDA prefill kernels (`1.86×–4.80×` faster Q4 DP4A prefill), thermal-aware `cudaDeviceScheduleBlockingSync` & Elastic Governor (laptop CPU temps lowered `13–27 °C`), `oktin doctor --reprobe --json`, deterministic CycloneDX 1.5 SBOM, and SLSA build provenance.
- **License:** Licensed under **`Apache-2.0`**.

## Quick Links

- [Repository & docs](https://github.com/oktin-labs/oktin)
- [Pre-built releases](https://github.com/oktin-labs/oktin/releases)
- [Community Discussions](https://github.com/oktin-labs/oktin/discussions)
- [Sponsor Oktin Labs](https://github.com/sponsors/alifakbxr)
