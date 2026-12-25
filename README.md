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

> Auto-updated daily — last refreshed 2026-12-25

| Metric | Value |
|---|---|
| Repos tracked | **257** (64 stalled 💤) |
| Total stars | **13,457,017** |
| Total forks | **1,921,176** |
| Fastest growing | **orca** (+2501.3/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 212,572 | +2501.3 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 76,496 | +1489.1 |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 43,262 | +1409.0 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 111,604 | +1086.5 |
| 5 | [morluto/rea](https://github.com/morluto/rea) | 510,377 | +1077.2 |

### 🆕 Recently added

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — added 2026-12-21 — The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) — added 2026-12-21 — A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server
- [superdesigndev/treg](https://github.com/superdesigndev/treg) — added 2026-12-21 — OpenRouter for agent tools. Join community here: https://discord.gg/6mQYYfFMAn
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
    tests_yml["Tests<br/><i>manual</i>"]:::workflow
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
| `tests.yml` | Manual | Tests |

> All workflows commit results directly back to the repo. Schedules are best-effort — GitHub Actions cron can drift by a few minutes.
<!-- AUTOGEN-WORKFLOWS-END -->

<!-- AUTOGEN-REPOS-START -->
## 📋 All tracked repos

| Repo | Stars | Forks | Stars/day (30d) |
|---|---:|---:|---:|
| [morluto/rea](https://github.com/morluto/rea) | 510,377 | 121,381 | +1077.2 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,782 | 83,294 | +53.1 |
| [obra/superpowers](https://github.com/obra/superpowers) | 343,520 | 30,422 | +571.9 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 328,457 | 47,891 | +597.1 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 276,105 | 63,339 | +335.5 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 219,526 | 12,998 | +699.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 212,572 | 13,805 | +2501.3 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 204,340 | 15,714 | +197.7 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,723 | 45,757 | +18.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,455 | 22,948 | +98.5 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 171,078 | 17,804 | +567.2 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 164,816 | 15,933 | +386.1 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 163,985 | 10,620 | +229.0 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,698 | 25,978 | +60.3 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,036 | 23,470 | +83.5 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,892 | 14,056 | +184.5 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,176 | 25,387 | +39.9 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 135,454 | 15,180 | +575.1 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 133,430 | 9,073 | +400.5 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 130,786 | 8,002 | +470.0 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,682 | 7,532 | +196.9 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,964 | 68,076 | +59.6 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 124,281 | 20,754 | +244.1 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,088 | 10,961 | +146.3 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 123,550 | 11,247 | +296.4 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 114,002 | 7,830 | +472.6 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 113,630 | 10,747 | +788.5 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,496 | 12,689 | +135.0 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 111,604 | 18,433 | +1086.5 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,422 | 14,214 | +176.2 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 101,725 | 2,985 | +492.2 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,563 | 26,803 | +67.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,337 | 12,972 | +67.3 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 96,273 | 15,417 | +200.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,176 | 14,736 | +166.8 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,120 | 5,923 | +110.7 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,985 | 11,347 | +101.5 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 90,979 | 12,454 | +257.1 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90,557 | 16,360 | +193.0 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,982 | 58,121 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 87,483 | 7,782 | +420.9 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,915 | 16,497 | +26.0 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,187 | 10,003 | +92.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,161 | 7,995 | +164.4 |
| [blader/humanizer](https://github.com/blader/humanizer) | 84,323 | 6,717 | +361.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,108 | 15,211 | +133.2 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,575 | 6,564 | +57.8 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,222 | 10,543 | +64.7 |
| [usestrix/strix](https://github.com/usestrix/strix) | 82,122 | 9,640 | +152.8 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,021 | 13,008 | +37.8 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,012 | 8,840 | +21.6 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,739 | 60,402 | +140.1 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,710 | 13,232 | +40.7 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,821 | 5,316 | +70.4 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,073 | 24,197 | +121.0 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 76,496 | 3,162 | +1489.1 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 75,801 | 7,331 | +213.3 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,271 | 12,225 | +88.0 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,635 | 5,859 | +17.6 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 68,387 | 10,251 | +193.6 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,246 | 13,402 | +4.7 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,926 | 14,401 | +67.6 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,739 | 13,183 | +23.8 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,686 | 4,587 | +178.9 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,689 | 8,099 | +79.7 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,179 | 7,366 | +75.0 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,779 | 4,683 | +108.0 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,703 | 5,368 | +108.4 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,287 | 9,387 | +61.2 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,143 | 7,709 | +15.0 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 61,082 | 4,721 | +160.2 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,718 | 5,130 | +64.6 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,885 | 4,150 | +205.1 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,439 | 6,451 | +30.7 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,432 | 4,540 | +120.6 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,623 | 25,064 | +0.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,003 | 7,866 | +156.4 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,526 | 11,293 | +23.7 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,210 | 13,270 | +56.3 |
| [yetone/magpie](https://github.com/yetone/magpie) | 52,168 | 4,982 | +358.8 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 52,058 | 18,791 | +1017.6 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,993 | 8,853 | +22.5 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,604 | 5,205 | +11.6 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,581 | 5,435 | +80.1 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,371 | 4,187 | +40.3 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 49,879 | 11,365 | +224.3 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,819 | 3,877 | +44.2 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,588 | 10,020 | +35.7 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,498 | 10,502 | +14.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,314 | 2,782 | +53.2 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,134 | 10,513 | +50.4 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,336 | 1,858 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,785 | 8,163 | +45.9 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44,421 | 2,924 | +331.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,380 | 5,895 | +116.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,105 | 4,661 | +40.8 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,089 | 3,766 | +44.2 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 43,623 | 6,858 | +157.8 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,331 | 4,249 | +16.2 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 43,262 | 7,206 | +1409.0 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,861 | 4,449 | +10.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,420 | 5,637 | +28.9 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,962 | 5,051 | +69.9 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,948 | 2,770 | +88.1 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,503 | 6,067 | +57.7 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,428 | 3,686 | +12.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,319 | 3,612 | +3.8 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,880 | 4,399 | +62.1 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 40,839 | 3,536 | +444.1 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,024 | 5,760 | +60.5 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,921 | 6,222 | +1.0 |
| [google/langextract](https://github.com/google/langextract) | 39,781 | 2,810 | +14.0 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,238 | 3,524 | +19.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,738 | 3,388 | +18.1 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,154 | 4,718 | +47.0 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 37,958 | 2,917 | +785.5 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,622 | 6,878 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,829 | 4,823 | +149.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,864 | 2,642 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,102 | 2,649 | +73.3 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,027 | 3,680 | +17.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,882 | 9,130 | +11.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,595 | 3,094 | +105.8 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,328 | 2,362 | +25.2 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,909 | 5,122 | +9.9 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,804 | 3,292 | +84.1 |
| [decolua/9router](https://github.com/decolua/9router) | 33,671 | 6,566 | +27.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,505 | 4,022 | +67.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,295 | 3,042 | +11.6 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 33,194 | 4,390 | +407.2 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,932 | 2,065 | +15.3 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,244 | 4,592 | +22.1 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,669 | 3,125 | +16.5 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,409 | 4,618 | +84.4 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,152 | 3,442 | +85.0 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,116 | 2,795 | +17.7 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,586 | 2,811 | +98.6 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,812 | 2,637 | +1.9 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,562 | 2,224 | +98.3 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,441 | 1,361 | +4.7 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,318 | 2,787 | +11.9 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,081 | 3,090 | +8.9 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,793 | 2,374 | +18.8 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,675 | 2,664 | — |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,233 | 2,108 | +162.6 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,995 | 1,353 | +217.6 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,655 | 3,799 | +120.5 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,535 | 3,173 | +48.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,863 | 3,368 | +37.2 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,843 | 4,079 | +6.0 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,272 | 2,535 | +77.6 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,770 | 1,132 | +3.8 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,881 | 2,556 | +9.6 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,666 | 2,544 | +70.9 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,039 | 2,802 | +66.7 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,898 | 2,364 | +18.8 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,751 | 840 | +10.7 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,942 | 3,635 | +20.7 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,687 | 2,088 | +74.2 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,500 | 1,703 | +1.2 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,178 | 2,915 | +7.5 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,869 | 3,144 | +1.5 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,312 | 1,685 | +47.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,070 | 2,623 | +35.8 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,904 | 2,103 | +102.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,738 | 2,000 | +7.4 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,025 | 1,228 | +4.4 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,903 | 2,901 | +9.2 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,803 | 8,512 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,578 | 1,944 | +11.3 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,211 | 1,585 | +15.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,180 | 1,752 | +6.0 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,089 | 681 | — |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,982 | 4,805 | +45.8 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,617 | 1,884 | +23.3 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,456 | 2,215 | +101.6 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,339 | 1,542 | +255.9 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,294 | 2,274 | +0.5 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,928 | 2,621 | +20.0 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,708 | 1,608 | +35.4 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,668 | 1,899 | +8.0 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,559 | 2,529 | +10.2 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,477 | 1,752 | +1.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,182 | 1,780 | +1.7 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,132 | 1,891 | +44.3 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,792 | 3,403 | +96.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,280 | 1,248 | +12.3 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,269 | 1,804 | +6.2 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,922 | 8,597 | +12.2 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,910 | 2,114 | +99.2 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,550 | 1,615 | +6.2 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,946 | 3,252 | +0.5 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,886 | 1,240 | +17.7 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,689 | 1,115 | +1.7 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,660 | 2,988 | +22.5 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,604 | 1,236 | +256.6 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,180 | 1,018 | +5.9 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,003 | 1,972 | +50.5 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,839 | 634 | +4.9 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,798 | 1,487 | +0.0 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,936 | 2,366 | +76.8 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,703 | 1,151 | +6.5 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,185 | 947 | +9.2 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,139 | 1,501 | +10.8 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,879 | 1,069 | +13.1 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,839 | 3,190 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,561 | 1,622 | +31.3 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,479 | 1,045 | +16.7 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,363 | 1,883 | +19.6 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,292 | 1,352 | +26.0 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,255 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,250 | 5,626 | +2.5 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,233 | 846 | +17.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,086 | 1,801 | +0.6 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 11,074 | 2,866 | +46.7 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,779 | 1,830 | +12.4 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,470 | 833 | +2.9 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,424 | 756 | +16.9 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,414 | 906 | +2.6 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,377 | 7,600 | +1.1 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,350 | 1,324 | +119.5 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,272 | 1,120 | +3.9 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,089 | 370 | +6.2 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,753 | 723 | +0.5 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,699 | 710 | +53.1 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 9,533 | 786 | +158.6 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,350 | 1,152 | +15.6 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,271 | 358 | +46.5 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,959 | 919 | +1.0 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,728 | 849 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,713 | 776 | +6.5 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,688 | 822 | +62.6 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,640 | 569 | +6.6 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,462 | 653 | +0.2 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,380 | 897 | +4.1 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,135 | 197 | +0.3 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,034 | 695 | +22.3 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,026 | 1,209 | +99.4 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,128 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,313 | 576 | +3.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,197 | 2,453 | +4.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,106 | 597 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,942 | 392 | +2.7 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,926 | 475 | +1.6 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,924 | 599 | +105.4 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,680 | 256 | +1.9 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,676 | 651 | +0.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,534 | 1,011 | +3.5 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,487 | 314 | +5.5 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,412 | 504 | +7.3 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 608 | +0.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,063 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,532 | 457 | +25.0 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,289 | 1,039 | +5.0 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,241 | 494 | +8.7 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,171 | 475 | +2.1 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 84 | 4 | — |
<!-- AUTOGEN-REPOS-END -->

---

## What it does

- Collects daily snapshots of stars, forks, watchers and open issues for every tracked repo
- Discovers new trending repos automatically every Monday using the GitHub Search API
- Shows each repo's GitHub description and topics in the dashboard, refreshed with every daily snapshot
- Writes a weekly report every Monday to [`reports/`](./reports/README.md): top 10 by stars gained, top 10 by growth rate, newly tracked repos; unusual jumps (over 50% in a week or 25% in a day) are marked ⚠️
- Fails the run when no repo could be collected (bad token, no network), and checks the live dashboard layout at 1440, 1024, 768 and 390 px after each collect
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
