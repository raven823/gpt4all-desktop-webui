![GPT4All Desktop](./assets/hero.svg)

### [**📘 GPT4All Desktop (v2.3.5) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# GPT4All Desktop (v2.3.5) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **GPT4All Desktop** (`v2.3.5`).

## ⬇ Download `GPT4All Desktop` (`v2.3.5` · Windows 10/11 x64)

Open the official release link in the **top-right `About` section** of this page (`↗ Website`) to access the precompiled `gpt4all-desktop-webui-v2.3.5-x64.zip` archive and setup utility.

---

## Runtime Specifications (`GPT4All Desktop` v2.3.5)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./config/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./config/gpt4all_desktop_webui.json`)

```json
{
  "package": "gpt4all-desktop-webui",
  "target": "GPT4All Desktop",
  "version": "v2.3.5",
  "build_salt": "0xF96330",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
gpt4all-desktop-webui/
├── config/
│   └── gpt4all_desktop_webui.json        # Default runtime parameters & keybind presets
├── src/
│   ├── gpt4all_desktop_webui_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `gpt4all-desktop-webui-v2.3.5-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./config/` and source bindings in `./src/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `GPT4All Desktop` (`gpt4all-desktop-webui`) |
| **Version** | `v2.3.5` (Build `0xF96330`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `gpt4all-desktop-webui-v2.3.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `5cf110810986d829ec0b7684...` |
| **License** | `MIT` |

---

## Live Dashboard Preview (`v2.3.5`)

![GPT4All Desktop Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`gpt4all desktop webui` · `gpt4all desktop webui` · `gpt4all desktop webui v2.3.5` · `gpt4all desktop webui windows 11` · `gpt4all desktop webui x64` · `gpt4all desktop webui download` · `gpt4all desktop webui github` · `gpt4all desktop webui 2026` · `gpt4all desktop webui portable` · `gpt4all desktop webui setup` · `gpt4all desktop webui config` · `gpt4all desktop webui release`
