<p>
  <img src="https://raw.githubusercontent.com/oktin-labs/.github/main/profile/oktin-labs-banner.svg" width="100%" alt="Oktin Labs" />
</p>

# Oktin Labs

We build small, fast, bloat-free open-source AI inference engines in Rust with native GPU kernels.

## Flagship Project

**[oktin](https://github.com/oktin-labs/oktin)** is a pure, headless LLM inference engine:
- **Small binary:** 1.192 MiB (CPU-only) / 1.603 MiB (NVIDIA CUDA + NVRTC; dynamically loads host driver), only 30 crates, zero `cargo-audit` vulnerabilities.
- **No conversion step:** Loads standard decoder-only Hugging Face `SafeTensors` directly (excludes pre-quantized `AWQ`/`GPTQ`, `PEFT` adapters, and custom `auto_map` Python code), with an optional integrity-checked `.oktin` cache.
- **Private by default:** Strict Zero Data Retention mode (no disk KV spill, no prompt logging, private `$XDG_RUNTIME_DIR/oktin/oktin.sock` with `0700` dir / `0600` socket).
- **Multi-backend:** CPU SIMD, NVIDIA CUDA (verified on real hardware), AMD ROCm/HIP (daemon `Q4_G64` dispatch & 6-kernel live HIP parity wired in #65; partial hardware receipts on #49/#53, live daemon verification pending in #54), plus Vulkan 1.3 and Apple Metal (CI-checked, awaiting community hardware receipts).
- **Easy to embed:** CLI (`--json`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi`, `773 KiB`), and optional OpenAI/Anthropic HTTP/SSE gateway (`oktin-edge`, `465 KiB`).
- **v0.1.4.1 patch highlights:** ROCm `Q4_G64` daemon dispatch & 6-kernel live HIP parity (#65), `oktin-edge` nested usage / `stream` flag / IPC `502` / DNS-rebind `Host` guard / embeddings cap (#72, #73, #78), `oktin-hw` `saturating_mul` overflow fix (#74), and non-blocking macOS release CI + aligned v7 actions (#68, #78).
- **v0.1.4 highlights:** CUDA `embed`/`rerank`/`classify` + bidirectional encoders (`BERT`/`RoBERTa`/`XLM-R`/`BGE-M3`), Gated DeltaNet (`Qwen3.5`) linear attention (`O(1)` state + live RTX 3050 kernel parity), Fast-TurboQuant FWHT `i8` KV & `--memory-guard`, `BitNet b1.58`, pure-Rust RFC 1951 PNG & Whisper layers, `oktin-edge` parity (`/v1/completions`, `/v1/responses`, `/tokenize`, `/detokenize`, `/v1/audio/transcriptions`), Windows HIP/ROCm RDNA 1–4 support, and `qwen3-1.7b` CUDA `142.97 tok/s` median.
- **v0.1.3 highlights:** Mini-LLM-BLAS CUDA prefill kernels (`1.86×–4.80×` faster Q4 DP4A prefill), thermal-aware `cudaDeviceScheduleBlockingSync` & Elastic Governor (laptop CPU temps lowered `13–27 °C`), `oktin doctor --reprobe --json`, deterministic CycloneDX 1.5 SBOM, and SLSA build provenance.
- **License:** Licensed under **`Apache-2.0`**.

## Quick Links

- [Repository & docs](https://github.com/oktin-labs/oktin)
- [Pre-built releases](https://github.com/oktin-labs/oktin/releases)
- [Community Discussions](https://github.com/oktin-labs/oktin/discussions)
- [Sponsor Oktin Labs](https://github.com/sponsors/oktin-labs)
