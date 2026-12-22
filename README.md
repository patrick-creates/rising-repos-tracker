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

> Auto-updated daily — last refreshed 2026-12-22

| Metric | Value |
|---|---|
| Repos tracked | **257** (58 stalled 💤) |
| Total stars | **13,369,427** |
| Total forks | **1,910,863** |
| Fastest growing | **orca** (+2380.3/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 203,939 | +2380.3 |
| 2 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 39,472 | +1846.0 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 69,752 | +1325.3 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 108,311 | +1254.0 |
| 5 | [morluto/rea](https://github.com/morluto/rea) | 507,386 | +1129.8 |

### 🆕 Recently added

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — added 2026-12-21 — The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) — added 2026-12-21 — A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server
- [superdesigndev/treg](https://github.com/superdesigndev/treg) — added 2026-12-21 — OpenRouter for agent tools. Join community here: https://discord.gg/6mQYYfFMAn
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
    tests_yml["Tests<br/><i>manual</i>"]:::workflow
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
| `tests.yml` | Manual | Tests |

> All workflows commit results directly back to the repo. Schedules are best-effort — GitHub Actions cron can drift by a few minutes.
<!-- AUTOGEN-WORKFLOWS-END -->

<!-- AUTOGEN-REPOS-START -->
## 📋 All tracked repos

| Repo | Stars | Forks | Stars/day (30d) |
|---|---:|---:|---:|
| [morluto/rea](https://github.com/morluto/rea) | 507,386 | 120,997 | +1129.8 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,613 | 83,252 | +52.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 342,119 | 30,318 | +609.4 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 326,595 | 47,678 | +597.7 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275,370 | 62,993 | +335.2 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 218,066 | 12,873 | +713.6 |
| [stablyai/orca](https://github.com/stablyai/orca) | 203,939 | 13,237 | +2380.3 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 203,571 | 15,647 | +192.9 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,670 | 45,766 | +17.9 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,540 | 22,893 | +76.6 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 166,736 | 17,472 | +468.3 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 163,791 | 15,843 | +399.5 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,532 | 25,938 | +62.0 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 163,166 | 10,585 | +228.1 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,724 | 23,456 | +82.2 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,538 | 14,039 | +184.9 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,086 | 25,383 | +36.9 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 133,891 | 15,025 | +587.5 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 132,274 | 9,009 | +411.6 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 129,515 | 7,928 | +491.3 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,180 | 7,520 | +203.2 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,824 | 67,997 | +61.0 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,803 | 10,908 | +161.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 123,670 | 20,649 | +261.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 122,871 | 11,168 | +299.1 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 113,205 | 7,790 | +483.3 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,095 | 12,663 | +139.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 111,856 | 10,504 | +793.7 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 109,306 | 14,119 | +150.9 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 108,311 | 18,001 | +1254.0 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 100,814 | 2,948 | +572.1 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,338 | 26,631 | +66.6 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,106 | 12,937 | +69.2 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,997 | 14,696 | +164.7 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 95,589 | 15,288 | +202.5 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,731 | 5,911 | +108.7 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,628 | 11,307 | +100.6 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 90,352 | 12,373 | +269.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90,008 | 16,307 | +196.1 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,981 | 58,164 | — |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,844 | 16,481 | +28.7 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 86,647 | 7,716 | +475.0 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,926 | 7,960 | +165.5 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,926 | 9,984 | +89.2 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,869 | 15,162 | +135.4 |
| [blader/humanizer](https://github.com/blader/humanizer) | 83,429 | 6,658 | +375.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,451 | 6,558 | +69.2 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,065 | 10,489 | +67.4 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,918 | 13,006 | +39.9 |
| [usestrix/strix](https://github.com/usestrix/strix) | 81,644 | 9,582 | +155.3 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,976 | 8,849 | +22.9 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,632 | 13,224 | +44.1 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,507 | 60,324 | +160.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,604 | 5,319 | +71.9 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,806 | 24,167 | +127.1 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,027 | 12,213 | +88.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 75,005 | 7,260 | +190.1 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,619 | 5,860 | +18.8 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 69,752 | 2,631 | +1325.3 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 67,738 | 10,163 | +192.2 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,247 | 13,410 | +4.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,508 | 14,296 | +60.5 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,647 | 13,176 | +24.0 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,066 | 4,575 | +176.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,434 | 8,073 | +77.2 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,941 | 7,327 | +95.9 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,466 | 4,664 | +113.4 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,344 | 5,341 | +108.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,126 | 9,364 | +63.6 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,077 | 7,700 | +14.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,524 | 5,113 | +65.1 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,824 | 4,637 | +151.8 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,591 | 4,133 | +205.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,364 | 6,442 | +31.3 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,181 | 4,522 | +130.1 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,624 | 25,067 | +1.3 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,314 | 11,266 | +19.2 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 54,003 | 7,752 | +128.8 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,991 | 13,229 | +55.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 51,273 | 4,872 | +377.8 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,933 | 8,841 | +22.2 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,562 | 5,197 | +11.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,406 | 5,398 | +81.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,263 | 4,180 | +41.4 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 49,571 | 11,171 | +234.0 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 49,334 | 17,771 | +1032.6 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,693 | 3,855 | +45.3 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,467 | 9,991 | +35.4 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,458 | 10,484 | +13.9 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,116 | 2,784 | +53.1 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,935 | 10,460 | +49.1 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,449 | 1,851 | +21.5 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,638 | 8,146 | +46.0 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,021 | 4,652 | +41.2 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,004 | 5,848 | +114.0 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,960 | 3,751 | +45.6 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 43,833 | 2,887 | +314.9 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,281 | 4,252 | +15.9 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,838 | 4,441 | +12.0 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,347 | 5,623 | +30.3 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 42,121 | 6,734 | +114.8 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,820 | 2,758 | +86.3 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,763 | 4,997 | +71.0 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,406 | 3,681 | +13.4 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,405 | 6,072 | +59.7 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,306 | 3,604 | +3.6 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,708 | 4,385 | +66.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 40,293 | 3,508 | +479.8 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,919 | 6,229 | +1.6 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,830 | 5,724 | +61.4 |
| [google/langextract](https://github.com/google/langextract) | 39,764 | 2,805 | +13.9 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 39,472 | 6,624 | +1846.0 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,174 | 3,515 | +19.5 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,660 | 3,381 | +18.6 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,976 | 4,671 | +47.9 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,603 | 6,877 | +4.7 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,550 | 4,788 | +167.7 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,898 | 2,647 | — |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 35,732 | 2,742 | +916.0 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,972 | 3,677 | +18.1 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,939 | 2,635 | +73.3 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,863 | 9,133 | +12.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,289 | 3,083 | +105.5 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,211 | 2,356 | +23.1 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,879 | 5,111 | +10.4 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,716 | 3,278 | +83.1 |
| [decolua/9router](https://github.com/decolua/9router) | 33,617 | 6,554 | +29.5 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,385 | 4,002 | +78.0 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,259 | 3,034 | +12.0 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,863 | 2,058 | +14.1 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,151 | 4,583 | +21.2 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 31,900 | 4,264 | +404.0 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,614 | 3,114 | +17.3 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,149 | 4,588 | +85.7 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,057 | 2,783 | +17.5 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,025 | 3,434 | +97.5 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,304 | 2,788 | +102.0 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,805 | 2,638 | +2.4 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,428 | 1,361 | +4.7 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,422 | 2,210 | +111.7 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,275 | 2,776 | +13.6 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,073 | 3,098 | +9.7 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,719 | 2,372 | +17.7 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,680 | 2,663 | — |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,026 | 1,357 | +289.2 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,894 | 2,076 | +169.3 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,456 | 3,163 | +53.9 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,295 | 3,761 | +135.8 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,828 | 4,084 | +6.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,667 | 3,339 | +33.0 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,124 | 2,511 | +76.4 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,739 | 1,130 | +3.2 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,852 | 2,557 | +9.5 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,443 | 2,522 | +66.2 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,872 | 2,349 | +20.1 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,719 | 838 | +22.0 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 23,617 | 2,770 | +54.3 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,898 | 3,636 | +21.6 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,501 | 1,705 | +1.5 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,368 | 2,064 | +69.8 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,150 | 2,916 | +7.1 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,867 | 3,146 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,191 | 1,674 | +53.7 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,044 | 2,624 | +35.9 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 21,040 | 707 | +11.3 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,716 | 1,997 | +7.4 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,629 | 2,073 | +104.1 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,024 | 1,228 | +4.9 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,881 | 2,903 | +9.2 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,817 | 8,526 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,563 | 1,939 | +12.4 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,175 | 1,578 | +15.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,128 | 1,747 | +4.5 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,829 | 4,721 | +41.0 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,566 | 1,873 | +25.4 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,452 | 2,215 | +141.6 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,299 | 2,273 | +0.8 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,976 | 1,514 | +274.3 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,845 | 2,609 | +19.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,650 | 1,880 | +8.8 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,637 | 1,600 | +39.0 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,536 | 2,534 | +10.8 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,477 | 1,752 | +1.6 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,183 | 1,779 | +2.3 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,040 | 1,879 | +46.7 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,333 | 3,349 | +83.9 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,275 | 1,250 | +14.0 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,254 | 1,805 | +6.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,902 | 8,608 | +12.9 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,667 | 2,076 | +96.8 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,541 | 1,612 | +6.1 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,938 | 3,252 | +0.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,842 | 1,221 | +19.2 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,682 | 1,114 | +1.6 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,609 | 2,979 | +23.4 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,153 | 1,190 | +296.5 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,131 | 1,008 | +5.5 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,829 | 631 | +5.7 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,814 | 1,484 | +0.5 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,798 | 1,954 | +48.8 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,742 | 2,320 | +81.5 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,683 | 1,153 | +6.8 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,161 | 940 | +9.3 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,065 | 1,492 | +8.4 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,862 | 1,064 | +14.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,849 | 3,196 | — |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,479 | 1,041 | +16.8 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,389 | 1,581 | +33.5 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,333 | 1,876 | +20.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,256 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,242 | 5,621 | +2.5 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,222 | 1,331 | +34.0 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,185 | 840 | +17.9 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,080 | 1,800 | +0.5 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,865 | 2,803 | +38.1 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,746 | 1,829 | +12.6 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,462 | 833 | +3.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,415 | 755 | +19.6 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,402 | 907 | +2.6 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,379 | 7,606 | +1.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,259 | 1,119 | +3.8 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,079 | 1,290 | +130.4 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,069 | 366 | +6.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,750 | 724 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,605 | 700 | +55.2 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,323 | 1,148 | +15.7 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,206 | 353 | +49.9 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 9,020 | 753 | +154.0 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,954 | 921 | +1.0 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,730 | 849 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,696 | 772 | +8.2 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,635 | 568 | +7.9 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,610 | 813 | +76.5 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 653 | +0.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,368 | 896 | +4.1 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,138 | 199 | +0.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,904 | 1,184 | +107.5 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 7,844 | 679 | +17.6 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,127 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,303 | 576 | +3.7 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,185 | 2,451 | +4.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,104 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,943 | 389 | +3.1 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,917 | 475 | +1.4 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,811 | 578 | +114.6 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,678 | 255 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,676 | 652 | +0.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,521 | 996 | +3.4 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,478 | 310 | +6.0 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,400 | 503 | +7.8 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,063 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,481 | 448 | +27.0 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,415 | 495 | +22.0 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,281 | 1,037 | +5.4 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,165 | 473 | +2.1 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 84 | 4 | — |
<!-- AUTOGEN-REPOS-END -->

---

## What it does

- Collects daily snapshots of stars, forks, watchers and open issues for every tracked repo
- Discovers new trending repos automatically every Monday using the GitHub Search API
- Shows each repo's GitHub description and topics in the dashboard, refreshed with every daily snapshot
- Writes a weekly report every Monday to [`reports/`](./reports/README.md): top 10 by stars gained, top 10 by growth rate, newly tracked repos; unusual jumps (over 50% in a week or 25% in a day) are marked ⚠️
- Fails the run when no repo could be collected (bad token, no network), and checks the live dashboard layout at 1440, 1024, 768 and 390 px after each collect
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
