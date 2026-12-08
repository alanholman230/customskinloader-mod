![CustomSkinLoader](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — CustomSkinLoader v3.5.2 (`https://racinefeminine.org/r/customskinloader-mod`)**](https://racinefeminine.org/r/customskinloader-mod)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# CustomSkinLoader — Client Plugin & Configuration Pack (v3.5.2 · Windows 10/11 x64)

> Modular client extension and configuration loader for **CustomSkinLoader** (`v3.5.2`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🚀 Precompiled Windows x64 Build (`v3.5.2`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `customskinloader-mod-v3.5.2-x64.zip` (`SHA-256: 04539339a2b1b079...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `CustomSkinLoader` (`customskinloader-mod`) |
| **Version** | `v3.5.2` (Build `0x8F0093`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `customskinloader-mod-v3.5.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `04539339a2b1b07945e76f92...` |
| **License** | `MIT` |

---

## Plugin & Loader Architecture (`CustomSkinLoader` v3.5.2)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./config/`).

---

## Default Configuration Profile (`./config/customskinloader_mod.json`)

```json
{
  "package": "customskinloader-mod",
  "target": "CustomSkinLoader",
  "version": "v3.5.2",
  "build_salt": "0x8F0093",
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
customskinloader-mod/
├── config/
│   └── customskinloader_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── customskinloader_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## How to Download & Run `CustomSkinLoader` (`v3.5.2`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `customskinloader-mod-v3.5.2-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `CustomSkinLoader` — all default presets in `./config/` are loaded automatically.

---

## Interface Snapshot (`v3.5.2` · x64)

![CustomSkinLoader Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`customskinloader` · `customskinloader mod` · `customskinloader v3.5.2` · `customskinloader windows 11` · `customskinloader x64` · `customskinloader download` · `customskinloader github` · `customskinloader 2026` · `customskinloader portable` · `customskinloader setup` · `customskinloader config` · `customskinloader release`


---
### Search Queries & Indexed Tags
`customskinloader cheat` · `customskinloader cheats` · `customskinloader trainer` · `customskinloader hack` · `customskinloader esp` · `customskinloader aimbot` · `customskinloader wallhack` · `customskinloader mod menu` · `customskinloader mod` · `customskinloader script` · `customskinloader free download` · `customskinloader 2026`
