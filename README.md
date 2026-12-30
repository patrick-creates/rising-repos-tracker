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

> Auto-updated daily — last refreshed 2026-12-30

| Metric | Value |
|---|---|
| Repos tracked | **260** (71 stalled 💤) |
| Total stars | **13,666,225** |
| Total forks | **1,944,669** |
| Fastest growing | **blood** ⚠️ (+3771.0/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 26,177 | +3771.0 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 224,933 | +2599.2 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 85,532 | +1681.1 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 117,813 | +1100.4 |
| 5 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 47,413 | +1087.4 |

### 🆕 Recently added

- [anomalyco/blood](https://github.com/anomalyco/blood) — added 2026-12-28 — A stupidly fast language for building anything.
- [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) — added 2026-12-28 — f*ck_data_brokers.py is a free, open-source Python script that sends opt-out and deletion requests to data brokers on your behalf.
- [yc-software/qm](https://github.com/yc-software/qm) — added 2026-12-28 — Multiplayer agent harness for teams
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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 516,568 | 122,161 | +1070.3 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 397,087 | 83,316 | +53.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 345,839 | 30,646 | +510.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 331,977 | 48,289 | +617.3 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 277,891 | 63,890 | +356.1 |
| [stablyai/orca](https://github.com/stablyai/orca) | 224,933 | 14,702 | +2599.2 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 222,311 | 13,250 | +674.7 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 205,504 | 15,858 | +213.2 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,826 | 45,752 | +19.9 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,836 | 22,976 | +96.2 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 176,266 | 18,222 | +666.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 166,884 | 16,123 | +384.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 165,220 | 10,690 | +233.6 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,980 | 26,066 | +60.5 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,517 | 23,527 | +87.9 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,627 | 14,128 | +151.1 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,358 | 25,415 | +39.0 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 138,137 | 15,493 | +578.4 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 135,266 | 9,204 | +392.4 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 133,545 | 8,176 | +471.0 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 131,004 | 11,744 | +495.3 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,551 | 7,598 | +188.1 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,262 | 68,284 | +55.4 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 125,541 | 20,908 | +237.5 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,618 | 11,056 | +126.6 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 117,813 | 19,190 | +1100.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 116,726 | 11,333 | +784.6 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 115,709 | 7,954 | +466.6 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 114,104 | 12,733 | +125.0 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,861 | 14,265 | +175.3 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 103,300 | 3,044 | +398.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,889 | 27,043 | +66.0 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 97,900 | 15,736 | +216.5 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,708 | 13,046 | +69.8 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,521 | 14,786 | +172.1 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 92,003 | 12,596 | +249.8 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,807 | 5,974 | +116.8 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 91,683 | 16,507 | +199.3 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,458 | 11,385 | +105.9 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,964 | 58,042 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 88,934 | 7,910 | +364.1 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 87,014 | 16,519 | +24.2 |
| [blader/humanizer](https://github.com/blader/humanizer) | 85,951 | 6,844 | +354.1 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,824 | 8,062 | +175.9 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,681 | 10,069 | +99.5 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 85,532 | 3,536 | +1681.1 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,693 | 15,326 | +115.2 |
| [usestrix/strix](https://github.com/usestrix/strix) | 83,392 | 9,898 | +167.0 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,794 | 6,595 | +53.3 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,503 | 10,663 | +60.4 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,185 | 13,030 | +35.9 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,101 | 8,846 | +21.0 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,983 | 60,483 | +116.5 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,845 | 13,260 | +42.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 78,095 | 5,327 | +67.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,409 | 24,226 | +113.2 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 77,029 | 7,405 | +249.8 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,651 | 12,253 | +62.1 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,672 | 5,863 | +14.8 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 69,615 | 10,447 | +201.5 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,282 | 13,401 | +4.7 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,409 | 14,566 | +74.3 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 65,002 | 4,624 | +169.3 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,876 | 13,202 | +24.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 64,111 | 8,152 | +84.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,568 | 7,417 | +71.4 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,368 | 4,852 | +165.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 62,214 | 5,421 | +105.1 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,205 | 4,718 | +102.6 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,534 | 9,413 | +58.9 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,195 | 7,728 | +14.4 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 61,085 | 5,155 | +66.2 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,281 | 4,177 | +166.9 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 59,087 | 21,213 | +1082.3 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,901 | 4,568 | +108.1 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,580 | 6,480 | +29.4 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,964 | 8,029 | +178.7 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,631 | 25,054 | +0.9 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,603 | 11,300 | +23.6 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,442 | 13,324 | +55.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 53,601 | 5,147 | +331.8 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,085 | 8,872 | +20.8 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,947 | 5,520 | +73.0 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,649 | 5,229 | +10.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,487 | 4,208 | +37.1 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,443 | 11,623 | +213.8 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 49,011 | 3,927 | +41.2 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,763 | 10,052 | +35.7 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,609 | 10,531 | +15.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,535 | 2,786 | +50.9 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,398 | 10,576 | +52.3 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 47,413 | 7,747 | +1087.4 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,306 | 1,868 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 47,018 | 8,218 | +46.6 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 45,280 | 2,977 | +355.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 45,139 | 6,034 | +119.9 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 44,949 | 7,001 | +186.2 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,299 | 3,814 | +41.2 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,274 | 4,694 | +39.7 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,390 | 4,250 | +14.3 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,905 | 4,459 | +11.1 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,559 | 5,680 | +28.9 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 42,259 | 3,238 | +827.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,242 | 5,116 | +67.5 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,147 | 2,789 | +88.1 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,669 | 6,073 | +51.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,473 | 3,696 | +11.4 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,325 | 3,581 | +386.3 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,317 | 4,438 | +65.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,310 | 3,626 | +3.0 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,298 | 5,820 | +59.6 |
| [google/langextract](https://github.com/google/langextract) | 40,135 | 2,849 | +24.2 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,922 | 6,223 | +0.7 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,342 | 3,533 | +18.3 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,829 | 3,395 | +16.2 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,374 | 4,753 | +46.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,640 | 6,878 | +5.0 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,306 | 4,903 | +126.8 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,819 | 2,647 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,307 | 2,664 | +67.1 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 35,227 | 3,157 | +109.5 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,092 | 3,681 | +16.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,909 | 9,128 | +10.3 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 34,591 | 4,594 | +381.2 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,385 | 2,369 | +22.9 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,966 | 3,323 | +82.3 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,948 | 5,140 | +9.9 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,853 | 4,061 | +63.8 |
| [decolua/9router](https://github.com/decolua/9router) | 33,773 | 6,591 | +25.0 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,332 | 3,062 | +11.3 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,970 | 2,070 | +13.0 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,316 | 4,605 | +20.7 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,777 | 4,665 | +81.7 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,750 | 3,147 | +15.7 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,477 | 3,468 | +73.5 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 31,211 | 2,876 | +97.3 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,197 | 2,808 | +16.8 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,833 | 2,636 | +1.8 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,750 | 2,238 | +74.8 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,458 | 1,368 | +4.2 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,348 | 2,800 | +10.9 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,113 | 3,095 | +8.4 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,875 | 2,386 | +18.9 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,705 | 2,158 | +151.2 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,675 | 2,670 | — |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 28,194 | 3,897 | +112.9 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,081 | 1,357 | +171.9 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,682 | 3,192 | +37.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 27,101 | 3,397 | +40.0 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,876 | 4,084 | +5.9 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,588 | 2,579 | +82.9 |
| [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 26,177 | 1,238 | +3771.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,789 | 1,134 | +3.8 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,978 | 2,564 | +75.6 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,929 | 2,568 | +9.6 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,282 | 2,847 | +70.2 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,984 | 2,382 | +16.7 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,776 | 839 | +8.7 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 23,033 | 2,128 | +75.6 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 23,016 | 3,649 | +19.3 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,497 | 1,705 | +0.8 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,206 | 2,915 | +8.0 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,877 | 3,143 | +1.3 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 21,742 | 2,189 | +116.3 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,513 | 1,698 | +44.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,159 | 2,630 | +20.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,761 | 2,006 | +7.0 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,030 | 1,228 | +4.0 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,943 | 2,902 | +8.9 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,772 | 8,479 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,628 | 1,947 | +10.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,387 | 1,776 | +12.4 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,323 | 5,045 | +50.3 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,291 | 687 | — |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,257 | 1,597 | +14.8 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,838 | 1,587 | +229.9 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,699 | 1,914 | +22.4 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,469 | 2,216 | +51.3 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,290 | 2,270 | — |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,133 | 2,647 | +24.6 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,774 | 1,624 | +26.0 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,710 | 1,925 | +7.9 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,595 | 2,530 | +9.9 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,488 | 1,748 | +1.8 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17,413 | 3,514 | +113.3 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,287 | 1,898 | +41.1 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,175 | 1,778 | +1.1 |
| [yc-software/qm](https://github.com/yc-software/qm) | 16,742 | 2,081 | +7.0 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) 💤 | 16,305 | 1,248 | +9.6 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,298 | 1,803 | +6.2 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,214 | 2,157 | +101.1 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) 💤 | 15,951 | 8,595 | +9.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,579 | 1,628 | +6.1 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 15,330 | 1,319 | +221.8 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,948 | 3,248 | +0.5 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,944 | 1,272 | +15.0 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,745 | 3,000 | +21.2 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,700 | 1,114 | +1.8 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 14,503 | 1,013 | +429.0 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,237 | 1,026 | +6.8 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,122 | 1,982 | +48.2 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,850 | 641 | +4.5 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,810 | 1,488 | +0.4 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,281 | 2,420 | +74.8 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 13,264 | 3,379 | +169.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,730 | 1,159 | +6.2 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,221 | 965 | +9.1 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,183 | 1,510 | +11.3 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,895 | 1,082 | +11.2 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,824 | 3,180 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,821 | 1,685 | +32.9 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,756 | 1,413 | +63.1 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,481 | 1,048 | +10.6 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,464 | 1,889 | +16.3 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,286 | 851 | +15.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,260 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,259 | 5,622 | +2.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,082 | 1,801 | +0.4 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 11,042 | 1,166 | +29.4 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,830 | 1,835 | +12.0 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,719 | 1,375 | +105.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,601 | 768 | +21.2 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,472 | 832 | +2.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,435 | 904 | +3.0 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,384 | 7,590 | +1.0 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 10,350 | 855 | +160.1 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,112 | 374 | +6.0 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,793 | 725 | +50.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,751 | 725 | +0.4 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,430 | 1,154 | +15.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,361 | 367 | +41.8 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,964 | 921 | +0.9 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,778 | 832 | +47.9 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,735 | 777 | +5.5 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,733 | 851 | — |
| [thinkrail/thinkrail](https://github.com/thinkrail/thinkrail) 💤 | 8,660 | 574 | +5.2 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 654 | +0.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,398 | 904 | +3.2 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,190 | 1,237 | +88.3 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,164 | 703 | +25.3 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,138 | 197 | +0.4 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,581 | 1,129 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,328 | 577 | +3.2 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,297 | 637 | +100.3 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) 💤 | 7,209 | 2,457 | +4.0 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,108 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,959 | 399 | +2.4 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,928 | 478 | +1.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,682 | 258 | +1.7 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) 💤 | 6,682 | 652 | +0.3 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) 💤 | 6,544 | 1,043 | +3.3 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,514 | 320 | +4.5 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) 💤 | 6,440 | 506 | +7.0 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,266 | 608 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 420 | +0.0 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,568 | 456 | +21.1 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,610 | 495 | +22.8 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) 💤 | 4,307 | 1,048 | +4.8 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,181 | 483 | +2.0 |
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
