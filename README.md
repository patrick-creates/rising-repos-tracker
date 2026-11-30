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

> Auto-updated daily — last refreshed 2026-11-30

| Metric | Value |
|---|---|
| Repos tracked | **247** (50 stalled 💤) |
| Total stars | **12,592,052** |
| Total forks | **1,815,441** |
| Fastest growing | **rea** ⚠️ (+2358.0/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 484,460 | +2358.0 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 84,800 | +1609.1 |
| 3 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 91,332 | +1258.9 |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | 146,958 | +1185.4 |
| 5 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 11,942 | +851.4 |

### 🆕 Recently added

- [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) — added 2026-11-30 — Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell.
- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — added 2026-11-30 — Actively maintained ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) — added 2026-11-30 — Open-source plugin for designing and reviewing software with agents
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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 484,460 | 117,479 | +2358.0 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,469 | 83,030 | +65.1 |
| [obra/superpowers](https://github.com/obra/superpowers) | 330,515 | 29,451 | +694.5 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 313,457 | 46,019 | +660.0 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 267,208 | 60,769 | +273.2 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 202,069 | 11,528 | +695.2 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 199,108 | 15,131 | +198.5 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,230 | 45,817 | +13.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 178,951 | 22,784 | +119.5 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,164 | 25,610 | +69.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 159,881 | 23,198 | +84.6 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 158,212 | 10,341 | +255.6 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 156,269 | 16,477 | +435.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 155,338 | 14,961 | +520.3 |
| [github/spec-kit](https://github.com/github/spec-kit) | 153,093 | 13,753 | +297.4 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,189 | 25,215 | +47.6 |
| [stablyai/orca](https://github.com/stablyai/orca) | 146,958 | 9,420 | +1185.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,599 | 67,289 | +67.7 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 123,907 | 7,256 | +249.6 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 123,495 | 8,338 | +563.0 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 120,820 | 10,519 | +462.8 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 120,786 | 13,474 | +819.3 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 119,414 | 7,159 | +691.8 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 118,415 | 19,713 | +309.6 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 116,146 | 10,465 | +303.7 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 110,355 | 12,446 | +174.5 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 105,603 | 13,743 | +126.3 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 101,712 | 6,970 | +324.8 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 97,909 | 25,499 | +64.9 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,615 | 12,707 | +76.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 93,188 | 8,716 | +564.3 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 91,405 | 14,300 | +279.6 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,359 | 14,204 | +51.0 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 91,332 | 2,598 | +1258.9 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,993 | 58,389 | +2.1 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,304 | 5,686 | +106.4 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,282 | 11,027 | +93.5 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,289 | 16,374 | +88.6 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 85,703 | 15,656 | +224.4 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 84,800 | 14,845 | +1609.1 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 84,508 | 11,530 | +360.5 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,695 | 9,743 | +78.0 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,236 | 14,605 | +178.4 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,196 | 6,384 | +92.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,109 | 12,929 | +49.9 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 80,690 | 9,983 | +76.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,547 | 7,527 | +56.8 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,471 | 8,800 | +26.0 |
| [usestrix/strix](https://github.com/usestrix/strix) | 78,382 | 9,017 | +179.3 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 78,011 | 7,011 | +398.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,568 | 13,097 | +22.7 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,068 | 5,221 | +85.6 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 75,489 | 59,164 | +272.4 |
| [blader/humanizer](https://github.com/blader/humanizer) | 75,327 | 5,924 | +416.3 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,014 | 23,620 | +193.3 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 73,787 | 12,104 | +109.2 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,227 | 5,880 | +23.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,534 | 6,891 | +39.1 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,142 | 13,424 | +6.1 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,180 | 13,691 | +58.4 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,134 | 13,096 | +48.2 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 63,569 | 9,275 | +199.2 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,591 | 7,789 | +83.2 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,764 | 7,679 | +19.6 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,426 | 7,093 | +123.1 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 59,924 | 4,836 | +179.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 59,768 | 9,169 | +89.4 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,126 | 4,498 | +147.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,099 | 5,035 | +71.3 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,060 | 5,150 | +119.7 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 57,415 | 4,647 | +275.4 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,698 | 6,375 | +29.5 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,604 | 25,101 | +2.3 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 55,274 | 3,923 | +159.5 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,894 | 11,242 | +75.0 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 53,658 | 4,329 | +221.4 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 52,786 | 12,930 | +56.6 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,603 | 7,338 | +57.6 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,461 | 8,781 | +25.5 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,321 | 5,202 | +15.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,374 | 4,149 | +49.6 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 48,757 | 5,138 | +108.8 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,149 | 10,453 | +14.7 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,774 | 3,710 | +86.5 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,691 | 9,840 | +38.4 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,648 | 1,826 | +243.2 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,008 | 2,781 | +62.0 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 46,830 | 10,208 | +45.7 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,620 | 7,901 | +47.1 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 44,028 | 6,516 | +225.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 43,648 | 4,010 | +567.2 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,083 | 4,573 | +34.9 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,062 | 3,602 | +61.0 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 42,961 | 4,231 | +17.1 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,571 | 4,377 | +12.1 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,692 | 5,471 | +35.8 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 41,543 | 5,451 | +120.9 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,220 | 3,580 | +2.1 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,130 | 3,660 | +23.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,217 | 4,686 | +97.8 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,129 | 5,964 | +63.7 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,901 | 6,229 | +2.2 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,503 | 2,564 | +33.3 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,409 | 2,768 | +6.3 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,363 | 6,396 | +69.9 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,357 | 4,207 | +91.3 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,793 | 3,475 | +24.2 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,511 | 5,429 | +80.4 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,342 | 3,327 | +42.9 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,489 | 6,892 | +6.4 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 36,972 | 4,523 | +54.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,055 | 2,635 | +1.4 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 35,100 | 1,690 | +758.9 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,626 | 2,391 | +54.9 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,601 | 9,128 | +12.8 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,587 | 3,623 | +21.5 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,697 | 2,310 | +28.2 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,652 | 5,060 | +19.1 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 33,501 | 4,037 | +292.1 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,293 | 2,538 | +68.7 |
| [decolua/9router](https://github.com/decolua/9router) | 33,024 | 6,476 | +43.1 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 32,992 | 2,999 | +15.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,581 | 2,024 | +18.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 31,942 | 2,907 | +121.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 31,940 | 3,783 | +164.6 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,695 | 4,485 | +29.0 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,496 | 3,074 | +23.5 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,280 | 3,069 | +33.0 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,692 | 2,738 | +21.6 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,779 | 2,653 | +5.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 29,737 | 3,030 | +142.0 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,331 | 1,352 | +9.4 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,327 | 4,167 | +116.2 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,272 | 3,252 | +118.9 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,021 | 2,717 | +13.2 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,861 | 3,074 | +11.1 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,695 | 2,658 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,307 | 2,345 | +14.4 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,293 | 2,544 | +156.1 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,507 | 2,060 | +353.0 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,700 | 4,061 | +6.2 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 26,617 | 9,648 | +511.1 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,572 | 3,064 | +131.5 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 25,901 | 3,234 | +22.1 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,676 | 1,123 | +3.2 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 24,806 | 3,348 | +204.3 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 24,169 | 1,791 | +313.8 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,102 | 2,240 | +29.4 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,514 | 834 | +21.5 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,482 | 2,279 | +19.1 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 23,155 | 3,050 | +424.3 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 22,925 | 1,377 | +169.8 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,709 | 2,380 | +31.5 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,474 | 1,706 | +1.5 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,437 | 3,590 | +23.4 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,175 | 2,606 | +27.2 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,966 | 2,899 | +5.5 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,838 | 3,145 | +1.7 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,869 | 717 | +129.4 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 20,764 | 1,900 | +39.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,558 | 2,578 | +30.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,551 | 1,980 | +9.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,177 | 1,606 | +60.6 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) | 19,948 | 8,634 | +30.1 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,911 | 1,212 | +4.2 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,676 | 2,873 | +12.3 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,309 | 1,917 | +17.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,015 | 1,734 | +5.5 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,814 | 1,546 | +12.9 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,295 | 2,283 | +1.8 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,027 | 1,749 | +28.3 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,813 | 4,132 | +18.9 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,473 | 1,804 | +10.8 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,434 | 1,756 | +0.4 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,395 | 2,557 | +23.7 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,297 | 2,548 | +11.4 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,141 | 1,772 | +3.5 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 16,993 | 1,536 | +40.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 16,931 | 2,298 | +152.6 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,111 | 1,801 | +6.2 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,055 | 1,806 | +87.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,018 | 1,247 | +21.4 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,655 | 8,618 | +13.7 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,395 | 1,574 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,932 | 3,262 | +0.7 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,647 | 1,107 | +2.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,493 | 1,160 | +107.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,110 | 2,876 | +25.8 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,032 | 987 | +10.0 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,014 | 2,899 | +26.0 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,798 | 1,476 | +2.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,715 | 616 | +8.0 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,181 | 1,827 | +58.9 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,676 | 1,825 | +43.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,545 | 1,137 | +11.4 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 11,949 | 917 | +10.5 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 11,942 | 991 | +851.4 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) | 11,913 | 3,235 | +35.9 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,843 | 1,476 | +7.4 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,558 | 1,034 | +19.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,328 | 718 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,193 | 5,628 | +2.1 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,164 | 1,005 | +12.0 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,070 | 1,805 | +1.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,038 | 2,039 | +116.9 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 10,976 | 1,817 | +37.8 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 10,833 | 1,405 | +65.9 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,820 | 798 | +32.7 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,469 | 1,777 | +35.6 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,411 | 833 | +3.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,353 | 7,635 | +0.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,344 | 905 | +2.3 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,160 | 1,111 | +3.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 9,965 | 732 | +14.0 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,931 | 341 | +6.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,740 | 724 | +0.7 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 8,974 | 1,100 | +22.0 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,936 | 912 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,752 | 848 | +1.3 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,570 | 748 | +14.1 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,503 | 544 | +22.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 651 | +1.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,302 | 890 | +7.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,271 | 588 | +38.0 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,127 | 199 | +0.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,108 | 292 | +238.4 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,583 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,406 | 642 | +13.8 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,342 | 677 | +135.7 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,232 | 571 | +3.8 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,171 | 598 | +2.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,088 | 2,436 | +29.2 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,889 | 464 | +4.0 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,888 | 384 | +2.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,672 | 653 | +22.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,630 | 253 | +2.9 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,446 | 892 | +19.2 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,379 | 285 | +10.7 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,261 | 610 | +0.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,229 | 496 | +28.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,063 | 419 | — |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 5,540 | 810 | +83.7 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 4,935 | 392 | +34.0 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 4,289 | 338 | +18.3 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,163 | 1,024 | +18.9 |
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
