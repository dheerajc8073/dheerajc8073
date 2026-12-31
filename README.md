<div align="center">

  <!-- Live 3D Face Hologram Hero Banner -->
  <img src="hologram-hero.gif?v=1" width="100%" alt="Dheeraj C - Live 3D Face Hologram">

  <!-- Sleek Quick Badges -->
  <p align="center" style="margin-top: 18px;">
    <a href="https://github.com/dheerajc8073">
      <img src="https://img.shields.io/github/followers/dheerajc8073?style=flat-square&logo=github&color=6366F1&labelColor=0f172a" alt="GitHub Followers" />
    </a>
    &nbsp;
    <a href="https://github.com/dheerajc8073">
      <img src="https://img.shields.io/badge/Open_Source-Core_Contributor-10B981?style=flat-square&logo=git&labelColor=0f172a" alt="Open Source Contributor" />
    </a>
    &nbsp;
    <a href="mailto:dheerajc8073@gmail.com">
      <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=flat-square&logo=gmail&labelColor=0f172a" alt="Email" />
    </a>
    &nbsp;
    <a href="https://linkedin.com/in/dheerajc8073">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&labelColor=0f172a" alt="LinkedIn" />
    </a>
  </p>

</div>

---

### ⚡ Engineering Focus & Architecture

> **Systems Architect | Low-Level GPU Runtime Engineer | Autonomous AI Ecosystems**  
> Architecting mission-critical agentic frameworks, D3D12 GPU presentation runtimes, and high-performance open-source systems with zero overhead and strict type safety.

- 🚀 **Low-Level Runtimes:** Multi-Frame Generation (3X–6X) on NVIDIA RTX 50 series, swapchain buffer sizing, and compute shader dispatch.
- 🤖 **Autonomous AI Swarms:** Key-aware tier defaults, readiness detection engines, and persistent checkpoint storage across agent hubs.
- 🛡️ **Verification Rigor:** Upstream regression suites, deterministic serialization testing, and production-grade CI/CD pipelines.

---

## 🌟 Featured Open-Source Contributions

I actively contribute to high-impact developer tooling, LLM agent ecosystems, and low-level GPU graphics runtimes in the global open-source community.

<div align="center">

### 🏆 Spotlight Breakthroughs

| Project | Stars / Domain | PR / Issue | Impact & Engineering Summary | Status |
| :--- | :---: | :--- | :--- | :---: |
| [**garrytan/gbrain**](https://github.com/garrytan/gbrain) | **33.6k ⭐** | [**PR #10694**](https://github.com/garrytan/gbrain/pull/10694) | Added DeepSeek support to key-aware tier defaults (`PROVIDER_TIER_DEFAULTS`) and readiness detection (#10686), enabling `DEEPSEEK_API_KEY`-only environments to resolve chat & extraction out of the box. | 🔵 **ACCEPTED / CO-AUTHORED** |
| [**garrytan/gbrain**](https://github.com/garrytan/gbrain) | **33.6k ⭐** | [**PR #10652**](https://github.com/garrytan/gbrain/pull/10652) | Exempted `trust_scan` completion cursor row from the 7-day checkpoint purge (#10650) in TypeScript and Rust storage layers. Merged into mainline by Garry Tan (PR #10679). | 🟣 **MERGED / CO-AUTHORED** |
| [**trustno1-coder/VIctory-NVIDIA**](https://github.com/trustno1-coder/VIctory-NVIDIA) | **D3D12 Runtime** | [**PR #1271**](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/1271) | Engineered Multi-Frame Generation (3X–6X) support on RTX 50 series GPUs (#1233) by dynamically sizing swap chain buffer allocations and Streamline presentation parameters. | 🟣 **MERGED** |
| [**trustno1-coder/VIctory-NVIDIA**](https://github.com/trustno1-coder/VIctory-NVIDIA) | **D3D12 Runtime** | [**PR #1930**](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/1930) | Fixed indoor milky haze veil (#1395) in dark scenes by bounding near-slice ambient air inscattering by surface luminance; verified on RTX 5090, 5070 Ti, and 4070 Ti. | 🟣 **MERGED** |
| [**trustno1-coder/VIctory-NVIDIA**](https://github.com/trustno1-coder/VIctory-NVIDIA) | **D3D12 Runtime** | [**PR #1926**](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/1926) | Eliminated tiled light block artifacts (#739) by setting water light compute shaders off by default on 32-lane wave hosts. Benchmarked on RTX 3090. | 🟣 **MERGED** |
| [**kirodotdev/KiroCrew**](https://github.com/kirodotdev/KiroCrew) | **5.1k ⭐** | [**PR #44875**](https://github.com/kirodotdev/KiroCrew/pull/44875) | Resolved flaky PID collision test failures (#44579) across persistent agent memory guards by replacing dynamic PID probes with deterministic gateway isolation. | 🟢 **OPEN / READY** |
| [**kirodotdev/powers**](https://github.com/kirodotdev/powers) | **Agent Powers** | [**PR #231**](https://github.com/kirodotdev/powers/pull/231) | Implemented Google Drive power extension enabling zero-overhead agentic search, document retrieval, and workspace file synchronization without MCP context saturation. | 🟢 **OPEN / PASS** |
| [**trustno1-coder/VIctory-NVIDIA**](https://github.com/trustno1-coder/VIctory-NVIDIA) | **D3D12 Runtime** | [**PR #2894**](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/2894) | Fixed controller freeze under `CONTROLS=gamepad` with `VICTORY_MNK=1` (#2844) by feeding stand-in pad with keyboard keys and preserving mouse stick translation without raw device exposure. | 🟢 **OPEN / REBASED** |
| [**SuperClaude Framework**](https://github.com/SuperClaude-Org/SuperClaude_Framework) | **23.9k ⭐** | [**PR #586**](https://github.com/SuperClaude-Org/SuperClaude_Framework/pull/586) & [**#584** / **#585**](https://github.com/SuperClaude-Org/SuperClaude_Framework/pull/584) | Resolved Opus 4.7 prompt execution regression (#554) by isolating anti-patterns from executable YAML; previous fixes tagged into **v4.3.1**. | 🟢 **OPEN / MERGED** |
| [**yaml/pyyaml**](https://github.com/yaml/pyyaml) | **3.0k ⭐** | [**PR #1021**](https://github.com/yaml/pyyaml/pull/1021) | Resolved Python 3.11+ empty object serialization `TypeError` in `SafeRepresenter` when `__getstate__` returns `None`; authored comprehensive regression tests. | 🟢 **OPEN / PASS** |
| [**claude-skills**](https://github.com/Jeffallan/claude-skills) | **12.5k ⭐** | [**PR #372**](https://github.com/Jeffallan/claude-skills/pull/372) | Implemented `playwright-recording-processor` skill (#175) for converting messy raw codegen recordings into hardened production tests; all 4 CI suites green. | 🟢 **OPEN / GREEN** |

</div>

<details>
<summary><b>📂 View More Upstream Contributions (Verified Merged &amp; Active PRs)</b></summary>
<br/>

<div align="center">

| Project | Stars / Domain | PR / Issue | Impact Summary | Status |
| :--- | :---: | :--- | :--- | :---: |
| [**betterlib/hono-feed**](https://github.com/betterlib/hono-feed) | **RSS / Atom / JSON** | [**PR #240**](https://github.com/betterlib/hono-feed/pull/240), [**#241**](https://github.com/betterlib/hono-feed/pull/241), [**#242**](https://github.com/betterlib/hono-feed/pull/242), [**#243**](https://github.com/betterlib/hono-feed/pull/243) | Implemented Podcasting 2.0 `podcast:txt`, `podcast:transcript` (`language`/`rel`), `podcast:soundbite`, and fixed PR labeler checkbox matching with unit tests. | 🟣 **MERGED** |
| [**s3ntin3l8/runway-ai-usage-tracker**](https://github.com/s3ntin3l8/runway-ai-usage-tracker) | **AI Telemetry** | [**PR #1740**](https://github.com/s3ntin3l8/runway-ai-usage-tracker/pull/1740), [**#1741**](https://github.com/s3ntin3l8/runway-ai-usage-tracker/pull/1741), [**#1742**](https://github.com/s3ntin3l8/runway-ai-usage-tracker/pull/1742), [**#1743**](https://github.com/s3ntin3l8/runway-ai-usage-tracker/pull/1743) | Hardened constant-time admin key/signature comparison, rate-limited failed `X-Admin-Key` attempts, escaped chart tooltip names, and reset pagination on filter changes. | 🟣 **MERGED** |
| [**Bash-Entertainment/bash-fighter**](https://github.com/Bash-Entertainment/bash-fighter) | **Multiplayer Game** | [**PR #302**](https://github.com/Bash-Entertainment/bash-fighter/pull/302), [**#320**](https://github.com/Bash-Entertainment/bash-fighter/pull/320) | Evicted expired entries from server rate-limiter map and hardened content validation against off-platform spawns and unknown move IDs. | 🟣 **MERGED** |
| [**aniketatgithub/oncall-skills**](https://github.com/aniketatgithub/oncall-skills) | **SRE / Kubernetes** | [**PR #216**](https://github.com/aniketatgithub/oncall-skills/pull/216) | Added `node-name-pinning` change-safety risk rule and regression tests. | 🟣 **MERGED** |
| [**esploro-group/autoxgb**](https://github.com/esploro-group/autoxgb) | **AutoML / Quant** | [**PR #220**](https://github.com/esploro-group/autoxgb/pull/220), [**#499**](https://github.com/esploro-group/autoxgb/pull/499) | Rejected non-finite `TemporalMetrics` values and empty/crossed prediction interval bounds. | 🟣 **MERGED** |
| [**SuperFlag Framework**](https://github.com/SuperClaude-Org/SuperFlag_Framework) | **AI Tooling** | [**PR #2**](https://github.com/SuperClaude-Org/SuperFlag_Framework/pull/2) | Standardized POSIX Claude hook command invocation to use `python3`. | 🟣 **MERGED** |
| [**garrytan/gbrain**](https://github.com/garrytan/gbrain) | **33.6k ⭐** | [**PR #10653**](https://github.com/garrytan/gbrain/pull/10653) | Resolved spurious `unscoped_multi_user_token` warning on single-user brains (#10306) by propagating `serves` in `skillpack scaffold`. Accepted for mainline rebuild. | 🔵 **ACCEPTED** |
| [**garrytan/gbrain**](https://github.com/garrytan/gbrain) | **33.6k ⭐** | [**PR #10533**](https://github.com/garrytan/gbrain/pull/10533) | Resolved bootstrap managed canonical worktree push refusal (#10508) across agent contracts. | 🔵 **ACCEPTED** |
| [**claude-skills**](https://github.com/Jeffallan/claude-skills) | **12.5k ⭐** | [**PR #371**](https://github.com/Jeffallan/claude-skills/pull/371) | Upgraded and documented baseline metadata for 4 frontend skills to official linting standards. | 🟣 **MERGED** |
| [**claude-skills**](https://github.com/Jeffallan/claude-skills) | **12.5k ⭐** | [**PR #360**](https://github.com/Jeffallan/claude-skills/pull/360) | Standardized multi-product documentation baselines across Go, JavaScript, PHP, and Swift agent skills. | 🟣 **MERGED** |
| [**claude-skills**](https://github.com/Jeffallan/claude-skills) | **12.5k ⭐** | [**PR #355**](https://github.com/Jeffallan/claude-skills/pull/355) | Upgraded Python agent metadata to `skill-linter 0.5.0` standards with official upstream documentation pins. | 🟣 **MERGED** |
| [**discord/discord-api-docs**](https://github.com/discord/discord-api-docs) | **API Docs** | [**PR #8751**](https://github.com/discord/discord-api-docs/pull/8751) | Resolved broken internal links and anchor references across developer documentation. | 🟢 **OPEN** |
| [**Deeksha-coder-web/Saarathi**](https://github.com/Deeksha-coder-web/Saarathi) | **Android** | [**PR #2**](https://github.com/Deeksha-coder-web/Saarathi/pull/2) | Resolved Google Play Protect sideloading blocks (#1) via release signing configs, ProGuard R8 shrinking, and Gradle 8.7. | 🟢 **OPEN** |
| [**reclaimchennai/chennai-monsoon-map**](https://github.com/reclaimchennai/chennai-monsoon-map) | **Civic Data** | [**PR #4**](https://github.com/reclaimchennai/chennai-monsoon-map/pull/4) | Corrected 16 tractor pump pipeline entries against ground-truth OCR telemetry screenshots (#1). | 🟢 **OPEN** |
| [**pypa/build**](https://github.com/pypa/build) | **Python Packaging** | [**PR #1312**](https://github.com/pypa/build/pull/1312) | Exposed `build_backend` property on `ProjectBuilder` for external tool introspection. | ⚪ **REVIEWED** |

</div>

</details>

---

## 🐍 Real-Time Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dheerajc8073/dheerajc8073/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dheerajc8073/dheerajc8073/output/github-contribution-grid-snake.svg">
    <img src="https://raw.githubusercontent.com/dheerajc8073/dheerajc8073/output/github-contribution-grid-snake.svg" alt="Contribution Snake Activity" width="100%">
  </picture>
</div>

---

## 📊 Analytics & Verified Activity

<div align="center">

  <a href="https://github.com/dheerajc8073">
    <img src="https://github-readme-stats.vercel.app/api?username=dheerajc8073&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=38BDF8&icon_color=38BDF8&text_color=94A3B8" alt="GitHub Stats" width="49%"/>
    <img src="https://streak-stats.demolab.com/?user=dheerajc8073&theme=tokyonight&hide_border=true&background=0b1120&ring=38BDF8&fire=F59E0B&currStreakLabel=38BDF8" alt="GitHub Streak" width="49%"/>
  </a>

</div>

---

## 🛠️ Tech Stack & Systems Toolkit

<div align="center">

| Domain | Core Technologies & Frameworks |
| :--- | :--- |
| **Languages & Systems** | `Rust` `C++` `C` `Python` `TypeScript` `JavaScript` `Kotlin` `Bash` |
| **GPU & Graphics** | `DirectX 12 (D3D12)` `HLSL Compute Shaders` `NVIDIA DLSS & Streamline` |
| **AI, Agents & Vision** | `gbrain Hub` `Claude Code Ecosystem` `Model Context Protocol (MCP)` `PyTorch` `YOLOv8` |
| **Backend & APIs** | `FastAPI` `Node.js` `React` `Pytest` `Ruff Linter` |
| **DevOps & Infrastructure** | `Docker` `GitHub Actions CI/CD` `Vercel` `Linux (Arch / Ubuntu)` |

</div>

---

## 📌 Featured Original Projects

<div align="center">

| Project | Description | Tech Stack | Repository |
| :--- | :--- | :---: | :---: |
| [**llmgate**](https://github.com/dheerajc8073/llmgate) | Drop-in OpenAI-compatible AI firewall proxy, 40-probe red-teaming arena, hallucination/groundedness CI gate, and live React dashboard. | `Python` `FastAPI` `React` `TypeScript` | [**Explore Repo →**](https://github.com/dheerajc8073/llmgate) |
| [**NAMMA BUS LIVE**](https://github.com/dheerajc8073/nammabuslive) | Independent Bengaluru public transit map with live BMTC telemetry deltas, 3D WebGL buses, and multimodal journey exploration. | `JavaScript` `MapLibre` `Three.js` | [**Explore Repo →**](https://github.com/dheerajc8073/nammabuslive) |
| [**AgroConnect**](https://github.com/dheerajc8073/agroconnect) | Smart farming platform with live AGMARKNET mandi prices, 7-day crop forecasts, P2P marketplace, and multilingual voice/chat assistant. | `React` `TypeScript` `Express` `Gemini` | [**Explore Repo →**](https://github.com/dheerajc8073/agroconnect) |
| [**Snake Detection System**](https://github.com/dheerajc8073/snake-detections-) | Real-time AI wildlife safety & snake classification via webcam, image, and video feeds with SQLite history and alerts. | `YOLOv8` `FastAPI` `SQLite` `JavaScript` | [**Explore Repo →**](https://github.com/dheerajc8073/snake-detections-) |
| [**Snake Detection Backend**](https://github.com/dheerajc8073/snake-backend) | Standalone FastAPI YOLOv8 inference service for bounded image and sampled video snake detection. | `FastAPI` `YOLOv8` `Pillow` `OpenCV` | [**Explore Repo →**](https://github.com/dheerajc8073/snake-backend) |
| [**PhishGuard Security Engine**](https://github.com/dheerajc8073/phishguard-backend) | Automated phishing URL risk-scoring API combining XGBoost heuristics, Google Safe Browsing, and TLS/SSRF-safe SSL checks. | `Python` `Flask` `XGBoost` `REST API` | [**Explore Repo →**](https://github.com/dheerajc8073/phishguard-backend) |
| [**Flying Roadster**](https://github.com/dheerajc8073/roadster-game) | Three.js 3D night-ramp stunt browser game with energy rings, flips, thruster fuel management, and multi-mode scoring physics. | `JavaScript` `Three.js` `WebGL` | [**Explore Repo →**](https://github.com/dheerajc8073/roadster-game) |

</div>

---

## 🤝 Let's Connect & Collaborate

<p align="center">
  <a href="https://github.com/dheerajc8073">
    <img src="https://img.shields.io/badge/GitHub-dheerajc8073-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
  &nbsp;&nbsp;
  <a href="https://linkedin.com/in/dheerajc8073">
    <img src="https://img.shields.io/badge/LinkedIn-Dheeraj_C-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;&nbsp;
  <a href="mailto:dheerajc8073@gmail.com">
    <img src="https://img.shields.io/badge/Email-dheerajc8073%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  <sub>⚡ Designed with pure SVG keyframes, zero runtime dependencies, and automated GitHub Actions.</sub>
</p>
