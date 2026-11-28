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

> Auto-updated daily — last refreshed 2026-11-28

| Metric | Value |
|---|---|
| Repos tracked | **234** (48 stalled 💤) |
| Total stars | **12,388,622** |
| Total forks | **1,783,832** |
| Fastest growing | **rea** ⚠️ (+2550.5/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 481,772 | +2550.5 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 82,649 | +1698.1 |
| 3 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 89,726 | +1319.5 |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | 143,304 | +1122.0 |
| 5 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 119,623 | +866.4 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 481,772 | 116,963 | +2550.5 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,371 | 83,009 | +67.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 328,757 | 29,226 | +695.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 312,189 | 45,869 | +666.9 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 266,681 | 60,549 | +277.9 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 200,518 | 11,409 | +695.4 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 198,823 | 15,108 | +200.3 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,210 | 45,823 | +13.3 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 178,751 | 22,771 | +124.5 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,042 | 25,573 | +71.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 159,725 | 23,177 | +86.6 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 157,769 | 10,313 | +260.2 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 155,415 | 16,391 | +436.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 154,452 | 14,861 | +541.0 |
| [github/spec-kit](https://github.com/github/spec-kit) | 152,549 | 13,696 | +291.5 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,100 | 25,188 | +47.4 |
| [stablyai/orca](https://github.com/stablyai/orca) | 143,304 | 9,171 | +1122.0 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,474 | 67,171 | +69.5 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 123,447 | 7,223 | +250.6 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 122,518 | 8,260 | +582.8 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 120,324 | 10,470 | +537.9 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 119,623 | 13,360 | +866.4 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 118,337 | 7,083 | +703.6 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 117,736 | 19,603 | +309.5 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 115,529 | 10,398 | +319.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 109,962 | 12,399 | +172.7 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 105,385 | 13,678 | +131.1 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 101,157 | 6,930 | +330.2 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 97,750 | 25,412 | +63.8 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,492 | 12,673 | +77.2 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 91,833 | 8,564 | +556.6 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,276 | 14,192 | +51.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 90,868 | 14,180 | +282.3 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 89,726 | 2,546 | +1319.5 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,980 | 58,405 | +2.3 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,139 | 11,009 | +96.7 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,090 | 5,671 | +105.0 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,227 | 16,369 | +88.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 85,320 | 15,606 | +226.4 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 83,986 | 11,455 | +370.6 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 82,649 | 14,554 | +1698.1 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,582 | 9,726 | +84.2 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,046 | 6,368 | +94.6 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,014 | 12,920 | +50.8 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 80,961 | 14,521 | +183.1 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 80,497 | 9,944 | +75.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,420 | 8,795 | +25.9 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,411 | 7,506 | +55.6 |
| [usestrix/strix](https://github.com/usestrix/strix) | 78,100 | 8,947 | +181.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,549 | 13,090 | +22.8 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 76,642 | 6,829 | +360.3 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 75,939 | 5,207 | +87.3 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 75,117 | 58,924 | +262.4 |
| [blader/humanizer](https://github.com/blader/humanizer) | 74,530 | 5,860 | +412.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 73,806 | 23,568 | +215.5 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 73,248 | 11,936 | +95.3 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,165 | 5,840 | +23.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,474 | 6,889 | +39.2 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,124 | 13,422 | +5.7 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,099 | 13,077 | +51.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,065 | 13,641 | +59.0 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 63,118 | 9,223 | +196.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,434 | 7,760 | +82.3 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,747 | 7,668 | +32.4 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,159 | 7,074 | +122.2 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 59,680 | 4,852 | +175.9 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 59,645 | 9,155 | +93.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 58,972 | 5,029 | +72.1 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 58,921 | 4,486 | +148.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 58,768 | 5,137 | +118.5 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 57,016 | 4,714 | +269.9 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,602 | 6,366 | +28.2 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,600 | 25,101 | +2.2 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 54,498 | 3,876 | +137.6 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,874 | 11,242 | +76.6 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 53,370 | 4,300 | +229.5 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 52,676 | 12,898 | +57.4 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,478 | 7,318 | +59.1 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,410 | 8,782 | +26.5 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,289 | 5,197 | +15.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,273 | 4,098 | +50.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 48,522 | 5,093 | +110.7 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,117 | 10,452 | +15.1 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,712 | 1,828 | +342.0 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,677 | 3,697 | +100.6 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,609 | 9,823 | +38.6 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 46,875 | 2,782 | +61.3 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 46,731 | 10,183 | +44.2 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,530 | 7,877 | +48.1 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 43,571 | 5,556 | +217.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,001 | 4,558 | +34.3 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 42,971 | 3,586 | +61.9 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 42,910 | 4,229 | +16.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 42,757 | 3,934 | +587.4 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,561 | 4,371 | +12.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,646 | 5,454 | +36.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 41,263 | 5,415 | +113.2 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,220 | 3,578 | +2.7 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,109 | 3,662 | +24.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,070 | 4,662 | +101.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 39,931 | 5,939 | +68.8 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,896 | 6,231 | +2.3 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,455 | 2,562 | +33.0 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,389 | 2,764 | +6.6 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,197 | 4,184 | +91.1 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,140 | 6,366 | +68.3 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,745 | 3,471 | +24.2 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,411 | 5,404 | +84.8 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,277 | 3,321 | +48.6 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,485 | 6,890 | +7.1 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 36,880 | 4,508 | +55.7 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,073 | 2,629 | +2.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,566 | 9,122 | +12.0 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,561 | 3,618 | +22.6 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,557 | 2,384 | +59.2 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 33,764 | 1,637 | +774.1 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,643 | 5,055 | +19.3 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,642 | 2,305 | +29.8 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,051 | 2,528 | +47.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 32,981 | 3,989 | +309.9 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 32,968 | 2,995 | +16.7 |
| [decolua/9router](https://github.com/decolua/9router) | 32,940 | 6,456 | +43.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,549 | 2,022 | +18.9 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 31,755 | 2,892 | +120.1 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 31,745 | 3,751 | +178.4 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,647 | 4,484 | +30.7 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,354 | 3,067 | +20.5 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,242 | 3,065 | +38.4 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,654 | 2,731 | +22.0 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,773 | 2,656 | +5.9 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) | 29,323 | 1,349 | +10.9 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,154 | 4,133 | +119.8 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,037 | 3,236 | +118.6 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,002 | 2,718 | +13.6 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,845 | 3,070 | +11.5 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,699 | 2,658 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,268 | 2,338 | +12.4 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,012 | 2,518 | +159.2 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,190 | 2,044 | +373.5 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,693 | 4,063 | +6.4 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,242 | 3,033 | +131.4 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 25,854 | 3,226 | +22.1 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,673 | 1,125 | +3.3 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 24,511 | 3,303 | +210.3 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,057 | 2,229 | +30.5 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,486 | 834 | +21.7 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,411 | 2,271 | +17.7 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,646 | 2,375 | +30.4 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 22,466 | 1,375 | +166.8 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,462 | 1,705 | +1.2 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,373 | 3,577 | +23.1 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 22,266 | 2,914 | +416.2 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,125 | 2,596 | +27.7 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,957 | 2,900 | +5.6 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,831 | 3,143 | +1.9 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 20,668 | 1,884 | +39.2 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,531 | 1,980 | +9.6 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,507 | 709 | +118.7 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,349 | 2,568 | +23.8 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,044 | 1,605 | +59.0 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) | 19,969 | 8,643 | +43.6 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,905 | 1,212 | +4.3 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,659 | 2,871 | +13.5 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,279 | 1,911 | +19.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,010 | 1,732 | +5.7 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,777 | 1,552 | +10.6 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,286 | 2,288 | +1.8 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 17,998 | 1,747 | +33.8 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,629 | 4,018 | +14.9 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,458 | 1,801 | +11.8 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,434 | 1,757 | +0.6 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,366 | 2,555 | +24.0 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,278 | 2,545 | +11.4 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,137 | 1,773 | +3.7 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 16,890 | 1,523 | +39.4 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 16,276 | 2,184 | +139.2 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,100 | 1,802 | +6.6 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 15,984 | 1,244 | +23.2 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 15,953 | 1,795 | +85.7 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,598 | 8,614 | +12.5 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,381 | 1,571 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,936 | 3,262 | +0.9 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,648 | 1,107 | +2.5 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,452 | 1,154 | +106.7 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,049 | 2,862 | +25.8 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) | 14,018 | 985 | +10.6 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 13,971 | 2,876 | +26.7 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,797 | 1,476 | +2.1 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,702 | 614 | +8.3 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,064 | 1,813 | +59.7 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,616 | 1,817 | +44.1 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,528 | 1,135 | +11.9 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 11,937 | 913 | +11.0 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) | 11,924 | 3,242 | +49.7 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,832 | 1,476 | +7.7 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,536 | 1,032 | +21.6 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,330 | 718 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,188 | 5,632 | +1.8 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,152 | 1,005 | +13.3 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,070 | 1,808 | +1.1 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 10,878 | 1,810 | +36.8 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 10,869 | 2,010 | +120.3 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,780 | 791 | +33.7 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 10,751 | 1,382 | +67.8 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,401 | 833 | +3.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,348 | 7,635 | +0.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,341 | 904 | +2.6 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,157 | 1,113 | +4.0 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 9,950 | 727 | +16.4 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,925 | 341 | +7.1 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,741 | 725 | +0.8 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 8,960 | 1,098 | +29.8 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,935 | 912 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,753 | 850 | +1.5 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,551 | 747 | +15.8 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,484 | 543 | +23.6 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,462 | 649 | +1.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,270 | 885 | +4.0 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,191 | 586 | +37.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,129 | 199 | +0.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,583 | 1,136 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,394 | 641 | +15.2 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,224 | 569 | +3.8 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,168 | 598 | +2.5 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,083 | 655 | +138.2 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,884 | 463 | +4.0 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,880 | 380 | +2.6 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,626 | 254 | +2.9 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,351 | 283 | +9.4 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,261 | 610 | +0.8 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,068 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 4,890 | 385 | +38.6 |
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
