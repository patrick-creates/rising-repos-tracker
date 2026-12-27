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

> Auto-updated daily — last refreshed 2026-12-27

| Metric | Value |
|---|---|
| Repos tracked | **257** (64 stalled 💤) |
| Total stars | **13,510,969** |
| Total forks | **1,927,935** |
| Fastest growing | **orca** (+2471.6/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 216,120 | +2471.6 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 80,997 | +1594.2 |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 44,963 | +1222.8 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 113,725 | +1063.8 |
| 5 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 512,193 | +1050.2 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 512,193 | 121,590 | +1050.2 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,905 | 83,311 | +52.4 |
| [obra/superpowers](https://github.com/obra/superpowers) | 344,296 | 30,512 | +541.9 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 330,043 | 48,089 | +613.9 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 276,560 | 63,539 | +333.2 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 220,280 | 13,084 | +683.1 |
| [stablyai/orca](https://github.com/stablyai/orca) | 216,120 | 14,111 | +2471.6 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 204,735 | 15,760 | +200.6 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,759 | 45,753 | +18.4 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,651 | 22,960 | +99.3 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 173,528 | 17,997 | +619.1 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 165,423 | 16,004 | +376.5 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 164,360 | 10,648 | +224.3 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,798 | 25,999 | +59.3 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,225 | 23,488 | +84.9 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,171 | 14,081 | +170.6 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,240 | 25,398 | +38.6 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 136,313 | 15,294 | +570.0 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 134,051 | 9,115 | +394.6 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 131,474 | 8,050 | +453.5 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,981 | 7,549 | +191.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,072 | 68,157 | +54.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 125,745 | 11,403 | +349.5 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 124,674 | 20,811 | +238.4 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,279 | 10,998 | +138.2 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 114,706 | 10,968 | +780.5 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 114,517 | 7,882 | +456.2 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 113,725 | 18,678 | +1063.8 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,685 | 12,705 | +130.2 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,541 | 14,225 | +173.4 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 102,320 | 3,007 | +446.0 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,681 | 26,887 | +66.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 96,847 | 15,525 | +205.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,467 | 12,996 | +67.2 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,266 | 14,742 | +167.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 91,325 | 12,515 | +250.7 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,308 | 5,940 | +109.5 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,119 | 11,357 | +100.8 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90,928 | 16,415 | +192.1 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,973 | 58,090 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 87,975 | 7,813 | +393.3 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,958 | 16,513 | +25.2 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,400 | 8,020 | +168.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,387 | 10,031 | +94.8 |
| [blader/humanizer](https://github.com/blader/humanizer) | 84,833 | 6,771 | +353.5 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,363 | 15,261 | +118.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,653 | 6,576 | +55.6 |
| [usestrix/strix](https://github.com/usestrix/strix) | 82,530 | 9,730 | +153.3 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,311 | 10,585 | +62.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,077 | 13,016 | +36.2 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,025 | 8,841 | +20.4 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 80,997 | 3,375 | +1594.2 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,852 | 60,436 | +129.0 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,769 | 13,245 | +41.1 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,902 | 5,319 | +67.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,197 | 24,218 | +116.8 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 76,287 | 7,362 | +227.7 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,408 | 12,232 | +87.3 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,650 | 5,856 | +16.4 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 68,749 | 10,300 | +192.5 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,270 | 13,406 | +5.1 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,213 | 14,454 | +73.0 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,831 | 4,604 | +174.9 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,801 | 13,192 | +23.8 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,844 | 8,112 | +81.9 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,339 | 7,384 | +74.6 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,089 | 4,811 | +175.3 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,935 | 4,698 | +104.2 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,873 | 5,390 | +106.8 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,371 | 9,390 | +59.2 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,158 | 7,721 | +14.1 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,860 | 5,141 | +64.7 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,043 | 4,164 | +193.6 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,588 | 4,549 | +112.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,501 | 6,467 | +30.5 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,628 | 25,064 | +0.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,304 | 7,928 | +162.1 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,551 | 11,297 | +22.8 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 54,386 | 19,486 | +1028.5 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,269 | 13,274 | +54.1 |
| [yetone/magpie](https://github.com/yetone/magpie) | 52,691 | 5,037 | +341.9 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,029 | 8,855 | +21.1 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,717 | 5,472 | +76.1 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,620 | 5,211 | +11.2 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,404 | 4,194 | +38.6 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,060 | 11,432 | +221.2 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,881 | 3,896 | +41.6 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,646 | 10,029 | +35.5 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,532 | 10,508 | +14.0 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,403 | 2,783 | +52.4 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,207 | 10,530 | +49.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,319 | 1,861 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,855 | 8,177 | +45.0 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 44,963 | 7,417 | +1222.8 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44,766 | 2,947 | +340.7 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,668 | 5,941 | +117.1 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,153 | 4,675 | +39.1 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,142 | 3,789 | +40.5 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 44,124 | 6,925 | +169.0 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,346 | 4,245 | +15.4 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,874 | 4,451 | +10.7 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,471 | 5,656 | +28.3 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,062 | 5,074 | +67.8 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,015 | 2,780 | +86.2 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,567 | 6,067 | +57.1 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,446 | 3,688 | +11.6 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,312 | 3,619 | +3.2 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,146 | 3,551 | +422.6 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,071 | 4,422 | +64.1 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,088 | 5,778 | +57.6 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 39,950 | 3,084 | +855.7 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,924 | 6,220 | +0.9 |
| [google/langextract](https://github.com/google/langextract) | 39,798 | 2,814 | +14.1 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,294 | 3,529 | +19.2 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,770 | 3,387 | +17.1 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,242 | 4,732 | +46.4 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,628 | 6,878 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,032 | 4,856 | +141.3 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,843 | 2,644 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,175 | 2,651 | +72.1 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,042 | 3,678 | +16.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,884 | 9,132 | +10.9 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,678 | 3,108 | +99.8 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,352 | 2,364 | +24.1 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,924 | 5,125 | +9.5 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,852 | 3,303 | +84.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 33,739 | 4,460 | +396.1 |
| [decolua/9router](https://github.com/decolua/9router) | 33,713 | 6,566 | +26.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,634 | 4,042 | +66.0 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,302 | 3,049 | +11.4 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,943 | 2,068 | +13.3 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,267 | 4,595 | +20.8 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,696 | 3,140 | +15.7 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,527 | 4,633 | +82.3 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,305 | 3,452 | +78.5 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,143 | 2,801 | +17.4 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,804 | 2,838 | +97.0 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,819 | 2,636 | +1.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,634 | 2,227 | +86.2 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,446 | 1,365 | +4.3 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,336 | 2,791 | +11.5 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,086 | 3,092 | +8.2 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,821 | 2,378 | +18.7 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,675 | 2,669 | — |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,413 | 2,124 | +157.2 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,024 | 1,352 | +207.0 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,842 | 3,830 | +114.7 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,602 | 3,187 | +46.5 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,945 | 3,380 | +37.9 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,852 | 4,078 | +5.4 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,390 | 2,550 | +78.6 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,775 | 1,134 | +3.5 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,895 | 2,561 | +9.3 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,797 | 2,548 | +72.5 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,161 | 2,821 | +69.1 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,931 | 2,372 | +18.5 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,756 | 840 | +9.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,964 | 3,641 | +20.2 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,818 | 2,108 | +73.2 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,499 | 1,705 | +1.1 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,194 | 2,914 | +7.9 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,870 | 3,144 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,380 | 1,688 | +45.9 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 21,133 | 2,136 | +103.3 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,092 | 2,624 | +33.5 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,744 | 2,002 | +7.2 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,027 | 1,228 | +4.2 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,919 | 2,904 | +8.9 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,787 | 8,492 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,592 | 1,944 | +10.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,342 | 1,772 | +11.1 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,221 | 1,590 | +15.0 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,141 | 683 | — |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,098 | 4,893 | +49.1 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,641 | 1,898 | +22.1 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,513 | 1,556 | +243.4 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,459 | 2,216 | +81.4 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,289 | 2,273 | +0.0 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,014 | 2,638 | +22.0 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,732 | 1,614 | +30.4 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,683 | 1,909 | +7.8 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,566 | 2,529 | +9.8 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,480 | 1,751 | +1.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,193 | 1,893 | +43.0 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,178 | 1,779 | +1.4 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,984 | 3,433 | +101.0 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,286 | 1,248 | +10.7 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,280 | 1,802 | +6.0 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,019 | 2,132 | +99.6 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,933 | 8,596 | +11.5 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,561 | 1,619 | +6.2 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,944 | 3,247 | +0.3 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,905 | 1,252 | +15.8 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,841 | 1,273 | +235.4 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,697 | 2,988 | +22.6 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,689 | 1,116 | +1.4 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,213 | 1,020 | +6.6 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,059 | 1,973 | +49.2 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,846 | 638 | +4.8 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,801 | 1,488 | +0.2 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,074 | 2,388 | +76.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,714 | 1,153 | +6.3 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,196 | 953 | +8.8 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,149 | 1,505 | +10.6 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,888 | 1,073 | +12.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,831 | 3,184 | — |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 11,680 | 3,004 | +86.2 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,641 | 1,644 | +30.3 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,482 | 1,049 | +11.3 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,399 | 1,886 | +19.2 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,319 | 1,359 | +21.8 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,256 | 716 | — |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,252 | 849 | +16.0 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,248 | 5,626 | +2.1 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,082 | 1,801 | +0.4 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,798 | 1,832 | +12.2 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 10,581 | 1,134 | +14.1 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,506 | 1,349 | +113.1 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,487 | 758 | +18.1 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,469 | 832 | +2.3 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,424 | 905 | +2.8 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,379 | 7,594 | +1.1 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,091 | 369 | +5.7 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 9,854 | 812 | +158.9 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,750 | 723 | +0.3 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,729 | 713 | +52.4 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,362 | 1,153 | +14.5 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,298 | 360 | +44.1 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,961 | 919 | +0.9 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,728 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,721 | 777 | +5.9 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,711 | 823 | +56.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,642 | 573 | +5.6 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 653 | +0.0 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,381 | 899 | +3.9 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 197 | +0.3 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,102 | 700 | +23.8 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,084 | 1,218 | +94.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,128 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,317 | 575 | +3.2 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,201 | 2,456 | +4.2 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,108 | 595 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,099 | 620 | +104.1 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,954 | 397 | +2.5 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,925 | 475 | +1.4 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,681 | 257 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,678 | 651 | +0.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,539 | 1,022 | +3.4 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,493 | 317 | +5.1 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,415 | 503 | +6.9 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,267 | 608 | +0.3 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,063 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,547 | 456 | +23.8 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,345 | 494 | +13.0 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,299 | 1,040 | +5.0 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,175 | 476 | +2.0 |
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
