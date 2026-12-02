<div align="center">

# deep-sea-creator-dashboard

<p>
  <a href="README.md">简体中文</a> · <a href="README.en.md"><b>English</b></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-On--Demand%20%7C%20%E6%8C%89%E9%9C%80%E7%BB%B4%E6%8A%A4-d29922?style=flat-square" alt="Status: On-Demand" />
  <img src="https://img.shields.io/badge/Version-v0.2.11-1f6feb?style=flat-square" alt="Version v0.2.11" />
  <img src="https://img.shields.io/badge/Obsidian-%3E%3D1.5.0-7c3aed?style=flat-square&logo=obsidian&logoColor=white" alt="Obsidian >= 1.5.0" />
  <img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-6e7681?style=flat-square" alt="License PolyForm Noncommercial 1.0.0" />
</p>

<p><b>Deep Sea Creator Dashboard (潮汐创作台)</b><br/>
An Obsidian plugin that maps your works, method notes, ideas, and drafts into an interactive deep-sea neural-network dashboard.</p>

</div>

> [!NOTE]
> **Maintenance Status: On-Demand** — Feature-complete and maintained on demand (bug fixes and community PRs). For flagship projects, visit [Fish-under-sea](https://github.com/Fish-under-sea).

---

## ✨ Features

Inside Obsidian, a glowing central orb and five bioluminescent jellyfish represent five creative modules. Click a jellyfish to unfurl its tentacles into individual notes; click any note to open a right-side analytics panel with full metrics and bidirectional links.

- **Two Ways to Open**
  - **Standalone View**: Run *潮汐创作台 / Deep Sea Creator Dashboard* from the Command Palette or click the **neural-network ribbon icon**; click the **maximize ribbon icon** to collapse both sidebars and expand the dashboard full-width.
  - **Embedded in Notes**: Insert a `neural-dashboard` code block inside any note (up to 2 active embedded instances at once):
    ````markdown
    ```neural-dashboard
    ```
    ````
- **Three-Layer Exploration**: Jellyfish (module) → Content list → Analytics drawer (outgoing links, backlinks, bidirectional links, topics, second-degree connections); press `Esc` or click breadcrumbs to step back.
- **Bilingual & Accessible**: Built-in Chinese/English UI that respects the OS *Reduce Motion* preference.
- **100% Local & Offline**: Reads directly from your current Obsidian vault and stores settings in plugin `data.json`; **no network requests, no telemetry, no AI API calls**.

---

## 💻 Compatibility & Installation

- **Requirements**: Obsidian `≥ 1.5.0`, **desktop only** (`isDesktopOnly: true`).

### Option 1: GitHub Release Bundle (Recommended)

1. Download `deep-sea-creator-dashboard-<version>.zip` from [Releases](https://github.com/Fish-under-sea/deep-sea-creator-dashboard/releases).
2. Extract the `deep-sea-creator-dashboard` folder into `<your-vault>/.obsidian/plugins/` so the manifest sits at `.obsidian/plugins/deep-sea-creator-dashboard/manifest.json`.
3. Reload Obsidian (or refresh Community Plugins in Settings) and enable the plugin.

### Option 2: Manual Copy

Copy `manifest.json`, `main.js`, `avatar.svg`, and the entire `assets/` directory from the repo root into `<your-vault>/.obsidian/plugins/deep-sea-creator-dashboard/`.

> [!IMPORTANT]
> The `assets/` folder (~9 MB of `.mp4` / `.jpg` media for the orb and jellyfish) is **required at runtime**. Auto-installers such as BRAT typically only download `main.js` and `manifest.json`, omitting `assets/`. Always install from the Release zip bundle.

---

## 🛠️ Development & Build

Requires Node.js `20.19+` or `22.12+`:

```bash
npm install
npm run build   # esbuild transform: src/main.js -> main.js (minify only, identical semantics)
npm test        # artifact structure verification
npm run check   # node --check src/main.js
```

| Path | Purpose |
| :--- | :--- |
| `src/main.js` | Single logic source (see *Source Provenance & Limitations* below) |
| `main.js` | Committed build artifact for inspection & manual installation |
| `scripts/build.mjs` | esbuild single-file minification script |
| `test/artifact.test.mjs` | Build artifact integrity tests |
| `.github/workflows/` | CI (build + test) and Release (tag-triggered packaging) |
| `assets/` | Required runtime video/image assets |
| `manifest.json` | Obsidian plugin manifest |

### Source Provenance & Limitations

`src/main.js` is a formatted recovery of the previously released `main.js` bundle rather than the upstream author's original multi-file source:

- Minified identifiers (e.g. `Y1`, `ec`) remain in place (`bundle → format → re-minify`).
- `npm run build` re-minifies the recovered source while preserving runtime behavior, providing a practical baseline for incremental refactoring.

---

## 📜 Attribution & License (Important)

- Derived as an Obsidian plugin from **luoluo-121**'s web dashboard [neural-creator-dashboard](https://github.com/luoluo-121/neural-creator-dashboard). Full credit to the original author and upstream contributors.
- Licensed under the **PolyForm Noncommercial License 1.0.0** ([LICENSE](LICENSE)): **noncommercial use only**; commercial use requires separate permission.
- Redistributions must retain the upstream Required Notice and historical MIT exception in [NOTICE.md](NOTICE.md).

> [!WARNING]
> **Obsidian Community Directory Policy**: Obsidian's developer policy prohibits derivative/forked plugins from entering the official Community Plugins directory without explicit, publicly verifiable written permission from the upstream author (while upstream remains active). Accordingly, this plugin is distributed solely via GitHub Releases.
