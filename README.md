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

> Auto-updated daily — last refreshed 2026-12-09

| Metric | Value |
|---|---|
| Repos tracked | **251** (54 stalled 💤) |
| Total stars | **12,897,015** |
| Total forks | **1,855,892** |
| Fastest growing | **orca** (+1636.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 169,091 | +1636.7 |
| 2 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 494,555 | +1629.3 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 94,503 | +1401.3 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 35,551 | +992.7 |
| 5 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 96,427 | +978.3 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 494,555 | 119,111 | +1629.3 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,923 | 83,131 | +56.5 |
| [obra/superpowers](https://github.com/obra/superpowers) | 335,398 | 29,949 | +684.1 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 320,110 | 46,879 | +671.3 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 269,615 | 61,547 | +255.3 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 207,785 | 12,038 | +682.3 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 200,589 | 15,339 | +201.5 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,384 | 45,804 | +14.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,674 | 22,827 | +99.9 |
| [stablyai/orca](https://github.com/stablyai/orca) | 169,091 | 10,849 | +1636.7 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,735 | 25,726 | +66.1 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 161,649 | 16,974 | +481.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,649 | 23,299 | +81.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 160,165 | 10,426 | +238.7 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 159,019 | 15,319 | +473.0 |
| [github/spec-kit](https://github.com/github/spec-kit) | 154,759 | 13,890 | +195.1 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,591 | 25,261 | +44.4 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 127,547 | 8,660 | +507.3 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 125,796 | 7,383 | +242.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,131 | 67,658 | +63.8 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 125,123 | 14,058 | +648.8 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 124,501 | 7,573 | +597.1 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,337 | 10,680 | +237.5 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 120,684 | 20,156 | +272.6 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 119,024 | 10,777 | +284.2 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,691 | 12,569 | +164.5 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 106,775 | 7,392 | +394.2 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,645 | 13,880 | +115.1 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,561 | 25,952 | +65.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 97,892 | 9,351 | +548.8 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 96,427 | 2,766 | +978.3 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,231 | 12,784 | +73.4 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 94,503 | 16,128 | +1401.3 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 93,191 | 14,734 | +244.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,822 | 14,379 | +47.1 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,555 | 11,182 | +101.7 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,293 | 5,783 | +110.5 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,987 | 58,286 | +1.6 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 87,601 | 15,981 | +208.0 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 86,618 | 11,866 | +256.3 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,567 | 16,423 | +67.4 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 83,734 | 9,881 | +80.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 82,806 | 14,928 | +160.1 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 82,792 | 7,965 | +118.6 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 82,762 | 7,513 | +522.4 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,797 | 6,458 | +86.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,510 | 12,976 | +46.1 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,326 | 10,175 | +73.9 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,657 | 8,823 | +23.7 |
| [usestrix/strix](https://github.com/usestrix/strix) | 79,753 | 9,315 | +172.0 |
| [blader/humanizer](https://github.com/blader/humanizer) | 78,755 | 6,225 | +393.9 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,754 | 13,119 | +24.5 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,037 | 59,830 | +283.9 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,778 | 5,266 | +79.5 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,230 | 23,859 | +148.8 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,330 | 12,208 | +108.6 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,422 | 5,872 | +20.8 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,781 | 6,912 | +30.3 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,163 | 13,414 | +4.9 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 65,390 | 9,725 | +201.7 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,842 | 13,937 | +62.6 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,357 | 13,126 | +44.2 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 62,872 | 5,296 | +262.0 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,345 | 7,924 | +70.4 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,168 | 7,211 | +120.4 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,889 | 7,683 | +13.5 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,361 | 9,234 | +77.4 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,228 | 4,574 | +137.5 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,088 | 5,241 | +116.9 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,722 | 5,064 | +71.1 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,059 | 4,671 | +311.8 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 57,607 | 4,032 | +212.4 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,059 | 6,428 | +34.0 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,609 | 25,080 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 54,977 | 4,437 | +177.4 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,042 | 11,249 | +73.2 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,264 | 13,082 | +54.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,231 | 7,439 | +61.1 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,655 | 8,816 | +23.0 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,411 | 5,169 | +12.6 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,859 | 4,165 | +48.7 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,504 | 5,246 | +98.4 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,289 | 10,459 | +14.6 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,203 | 3,778 | +56.3 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,028 | 9,904 | +37.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,518 | 1,838 | +109.1 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,427 | 2,785 | +58.5 |
| [yetone/magpie](https://github.com/yetone/magpie) | 47,230 | 4,400 | +476.1 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,193 | 10,282 | +42.7 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,541 | 9,333 | +215.1 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,044 | 7,992 | +45.1 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,434 | 3,661 | +52.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,383 | 4,596 | +34.4 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,102 | 4,250 | +16.5 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42,738 | 5,632 | +127.6 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,693 | 4,409 | +13.6 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,973 | 5,528 | +33.8 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 41,630 | 1,984 | +745.9 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,285 | 3,677 | +19.2 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,234 | 3,586 | +2.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,938 | 6,061 | +68.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,824 | 4,805 | +81.8 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,072 | 4,298 | +87.4 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,913 | 6,229 | +2.1 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,885 | 6,495 | +64.6 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,708 | 2,588 | +29.2 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,538 | 2,788 | +8.2 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,199 | 5,578 | +74.2 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,944 | 3,487 | +21.0 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,632 | 3,355 | +36.6 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,542 | 6,889 | +5.8 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,326 | 4,603 | +50.0 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 36,971 | 3,461 | +803.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,993 | 2,643 | — |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 35,551 | 12,837 | +992.7 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 35,318 | 2,436 | +52.7 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,261 | 4,520 | +255.4 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,757 | 3,653 | +20.2 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,702 | 9,130 | +13.2 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,196 | 2,591 | +86.5 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,870 | 2,325 | +23.6 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,720 | 5,082 | +14.2 |
| [decolua/9router](https://github.com/decolua/9router) | 33,301 | 6,546 | +37.9 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,099 | 3,012 | +14.7 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,013 | 3,312 | +67.9 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,966 | 3,894 | +141.3 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,813 | 3,016 | +103.6 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,696 | 2,035 | +16.4 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,897 | 4,530 | +25.3 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,424 | 3,087 | +24.7 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,843 | 2,758 | +20.4 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,188 | 4,363 | +106.2 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,077 | 3,328 | +108.9 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,803 | 2,662 | +5.0 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,368 | 1,357 | +7.6 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,283 | 2,663 | +142.4 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,128 | 2,738 | +13.0 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,958 | 3,088 | +11.0 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,684 | 2,665 | — |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 28,642 | 2,153 | +285.0 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,458 | 2,349 | +15.8 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 27,475 | 3,659 | +455.6 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,061 | 3,131 | +103.4 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,749 | 4,069 | +6.3 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 26,701 | 1,394 | +268.3 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 26,378 | 1,953 | +245.4 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,147 | 3,578 | +187.7 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,108 | 3,256 | +23.3 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,705 | 1,127 | +2.8 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,261 | 2,613 | +59.4 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,739 | 2,524 | +15.0 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,661 | 2,316 | +19.4 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,589 | 831 | +20.8 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,879 | 2,400 | +25.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,606 | 3,610 | +20.9 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,494 | 1,709 | +2.0 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,424 | 2,652 | +26.2 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,006 | 2,903 | +4.9 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,846 | 3,146 | +1.3 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,229 | 1,956 | +46.2 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,866 | 2,607 | +36.3 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,652 | 1,642 | +57.7 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,619 | 1,985 | +7.7 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,089 | 716 | +81.5 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,971 | 1,220 | +5.0 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,900 | 8,591 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,780 | 2,894 | +10.8 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,431 | 1,932 | +15.4 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,381 | 1,925 | +156.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,061 | 1,740 | +4.4 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,946 | 1,542 | +13.9 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,352 | 2,335 | +185.4 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,347 | 4,415 | +28.5 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,314 | 2,283 | +2.4 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,287 | 1,803 | +28.6 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,633 | 2,574 | +19.7 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,557 | 1,827 | +9.9 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,460 | 1,754 | +1.8 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,403 | 2,560 | +11.2 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,331 | 1,563 | +40.1 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,165 | 1,777 | +3.9 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,488 | 1,842 | +56.8 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,177 | 1,799 | +6.8 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,134 | 1,257 | +16.6 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,787 | 8,618 | +14.0 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 15,618 | 1,328 | +408.4 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,455 | 1,586 | +5.4 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,924 | 3,263 | +0.0 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,670 | 1,113 | +2.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,644 | 1,174 | +110.2 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,322 | 3,005 | +28.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,301 | 2,923 | +21.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,080 | 996 | +7.4 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,810 | 1,480 | +1.3 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,764 | 1,893 | +58.4 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,762 | 624 | +6.8 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,194 | 1,881 | +46.2 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,607 | 1,145 | +9.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,062 | 934 | +10.8 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,902 | 1,483 | +5.7 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,900 | 2,167 | +110.6 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,891 | 3,220 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,737 | 1,051 | +19.2 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,459 | 1,037 | +19.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,325 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,211 | 5,629 | +2.1 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,138 | 1,482 | +50.8 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,130 | 1,847 | +25.9 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,076 | 1,807 | +0.7 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,013 | 823 | +26.2 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,632 | 1,803 | +18.1 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,432 | 834 | +3.6 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,380 | 907 | +3.3 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,362 | 7,616 | +0.8 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,348 | 746 | +21.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,193 | 1,112 | +3.1 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,982 | 355 | +6.1 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,751 | 724 | +1.0 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,221 | 1,130 | +17.2 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,948 | 917 | +0.9 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,834 | 319 | +80.7 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,761 | 849 | +0.9 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,625 | 755 | +11.1 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,587 | 559 | +18.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,505 | 619 | +31.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 650 | +0.5 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,330 | 893 | +5.0 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,134 | 200 | +0.3 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,820 | 726 | +89.3 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,579 | 1,134 | — |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,516 | 649 | +11.6 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,270 | 1,061 | +192.2 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,255 | 572 | +3.5 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,185 | 601 | +2.1 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,101 | 2,441 | +1.4 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,911 | 384 | +2.6 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,898 | 473 | +3.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 653 | +0.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,651 | 254 | +1.9 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,478 | 932 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,461 | 293 | +9.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,321 | 502 | +10.2 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 609 | +0.3 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,062 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,598 | 475 | +145.4 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,292 | 431 | +37.2 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,248 | 519 | +81.5 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,220 | 1,031 | +6.3 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,137 | 470 | +1.5 |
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
