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

> Auto-updated daily — last refreshed 2026-12-06

| Metric | Value |
|---|---|
| Repos tracked | **247** (53 stalled 💤) |
| Total stars | **12,751,352** |
| Total forks | **1,839,172** |
| Fastest growing | **rea** ⚠️ (+1821.9/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 491,034 | +1821.9 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 90,794 | +1426.1 |
| 3 | [stablyai/orca](https://github.com/stablyai/orca) | 159,542 | +1407.7 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 33,171 | +1092.3 |
| 5 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 95,158 | +1058.2 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 491,034 | 118,553 | +1821.9 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,732 | 83,101 | +56.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 333,656 | 29,923 | +677.5 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 317,432 | 46,493 | +640.0 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 268,692 | 61,250 | +254.9 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 205,728 | 11,860 | +671.9 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 200,038 | 15,252 | +196.7 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,301 | 45,819 | +12.6 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,352 | 22,800 | +111.9 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,510 | 25,676 | +65.7 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,353 | 23,275 | +81.3 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 159,723 | 16,809 | +458.0 |
| [stablyai/orca](https://github.com/stablyai/orca) | 159,542 | 10,294 | +1407.7 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 159,449 | 10,398 | +238.0 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 157,637 | 15,171 | +478.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 154,070 | 13,841 | +199.9 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,446 | 25,245 | +44.2 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 126,257 | 8,576 | +507.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 125,184 | 7,349 | +242.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,957 | 67,520 | +63.5 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 123,966 | 13,904 | +718.2 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 122,821 | 7,496 | +614.0 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121,951 | 10,637 | +272.0 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 119,884 | 19,997 | +275.7 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 117,540 | 10,626 | +267.3 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,255 | 12,531 | +167.3 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,275 | 13,886 | +120.5 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 104,264 | 7,147 | +339.4 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,314 | 25,787 | +61.9 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 96,518 | 9,175 | +555.1 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 95,158 | 2,712 | +1058.2 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,996 | 12,759 | +73.3 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 92,536 | 14,577 | +250.8 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,546 | 14,236 | +42.9 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 90,794 | 15,650 | +1426.1 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,983 | 58,331 | +1.1 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,939 | 5,743 | +107.5 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,863 | 11,116 | +87.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 86,700 | 15,839 | +203.2 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,472 | 16,403 | +75.8 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 85,849 | 11,753 | +279.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,927 | 9,778 | +62.8 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,792 | 14,744 | +157.5 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,609 | 6,445 | +87.4 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 81,482 | 7,692 | +79.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,357 | 12,953 | +46.2 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 81,287 | 7,558 | +483.0 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,112 | 10,098 | +73.5 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,597 | 8,819 | +24.4 |
| [usestrix/strix](https://github.com/usestrix/strix) | 79,333 | 9,246 | +176.1 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,690 | 13,120 | +23.8 |
| [blader/humanizer](https://github.com/blader/humanizer) | 77,580 | 6,124 | +403.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,523 | 5,255 | +79.6 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 76,315 | 59,598 | +289.5 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,734 | 23,770 | +157.8 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,199 | 12,207 | +109.5 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,336 | 5,939 | +19.8 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,695 | 6,904 | +34.4 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,155 | 13,420 | +4.8 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64,687 | 9,579 | +195.4 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,599 | 13,858 | +59.1 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,276 | 13,121 | +47.6 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,880 | 7,845 | +78.9 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 61,203 | 5,058 | +211.1 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,908 | 7,178 | +119.7 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,842 | 7,685 | +13.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,162 | 9,211 | +79.5 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,803 | 4,534 | +140.3 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,723 | 5,210 | +114.6 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,489 | 5,053 | +70.5 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 58,432 | 4,647 | +295.9 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 56,643 | 3,992 | +192.4 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,949 | 6,402 | +32.5 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,604 | 25,085 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 54,413 | 4,401 | +199.9 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,989 | 11,247 | +73.2 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,065 | 13,027 | +52.3 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,920 | 7,395 | +55.6 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,582 | 8,806 | +23.5 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,379 | 5,164 | +13.3 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,688 | 4,177 | +49.5 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,278 | 5,222 | +100.3 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,251 | 10,458 | +14.5 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,020 | 3,755 | +59.7 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,881 | 9,876 | +36.1 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,556 | 1,835 | +127.7 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,281 | 2,784 | +59.3 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,060 | 10,256 | +42.3 |
| [yetone/magpie](https://github.com/yetone/magpie) | 46,135 | 4,266 | +503.3 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,909 | 7,961 | +45.0 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 45,867 | 8,851 | +206.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,268 | 4,584 | +33.8 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,263 | 3,635 | +52.7 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,043 | 4,242 | +15.9 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,643 | 4,397 | +12.8 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,269 | 5,549 | +120.9 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,876 | 5,511 | +33.5 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,231 | 3,671 | +19.8 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,218 | 3,587 | +2.0 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,755 | 6,043 | +67.4 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,616 | 4,754 | +86.6 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,914 | 6,227 | +2.4 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,807 | 4,274 | +89.6 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,740 | 6,460 | +65.9 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,635 | 2,581 | +30.9 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,493 | 2,784 | +7.3 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 39,420 | 1,885 | +747.3 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,955 | 5,517 | +76.2 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,867 | 3,482 | +20.5 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,533 | 3,345 | +37.1 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,526 | 6,886 | +6.0 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,215 | 4,573 | +50.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,015 | 2,648 | — |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 35,741 | 3,534 | +1000.7 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,892 | 2,411 | +43.6 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 34,884 | 4,419 | +262.9 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,675 | 3,645 | +20.2 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,672 | 9,126 | +12.8 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,900 | 2,572 | +83.7 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,790 | 2,323 | +23.4 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,692 | 5,070 | +18.3 |
| [decolua/9router](https://github.com/decolua/9router) | 33,191 | 6,522 | +38.8 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 33,171 | 11,925 | +1092.3 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,057 | 3,008 | +14.6 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,647 | 2,030 | +16.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,567 | 3,857 | +143.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,518 | 2,982 | +105.5 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,848 | 3,127 | +30.6 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,821 | 4,509 | +26.2 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,366 | 3,085 | +26.6 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,784 | 2,755 | +20.4 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,852 | 4,290 | +109.1 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,790 | 2,658 | +4.8 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,786 | 3,298 | +110.4 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,349 | 1,355 | +7.6 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,089 | 2,731 | +12.1 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,944 | 2,622 | +144.5 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,917 | 3,080 | +10.2 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,686 | 2,663 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,386 | 2,346 | +13.8 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,272 | 2,114 | +302.9 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,937 | 3,112 | +117.2 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,726 | 4,066 | +6.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 26,177 | 3,483 | +460.9 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,027 | 3,251 | +22.3 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 25,690 | 3,499 | +191.6 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,685 | 1,125 | +2.3 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 25,422 | 1,883 | +208.8 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 25,058 | 1,395 | +198.4 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,633 | 2,372 | +40.8 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,606 | 2,301 | +19.0 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,559 | 833 | +20.4 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,823 | 2,394 | +26.7 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,561 | 3,602 | +21.7 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,486 | 1,706 | +1.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,342 | 2,638 | +26.3 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,993 | 2,899 | +5.2 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,839 | 3,145 | +1.0 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,042 | 1,933 | +42.3 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,791 | 2,601 | +35.6 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,585 | 1,983 | +7.2 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,494 | 1,623 | +57.3 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,938 | 1,216 | +4.3 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,918 | 8,609 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,744 | 2,885 | +11.0 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,423 | 712 | +65.1 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,394 | 1,926 | +16.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,033 | 1,738 | +4.2 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,891 | 1,543 | +12.8 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,314 | 2,281 | +2.3 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,263 | 2,480 | +184.4 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,189 | 1,784 | +27.7 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,137 | 4,280 | +23.3 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,527 | 1,820 | +10.2 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,501 | 2,565 | +18.0 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,448 | 1,757 | +1.3 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,371 | 2,555 | +11.2 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,197 | 1,558 | +39.4 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,157 | 1,774 | +3.5 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,323 | 1,830 | +62.0 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,151 | 1,798 | +6.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,088 | 1,250 | +16.9 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,743 | 8,612 | +13.6 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,416 | 1,581 | +4.4 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,929 | 3,259 | +0.2 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,664 | 1,108 | +1.9 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,592 | 1,170 | +109.3 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 14,571 | 1,240 | +438.2 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,245 | 2,911 | +22.5 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,186 | 2,973 | +26.5 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,055 | 992 | +7.2 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,808 | 1,479 | +1.6 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,742 | 621 | +6.7 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,401 | 1,859 | +52.4 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,977 | 1,865 | +41.5 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,585 | 1,142 | +9.6 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,018 | 922 | +10.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,903 | 3,229 | +1.6 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,864 | 1,479 | +5.3 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,663 | 1,047 | +18.3 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,660 | 2,129 | +114.0 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,438 | 1,035 | +19.4 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,327 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,207 | 5,628 | +2.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,077 | 1,807 | +1.1 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,069 | 1,838 | +27.8 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,027 | 1,463 | +55.0 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,947 | 816 | +28.0 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,578 | 1,794 | +18.2 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,423 | 834 | +3.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,366 | 906 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,359 | 7,626 | +0.6 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,294 | 745 | +20.3 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,172 | 1,111 | +3.0 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,960 | 348 | +6.0 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,746 | 724 | +0.9 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,141 | 1,119 | +16.7 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,938 | 916 | +0.6 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,759 | 847 | +1.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,674 | 315 | +94.3 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,606 | 751 | +11.5 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,563 | 554 | +19.6 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 649 | +0.8 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,422 | 609 | +32.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,325 | 890 | +5.8 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,130 | 200 | +0.2 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,676 | 710 | +98.8 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,580 | 1,136 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,445 | 646 | +11.8 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,241 | 572 | +3.3 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,177 | 598 | +2.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,094 | 2,438 | +1.0 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 6,957 | 1,007 | +236.2 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,904 | 386 | +2.6 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,898 | 471 | +3.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 653 | +0.5 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,635 | 253 | +1.6 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,470 | 910 | +4.0 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,431 | 288 | +9.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,298 | 501 | +11.5 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,259 | 610 | +0.4 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,296 | 448 | +167.8 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,198 | 423 | +38.5 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,201 | 1,030 | +6.3 |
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
