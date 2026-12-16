<div align="right">
<details>
<summary><b>Languages</b></summary>

- **English**
- [简体中文](README.md)
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# Apple Device Model Fit

**How big a local LLM can this Mac / iPad / iPhone actually run?**

Pick your device, pick a model, and the page works out how much usable memory it takes, whether it fits, and roughly how fast it will be — then sends you straight to ModelScope or Hugging Face to download it.

[![Live](https://img.shields.io/badge/Live-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![Verdict](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="Mobile view">

![One-tap sharing: copy verdict, QR code, system share](screenshot-share.jpg)

## Quick start

- **Online**: <https://blackjaxx.github.io/mac-model-fit/>
- **Offline**: double-click `index.html`. No server needed; only model lookup needs network

## Features

- **Multilingual UI**: switch between 11 languages from the top-right corner (Simplified and Traditional Chinese, English, Japanese, Korean, Russian, French, Spanish, German, Portuguese, Italian); language packs load on demand.
- **Multi-Mac distributed inference**: pick one, two or up to six Macs and configure each one separately; memory is pooled at 90% and speed is estimated from the slowest machine, discounted by the interconnect (Thunderbolt / 10GbE / WiFi).
- **Devices**: Macs (all Apple Silicon M1–M6, specs checked against Apple's site in 2026-12, including M3 Max 14/16-core and RAM tier differences), iPads (Pro M5 / Air M4 / mini 8 / entry), iPhones (18 Pro / 17 Pro / Air / 17 / 16 series)
- **Memory budget shown as a formula**: Macs support strict and lenient modes (sysctl); iPhones and iPads use frontmost-app memory heuristics (8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **Plain-language explainers** for parameter count, quantization and context length
- **Paste a ModelScope / HF link or model name** to detect parameter count, context and KV cache layout (GQA / MLA / sliding window / hybrid linear attention)
- **50 popular local models** auto-tagged for your device (smooth / tight / won't run), covering chat, code, vision, embeddings, speech and image generation, plus a "phone friendly" filter
- **On-device app guide** for phones (PocketPal AI, Locally AI, LLM Farm, AI Edge Gallery, …)
- **One-tap sharing**: copy the verdict and link, show a QR code, or use the system share sheet. The link carries your device config, so whoever opens it sees the same verdict

## Share links

Once you pick a device, the address bar carries the config, e.g.

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| Param | Meaning | Values |
| --- | --- | --- |
| `d` | Device type | `mac` / `ipad` / `iphone` |
| `p` | Mobile model id | see the device list on the page |
| `c` | Chip | `m1` – `m6` |
| `t` | Tier | `base` / `pro` / `max` / `ultra` |
| `v` | Chip variant | `14c` / `16c` |
| `r` | Unified memory (GB) | number |
| `m` | Budget mode | `strict` / `lenient` |
| `b` | Parameters (B) | 0.3 – 700 |
| `q` | Quantization | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | Context (k tokens) | 4 / 8 / 16 / 32 / 64 / 128 |

Invalid values fall back to the nearest supported one.

## How the estimates work, and where they fall short

- Q4_K_M ≈ 4.8 bits/weight (measured: ~0.6 GB per billion parameters for mainstream 2026 GGUFs); Q8 ≈ 8.5 bits
- KV cache is computed per model from its `config.json` layout (GQA / MLA compression / sliding window / hybrid linear attention)
- Speed ≈ memory bandwidth × 0.65 (× 0.5 on mobile) ÷ active weight size; expect ±30%
- macOS only lets the GPU use roughly 67–75% of unified memory by default; `sudo sysctl iogpu.wired_limit_mb=…` raises it (advanced; leave 2–3 GB for the system)
- A-series bandwidth and iOS frontmost-app memory come from public data and community experience, not from Apple
- **These are estimates. Trust what Ollama / LM Studio / PocketPal report at runtime (typically ±15%)**

## Privacy

A static single page: no backend, no build step, no data collection, no third-party analytics. Your config lives only in your own browser's `localStorage`. There are only two kinds of network request: model lookup through hf-mirror.com (with name-based parsing as fallback), and loading a language pack (`lang/*.js`) from the same site when you switch language.

## Feedback

Found a wrong spec or model detail, or want a new device / model? Open an issue:

- [Data correction](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [New device / model / feature](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## Third-party

QR codes use [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 (Kazuhiko Arase, MIT), minified and inlined into `index.html` — no external requests.

## License

[MIT](LICENSE)
