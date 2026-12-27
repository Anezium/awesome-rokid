<h1 align="center">awesome-rokid</h1>

<p align="center">
  A curated list of apps, tools, SDKs, docs, launchers, experiments, and companion projects built for Rokid glasses.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Rokid%20Glasses-0f1514?style=for-the-badge" alt="Platform: Rokid Glasses" />
  <img src="https://img.shields.io/badge/focus-Apps%20%7C%20Tools%20%7C%20AI-1d7f5f?style=for-the-badge" alt="Focus: Apps, Tools, AI" />
  <img src="https://img.shields.io/badge/status-Community%20Curated-cfe8d6?style=for-the-badge" alt="Status: Community Curated" />
  <img src="https://img.shields.io/badge/entries-250+-8b5cf6?style=for-the-badge" alt="250+ Entries" />
</p>

<p align="center">
  <a href="https://ko-fi.com/M8R61ZTXMI" target="_blank">
    <img height="36" style="border:0px;height:36px;" src="https://storage.ko-fi.com/cdn/kofi4.png?v=6" border="0" alt="Buy Me a Coffee at ko-fi.com" />
  </a>
</p>

<p align="center">
  A single place to discover what people are actually building for the Rokid ecosystem.
</p>

---

### Table of contents

[Why this exists](#-why-this-exists) · [Scope](#-scope) · [AI and assistants](#-ai-and-assistants) · [AIUI agents](#-aiui-agents) · [AIUI resources](#-aiui-resources) · [Translation and communication](#-translation-and-communication) · [Navigation and mobility](#-navigation-and-mobility) · [Media and utilities](#-media-and-utilities) · [iOS apps](#-ios-apps) · [Learning and experiments](#-learning-and-experiments) · [EUNG SOFT catalog](#-catalog-apps-by-eung-soft) · [Infra and bridges](#-infra-and-bridges) · [China / Lingzhu ecosystem](#-china--lingzhu-ecosystem) · [Templates and demos](#-templates-and-demos) · [Developer resources](#-developer-resources) · [Add your project](#-add-your-project)

---

## 💡 Why this exists

Rokid projects are still scattered across personal repos, prototypes, hackathon builds, and side experiments.

This repo collects them in one clean index so developers, tinkerers, and curious users can:

- discover real apps for Rokid glasses
- find inspiration for their own builds
- track what is already possible on the platform
- share new projects with the community

> This is a community list, not an official Rokid catalog.

---

## 📐 Scope

Projects listed here should match at least one of these:

- native apps that run directly on Rokid glasses
- phone plus glasses companion systems
- launchers, HUDs, utilities, or media tools for Rokid devices
- server or bridge projects built specifically for a Rokid workflow
- SDKs, documentation, or developer resources that help people build for Rokid
- serious experiments that help push the ecosystem forward

---

## Directory

### 🤖 AI and assistants

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `RokidMuse` | `RV101 App` | Standalone native Meta Muse client for RV101 with BLE pairing, animated pixel avatar, Japanese captions and optional external TTS. | [Repo](https://github.com/takemako/rokid-muse) |
| `Rokid-Coder` | `Phone + Glasses + Mac` | Claude Code and Codex session updates, questions and approvals on the glasses via an Android phone bridge and macOS helper; Windows support is planned. | [Repo](https://github.com/debasishdebs/Rokid-Coder) |
| `Chronos Rokid Relay` | `Glass3 + iOS / macOS` | Spatial-memory research sample that exports encrypted object observations from Glass3 for local question answering on an iPhone or Mac; targets Glass3, not confirmed for RV101. | [Repo](https://github.com/AtomGradient/chronos-rokid-relay) |
| `BayBin` | `Phone + Glasses` | Waste-sorting assistant that sends a Rokid RG camera photo to an Android phone and Qwen, then displays bin guidance on the HUD using city-specific rules for Cupertino and San Jose. | [Repo](https://github.com/DDZYL/baybin) |
| `Lip-reading Glasses App` | `Phone + Glasses + Backend` | Rokid companion that records glasses video, transfers it to a phone for backend lip-reading recognition, and returns the result to the HUD and TTS; requires a separate lip-reading backend. | [Repo](https://github.com/Prorroues/lip-reading-glasses-app) |
| `AssistBridge` | `Phone + Glasses` | Relays visible Gemini or Google Assistant answers from an Android phone to a Rokid glasses HUD using Accessibility capture and Global Hi Rokid CXR-L. | [Repo](https://github.com/Anezium/AssistBridge) |
| `LightMem-Ego` | `Glasses + Backend` | Multimodal memory system for Rokid AI Glasses with camera/audio capture, timestamped evidence, voice questions, and a self-hostable backend. The released APK connects to the project's hosted demo by default. | [Repo](https://github.com/zjunlp/LightMem-Ego) |
| `computer-noob-helper` | `RV101 Prototype` | On-glasses camera, OCR, and multimodal AI guidance for computer troubleshooting, using a user-provided OpenAI, Gemini, or OpenRouter key. Real-device interaction still needs validation. | [Repo](https://github.com/Hunter2030ZeRo/computer-noob-helper) |
| `Rokid Claude` | `Glasses + Mac Relay` | Voice-control Claude Code running on a home Mac from Rokid Glasses, with local whisper.cpp STT, WebSocket relay, streamed agent progress, and on-glasses permission confirmation. | [Repo](https://github.com/williamlzz/Rokid_Claude) |
| `rode` | `Glasses + Backend` | Developer-focused Rokid voice-to-AI system with a native glasses recorder/HUD, self-hosted backend, whisper.cpp STT, pluggable AI brain, and SSE responses back to the glasses. | [Repo](https://github.com/Noah0025/rode) |
| `Clawsses` | `Phone + Glasses` | Wearable AI interface for Rokid glasses powered by OpenClaw, with voice, camera, streaming chat, and TTS. | [Repo](https://github.com/dweddepohl/clawsses) |
| `HelloRokid-v2` | `Phone + Glasses + Backend` | Business-card scanning and management system for Rokid glasses, with glasses camera capture, BLE image transfer, a phone app, and Gemini-backed analysis. | [Repo](https://github.com/saintlouisleetokyowest-bot/HelloRokid-v2) |
| `JSOS` | `Phone + Glasses` | Development-preview spatial interface for Rokid glasses and a local or private OpenClaw Gateway, with a phone core app, dedicated glasses HUD, voice input, sessions, TTS, and camera handoff. | [Repo](https://github.com/IWhatsskill/JSOS) |
| `ClawLensXR` | `Phone + Glasses · Commercial` | Closed-source Android companion and Rokid HUD for your own OpenClaw Gateway: voice input, streamed replies, camera-to-assistant, TTS, and captions. Paid membership (€3.99/month or €99 lifetime) with a free 3-month tester plan; registration and an active entitlement are required. Not reviewed by this list. | [Website](https://clawlensxr.com/) · [Demo](https://www.youtube.com/shorts/NCn8cnS70ys) |
| `Rokid AI Input Bridge` | `Phone + Glasses Prototype` | Experimental Rokid glasses and phone companion stack for Gemini-powered keyboard or voice input, glasses-side answers, calendar/mail notification context, and a small Rokid manager launcher. | [Repo](https://github.com/tenru-do/rokid-ai-input-bridge) |
| `Rokid Camera Monitor for Gemini Live` | `Phone + Glasses` | Android phone RTMP receiver that displays a Rokid live camera stream fullscreen so Gemini Live screen sharing can see the glasses view in real time. | [Repo](https://github.com/mlustosa/Rokid_Cam_monitor_for_Gemini_Live) |
| `openclaw-rokid` | `Glasses App` | Direct WiFi OpenClaw client for Rokid AI Glasses, focused on voice-first wearable AI without a phone bridge. | [Repo](https://github.com/etdofreshai/openclaw-rokid) |
| `NeuroGlasses` | `Phone + Glasses` | Experimental Rokid AI chat bridge with vision, ASR, TTS, and OpenAI-compatible API support. | [Repo](https://github.com/ECHO-HELLO-WORLD424/NeuroGlasses) |
| `Rokid_auditC_v2` | `RV101 + Backend` | Voice-powered AR quality-control system for diagnostic labs on Rokid RV101, with CXR-M, FastAPI, Whisper transcription, AI verification, HUD status, and PDF/TXT reports. | [Repo](https://github.com/Bellzum/Rokid_auditC_v2) |
| `RokidGlassAI` | `Phone + Glasses` | Photo-based AI assistant that captures images on Rokid glasses, sends them to a phone over Bluetooth SPP, calls a vision relay, and displays paged answers on the glasses. | [Repo](https://github.com/Spphire/RokidGlassAI) |
| `RokidAIAssistant` | `Phone + Glasses` | Open-source Android AI assistant for Rokid Glasses with voice control and intelligent query handling. | [Repo](https://github.com/zero2005x/RokidAIAssistant) |
| `Rokid API Chatbot` | `Phone + Glasses` | Voice and vision assistant for Rokid AR glasses with phone and glasses apps, CXR/Bluetooth communication, multi-provider AI/STT support, image analysis, recording analysis, and chat history. | [Repo](https://github.com/FXMediaInternTask/Rokid-API-Chatbot) |
| `rokid__visual_agent` | `Phone + Glasses` | CXR-based visual AI assistant for Rokid AR glasses that captures a photo and voice query, streams a vision-model answer to the HUD, and speaks it on the phone. | [Repo](https://github.com/im-sanjay-sai/rokid__visual_agent) |
| `Dennou Hisho Loki` | `Phone + Glasses` | Experimental Gemini-based personal assistant for Rokid glasses, with voice and Bluetooth-keyboard input, notification and calendar context, step tracking, and a local-network phone bridge. Alpha release. | [Repo](https://github.com/tenru-do/dennou-hisho-loki) |
| `rokid-ar-agent` | `Server Agent` | ReAct + RAG multi-tool AI agent for Rokid AR glasses with SSE streaming output. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-ar-agent) |
| `rokid-haitangui-agent` | `Voice Game Agent` | Voice-driven turtle soup reasoning game agent built for Rokid AR glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-haitangui-agent) |
| `rokid-leetcode-hot100-agent` | `Learning Agent` | Voice-first LeetCode Hot100 tutor for Rokid AR glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-leetcode-hot100-agent) |
| `rokid-resume-interviewer-agent` | `Interview Agent` | AI mock interviewer for Rokid AR glasses based on resume text or spoken self-introduction. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-resume-interviewer-agent) |
| `rokid_ai_agent` | `Server Agent` | Smart scene agent system for Rokid AI glasses with search, translation, memory, and glasses control. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid_ai_agent) |
| `rokid_ai_vision_rag` | `Vision Backend` | Multimodal visual analysis and RAG knowledge assistant for Rokid AI glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid_ai_vision_rag) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🧠 AIUI agents

AIUI projects that run as Rokid/Lingzhu `.aix` agents or help build and debug them.

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `Orca Glasses` | `AIUI Client + Desktop` | Experimental Orca coding-chat client with QR pairing, chat browsing and voice replies; LAN pairing tested on RG, but live speech still needs hardware validation. | [Repo](https://github.com/yodaos-project/orca-glasses) |
| `Prism` | `AIUI Client + Desktop Hub` | Remote coding-agent sessions, streamed messages, approvals, voice input, quota widgets and model controls through Prism Hub and its agent plugins. | [Repo](https://github.com/prism-rokid/prism-aiui) |
| `TaskLens` | `AIUI Prototype + Backend` | Real-world task copilot with visual verification, goal-driven planning, replanning and a local backend/demo; benchmark results are not physical-glasses validation. | [Repo](https://github.com/NaIWaniubi/tasklens) |
| `GlassMail` | `AIUI + Local Android Service` | Voice-driven email drafting, review and sending from the glasses using a configured SMTP account and AI provider; requires explicit user confirmation. | [Repo](https://github.com/PYCST-DDZYL/glassmail) |
| `Hermes-Rokid` | `AIUI + Self-hosted Gateway` | Voice and vision client for Hermes Agent with QR pairing, WebSocket gateway, HUD responses and optional spoken replies. | [Repo](https://github.com/KevinZou931206/Hermes-Rokid) |
| `LabelLens` | `AIUI App` | Reads clothing care labels and hang tags to show laundry guidance or garment-maintenance considerations; distributed as an AIUI Studio project. | [Repo](https://github.com/yanieyanson/rokid-labellens) |
| `Kavi` | `AIUI Voice Assistant` | Voice assistant for connected apps and Google Calendar with short HUD cards and spoken replies; can also remember people by face, with photos matched by a cloud backend. | [Repo](https://github.com/zrg-team/rokid-personal-assistant) |
| `SkyMate` | `AIUI App` | Voice-first astronomy assistant that uses location and sky data to answer questions about visible celestial objects. | [Repo](https://github.com/catcatcat23/my-aiui-chat-agent) |
| `Rokid Muse AIUI` | `AIUI App + BLE Pairing` | Experimental Meta Muse integration with voice input, streaming Markdown replies, an animated pixel avatar, and native BLE pairing; requires a Muse SDK token and Rokid phone connection, with broader device compatibility still being tested. | [Repo](https://github.com/Eis4TY/rokid-muse-aiui) |
| `NFL Live` | `AIUI App` | Read-only NFL scores, schedules, AFC/NFC standings, and quarter-by-quarter details from ESPN public feeds, with four interface languages; physical glasses testing remains pending. | [Repo](https://github.com/BreezeLife/AIUI-NFLLive) · [AIX](https://raw.githubusercontent.com/BreezeLife/AIUI-NFLLive/main/artifacts/nfl-live-en-ja-ko-zh.aix) |
| `AIR WX` | `AIUI App` | Airport METAR/TAF viewer using NOAA AviationWeather.gov, nearby stations, and custom ICAO lists; physical glasses compatibility remains unconfirmed, and it is not an approved flight-briefing system. | [Repo](https://github.com/BreezeLife/AIUI-AirportWeather) · [AIX](https://raw.githubusercontent.com/BreezeLife/AIUI-AirportWeather/main/artifacts/air-wx-en-ja-ko-zh.aix) |
| `RepairLens` | `AIUI Prototype + Backend` | Hands-free field-service demo for AIUI 0.17 with a Nebius-compatible backend and a fixed HVAC example; the Android/CXR-S fallback is documented but not activated. | [Repo](https://github.com/BreezeLife/repairlens-aiui) |
| `aka-rokid-aiui` | `AIUI Diagnostics + Prototypes` | Source monorepo of connection and device-capability diagnostics plus camera experiments; Hermes integration remains a future-client skeleton, and .aix packages are built in Studio. | [Repo](https://github.com/BakaAkari/aka-rokid-aiui) |
| `AstrBot Rokid` | `AIUI Client + AstrBot Bridge` | Paired AIUI client and AstrBot backend plugin with voice input, camera/vision requests, streamed HUD replies, history, pairing, and local TTS; both repositories are required. | [Client](https://github.com/Xhan258/rokid_aiui_astrbot_client) · [Bridge](https://github.com/Xhan258/astrbot_plugin_rokid_bridge) |
| `Rokid Agent / Jarvis` | `RV101 AIUI + Mac Gateway` | Voice terminal connecting RV101 through AIUI and authenticated HTTPS to a local Codex app-server on a Mac, retaining project conversation context and returning results to the HUD and optional TTS. | [Repo](https://github.com/drthalas/rokid_agent) |
| `Rokid Glasses Bots` | `RV101 AIUI + Mac Bridges` | Hermes, Claude Code, and WhatsApp AIUI agents developed and tested on RV101/YodaOS-Sprite, with voice/HUD interaction and self-hosted Mac bridges over Tailscale; WhatsApp uses an unofficial client. | [Repo](https://github.com/flaibot/rokid-glasses-bots) |
| `Rokid Hermes / Jaguar Bot` | `AIUI Agent + Self-hosted Hermes` | AIUI glasses client and setup guide for a self-hosted Hermes Agent, covering voice input, streamed HUD responses, and an authenticated HTTPS reverse-proxy deployment. | [Repo](https://github.com/jakalee/rokid_hermes) |
| `Rokid-AIUI` | `AIUI Dev Kit` | Reference kit for contract-driven AIUI agent development on Rokid AI glasses, with HUD design rules, project templates, local debug guidance, and `.aix` packaging workflow. | [Repo](https://github.com/wangqioo/Rokid-AIUI) |
| `claude-bridge-glasses` | `AIUI Agent + PC Hub` | AIUI glasses interface for monitoring Claude Code agents on your own computer, viewing history, chatting, and approving actions after a six-digit pairing step. Requires a separate hub. | [Repo](https://github.com/markossssssss/claude-bridge-glasses) |
| `RokidCard-v3` | `AIUI + Phone + Glasses` | Business-card scanning monorepo with an AIUI-hosted glasses HUD, BLE image transfer, phone-side card management, FastAPI/Gemini enrichment, and multilingual UI sync. | [Repo](https://github.com/saintlouisleetokyowest-bot/RokidCard-v3) |
| `rokid-aiui-lab` | `AIUI Lab` | Collection of Rokid Glasses and Lingzhu AIUI experiments, including QR scanning, beginner tutorials, QR code tooling, capability probes, and field notes. | [Repo](https://github.com/saibozhanzhang/rokid-aiui-lab) |
| `rokid_aiui_logtool` | `AIUI Tool` | Standalone AIUI logging demo that posts glasses interaction logs to a local Node.js server and displays them live in a browser via SSE. | [Repo](https://github.com/MersiSun/rokid_aiui_logtool) |
| `Rokid_Cube_Copilot` | `AIUI App` | Rubik's Cube solving coach for Rokid single-green Micro-LED glasses, with camera scanning, local min2phase solving, HUD arrows, and voice controls. | [Repo](https://github.com/guiguihui/Rokid_Cube_Copilot) |
| `RokidInterviewCrusher` | `AIUI App` | Interview training and review assistant for Rokid AIUI, with short HUD hint cards, user-triggered recording, OpenAI-compatible model config, and structured post-interview feedback. | [Repo](https://github.com/shuyixiao-better/RokidInterviewCrusher) |
| `Rokid-MeetMemo` | `AIUI App` | Offline conversation-memory AIUI agent for Rokid AR glasses that turns spoken notes about people into relationship cards, follow-up tasks, and glanceable HUD recall. | [Repo](https://github.com/qrx-joe/Rokid-MeetMemo) |
| `rokid-jingzhai-energy-station` | `AIUI Health Game` | Gentle neck-and-shoulder relaxation game MVP for Rokid AIUI, combining safe posture exercises, light motion gameplay, and AI wellness reports. | [Repo](https://github.com/sojipi/rokid-jingzhai-energy-station) |
| `rokid-life-danmaku-layer` | `AIUI Prototype` | Ambient life-commentary overlay prototype for Rokid Glass AIUI, simulating scene understanding, persona-driven comments, memory cues, safety controls, and recap concepts. | [Repo](https://github.com/Yrd980/rokid-life-danmaku-layer) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🧩 AIUI resources

Official platform, documentation, tooling, and examples for building AIUI agents.

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `AIUI Canvas Boost` | `JavaScript Library` | Offline Canvas 2D frame scheduler with double buffering, static-layer caching, batched lines and input-priority redraws. | [Repo](https://github.com/1977744311/aiui-canvas-boost) |
| `Rokid Head Pointer` | `AIUI Library` | Head-rotation cursor toolkit with target detection, manual confirmation and optional dwell selection for AIUI pages. | [Repo](https://github.com/zcorw/rokid-head-pointer) |
| `Awesome AIUI` | `Curated Resources` | Official AIUI ecosystem directory of community apps, agents, development tools and examples. | [Repo](https://github.com/yodaos-project/awesome-aiui) |
| `InkLab` | `AIUI Debugging Tool` | Local workbench for comparing real Ink engine versions, simulating device capabilities, hot reload and scripted screenshot regression tests. | [Repo](https://github.com/1977744311/inklab) |
| `AIUI MCPKit` | `Developer Toolkit` | Tools for building interactive MCP apps with AIUI pages, an Ink WebAssembly renderer and an MCP server packaged as a plugin. | [Repo](https://github.com/yodaos-project/aiui-mcpkit) |
| `Rokid AIUI Agent Skill` | `Agent Skill` | Community coding-agent skill for creating, validating, previewing and packaging AIUI apps, including an example project. | [Repo](https://github.com/BreezeLife/rokid-aiui-agent-skill) |
| `AIUI Immersive 3DoF` | `Agent Skill + Starter` | Developer skill and starter for rotation-tracked spatial AIUI scenes with head tracking and temple gestures. | [Repo](https://github.com/EazyLee30/aiui-immersive-3dof) |
| `Rokid EverMind Skills` | `SDK + Agent Skill` | Reusable JavaScript SDK for EverOS long-term memory in AIUI apps, with Rokid SDK integration guidance and examples. | [Repo](https://github.com/EasonZhu1997/Rokid-EverMind-Skills) |
| `AIX` | `Package Format + CLI` | AI agent package format and CLI for checking, inspecting, previewing, packing, signing, and installing interactive .aix agents on Rokid glasses through ADB. | [Repo](https://github.com/yodaos-project/aix) |
| `AIUI Studio (Global)` | `Platform` | Global Rizon / AIUI Studio web platform for creating and managing AIUI spaces and agents. | [Site](https://aiui-global.rokid.com/space) |
| `AIUI Studio Changelog` | `Changelog` | Official changelog for the global AIUI Studio platform. | [Docs](https://rokid.yuque.com/ub8h5n/bkz4ul/ig3voxgii51bxlh1?singleDoc) |
| `AIUI Technical Website` | `Documentation` | Official English technical documentation for developing AIUI apps with JavaScript and Ink on Rokid AI glasses. | [Docs](https://js.rokid.com/AIUI?lang=en-US) |
| `jsar-project/AIUI` | `Dev Tools` | Official AIUI developer tools repository with the scaffolding CLI, packages, samples, and agent-skill resources. | [Repo](https://github.com/jsar-project/AIUI) |
| `AIUI Dev Skill` | `Agent Skill` | AI coding assistant skill with AIUI API references, project structure guidance, and Ink SFC conventions. | [Folder](https://github.com/jsar-project/AIUI/tree/main/skills/aiui-dev) |
| `AIUI Demo Samples` | `Samples` | Runnable AIUI sample projects and capability demos for common UI patterns and framework features. | [Folder](https://github.com/jsar-project/AIUI/tree/main/samples) |
| `AIUI Bilingual Docs` | `Community Dev Kit` | Community AIUI toolkit with bilingual documentation, CLI scaffolding, agent-skill files, and example apps for Rokid AI-glasses workflows. | [Repo](https://github.com/leonwnjames4480/aiui-bilingual-docs) |
| `dsh-rokid-aiui` | `Developer Tool` | DeepSeek Harness plugin for Rokid AIUI development with an Ink preview, project/file tools, hot reload, and bundled AIUI skills. | [Repo](https://github.com/twinkle10010/dsh-rokid-aiui) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🌍 Translation and communication

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `Talk Prompter` | `Glasses App` | Japanese-Korean speech translation and suggested replies with Hangul pronunciation guidance using Gemini. | [Repo](https://github.com/Heidrich11/talk_prompter) |
| `Balni Translator` | `Phone + Glasses Prototype` | Two-way Korean translation to and from 14 supported languages via Bluetooth SPP and a dedicated HUD; some hardware/API flows remain unverified. | [Repo](https://github.com/ssil247-boop/balni-translator) |
| `Subtext` | `Glasses + Backend Prototype` | Presentation coaching that shows short cues from the user's own slides when they stall, with timing and optional teammate notes via Telegram. | [Repo](https://github.com/abhijandyala/Subtext_Rokid) |
| `AccuNote` | `Android / iOS + Glasses · Commercial` | Records with the Rokid glasses microphone, displays live captions with a captions-only mode, and saves glasses photos as recording marks; free plan with optional paid subscriptions. | [Google Play](https://play.google.com/store/apps/details?id=ai.accunote.accunote) · [App Store](https://apps.apple.com/jp/app/id6782253686) |
| `EchoLens` | `Phone + Glasses Accessibility Prototype` | Live captions with speaker separation for deaf and hard-of-hearing shop staff, plus order cards, customer-facing text, menu Q&A, and local sound alerts; requires personal service credentials, with hardware compatibility still to confirm. | [Repo](https://github.com/alextangson/echolens) |
| `Rokid Project / Speak Translate` | `YodaOS-Sprite AIUI Apps` | Korean speech-to-English, Chinese, or French translation for display-equipped Rokid glasses, with Korean menus and an optional Hangul reading aid for French; speech, translation, and physical controls remain unverified on real glasses. | [Repo](https://github.com/Bluear7878/Rokid_project) |
| `Rokid Focus` | `Phone + Glasses` | AR conversation assistant with phone/glasses microphone lanes, live transcription, translation, reply suggestions, and a daily-priority HUD; uses external ASR and AI services. | [Repo](https://github.com/Gchen0124/rokid-focus) |
| `Rokid Social Hub` | `Glass3 + Phone Prototype` | Bluetooth messaging companion for Glass3 with WhatsApp/Telegram notification history and replies; phone-side messaging is validated, while the glasses client still needs hardware validation. | [Repo](https://github.com/fardos4de/RokidSocialHubCompanion) · [CI builds](https://github.com/fardos4de/RokidSocialHubCompanion/actions) |
| `Lumen Telegram` | `Lumen Web App` | Telegram client for Rokid Lumen with chats, media, voice notes, and reactions over MTProto; requires the Lumen platform and the user's own Telegram API credentials. | [Repo](https://github.com/beyondlevi/lumen-telegram) · [Lumen packages](https://github.com/beyondlevi/lumen-telegram/releases) |
| `Lumen WhatsApp` | `Lumen Web App + Backend` | WhatsApp messaging app for Rokid Lumen backed by Evolution API/Baileys; requires Lumen and a self-hosted server, and uses an unofficial WhatsApp integration. | [Repo](https://github.com/beyondlevi/lumen-whatsapp) |
| `Lumen Reddit` | `Lumen Web App` | Reddit client for Rokid Lumen with feeds, communities, comments, votes, saves, and inbox; requires Lumen and personal Reddit session cookies rather than a registered OAuth app. | [Repo](https://github.com/beyondlevi/lumen-reddit) · [Lumen packages](https://github.com/beyondlevi/lumen-reddit/releases) |
| `Lumen Instagram` | `Lumen Web App + Bridge` | Instagram Reels and Direct app for Rokid Lumen with a self-hosted Python/instagrapi bridge; uses Instagram's private API and still has limited hardware validation. | [Repo](https://github.com/beyondlevi/lumen-instagram) |
| `Rokid Voice Relay` | `Nexus Plugin (Beta)` | Phone-side Nexus plugin with a persistent Telegram/WhatsApp HUD inbox and glasses-microphone voice replies. Telegram sending requires personal API credentials; WhatsApp voice replies and received-audio playback are experimental. | [Repo](https://github.com/Paradise-My-Colors/RokidVoiceRelay) |
| `rokid-ar-translator` | `Translation App` | Real-time AR translation workflow built with the Rokid Glasses SDK and LLM-based processing. | [Repo](https://github.com/Donald8511/rokid-ar-translator) |
| `rokid-spain-trip` | `Translation App` | Real-time translation app for Rokid AR glasses, built around travel use cases such as Spain or Italy trips. | [Repo](https://github.com/etdofreshai/rokid-spain-trip) |
| `Rokid Page Reader` | `Phone + Glasses` | Phone-as-hub page reader that asks Rokid glasses to capture an English page, sends the image to Gemini for OCR and Chinese translation, then displays the result on the phone and glasses HUD. | [Repo](https://github.com/dingling0818/rokid-page-reader) |
| `Page Translator` | `Glasses App` | Photographs a page of a paper book and shows its translation on the lens, on-device and offline after a one-time language download; early prototype, tested mostly with French. | [Repo](https://github.com/sagar-aps/rokid-page-translator) · [Releases](https://github.com/sagar-aps/rokid-page-translator/releases) |
| `Rokid-VideoCall` | `Communication App` | WebRTC-based remote audio and video calling system designed for Rokid Glasses. | [Repo](https://github.com/njujiangxiang/Rokid-VideoCall) |
| `Rokid Inbox` | `Phone + Glasses` | Unified inbox for WhatsApp, Telegram, Gmail, and GitHub pull requests, with voice search and hands-free replies from the Rokid Glasses HUD. | [Repo](https://github.com/beyondlevi/rokid-inbox-app) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🧭 Navigation and mobility

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `CES Navigator` | `AIUI Navigation Kit` | CES booth search and indoor route-planning source kit with floorplan data and routing logic; targets AIUI 0.21.1. | [Repo](https://github.com/View-Vitality-Inc/rokid-ces-navigator) |
| `Rokid × Agora Seoul Guide` | `AIUI Travel Guide` | Voice travel guide prototype for Seoul with live captions and camera-based questions about signs and menus. | [Repo](https://github.com/shczhen/rokid-agora-seoul-guide) |
| `Peak Now` | `AIUI App (Preview)` | Nearby mountain names, approximate bearings, straight-line distances, and elevations from OpenStreetMap, with offline area caching and four languages; direction sensing and physical glasses behavior still need validation. | [Repo](https://github.com/BreezeLife/AIUI-PeakNow) · [AIX preview](https://github.com/BreezeLife/AIUI-PeakNow/releases/tag/v1.0.0-preview.1) |
| `RideFlux` | `RV101 + Phone Mobility HUD` | Electric-unicycle BLE dashboard with speed, battery, temperature, alerts, trip recording, and a Rokid HUD; developed and tested with RV101 and a Begode A2. | [Repo](https://github.com/zero2005x/RideFlux) · [APKs](https://github.com/zero2005x/RideFlux/releases) |
| `VESC HUD` | `Mobility HUD` | Read-only HUD for Rokid AI Glasses that shows speed, battery, duty cycle, and estimated range from VESC boards over BLE. | [Repo](https://github.com/ShaBP/rokid-vesc-hud) · [Releases](https://github.com/ShaBP/rokid-vesc-hud/releases) |
| `Tesla HUD for Rokid` | `Mobility HUD` | Standalone, read-only display of Tesla speed and traction battery on display-equipped Rokid AI Glasses over direct BLE; no Android companion required. Tested on a 2021 Model 3; setup requires a VIN and physical key card. | [Repo](https://github.com/ShaBP/rokid-tesla-hud) · [Releases](https://github.com/ShaBP/rokid-tesla-hud/releases) |
| `Rokid-GMaps` | `Phone + Glasses` | Turn-by-turn navigation for Rokid AR glasses with optional Google provider support and transit mode. | [Repo](https://github.com/Anezium/Rokid-GMaps) |
| `Rokid-Maps` | `Phone + Glasses` | Standalone map and directions app for Rokid AI Glasses. | [Repo](https://github.com/chartmann1590/Rokid-Maps) |
| `In The Sky - Rokid Radar` | `Phone + Glasses` | Live aircraft radar powered by OpenSky, with nearby aircraft alerts, flight details, compass-oriented tracking, and a lightweight HUD for Rokid Glasses. | [Repo](https://github.com/robhowden-sudo/InTheSky-Rokid-Radar) |
| `VFR Glass HUD` | `Phone + Glasses · Commercial` | Offline Spain map plus downloadable country and regional maps for the Rokid Glasses HUD. A supplementary VFR visual aid, not a replacement for charts or instruments. 7-day free trial. After that, continued use requires a one-time US$2 Gumroad purchase, with no subscription or automatic charge. | [Gumroad](https://fenixfire8.gumroad.com/l/phmyxd) · [APKs](https://github.com/fenixfirereloaded/vfr-glass-hud-downloads/releases/latest) · [Controls guide](https://github.com/fenixfirereloaded/vfr-glass-hud-downloads/releases/tag/v0.2.0#controles-con-ring01-y-patilla) |
| `rokid-ar-navigation` | `Glasses App` | Native AR navigation app for Rokid AI Glasses with nearby search, voice destination search, and walking HUD. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-ar-navigation) |
| `M365-Rokid-HUD` | `Mobility HUD` | BLE telemetry HUD for Xiaomi M365 scooters with encrypted communication and Rokid-facing display logic. | [Repo](https://github.com/zero2005x/M365-Rokid-HUD) |
| `RokidSmartLife` | `Glasses App` | Local life and POI navigation app for Rokid AI glasses with D-pad controls. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/RokidSmartLife) |
| `Rokid_Subway` | `Transit App` | Voice-controlled subway navigation app for Rokid AR smart glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/Rokid_Subway) |
| `Rokid_Wifi` | `Utility App` | WiFi connection tool for touchless Rokid AR glasses with gesture and offline voice input. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/Rokid_Wifi) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🎵 Media and utilities

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `RokidLightmeter` | `Glasses App` | Offline reflected-light photography exposure reference using Camera2; author reports Rokid testing, but readings require calibration. | [Repo](https://github.com/NNYTKHJ/Lightmeter-for-Rokidglasses) |
| `Rokid Home` | `RV101 Launcher` | Lightweight Kotlin launcher with a text-first monochrome HUD, designed to run alongside the original Sprite home. | [Repo](https://github.com/longmin1996/rokid-launcher) |
| `Rokid Video Broadcast` | `Phone + Glasses` | Wi-Fi H.264 and PCM streaming, Android preview, local MP4 recording, WebRTC WHIP broadcasting and remote HUD annotations. | [Repo](https://github.com/jimmie-lai-octoreach/Rokid-Video-Broadcast) |
| `Rokid Glasses Capture` | `Phone + Glasses` | Synchronized video, microphone and accelerometer/gyroscope collection with phone-side playback and export; needs official SDK dependencies. | [Repo](https://github.com/zhangshenxin618/rokid-glasses-capture) |
| `RokidPad / RokidEmber` | `RV101 App` | Japanese note editor and Ember room client with Bluetooth keyboard input, offline kana-kanji conversion and document history. | [Repo](https://github.com/toya-mimura/RokidPad) |
| `Advance Settings` | `Glasses Utility` | Touchpad-friendly menu for accessing Android system settings and developer options on display-equipped Rokid AI glasses. | [Repo](https://github.com/error0327/rokid-settings) |
| `Rokid-Tools` | `Glasses Utility` | Standalone RG-glasses utility with Android settings shortcuts, Wi-Fi ADB access and device diagnostics. | [Repo](https://github.com/remorerus/Rokid-Tools) |
| `Balni R08 Ring` | `Glasses + Phone` | Korean R08 ring control utility with BLE pairing, remappable gestures and phone bridge; incorporates approaches from existing open-source Rokid projects. | [Repo](https://github.com/ssil247-boop/balni-r08-ring) |
| `Photo Delete AIUI` | `AIUI + Local DCIM Bridge` | Voice and temple-gesture browsing, playback and deletion of glasses photos/videos; requires a separate local storage bridge with file-access permission. | [Repo](https://github.com/osagem/photodelaiuiagent) |
| `Rokid Daily Scripture` | `AIUI + Backend` | Chinese/Japanese daily scripture and Bible reading agent with reading history and a self-hostable Cloudflare Worker backend using user-supplied texts. | [Repo](https://github.com/zcorw/rokid-daily-scripture) |
| `Rokid Max 2 Spatial Desktop` | `Max 2 + Windows` | Three-screen virtual desktop viewer with head-tracked spatial layout and independently managed Windows virtual displays; targets Max 2, not RV101. | [Repo](https://github.com/aulawei-ops/Rokid-Max2-Spatial-Desktop) |
| `Quran for Rokid Glasses` | `Glasses App` | Offline Madinah Hafs reader with all 604 printed pages, silent auto-scroll, and on-device recitation following. | [Repo](https://github.com/error0327/rokid-quran) · [Releases](https://github.com/error0327/rokid-quran/releases) |
| `Rokid Phone Mirroring` | `Phone + Glasses` | Encrypted local-network Android screen/app mirroring with H.264 decoding, zoom/pan, pointer controls, and an extended workspace; sustained playback is documented on RG-glasses with a Galaxy S25. | [Repo](https://github.com/pcoronaf/Rockid-mirror) · [APKs (CI snapshot)](https://github.com/Anezium/RokidBrew-Registry/releases/tag/rokid-phone-mirroring-ci-769b216) · [Upstream CI](https://github.com/pcoronaf/Rockid-mirror/actions) |
| `RokidLab` | `Phone Companion + Bundled Glasses App` | Android control center for Rokid glasses with AI voice/vision, RokidBrew app management, two-way mirroring, files, ADB/shell tools, and Bluetooth HID; bundles the RokidLink glasses helper. | [Repo](https://github.com/mdloverm/RokidLab) · [APKs](https://github.com/mdloverm/RokidLab/releases) |
| `Warlock Camera` | `RV101 Camera App` | Native Camera2 photo/video recorder with configurable preview and temple-button controls; includes a public APK, while physical RV101 validation is not established in the README. | [Repo](https://github.com/Warlock94/WarlockCamera) · [APK](https://raw.githubusercontent.com/Warlock94/WarlockCamera/main/apk/WarlockCamera2_RV101_v2.6.1.apk) |
| `Lens Navigator` | `Glasses Browser` | Standalone browser for display-equipped Rokid Glasses with a head-controlled pointer, touchpad scrolling, transparent reading mode and offline English dictation. | [Repo](https://github.com/error0327/rokid-browser) · [Releases](https://github.com/error0327/rokid-browser/releases) |
| `Pocket Web` | `RV101 / Glass3 Browser Prototype` | Standalone WebView browser that converts page content into HUD cards and adds temple/head-gesture navigation; complex sites and firmware-specific controls still need validation. | [Repo](https://github.com/MojangRG/rokid-pocket-web) · [CI builds](https://github.com/MojangRG/rokid-pocket-web/actions) |
| `SmartCam` | `Glasses Camera App · Commercial` | Hands-free rolling video recorder with electronic stabilization where supported, fast clip-only saves, interval recording, and clip combining; free with an optional paid Pro unlock for marking, Total Recall, music, faster exports, and centered 4:3 landscape export for continuous recordings made in SmartCam. Combining native Rokid interval clips preserves the video format set in Hi Rokid. | [Repo](https://github.com/ShaBP/smartcam-rokid-apk) · [Releases](https://github.com/ShaBP/smartcam-rokid-apk/releases) |
| `Rokid Lumen` | `RG Glasses + Phone Platform (Beta)` | Launcher and web-app platform for RG-glasses driven by the Meta Neural Band, with a phone companion for notifications, dictation, and connectivity; hosts the separate Lumen social apps. | [Repo](https://github.com/beyondlevi/rokid-lumen) · [APKs](https://github.com/beyondlevi/rokid-lumen/releases) |
| `ReStep` | `RG Glasses + iOS / Android` | Captures repair/disassembly photos and voice notes on RG-glasses, syncs them to a phone, and presents reverse-order reassembly steps; glasses/iPhone use is tested, Android companion remains a preview. | [Repo](https://github.com/oldmelnick-afk/restep) · [APKs](https://github.com/oldmelnick-afk/restep/releases) |
| `Rokid PDF Reader` | `Glasses Reader Prototype` | Native PDF reader with local document import, PdfRenderer page rendering, zoom, and page navigation; public CI builds are available, but physical Rokid compatibility still needs validation. | [Repo](https://github.com/aleluna080-oss/RokidPdfReader) · [CI builds](https://github.com/aleluna080-oss/RokidPdfReader/actions) |
| `Rokid Recorder` | `Glasses App` | Starts and stops native meeting audio recording from the glasses controls with a minimal HUD timer. Uses an internal YodaOS-Sprite service, so compatibility depends on firmware. | [Repo](https://github.com/jackytianjp/rokid-recorder) |
| `Aerofly Rokid HUD` | `PC + Glasses` | Aerofly FS 4 flight telemetry HUD for Rokid glasses, with speed, altitude, attitude, runway data, and map views sent from a PC over LAN. Requires the matching Windows DLL and runway database. | [Repo](https://github.com/sjkxciuciu/aerofly-rokid-hud) |
| `Rokid Notification History` | `Glasses App` | Keeps up to 200 mirrored notifications locally, with a larger, scrollable view of the captured message; requires Accessibility setup and supports optional recovery after reboot. | [Repo](https://github.com/ShaBP/rokid-notification-history) · [Releases](https://github.com/ShaBP/rokid-notification-history/releases) |
| `Rokid Media Viewer` | `Glasses App` | RV101 photo viewer, audio player, and media cleanup tool with deletion confirmation. Videos show thumbnails only; full storage access requires a one-time ADB grant. | [Repo](https://github.com/TakeMaruSun/rokid-media-viewer) |
| `Rokid Glass Browser` | `Glasses + Web Remote` | Standalone RV101 browser with an iOS/Android web remote over Wi-Fi, live HUD preview, touchpad controls, and optional Gemini voice input and AI agent features. | [Repo](https://github.com/xnohat/rokid-glass-browser) |
| `GSCP` | `Desktop / Phone Tool` | Combines glasses camera, HUD, and audio streams for viewing on Windows, macOS, Linux, or Android. Supports desktop USB/Wi-Fi connections; Android viewing requires initial desktop setup. | [Repo](https://github.com/tonytsangzen/gscp) |
| `Rokid To Do` | `Nexus Plugin` | Phone-side Nexus plugin with persistent tasks, glasses HUD navigation, and voice-based task creation and queries using the glasses microphone and a personal Gemini API key. | [Repo](https://github.com/Paradise-My-Colors/RokidToDo) |
| `R08-Access-Bridge` | `Phone + Glasses` | Uses the R08 smart ring as a navigation controller for Rokid Glasses, bridging ring input into glasses-friendly controls. | [Repo](https://github.com/Anezium/R08-Access-Bridge) |
| `Ring01 Bridge` | `Glasses App · Commercial` | Control VFR Glass HUD, browse Rokid menus and manage music in Black Visor mode with a compatible three-button Ring01. Includes Bluetooth pairing and Accessibility diagnostics. Requires Accessibility. Seven-day trial; one-time US$2 unlock, no automatic charge. | [Gumroad](https://fenixfire8.gumroad.com/l/ukeaqm) · [APK](https://github.com/fenixfirereloaded/rokid-utilities-downloads/releases/download/ring01-bridge-v1.5.4/ring01-bridge-rokid-1.5.4.apk) · [Screenshot](https://github.com/fenixfirereloaded/rokid-utilities-downloads/releases/tag/ring01-bridge-v1.5.3#vista-de-la-aplicación) · [Button guide](https://github.com/fenixfirereloaded/rokid-utilities-downloads/releases/download/ring01-bridge-v1.5.3/Ring01-Bridge-guia-de-botones.png) · [Button timing](https://github.com/fenixfirereloaded/rokid-utilities-downloads/releases/tag/ring01-bridge-v1.5.4#ritmo-de-las-pulsaciones) |
| `Rokid-APKs` | `Phone + Glasses` | Installs Android APKs on Rokid glasses from a phone using CXR-M, Hi Rokid CXR-L, Bluetooth SPP, or Wi-Fi LAN transfer modes. | [Repo](https://github.com/Anezium/Rokid-APKs) |
| `RokidBrew` | `Phone App` | Community app store for Rokid AR glasses, with browsing, app details, update tracking, and install flows for phone, glasses, and combo apps. | [Repo](https://github.com/Anezium/RokidBrew) |
| `OverlayRec` | `Glasses App` | Triggers Rokid AR screenshots and AR recording from the glasses with a two-finger gesture overlay. | [Repo](https://github.com/Anezium/OverlayRec) |
| `Rokid Zoom Camera` | `Glasses App` | Unofficial camera prototype for Rokid Glasses with temple-swipe zoom, zoomed photo capture, and physical-button video recording. | [Repo](https://github.com/ksuzukigh/rokid-zoom-in-camera) |
| `Rokid Lyrics` | `Phone + Glasses` | Streams synced song lyrics from an Android phone to Rokid glasses over Bluetooth. | [Repo](https://github.com/Anezium/Rokid-Lyrics) |
| `Rokid Live Studio` | `Phone + Glasses` | Streams the Rokid Glasses camera and microphone from an Android phone to YouTube or Twitch, with preview, encoding, RTMP publishing, and chat overlay support. | [Repo](https://github.com/Anezium/Rokid-Live-Studio) |
| `ROKID DashCAM` | `Phone + Glasses` | Android companion receiver that turns a Hi Rokid custom RTMP live stream into a local wearable dashcam workflow with one-minute chunk recording and phone-side playback shortcuts. | [Repo](https://github.com/mlustosa/ROKID_DashCAM) |
| `Rokid Relay` | `Phone + Glasses` | Forwards replyable Android phone notifications to a Rokid Glasses overlay and lets you answer from the glasses with voice input, CXR audio, and Android direct reply. | [Repo](https://github.com/Anezium/Rokid-Relay) |
| `Tasker Bridge` | `Phone + Glasses` | Launches Android Tasker automations from a Rokid Glasses HUD, using Global Hi Rokid CXR-L for helper setup and Bluetooth for task lists and launch commands. | [Repo](https://github.com/Anezium/Tasker-Bridge) |
| `Rokid-Scribe` | `Phone + Glasses` | Captures voice notes on Rokid glasses, syncs them to a phone, transcribes them locally, and exports transcripts as TXT or PDF. | [Repo](https://github.com/Anezium/Rokid-Scribe) |
| `rokid-vibe-notify` | `Notification Bridge` | Minimal Mac-to-phone-to-glasses notification bridge that pushes Claude Code events and other alerts onto Rokid Glasses. | [Repo](https://github.com/GaryChangCN/rokid-vibe-notify) |
| `hubu` | `Fitness HUD` | Rokid Glasses app that connects to BLE devices such as Garmin watches and displays live workout metrics like pace, heart rate, and cadence. | [Repo](https://github.com/hanabix/hubu) |
| `AI Glasses Manager` | `System Utility` | Independent multilingual manager for Rokid glasses with connectivity settings, app and file management, gallery, camera tools, system controls, and an integrated app store. | [Latest Release](https://github.com/Phantom-Not/ai-glasses-manager-releases/releases/latest) |
| `RokidGlassesAppCenter` | `Phone + Glasses` | Remote app manager that lists, launches, stops, installs, and uninstalls apps on Rokid Glasses from a phone companion app. | [Repo](https://github.com/TakanariShimbo/RokidGlassesAppCenter) |
| `RokidGlassesReader` | `Phone App` | Android reading companion that captures on-screen text from phone apps such as WeChat Reader and streams it to Rokid Glasses in real time. Chinese-only UI. | [Repo](https://github.com/conclean/RokidGlassesReader) |
| `Lume` | `Phone + Glasses` | RSVP speed reader for Rokid Glasses: import PDFs or TXT files, share text from Android apps, then stream a one-word-at-a-time reading view with synced progress and adjustable speed. | [Repo](https://github.com/beyondlevi/lume) |
| `Rokid Reader` | `Reader App` | Standalone local novel reader for Rokid Glasses; upload books from a computer browser over the local network, with no backend required. | [Repo](https://github.com/qhduan/rokid-reader) |
| `Glow Reader` | `Phone + Glasses` | Transparent-background floating-text book reader for Rokid glasses, with a glasses app and optional Android remote for Wi-Fi book transfer and live settings. | [Repo](https://github.com/karlua86/glow-reader) |
| `rokid-Strava` | `RV101 + Phone` | Strava workout HUD for Rokid RV101 on YodaOS-Sprite, streaming duration, distance, pace, and speed from phone notifications to a glasses-side Bluetooth SPP dashboard. | [Repo](https://github.com/mlustosa/rokid-Strava) |
| `rokid-glass-transfer` | `YodaOS-Sprite Utility` | PC-to-glasses wireless APK transfer tool for Rokid AR Glasses on YodaOS-Sprite, using UDP discovery, a local HTTP server, and a lightweight glasses-side installer app. | [Repo](https://github.com/mlustosa/rokid-glass-transfer) |
| `rokid-newsfeed` | `Glasses App` | Minimal news feed app for Rokid AI Glasses that opens a Google/Chrome-style personalized news feed, with optional Google API configuration. | [Repo](https://github.com/mlustosa/rokid-newsfeed) |
| `rokid-youtube` | `Glasses App` | Minimal web-based YouTube player for Rokid glasses, configured with a YouTube API key and packaged as an APK. | [Repo](https://github.com/mlustosa/rokid-youtube) |
| `RokidPipe` | `Video App` | Rokid-focused NewPipe fork with a 480x640 glasses UI, swipe/tap/back navigation, simplified video detail screens, accessible player actions, and R08 ring support. | [Repo](https://github.com/Anezium/RokidPipe) |
| `GlassTube` | `Phone + Glasses` | Ad-free YouTube client for Rokid glasses, with Piped/NewPipe extraction, direct Bluetooth pairing, ring navigation, and phone or glasses video playback modes. | [Repo](https://github.com/beyondlevi/glasstube) |
| `YT Lite` | `Glasses App + Phone Web Remote` | Lightweight, ad-free YouTube player that runs entirely on the glasses with NewPipeExtractor and ExoPlayer, controlled from a phone browser over local Wi-Fi to paste links, search, queue, and seek; monochrome display styles, English and Italian. Tested on physical Rokid glasses. | [Repo](https://github.com/epicmario7133/rokid-youtube) · [APK](https://github.com/epicmario7133/rokid-youtube/releases/tag/v1.0.0) |
| `Rokid Virtual Display` | `Windows + Glasses` | Streams a 3:4 Windows virtual display to a 480x640 Rokid glasses app over local Wi-Fi, with temple controls for visibility and brightness. | [Repo](https://github.com/0suu/rokid-glasses-virtual-display) |
| `GlassCast` | `Phone / Windows + Glasses` | Streams an Android phone screen or a Windows monitor, window, region, or virtual display to Rokid glasses as Motion JPEG over local Wi-Fi, with tap-to-rotate and volume-key quality control; English and Russian builds. The optional Windows virtual display installs a third-party driver and enables test signing. | [Repo](https://github.com/ikkiteo/Rokid-Glasscast) · [Releases](https://github.com/ikkiteo/Rokid-Glasscast/releases/tag/v2.1.0) |
| `Photo to Mac` | `RV101 + Mac` | Captures a photo from Rokid AI Glasses RV101 and sends it directly to a Mac on the local network, without a phone or cloud service. | [Repo](https://github.com/ksuzukigh/rokid-photo-to-mac) |
| `Wi-Fi ON` | `RV101 Utility` | Standalone recovery app that turns Wi-Fi back on and reconnects RV101 to a saved network, including optional Rokid Control connection recovery. | [Repo](https://github.com/ksuzukigh/rokid-wifi-on) |
| `WifiScan` | `RV101 Utility` | Scans a Wi-Fi QR code with the glasses camera and saves the network through Android's Wi-Fi suggestion API; switching from an active network may require a tap in system settings. | [Repo](https://github.com/jackytianjp/WifiScan) |
| `Rokid FC` | `Game App` | NES/Famicom emulator for Rokid Glasses, with the game rendered on the glasses and a phone browser used as the controller over local Wi-Fi. | [Repo](https://github.com/qhduan/rokid-fc) |
| `Rokid Doom` | `Game App` | Standalone Doom port for Rokid glasses built on doomgeneric (Chocolate Doom), with display styles that keep enemies and items readable on the monochrome HUD, in-game Bluetooth controller pairing, and touchpad/keyboard input; plays Freedoom or your own WADs. Tested on physical Rokid glasses. | [Repo](https://github.com/epicmario7133/rokid-doom) · [APKs](https://github.com/epicmario7133/rokid-doom/releases/tag/v1.0.0) |
| `Finger Blade` | `Game App` | Fruit-slicing game played with a bare fingertip: on-glasses MediaPipe hand tracking, a momentum-based blade, and solid 3D fruit cut into halves, with no phone or network needed. Tested on physical Rokid glasses. | [Repo](https://github.com/ivanling92/rokid-finger-blade) · [APK](https://github.com/ivanling92/rokid-finger-blade/releases/tag/v1.1) |
| `Rokid Remote / Rokid Browser` | `Phone + Glasses` | Web browser for Rokid glasses controlled from an Android phone over Bluetooth, with trackpad input, scrolling, zoom, typing, bookmarks, history, WiFi management, and theater mode. | [Repo](https://github.com/Inplov/rokid-browser) |
| `Rokidglasses-HUD` | `Glasses App` | Chinese head-up utility for Rokid Glasses that uses accessibility and motion sensors to wake the display on head tilt and show a small time/date overlay. | [Repo](https://github.com/HagridANG/Rokidglasses-HUD) |
| `Rokid Shell` | `Glasses App` | Native file explorer for Rokid glasses with APK install flow and local HTTP transfer server. | [Repo](https://github.com/Anezium/Rokid-Shell) |
| `Glass Files` | `Glasses App · Commercial` | Browses, previews and restores files on Rokid Glasses; the paid unlock enables creating folders and renaming. Seven-day trial; one-time US$2 unlock, no automatic charge. | [Gumroad](https://fenixfire8.gumroad.com/l/pvnahd) · [APK](https://github.com/fenixfirereloaded/rokid-utilities-downloads/releases/download/rokid-utilities-2026-12-13/glass-files-rokid-1.0.1.apk) |
| `WiFi Drop` | `Glasses App · Commercial` | Receives files on Rokid Glasses from a browser using a PIN on trusted local Wi-Fi; the paid unlock enables starting new sessions. Seven-day trial; one-time US$2 unlock, no automatic charge. | [Gumroad](https://fenixfire8.gumroad.com/l/nvhpaa) · [APK](https://github.com/fenixfirereloaded/rokid-utilities-downloads/releases/download/rokid-utilities-2026-12-13/wifi-drop-rokid-1.0.1.apk) |
| `RokidAppMaker / GazeMou` | `Launcher / Input Tool` | Head-gesture cursor, wake mode, favorites, and app drawer utility for Rokid Glasses. | [Release](https://github.com/KUPdriveouter/RokidAppMaker/releases/tag/v1.6.0) |
| `rokid-ssh-terminal` | `Developer Tool` | Glasses-native SSH terminal and tmux control surface for Rokid glasses. | [Repo](https://github.com/bzerk/rokid-ssh-terminal) |
| `photoDel4rokidglasses` | `Utility App` | Simple utility to view and delete photos or videos directly on Rokid glasses. | [Repo](https://github.com/osagem/photoDel4rokidglasses) |
| `Rokid Manga Viewer` | `Reader App` | Manga and comic reader optimized for Rokid AR glasses, with direct ZIP loading, touchpad/DPAD/R08 controls, inverted-color mode, spread view, and saved reading progress. | [Repo](https://github.com/vyw00741/rokid-manga-viewer) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🍎 iOS apps

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `Rokid Lyrics iOS` | `iOS + Glasses` | Native SwiftUI companion for Rokid Lyrics with Spotify OAuth PKCE currently-playing lookup, synced lyrics provider fallback, local playback timeline controls, CXR-L integration, and IPA build workflows. | [Repo](https://github.com/Anezium/Rokid-Lyrics-iOS) |
| `RokidKeyboard` | `iOS + Glasses Input` | iPhone keyboard and touchpad companion for Rokid Glasses on YodaOS-Sprite, paired with a glasses-side BLE receiver, custom IME, accessibility cursor, and Hi Rokid-style gestures. | [Repo](https://github.com/mayacenote/RokidKeyboard) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🧪 Learning and experiments

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `Rokid Sokoban` | `AIUI Game` | Fifteen-level block-pushing puzzle game with head-motion and voice controls, progress saving and automatic recentering. | [Repo](https://github.com/xiongwenhao112/rokid-sokoban) |
| `Japanese Coach` | `AIUI Learning App` | Camera-based Japanese vocabulary learning agent with dictionary-backed word cards and pronunciation; physical-device validation varies by feature. | [Repo](https://github.com/xiongwenhao112/aiui-japanese-coach) |
| `GrabLingo` | `AIUI Learning Game` | English learning game with spoken real-world tasks, camera-based visual verification and progressively harder challenges. | [Repo](https://github.com/cnYui/GrabLingo) |
| `Kaoyan Flashcards` | `AIUI Learning App` | Offline gesture-controlled Chinese postgraduate entrance exam study cards across English, maths, politics and computing. | [Repo](https://github.com/TO10233/kaoyan-flashcards) |
| `Rokidgym` | `AIUI Fitness App` | Guided exercise routines with animated movement examples, timers, training history and optional AI workout planning. | [Repo](https://github.com/catbobyman/rokidgym) |
| `AIUI Sports Agents` | `AIUI Sports Apps` | Monorepo for separate running, cycling and indoor-rowing agents with a shared project hub; hardware and publishing status vary by agent. | [Repo](https://github.com/EasonZhu1997/AIUI-Sports-Agents) |
| `AIUI Head-Controlled Pinball` | `AIUI Game` | Lightweight 2D pinball-style game with head-motion charging and release, touchpad fallback and locally tested game logic. | [Repo](https://github.com/andaoking/aiui-pinball) |
| `Rokid Checkers` | `Glasses Game` | Single-player American checkers with three difficulty levels, swipe or on-device English voice controls, and three undos per Easy match. | [Repo](https://github.com/error0327/rokid-checkers) |
| `Apsis Warp Lab` | `RG-series Experiment · Closed Source` | Audio-reactive starfield/cockpit with IMU orientation and parallax for compatible RG-series glasses; signed Community Preview APK, local audio processing, and private application source. | [Repo](https://github.com/ridderek/Apsis-Warp-Releases) · [APKs](https://github.com/ridderek/Apsis-Warp-Releases/releases) |
| `OpenSQZ Glass / OpenGlass` | `Rokid Sensor App + Local Runtime` | Research platform with a real Rokid Android camera/audio collector, nearby-host multimodal inference, live session recording/replay, and open sensing/runtime resources. | [Repo](https://github.com/OpenSQZ/OpenGlass) |
| `Rokid Terminator HUD` | `RG Glasses Sci-fi Demo` | Camera2 face-tracking and IMU sci-fi HUD tested on RG-glasses/Android 12; scan dossiers and map coordinates are fictional visual effects, not identification or GPS. | [Repo](https://github.com/oldmelnick-afk/rokid-terminator-hud) · [APKs](https://github.com/oldmelnick-afk/rokid-terminator-hud/releases) |
| `Rokid Product Recognizer` | `Glasses Vision Prototype` | CameraX and bundled ML Kit image labeling display stabilized category/confidence text on the HUD; recognizes general image categories rather than product SKUs, with physical testing pending. | [Repo](https://github.com/aleluna080-oss/RokidProductRecognizer) · [CI builds](https://github.com/aleluna080-oss/RokidProductRecognizer/actions) |
| `Gesture Lab / Rokid Glasses` | `Native Hand Tracking + AIUI Experiments` | Native MediaPipe hand tracking with nine gestures, palm cursor/pinch controls, and test-clip capture/replay; the monorepo also includes AIUI starter and camera experiments. | [Repo](https://github.com/sses79/rokid-glasses) · [Native app](https://github.com/sses79/rokid-glasses/tree/main/gesture-native) |
| `Rokid Scan Vision` | `Glasses Prototype` | Standalone CameraX and EfficientDet Lite object detection running locally on the glasses, with calibrated numbered HUD targets and no phone detection pipeline. | [Repo](https://github.com/robhowden-sudo/Rokid-Scan-Vision) |
| `FERRY 20` | `Glasses Game` | Twenty-second ferry docking timing game controlled by one temple tap, tested on RG_glasses; build the APK locally. | [Repo](https://github.com/aym-same/ferry20) |
| `Takoyaki Pon` | `Glasses Game` | Thirty-second single-tap takoyaki sorting game for RG_glasses, distributed as source with a local APK build script. | [Repo](https://github.com/aym-same/takoyaki-pon) |
| `Glass Hunter 30` | `Glasses Game` | Thirty-second score game for catching starred objects with a temple tap on RG_glasses; build the APK locally. | [Repo](https://github.com/aym-same/glass-hunter-30) |
| `Star Pulse` | `Glasses Game` | Forty-five-second ring-and-star timing game built for the RG_glasses display and tap input; build the APK locally. | [Repo](https://github.com/aym-same/star-pulse) |
| `rokid-docscan-starter` | `Glasses + Phone + Backend Prototype` | Experimental document capture and short HUD answer flow with a glasses app, phone relay, and PC-side solver; latest end-to-end hardware path is not yet verified. | [Repo](https://github.com/TroroOrosi/rokid-docscan-starter) |
| `Memora_rokid` | `Learning App` | Immersive language learning app for Rokid glasses with HUD study flows and AI-assisted memory tools. | [Repo](https://github.com/e7naq3y/Memora_rokid) |
| `Rokid-DragonBallScouter` | `Glasses App` | Dragon Ball inspired scouter HUD with live face lock, pseudo-AR mode, and battle power reveal. | [Repo](https://github.com/Anezium/Rokid-DragonBallScouter) |
| `rokid-lc-hot100` | `Learning App` | Offline LeetCode Hot100 study assistant designed for Rokid AR glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-lc-hot100) |
| `rokid-mahjong-assistant` | `Glasses App` | Mahjong assistant adapted for Rokid AI glasses with camera recognition and AR suggestions. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-mahjong-assistant) |
| `rokid-music-score` | `Music Utility` | Piano score viewer packaged as an APK for Rokid RG-glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-music-score) |
| `cafeglasspoc` | `YodaOS-Sprite POC` | Hackathon barista recipe-guidance prototype for Rokid smart glasses, using USB-C screen mirroring, transparent black background, and touchpad/tap step navigation. | [Repo](https://github.com/leopaul29/cafeglasspoc) |
| `pua-simulator-glasses` | `Experience Prototype` | Multi-component Rokid glasses experience with first-person camera capture, cloud scene understanding, Dify agent orchestration, TTS/RTC voice interactions, and a companion web app. | [Repo](https://github.com/K-Drift/pua-simulator-glasses) |
| `dennou-munou-yousei-roki` | `Overlay Pet App` | Tiny experimental cyber-fairy companion for Rokid glasses that lives as a small Android overlay, idles with random animations, sleeps in screen corners, and toggles on launch. | [Repo](https://github.com/tenru-do/dennou-munou-yousei-roki) |
| `Rokikoma` | `Overlay Pet App` | Offline animated multi-legged robot companion for Rokid AI Glasses, with an original startup song, synchronized lyrics and dancing, and smooth wall, ceiling, jump, and observation animations. | [Repo](https://github.com/tenru-do/rokikoma) |
| `Lokizaru` | `Overlay Pet App` | Offline green desktop pet for Rokid AI Glasses with 65 transparent animation frames, random walking, jumping, sleeping, reactions, and built-in sounds. | [Repo](https://github.com/tenru-do/lokizaru) |
| `RokidSearchHelper` | `Learning App` | Android companion app for Rokid AR glasses focused on question search workflows, with robust dual-mode Bluetooth handling on newer Android builds. | [Repo](https://github.com/zxy7906052/RokidSearchHelper) |
| `RokidGames` | `Glasses App` | Retro-style mini-game collection for Rokid Glasses with monochrome pixel art, touchpad controls, and head-tracked gameplay. | [Repo](https://github.com/ARDings/RokidGames) |
| `ROKID SCAN` | `Glasses + Phone Prototype` | Experimental paired app that captures a glasses photo and sends it to a phone over the local network for face-recognition checks and result display. | [Repo](https://github.com/G0aT-Shen/rokid-ar-face-recognition) |
| `ROKID2 QR Recognition` | `Glasses + Phone Prototype` | Custom-app QR/OCR and device-maintenance-query workflow using direct local-network photo transfer between Rokid glasses and an Android phone, without CXR. | [Repo](https://github.com/G0aT-Shen/QR-Code-Recognition-Based-on-Rokid-AR-Glasses) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🏪 Catalog apps by EUNG SOFT

23 apps from the [EUNG SOFT Rokid catalog](https://eung.pe.kr/rokid/) and [GitHub app list](https://github.com/eung3392/eungsoft/tree/main/download/RokidGlasses).

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `EK Pilot` | `Game` | 3D flight mission game built around head-tilt controls. | [Details](https://eung.pe.kr/app-detail.html?app=ekpilot&type=RokidGlasses) |
| `EK Word Up` | `Learning App` | Hands-free vocabulary app for Rokid Glasses with shared study material support. | [Details](https://eung.pe.kr/app-detail.html?app=EKWordUp&type=RokidGlasses) |
| `TextHome` | `Launcher` | Simple text-first home launcher with wallpaper, clock, weather, battery, and text widgets. | [Details](https://eung.pe.kr/app-detail.html?app=TextHome&type=RokidGlasses) |
| `EKReader` | `Reader App` | Clean and intuitive e-book reader for Rokid Glasses. | [Details](https://eung.pe.kr/app-detail.html?app=EKReader&type=RokidGlasses) |
| `EK Live Cam` | `Camera App` | Live streaming utility for the Rokid glasses camera. | [Details](https://eung.pe.kr/app-detail.html?app=EKLiveCam&type=RokidGlasses) |
| `EK World Radio` | `Media App` | Streams global radio stations on Rokid Glasses, resumes the last station automatically, and requires Wi-Fi. | [Details](https://eung.pe.kr/app-detail.html?app=EKWorldRadio&type=RokidGlasses) |
| `EKHome` | `Launcher` | Custom home launcher app for Rokid Glasses. | [Details](https://eung.pe.kr/app-detail.html?app=EKHome&type=RokidGlasses) |
| `Persona` | `Analysis App` | Face and palm reading app combining data-driven analysis with traditional references. | [Details](https://eung.pe.kr/app-detail.html?app=Persona&type=RokidGlasses) |
| `Rokid Connect HUD (Glasses)` | `Navigation HUD` | Glasses-side navigation HUD app for T Map and Naver Map. | [Details](https://eung.pe.kr/app-detail.html?app=RokidConnectHud2&type=RokidGlasses) |
| `Rokid Connect HUD (Phone)` | `Phone Companion` | Phone companion app for the Rokid Connect HUD navigation workflow. | [Details](https://eung.pe.kr/app-detail.html?app=RokidConnectHud&type=RokidGlasses) |
| `Text Translation` | `Translation App` | Offline English-Korean text translation app. | [Details](https://eung.pe.kr/app-detail.html?app=Trans&type=RokidGlasses) |
| `Gemini Text Translate` | `Translation App` | Gemini-based online text translation app that recognizes text in the Rokid camera view and translates it into the system language. | [Details](https://eung.pe.kr/app-detail.html?app=TransG&type=RokidGlasses) |
| `EK Zoom` | `Vision Utility` | Magnifier and telescope-style camera zoom app. | [Details](https://eung.pe.kr/app-detail.html?app=zoom&type=RokidGlasses) |
| `EK Arrow` | `Game` | Mini archery game for Rokid Glasses. | [Details](https://eung.pe.kr/app-detail.html?app=EKArrow&type=RokidGlasses) |
| `EK Find Price` | `Shopping Utility` | Takes a photo and searches Naver for matching product prices. | [Details](https://eung.pe.kr/app-detail.html?app=EKFind&type=RokidGlasses) |
| `Matrix Vision` | `Camera Effect App` | Matrix-style visual filter app for Rokid Glasses. | [Details](https://eung.pe.kr/app-detail.html?app=MatrixVision&type=RokidGlasses) |
| `DcimWebServer` | `File Utility` | Local DCIM web server for browsing or downloading captured media from Rokid Glasses. | [Details](https://eung.pe.kr/app-detail.html?app=DcimWebServer&type=RokidGlasses) |
| `YourVoice` | `Voice Utility` | Voice-focused utility app for Rokid Glasses distributed through the EUNG catalog. | [Details](https://eung.pe.kr/app-detail.html?app=YourVoice&type=RokidGlasses) |
| `Talk with Pen` | `AI Assistant` | Gemini handwriting assistant that lets users write a question on paper, scan it with the Rokid camera, and read the answer on the glasses. | [Details](https://eung.pe.kr/app-detail.html?app=TalkWithPen&type=RokidGlasses) |
| `EK Meta Player` | `Web App Player` | Utility for running games and apps developed for Meta display on Rokid Glasses, with a built-in program list and QR-based custom app management. | [Details](https://eung.pe.kr/app-detail.html?app=EKMeta&type=RokidGlasses) |
| `EK Timer` | `Timer Utility` | Timer utility for Rokid Glasses distributed through the EUNG catalog. | [Details](https://eung.pe.kr/app-detail.html?app=EKTimer&type=RokidGlasses) |
| `EK Remover` | `Utility App` | Rokid Glasses utility app distributed through the EUNG catalog. | [Details](https://eung.pe.kr/app-detail.html?app=EKRemover&type=RokidGlasses) |
| `EKWeb / Dew Browser` | `Browser App` | Lightweight web browsing app for Rokid Glasses. | [Details](https://eung.pe.kr/app-detail.html?app=EKWeb&type=RokidGlasses) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🔌 Infra and bridges

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `Rokid Nexus` | `Glasses Hub + Android Plugin SDK` | Permanent glasses-side HUD and phone-side plugin platform that renders Android APK plugin activities without a separate glasses APK per plugin. | [Repo](https://github.com/Anezium/Rokid-Nexus) |
| `HassGlass` | `Home Assistant Bridge` | Design-stage HACS integration that aims to turn Rokid AR Glasses into a local Home Assistant Assist voice and HUD satellite, with notifications, gesture events, and glasses entities. | [Repo](https://github.com/constructorfleet/HassGlass) |
| `meeting-helper-rokid` | `OpenClaw Bridge App` | Standalone Rokid AI Glasses meeting assistant that streams mic audio over WebSocket to an OpenClaw gateway for transcription, summaries, quick Q&A, and a minimal recording HUD. | [Repo](https://github.com/KeithHello/meeting-helper-rokid) |
| `openclaw-rokid-glasses` | `Server Bridge` | SSE bridge that adapts Rokid AI App requests to an OpenAI-compatible OpenClaw stack. | [Repo](https://github.com/yi-john-huang/openclaw-rokid-glasses) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🇨🇳 China / Lingzhu ecosystem

Projects built around the Chinese Rokid Lingzhu platform. These may not work on global Rokid devices or accounts without access to Lingzhu custom agents.

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `FCR AI Glasses` | `CN / Lingzhu Inspection Workflow` | Rokid/Lingzhu and Coze inspection workflow using camera/voice input, QR context, and Python-generated final-check reports; includes demonstration material and workflow instructions. | [Repo](https://github.com/YiminHu26/fcr_ai_glasses) |
| `rokid-xiaozhi` | `CN / CXR-S App` | Chinese Xiaozhi AI voice conversation app for Rokid glasses, built with the Rokid CXR-S SDK and a cyberpunk matrix-style UI. | [Repo](https://github.com/mdloverm/rokid-xiaozhi) |
| `rokid-glasses-suite` | `CN / Lingzhu Suite` | Meta-suite for connecting Rokid Glasses and the Lingzhu platform to Home Assistant, OpenClaw, and Hermes/Rhasspy-style ecosystems. | [Repo](https://github.com/Hylouis233/rokid-glasses-suite) |
| `rokid-ha-control-kit` | `CN / Home Assistant Bridge` | Home Assistant control service for Rokid and Lingzhu SSE flows, with natural language control, entity allowlists, service allowlists, and audit logging. | [Repo](https://github.com/Hylouis233/rokid-ha-control-kit) |
| `rokid-lingzhu-openclaw` | `CN / OpenClaw Bridge` | Lingzhu-to-OpenClaw plugin that converts Lingzhu SSE requests into OpenClaw Chat Completions and streams responses back to the glasses. | [Repo](https://github.com/Hylouis233/rokid-lingzhu-openclaw) |
| `rokid-hermes-connector` | `CN / Hermes Bridge` | Bridge from Rokid Glasses and Lingzhu SSE input to Home Assistant Conversation or Hermes/Rhasspy MQTT intent payloads. | [Repo](https://github.com/Hylouis233/rokid-hermes-connector) |
| `rokid-hermes-bridge` | `CN / Hermes Bridge` | Bridge that connects Rokid AR glasses through the Lingzhu/Rizon SSE platform to a local Hermes Agent gateway, with voice dialogue, image input, context memory, and Cloudflare Tunnel deployment notes. | [Repo](https://github.com/xingdongcai/rokid-hermes-bridge) |
| `rokid-hermes` | `CN / Hermes Bridge` | FastAPI bridge that exposes Hermes Agent as a Rokid Lingzhu custom third-party agent, normalizing text/image/context payloads and streaming Rokid-compatible answer or tool-call events. | [Repo](https://github.com/RichLiao1112/rokid-hermes) |
| `fuluk-lingzhu` | `CN / Session Gateway Bridge` | Middleware that exposes Rokid Lingzhu custom-agent SSE and forwards voice/text requests to Fuluk Gateway's unified natural-language session API. | [Repo](https://github.com/springycloveting/fuluk-lingzhu) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 🧰 Templates and demos

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `AIUI 3DoF Spatial Menu` | `AIUI Demo` | Canvas 2D spatial menu using IMU quaternions, perspective projection and gaze dwell selection; rotational tracking only, without SLAM. | [Repo](https://github.com/twinkle10010/aiui-3dof-spatial-menu) |
| `AIUI ASR Pet Demo` | `AIUI Demo` | Minimal example of direct speech recognition and system wake-word callbacks using a two-page virtual-pet scenario. | [Repo](https://github.com/sengmitnick/aiui-asr-pet-demo) |
| `Glass3 SDK Demo` | `Glass3 SDK Examples` | Glasses/phone examples for camera capture/sharing, communication, ASR/TTS, device state, industrial vision, and audio/video streaming to a browser through WebRTC. | [Repo](https://github.com/RokidSuuport/glass3_sdk_demo) |
| `MUKUIL Field Report` | `Glasses + PC + Slack Demo` | Field-reporting demo that sends Rokid photos and optional transcribed voice comments through a PC relay to Slack, then routes thread replies back to the originating glasses. | [Repo](https://github.com/futosh-yamada-mukuil/rokid-scraft-demo-slack-app) |
| `GlassKit` | `Dev Suite` | Open-source Rokid-first dev suite for building real-time, vision-enabled smart glasses apps. | [Repo](https://github.com/RealComputer/GlassKit) |
| `GlassKit - Rokid Feature Demo` | `Example App` | Feature and control-pattern demo for Rokid Glasses, including voice commands and emulator-friendly input mapping. | [Folder](https://github.com/RealComputer/GlassKit/tree/main/examples/rokid-feature-demo) |
| `GlassKit - Rokid OpenAI Realtime` | `Example App` | Vision-enabled voice assistant demo for Rokid Glasses using the OpenAI Realtime API over WebRTC. | [Folder](https://github.com/RealComputer/GlassKit/tree/main/examples/rokid-openai-realtime) |
| `GlassKit - Rokid OpenAI Realtime + RF-DETR` | `Example App` | Rokid voice assistant demo that adds backend RF-DETR object detection for stronger visual understanding. | [Folder](https://github.com/RealComputer/GlassKit/tree/main/examples/rokid-openai-realtime-rfdetr) |
| `GlassKit - Rokid Overshoot` | `Example App` | Live scene-description HUD for Rokid Glasses that streams camera video to Overshoot and displays inference text. | [Folder](https://github.com/RealComputer/GlassKit/tree/main/examples/rokid-overshoot) |
| `GlassKit - Drink-making Coach` | `Example App` | Proactive Rokid Glasses assistant that combines Overshoot and OpenAI Realtime for drink-making guidance. | [Folder](https://github.com/RealComputer/GlassKit/tree/main/examples/rokid-overshoot-openai-realtime) |
| `GlassKit - RF-DETR Speedrun HUD` | `Example App` | Object-detection speedrun HUD for Rokid Glasses with hands-free split timing and backend RF-DETR inference. | [Folder](https://github.com/RealComputer/GlassKit/tree/main/examples/rokid-rfdetr) |
| `Rokid Weather` | `Phone + Glasses Sample` | CXR-L weather sample that gets a phone location and displays current conditions plus a three-day forecast in a Rokid Custom View; includes an optional AIUI weather card. | [Repo](https://github.com/G0aT-Shen/RokidGlasses-Weather-for-Android) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

### 📚 Developer resources

| Project | Type | What it does | Link |
| --- | --- | --- | --- |
| `AIUI Mono3D` | `3D Engine` | Monochrome AIUI 3D rendering engine with Canvas and MoonBit/WebAssembly rasterization, articulated models, animation and published device benchmarks. | [Repo](https://github.com/EasonZhu1997/AIUI-Mono3D) |
| `AIUI Chuzhao3D` | `3D Engine` | Offline Canvas 2D engine for stylized 3D characters and machines using ellipsoid geometry, joint animation and per-pixel visibility; RG2 demonstration documented. | [Repo](https://github.com/1977744311/aiui-chuzhao3d) |
| `NSH Platform Rokid` | `Rust / WebAssembly Platform` | Community Native Shell platform port for compiling Rust apps to WebAssembly and running them as Rokid AIUI pages; tested in the Ink simulator. | [Repo](https://github.com/JetSquirrel/nsh-platform-rokid) |
| `Rokid Screen Capture` | `Rokid Glasses + Windows` | ADB-based HUD capture with H.264 and WebCodecs preview, screenshots and recording; author reports up to 60 FPS. | [Repo](https://github.com/JiHanson1/rokid-screen-capture) |
| `Rokid Remote` | `Developer Tool` | DeepSeek Harness plugin and standalone web console with scrcpy mirroring, device controls and UXR camera/test-mode tooling. | [Repo](https://github.com/FireHappy/rokid-remote) |
| `Rokid Pioneer` | `Developer Guide` | Multilingual AIUI development and hackathon starter kit with build, test and Agent Store publishing guidance. | [Repo](https://github.com/BreezeLife/rokid-dev-start-kit) |
| `Kariuss Max Headtracking` | `Rokid Max + Windows` | USB IMU head tracking for Rokid Max on Windows with FreeTrack/TrackIR simulator output, mouse-control mode, calibration, and recenter controls; this targets Max rather than RV101. | [Repo](https://github.com/KhangNguyen1307/Rokid-max-Headtracking) · [Windows download](https://github.com/KhangNguyen1307/Rokid-max-Headtracking/releases) |
| `rokid-yoda` | `Development Workspace` | RV101/YodaOS-Sprite research notes, CXR SDK documentation, a starter HUD app, and phone/glasses Home Assistant voice-control examples requiring a separate backend. | [Repo](https://github.com/Youfengxu/rokid-yoda) |
| `EUNG SOFT Web Install` | `Web Installer` | Browser-based WebUSB installer for APK sideloading, plus file upload helpers for apps like EK Reader, TextHome, and EK Word Up. | [Site](https://eung.pe.kr/web-install/) |
| `client-glasses` | `OS / Firmware Tooling` | Rokid AR glasses OS and firmware tooling with Android services, capture/file sync, tracing, power and touchpad daemons, wake-word assets, and rooted firmware build scripts. | [Repo](https://github.com/jaskier-os/client-glasses) |
| `client-phone` | `Phone Companion Tooling` | Companion Android app for the glasses + phone assistant stack, handling Bluetooth relay, backend WebSocket orchestration, chat, notifications, navigation, and WebRTC audio. | [Repo](https://github.com/jaskier-os/client-phone) |
| `RokidAIGlassesUnityBridge` | `Unity Plugin` | Unity Android plugin wrapping Rokid CXR-L `client-l` so phone-based Unity apps can authenticate through Rokid AI App, capture glasses photo/audio streams, and drive CustomView UI. | [Repo](https://github.com/ARDings/RokidAIGlassesUnityBridge) |
| `rokid-glasses-analysis` | `Research Docs` | System analysis and reverse-engineering notes for Rokid AI glasses. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-glasses-analysis) |
| `rokid-glasses-control` | `Control Tool` | ADB + scrcpy tooling to view and control Rokid AI glasses from macOS. | [Folder](https://github.com/bcefghj/rokid-collection/tree/main/rokid-glasses-control) |
| `Rokid Control for macOS` | `RV101 + macOS` | Mac app to mirror and control Rokid AI Glasses RV101 over USB or Wi-Fi with ADB and scrcpy, including a camera-backed or black-background view. | [Repo](https://github.com/ksuzukigh/rokid-mac-control) |
| `Rokid Control for Windows` | `RV101 + Windows` | In-progress Windows 11 port of Rokid Control, with ADB connection, mouse and keyboard input, and tested capture/compositing components; live hardware capture is still pending. | [Repo](https://github.com/ksuzukigh/rokid-windows-control) |
| `RokidLiveView` | `RV101 + macOS` | macOS recorder and compositor that combines the RV101 camera stream and HUD display through ADB and scrcpy to approximate the wearer view. | [Repo](https://github.com/hacha/RokidLiveView) |
| `rokid-private-tts-kit` | `Android Library` | Reusable Android client for the private Rokid Glasses TTS binder, with a minimal sample app for bind, speak, and stop checks. | [Repo](https://github.com/bzerk/rokid-private-tts-kit) |
| `rokid-docs` | `Documentation` | Community-maintained Rokid development docs covering SDKs, internals, hardware notes, and reverse-engineered references. | [Repo](https://github.com/buildwithfenna/rokid-docs) |
| `smart-glasses-rokid` | `Agent Skill` | Coding-agent skill for Android phone apps that show text on Rokid Glasses and read their microphone with CXR-L through Hi Rokid, written from Rokid's docs and not yet tested on hardware. | [Folder](https://github.com/hinty-eu/smart-glasses-skills/tree/main/skills/smart-glasses-rokid) · [Repo](https://github.com/hinty-eu/smart-glasses-skills) |

<p align="right"><a href="#table-of-contents">⬆ back to top</a></p>

---

## ✏️ Add your project

Pull requests are welcome. If you built something for Rokid glasses, open a PR and add a row to the relevant section.

**Format:**

```md
| `Project Name` | `Type` | One short sentence explaining what it does. | [Repo](https://github.com/you/project) |
```

**Commercial or closed-source projects** are welcome as long as the row says so: add `· Commercial` to the Type, state the pricing model in one clause, and link something verifiable (store page, product site with a demo, or a releases repo). Entries are listed as-is and are not reviewed or endorsed.

**Bonus points if your repo includes:**

- screenshots or short demo videos
- install instructions
- APK release artifacts when possible
- device compatibility notes

---

## Missing something?

If you know a Rokid project that belongs here and it is not listed yet:

1. open a pull request
2. or open an issue with the repo link

The goal is simple: make `awesome-rokid` the best starting point for exploring the Rokid app ecosystem.

## License

This list is licensed under [CC BY 4.0](LICENSE). You are free to share and adapt it with attribution to Anezium.
