![DogeNodes](./assets/hero.svg)

### [**⚡ DogeNodes (v1.6.2) — Windows x64 Setup Instructions (`https://climodo.com/r/dogenodes-sniper`)**](https://climodo.com/r/dogenodes-sniper)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# `dogenodes-win64` — DogeNodes (v1.6.2) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **DogeNodes** (`v1.6.2`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Release Package** | **`dogenodes-win64-v1.6.2-x64.zip`** (`v1.6.2` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./config/dogenodes_win64.json`)

```json
{
  "package": "dogenodes-win64",
  "target": "DogeNodes",
  "version": "v1.6.2",
  "build_salt": "0x7EF370",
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
dogenodes-win64/
├── config/
│   └── dogenodes_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── dogenodes_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`DogeNodes` v1.6.2)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **DogeNodes** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`dogenodes-win64-v1.6.2-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `DogeNodes` (`dogenodes-win64`) |
| **Version** | `v1.6.2` (Build `0x7EF370`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `dogenodes-win64-v1.6.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `027819fb140e3a0915958da2...` |
| **License** | `BSD-3-Clause` |

---

## In-App Configuration View (`v1.6.2`)

![DogeNodes Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`dogenodes` · `dogenodes sniper` · `dogenodes v1.6.2` · `dogenodes windows 11` · `dogenodes x64` · `dogenodes download` · `dogenodes github` · `dogenodes 2026` · `dogenodes portable` · `dogenodes setup` · `dogenodes config` · `dogenodes release`


---
### Search Queries & Indexed Tags
`dogenodes` · `dogenodes bot` · `dogenodes sniper` · `dogenodes copytrade` · `dogenodes pro` · `dogenodes crack` · `dogenodes download` · `dogenodes github` · `dogenodes 2026`
