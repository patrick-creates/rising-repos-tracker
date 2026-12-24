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

> Auto-updated daily — last refreshed 2026-12-24

| Metric | Value |
|---|---|
| Repos tracked | **257** (64 stalled 💤) |
| Total stars | **13,428,476** |
| Total forks | **1,917,647** |
| Fastest growing | **orca** (+2470.4/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 209,749 | +2470.4 |
| 2 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 42,270 | +1548.0 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 74,313 | +1435.5 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 110,372 | +1117.4 |
| 5 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 509,462 | +1093.5 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 509,462 | 121,253 | +1093.5 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,704 | 83,275 | +51.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 343,123 | 30,375 | +580.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 327,673 | 47,791 | +589.1 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275,867 | 63,233 | +334.8 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 219,108 | 12,969 | +707.0 |
| [stablyai/orca](https://github.com/stablyai/orca) | 209,749 | 13,615 | +2470.4 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 204,163 | 15,690 | +198.3 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,704 | 45,753 | +18.1 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,781 | 22,911 | +80.1 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 169,186 | 17,647 | +517.8 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 164,550 | 15,902 | +390.2 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 163,723 | 10,608 | +228.0 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,644 | 25,962 | +60.4 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,927 | 23,461 | +83.4 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,756 | 14,050 | +183.5 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,139 | 25,381 | +40.1 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 134,977 | 15,131 | +578.5 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 133,112 | 9,053 | +404.2 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 130,405 | 7,976 | +477.5 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,546 | 7,526 | +198.6 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,905 | 68,048 | +59.5 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 124,070 | 20,722 | +248.4 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,006 | 10,944 | +151.2 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 123,347 | 11,215 | +296.6 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 113,824 | 7,818 | +480.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,364 | 12,679 | +136.1 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 113,216 | 10,672 | +794.9 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 110,372 | 18,265 | +1117.4 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,317 | 14,204 | +175.9 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 101,476 | 2,976 | +522.0 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,513 | 26,753 | +67.7 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,263 | 12,961 | +67.9 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,130 | 14,721 | +166.4 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 96,037 | 15,367 | +200.1 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,013 | 5,917 | +110.9 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,879 | 11,328 | +101.1 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 90,793 | 12,420 | +259.9 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90,412 | 16,346 | +195.0 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,983 | 58,135 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 87,248 | 7,759 | +443.8 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,892 | 16,488 | +26.6 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,100 | 9,993 | +91.6 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,094 | 7,980 | +164.8 |
| [blader/humanizer](https://github.com/blader/humanizer) | 84,070 | 6,703 | +367.8 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,046 | 15,193 | +134.4 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,539 | 6,556 | +60.1 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,165 | 10,523 | +64.5 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,987 | 13,004 | +38.2 |
| [usestrix/strix](https://github.com/usestrix/strix) | 81,987 | 9,612 | +153.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,994 | 8,840 | +21.9 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,682 | 60,381 | +147.0 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,680 | 13,227 | +40.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,732 | 5,311 | +70.4 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,010 | 24,191 | +126.0 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 75,581 | 7,313 | +206.9 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,180 | 12,208 | +87.2 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 74,313 | 3,026 | +1435.5 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,631 | 5,859 | +17.7 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 68,224 | 10,225 | +194.7 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,243 | 13,400 | +4.7 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,671 | 14,362 | +61.8 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,703 | 13,173 | +23.7 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,465 | 4,575 | +176.8 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,610 | 8,087 | +78.8 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,070 | 7,348 | +75.3 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,691 | 4,676 | +109.8 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,611 | 5,363 | +109.0 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,235 | 9,376 | +61.4 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,131 | 7,705 | +15.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,659 | 5,116 | +64.6 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 60,637 | 4,691 | +155.3 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,789 | 4,147 | +205.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,419 | 6,447 | +31.2 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,320 | 4,532 | +123.8 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,622 | 25,063 | +0.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 54,826 | 7,837 | +152.7 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,502 | 11,293 | +23.6 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,145 | 13,262 | +55.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 51,862 | 4,948 | +363.7 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 51,270 | 18,485 | +1027.2 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,970 | 8,849 | +22.4 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,590 | 5,204 | +11.7 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,531 | 5,420 | +81.1 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,341 | 4,180 | +40.8 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 49,791 | 11,306 | +227.9 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,776 | 3,873 | +44.6 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,560 | 10,014 | +35.6 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,488 | 10,499 | +14.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,246 | 2,782 | +52.9 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,072 | 10,494 | +50.4 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,357 | 1,857 | +8.4 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,732 | 8,152 | +45.7 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,277 | 5,875 | +115.8 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44,256 | 2,915 | +327.0 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,081 | 4,657 | +40.6 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,052 | 3,757 | +45.4 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,309 | 4,251 | +15.7 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 43,294 | 6,814 | +150.8 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,854 | 4,448 | +11.1 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,399 | 5,634 | +29.4 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 42,270 | 7,061 | +1548.0 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,903 | 2,767 | +87.4 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,903 | 5,030 | +70.4 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,470 | 6,066 | +58.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,417 | 3,685 | +12.2 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,314 | 3,610 | +3.9 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,832 | 4,394 | +63.3 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 40,687 | 3,526 | +456.3 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,980 | 5,747 | +61.5 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,918 | 6,223 | +1.0 |
| [google/langextract](https://github.com/google/langextract) | 39,777 | 2,808 | +14.0 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,215 | 3,521 | +19.4 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,710 | 3,382 | +17.9 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,091 | 4,702 | +47.1 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,614 | 6,879 | +4.6 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 37,232 | 2,859 | +805.3 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,747 | 4,815 | +154.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,868 | 2,645 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,057 | 2,648 | +73.8 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,005 | 3,678 | +17.6 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,878 | 9,132 | +12.3 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,502 | 3,087 | +106.0 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,302 | 2,358 | +24.9 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,901 | 5,118 | +10.0 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,773 | 3,288 | +83.9 |
| [decolua/9router](https://github.com/decolua/9router) | 33,644 | 6,560 | +27.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,431 | 4,018 | +69.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,284 | 3,036 | +11.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,911 | 2,063 | +15.1 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 32,786 | 4,354 | +407.1 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,221 | 4,593 | +22.2 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,645 | 3,120 | +16.8 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,345 | 4,611 | +85.2 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,110 | 3,439 | +92.7 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,091 | 2,789 | +17.6 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,508 | 2,805 | +100.0 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,813 | 2,637 | +2.2 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,509 | 2,220 | +101.3 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,439 | 1,358 | +4.8 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,305 | 2,781 | +12.0 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,079 | 3,093 | +9.2 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,773 | 2,373 | +18.5 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,675 | 2,663 | — |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,149 | 2,103 | +165.8 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,993 | 1,354 | +222.8 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,570 | 3,789 | +124.4 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,507 | 3,171 | +49.9 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,833 | 4,080 | +5.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,830 | 3,363 | +37.1 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,214 | 2,532 | +77.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,770 | 1,132 | +3.7 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,871 | 2,557 | +9.5 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,616 | 2,540 | +70.0 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 23,989 | 2,795 | +65.8 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,887 | 2,358 | +19.0 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,744 | 839 | +10.8 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,931 | 3,635 | +21.1 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,590 | 2,076 | +73.0 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,501 | 1,704 | +1.3 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,170 | 2,916 | +7.4 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,865 | 3,145 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,281 | 1,683 | +50.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,057 | 2,620 | +35.7 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,815 | 2,089 | +102.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,731 | 1,998 | +7.4 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,024 | 1,227 | +4.7 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,899 | 2,899 | +9.1 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,805 | 8,515 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,573 | 1,942 | +11.6 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,203 | 1,582 | +15.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,138 | 1,749 | +4.8 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,024 | 678 | — |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,936 | 4,784 | +44.6 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,603 | 1,879 | +24.2 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,455 | 2,213 | +112.8 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,295 | 2,273 | +0.6 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,235 | 1,533 | +262.2 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,878 | 2,615 | +18.9 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,681 | 1,606 | +37.9 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,660 | 1,895 | +8.1 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,549 | 2,528 | +10.2 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,480 | 1,753 | +1.7 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,179 | 1,779 | +1.9 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,099 | 1,889 | +45.3 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,637 | 3,383 | +92.5 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,274 | 1,248 | +12.9 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,267 | 1,804 | +6.3 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,920 | 8,600 | +12.6 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,835 | 2,100 | +98.8 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,548 | 1,615 | +6.1 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,939 | 3,252 | +0.3 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,866 | 1,233 | +18.0 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,688 | 1,113 | +1.7 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,645 | 2,985 | +22.7 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,485 | 1,220 | +270.4 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,163 | 1,014 | +5.7 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,940 | 1,964 | +49.7 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,835 | 635 | +5.0 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,803 | 1,487 | +0.3 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,866 | 2,349 | +78.3 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,698 | 1,150 | +6.6 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,178 | 942 | +9.2 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,132 | 1,500 | +10.7 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,875 | 1,068 | +13.6 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,841 | 3,191 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,497 | 1,607 | +31.8 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,480 | 1,043 | +16.7 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,356 | 1,880 | +19.7 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,273 | 1,346 | +28.3 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,252 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,248 | 5,623 | +2.7 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,217 | 845 | +17.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,083 | 1,801 | +0.5 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,993 | 2,843 | +43.3 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,768 | 1,829 | +12.5 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,467 | 833 | +3.0 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,418 | 756 | +17.1 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,411 | 906 | +2.6 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,376 | 7,601 | +1.0 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,270 | 1,120 | +3.9 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,189 | 1,300 | +115.3 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,084 | 369 | +6.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,750 | 723 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,681 | 708 | +53.7 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 9,338 | 770 | +155.0 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,333 | 1,150 | +15.6 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,255 | 357 | +47.8 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,957 | 919 | +1.1 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,727 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,708 | 775 | +6.5 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,664 | 819 | +68.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,627 | 569 | +6.6 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 653 | +0.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,375 | 897 | +4.1 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,137 | 197 | +0.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,984 | 1,200 | +101.8 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 7,981 | 688 | +20.9 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,585 | 1,128 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,312 | 576 | +3.6 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,194 | 2,453 | +4.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,105 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,940 | 389 | +2.8 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,922 | 474 | +1.5 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,879 | 592 | +107.9 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,680 | 255 | +1.9 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 651 | +0.1 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,532 | 1,006 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,484 | 313 | +5.7 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,410 | 505 | +7.5 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,263 | 608 | +0.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,063 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,519 | 456 | +26.0 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,284 | 1,036 | +5.0 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,181 | 494 | +5.6 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,171 | 474 | +2.2 |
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
