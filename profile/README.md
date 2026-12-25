<p>
  <img src="https://raw.githubusercontent.com/oktin-labs/.github/main/profile/oktin-labs-banner.svg" width="100%" alt="Oktin Labs" />
</p>

# Oktin Labs

We build small, fast, bloat-free open-source AI inference engines written in Rust.

## Flagship Project

**[oktin](https://github.com/oktin-labs/oktin)** is a pure, headless LLM inference engine:
- **Small binary:** 1.2 MB (CPU-only) / 1.5 MB (NVIDIA CUDA + NVRTC), only 30 crates, zero `cargo-audit` vulnerabilities.
- **No conversion step:** Loads Hugging Face `SafeTensors` directly, with an optional integrity-checked `.oktin` cache.
- **Private by default:** Strict Zero Data Retention mode (no disk KV spill, no prompt logging, private `0600` Unix socket).
- **Multi-backend:** CPU SIMD, NVIDIA CUDA, Vulkan 1.3, AMD ROCm/HIP, and Apple Metal.
- **Easy to embed:** CLI (`--json`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi`), and optional OpenAI/Anthropic HTTP/SSE gateway (`oktin-edge`).
- **License:** Dual-licensed under **`MIT OR Apache-2.0`**.

## Quick Links

- [Repository & docs](https://github.com/oktin-labs/oktin)
- [Pre-built releases](https://github.com/oktin-labs/oktin/releases)
- [Community Discussions](https://github.com/oktin-labs/oktin/discussions)
- [Sponsor Oktin Labs](https://github.com/sponsors/oktin-labs)
