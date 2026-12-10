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

> Auto-updated daily — last refreshed 2026-12-10

| Metric | Value |
|---|---|
| Repos tracked | **251** (54 stalled 💤) |
| Total stars | **12,928,116** |
| Total forks | **1,859,689** |
| Fastest growing | **orca** (+1714.2/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 172,475 | +1714.2 |
| 2 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 495,626 | +1561.7 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 95,737 | +1394.4 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 36,397 | +978.0 |
| 5 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 96,828 | +949.8 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 495,626 | 119,278 | +1561.7 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,972 | 83,142 | +56.1 |
| [obra/superpowers](https://github.com/obra/superpowers) | 335,955 | 30,000 | +683.6 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 320,822 | 46,994 | +676.9 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 270,145 | 61,689 | +262.5 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 208,467 | 12,103 | +678.1 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 200,782 | 15,353 | +201.9 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,427 | 45,804 | +15.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,784 | 22,841 | +99.0 |
| [stablyai/orca](https://github.com/stablyai/orca) | 172,475 | 11,074 | +1714.2 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,789 | 25,750 | +65.1 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 162,154 | 17,027 | +484.4 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,751 | 23,306 | +81.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 160,354 | 10,439 | +236.1 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 159,482 | 15,372 | +470.4 |
| [github/spec-kit](https://github.com/github/spec-kit) | 154,967 | 13,912 | +194.5 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,615 | 25,270 | +43.8 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 127,951 | 8,688 | +505.1 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,030 | 7,403 | +241.2 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 125,637 | 14,132 | +627.0 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,179 | 67,693 | +63.0 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 124,978 | 7,612 | +590.6 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,493 | 10,705 | +228.3 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 120,921 | 20,183 | +270.7 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 119,338 | 10,808 | +284.1 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,844 | 12,580 | +162.5 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 107,387 | 7,433 | +403.5 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,902 | 13,916 | +103.6 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,619 | 26,015 | +64.9 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 98,350 | 9,412 | +543.5 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 96,828 | 2,787 | +949.8 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 95,737 | 16,308 | +1394.4 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,306 | 12,796 | +73.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 93,393 | 14,776 | +241.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 92,198 | 14,459 | +58.6 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,661 | 11,196 | +101.9 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,421 | 5,788 | +111.8 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,986 | 58,275 | +1.5 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 87,817 | 15,997 | +206.6 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 86,852 | 11,897 | +251.1 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,581 | 16,423 | +60.4 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,029 | 9,901 | +87.5 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 83,196 | 7,551 | +533.4 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 83,159 | 7,999 | +129.4 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 82,945 | 14,948 | +157.4 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,843 | 6,469 | +85.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,551 | 12,981 | +44.9 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,388 | 10,211 | +73.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,677 | 8,823 | +23.8 |
| [usestrix/strix](https://github.com/usestrix/strix) | 79,902 | 9,336 | +170.3 |
| [blader/humanizer](https://github.com/blader/humanizer) | 79,179 | 6,263 | +393.4 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,776 | 13,121 | +24.9 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,109 | 59,869 | +254.5 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,862 | 5,275 | +78.3 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,400 | 23,871 | +146.8 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,395 | 12,219 | +109.2 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,449 | 5,870 | +21.1 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,811 | 6,913 | +29.7 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,178 | 13,413 | +5.2 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 65,625 | 9,760 | +203.1 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,910 | 13,966 | +62.3 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,369 | 13,134 | +43.1 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,293 | 5,314 | +274.6 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,520 | 7,956 | +72.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,256 | 7,221 | +120.3 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,899 | 7,682 | +13.3 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,426 | 9,244 | +75.7 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,374 | 4,579 | +135.3 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,181 | 5,246 | +116.3 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,795 | 5,068 | +70.9 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,178 | 4,678 | +313.6 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 57,887 | 4,044 | +213.2 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,085 | 6,429 | +34.1 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,613 | 25,083 | +1.6 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,123 | 4,449 | +174.2 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,050 | 11,249 | +68.2 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,306 | 13,095 | +53.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,304 | 7,461 | +61.3 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,681 | 8,820 | +23.0 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,422 | 5,172 | +12.5 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,892 | 4,170 | +48.1 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,582 | 5,251 | +95.7 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,301 | 10,462 | +14.6 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,247 | 3,786 | +54.9 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,071 | 9,920 | +38.0 |
| [yetone/magpie](https://github.com/yetone/magpie) | 47,596 | 4,452 | +462.9 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,517 | 1,838 | +100.6 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,459 | 2,786 | +57.0 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,239 | 10,295 | +42.9 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,668 | 9,446 | +215.8 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,120 | 8,011 | +45.7 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 43,978 | 2,020 | +812.6 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,489 | 3,666 | +51.8 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,423 | 4,599 | +34.7 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,123 | 4,253 | +16.7 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,846 | 5,641 | +126.4 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,709 | 4,410 | +13.9 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,014 | 5,534 | +33.8 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,306 | 3,678 | +19.1 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,236 | 3,587 | +2.2 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,990 | 6,063 | +68.1 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,920 | 4,824 | +80.3 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,152 | 4,304 | +87.4 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,929 | 6,499 | +64.5 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,915 | 6,228 | +2.1 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,735 | 2,593 | +28.7 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,544 | 2,788 | +8.2 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,277 | 5,597 | +72.8 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,968 | 3,492 | +20.8 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,681 | 3,357 | +36.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,544 | 6,888 | +5.0 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,381 | 4,611 | +50.4 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 37,329 | 3,489 | +759.2 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 36,397 | 13,208 | +978.0 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,991 | 2,645 | — |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 35,805 | 2,450 | +67.5 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,370 | 4,538 | +251.1 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,783 | 3,655 | +19.9 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,719 | 9,128 | +13.5 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,263 | 2,593 | +85.4 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,921 | 2,331 | +24.3 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,733 | 5,089 | +14.2 |
| [decolua/9router](https://github.com/decolua/9router) | 33,350 | 6,553 | +38.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,118 | 3,018 | +14.5 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,111 | 3,912 | +137.9 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,083 | 3,322 | +69.5 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,905 | 3,026 | +100.4 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,720 | 2,039 | +16.6 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,934 | 4,533 | +25.3 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,443 | 3,090 | +23.5 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,864 | 2,759 | +20.3 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,283 | 4,383 | +105.1 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,164 | 3,338 | +107.0 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,805 | 2,663 | +5.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,397 | 2,675 | +141.2 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,372 | 1,359 | +7.3 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,148 | 2,739 | +13.3 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,964 | 3,089 | +10.7 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,740 | 2,160 | +255.5 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,684 | 2,665 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,475 | 2,353 | +15.8 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 27,863 | 3,717 | +451.6 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,093 | 3,134 | +98.3 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 26,844 | 1,401 | +270.3 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,752 | 4,069 | +6.1 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 26,573 | 1,976 | +240.4 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,235 | 3,586 | +182.7 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,137 | 3,264 | +23.7 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,705 | 1,127 | +2.7 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,363 | 2,627 | +62.0 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,746 | 2,526 | +12.3 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,672 | 2,318 | +19.0 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,602 | 831 | +21.0 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,194 | 2,424 | +34.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,627 | 3,610 | +21.0 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,496 | 1,708 | +2.1 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,450 | 2,659 | +26.0 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,057 | 2,913 | +6.4 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,849 | 3,145 | +1.2 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,288 | 1,958 | +47.3 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,883 | 2,610 | +36.5 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,703 | 1,647 | +57.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,622 | 1,985 | +7.6 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,317 | 715 | +80.8 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,984 | 1,222 | +5.3 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,892 | 8,589 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,797 | 2,897 | +10.9 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,520 | 1,951 | +150.7 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,443 | 1,934 | +14.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,071 | 1,741 | +4.5 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,973 | 1,560 | +14.6 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,393 | 4,435 | +28.8 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,357 | 2,339 | +185.2 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,331 | 1,808 | +29.5 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,312 | 2,284 | +2.3 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,650 | 2,577 | +19.8 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,563 | 1,830 | +9.6 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,464 | 1,754 | +1.9 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,414 | 2,564 | +11.2 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,348 | 1,566 | +39.2 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,169 | 1,779 | +3.9 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,538 | 1,847 | +55.8 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,192 | 1,802 | +7.1 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,146 | 1,255 | +16.4 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 15,903 | 1,357 | +396.1 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,796 | 8,618 | +14.1 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,471 | 1,595 | +5.9 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,927 | 3,263 | +0.1 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,672 | 1,113 | +2.0 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,660 | 1,178 | +110.2 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,346 | 3,014 | +28.6 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,316 | 2,927 | +21.4 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 14,114 | 1,923 | +67.5 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,084 | 997 | +7.2 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,810 | 1,480 | +1.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,769 | 625 | +6.7 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,249 | 1,888 | +46.8 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,618 | 1,145 | +9.2 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,071 | 937 | +10.6 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,967 | 2,187 | +108.3 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,938 | 1,482 | +6.6 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,888 | 3,220 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,755 | 1,052 | +19.2 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,462 | 1,037 | +19.4 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,324 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,217 | 5,627 | +2.3 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,167 | 1,847 | +25.0 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,165 | 1,493 | +48.5 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,078 | 1,807 | +0.8 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,036 | 824 | +25.1 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,642 | 1,807 | +17.3 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,434 | 834 | +3.6 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,383 | 907 | +3.2 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,363 | 7,616 | +0.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,354 | 749 | +20.8 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,196 | 1,114 | +3.0 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,986 | 356 | +6.0 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,752 | 724 | +1.0 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,228 | 1,134 | +17.1 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,951 | 917 | +0.9 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,892 | 324 | +78.4 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,764 | 849 | +0.9 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,649 | 625 | +37.9 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,631 | 757 | +10.6 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,589 | 561 | +17.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 650 | +0.5 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,339 | 897 | +5.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.4 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,900 | 731 | +88.7 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,579 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,523 | 651 | +11.1 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,342 | 1,071 | +180.2 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,261 | 570 | +3.6 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,185 | 602 | +2.0 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,103 | 2,442 | +1.5 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,918 | 384 | +2.9 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,901 | 475 | +3.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 653 | +0.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,652 | 254 | +1.9 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,483 | 939 | +3.7 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,471 | 294 | +9.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,328 | 503 | +9.9 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,261 | 609 | +0.3 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,062 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,649 | 479 | +136.0 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,311 | 433 | +36.1 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,279 | 519 | +64.7 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,227 | 1,032 | +6.4 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,139 | 470 | +1.7 |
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
