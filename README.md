<div align="center">

# deep-sea-creator-dashboard

<p>
  <a href="README.md"><b>简体中文</b></a> · <a href="README.en.md">English</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-On--Demand%20%7C%20%E6%8C%89%E9%9C%80%E7%BB%B4%E6%8A%A4-d29922?style=flat-square" alt="Status: On-Demand" />
  <img src="https://img.shields.io/badge/Version-v0.2.11-1f6feb?style=flat-square" alt="Version v0.2.11" />
  <img src="https://img.shields.io/badge/Obsidian-%3E%3D1.5.0-7c3aed?style=flat-square&logo=obsidian&logoColor=white" alt="Obsidian >= 1.5.0" />
  <img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-6e7681?style=flat-square" alt="License PolyForm Noncommercial 1.0.0" />
</p>

<p><b>潮汐创作台 · Deep Sea Creator Dashboard</b><br/>
将 Obsidian 中的作品、方法笔记、选题与草稿映射为可交互深海神经网络图谱的创作看板插件。</p>

</div>

> [!NOTE]
> **维护状态：按需维护（On-Demand）** — 本项目功能已趋稳定，按需修复缺陷或接纳社区 PR，不保证高频迭代。核心主力项目请见 [Fish-under-sea 主页](https://github.com/Fish-under-sea)。

---

## ✨ 功能特性

在 Obsidian 中，中心一颗光球与五只发光水母代表五大创作模块：点开水母，触须如伞面展开至每一篇内容；点开单篇内容，右侧滑出完整数据与双向链接分析。

- **两种打开方式**
  - **独立视图**：命令面板搜索「潮汐创作台」，或点击左侧栏**神经网络图标**打开；点击左侧栏**最大化图标**可一键收起左右侧栏、全区铺满。
  - **笔记内嵌**：在任意笔记中插入 `neural-dashboard` 代码块即可内嵌看板实例（同一时刻最多 2 个活跃实例）：
    ````markdown
    ```neural-dashboard
    ```
    ````
- **三层交互体验**：水母（模块）→ 内容列表 → 分析栏（出链 / 反链 / 双向链接、话题标签、二度关联）；按 `Esc` 或点击面包屑逐层返回。
- **中英双语与无障碍**：内置中英双语界面，自动尊重系统「减少动态效果」设置。
- **纯本地离线**：直接读取当前 Vault 笔记，运行配置存于插件 `data.json`；**不联网、无遥测、无 AI 调用**。

---

## 💻 兼容性与安装

- **环境要求**：Obsidian `≥ 1.5.0`，**仅桌面端**（`isDesktopOnly: true`）。

### 方式一：GitHub Release 整包（推荐）

1. 前往 [Releases](https://github.com/Fish-under-sea/deep-sea-creator-dashboard/releases) 下载 `deep-sea-creator-dashboard-<版本>.zip`。
2. 解压后将 `deep-sea-creator-dashboard` 文件夹放入 `<你的 Vault>/.obsidian/plugins/`，确保路径为 `.obsidian/plugins/deep-sea-creator-dashboard/manifest.json`。
3. 重启 Obsidian（或在「设置 → 第三方插件」刷新），启用「潮汐创作台」。

### 方式二：手动放置

将仓库根目录的 `manifest.json`、`main.js`、`avatar.svg` 与 `assets/` 一并复制到 `<你的 Vault>/.obsidian/plugins/deep-sea-creator-dashboard/`。

> [!IMPORTANT]
> `assets/`（光球与水母的 `.mp4` / `.jpg` 素材，约 9 MB）是运行时**必需**文件，必须与 `main.js` 放在同一插件目录。部分自动安装器（如 BRAT）仅下载 `main.js` 和 `manifest.json` 而不会拉取 `assets/`，请优先使用 Release 整包安装。

---

## 🛠️ 开发与构建

需要 Node.js `20.19+` 或 `22.12+`：

```bash
npm install
npm run build   # esbuild transform：src/main.js -> main.js（仅压缩，不改语义）
npm test        # 产物结构硬校验
npm run check   # node --check src/main.js
```

| 路径 | 作用 |
| :--- | :--- |
| `src/main.js` | 唯一逻辑源码（详见下方「源码来源与限制」） |
| `main.js` | 构建产物（已入库，便于审查与手动安装） |
| `scripts/build.mjs` | esbuild 单文件压缩脚本 |
| `test/artifact.test.mjs` | 构建产物校验测试 |
| `.github/workflows/` | CI（构建与测试）与 Release（tag 自动发版） |
| `assets/` | 运行时必需视频与图片素材 |
| `manifest.json` | Obsidian 插件清单 |

### 源码来源与限制

本仓库的 `src/main.js` 由上一版发布产物 `main.js` 格式化复原（recovered source）得到，**并非原作者原始多文件工程源码**：

- 变量名保留压缩态（如 `Y1`、`ec`），结构为 `bundle → 格式化 → 重新压缩`。
- `npm run build` 仅做重新压缩，产物行为与上一版完全一致，后续可在此基础上渐进重构。

---

## 📜 来源、署名与许可证（重要）

- 本插件为 **luoluo-121** 的网页看板 [neural-creator-dashboard](https://github.com/luoluo-121/neural-creator-dashboard) 的**插件化衍生作品**，致谢原作者及所有上游贡献者。
- 沿用 **PolyForm Noncommercial License 1.0.0**（见 [LICENSE](LICENSE)）：**仅限非商业用途**学习、使用与分发；商业用途须另行获取授权。
- 分发时必须完整保留上游 Required Notice 与 MIT 历史例外说明，见 [NOTICE.md](NOTICE.md)。

> [!WARNING]
> **关于 Obsidian 官方社区插件目录**：Obsidian 开发者政策规定，未经原作者公开可验证书面许可的 Fork/衍生作品不得上架官方社区目录（当前上游仍在活跃更新）。因此本仓库仅通过 GitHub Releases 自行分发。
