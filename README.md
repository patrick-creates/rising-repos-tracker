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

> Auto-updated daily — last refreshed 2026-12-07

| Metric | Value |
|---|---|
| Repos tracked | **251** (54 stalled 💤) |
| Total stars | **12,834,361** |
| Total forks | **1,848,497** |
| Fastest growing | **rea** ⚠️ (+1762.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 492,273 | +1762.7 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 162,735 | +1485.6 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 92,099 | +1420.3 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 33,979 | +1051.7 |
| 5 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 95,615 | +1026.3 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 492,273 | 118,748 | +1762.7 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,789 | 83,112 | +56.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 334,319 | 29,936 | +682.9 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 318,132 | 46,584 | +643.1 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 268,949 | 61,353 | +253.6 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 206,447 | 11,926 | +678.4 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 200,227 | 15,280 | +199.2 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,333 | 45,818 | +13.3 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,421 | 22,804 | +109.9 |
| [stablyai/orca](https://github.com/stablyai/orca) | 162,735 | 10,460 | +1485.6 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,576 | 25,695 | +65.7 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,459 | 23,286 | +82.4 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 160,361 | 16,870 | +467.4 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 159,682 | 10,405 | +239.0 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 158,093 | 15,211 | +478.2 |
| [github/spec-kit](https://github.com/github/spec-kit) | 154,315 | 13,859 | +200.7 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,476 | 25,249 | +44.3 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 126,701 | 8,608 | +510.0 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 125,401 | 7,363 | +243.9 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,019 | 67,582 | +64.3 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 123,966 | 13,904 | +718.2 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 123,415 | 7,533 | +610.4 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,121 | 10,661 | +263.5 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 120,186 | 20,047 | +277.2 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 118,027 | 10,682 | +273.1 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,412 | 12,548 | +167.1 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,409 | 13,872 | +120.8 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 105,122 | 7,208 | +360.0 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,393 | 25,834 | +63.0 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 96,993 | 9,243 | +556.5 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 95,615 | 2,736 | +1026.3 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,069 | 12,774 | +73.6 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 92,765 | 14,644 | +249.1 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 92,099 | 15,794 | +1420.3 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,590 | 14,247 | +43.2 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,188 | 11,146 | +95.5 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,028 | 5,758 | +107.9 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,985 | 58,313 | +1.4 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 87,130 | 15,907 | +210.3 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,495 | 16,406 | +73.5 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 86,104 | 11,798 | +271.6 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 83,077 | 9,798 | +65.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 82,023 | 14,799 | +158.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 81,999 | 7,811 | +95.1 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 81,816 | 7,552 | +497.5 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,673 | 6,450 | +87.3 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,401 | 12,964 | +46.5 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,189 | 10,119 | +74.0 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,627 | 8,823 | +24.9 |
| [usestrix/strix](https://github.com/usestrix/strix) | 79,471 | 9,267 | +176.1 |
| [blader/humanizer](https://github.com/blader/humanizer) | 77,967 | 6,153 | +405.4 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,713 | 13,122 | +24.1 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,611 | 5,256 | +80.1 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 76,606 | 59,700 | +297.8 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,923 | 23,801 | +158.4 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,234 | 12,213 | +108.9 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,354 | 5,907 | +19.7 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,724 | 6,907 | +32.3 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,157 | 13,419 | +4.6 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64,948 | 9,634 | +198.6 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,673 | 13,878 | +60.4 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,300 | 13,126 | +47.5 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,957 | 7,858 | +70.9 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 61,676 | 5,167 | +225.4 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,988 | 7,198 | +120.4 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,864 | 7,688 | +13.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,230 | 9,224 | +79.4 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,946 | 4,540 | +141.7 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,848 | 5,219 | +115.9 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,562 | 5,055 | +70.8 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 58,635 | 4,668 | +301.3 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 57,030 | 4,016 | +202.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,982 | 6,414 | +33.1 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,607 | 25,081 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 54,643 | 4,415 | +191.7 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,005 | 11,253 | +73.1 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,125 | 13,048 | +53.4 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,992 | 7,406 | +56.3 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,614 | 8,815 | +23.8 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,388 | 5,166 | +12.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,750 | 4,168 | +49.2 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,361 | 5,231 | +101.0 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,276 | 10,456 | +15.0 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,069 | 3,761 | +58.1 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,930 | 9,879 | +36.5 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,543 | 1,836 | +123.6 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,331 | 2,782 | +59.4 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,112 | 10,271 | +43.0 |
| [yetone/magpie](https://github.com/yetone/magpie) | 46,544 | 4,321 | +499.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,236 | 9,103 | +213.6 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,955 | 7,970 | +44.8 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,318 | 4,587 | +34.8 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,315 | 3,639 | +52.6 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,064 | 4,246 | +16.2 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,654 | 4,402 | +12.9 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,462 | 5,574 | +126.1 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,905 | 5,520 | +33.7 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,243 | 3,673 | +19.5 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,219 | 3,585 | +2.0 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,833 | 6,053 | +68.5 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,687 | 4,768 | +86.4 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 40,111 | 1,917 | +744.6 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,911 | 6,228 | +2.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,910 | 4,283 | +90.7 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,783 | 6,472 | +65.8 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,653 | 2,582 | +30.6 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,505 | 2,785 | +7.7 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,056 | 5,538 | +77.7 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,893 | 3,484 | +20.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,567 | 3,347 | +37.3 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,534 | 6,888 | +6.2 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,256 | 4,583 | +50.8 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 36,208 | 3,511 | +924.4 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,006 | 2,646 | — |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,039 | 4,459 | +263.1 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 35,011 | 2,420 | +45.9 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,695 | 3,651 | +20.4 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,680 | 9,129 | +12.7 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,016 | 2,576 | +86.0 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 33,979 | 12,286 | +1051.7 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,819 | 2,320 | +23.4 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,706 | 5,074 | +18.5 |
| [decolua/9router](https://github.com/decolua/9router) | 33,244 | 6,528 | +39.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,070 | 3,009 | +14.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,701 | 3,876 | +144.1 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,656 | 2,031 | +16.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,618 | 2,994 | +106.1 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 32,060 | 3,158 | +37.1 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,847 | 4,512 | +26.4 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,389 | 3,087 | +26.2 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,809 | 2,752 | +20.9 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,970 | 4,315 | +109.2 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,872 | 3,305 | +110.5 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,793 | 2,659 | +4.8 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,351 | 1,356 | +7.4 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,105 | 2,731 | +12.4 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,093 | 2,644 | +145.0 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,931 | 3,081 | +10.6 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,688 | 2,664 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,421 | 2,346 | +15.4 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,391 | 2,126 | +296.4 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,983 | 3,114 | +115.5 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,729 | 4,067 | +6.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 26,664 | 3,541 | +462.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,055 | 3,252 | +22.7 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 25,892 | 3,544 | +192.0 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 25,749 | 1,910 | +225.7 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,693 | 1,125 | +2.4 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 25,593 | 1,395 | +235.6 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,963 | 2,490 | +51.0 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,709 | 2,517 | +75.6 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,627 | 2,303 | +19.2 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,567 | 832 | +20.5 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,844 | 2,396 | +26.5 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,577 | 3,606 | +21.6 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,489 | 1,705 | +1.9 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,376 | 2,642 | +26.7 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,998 | 2,899 | +5.1 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,844 | 3,146 | +1.2 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,104 | 1,941 | +43.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,826 | 2,605 | +35.9 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,596 | 1,983 | +7.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,541 | 1,627 | +57.3 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,954 | 1,218 | +4.7 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,905 | 8,599 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,749 | 2,890 | +10.7 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,483 | 714 | +65.4 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,409 | 1,930 | +16.4 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,068 | 1,894 | +90.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,036 | 1,737 | +4.2 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,901 | 1,544 | +12.6 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,312 | 2,282 | +2.3 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,296 | 2,408 | +185.0 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,219 | 1,790 | +27.9 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,204 | 4,315 | +25.0 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,548 | 2,569 | +18.9 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,537 | 1,821 | +10.0 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,452 | 1,757 | +1.5 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,383 | 2,557 | +11.3 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,246 | 1,558 | +39.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,161 | 1,776 | +3.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,383 | 1,838 | +60.4 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,149 | 1,799 | +6.2 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,095 | 1,251 | +16.2 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,766 | 8,617 | +14.1 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,426 | 1,582 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,929 | 3,260 | +0.2 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 14,881 | 1,261 | +419.9 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,666 | 1,111 | +2.0 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,605 | 1,171 | +109.4 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,258 | 2,913 | +22.3 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,253 | 2,983 | +28.1 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,062 | 995 | +7.2 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,807 | 1,479 | +1.5 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,749 | 620 | +6.8 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,438 | 1,869 | +52.0 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,024 | 1,866 | +42.4 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,589 | 1,142 | +9.4 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,036 | 924 | +10.5 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,897 | 3,225 | +0.0 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,866 | 1,481 | +5.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,760 | 2,145 | +113.5 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,677 | 1,050 | +18.3 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,445 | 1,034 | +19.4 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,330 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,207 | 5,628 | +2.1 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,077 | 1,808 | +1.0 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,077 | 1,841 | +26.7 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,071 | 1,471 | +54.4 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,968 | 818 | +27.4 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,599 | 1,797 | +18.6 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,426 | 835 | +3.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,369 | 906 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,360 | 7,625 | +0.6 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,314 | 744 | +20.8 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,179 | 1,110 | +3.1 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,964 | 352 | +5.9 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,747 | 723 | +0.9 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,186 | 1,124 | +17.2 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,941 | 916 | +0.7 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,760 | 848 | +1.3 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,727 | 317 | +88.4 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,616 | 754 | +11.6 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,571 | 555 | +19.1 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 648 | +0.6 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,450 | 611 | +31.8 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,324 | 891 | +5.3 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,132 | 200 | +0.2 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,739 | 717 | +96.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,577 | 1,135 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,459 | 646 | +11.7 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,245 | 572 | +3.3 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,181 | 599 | +2.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,096 | 2,437 | +1.1 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,073 | 1,030 | +219.0 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,907 | 385 | +2.7 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,898 | 471 | +3.7 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,677 | 652 | +0.7 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,641 | 254 | +1.6 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,471 | 916 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,441 | 291 | +9.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,305 | 501 | +10.9 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,259 | 610 | +0.4 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,059 | 418 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,376 | 452 | +155.3 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,240 | 427 | +38.8 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,207 | 1,031 | +6.3 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,134 | 470 | +20.3 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,085 | 520 | +18.7 |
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
