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

> Auto-updated daily — last refreshed 2026-12-11

| Metric | Value |
|---|---|
| Repos tracked | **251** (53 stalled 💤) |
| Total stars | **12,958,397** |
| Total forks | **1,863,507** |
| Fastest growing | **orca** (+1788.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 175,636 | +1788.7 |
| 2 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 496,612 | +1503.0 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 96,963 | +1387.6 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 37,976 | +1032.6 |
| 5 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 97,247 | +922.1 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 496,612 | 119,438 | +1503.0 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,016 | 83,154 | +56.2 |
| [obra/superpowers](https://github.com/obra/superpowers) | 336,411 | 30,042 | +679.6 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 321,315 | 47,054 | +675.5 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 270,674 | 61,853 | +268.8 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 209,279 | 12,196 | +683.1 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 200,987 | 15,385 | +202.9 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,450 | 45,799 | +15.3 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,855 | 22,841 | +98.8 |
| [stablyai/orca](https://github.com/stablyai/orca) | 175,636 | 11,315 | +1788.7 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,859 | 25,762 | +63.1 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 162,577 | 17,067 | +484.8 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,827 | 23,318 | +81.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 160,552 | 10,448 | +232.4 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 159,883 | 15,410 | +465.6 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,168 | 13,924 | +196.0 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,666 | 25,271 | +43.9 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 128,325 | 8,719 | +502.3 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,209 | 7,411 | +239.9 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 126,060 | 14,183 | +607.7 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 125,420 | 7,645 | +582.2 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,223 | 67,722 | +62.5 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,603 | 10,715 | +218.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 121,142 | 20,225 | +268.9 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 119,615 | 10,841 | +286.2 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,964 | 12,584 | +160.8 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 107,907 | 7,485 | +412.5 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,040 | 13,936 | +101.7 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 98,728 | 9,463 | +538.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,678 | 26,060 | +64.8 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 97,247 | 2,809 | +922.1 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 96,963 | 16,490 | +1387.6 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,371 | 12,809 | +72.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 93,552 | 14,818 | +237.4 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 92,878 | 14,577 | +80.0 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,756 | 11,208 | +101.3 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,565 | 5,797 | +112.1 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,981 | 58,268 | +1.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 87,984 | 16,035 | +204.0 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 87,047 | 11,936 | +249.0 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,605 | 16,421 | +54.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,118 | 9,911 | +88.2 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 83,533 | 7,587 | +541.5 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 83,389 | 8,028 | +135.6 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,048 | 14,970 | +153.8 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,919 | 6,482 | +85.8 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,587 | 12,981 | +44.1 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,463 | 10,248 | +74.0 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,691 | 8,821 | +23.5 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,045 | 9,361 | +169.9 |
| [blader/humanizer](https://github.com/blader/humanizer) | 79,570 | 6,297 | +393.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,792 | 13,121 | +24.9 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,162 | 59,909 | +246.2 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,931 | 5,274 | +77.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,610 | 23,937 | +147.6 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,480 | 12,228 | +110.1 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,480 | 5,871 | +21.4 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,829 | 6,915 | +28.9 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,182 | 13,411 | +5.0 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 65,802 | 9,799 | +204.1 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,983 | 13,998 | +62.8 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,394 | 13,137 | +39.0 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,394 | 5,324 | +276.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,639 | 7,969 | +73.6 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,336 | 7,231 | +119.6 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,909 | 7,683 | +13.1 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,495 | 9,254 | +74.3 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,469 | 4,585 | +133.7 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,280 | 5,252 | +115.6 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,855 | 5,069 | +70.1 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,256 | 4,688 | +314.4 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 58,151 | 4,057 | +217.3 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,117 | 6,433 | +34.2 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,612 | 25,078 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,221 | 4,458 | +168.9 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,060 | 11,245 | +57.6 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,365 | 13,110 | +53.8 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,356 | 7,483 | +61.0 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,704 | 8,823 | +23.1 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,436 | 5,176 | +12.5 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,927 | 4,172 | +48.0 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,649 | 5,262 | +93.4 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,314 | 10,469 | +14.6 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,306 | 3,788 | +54.2 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,117 | 9,925 | +38.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 47,907 | 4,482 | +447.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,512 | 1,840 | +91.5 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,489 | 2,784 | +55.0 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,287 | 10,306 | +43.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,788 | 9,560 | +217.3 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 46,764 | 2,068 | +891.6 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,198 | 8,025 | +47.0 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,557 | 3,674 | +51.8 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,465 | 4,601 | +35.1 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,135 | 4,253 | +16.3 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,942 | 5,656 | +124.7 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,714 | 4,411 | +13.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,043 | 5,554 | +33.5 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,325 | 3,676 | +18.8 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,246 | 3,588 | +2.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,025 | 6,063 | +67.5 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,994 | 4,843 | +77.8 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,211 | 4,309 | +87.5 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,965 | 6,502 | +64.4 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,913 | 6,228 | +1.9 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,766 | 2,598 | +28.5 |
| [google/langextract](https://github.com/google/langextract) | 39,674 | 2,794 | +12.4 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,364 | 5,608 | +72.7 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,981 | 3,493 | +20.5 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,715 | 3,360 | +36.8 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 37,976 | 13,704 | +1032.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 37,598 | 3,519 | +714.6 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,550 | 6,888 | +4.9 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,426 | 4,615 | +50.6 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 36,664 | 2,484 | +93.5 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,987 | 2,644 | — |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,486 | 4,557 | +248.6 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,800 | 3,654 | +19.6 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,733 | 9,132 | +13.4 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,326 | 2,597 | +84.1 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,961 | 2,333 | +25.1 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,745 | 5,086 | +14.2 |
| [decolua/9router](https://github.com/decolua/9router) | 33,383 | 6,558 | +37.3 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,207 | 3,922 | +130.6 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,162 | 3,331 | +71.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,134 | 3,020 | +14.1 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,050 | 3,042 | +100.8 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,738 | 2,041 | +16.2 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,956 | 4,539 | +25.2 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,461 | 3,093 | +22.7 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,880 | 2,760 | +19.7 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,384 | 4,413 | +103.3 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,257 | 3,347 | +106.2 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,804 | 2,662 | +4.7 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,484 | 2,684 | +139.7 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,373 | 1,361 | +7.0 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,156 | 2,741 | +13.3 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,975 | 3,091 | +10.8 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,820 | 2,169 | +234.9 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,683 | 2,665 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,508 | 2,356 | +16.8 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 28,433 | 3,782 | +458.2 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,118 | 3,137 | +95.4 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,009 | 1,403 | +272.8 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 26,798 | 1,995 | +239.0 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,752 | 4,070 | +5.9 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,323 | 3,607 | +180.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,157 | 3,269 | +23.8 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,708 | 1,128 | +2.7 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,471 | 2,634 | +64.7 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,752 | 2,529 | +10.8 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,695 | 2,321 | +19.2 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,611 | 831 | +21.0 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,435 | 2,470 | +41.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,648 | 3,611 | +20.9 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,501 | 2,658 | +26.9 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,496 | 1,707 | +2.0 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,062 | 2,914 | +6.2 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,848 | 3,146 | +1.0 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,356 | 1,958 | +48.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,899 | 2,610 | +35.8 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,754 | 1,649 | +57.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,630 | 1,987 | +7.6 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,497 | 717 | +78.3 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,984 | 1,223 | +5.1 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,886 | 8,579 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,811 | 2,899 | +11.0 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,639 | 1,968 | +142.8 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,453 | 1,936 | +14.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,081 | 1,742 | +4.6 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,996 | 1,604 | +15.1 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,438 | 4,468 | +29.5 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,381 | 1,814 | +30.7 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,364 | 2,341 | +185.1 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,306 | 2,281 | +2.0 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,672 | 2,582 | +19.7 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,575 | 1,834 | +9.6 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,469 | 1,754 | +2.1 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,425 | 2,564 | +11.2 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,362 | 1,571 | +38.4 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,172 | 1,781 | +3.8 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,584 | 1,850 | +54.9 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,205 | 1,803 | +7.3 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 16,159 | 1,377 | +383.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,146 | 1,257 | +15.4 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,803 | 8,617 | +13.4 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,479 | 1,598 | +6.0 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,927 | 3,262 | +0.2 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,683 | 1,179 | +109.0 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,670 | 1,112 | +1.8 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 14,441 | 1,950 | +76.4 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,373 | 3,020 | +28.4 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,332 | 2,931 | +21.2 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,085 | 996 | +6.8 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,811 | 1,480 | +1.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,772 | 626 | +6.5 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,332 | 1,892 | +47.3 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,622 | 1,146 | +8.8 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,080 | 939 | +10.5 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,031 | 2,203 | +105.4 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,956 | 1,484 | +7.1 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,883 | 3,217 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,771 | 1,054 | +19.0 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,464 | 1,035 | +18.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,321 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,218 | 5,627 | +2.2 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,189 | 1,502 | +46.0 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,179 | 1,849 | +24.0 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,078 | 1,807 | +0.8 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,053 | 824 | +24.6 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,656 | 1,809 | +17.0 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,435 | 832 | +3.4 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,387 | 907 | +3.3 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,365 | 7,614 | +0.8 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,361 | 749 | +20.8 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,206 | 1,115 | +3.2 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,992 | 357 | +5.9 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,752 | 724 | +0.9 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,240 | 1,134 | +17.0 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,951 | 917 | +0.8 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,945 | 330 | +76.1 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,859 | 637 | +47.4 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,765 | 849 | +0.8 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,637 | 757 | +10.3 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,589 | 561 | +14.6 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,466 | 650 | +0.5 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,344 | 897 | +5.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.4 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,012 | 739 | +90.0 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,578 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,548 | 656 | +11.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,406 | 1,086 | +169.6 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,268 | 571 | +3.8 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,182 | 601 | +1.7 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,107 | 2,442 | +1.7 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,921 | 384 | +3.0 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,906 | 477 | +3.7 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 651 | +0.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,657 | 255 | +2.0 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,487 | 944 | +3.7 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,476 | 295 | +9.6 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,333 | 503 | +9.5 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,261 | 610 | +0.3 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,059 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,700 | 480 | +128.3 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,323 | 433 | +34.8 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,336 | 519 | +62.8 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,230 | 1,034 | +6.1 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,144 | 472 | +2.5 |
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
