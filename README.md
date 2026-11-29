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

> Auto-updated daily — last refreshed 2026-11-29

| Metric | Value |
|---|---|
| Repos tracked | **234** (48 stalled 💤) |
| Total stars | **12,410,881** |
| Total forks | **1,787,195** |
| Fastest growing | **rea** ⚠️ (+2425.4/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 482,875 | +2425.4 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 83,480 | +1631.4 |
| 3 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 90,413 | +1279.6 |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | 144,585 | +1131.6 |
| 5 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 120,127 | +839.7 |

### 🆕 Recently added

- [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) — added 2026-11-23 — A toolbox of film styles made in code for Claude Code: 99 ready to use, and your own. Each style is a style prompt plus a demo film made entirely in code by Claude Opus 5.5, with no video model. By Lemomo. · 一套用代码做片的风格工具箱：99 种现成风格，也能做出你自己的
- [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) — added 2026-11-23 — See how your app actually fits together. An interactive, plain-English map of your codebase, drawn by Claude or Codex.
- [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) — added 2026-11-23 — Experience-Driven Black-Box Cost Control for Coding Agents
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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 482,875 | 117,174 | +2425.4 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,430 | 83,026 | +66.8 |
| [obra/superpowers](https://github.com/obra/superpowers) | 329,543 | 29,344 | +682.5 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 312,768 | 45,933 | +658.1 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 266,919 | 60,641 | +274.3 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 201,167 | 11,459 | +685.1 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 198,944 | 15,124 | +198.7 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,218 | 45,820 | +13.1 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 178,844 | 22,780 | +122.4 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,106 | 25,585 | +70.7 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 159,792 | 23,187 | +85.0 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 157,944 | 10,316 | +254.8 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 155,791 | 16,427 | +433.1 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 154,828 | 14,898 | +524.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 152,835 | 13,724 | +293.9 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,138 | 25,201 | +47.7 |
| [stablyai/orca](https://github.com/stablyai/orca) | 144,585 | 9,275 | +1131.6 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,527 | 67,222 | +68.9 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 123,629 | 7,234 | +247.0 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 122,863 | 8,290 | +564.1 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 120,560 | 10,489 | +509.0 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 120,127 | 13,403 | +839.7 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 118,798 | 7,116 | +694.6 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 118,088 | 19,660 | +308.7 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 115,799 | 10,428 | +307.5 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 110,138 | 12,429 | +172.1 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 105,476 | 13,690 | +126.8 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 101,358 | 6,942 | +322.3 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 97,815 | 25,444 | +63.7 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,544 | 12,689 | +76.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 92,416 | 8,630 | +555.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,314 | 14,200 | +51.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 91,079 | 14,232 | +278.9 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 90,413 | 2,566 | +1279.6 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,983 | 58,400 | +2.1 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,187 | 11,014 | +93.2 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,176 | 5,672 | +104.4 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,255 | 16,372 | +88.4 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 85,464 | 15,626 | +222.5 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 84,213 | 11,494 | +368.3 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 83,480 | 14,687 | +1631.4 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,643 | 9,734 | +80.6 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,119 | 6,375 | +93.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,115 | 14,561 | +181.9 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,053 | 12,923 | +49.6 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 80,563 | 9,960 | +74.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,482 | 7,514 | +56.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,439 | 8,795 | +25.5 |
| [usestrix/strix](https://github.com/usestrix/strix) | 78,225 | 8,975 | +179.7 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,560 | 13,095 | +23.0 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 77,197 | 6,924 | +374.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 75,972 | 5,211 | +85.0 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 75,296 | 59,025 | +267.1 |
| [blader/humanizer](https://github.com/blader/humanizer) | 74,871 | 5,889 | +410.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 73,906 | 23,587 | +209.0 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 73,577 | 12,053 | +103.9 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,180 | 5,841 | +22.8 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,501 | 6,889 | +39.2 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,132 | 13,421 | +5.9 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,113 | 13,088 | +48.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,113 | 13,661 | +58.2 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 63,302 | 9,245 | +196.0 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,491 | 7,773 | +81.8 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,755 | 7,669 | +21.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,217 | 7,079 | +119.0 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 59,782 | 4,848 | +176.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 59,690 | 9,159 | +90.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,037 | 5,033 | +71.3 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 58,995 | 4,490 | +145.6 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 58,913 | 5,141 | +118.9 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 57,166 | 4,729 | +270.1 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,653 | 6,375 | +28.7 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,601 | 25,101 | +2.1 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 54,863 | 3,902 | +148.0 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,870 | 11,243 | +75.3 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 53,473 | 4,314 | +223.3 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 52,709 | 12,908 | +55.6 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,541 | 7,329 | +58.2 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,432 | 8,779 | +25.3 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,306 | 5,197 | +16.0 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,321 | 4,143 | +49.8 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 48,632 | 5,112 | +108.7 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,130 | 10,454 | +14.6 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,717 | 3,701 | +91.7 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,670 | 1,827 | +311.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,637 | 9,833 | +38.5 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 46,942 | 2,780 | +61.9 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 46,773 | 10,191 | +43.8 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,568 | 7,885 | +47.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 43,859 | 6,017 | +223.1 |
| [yetone/magpie](https://github.com/yetone/magpie) | 43,133 | 3,959 | +573.6 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,044 | 4,568 | +34.9 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,005 | 3,589 | +60.5 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 42,950 | 4,231 | +17.4 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,569 | 4,374 | +12.5 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,667 | 5,460 | +36.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 41,365 | 5,437 | +111.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,222 | 3,578 | +2.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,122 | 3,661 | +23.4 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,129 | 4,676 | +98.9 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,014 | 5,951 | +66.7 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,902 | 6,231 | +2.4 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,485 | 2,561 | +33.5 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,405 | 2,766 | +6.5 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,283 | 6,384 | +69.7 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,274 | 4,192 | +91.0 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,761 | 3,475 | +23.7 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,441 | 5,410 | +80.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,309 | 3,325 | +43.9 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,488 | 6,892 | +6.6 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 36,917 | 4,512 | +54.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,065 | 2,632 | +2.0 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,587 | 2,386 | +56.4 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,585 | 9,124 | +12.4 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,571 | 3,619 | +21.8 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 34,423 | 1,660 | +765.2 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,660 | 2,307 | +28.4 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,645 | 5,055 | +19.1 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 33,198 | 4,007 | +299.5 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,149 | 2,532 | +56.2 |
| [decolua/9router](https://github.com/decolua/9router) | 32,983 | 6,463 | +43.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 32,973 | 2,998 | +15.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,568 | 2,025 | +18.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 31,846 | 3,768 | +170.2 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 31,817 | 2,895 | +119.0 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,665 | 4,484 | +29.5 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,380 | 3,069 | +20.1 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,261 | 3,067 | +34.3 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,670 | 2,735 | +21.6 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,780 | 2,655 | +5.8 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) | 29,330 | 1,351 | +10.2 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,247 | 4,148 | +118.4 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,141 | 3,245 | +117.1 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,003 | 2,718 | +13.1 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,849 | 3,072 | +11.0 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,697 | 2,659 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,282 | 2,341 | +12.7 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,149 | 2,532 | +156.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,324 | 2,047 | +361.6 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,695 | 4,062 | +6.1 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,319 | 3,041 | +127.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 25,874 | 3,232 | +21.5 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,670 | 1,124 | +3.2 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 24,643 | 3,322 | +206.3 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,079 | 2,234 | +29.5 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,502 | 834 | +21.8 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,446 | 2,275 | +18.3 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 22,683 | 1,376 | +168.5 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 22,676 | 2,976 | +415.2 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,671 | 2,380 | +30.4 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,473 | 1,707 | +1.5 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,388 | 3,582 | +22.5 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,150 | 2,602 | +27.8 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,963 | 2,899 | +5.6 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,834 | 3,144 | +1.8 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,724 | 714 | +123.5 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 20,711 | 1,884 | +38.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,541 | 1,980 | +9.3 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,443 | 2,575 | +26.7 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,089 | 1,605 | +58.6 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) | 19,956 | 8,638 | +36.7 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,905 | 1,212 | +4.0 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,669 | 2,870 | +12.8 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,299 | 1,912 | +19.2 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,016 | 1,733 | +5.6 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,787 | 1,553 | +10.5 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,288 | 2,285 | +1.7 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,008 | 1,747 | +29.8 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,700 | 4,062 | +15.7 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,464 | 1,801 | +11.1 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,433 | 1,757 | +0.3 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,380 | 2,555 | +23.8 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,287 | 2,547 | +11.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,135 | 1,772 | +3.5 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 16,929 | 1,530 | +39.5 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 16,571 | 2,250 | +144.9 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,106 | 1,803 | +6.4 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 15,997 | 1,797 | +86.3 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 15,997 | 1,246 | +21.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,623 | 8,615 | +12.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,387 | 1,572 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,934 | 3,262 | +0.8 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,649 | 1,106 | +2.3 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,475 | 1,157 | +107.1 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,075 | 2,871 | +25.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) | 14,025 | 986 | +10.5 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 13,991 | 2,882 | +26.4 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,800 | 1,477 | +2.1 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,712 | 615 | +8.0 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,126 | 1,821 | +59.2 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,638 | 1,821 | +42.8 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,533 | 1,137 | +11.3 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 11,944 | 914 | +10.8 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) | 11,920 | 3,239 | +42.8 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,841 | 1,476 | +7.8 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,545 | 1,033 | +20.3 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,327 | 718 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,192 | 5,631 | +2.0 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,159 | 1,005 | +12.4 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,070 | 1,807 | +1.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 10,950 | 2,030 | +118.3 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 10,938 | 1,811 | +37.6 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 10,797 | 1,388 | +67.0 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,791 | 794 | +32.8 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,410 | 833 | +4.1 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,349 | 7,636 | +0.6 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,342 | 905 | +2.3 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,159 | 1,112 | +3.8 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 9,960 | 730 | +16.2 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,928 | 342 | +6.9 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,742 | 724 | +0.7 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 8,965 | 1,099 | +23.1 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,935 | 912 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,753 | 848 | +1.4 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,559 | 747 | +14.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,493 | 544 | +22.9 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,462 | 650 | +1.0 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,279 | 887 | +4.8 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,233 | 586 | +38.0 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,127 | 199 | +0.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,400 | 641 | +14.4 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,228 | 570 | +3.7 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,170 | 598 | +2.5 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,165 | 667 | +128.8 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,885 | 383 | +2.5 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,884 | 463 | +3.9 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,629 | 254 | +2.8 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,364 | 284 | +10.0 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 610 | +0.9 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,066 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 4,904 | 390 | +34.5 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 86 | 4 | — |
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
