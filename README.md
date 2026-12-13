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

> Auto-updated daily — last refreshed 2026-12-13

| Metric | Value |
|---|---|
| Repos tracked | **251** (53 stalled 💤) |
| Total stars | **13,010,702** |
| Total forks | **1,869,889** |
| Fastest growing | **orca** (+1845.5/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 179,398 | +1845.5 |
| 2 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 498,290 | +1390.1 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 99,091 | +1363.7 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 40,085 | +1036.0 |
| 5 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 51,683 | +1007.7 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 498,290 | 119,727 | +1390.1 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,107 | 83,226 | +56.0 |
| [obra/superpowers](https://github.com/obra/superpowers) | 337,242 | 30,109 | +673.5 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 322,344 | 47,167 | +669.9 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 271,552 | 62,341 | +281.4 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 211,722 | 12,707 | +721.1 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 201,456 | 15,424 | +209.1 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,495 | 45,793 | +16.1 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,963 | 22,857 | +97.0 |
| [stablyai/orca](https://github.com/stablyai/orca) | 179,398 | 11,576 | +1845.5 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 163,281 | 17,148 | +478.5 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,983 | 25,788 | +63.2 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,974 | 23,332 | +81.0 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 160,928 | 10,471 | +225.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 160,549 | 15,483 | +450.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,421 | 13,944 | +193.1 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,741 | 25,290 | +43.2 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 128,935 | 8,747 | +474.4 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 126,880 | 14,258 | +575.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,547 | 7,403 | +231.8 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 126,073 | 7,686 | +559.3 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,338 | 67,765 | +63.2 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,797 | 10,744 | +202.6 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 121,524 | 20,314 | +266.1 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 120,045 | 10,881 | +285.7 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,138 | 12,598 | +155.6 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 109,535 | 7,566 | +447.4 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,277 | 13,969 | +102.3 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 101,825 | 9,664 | +604.4 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 99,091 | 16,769 | +1363.7 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,799 | 26,146 | +64.3 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 97,958 | 2,833 | +855.3 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,483 | 12,831 | +69.6 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 94,043 | 14,882 | +115.6 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 93,887 | 14,896 | +228.9 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,857 | 11,222 | +97.8 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,770 | 5,814 | +111.2 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,975 | 58,251 | +0.8 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,258 | 16,054 | +198.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 87,380 | 11,989 | +240.4 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,644 | 16,419 | +46.0 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,248 | 9,906 | +88.0 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 84,080 | 7,608 | +552.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 83,825 | 7,930 | +146.6 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,172 | 14,982 | +151.0 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,026 | 6,495 | +83.0 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,642 | 12,979 | +42.3 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,580 | 10,290 | +72.9 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,768 | 8,827 | +24.5 |
| [blader/humanizer](https://github.com/blader/humanizer) | 80,277 | 6,373 | +387.8 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,263 | 9,365 | +166.7 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,881 | 13,133 | +26.7 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,291 | 60,004 | +200.7 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,005 | 5,276 | +74.4 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,836 | 23,983 | +143.3 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,612 | 12,210 | +109.7 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,508 | 5,870 | +20.7 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,854 | 6,914 | +27.7 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,195 | 13,409 | +4.8 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,109 | 9,858 | +201.3 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,036 | 14,044 | +60.5 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,425 | 13,142 | +30.2 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,561 | 5,046 | +277.3 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,760 | 7,981 | +73.6 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,450 | 7,242 | +117.9 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,927 | 7,683 | +12.8 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,671 | 4,591 | +130.2 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,600 | 9,270 | +70.9 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,457 | 5,262 | +114.1 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,968 | 5,080 | +68.6 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,347 | 4,701 | +304.9 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 58,548 | 4,078 | +211.7 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,143 | 6,418 | +32.8 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,612 | 25,081 | +1.4 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,354 | 4,459 | +153.4 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,068 | 11,249 | +45.4 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,433 | 13,128 | +51.8 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 51,683 | 2,163 | +1007.7 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,451 | 7,492 | +60.5 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,738 | 8,825 | +22.5 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,459 | 5,179 | +11.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,977 | 4,160 | +46.0 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,809 | 5,289 | +90.0 |
| [yetone/magpie](https://github.com/yetone/magpie) | 48,387 | 4,540 | +414.9 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,367 | 3,805 | +51.0 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,330 | 10,469 | +13.9 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,168 | 9,942 | +36.1 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,585 | 2,785 | +52.9 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,504 | 1,841 | +77.8 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,370 | 10,325 | +43.0 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,005 | 9,727 | +217.5 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,274 | 8,043 | +45.9 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,618 | 3,682 | +48.2 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,549 | 4,611 | +36.1 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,158 | 4,249 | +16.0 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,118 | 5,686 | +121.0 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,739 | 4,416 | +13.9 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,093 | 5,565 | +32.6 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,343 | 3,678 | +17.9 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,252 | 3,589 | +2.6 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,088 | 6,053 | +66.5 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,088 | 4,870 | +72.2 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,299 | 4,319 | +85.0 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 40,113 | 2,701 | +38.2 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 40,085 | 14,623 | +1036.0 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,029 | 6,497 | +62.9 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,911 | 6,227 | +1.6 |
| [google/langextract](https://github.com/google/langextract) | 39,697 | 2,794 | +12.9 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,430 | 5,627 | +68.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,012 | 3,497 | +20.2 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 38,827 | 2,769 | +160.3 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,763 | 3,366 | +35.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 38,096 | 3,561 | +643.0 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,556 | 6,886 | +4.5 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,511 | 4,596 | +48.6 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,972 | 2,646 | — |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,705 | 4,591 | +227.3 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,839 | 3,659 | +19.3 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,769 | 9,137 | +14.0 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,423 | 2,604 | +80.5 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,020 | 2,337 | +25.5 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,763 | 5,089 | +13.7 |
| [decolua/9router](https://github.com/decolua/9router) | 33,415 | 6,545 | +35.2 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,303 | 3,269 | +74.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,217 | 3,936 | +119.6 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,156 | 3,020 | +13.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,133 | 3,013 | +94.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,755 | 2,038 | +15.5 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,983 | 4,549 | +24.0 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,495 | 3,101 | +21.0 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,910 | 2,767 | +19.1 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,529 | 4,448 | +98.9 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,411 | 3,369 | +103.1 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,809 | 2,639 | +4.4 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,627 | 2,705 | +128.1 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,377 | 1,363 | +6.3 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 29,312 | 3,891 | +456.4 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,170 | 2,741 | +13.1 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,990 | 3,092 | +10.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,934 | 2,171 | +196.1 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,684 | 2,666 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,549 | 2,354 | +17.1 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,161 | 3,141 | +90.7 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,130 | 1,408 | +270.6 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,033 | 2,016 | +220.3 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,764 | 4,071 | +5.8 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,519 | 3,637 | +177.9 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,200 | 3,279 | +23.6 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,709 | 1,131 | +2.5 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,646 | 2,516 | +68.2 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,764 | 2,538 | +9.2 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,729 | 2,522 | +50.2 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,723 | 2,322 | +19.2 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,624 | 831 | +21.0 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,681 | 3,615 | +20.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,569 | 2,666 | +27.4 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,497 | 1,706 | +1.8 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,073 | 2,915 | +6.0 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,849 | 3,146 | +1.1 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,479 | 1,972 | +50.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,925 | 2,614 | +35.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,812 | 1,652 | +56.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,657 | 1,992 | +8.2 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,599 | 715 | +65.4 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,991 | 1,223 | +5.2 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,873 | 8,568 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,828 | 2,899 | +10.7 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,817 | 1,985 | +124.8 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,471 | 1,937 | +13.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,101 | 1,746 | +5.1 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,037 | 1,805 | +15.7 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,530 | 4,521 | +32.1 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,404 | 1,826 | +28.8 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,375 | 2,342 | +184.9 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,304 | 2,279 | +1.7 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,695 | 2,584 | +19.7 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,587 | 1,842 | +9.3 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,477 | 1,754 | +2.3 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,446 | 2,541 | +11.2 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,393 | 1,574 | +37.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,174 | 1,781 | +3.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,670 | 1,858 | +53.4 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 16,507 | 1,408 | +351.2 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,214 | 1,804 | +7.2 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,164 | 1,258 | +14.8 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,825 | 8,617 | +13.4 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,502 | 1,604 | +6.6 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,927 | 3,260 | +0.2 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 14,739 | 1,973 | +81.7 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,710 | 1,189 | +62.6 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,668 | 1,113 | +1.5 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,447 | 3,041 | +29.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,363 | 2,934 | +21.0 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,095 | 1,001 | +6.5 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,813 | 1,481 | +1.1 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,784 | 629 | +6.4 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,455 | 1,897 | +47.8 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,629 | 1,147 | +8.2 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,161 | 2,221 | +99.3 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,094 | 939 | +10.1 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,982 | 1,486 | +7.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,873 | 3,215 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,784 | 1,054 | +18.0 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,470 | 1,038 | +18.4 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,318 | 719 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,216 | 1,515 | +39.8 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,214 | 5,628 | +1.8 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,188 | 1,850 | +22.3 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,078 | 1,806 | +0.9 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,069 | 826 | +23.2 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,663 | 1,813 | +14.9 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,437 | 831 | +3.4 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,393 | 907 | +3.3 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,367 | 7,612 | +0.8 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,364 | 748 | +20.3 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,224 | 1,116 | +3.5 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,002 | 360 | +5.8 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,752 | 724 | +0.8 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,251 | 1,134 | +16.2 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,056 | 654 | +52.5 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,998 | 332 | +68.5 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,951 | 917 | +0.8 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,767 | 850 | +0.8 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,646 | 757 | +10.1 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,592 | 563 | +12.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 651 | +0.4 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,351 | 898 | +5.0 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,135 | 200 | +0.3 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,135 | 751 | +87.2 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,601 | 661 | +12.7 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,579 | 1,134 | — |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,501 | 1,105 | +150.8 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,274 | 572 | +3.7 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,182 | 602 | +1.2 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,110 | 2,445 | +1.7 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,923 | 384 | +3.0 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,907 | 478 | +3.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 650 | +0.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,661 | 255 | +2.0 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,490 | 295 | +9.3 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,490 | 952 | +3.4 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,340 | 503 | +8.5 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,261 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,823 | 489 | +118.0 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,335 | 434 | +31.9 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,343 | 519 | +43.0 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,242 | 1,036 | +6.1 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,148 | 473 | +2.3 |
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
