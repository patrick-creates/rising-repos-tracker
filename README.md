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

> Auto-updated daily — last refreshed 2026-12-26

| Metric | Value |
|---|---|
| Repos tracked | **257** (65 stalled 💤) |
| Total stars | **13,482,645** |
| Total forks | **1,924,321** |
| Fastest growing | **orca** (+2484.8/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 214,377 | +2484.8 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 78,986 | +1549.3 |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 44,019 | +1278.6 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 112,804 | +1076.9 |
| 5 | [morluto/rea](https://github.com/morluto/rea) | 511,222 | +1062.1 |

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
| [morluto/rea](https://github.com/morluto/rea) | 511,222 | 121,482 | +1062.1 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,828 | 83,303 | +51.8 |
| [obra/superpowers](https://github.com/obra/superpowers) | 343,904 | 30,454 | +558.0 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 329,277 | 47,993 | +606.2 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 276,335 | 63,438 | +334.8 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 219,890 | 13,034 | +690.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 214,377 | 13,964 | +2484.8 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 204,522 | 15,732 | +198.5 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,733 | 45,751 | +17.8 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,565 | 22,956 | +100.0 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 172,297 | 17,915 | +592.7 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 165,083 | 15,962 | +379.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 164,172 | 10,635 | +225.8 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,731 | 25,988 | +59.6 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,126 | 23,478 | +83.4 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,011 | 14,069 | +184.8 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,196 | 25,392 | +39.2 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 135,841 | 15,234 | +569.5 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 133,727 | 9,092 | +395.5 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 131,060 | 8,013 | +458.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,817 | 7,546 | +193.5 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,012 | 68,112 | +57.0 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 124,493 | 20,791 | +240.6 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,187 | 10,974 | +142.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 123,876 | 11,287 | +297.5 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 114,235 | 7,845 | +461.8 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 114,124 | 10,858 | +784.1 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,588 | 12,698 | +131.9 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 112,804 | 18,558 | +1076.9 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,481 | 14,215 | +173.7 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 102,025 | 2,997 | +470.1 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,625 | 26,841 | +66.6 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 96,572 | 15,459 | +203.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,409 | 12,986 | +67.0 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,220 | 14,740 | +166.9 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,212 | 5,931 | +110.3 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 91,148 | 12,481 | +253.1 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,043 | 11,353 | +100.9 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90,737 | 16,382 | +191.7 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,980 | 58,103 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 87,729 | 7,800 | +406.8 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,933 | 16,502 | +25.1 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,285 | 10,014 | +94.0 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,274 | 8,002 | +166.1 |
| [blader/humanizer](https://github.com/blader/humanizer) | 84,554 | 6,744 | +356.0 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,272 | 15,236 | +129.3 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,614 | 6,569 | +56.6 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,266 | 10,563 | +63.4 |
| [usestrix/strix](https://github.com/usestrix/strix) | 82,244 | 9,659 | +151.0 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,057 | 13,009 | +37.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,020 | 8,840 | +20.9 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 78,986 | 3,287 | +1549.3 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,774 | 60,413 | +134.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,745 | 13,236 | +40.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,856 | 5,317 | +68.9 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,137 | 24,203 | +118.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 76,007 | 7,343 | +219.0 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,347 | 12,231 | +88.7 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,648 | 5,857 | +17.1 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 68,550 | 10,277 | +192.4 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,259 | 13,404 | +4.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,156 | 14,437 | +73.3 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,777 | 13,191 | +24.1 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,762 | 4,596 | +176.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,766 | 8,107 | +80.8 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,266 | 7,375 | +75.2 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,859 | 4,693 | +106.7 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,786 | 5,378 | +107.8 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 61,495 | 4,756 | +164.2 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,325 | 9,382 | +59.8 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,148 | 7,716 | +14.2 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,784 | 5,136 | +64.6 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,956 | 4,155 | +202.4 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,525 | 4,545 | +117.3 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,471 | 6,459 | +30.8 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,621 | 25,062 | +0.6 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,130 | 7,890 | +158.3 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,534 | 11,295 | +23.0 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,241 | 13,271 | +54.9 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 53,234 | 19,146 | +1023.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 52,459 | 5,011 | +350.8 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,014 | 8,854 | +21.9 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,641 | 5,452 | +78.5 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,609 | 5,208 | +11.4 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,384 | 4,193 | +39.5 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 49,966 | 11,408 | +222.9 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,842 | 3,884 | +42.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,611 | 10,025 | +35.1 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,518 | 10,504 | +14.2 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,351 | 2,783 | +52.5 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,177 | 10,525 | +50.3 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,328 | 1,859 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,822 | 8,164 | +45.4 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44,588 | 2,933 | +335.9 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,506 | 5,910 | +117.5 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,125 | 4,667 | +40.3 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,113 | 3,775 | +41.7 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 44,019 | 7,309 | +1278.6 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 43,822 | 6,881 | +161.8 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,343 | 4,247 | +16.1 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,865 | 4,450 | +10.6 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,448 | 5,646 | +28.5 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,013 | 5,060 | +69.1 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,979 | 2,775 | +88.0 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,549 | 6,068 | +57.8 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,437 | 3,684 | +11.9 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,312 | 3,613 | +3.2 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 40,997 | 3,541 | +433.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,948 | 4,406 | +61.9 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,056 | 5,763 | +59.2 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,922 | 6,221 | +0.9 |
| [google/langextract](https://github.com/google/langextract) | 39,786 | 2,816 | +13.9 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,263 | 3,526 | +19.2 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 38,981 | 3,009 | +833.0 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,758 | 3,388 | +17.7 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,200 | 4,721 | +46.5 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,627 | 6,876 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,936 | 4,841 | +146.2 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,856 | 2,643 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,139 | 2,652 | +72.5 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,033 | 3,680 | +17.1 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,882 | 9,132 | +11.0 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,648 | 3,103 | +103.9 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,337 | 2,363 | +24.7 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,917 | 5,123 | +9.4 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,820 | 3,298 | +83.8 |
| [decolua/9router](https://github.com/decolua/9router) | 33,689 | 6,566 | +27.3 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,565 | 4,033 | +66.1 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 33,445 | 4,418 | +399.6 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,299 | 3,047 | +11.5 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,935 | 2,066 | +13.9 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,259 | 4,591 | +21.4 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,690 | 3,140 | +16.0 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,463 | 4,631 | +83.4 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,243 | 3,449 | +81.1 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,125 | 2,794 | +17.5 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,713 | 2,829 | +98.6 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,814 | 2,636 | +1.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,602 | 2,225 | +92.7 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,447 | 1,361 | +4.7 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,329 | 2,788 | +11.6 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,081 | 3,092 | +8.4 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,804 | 2,374 | +18.6 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,676 | 2,667 | — |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,319 | 2,116 | +159.6 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,003 | 1,351 | +213.9 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,743 | 3,812 | +119.1 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,576 | 3,179 | +47.3 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,893 | 3,370 | +37.1 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,848 | 4,079 | +5.6 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,338 | 2,542 | +78.5 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,773 | 1,133 | +3.7 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,886 | 2,558 | +9.3 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,695 | 2,546 | +70.9 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,120 | 2,813 | +68.4 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,913 | 2,368 | +18.7 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,754 | 840 | +10.1 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,955 | 3,638 | +20.6 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,764 | 2,098 | +74.1 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,500 | 1,703 | +1.1 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,183 | 2,914 | +7.5 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,868 | 3,144 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,342 | 1,687 | +46.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,078 | 2,623 | +35.5 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,975 | 2,119 | +100.4 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,739 | 2,001 | +7.2 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,024 | 1,227 | +4.1 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,909 | 2,900 | +9.0 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,796 | 8,501 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,584 | 1,943 | +11.0 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,267 | 1,758 | +8.6 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,217 | 1,586 | +15.2 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,096 | 682 | — |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,038 | 4,847 | +47.3 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,629 | 1,889 | +22.8 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,458 | 2,215 | +91.9 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,422 | 1,547 | +249.2 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,292 | 2,274 | +0.2 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,970 | 2,628 | +21.0 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,719 | 1,611 | +33.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,675 | 1,905 | +7.9 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,562 | 2,529 | +9.9 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,477 | 1,752 | +1.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,180 | 1,779 | +1.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,164 | 1,892 | +43.8 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,912 | 3,420 | +99.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,281 | 1,248 | +11.5 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,277 | 1,803 | +6.2 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,961 | 2,126 | +99.2 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,927 | 8,596 | +11.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,555 | 1,616 | +6.1 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,946 | 3,251 | +0.4 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,899 | 1,244 | +16.8 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,738 | 1,253 | +246.4 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,689 | 1,115 | +1.4 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,680 | 2,994 | +22.5 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,210 | 1,020 | +6.6 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,047 | 1,976 | +50.8 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,842 | 636 | +4.8 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,799 | 1,487 | +0.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,999 | 2,377 | +76.2 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,708 | 1,152 | +6.3 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,191 | 949 | +9.0 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,149 | 1,502 | +10.8 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,883 | 1,071 | +12.8 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,835 | 3,188 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,594 | 1,627 | +30.2 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,482 | 1,046 | +16.7 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,381 | 1,885 | +19.7 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,303 | 1,355 | +23.0 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,253 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,248 | 5,627 | +2.2 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 11,240 | 2,900 | +56.7 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,239 | 847 | +16.3 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,082 | 1,800 | +0.4 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,786 | 1,830 | +12.2 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,467 | 832 | +2.4 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,426 | 754 | +16.6 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,418 | 905 | +2.6 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,418 | 1,331 | +115.2 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,379 | 7,599 | +1.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,324 | 1,121 | +5.6 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,090 | 370 | +5.9 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,751 | 723 | +0.3 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,714 | 712 | +52.7 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 9,684 | 800 | +158.0 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,357 | 1,153 | +15.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,283 | 360 | +45.2 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,958 | 919 | +0.9 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,727 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,715 | 776 | +6.0 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,698 | 823 | +59.3 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,643 | 572 | +6.1 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 654 | +0.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,380 | 897 | +4.0 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,134 | 197 | +0.2 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,070 | 697 | +23.1 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,062 | 1,214 | +97.0 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,128 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,316 | 575 | +3.3 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,202 | 2,454 | +4.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,107 | 596 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,015 | 606 | +104.8 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,950 | 395 | +2.5 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,924 | 475 | +1.5 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,680 | 256 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,677 | 651 | +0.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,534 | 1,016 | +3.4 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,490 | 316 | +5.5 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,414 | 504 | +7.1 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,266 | 608 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,541 | 458 | +24.2 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,293 | 1,040 | +5.0 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,287 | 494 | +10.6 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,172 | 475 | +2.0 |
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
