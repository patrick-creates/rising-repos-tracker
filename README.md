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

> Auto-updated daily — last refreshed 2026-12-08

| Metric | Value |
|---|---|
| Repos tracked | **251** (54 stalled 💤) |
| Total stars | **12,864,958** |
| Total forks | **1,852,050** |
| Fastest growing | **rea** ⚠️ (+1704.4/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 493,405 | +1704.4 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 165,960 | +1568.3 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 93,266 | +1408.8 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 34,706 | +1011.1 |
| 5 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 96,023 | +1003.3 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 493,405 | 118,914 | +1704.4 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,862 | 83,119 | +56.2 |
| [obra/superpowers](https://github.com/obra/superpowers) | 334,890 | 29,903 | +684.4 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 319,250 | 46,754 | +661.1 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 269,234 | 61,420 | +254.0 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 207,092 | 11,975 | +682.3 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 200,390 | 15,304 | +200.1 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,363 | 45,812 | +14.2 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,535 | 22,816 | +105.2 |
| [stablyai/orca](https://github.com/stablyai/orca) | 165,960 | 10,659 | +1568.3 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,654 | 25,717 | +66.7 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 161,064 | 16,921 | +478.3 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,538 | 23,290 | +81.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 159,913 | 10,419 | +240.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 158,489 | 15,256 | +475.9 |
| [github/spec-kit](https://github.com/github/spec-kit) | 154,537 | 13,878 | +199.3 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,529 | 25,253 | +44.6 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 127,072 | 8,626 | +507.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 125,585 | 7,367 | +244.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,086 | 67,624 | +65.6 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 124,565 | 13,982 | +674.0 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 123,973 | 7,544 | +603.5 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,222 | 10,670 | +251.5 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 120,439 | 20,104 | +275.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 118,657 | 10,735 | +283.9 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,528 | 12,563 | +165.3 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,511 | 13,870 | +118.0 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 106,211 | 7,361 | +386.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,489 | 25,900 | +64.9 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 97,441 | 9,288 | +554.7 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 96,023 | 2,750 | +1003.3 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,144 | 12,779 | +73.8 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 93,266 | 15,949 | +1408.8 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 92,950 | 14,684 | +246.1 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,670 | 14,333 | +44.3 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,407 | 11,166 | +100.6 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,161 | 5,767 | +109.7 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,981 | 58,300 | +1.4 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 87,356 | 15,944 | +210.8 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,525 | 16,412 | +71.7 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 86,354 | 11,824 | +263.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 83,274 | 9,853 | +68.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 82,433 | 7,948 | +108.2 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 82,275 | 7,493 | +509.9 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 82,262 | 14,880 | +152.3 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,726 | 6,452 | +86.9 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,446 | 12,972 | +46.8 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,244 | 10,142 | +74.0 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,649 | 8,825 | +24.9 |
| [usestrix/strix](https://github.com/usestrix/strix) | 79,603 | 9,286 | +175.4 |
| [blader/humanizer](https://github.com/blader/humanizer) | 78,322 | 6,180 | +405.9 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,733 | 13,117 | +24.5 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 76,844 | 59,759 | +296.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,691 | 5,261 | +81.1 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,064 | 23,831 | +156.1 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,281 | 12,214 | +108.7 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,370 | 5,878 | +19.7 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,757 | 6,910 | +31.8 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,157 | 13,413 | +4.5 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 65,172 | 9,681 | +201.1 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,742 | 13,899 | +61.5 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,321 | 13,128 | +47.9 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 62,107 | 5,258 | +238.4 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,047 | 7,866 | +66.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,074 | 7,205 | +121.1 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,877 | 7,691 | +13.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,280 | 9,230 | +77.9 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,062 | 4,549 | +142.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,965 | 5,225 | +117.0 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,651 | 5,059 | +71.2 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 58,899 | 4,653 | +308.6 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 57,339 | 4,023 | +211.6 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,020 | 6,422 | +33.6 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,606 | 25,080 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 54,812 | 4,424 | +185.0 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,016 | 11,249 | +72.7 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,187 | 13,062 | +54.3 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,126 | 7,423 | +59.3 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,630 | 8,815 | +23.7 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,402 | 5,167 | +12.8 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,806 | 4,166 | +49.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,424 | 5,240 | +100.3 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,279 | 10,453 | +14.8 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,139 | 3,771 | +57.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,980 | 9,885 | +37.7 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,523 | 1,836 | +116.2 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,376 | 2,784 | +58.8 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,143 | 10,275 | +42.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 46,898 | 4,358 | +494.4 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,386 | 9,212 | +213.8 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,999 | 7,983 | +45.3 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,384 | 3,649 | +53.5 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,349 | 4,592 | +34.9 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,074 | 4,250 | +16.2 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,670 | 4,405 | +13.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,582 | 5,601 | +125.7 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,946 | 5,526 | +34.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,262 | 3,675 | +19.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,224 | 3,585 | +2.2 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,884 | 6,056 | +68.1 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 40,781 | 1,939 | +741.2 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,750 | 4,781 | +85.0 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,991 | 4,290 | +91.3 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,912 | 6,229 | +2.2 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,827 | 6,485 | +65.2 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,671 | 2,584 | +30.4 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,519 | 2,786 | +7.9 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,122 | 5,555 | +77.7 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,920 | 3,486 | +21.2 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,589 | 3,351 | +37.0 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,536 | 6,885 | +6.0 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,294 | 4,590 | +50.7 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 36,645 | 3,446 | +863.5 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,996 | 2,645 | — |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,149 | 4,491 | +259.4 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 35,116 | 2,425 | +48.2 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,725 | 3,653 | +20.6 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 34,706 | 12,546 | +1011.1 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,689 | 9,127 | +12.8 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,089 | 2,584 | +85.1 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,844 | 2,323 | +23.7 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,713 | 5,077 | +15.4 |
| [decolua/9router](https://github.com/decolua/9router) | 33,272 | 6,532 | +39.1 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,081 | 3,011 | +14.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,825 | 3,882 | +142.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,704 | 3,003 | +105.5 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,676 | 2,033 | +16.7 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 32,642 | 3,291 | +56.0 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,864 | 4,515 | +25.8 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,404 | 3,087 | +25.6 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,823 | 2,755 | +20.8 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,072 | 4,333 | +108.2 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,958 | 3,318 | +109.6 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,797 | 2,660 | +5.0 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,360 | 1,356 | +7.5 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,185 | 2,654 | +144.3 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,116 | 2,736 | +12.4 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,946 | 3,084 | +11.0 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,684 | 2,664 | — |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,499 | 2,138 | +289.9 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,433 | 2,347 | +15.1 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 27,048 | 3,597 | +457.5 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,018 | 3,123 | +113.5 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,743 | 4,067 | +6.4 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 26,135 | 1,945 | +245.8 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 26,115 | 1,396 | +250.4 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,076 | 3,252 | +22.8 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,022 | 3,564 | +189.9 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,700 | 1,127 | +2.7 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,128 | 2,594 | +55.8 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,727 | 2,520 | +18.0 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,638 | 2,310 | +19.4 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,576 | 831 | +20.5 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,868 | 2,398 | +27.0 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,593 | 3,609 | +21.4 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,495 | 1,706 | +2.1 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,391 | 2,650 | +26.1 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,001 | 2,900 | +5.1 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,844 | 3,143 | +1.3 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,164 | 1,947 | +44.9 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,840 | 2,608 | +35.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,608 | 1,983 | +7.6 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,585 | 1,632 | +57.4 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,961 | 1,217 | +4.8 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,901 | 8,594 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,762 | 2,894 | +10.7 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,759 | 714 | +72.9 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,417 | 1,931 | +15.5 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,189 | 1,909 | +121.0 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,050 | 1,738 | +4.3 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,921 | 1,540 | +13.1 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,330 | 2,359 | +185.6 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,311 | 2,281 | +2.3 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,252 | 1,797 | +28.2 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,243 | 4,347 | +26.0 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,601 | 2,573 | +19.5 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,548 | 1,823 | +9.9 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,459 | 1,754 | +1.9 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,392 | 2,559 | +11.3 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,289 | 1,560 | +39.9 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,165 | 1,776 | +3.9 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,435 | 1,841 | +59.1 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,158 | 1,800 | +6.5 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,115 | 1,255 | +16.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,771 | 8,617 | +13.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,429 | 1,583 | +4.6 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 15,181 | 1,295 | +404.9 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,925 | 3,261 | +0.1 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,671 | 1,111 | +2.2 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,623 | 1,174 | +109.8 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,290 | 2,995 | +28.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,274 | 2,915 | +21.6 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,074 | 996 | +7.4 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,807 | 1,478 | +1.4 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,757 | 622 | +6.9 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,508 | 1,874 | +52.4 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,153 | 1,873 | +45.9 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,601 | 1,143 | +9.4 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,049 | 931 | +10.7 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,897 | 3,222 | — |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,874 | 1,481 | +5.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,835 | 2,152 | +112.1 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,707 | 1,052 | +18.9 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,450 | 1,035 | +19.4 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,329 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,207 | 5,627 | +2.1 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,104 | 1,475 | +53.7 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,101 | 1,847 | +26.6 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,077 | 1,807 | +0.9 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,996 | 821 | +27.4 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,612 | 1,798 | +17.9 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,428 | 834 | +3.6 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,374 | 906 | +3.1 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,360 | 7,622 | +0.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,331 | 746 | +20.9 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,186 | 1,111 | +3.3 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,974 | 353 | +6.0 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,750 | 723 | +1.0 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,206 | 1,127 | +17.2 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,945 | 916 | +0.8 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,784 | 317 | +84.5 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,761 | 848 | +1.2 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,621 | 754 | +11.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,576 | 556 | +18.7 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,478 | 614 | +31.5 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 649 | +0.5 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,328 | 892 | +5.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,132 | 200 | +0.2 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,766 | 718 | +91.6 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,578 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,490 | 647 | +11.8 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,243 | 572 | +3.2 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,184 | 600 | +2.5 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,179 | 1,041 | +204.9 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,097 | 2,439 | +1.1 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,909 | 384 | +2.6 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,898 | 471 | +3.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 653 | +0.4 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,648 | 254 | +1.9 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,472 | 920 | +3.3 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,451 | 290 | +9.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,312 | 502 | +10.4 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 609 | +0.4 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 418 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,470 | 465 | +147.6 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,263 | 428 | +37.7 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,213 | 1,031 | +6.3 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,204 | 519 | +119.0 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,134 | 470 | — |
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
