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

> Auto-updated daily — last refreshed 2026-12-03

| Metric | Value |
|---|---|
| Repos tracked | **247** (51 stalled 💤) |
| Total stars | **12,664,598** |
| Total forks | **1,826,798** |
| Fastest growing | **rea** ⚠️ (+2076.9/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 487,549 | +2076.9 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 87,606 | +1490.2 |
| 3 | [stablyai/orca](https://github.com/stablyai/orca) | 152,276 | +1272.4 |
| 4 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 33,398 | +1220.3 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 30,137 | +1173.3 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 487,549 | 117,994 | +2076.9 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,588 | 83,072 | +59.2 |
| [obra/superpowers](https://github.com/obra/superpowers) | 331,598 | 29,668 | +667.7 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 315,433 | 46,224 | +643.3 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 267,852 | 61,013 | +259.1 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 203,762 | 11,683 | +680.7 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 199,537 | 15,188 | +195.4 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,253 | 45,808 | +12.2 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,141 | 22,793 | +115.3 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,323 | 25,636 | +66.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,099 | 23,230 | +82.1 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 158,822 | 10,371 | +245.5 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 157,743 | 16,621 | +438.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 156,372 | 15,038 | +494.1 |
| [github/spec-kit](https://github.com/github/spec-kit) | 153,552 | 13,799 | +245.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 152,276 | 9,784 | +1272.4 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,323 | 25,225 | +46.1 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 124,817 | 8,454 | +520.1 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,743 | 67,400 | +61.5 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 124,502 | 7,298 | +247.1 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 121,903 | 13,623 | +741.6 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121,430 | 10,583 | +336.1 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 121,062 | 7,303 | +665.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 119,023 | 19,825 | +277.2 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 116,769 | 10,543 | +283.2 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 110,788 | 12,479 | +171.2 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 105,919 | 13,849 | +125.1 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 102,646 | 7,019 | +321.8 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,072 | 25,642 | +62.0 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 94,886 | 8,931 | +560.4 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,783 | 12,719 | +74.0 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 93,108 | 2,654 | +1154.5 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 91,885 | 14,411 | +258.7 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,430 | 14,216 | +45.8 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,998 | 58,377 | +2.0 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,613 | 5,715 | +106.6 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,538 | 11,064 | +88.0 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 87,606 | 15,219 | +1490.2 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,381 | 16,390 | +87.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 86,221 | 15,742 | +216.9 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 85,147 | 11,638 | +316.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,793 | 9,761 | +68.5 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,470 | 14,663 | +166.5 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,408 | 6,415 | +90.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,251 | 12,944 | +48.0 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 80,883 | 10,013 | +74.8 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,664 | 7,558 | +55.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,521 | 8,808 | +25.0 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 79,706 | 7,298 | +442.5 |
| [usestrix/strix](https://github.com/usestrix/strix) | 78,792 | 9,108 | +175.9 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,621 | 13,104 | +22.9 |
| [blader/humanizer](https://github.com/blader/humanizer) | 76,373 | 6,014 | +405.2 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,298 | 5,241 | +83.6 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 75,755 | 59,357 | +275.5 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,365 | 23,693 | +170.3 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 73,998 | 12,160 | +110.2 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,297 | 5,940 | +21.4 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,628 | 6,903 | +37.9 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,146 | 13,418 | +5.0 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,374 | 13,757 | +58.3 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,203 | 13,104 | +47.5 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64,054 | 9,405 | +194.6 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,714 | 7,817 | +79.4 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,796 | 7,685 | +16.3 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,653 | 7,134 | +120.6 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 60,244 | 4,848 | +184.2 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 59,926 | 9,192 | +84.7 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,446 | 4,520 | +143.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,367 | 5,174 | +114.5 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,290 | 5,043 | +71.0 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 57,934 | 4,626 | +286.2 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 55,897 | 3,954 | +173.9 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,809 | 6,383 | +30.9 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,608 | 25,093 | +2.0 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 53,982 | 4,365 | +207.6 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,926 | 11,248 | +73.5 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 52,932 | 12,977 | +55.2 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,755 | 7,368 | +55.8 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,515 | 8,794 | +24.4 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,342 | 5,156 | +14.1 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,533 | 4,165 | +49.6 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,022 | 5,183 | +103.3 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,187 | 10,463 | +14.0 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,879 | 3,733 | +69.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,772 | 9,861 | +36.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,606 | 1,831 | +151.7 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,122 | 2,781 | +59.6 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 46,948 | 10,229 | +43.8 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,744 | 7,923 | +45.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 45,126 | 8,152 | +221.6 |
| [yetone/magpie](https://github.com/yetone/magpie) | 45,023 | 4,136 | +537.0 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,170 | 4,578 | +34.4 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,160 | 3,618 | +57.5 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,003 | 4,238 | +16.1 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,609 | 4,389 | +12.2 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 41,821 | 5,492 | +112.4 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,796 | 5,489 | +34.9 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,212 | 3,585 | +1.7 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,170 | 3,666 | +21.3 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,409 | 4,711 | +92.7 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,406 | 6,000 | +63.6 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,910 | 6,229 | +2.5 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,573 | 4,232 | +91.3 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,553 | 2,571 | +31.7 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,539 | 6,426 | +66.9 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,450 | 2,774 | +6.4 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,831 | 3,476 | +22.4 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,709 | 5,478 | +78.2 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,428 | 3,332 | +38.5 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,508 | 6,891 | +5.8 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 37,122 | 1,763 | +743.9 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,073 | 4,540 | +52.6 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,041 | 2,639 | — |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,705 | 2,401 | +45.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,644 | 9,129 | +12.6 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,634 | 3,630 | +20.6 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 34,300 | 4,228 | +270.9 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,746 | 2,313 | +26.0 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,669 | 5,066 | +18.6 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,579 | 2,553 | +76.7 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 33,398 | 3,303 | +1220.3 |
| [decolua/9router](https://github.com/decolua/9router) | 33,098 | 6,491 | +40.7 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,026 | 3,004 | +14.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,615 | 2,027 | +17.9 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,254 | 2,957 | +111.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,208 | 3,822 | +150.8 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,772 | 4,497 | +27.6 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,564 | 3,091 | +23.9 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,322 | 3,079 | +31.3 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,746 | 2,750 | +21.2 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 30,137 | 10,834 | +1173.3 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,793 | 2,653 | +5.6 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,521 | 3,273 | +114.6 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,507 | 4,208 | +111.2 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,345 | 1,353 | +8.6 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,070 | 2,722 | +13.5 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,893 | 3,073 | +10.5 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,695 | 2,661 | — |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,610 | 2,573 | +149.7 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,341 | 2,345 | +13.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,818 | 2,076 | +321.9 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,765 | 3,079 | +124.3 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,716 | 4,067 | +6.2 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 25,955 | 3,239 | +22.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,683 | 1,124 | +2.7 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 25,302 | 3,415 | +199.4 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 24,615 | 1,823 | +148.7 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 24,391 | 3,224 | +420.6 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,172 | 2,251 | +28.6 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,545 | 2,288 | +19.3 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,534 | 834 | +20.7 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 23,429 | 1,390 | +151.6 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,776 | 2,387 | +30.2 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,492 | 3,595 | +22.5 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,483 | 1,706 | +1.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,254 | 2,619 | +27.3 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,982 | 2,899 | +5.4 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,836 | 3,146 | +1.1 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 20,905 | 1,917 | +41.0 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,693 | 2,589 | +33.4 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,573 | 1,982 | +8.6 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,346 | 1,613 | +59.4 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,946 | 8,618 | +7.8 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,921 | 1,212 | +4.3 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,711 | 2,881 | +11.4 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,356 | 1,922 | +17.3 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,203 | 698 | +67.7 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,022 | 1,738 | +4.5 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,857 | 1,546 | +13.3 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,304 | 2,281 | +2.1 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,120 | 1,767 | +29.1 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,896 | 4,170 | +17.9 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 17,678 | 2,400 | +166.5 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,497 | 1,810 | +10.6 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,442 | 1,756 | +1.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,439 | 2,564 | +19.8 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,331 | 2,553 | +11.1 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,146 | 1,773 | +3.3 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,096 | 1,545 | +40.9 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,163 | 1,814 | +85.4 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,125 | 1,800 | +6.1 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,054 | 1,246 | +18.6 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,709 | 8,613 | +14.3 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,405 | 1,580 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,936 | 3,261 | +0.5 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,655 | 1,107 | +1.9 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,543 | 1,168 | +108.4 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,163 | 2,888 | +23.0 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,122 | 2,943 | +26.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,042 | 990 | +8.1 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,804 | 1,479 | +2.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,727 | 619 | +7.4 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,281 | 1,836 | +55.2 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 13,199 | 1,098 | +419.0 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,749 | 1,845 | +40.9 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,564 | 1,140 | +10.8 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 11,982 | 917 | +10.4 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) | 11,917 | 3,235 | +11.4 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,850 | 1,481 | +6.4 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,585 | 1,036 | +17.6 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,327 | 718 | — |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,322 | 1,027 | +16.0 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,229 | 2,068 | +110.3 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,201 | 5,629 | +2.0 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,076 | 1,807 | +1.1 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,027 | 1,828 | +32.1 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 10,938 | 1,439 | +61.1 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,887 | 808 | +30.8 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,523 | 1,787 | +18.0 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,419 | 836 | +3.9 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,359 | 905 | +3.1 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,356 | 7,633 | +0.7 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,164 | 1,111 | +3.3 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 9,983 | 737 | +12.1 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,945 | 343 | +6.6 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,742 | 724 | +0.7 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,007 | 1,104 | +18.7 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,936 | 914 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,753 | 848 | +1.3 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,587 | 749 | +12.1 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,526 | 548 | +20.5 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 650 | +1.0 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,396 | 301 | +96.0 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,332 | 600 | +32.7 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,314 | 889 | +6.4 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,129 | 199 | +0.3 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,582 | 1,135 | — |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,513 | 692 | +112.1 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,426 | 644 | +13.0 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,240 | 571 | +3.9 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,176 | 598 | +2.3 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,096 | 2,439 | +2.7 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,896 | 468 | +3.8 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,894 | 384 | +2.5 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,677 | 653 | +1.7 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,630 | 253 | +2.7 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,457 | 900 | +3.7 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,403 | 286 | +9.9 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 6,320 | 919 | +260.0 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 611 | +0.6 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,253 | 497 | +8.0 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,059 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,055 | 409 | +35.8 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,019 | 411 | +243.3 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,180 | 1,027 | +5.7 |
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
