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

> Auto-updated daily — last refreshed 2026-12-21

| Metric | Value |
|---|---|
| Repos tracked | **257** (58 stalled 💤) |
| Total stars | **13,336,713** |
| Total forks | **1,907,621** |
| Fastest growing | **freefall** (+6256.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 37,626 | +6256.7 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 201,122 | +2318.9 |
| 3 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 34,816 | +1931.6 |
| 4 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 68,239 | +1295.7 |
| 5 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 107,199 | +1279.9 |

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
| [morluto/rea](https://github.com/morluto/rea) | 506,280 | 120,867 | +1136.1 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,551 | 83,253 | +53.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 341,590 | 30,391 | +607.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 326,025 | 47,644 | +597.0 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275,069 | 62,887 | +332.0 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 217,534 | 12,825 | +716.8 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 203,249 | 15,629 | +196.8 |
| [stablyai/orca](https://github.com/stablyai/orca) | 201,122 | 13,038 | +2318.9 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,660 | 45,774 | +17.9 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,465 | 22,890 | +77.9 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 166,297 | 17,426 | +464.9 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,451 | 25,915 | +61.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 163,430 | 15,806 | +400.0 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 162,933 | 10,574 | +226.2 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,646 | 23,440 | +81.5 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,447 | 14,031 | +185.3 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,023 | 25,353 | +34.3 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 132,451 | 14,893 | +556.5 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 131,903 | 8,977 | +411.5 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 129,089 | 7,909 | +492.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 127,983 | 7,504 | +203.3 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,768 | 67,961 | +60.9 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,676 | 10,899 | +163.8 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 123,450 | 20,614 | +262.0 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 122,635 | 11,139 | +298.4 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,980 | 12,655 | +140.0 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 112,897 | 7,774 | +480.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 111,360 | 10,421 | +789.4 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,992 | 14,057 | +108.9 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 107,199 | 17,875 | +1279.9 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 100,480 | 2,928 | +589.6 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,257 | 26,558 | +65.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,995 | 12,917 | +68.2 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,909 | 14,679 | +163.3 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 95,366 | 15,236 | +201.7 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,577 | 5,897 | +107.2 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,444 | 11,283 | +96.1 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 90,135 | 12,344 | +269.7 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 89,797 | 16,280 | +192.8 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,985 | 58,172 | +0.0 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,809 | 16,463 | +28.9 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 86,355 | 7,832 | +488.0 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,862 | 9,981 | +88.9 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,857 | 7,949 | +165.7 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,799 | 15,140 | +135.8 |
| [blader/humanizer](https://github.com/blader/humanizer) | 83,126 | 6,631 | +376.1 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,418 | 6,547 | +72.6 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,000 | 10,460 | +67.3 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,884 | 13,001 | +39.6 |
| [usestrix/strix](https://github.com/usestrix/strix) | 81,455 | 9,560 | +152.7 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,951 | 8,845 | +22.8 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,611 | 13,211 | +45.0 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,884 | 60,257 | +142.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,524 | 5,310 | +70.8 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,722 | 24,163 | +127.6 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,983 | 12,225 | +89.9 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 74,627 | 7,225 | +178.2 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,615 | 5,866 | +19.2 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 68,239 | 2,585 | +1295.7 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 67,532 | 10,123 | +190.8 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,245 | 13,405 | +5.0 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,438 | 14,258 | +59.7 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,634 | 13,175 | +24.6 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,032 | 4,628 | +180.4 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,369 | 8,061 | +77.5 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,875 | 7,317 | +96.6 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,387 | 4,660 | +114.6 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,193 | 5,325 | +106.7 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,079 | 9,339 | +64.0 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,060 | 7,693 | +13.8 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,468 | 5,111 | +65.3 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,745 | 4,729 | +159.4 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,490 | 4,126 | +204.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,314 | 6,433 | +30.7 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,078 | 4,515 | +131.3 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,626 | 25,070 | +1.4 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,152 | 11,245 | +14.1 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,915 | 13,217 | +53.7 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 53,229 | 7,669 | +105.1 |
| [yetone/magpie](https://github.com/yetone/magpie) | 50,957 | 4,839 | +375.6 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,915 | 8,837 | +22.2 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,560 | 5,198 | +11.8 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,335 | 5,383 | +81.8 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,223 | 4,183 | +41.7 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 49,224 | 10,978 | +226.2 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,658 | 3,854 | +45.3 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,443 | 10,481 | +14.0 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,428 | 9,991 | +34.8 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 48,295 | 17,419 | +1032.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,053 | 2,782 | +53.0 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,863 | 10,443 | +48.3 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,446 | 1,850 | +28.4 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,596 | 8,133 | +45.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,998 | 4,649 | +41.1 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,925 | 3,742 | +45.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,917 | 5,830 | +115.0 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 43,540 | 2,870 | +306.3 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,270 | 4,253 | +16.2 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,831 | 4,437 | +12.4 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,309 | 5,619 | +29.8 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,761 | 2,753 | +86.2 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,639 | 4,980 | +69.0 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,411 | 3,683 | +14.1 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,367 | 6,073 | +59.5 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 41,309 | 6,660 | +89.0 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,299 | 3,601 | +3.5 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,662 | 4,376 | +67.9 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 40,078 | 3,676 | +492.4 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,921 | 6,229 | +1.8 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,778 | 5,713 | +61.3 |
| [google/langextract](https://github.com/google/langextract) | 39,756 | 2,803 | +13.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,157 | 3,517 | +19.3 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,615 | 3,381 | +18.2 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,941 | 4,668 | +48.4 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 37,626 | 6,345 | +6256.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,597 | 6,878 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,457 | 4,761 | +172.0 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,908 | 2,645 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,964 | 3,677 | +18.2 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,857 | 2,629 | +73.0 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,854 | 9,132 | +12.9 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 34,816 | 2,661 | +1931.6 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,192 | 2,355 | +23.1 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,172 | 3,073 | +102.7 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,856 | 5,105 | +10.2 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,685 | 3,277 | +82.5 |
| [decolua/9router](https://github.com/decolua/9router) | 33,591 | 6,548 | +29.9 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,305 | 3,994 | +79.2 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,241 | 3,031 | +11.5 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,851 | 2,053 | +14.2 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,140 | 4,579 | +21.5 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,578 | 3,110 | +16.3 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 31,523 | 4,224 | +404.9 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,097 | 4,576 | +86.3 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,038 | 2,779 | +17.5 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,979 | 3,433 | +99.7 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,214 | 2,780 | +102.8 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,810 | 2,638 | +2.6 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,426 | 1,362 | +4.9 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,380 | 2,208 | +116.5 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,262 | 2,773 | +14.0 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,066 | 3,100 | +10.0 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,707 | 2,371 | +17.9 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,678 | 2,662 | — |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,024 | 1,357 | +294.6 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,800 | 2,070 | +172.9 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,425 | 3,160 | +56.0 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,203 | 3,737 | +136.8 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,823 | 4,083 | +6.1 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,573 | 3,322 | +30.4 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,076 | 2,509 | +76.1 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,742 | 1,131 | +3.3 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,838 | 2,555 | +9.2 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,384 | 2,513 | +64.9 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,859 | 2,348 | +20.1 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,709 | 837 | +21.9 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 23,298 | 2,746 | +44.4 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,872 | 3,634 | +21.3 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,504 | 1,705 | +1.7 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,245 | 2,053 | +66.6 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,135 | 2,918 | +6.6 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,868 | 3,147 | +1.5 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,131 | 1,666 | +52.6 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,031 | 2,621 | +35.9 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,976 | 706 | +16.3 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,714 | 1,995 | +7.7 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,526 | 2,062 | +104.1 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,023 | 1,228 | +5.0 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,877 | 2,899 | +9.1 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,825 | 8,530 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,553 | 1,939 | +12.4 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,156 | 1,582 | +15.4 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,126 | 1,748 | +4.5 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,778 | 4,684 | +39.2 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,547 | 1,869 | +25.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,448 | 2,325 | +154.5 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,302 | 2,273 | +1.0 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,829 | 2,606 | +19.6 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,817 | 1,503 | +279.8 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,639 | 1,877 | +8.6 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,602 | 1,599 | +38.6 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,520 | 2,539 | +10.4 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,473 | 1,753 | +1.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,184 | 1,779 | +2.5 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,014 | 1,877 | +47.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,263 | 1,250 | +14.1 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,243 | 1,807 | +6.3 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,222 | 3,328 | +80.8 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,903 | 8,610 | +13.3 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,568 | 2,067 | +94.7 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,538 | 1,612 | +6.2 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,937 | 3,255 | +0.2 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,830 | 1,217 | +19.6 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,683 | 1,115 | +1.7 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,587 | 2,972 | +23.1 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,125 | 1,006 | +5.5 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 13,972 | 1,171 | +313.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,826 | 629 | +5.7 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,816 | 1,484 | +0.6 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,732 | 1,944 | +47.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,693 | 2,311 | +83.2 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,682 | 1,153 | +7.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,158 | 938 | +9.3 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,063 | 1,488 | +8.4 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,856 | 1,063 | +15.4 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,852 | 3,198 | — |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,476 | 1,043 | +16.7 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,364 | 1,573 | +33.8 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,318 | 1,875 | +20.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,257 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,242 | 5,622 | +2.5 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,188 | 1,318 | +70.8 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,175 | 839 | +18.1 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,081 | 1,800 | +0.5 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,823 | 2,798 | +37.6 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,731 | 1,827 | +12.5 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,460 | 832 | +3.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,408 | 755 | +19.4 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,400 | 907 | +2.6 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,378 | 7,607 | +1.0 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,259 | 1,117 | +3.8 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,066 | 366 | +6.7 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,030 | 1,281 | +142.0 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,751 | 724 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,561 | 697 | +55.6 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,319 | 1,146 | +15.9 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,189 | 352 | +51.5 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,954 | 919 | +1.1 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,889 | 746 | +157.3 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,729 | 849 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,688 | 766 | +8.6 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,634 | 570 | +8.4 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,577 | 812 | +78.0 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 653 | +0.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,367 | 895 | +4.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,140 | 200 | +0.5 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,859 | 1,169 | +110.4 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 7,791 | 676 | +16.0 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,129 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,300 | 575 | +3.7 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,156 | 2,449 | +3.2 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,103 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,940 | 389 | +3.0 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,914 | 475 | +1.4 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,737 | 567 | +116.6 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,677 | 255 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 651 | +0.1 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,521 | 986 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,474 | 308 | +6.1 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,398 | 503 | +8.0 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,264 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,470 | 443 | +27.6 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,293 | 493 | +14.9 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,277 | 1,035 | +5.4 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,166 | 474 | +2.3 |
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
