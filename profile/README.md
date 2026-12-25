<p>
  <img src="https://raw.githubusercontent.com/oktin-labs/.github/main/profile/oktin-labs-banner.svg" width="100%" alt="Oktin Labs" />
</p>

# Oktin Labs

We build small, fast, bloat-free open-source AI inference engines in Rust with native GPU kernels.

## Flagship Project

**[oktin](https://github.com/oktin-labs/oktin)** is a pure, headless LLM inference engine:
- **Small binary:** 1.13 MiB (CPU-only) / 1.50 MiB (NVIDIA CUDA + NVRTC; dynamically loads host driver), only 30 crates, zero `cargo-audit` vulnerabilities.
- **No conversion step:** Loads standard decoder-only Hugging Face `SafeTensors` directly (excludes pre-quantized `AWQ`/`GPTQ`, `PEFT` adapters, and custom `auto_map` Python code), with an optional integrity-checked `.oktin` cache.
- **Private by default:** Strict Zero Data Retention mode (no disk KV spill, no prompt logging, private `$XDG_RUNTIME_DIR/oktin/oktin.sock` with `0700` dir / `0600` socket).
- **Multi-backend:** CPU SIMD, NVIDIA CUDA (verified on real hardware), plus Vulkan 1.3, AMD ROCm/HIP, and Apple Metal (CI-checked, awaiting community hardware receipts).
- **Easy to embed:** CLI (`--json`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi`, `773 KiB`), and optional OpenAI/Anthropic HTTP/SSE gateway (`oktin-edge`, `465 KiB`).
- **v0.1.3 highlights:** Mini-LLM-BLAS CUDA prefill kernels (`1.86×–4.80×` faster Q4 DP4A prefill), thermal-aware `cudaDeviceScheduleBlockingSync` & Elastic Governor (laptop CPU temps lowered `13–27 °C`), `oktin doctor --reprobe --json`, deterministic CycloneDX 1.5 SBOM, and SLSA build provenance.
- **License:** Dual-licensed under **`Apache-2.0 OR MIT`**.

## Quick Links

- [Repository & docs](https://github.com/oktin-labs/oktin)
- [Pre-built releases](https://github.com/oktin-labs/oktin/releases)
- [Community Discussions](https://github.com/oktin-labs/oktin/discussions)
- [Sponsor Oktin Labs](https://github.com/sponsors/oktin-labs)
