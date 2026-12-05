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

> Auto-updated daily — last refreshed 2026-12-05

| Metric | Value |
|---|---|
| Repos tracked | **247** (52 stalled 💤) |
| Total stars | **12,726,524** |
| Total forks | **1,835,666** |
| Fastest growing | **rea** ⚠️ (+1906.2/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 490,122 | +1906.2 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 89,953 | +1456.9 |
| 3 | [stablyai/orca](https://github.com/stablyai/orca) | 157,613 | +1381.6 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 32,612 | +1199.0 |
| 5 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 35,491 | +1150.8 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 490,122 | 118,418 | +1906.2 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,661 | 83,090 | +57.0 |
| [obra/superpowers](https://github.com/obra/superpowers) | 333,108 | 29,859 | +678.4 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 316,859 | 46,404 | +642.9 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 268,466 | 61,182 | +257.1 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 205,185 | 11,807 | +675.6 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 199,883 | 15,234 | +196.8 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,288 | 45,812 | +12.5 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,312 | 22,796 | +114.9 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,455 | 25,662 | +66.6 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,288 | 23,255 | +81.7 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 159,294 | 10,394 | +241.6 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 159,116 | 16,755 | +454.1 |
| [stablyai/orca](https://github.com/stablyai/orca) | 157,613 | 10,148 | +1381.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 157,286 | 15,129 | +485.2 |
| [github/spec-kit](https://github.com/github/spec-kit) | 153,898 | 13,834 | +207.9 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,410 | 25,235 | +44.4 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 125,822 | 8,526 | +515.0 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 125,018 | 7,327 | +245.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,897 | 67,484 | +62.8 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 123,281 | 13,808 | +725.2 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 122,322 | 7,453 | +629.4 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121,828 | 10,620 | +284.4 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 119,646 | 19,947 | +279.0 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 117,308 | 10,594 | +276.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,125 | 12,516 | +169.1 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,182 | 13,871 | +122.5 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 103,505 | 7,067 | +326.1 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,255 | 25,756 | +62.2 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 96,088 | 9,106 | +560.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,926 | 12,743 | +74.0 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 94,642 | 2,697 | +1092.8 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 92,339 | 14,524 | +254.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,509 | 14,229 | +44.1 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 89,953 | 15,515 | +1456.9 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,979 | 58,342 | +1.1 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,852 | 5,733 | +107.8 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,776 | 11,096 | +88.3 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 86,565 | 15,823 | +207.3 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,448 | 16,401 | +81.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 85,657 | 11,725 | +291.9 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,891 | 9,779 | +64.6 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,733 | 14,732 | +159.5 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,536 | 6,432 | +87.9 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,346 | 12,953 | +47.2 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,035 | 10,066 | +74.1 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,998 | 7,608 | +64.2 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 80,923 | 7,516 | +474.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,581 | 8,817 | +24.7 |
| [usestrix/strix](https://github.com/usestrix/strix) | 79,209 | 9,224 | +177.9 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,661 | 13,113 | +23.3 |
| [blader/humanizer](https://github.com/blader/humanizer) | 77,241 | 6,091 | +404.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,459 | 5,254 | +81.6 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 76,091 | 59,505 | +283.2 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,646 | 23,748 | +163.7 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,154 | 12,201 | +111.2 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,328 | 5,942 | +19.8 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,670 | 6,905 | +36.5 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,151 | 13,417 | +4.6 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,529 | 13,833 | +58.8 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64,485 | 9,536 | +194.9 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,257 | 13,118 | +47.5 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,834 | 7,837 | +79.6 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,838 | 7,169 | +119.9 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,823 | 7,684 | +14.7 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 60,819 | 4,974 | +199.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,061 | 9,201 | +80.8 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,700 | 4,532 | +141.5 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,632 | 5,201 | +115.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,420 | 5,053 | +70.7 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 58,322 | 4,641 | +294.7 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 56,346 | 3,974 | +185.2 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,915 | 6,398 | +32.2 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,601 | 25,084 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 54,309 | 4,391 | +203.0 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,968 | 11,250 | +73.3 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,039 | 13,020 | +53.8 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,858 | 7,386 | +55.5 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,560 | 8,805 | +23.8 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,374 | 5,162 | +13.8 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,629 | 4,172 | +49.2 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,191 | 5,206 | +99.9 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,234 | 10,460 | +14.4 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,967 | 3,749 | +62.1 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,859 | 9,872 | +36.4 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,572 | 1,834 | +132.0 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,229 | 2,782 | +59.2 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,040 | 10,254 | +44.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 45,916 | 4,236 | +521.7 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,869 | 7,948 | +45.3 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 45,620 | 8,681 | +204.8 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,232 | 4,583 | +33.4 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,228 | 3,636 | +54.1 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,034 | 4,243 | +15.8 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,630 | 4,394 | +12.5 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,153 | 5,533 | +121.3 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,848 | 5,501 | +34.2 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,215 | 3,670 | +20.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,211 | 3,588 | +1.8 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,670 | 6,034 | +66.7 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,555 | 4,744 | +88.6 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,912 | 6,227 | +2.4 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,738 | 4,261 | +90.3 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,686 | 6,453 | +66.4 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,617 | 2,579 | +31.8 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,478 | 2,779 | +6.9 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,904 | 5,506 | +77.8 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,862 | 3,478 | +21.3 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 38,681 | 1,838 | +747.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,513 | 3,341 | +37.6 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,519 | 6,888 | +5.9 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,181 | 4,565 | +51.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,019 | 2,647 | — |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 35,491 | 3,509 | +1150.8 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,853 | 2,408 | +43.9 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 34,756 | 4,389 | +263.1 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,666 | 3,642 | +20.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,665 | 9,128 | +12.9 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,819 | 2,564 | +83.9 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,777 | 2,321 | +23.7 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,687 | 5,069 | +18.5 |
| [decolua/9router](https://github.com/decolua/9router) | 33,165 | 6,515 | +39.8 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,049 | 3,007 | +14.8 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,642 | 2,030 | +17.3 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 32,612 | 11,666 | +1199.0 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,477 | 2,976 | +109.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,459 | 3,848 | +144.9 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,806 | 4,508 | +26.7 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,717 | 3,106 | +27.5 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,351 | 3,084 | +27.9 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,773 | 2,754 | +20.7 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,788 | 2,658 | +5.1 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,725 | 3,289 | +112.2 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,691 | 4,258 | +107.5 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,343 | 1,354 | +7.6 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,084 | 2,724 | +12.6 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,912 | 3,079 | +10.3 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,837 | 2,611 | +146.7 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,687 | 2,663 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,370 | 2,346 | +13.7 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,174 | 2,100 | +310.8 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,859 | 3,089 | +121.7 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,720 | 4,064 | +6.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,008 | 3,251 | +22.4 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 25,759 | 3,422 | +464.5 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,683 | 1,125 | +2.3 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 25,567 | 3,475 | +194.3 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 25,165 | 1,863 | +199.2 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,343 | 2,301 | +32.0 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 23,688 | 1,397 | +150.9 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,598 | 2,294 | +19.6 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,556 | 834 | +20.7 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,808 | 2,395 | +27.2 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,543 | 3,598 | +21.9 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,487 | 1,706 | +1.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,322 | 2,633 | +27.2 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,988 | 2,899 | +5.5 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,839 | 3,145 | +1.0 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,016 | 1,925 | +42.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,770 | 2,597 | +35.4 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,584 | 1,982 | +7.8 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,451 | 1,621 | +58.2 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,934 | 1,214 | +4.5 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,923 | 8,611 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,737 | 2,885 | +11.1 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,386 | 1,925 | +16.9 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,357 | 707 | +64.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,032 | 1,738 | +4.2 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,888 | 1,541 | +13.7 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,312 | 2,282 | +2.3 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,239 | 2,477 | +183.9 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,172 | 1,779 | +28.6 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,060 | 4,240 | +21.4 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,516 | 1,813 | +10.4 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,480 | 2,563 | +18.6 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,444 | 1,756 | +1.1 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,363 | 2,555 | +11.5 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,172 | 1,556 | +40.4 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,158 | 1,773 | +3.7 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,271 | 1,826 | +77.0 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,148 | 1,798 | +6.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,078 | 1,249 | +17.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,734 | 8,613 | +14.0 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,409 | 1,582 | +4.2 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,930 | 3,261 | +0.2 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,664 | 1,108 | +2.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,578 | 1,169 | +109.1 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 14,256 | 1,200 | +462.8 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,223 | 2,909 | +22.7 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,168 | 2,962 | +26.5 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,055 | 992 | +8.0 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,809 | 1,480 | +1.8 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,735 | 620 | +6.7 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,366 | 1,850 | +53.4 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,916 | 1,859 | +40.6 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,581 | 1,140 | +10.6 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,011 | 921 | +10.4 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,907 | 3,230 | +3.7 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,865 | 1,478 | +5.8 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,635 | 1,044 | +18.0 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,590 | 2,117 | +115.7 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,422 | 1,034 | +19.0 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,328 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,204 | 5,629 | +2.1 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,075 | 1,807 | +1.1 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,052 | 1,836 | +28.8 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,004 | 1,454 | +56.2 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,937 | 816 | +29.4 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,556 | 1,791 | +17.4 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,423 | 835 | +3.9 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,364 | 905 | +3.0 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,359 | 7,630 | +0.6 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,278 | 742 | +21.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,165 | 1,111 | +2.9 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,957 | 346 | +6.1 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,743 | 724 | +0.8 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,120 | 1,114 | +19.7 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,939 | 916 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,756 | 847 | +1.1 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,628 | 313 | +104.0 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,600 | 752 | +11.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,557 | 552 | +20.1 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 649 | +0.8 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,388 | 606 | +31.9 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,321 | 890 | +5.9 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,129 | 200 | +0.2 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,629 | 706 | +103.1 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,581 | 1,136 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,443 | 644 | +12.2 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,244 | 571 | +3.6 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,176 | 599 | +2.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,093 | 2,439 | +1.0 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,899 | 385 | +2.6 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,898 | 471 | +3.7 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 6,843 | 988 | +260.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,677 | 653 | +1.0 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,627 | 253 | +2.3 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,469 | 906 | +4.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,421 | 288 | +9.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,286 | 501 | +11.4 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,259 | 610 | +0.4 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,219 | 443 | +186.0 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,146 | 417 | +37.4 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,195 | 1,028 | +6.4 |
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
