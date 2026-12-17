# 🚀 Rising Repos Tracker

> Automatically tracks daily GitHub stats (stars, forks, issues, velocity) for rising open source repos.

**GitHub shows a repo's star count, not how fast it is growing — this keeps a daily history so you can see which repos are actually taking off.** Runs entirely on GitHub Actions + Pages: no server, no database.

**Quick start:** 1. Fork this repo · 2. Delete my `data/` and `reports/`, put the repos you care about in [`repos.json`](./repos.json) · 3. Enable GitHub Pages and run **Collect Repo Stats** once. Details in [Fork & use it for yourself](#fork--use-it-for-yourself).

⭐ If the dashboard is useful to you, a star helps others find it.

[![Maintained by Telosignal](https://img.shields.io/badge/Maintained%20by-Telosignal-green)](https://www.telosignal.com/)
![Last updated](https://img.shields.io/github/last-commit/patrick-creates/rising-repos-tracker?label=last+updated&color=238636)
![Repos tracked](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/patrick-creates/rising-repos-tracker/main/repos.json&query=%24.length&label=repos+tracked&color=1f6feb)
![Collect](https://img.shields.io/github/actions/workflow/status/patrick-creates/rising-repos-tracker/collect.yml?label=collect&logo=github-actions&logoColor=white)
![Discover](https://img.shields.io/github/actions/workflow/status/patrick-creates/rising-repos-tracker/discover.yml?label=discover&logo=github-actions&logoColor=white)
![Screenshot](https://img.shields.io/github/actions/workflow/status/patrick-creates/rising-repos-tracker/screenshot.yml?label=screenshot&logo=github-actions&logoColor=white)
![License](https://img.shields.io/github/license/patrick-creates/rising-repos-tracker)

**[→ View Live Dashboard](https://patrick-creates.github.io/rising-repos-tracker/)** · **[→ Weekly reports](./reports/README.md)**

Built and maintained by [Telosignal](https://www.telosignal.com/).

![Dashboard preview](./preview.png)

<!-- AUTOGEN-STATS-START -->
## 📊 Current snapshot

> Auto-updated daily — last refreshed 2026-12-17

| Metric | Value |
|---|---|
| Repos tracked | **255** (56 stalled 💤) |
| Total stars | **13,164,934** |
| Total forks | **1,885,633** |
| Fastest growing | **orca** (+2109.5/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 190,736 | +2109.5 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 103,434 | +1325.8 |
| 3 | [morluto/rea](https://github.com/morluto/rea) | 502,368 | +1229.0 |
| 4 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 60,595 | +1163.5 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 44,561 | +1055.5 |

### 🆕 Recently added

- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) — added 2026-12-14 — The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.
- [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) — added 2026-12-14 — Open-source AI Character Reference Workbench (React/TS/Cloudflare Workers) & ComfyUI Custom Node Plugin — Pose, Costume & Portrait 3-in-1 studio with OpenAI GPT Image, Gemini, PixAI & ComfyUI support (中文 / EN / ไทย)
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) — added 2026-12-14 — 94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.
<!-- AUTOGEN-STATS-END -->

<!-- AUTOGEN-DIAGRAM-START -->
## 🔄 How it works

```mermaid
graph LR
    repos[("repos.json")]:::data
    history[("data/[owner]/[repo]/<br/>history.json")]:::data
    readme[("README.md")]:::data
    reports[("reports/<br/>YYYY-Www.md")]:::data
    preview[("preview.png")]:::data
    site[("dashboard.json")]:::data
    dashboard["index.html<br/>(GitHub Pages)"]:::output
    collect_yml["Collect Repo Stats<br/><i>Daily 05:17 UTC</i>"]:::workflow
    discover_yml["Discover Trending Repos<br/><i>Monday 04:43 UTC</i>"]:::workflow
    screenshot_yml["Screenshot Dashboard<br/><i>after collect repo stats</i>"]:::workflow
    repos --> collect_yml
    collect_yml --> history
    collect_yml --> readme
    collect_yml --> site
    collect_yml -->|Mondays| reports
    repos --> discover_yml
    discover_yml -.->|appends| repos
    dashboard --> screenshot_yml
    screenshot_yml --> preview
    site --> dashboard
    preview --> readme
    classDef workflow fill:#1f6feb,stroke:#58a6ff,color:#fff
    classDef data fill:#21262d,stroke:#7d8590,color:#e6edf3
    classDef output fill:#238636,stroke:#3fb950,color:#fff
```
<!-- AUTOGEN-DIAGRAM-END -->

<!-- AUTOGEN-WORKFLOWS-START -->
## ⚙️ Workflows

| File | Schedule | Name |
|---|---|---|
| `collect.yml` | Daily 05:17 UTC | Collect Repo Stats |
| `discover.yml` | Monday 04:43 UTC | Discover Trending Repos |
| `screenshot.yml` | After Collect Repo Stats | Screenshot Dashboard |

> All workflows commit results directly back to the repo. Schedules are best-effort — GitHub Actions cron can drift by a few minutes.
<!-- AUTOGEN-WORKFLOWS-END -->

<!-- AUTOGEN-REPOS-START -->
## 📋 All tracked repos

| Repo | Stars | Forks | Stars/day (30d) |
|---|---:|---:|---:|
| [morluto/rea](https://github.com/morluto/rea) | 502,368 | 120,323 | +1229.0 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,344 | 83,233 | +57.1 |
| [obra/superpowers](https://github.com/obra/superpowers) | 339,447 | 30,228 | +680.6 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 324,123 | 47,403 | +634.6 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 273,741 | 62,472 | +321.3 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 215,065 | 12,597 | +747.5 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 202,416 | 15,519 | +214.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 190,736 | 12,300 | +2109.5 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,565 | 45,778 | +16.4 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,189 | 22,873 | +82.0 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 164,793 | 17,284 | +468.6 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,222 | 25,867 | +62.2 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 162,039 | 10,520 | +229.2 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 161,947 | 15,640 | +419.0 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,320 | 23,382 | +80.0 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,992 | 13,993 | +192.6 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,899 | 25,317 | +37.7 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 130,176 | 8,826 | +424.7 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 129,285 | 14,550 | +560.6 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 127,548 | 7,779 | +522.7 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 127,181 | 7,447 | +207.7 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,565 | 67,867 | +61.3 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,190 | 10,813 | +177.3 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 122,566 | 20,474 | +269.3 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 121,589 | 11,027 | +299.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,551 | 12,633 | +150.0 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 111,690 | 7,639 | +477.6 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 109,372 | 10,185 | +789.6 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,614 | 14,017 | +103.7 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 103,434 | 17,357 | +1325.8 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 99,233 | 2,880 | +698.7 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,014 | 26,362 | +63.8 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,752 | 12,869 | +70.3 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,324 | 14,612 | +149.9 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 94,588 | 15,047 | +210.5 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,151 | 5,856 | +109.2 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,121 | 11,259 | +96.6 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 89,183 | 12,190 | +265.0 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 89,082 | 16,170 | +195.0 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,971 | 58,212 | +0.0 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,730 | 16,436 | +34.5 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 85,239 | 7,708 | +553.2 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,550 | 9,945 | +87.3 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,420 | 7,906 | +158.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,444 | 15,048 | +140.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,206 | 6,519 | +77.4 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,791 | 10,365 | +69.6 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,769 | 12,991 | +41.0 |
| [blader/humanizer](https://github.com/blader/humanizer) | 81,677 | 6,493 | +382.5 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,872 | 8,835 | +24.1 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,816 | 9,456 | +152.7 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,407 | 13,180 | +39.8 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,470 | 60,067 | +148.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,279 | 5,293 | +73.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,366 | 24,081 | +138.5 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,802 | 12,201 | +106.2 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 71,902 | 7,069 | +91.6 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,563 | 5,873 | +19.9 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,226 | 13,409 | +5.0 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,825 | 9,982 | +195.8 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,196 | 14,164 | +59.4 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,531 | 13,163 | +26.6 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,847 | 4,613 | +196.4 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,058 | 8,022 | +75.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,675 | 7,284 | +105.5 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,008 | 4,620 | +124.8 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,974 | 7,693 | +12.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,833 | 9,313 | +67.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,819 | 5,289 | +108.7 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 60,595 | 2,351 | +1163.5 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,194 | 5,096 | +66.0 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,566 | 4,717 | +203.7 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,118 | 4,104 | +203.0 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,193 | 6,413 | +30.9 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,708 | 4,487 | +139.4 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,618 | 25,078 | +1.5 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,111 | 11,242 | +17.1 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,668 | 13,176 | +52.8 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,644 | 7,529 | +59.2 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,827 | 8,831 | +22.6 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,497 | 5,188 | +11.4 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,105 | 4,170 | +44.8 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,069 | 5,334 | +84.4 |
| [yetone/magpie](https://github.com/yetone/magpie) | 49,783 | 4,686 | +392.8 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,518 | 3,830 | +47.1 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,387 | 10,476 | +13.8 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,309 | 9,973 | +36.0 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,782 | 2,784 | +51.9 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,650 | 10,381 | +47.5 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,486 | 1,844 | +43.0 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,457 | 10,030 | +204.1 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,437 | 8,077 | +45.7 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 44,561 | 16,013 | +1055.5 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,870 | 4,639 | +42.1 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,791 | 3,708 | +47.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,485 | 5,751 | +116.2 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,205 | 4,249 | +15.9 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,792 | 4,427 | +13.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,204 | 5,599 | +31.4 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 41,959 | 2,763 | +258.1 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,422 | 2,726 | +79.5 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,383 | 3,684 | +16.5 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,303 | 4,930 | +67.6 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,271 | 3,592 | +3.0 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,232 | 6,070 | +62.8 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,494 | 4,353 | +75.2 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,174 | 6,514 | +58.3 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,914 | 6,227 | +1.8 |
| [google/langextract](https://github.com/google/langextract) | 39,725 | 2,795 | +13.2 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,628 | 5,674 | +65.9 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 39,107 | 3,624 | +551.2 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,104 | 3,509 | +20.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,456 | 3,374 | +19.4 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,657 | 4,627 | +45.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,583 | 6,880 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,087 | 4,682 | +194.7 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,937 | 2,646 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,899 | 3,663 | +18.6 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,818 | 9,140 | +13.8 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,656 | 2,617 | +76.8 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,111 | 2,349 | +24.5 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,810 | 5,091 | +14.2 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,734 | 3,040 | +104.2 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,569 | 3,261 | +80.9 |
| [decolua/9router](https://github.com/decolua/9router) | 33,504 | 6,520 | +31.8 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,191 | 3,024 | +12.3 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,119 | 3,957 | +91.6 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,809 | 2,049 | +14.9 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,066 | 4,563 | +23.7 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,529 | 3,108 | +18.8 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,968 | 2,771 | +18.1 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,815 | 4,506 | +92.7 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,715 | 3,402 | +101.8 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 30,468 | 4,058 | +428.5 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,918 | 2,731 | +111.7 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,798 | 2,639 | +3.1 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,403 | 1,362 | +5.8 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,229 | 2,757 | +14.0 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,181 | 2,193 | +143.3 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,028 | 3,096 | +10.3 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,693 | 2,666 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,637 | 2,365 | +18.0 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,557 | 1,402 | +279.0 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,447 | 2,052 | +192.8 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,252 | 3,147 | +66.9 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,896 | 3,693 | +149.4 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,799 | 4,075 | +6.1 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,267 | 3,289 | +23.1 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,893 | 2,480 | +73.5 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,730 | 1,131 | +3.1 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,805 | 2,546 | +9.6 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,068 | 2,501 | +57.3 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,791 | 2,333 | +19.9 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,668 | 837 | +21.4 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,783 | 3,627 | +21.3 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,663 | 2,680 | +27.5 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,501 | 1,704 | +1.7 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,087 | 2,917 | +5.8 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,856 | 3,147 | +1.3 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,854 | 2,006 | +59.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,995 | 1,662 | +54.2 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,974 | 2,624 | +35.3 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,688 | 1,996 | +7.9 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,621 | 702 | +34.5 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,154 | 2,017 | +108.6 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,008 | 1,223 | +5.0 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,863 | 2,901 | +10.5 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,849 | 8,555 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,518 | 1,937 | +13.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,119 | 1,746 | +5.0 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,111 | 1,568 | +16.1 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,645 | 4,599 | +35.0 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,492 | 1,848 | +27.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,420 | 2,333 | +186.0 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,306 | 2,276 | +1.7 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,766 | 2,598 | +19.6 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,607 | 1,859 | +8.6 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,504 | 1,581 | +38.2 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,491 | 2,530 | +10.7 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,479 | 1,754 | +2.0 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,186 | 1,454 | +308.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,173 | 1,780 | +3.2 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,873 | 1,873 | +50.8 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,228 | 1,804 | +6.8 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,210 | 1,254 | +14.3 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,866 | 8,615 | +13.1 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,522 | 1,605 | +6.5 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,234 | 2,027 | +91.3 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,931 | 3,260 | +0.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,777 | 1,206 | +29.7 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,681 | 1,113 | +1.9 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,542 | 3,068 | +28.6 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,468 | 2,951 | +21.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,108 | 999 | +6.0 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,814 | 1,483 | +0.9 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,807 | 630 | +6.4 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,602 | 1,920 | +48.0 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 12,773 | 1,039 | +330.7 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,663 | 1,148 | +7.7 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,466 | 2,275 | +93.3 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,129 | 939 | +9.4 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,024 | 1,485 | +7.9 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,863 | 3,212 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,821 | 1,056 | +16.9 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,472 | 1,039 | +17.1 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,285 | 1,557 | +34.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,249 | 719 | — |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,230 | 1,860 | +20.9 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,220 | 5,624 | +1.8 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,138 | 832 | +21.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,079 | 1,803 | +0.7 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,696 | 1,823 | +13.4 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,691 | 2,768 | +43.7 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,452 | 832 | +3.4 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,392 | 750 | +20.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,392 | 908 | +2.7 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,374 | 7,610 | +0.9 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,239 | 1,120 | +3.7 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,052 | 362 | +7.1 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,748 | 724 | +0.4 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,727 | 1,244 | +230.3 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,370 | 683 | +56.9 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,295 | 1,144 | +16.4 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,092 | 339 | +57.9 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,958 | 921 | +0.6 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,725 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,666 | 757 | +9.8 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,620 | 570 | +9.9 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,466 | 652 | +0.4 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,424 | 795 | +84.7 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,370 | 702 | +194.0 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,356 | 898 | +4.4 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,657 | 1,136 | +124.5 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,632 | 664 | +12.4 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,133 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,292 | 572 | +4.0 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,112 | 2,446 | +1.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,109 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,935 | 388 | +3.2 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,910 | 478 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 650 | +0.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,661 | 255 | +1.7 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,509 | 970 | +3.7 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,447 | 303 | +6.0 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,369 | 504 | +8.2 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,263 | 611 | +0.2 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,149 | 506 | +109.4 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,418 | 437 | +30.0 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,286 | 501 | +20.1 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,258 | 1,037 | +5.6 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,156 | 475 | +2.2 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 84 | 4 | — |
<!-- AUTOGEN-REPOS-END -->

---

## What it does

- Collects daily snapshots of stars, forks, watchers and open issues for every tracked repo
- Discovers new trending repos automatically every Monday using the GitHub Search API
- Shows each repo's GitHub description and topics in the dashboard, refreshed with every daily snapshot
- Writes a weekly report every Monday to [`reports/`](./reports/README.md): top 10 by stars gained, top 10 by growth rate, newly tracked repos; unusual jumps (over 50% in a week or 25% in a day) are marked ⚠️
- Stores all history as plain JSON — no database, no backend
- Renders a live dashboard via GitHub Pages — updates daily, zero maintenance

Star counts come from the GitHub API as they are. A viral launch, bulk starring or a repo rename can all show up as a jump; check the repo before quoting a number.

## Tracked repos

Data lives in [`data/`](./data) — one folder per repo, one `history.json` per entry.  
The full watch list is in [`repos.json`](./repos.json).

## Fork & use it for yourself

This is my personal tracker — the watch list reflects what I find interesting. If you want to track different repos, the best path is to **fork this repo and run your own**.

### Setup

1. Fork this repo to your account
2. Clear my data and set your own watch list. The fork brings my full history (one folder per repo in `data/`, plus `reports/`), which would mix into your charts:
   ```bash
   git rm -r -q data reports
   ```
   Then replace the contents of [`repos.json`](./repos.json) with the repos you want to track (or leave one entry — `discover.yml` auto-adds more every Monday) and commit.
3. Go to **Settings → Pages** and enable GitHub Pages from the `main` branch
4. Go to **Actions**, enable workflows (GitHub disables them on forks by default) and run **Collect Repo Stats** once manually to seed your first data point
5. Your dashboard will be live at `https://YOUR-USERNAME.github.io/rising-repos-tracker/`

That's it — daily collection, weekly discovery and the Monday report run automatically on schedule. Zero ongoing maintenance.

### Repo descriptions

Clicking a repo in the dashboard shows its GitHub description and topics, taken from the daily snapshot. Until 2026 the tracker also generated AI summaries with GitHub Models; GitHub retired that service on 2026-07-30. The summaries generated before then stay in `data/<owner>/<repo>/summary.json` and are shown below the description, dated; no new ones are generated.

### Customizing what gets discovered

Edit [`scripts/discover.js`](./scripts/discover.js) to change:

- `MIN_STARS` — minimum star threshold for candidates
- `MAX_AGE_DAYS` — how recent a repo must be
- `MAX_NEW_REPOS` — how many to add per discovery run
- The `queries` array — GitHub Search API queries that define what "trending" means to you

### Adding a repo manually

Just edit `repos.json` directly:

```json
{
  "owner": "OWNER",
  "repo": "REPO",
  "added": "YYYY-MM-DD",
  "notes": "why you're tracking this",
  "created_at": "YYYY-MM-DD"
}
```

`created_at` (the repo's creation date) is optional; without it the repo only shows under "all ages" in the dashboard's age filter. The next daily collect run picks it up automatically.

## Stack

- **GitHub Actions** — scheduling and automation
- **GitHub Pages** — dashboard hosting
- **GitHub API** — data source
- **Chart.js** — star growth visualization
- **Mermaid** — architecture diagram (rendered by GitHub)
- Collecting, reports and README use Node built-ins only; the screenshot workflow installs Puppeteer. No build step, no database

## License

MIT
