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

> Auto-updated daily — last refreshed 2026-12-12

| Metric | Value |
|---|---|
| Repos tracked | **251** (53 stalled 💤) |
| Total stars | **12,982,640** |
| Total forks | **1,867,043** |
| Fastest growing | **orca** (+1817.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 177,583 | +1817.7 |
| 2 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 497,362 | +1434.9 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 98,014 | +1374.7 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 38,999 | +1031.8 |
| 5 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 49,312 | +955.3 |

### 🆕 Recently added

- [nexu-io/openmotion](https://github.com/nexu-io/openmotion) — added 2026-12-07 — The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic video studio with 300+ Motion.md guides and support for 22 agents, including Claude Code, Codex, DSH, and WorkBuddy.
- [different-ai/openwork](https://github.com/different-ai/openwork) — added 2026-12-07 — The open-source alternative to Claude Cowork (powered by opencode)
- [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) — added 2026-12-07 — A self-hosted CPA / CLIProxyAPI management panel and AI gateway observability dashboard for requests, usage, cost, quota, failures, and account health.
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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 497,362 | 119,578 | +1434.9 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,068 | 83,180 | +55.5 |
| [obra/superpowers](https://github.com/obra/superpowers) | 336,818 | 30,065 | +674.7 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 321,764 | 47,088 | +668.1 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 271,053 | 62,171 | +272.4 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 210,428 | 12,589 | +696.5 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 201,213 | 15,401 | +205.4 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,473 | 45,794 | +15.6 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,908 | 22,844 | +97.8 |
| [stablyai/orca](https://github.com/stablyai/orca) | 177,583 | 11,455 | +1817.7 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 162,929 | 17,108 | +481.3 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,911 | 25,778 | +62.4 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,907 | 23,323 | +81.5 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 160,740 | 10,460 | +228.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 160,230 | 15,448 | +457.7 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,334 | 13,938 | +195.2 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,709 | 25,285 | +43.6 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 128,650 | 8,728 | +489.6 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 126,425 | 14,220 | +586.6 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,368 | 7,389 | +235.9 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 125,761 | 7,661 | +567.7 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,273 | 67,741 | +62.3 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,695 | 10,731 | +208.9 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 121,312 | 20,266 | +266.7 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 119,840 | 10,859 | +286.3 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,057 | 12,591 | +158.0 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 108,697 | 7,512 | +429.1 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,158 | 13,956 | +101.0 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 99,071 | 9,510 | +528.2 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,730 | 26,107 | +63.8 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 98,014 | 16,633 | +1374.7 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 97,639 | 2,823 | +888.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,430 | 12,822 | +70.4 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 93,700 | 14,843 | +231.3 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 93,434 | 14,879 | +97.1 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,812 | 11,217 | +99.1 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,680 | 5,804 | +111.7 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,977 | 58,261 | +1.0 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,095 | 16,033 | +199.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 87,196 | 11,960 | +243.2 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,621 | 16,416 | +49.2 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,171 | 9,909 | +87.7 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 83,805 | 7,589 | +546.9 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 83,627 | 7,989 | +141.7 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,096 | 14,974 | +151.4 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,970 | 6,486 | +84.3 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,609 | 12,980 | +42.7 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,530 | 10,262 | +73.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,720 | 8,824 | +23.8 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,165 | 9,345 | +168.5 |
| [blader/humanizer](https://github.com/blader/humanizer) | 79,896 | 6,334 | +387.3 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,813 | 13,125 | +25.1 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,229 | 59,946 | +207.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,963 | 5,274 | +75.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,721 | 23,967 | +145.1 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,556 | 12,206 | +110.1 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,497 | 5,871 | +20.9 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,840 | 6,915 | +28.1 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,186 | 13,411 | +4.7 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 65,951 | 9,826 | +201.7 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,001 | 14,020 | +61.3 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,415 | 13,139 | +33.0 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,484 | 5,132 | +277.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,708 | 7,979 | +73.7 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,391 | 7,233 | +118.0 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,922 | 7,680 | +13.0 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,545 | 4,586 | +130.2 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,543 | 9,269 | +72.2 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,366 | 5,258 | +114.6 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,914 | 5,072 | +69.0 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,306 | 4,694 | +311.2 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 58,338 | 4,064 | +216.9 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,114 | 6,418 | +32.8 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,613 | 25,082 | +1.4 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,281 | 4,455 | +158.7 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,067 | 11,247 | +50.0 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,397 | 13,122 | +52.5 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,399 | 7,490 | +60.2 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,720 | 8,820 | +22.7 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,453 | 5,178 | +12.2 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,951 | 4,159 | +46.5 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,703 | 5,274 | +90.3 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 49,312 | 2,107 | +955.3 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,341 | 3,792 | +52.9 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,321 | 10,466 | +14.2 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,136 | 9,933 | +36.8 |
| [yetone/magpie](https://github.com/yetone/magpie) | 48,127 | 4,514 | +428.0 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,537 | 2,785 | +53.6 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,508 | 1,840 | +80.6 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,329 | 10,321 | +43.1 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,898 | 9,641 | +217.6 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,233 | 8,032 | +46.1 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,588 | 3,678 | +50.6 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,505 | 4,602 | +35.6 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,146 | 4,251 | +16.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,029 | 5,672 | +122.7 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,727 | 4,413 | +13.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,072 | 5,562 | +33.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,334 | 3,676 | +18.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,246 | 3,587 | +2.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,054 | 6,052 | +66.4 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,051 | 4,858 | +75.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,258 | 4,315 | +86.8 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,986 | 6,494 | +62.9 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,915 | 6,228 | +1.8 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,827 | 2,609 | +29.5 |
| [google/langextract](https://github.com/google/langextract) | 39,688 | 2,792 | +12.8 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,397 | 5,620 | +70.1 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 38,999 | 14,292 | +1031.8 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,992 | 3,495 | +20.0 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,747 | 3,364 | +36.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 37,823 | 3,537 | +673.8 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 37,788 | 2,756 | +127.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,552 | 6,886 | +4.6 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,474 | 4,595 | +50.2 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,977 | 2,645 | — |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,601 | 4,571 | +237.7 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,825 | 3,655 | +19.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,765 | 9,136 | +14.1 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,371 | 2,598 | +82.1 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,988 | 2,334 | +25.3 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,754 | 5,087 | +13.9 |
| [decolua/9router](https://github.com/decolua/9router) | 33,396 | 6,537 | +36.5 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,240 | 3,304 | +73.5 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,143 | 3,018 | +13.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,138 | 3,928 | +121.3 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,100 | 3,014 | +97.6 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,744 | 2,039 | +15.7 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,968 | 4,542 | +24.2 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,472 | 3,098 | +21.9 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,895 | 2,762 | +19.3 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,446 | 4,430 | +100.1 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,316 | 3,360 | +102.9 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,804 | 2,639 | +4.5 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,557 | 2,691 | +131.9 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,372 | 1,362 | +6.5 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,162 | 2,744 | +12.8 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,984 | 3,089 | +10.6 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 28,902 | 3,842 | +458.8 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,869 | 2,171 | +211.6 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,684 | 2,666 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,525 | 2,354 | +16.8 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,138 | 3,140 | +92.6 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 26,945 | 1,405 | +267.2 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 26,930 | 2,007 | +230.1 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,761 | 4,071 | +6.0 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,429 | 3,617 | +178.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,181 | 3,276 | +24.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,709 | 1,128 | +2.6 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,573 | 2,584 | +67.1 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,755 | 2,534 | +9.2 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,712 | 2,321 | +19.4 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,653 | 2,525 | +48.4 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,615 | 832 | +20.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,662 | 3,611 | +20.8 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,530 | 2,663 | +27.2 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,497 | 1,707 | +2.0 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,067 | 2,916 | +6.0 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,847 | 3,146 | +1.0 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,420 | 1,966 | +49.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,914 | 2,613 | +35.7 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,785 | 1,650 | +56.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,644 | 1,989 | +8.0 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,427 | 712 | +67.6 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,988 | 1,223 | +5.1 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,881 | 8,573 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,818 | 2,900 | +10.9 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,725 | 1,977 | +131.4 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,464 | 1,936 | +14.0 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,095 | 1,743 | +4.9 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,021 | 1,833 | +15.6 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,492 | 4,497 | +31.1 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,392 | 1,817 | +29.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,366 | 2,341 | +184.9 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,304 | 2,279 | +1.7 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,684 | 2,582 | +19.7 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,577 | 1,837 | +9.2 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,474 | 1,755 | +2.3 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,436 | 2,541 | +11.2 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,384 | 1,574 | +38.0 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,171 | 1,780 | +3.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,629 | 1,854 | +53.9 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 16,336 | 1,391 | +366.2 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,210 | 1,804 | +7.3 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,153 | 1,256 | +15.0 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,818 | 8,616 | +13.4 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,491 | 1,600 | +6.3 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,928 | 3,261 | +0.3 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,694 | 1,182 | +85.8 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,669 | 1,112 | +1.7 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 14,606 | 1,958 | +79.5 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,414 | 3,029 | +29.1 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,346 | 2,933 | +21.2 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,090 | 997 | +6.6 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,809 | 1,482 | +1.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,779 | 627 | +6.5 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,373 | 1,895 | +46.4 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,625 | 1,147 | +8.5 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,104 | 2,216 | +101.7 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,085 | 939 | +10.2 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,970 | 1,486 | +7.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,881 | 3,217 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,777 | 1,055 | +18.4 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,466 | 1,035 | +18.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,323 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,218 | 5,627 | +2.1 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,203 | 1,506 | +42.4 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,187 | 1,849 | +23.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,079 | 1,807 | +0.8 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,060 | 824 | +23.8 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,658 | 1,812 | +15.8 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,436 | 832 | +3.4 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,391 | 906 | +3.3 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,366 | 7,613 | +0.8 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,362 | 749 | +20.5 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,221 | 1,115 | +3.5 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,996 | 358 | +5.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,752 | 724 | +0.9 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,247 | 1,134 | +16.7 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,977 | 329 | +72.4 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,951 | 917 | +0.8 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,939 | 642 | +49.2 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,765 | 850 | +0.8 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,642 | 757 | +10.3 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,587 | 562 | +13.2 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 651 | +0.4 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,347 | 897 | +5.1 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.4 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,051 | 741 | +87.3 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,579 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,571 | 657 | +11.8 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,464 | 1,095 | +160.3 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,271 | 570 | +3.6 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,182 | 602 | +1.5 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,109 | 2,443 | +1.8 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,921 | 384 | +2.9 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,907 | 477 | +3.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 651 | +0.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,659 | 255 | +2.0 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,487 | 945 | +3.4 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,481 | 295 | +9.3 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,336 | 504 | +8.9 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 610 | +0.3 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,737 | 483 | +120.7 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,327 | 434 | +33.2 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,336 | 519 | +50.2 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,236 | 1,034 | +6.1 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,149 | 471 | +3.0 |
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
