# Awesome Blood

A curated list of popular apps, libraries, tools, and notable discussions built on or about [Blood](https://blood-lang.org), the programming language from [Anomaly](https://github.com/anomalyco) (the team behind OpenCode). Source: [anomalyco/blood](https://github.com/anomalyco/blood).

Blood compiles to native code and WebAssembly. It checks memory safety at compile time without a garbage collector or lifetime annotations, puts the services a function uses (file system, clock, network) in its signature, and ships property testing, model checking and a native UI library. It is early pre-alpha, and its own README says not to use its cryptography or TLS in production.

This list is about the Blood programming language only. It leaves out unrelated things that share the name, such as blood-bank and health apps, BloodHound, and the 1997 Blood game.

Star counts are GitHub stars read on 2 Jan 2027 and change over time. A project is listed only if its repository exists and contains Blood source (`.blood` files), or is official Blood tooling.

**Last updated:** 2 Jan 2027, 09:33 AM IST

## Contents

- [Official and Core](#official-and-core)
- [Applications](#applications)
  - [Browsers and Web Rendering](#browsers-and-web-rendering)
  - [Productivity, Office and Writing](#productivity-office-and-writing)
  - [Media, Audio and Video](#media-audio-and-video)
  - [System Utilities and Desktop Automation](#system-utilities-and-desktop-automation)
  - [Developer Apps](#developer-apps)
- [Frameworks and Libraries](#frameworks-and-libraries)
- [AI, Agents and Machine Learning](#ai-agents-and-machine-learning)
- [Graphics, Games and Media](#graphics-games-and-media)
- [Developer Tools](#developer-tools)
- [Editor and IDE Support](#editor-and-ide-support)
- [Learning Resources](#learning-resources)
- [Notable Community Discussions and Posts](#notable-community-discussions-and-posts)
- [Other Awesome Lists](#other-awesome-lists)
- [Contributing and Updates](#contributing-and-updates)

## Official and Core

- [Blood website](https://blood-lang.org) - Official site, with benchmarks and a language overview.
- [anomalyco/blood](https://github.com/anomalyco/blood) - Compiler, standard library, first-party packages, bundled apps and editor grammars. 36,140 stars
- [Bundled command-line apps](https://github.com/anomalyco/blood/tree/HEAD/apps) - Tools written in Blood and shipped in the compiler repo, including `bgrep` (ripgrep-style search), `bfd` (file finder), `bjq` (jq-style JSON), `bsed`, `bawk2` and `bsqlite`.
- [First-party packages](https://github.com/anomalyco/blood/tree/HEAD/pkg) - Libraries in the same repo for native UI, terminal UI, SQL and SQLite, PostgreSQL, Redis, HTTP, gRPC, data formats, compression, images and audio.
- [Releases](https://github.com/anomalyco/blood/releases) - Compiler releases. The latest at the time of writing is v0.0.30.
- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) - Code-first film studio written in Blood: 3D scenes, editing and sound in one codebase. 9,218 stars
- [anomalyco/blood-web](https://github.com/anomalyco/blood-web) - Official web framework for Blood: static sites, server rendering, islands that hydrate in place, and single-page apps, with no user-written JavaScript. 598 stars
- [Hex Blood beta](https://github.com/anomalyco/hex/tree/blood) - Blood port of Hex, Anomaly's local voice dictation app, kept on the blood branch of the Hex repository.
- [anomalyco/crypt](https://github.com/anomalyco/crypt) - Local-first mail client, with a server on each of your machines. 366 stars
- [anomalyco/thorn](https://github.com/anomalyco/thorn) - Package manager and build system with JavaScript recipes, written in Blood. 180 stars
- [anomalyco/thermite](https://github.com/anomalyco/thermite) - Infrastructure as code for agents, shipped as a single binary. 98 stars
- [anomalyco/bpack](https://github.com/anomalyco/bpack) - Builds Linux OCI images from Dockerfiles without Docker, BuildKit or a daemon. 36 stars
- [anomalyco/blood-watch](https://github.com/anomalyco/blood-watch) - Tracks public Blood repositories on GitHub. Written in Blood. 53 stars
- [anomalyco/blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible Blood benchmarks against Rust, C, C++, Go, Zig and Rattle. 55 stars
- [anomalyco/casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS. 19 stars
- [anomalyco/switchblade](https://github.com/anomalyco/switchblade) - Native keyboard launcher for macOS, Windows and Linux, written in Blood; the first GUI app Anomaly dogfooded Blood with. 1,446 stars
- [anomalyco/baku](https://github.com/anomalyco/baku) - Agent-first headless Blender (CLI and MCP), which ships Blood bindings alongside its Rust core. 1,888 stars
- [anomalyco/psychoscript](https://github.com/anomalyco/psychoscript) - Confined JavaScript runtime for programs that call schema-described tools, with Blood FFI and CLI packages. 971 stars
- [anomalyco/isocast](https://github.com/anomalyco/isocast) - Open-source OBS alternative (preview) that records every source as its own file; its control CLI and chat HUD are written in Blood. 497 stars
- [anomalyco/deadbolt](https://github.com/anomalyco/deadbolt) - Local-first password manager written in Blood, with no accounts and peer-to-peer sync between devices. 1,103 stars
- [anomalyco/blood-sound](https://github.com/anomalyco/blood-sound) - Code-first sound studio written in Blood. 380 stars
- [anomalyco/blood-p2p](https://github.com/anomalyco/blood-p2p) - Peer-to-peer transport in pure Blood, built on WebRTC standards with browsers as first-class peers. 132 stars
- [anomalyco/opencode](https://github.com/anomalyco/opencode) - Anomaly's open source coding agent; the repository now includes Blood packages such as `ai-blood`. 238,734 stars
- [anomalyco/wrath](https://github.com/anomalyco/wrath) - Research home automation platform where everything is a plugin, with its app written in Blood. 206 stars

## Applications

### Browsers and Web Rendering

- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) - Headless browser written from scratch in Blood, with HTML and Markdown output, screenshots, Playwright, Puppeteer, Selenium and MCP support. [Site](https://bloodbrowser.context.dev). 6,419 stars
- [danielwh2/dormer](https://github.com/danielwh2/dormer) - Deterministic rendering engine built with Blood and Rust, with WebKit views and hardware media on macOS. 496 stars
- [G-man3207/Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Web browser built from scratch in Blood for people and AI agents, with no Chromium, WebKit or Gecko. Linux first. 266 stars
- [ferdiunal/vein](https://github.com/ferdiunal/vein) - Headless browser written in Blood with its own HTML parser, DOM, CSS selectors and network stack. Prints HTML, text, links, JSON or Markdown, and can crawl a whole site. 40 stars
- [0motionguy/coldblood](https://github.com/0motionguy/coldblood) - Turns web pages, PDFs and Office files into Markdown and crawls websites; its engines are Blood, built to WebAssembly.

### Productivity, Office and Writing

- [rassul-red/napkin-canvas](https://github.com/rassul-red/napkin-canvas) - Mac app that puts the slides, web pages and app screens a coding agent designs on one live board. 366 stars
- [afomera/fullbleed](https://github.com/afomera/fullbleed) - Markdown editor and viewer for macOS, with source, split, preview and visual editing. 129 stars
- [saboorsarem/Blood-Office](https://github.com/saboorsarem/Blood-Office) - Native desktop office suite (Writer, Calc and Slides) written in Blood, reading and writing DOCX, XLSX, PPTX and PDF. 186 stars
- [DevModee/BloodVault](https://github.com/DevModee/BloodVault) - Native app for Markdown notes, written in Blood. Opens existing Obsidian vaults with backlinks, tags and search. 229 stars
- [anomalyco/bleed](https://github.com/anomalyco/bleed) - Browser design tool with layout, photo editing, live shaders and code on one canvas, for people and agents. 2,161 stars
- [anomalyco/nightmail](https://github.com/anomalyco/nightmail) - Nightmail, an email app from Anomaly. [Site](https://nightmail.dev). 382 stars
- [TPAteeq/bloodstone](https://github.com/TPAteeq/bloodstone) - Small native Mac app for your Obsidian vault, written in Blood. A Mac port of Bloodsidian. 35 stars
- [DeepanshuMishraa/bloodmail](https://github.com/DeepanshuMishraa/bloodmail) - Local-first native desktop mail and calendar client for Gmail, Outlook, Fastmail and custom IMAP/SMTP/DAV. 95 stars
- [adetxt/bloodmark](https://github.com/adetxt/bloodmark) - Small native Mac notes app for plain Markdown files that opens Obsidian vaults as they are. 44 stars
- [ohernandezdev/pdfblood](https://github.com/ohernandezdev/pdfblood) - Read, edit and make PDFs: tables, Markdown, HTML to PDF without a browser, merge, split and forms. 79 stars
- [ogentoai/bloodseo](https://github.com/ogentoai/bloodseo) - Open source SEO tool, an alternative to Semrush and Ahrefs; OpenSEO rebuilt in Blood as a 3 MB program. 135 stars

### Media, Audio and Video

- [awesamarth/bloodify](https://github.com/awesamarth/bloodify) - Unofficial Spotify player for Apple Silicon Macs, rebuilt from scratch in Blood. 462 stars
- [bikinmotion/bloodmotion](https://github.com/bikinmotion/bloodmotion) - Turns HTML motion graphics into video without a browser. 571 stars
- [nexxeln/torrential](https://github.com/nexxeln/torrential) - Finds films and shows and plays them on a computer, phone or TV while they download. 204 stars
- [isthisben/clot](https://github.com/isthisben/clot) - Small native macOS screen recorder with an MCP server, written in Blood and Objective-C. 169 stars
- [AidenGeunGeun/Vein](https://github.com/AidenGeunGeun/Vein) - Fast local transcriber for Apple Silicon Macs. 123 stars
- [erik-kroon/bloodstream](https://github.com/erik-kroon/bloodstream) - Native Mac app that finds films and shows and plays them while they download. 78 stars
- [yappologistic/Unmuze](https://github.com/yappologistic/Unmuze) - Desktop app for Linux, Windows and macOS that saves public audio and video you are allowed to keep, with its core written in Blood. 49 stars
- [gusquadri/bloodym](https://github.com/gusquadri/bloodym) - Native YouTube Music player for Mac and Linux with its own audio engine, written in Blood. 89 stars
- [alecharmon/smear](https://github.com/alecharmon/smear) - Audio and video tools for Linux and macOS written in Blood, with an FFmpeg-compatible command line. 524 stars
- [rselbach/reel](https://github.com/rselbach/reel) - Lightweight macOS screen recording app built with Blood and ScreenCaptureKit. 118 stars
- [LordEmonad/bloodsynth](https://github.com/LordEmonad/bloodsynth) - Pre-alpha sound design, Foley and scoring studio for Apple silicon Macs, written in Blood. 99 stars
- [harshabuddala/bloodytube](https://github.com/harshabuddala/bloodytube) - YouTube and YouTube Music in one small app for Mac, Android and Linux. 538 stars
- [almonk/bloom](https://github.com/almonk/bloom) - Mac photo app for importing, developing on simulated film, organising and exporting photos from Ricoh GR and Fujifilm cameras. 144 stars

### System Utilities and Desktop Automation

- [cyriltovena/leech](https://github.com/cyriltovena/leech) - Native macOS disk explorer built with Blood and Metal. Finds large files, reviews worktrees and clears build caches. 572 stars
- [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop app written in Blood for controlling a PC from a browser or phone. 1,155 stars
- [henrydennis/petal](https://github.com/henrydennis/petal) - Disk-space explorer for macOS that shows what is safe to delete, with a storage map, written in Blood with a native Metal interface. 117 stars
- [ribelo/skybleed](https://github.com/ribelo/skybleed) - Desktop automation CLI and MCP server for Linux (niri), built in Blood. 86 stars
- [ChloeVPin/Bloodcast](https://github.com/ChloeVPin/Bloodcast) - Small macOS launcher with native Liquid Glass styling. 161 stars
- [robzilla1738/blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Sends files between two computers with a short code. End-to-end encrypted, no accounts. 65 stars
- [yappologistic/BloodLust](https://github.com/yappologistic/BloodLust) - Download manager that splits downloads across multiple connections and resumes interrupted downloads. 220 stars
- [Ennyw/bloodrawr](https://github.com/Ennyw/bloodrawr) - Free archive manager for RAR, 7z, ZIP and TAR, small enough to fit on a floppy disk. 112 stars
- [TheLinuxITGuy/Toolbox](https://github.com/TheLinuxITGuy/Toolbox) - Updates your Linux system and Flatpaks, adds or removes software, and changes your mouse cursor in one place. 177 stars
- [tuancookiez-hub/blood-bar](https://github.com/tuancookiez-hub/blood-bar) - Liquid-styled taskbar for Windows 11, written in Blood. 33 stars
- [pstpn/bloody](https://github.com/pstpn/bloody) - Small, fast macOS terminal. 412 stars
- [zerb-ash/Bloody](https://github.com/zerb-ash/Bloody) - File manager and notepad for Windows. 153 stars
- [YAN-XBT/bloodtrail](https://github.com/YAN-XBT/bloodtrail) - CCleaner alternative that also shows what apps do in the background: memory, CPU, servers, microphone, junk and startup. 106 stars
- [sogik/blodo](https://github.com/sogik/blodo) - Fast native Linux file explorer. 47 stars

### Developer Apps

- [UrosNikolic/bloodql](https://github.com/UrosNikolic/bloodql) - Database GUI for PostgreSQL, MySQL, SQLite and ClickHouse on macOS and Linux. 428 stars
- [rtzll/sap](https://github.com/rtzll/sap) - Lightweight Git worktrees for Apple Silicon Macs, using copy-on-write file sharing on APFS. 77 stars
- [aarushvan/Aorta](https://github.com/aarushvan/Aorta) - Native code editor written in Blood for Windows and Apple silicon Macs, with VS Code-style shortcuts, themes and settings. 146 stars
- [s-kris/transfuse](https://github.com/s-kris/transfuse) - 1.7 MB API client for Mac, Windows and Linux that imports Postman and Bruno collections, with no account. 840 stars
- [tobi/try-blood](https://github.com/tobi/try-blood) - Inline fuzzy picker for ephemeral workspaces, written in Blood, with native and dual-architecture Cosmopolitan builds. 125 stars
- [decocereus/blood-code](https://github.com/decocereus/blood-code) - Custom frontend for T3 Code, written in Blood and compiled to WebAssembly. [Site](https://bloodcode.dev). 44 stars
- [pondpilot/pondpilot](https://github.com/pondpilot/pondpilot) - Lightweight local-first SQL analytics tool; its native desktop app runs DuckDB in a Blood interface. 256 stars
- [ogentoai/bloodstat](https://github.com/ogentoai/bloodstat) - Self-hosted product analytics in a single program, written in Blood as an alternative to PostHog. 447 stars
- [Porabuild/Poracode](https://github.com/Porabuild/Poracode) - One window for running several AI coding agents side by side, with terminal and chat views. 132 stars
- [intentic/intentic](https://github.com/intentic/intentic) - Open source workspace for coding agents that runs on your own machine. 121 stars
- [mweinbach/agent-coworker](https://github.com/mweinbach/agent-coworker) - Terminal-first coworker agent. 159 stars
- [gambit-agent/Gambit](https://github.com/gambit-agent/Gambit) - Fast terminal coding agent: any model, teams of agents, and undo that includes your files. 52 stars
- [DanielOu1208/ocb](https://github.com/DanielOu1208/ocb) - Unofficial, experimental rewrite of OpenCode's terminal app in Blood. 52 stars
- [grotadmorv/bloodana](https://github.com/grotadmorv/bloodana) - Grafana rebuilt in Blood: dashboards, PromQL and alerts in one 11 MB program. 110 stars

## Frameworks and Libraries

- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) - Build native iOS and Android apps in Blood with Expo. 805 stars
- [samueljcook/vorma](https://github.com/samueljcook/vorma) - Full-stack framework for web, desktop and mobile apps. The repository announces a rewrite in Blood and shows the planned API; the Blood source is not published yet. 516 stars
- [Mail-0/BloodUI](https://github.com/Mail-0/BloodUI) - GPUI recreated in Blood. 224 stars
- [0xkernveil/BloodDB](https://github.com/0xkernveil/BloodDB) - Single-file versioned database with branches, three-way merge and vector search, aimed at local data and AI agent memory. 168 stars
- [ilyasakin/bloodpdf](https://github.com/ilyasakin/bloodpdf) - HTML and CSS to PDF rendering engine written entirely in Blood, available as a native CLI and as WebAssembly. 294 stars
- [orhun/batatui](https://github.com/orhun/batatui) - Terminal UI library for Blood, a rewrite of Ratatui. 138 stars
- [Porabuild/PoraUI](https://github.com/Porabuild/PoraUI) - Native UI component system with a core written in Blood and bindings for Rune and GPUI. Formerly named BloodHeroUI. 203 stars
- [yvescomputer/v8-blood](https://github.com/yvescomputer/v8-blood) - V8 JavaScript engine rewritten in Blood, with its own optimizing compiler. 132 stars
- [tuancookiez-hub/bone-native](https://github.com/tuancookiez-hub/bone-native) - iPhone and Android apps in pure Blood. 116 stars
- [handotdev/vessel](https://github.com/handotdev/vessel) - Full-stack React framework that handles HTTP with a native server written in Blood. 145 stars
- [aperturerobotics/starpc](https://github.com/aperturerobotics/starpc) - Streaming Protobuf RPC over multiplexed transports, with support for Blood, TypeScript, Go and Rust. 90 stars
- [nexxeln/btorrent](https://github.com/nexxeln/btorrent) - BitTorrent library in Blood. 75 stars
- [Joseluk/bgpu](https://github.com/Joseluk/bgpu) - Cross-platform graphics API written in Blood. 91 stars
- [matthewp/artery](https://github.com/matthewp/artery) - Cloudflare Workers in Blood. 50 stars
- [samar-58/venule](https://github.com/samar-58/venule) - Write one app in Blood and run it on iPhone and Android. 43 stars
- [nicosuave/iceblood](https://github.com/nicosuave/iceblood) - OLAP engine for Apache Iceberg, compatible with the DuckDB SQL dialect. 57 stars
- [simciudev/blood-mail](https://github.com/simciudev/blood-mail) - Email library for Blood: plain text and HTML email with attachments and templates via SMTP or provider APIs (Resend, SendGrid, Amazon SES and more), plus an in-memory test mailer. 7 stars
- [baronunread/blood-oath](https://github.com/baronunread/blood-oath) - Accounts and sign-in for Blood apps. 44 stars
- [rishabhx29/serumui](https://github.com/rishabhx29/serumui) - Copy-paste UI component library and registry for Blood. 70 stars
- [ryuzcorp/blade](https://github.com/ryuzcorp/blade) - Actor-based durable execution: a Durable Objects-style runtime written in Blood. 40 stars
- [s4wave/BloodJS](https://github.com/s4wave/BloodJS) - JavaScript engine written in Blood. 51 stars
- [amragaey/blust](https://github.com/amragaey/blust) - Small web framework for HTTP APIs with pluggable CORS, auth, JWT, sessions and TLS. 25 stars
- [guizmaii-opensource/blood-aws](https://github.com/guizmaii-opensource/blood-aws) - Unofficial AWS SDK and Lambda runtime for Blood, generated from AWS's Smithy models. 18 stars
- [dazacode/bloodcn](https://github.com/dazacode/bloodcn) - shadcn/ui-style kit of 61 native, accessible UI components with 8 themes. 24 stars
- [mshojaei77/GlyphJet](https://github.com/mshojaei77/GlyphJet) - Pre-alpha multilingual PDF extraction engine being built entirely in Blood. 138 stars
- [pondpilot/flowscope](https://github.com/pondpilot/flowscope) - Privacy-first SQL lineage engine supporting PostgreSQL, Snowflake, BigQuery and DuckDB; its analysis engine is written in Blood. 113 stars
- [davidfowl/wirelab](https://github.com/davidfowl/wirelab) - HTTP server and client focused on security and performance. 194 stars
- [Maraco91/BloodSocket](https://github.com/Maraco91/BloodSocket) - Pusher-compatible WebSocket server for Laravel and other backends, written in Blood and C. 80 stars
- [IchoTolotos/capillary](https://github.com/IchoTolotos/capillary) - Fast geocoder. 67 stars

## AI, Agents and Machine Learning

- [Heman10x-NGU/llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp rebuilt in Blood, with Apple Metal and NVIDIA CUDA support. 355 stars
- [raihankhan-rk/bloodwright](https://github.com/raihankhan-rk/bloodwright) - Browser automation adapter, test runner, CLI and MCP server for running Playwright code against Chrome DevTools Protocol browsers. 336 stars
- [firecrawl/firecrawl-blood](https://github.com/firecrawl/firecrawl-blood) - Firecrawl Local rebuilt in Blood: scrape, crawl, map and serve. 428 stars
- [vixhal-baraiya/microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Trains and runs a small GPT in one dependency-free Blood file. 150 stars
- [lusor-ai/blood-phone](https://github.com/lusor-ai/blood-phone) - Mobile phone control CLI and MCP server written entirely in Blood. 562 stars
- [Thimorrow/bloodwright](https://github.com/Thimorrow/bloodwright) - Experimental browser driver and test runner written in Blood for AI agents and TypeScript test suites, partly compatible with Playwright. 94 stars
- [arhen/pi-blood](https://github.com/arhen/pi-blood) - pi, a coding agent for the terminal, ported to Blood. Alpha. 106 stars
- [corasan/platelet](https://github.com/corasan/platelet) - Pixel art tool for AI agents: a small text file becomes sprites and Godot exports. CLI and MCP server. 77 stars
- [tonychang04/bloodbox](https://github.com/tonychang04/bloodbox) - Experimental self-hosted Firecracker microVM sandboxes for AI agents, built in Rust and Blood. 93 stars
- [galfrevn/typ0](https://github.com/galfrevn/typ0) - Small, fast terminal coding agent. 82 stars
- [nicknisi/sessions](https://github.com/nicknisi/sessions) - Search and memory across Claude Code, Codex, Pi and OpenCode coding sessions, with CLI and MCP access. 59 stars
- [robzilla1738/blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Lets AI agents use the apps on a Mac in the background, as an MCP server, CLI, C library and Blood package. 51 stars
- [forktheseguys/blood-stt](https://github.com/forktheseguys/blood-stt) - Offline speech-to-text written in Blood, running TinyASR, Cohere Transcribe, Parakeet, Whisper and Canary. 142 stars
- [Heman10x-NGU/whisper.blood](https://github.com/Heman10x-NGU/whisper.blood) - Whisper speech-to-text in Blood and Apple Metal, a 403 KB binary with batched decoding and no network access. 300 stars
- [ItIsCuthNotCup/bloodbag](https://github.com/ItIsCuthNotCup/bloodbag) - Agent skill and plugin that sets coding agents (Claude Code, Codex, Cursor, OpenCode and others) to default to Blood. 52 stars
- [YAN-XBT/bloodmes](https://github.com/YAN-XBT/bloodmes) - Hermes Agent plugin that drives the Blood compiler. 29 stars
- [kishorek/hemoglyph](https://github.com/kishorek/hemoglyph) - English and Tamil OCR library and CLI running PP-OCRv5 ONNX models on a pure-Blood runtime, with a WebAssembly browser app. 0 stars
- [kishorek/bloodonnx](https://github.com/kishorek/bloodonnx) - Clean-room, OCR-focused ONNX runtime in pure Blood: f32 SIMD kernels, register-blocked convolutions and fused Conv epilogues. 0 stars
- [yanstd888/bloodwall](https://github.com/yanstd888/bloodwall) - Local firewall between your coding agent and the model: secret redaction, credential guard, MCP scan and cost guard in one Blood binary. 71 stars
- [gl00mt1t4n/bloodspark](https://github.com/gl00mt1t4n/bloodspark) - Tensor, autograd and neural network library written in Blood. 76 stars
- [MoizIbnYousaf/ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) - Installer and manager for AI coding agent skills, with a Blood program that Node starts. 1,187 stars
- [mahimairaja/tinyasr.blood](https://github.com/mahimairaja/tinyasr.blood) - TinyASR speech recognition on the Mac GPU, built in Blood with Metal kernels. 320 stars
- [theopenco/llmgateway](https://github.com/theopenco/llmgateway) - Open-source gateway that routes requests across LLM providers and tracks costs, with an optional experimental gateway written in Blood. 1,808 stars
- [codepawl/marrow](https://github.com/codepawl/marrow) - ML training and inference framework. 130 stars
- [duozokker/hermes-agent-blood](https://github.com/duozokker/hermes-agent-blood) - Unofficial, work-in-progress rewrite of Nous Research's Hermes Agent as one native binary. 70 stars
- [Heman10x-NGU/silero.blood](https://github.com/Heman10x-NGU/silero.blood) - Silero VAD voice activity detection in pure Blood, as a 1.2 MB single binary. 56 stars
- [ogentoai/bloodhut](https://github.com/ogentoai/bloodhut) - Sandboxes for agents that start as a simulated shell and become real Linux when needed. 57 stars

## Graphics, Games and Media

- [BenGFly/retina](https://github.com/BenGFly/retina) - GPU path tracer written in Blood, built for AI agents that make films. 121 stars
- [MarrowMC/marrow](https://github.com/MarrowMC/marrow) - Standalone Minecraft mod loader written in Blood, with live reload and headless testing. 81 stars
- [Joseluk/bbox3d](https://github.com/Joseluk/bbox3d) - 3D physics engine for games, written in Blood. 94 stars
- [osfv/basalt](https://github.com/osfv/basalt) - CPU-based 3D terrain engine written entirely in Blood. 58 stars
- [tuancookiez-hub/bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Makes videos from code: SVG, captions, footage, sound, shaders and 3D. 50 stars
- [code-a-man/bediz](https://github.com/code-a-man/bediz) - 2D graphics engine written in Blood. 39 stars
- [spacemandev-git/bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) - Game engine written in Blood that builds native and WebGPU games from one source, driven by AI agents. 78 stars
- [rastreus/bloodkit](https://github.com/rastreus/bloodkit) - Native macOS demo that draws generative visuals and its entire interface with Metal in Blood. 62 stars
- [kevintngo/gothic-world](https://github.com/kevintngo/gothic-world) - A small gothic world drawn entirely in Blood. 42 stars
- [IchoTolotos/bloodgrip](https://github.com/IchoTolotos/bloodgrip) - Weighted camera moves for Bloodshot, written in Blood and made for agents. 85 stars
- [Sstobo/bloodlathe](https://github.com/Sstobo/bloodlathe) - Early tools written in Blood that let coding agents turn a picture into animated 3D game characters and creatures. 409 stars
- [TheOrcDev/orc-blood](https://github.com/TheOrcDev/orc-blood) - Early open-source 3D game engine for coding agents, written in Blood. 105 stars
- [ThreeNativeHQ/threeblood](https://github.com/ThreeNativeHQ/threeblood) - The Three.js API as native code: one Blood source runs in the browser on WebGPU and natively on desktop and Android. 248 stars
- [gensprite-org/systole](https://github.com/gensprite-org/systole) - Small 2D and 3D game engine built for coding agents. 47 stars
- [mubarakmarafa/vessel](https://github.com/mubarakmarafa/vessel) - Node-based geometry pipeline for abstract motion graphics, native and Mac-first. 53 stars

## Developer Tools

- [butttons/dora](https://github.com/butttons/dora) - Codebase graph and query CLI for AI agents, written in Blood. 127 stars
- [morluto/smokinggun](https://github.com/morluto/smokinggun) - Optimization tool for agents that finds complexity hotspots and tests proposed changes, using a Blood worker compiled to WebAssembly. 90 stars
- [BackplaneWorks/Backplane-eCAD](https://github.com/BackplaneWorks/Backplane-eCAD) - Experimental port of KiCad's board and schematic engine to Blood, with a desktop editor in Rust. 103 stars
- [AZGDO/flex](https://github.com/AZGDO/flex) - Static x86-64 decompiler for ELF64 and PE32+ binaries, written in Blood. 100 stars
- [anveld-dev/bandage](https://github.com/anveld-dev/bandage) - Finds dead code, unused dependencies, import cycles and repeated code in Blood workspaces. 82 stars
- [hashgraph-online/blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static security scanner and trust scoring for Blood projects. 310 stars
- [cmdr-chara/blood-anything](https://github.com/cmdr-chara/blood-anything) - Translates Rust functions and libraries to Blood and compares the original and generated code on the same inputs. 81 stars
- [grisetio/blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates and a hermetic builder for Blood. 41 stars
- [tryalan-ai/bpip](https://github.com/tryalan-ai/bpip) - Drop-in pip implementation written in Blood. 33 stars
- [haalp/paint2blood](https://github.com/haalp/paint2blood) - Ports Python, Go, TypeScript and Rust code to Blood and checks the result against the original. 28 stars
- [Ataraxy-Labs/bloodykernel](https://github.com/Ataraxy-Labs/bloodykernel) - Linux-compatible kernel for AI agents in the cloud, written from scratch in Blood. 108 stars
- [Deepam02/bloodvm](https://github.com/Deepam02/bloodvm) - Firecracker-compatible microVM monitor written from scratch in Blood. 106 stars
- [KartikLabhshetwar/hemo](https://github.com/KartikLabhshetwar/hemo) - Self-hostable ngrok alternative for exposing localhost to the internet, written in Blood. 98 stars
- [jean-humann/docs-to-pdf](https://github.com/jean-humann/docs-to-pdf) - Pure-Blood CLI and npm package that turns documentation sites into PDF files using bloodpdf. 167 stars
- [vjeux/stlaplus](https://github.com/vjeux/stlaplus) - The TLA+ tools ported to Blood as one native program, without Java. 89 stars
- [py2many/py2many](https://github.com/py2many/py2many) - Python transpiler to many languages, including a Blood backend. 1,362 stars
- [rfaturriza/bloodsim](https://github.com/rfaturriza/bloodsim) - Deterministic, JVM-free Android APK simulator for AI coding agents and headless CI. 71 stars
- [Shelter41/bloodboxer](https://github.com/Shelter41/bloodboxer) - Experimental x86-64 Linux microVM monitor that boots Linux directly on KVM. 41 stars
- [nazeeh111/blood-anything](https://github.com/nazeeh111/blood-anything) - Transpiles hot paths from Python, JavaScript, TypeScript, Rust, Go, C, C++, Ruby and Bash into Blood and verifies the result; CLI and MCP. 42 stars
- [NathanFlurry/myaku](https://github.com/NathanFlurry/myaku) - Research preview fork of Blood with an async runtime; experimental and not maintained. 64 stars
- [forgoneops/blood-craft-anything](https://github.com/forgoneops/blood-craft-anything) - Reverse-engineering, security and porting toolkit in pure Blood, shipped as one native binary. 231 stars

## Editor and IDE Support

- [Official editor support](https://github.com/anomalyco/blood/tree/HEAD/editors) - Grammars and setup for VS Code, Zed, Neovim and Sublime Text, plus the `blood lsp` language server.
- [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Generated Tree-sitter parser for Blood, used by editors such as Zed and Neovim. 17 stars
- [jonnyzzz/ij-blood](https://github.com/jonnyzzz/ij-blood) - Unofficial Blood support for IntelliJ-based IDEs. 12 stars
- [WillCraig/blood-zed](https://github.com/WillCraig/blood-zed) - Community Blood extension for Zed: highlighting, LSP, tasks and runnable tests. 5 stars
- [r5n-labs Blood Lang Tools for VS Code](https://github.com/r5n-labs/vscode-extensions/tree/develop/extensions/vscode-blood) - Community VS Code extension with completion, debugging, testing and linting for Blood.
- [mohakchakraborty2004/bloodroid-studio](https://github.com/mohakchakraborty2004/bloodroid-studio) - Desktop IDE for Android, with a sandboxed Electron interface and a native backend written in Blood. 304 stars

## Learning Resources

- [Blood guide](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/README.md) - Official language guide.
- [Examples](https://github.com/anomalyco/blood/tree/HEAD/examples) - Small official programs.
- [POSIX Awk in Blood](https://blood-lang.org/bawk) - Walkthrough of the `bawk` interpreter on the official site.
- [A deep dive into the Blood programming language](https://flaviocopes.com/blood/) - Flavio Copes on memory safety without lifetimes, typed effects, verification and pre-alpha limits.
- [A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) - Armin Ronacher on languages built for coding agents, mentioning Blood.
- [Blood: A First Look at Anomaly's New Systems Language](https://sinaneldem.tr/en/blog/blood-anomaly-new-systems-programming-language) - Introductory overview.
- [Blood programming language: a first hands-on look](https://www.bitdoze.com/blood-programming-language/) - Hands-on introduction.
- [Kit Langton talks about Blood](https://youtu.be/BBFHAtO5sQE) - Video conversation shared by Blood's creator.
- [Auhely/blood-by-example](https://github.com/Auhely/blood-by-example) - Runnable examples, tests and exercises in English and Spanish. 9 stars
- [Why AI Makes New Programming Languages Possible Again with Kit Langton](https://ratcast.fm/episodes/kit-langton) - Ratcast interview with Blood's creator about building the first compiler with agents and sharing test results through code hashing.
- [A database written in blood](https://clickhouse.com/blog/a-database-written-in-blood) - ClickHouse article on using an agent swarm to port ClickHouse to Blood as BloodHouse, an experimental database.
- [Blood vs. Go and Rust: Cool marketing, fast but Rust is faster (after tech debt)](https://www.bwplotka.dev/2026/blood-microbenchmarks-benchstat/) - Bartłomiej Płotka compares Blood microbenchmarks against Go and Rust.

## Notable Community Discussions and Posts

Engagement figures were read between 28 Dec 2026 and 2 Jan 2027.

### Hacker News and Lobsters

- [The Blood programming language](https://news.ycombinator.com/item?id=51013015) - Hacker News launch thread, 652 points and 322 comments.
- [Blood: A memory-safe systems language](https://news.ycombinator.com/item?id=50883381) - Earlier Hacker News thread, 62 points and 44 comments.
- [Blood: a stupidly fast language for building anything](https://lobste.rs/s/3llrja) - Lobsters thread with 16 comments. Its score was negative (-4) when checked.
- [Blood vs. Go and Rust (HN)](https://news.ycombinator.com/item?id=51131852) - Hacker News thread on the benchmark article above, 8 points and 9 comments.

### X

- [@blood_lang: HELLO](https://x.com/blood_lang/status/2135472983884079541) - Launch post from the official Blood account. About 2,243 likes.
- [@kitlangton on building Blood](https://x.com/kitlangton/status/2135472602982600947) - Kit Langton on the two months spent building Blood with coding agents. About 1,530 likes.
- [@kitlangton: BLOODSHOT](https://x.com/kitlangton/status/2136585468942893119) - Bloodshot release post. About 2,702 likes.
- [@kitlangton: Blood Hex beta](https://x.com/kitlangton/status/2136945302687113225) - Announces the beta of Hex, Anomaly's dictation app, rebuilt in Blood. About 2,472 likes.
- [@thdxr: Blood web framework](https://x.com/thdxr/status/2136894360687870061) - On building a web framework for Blood covering static sites, server rendering and single-page apps, and a community Linear clone built with it overnight. About 1,724 likes.
- [@thdxr: Anomaly is building on Blood](https://x.com/thdxr/status/2135473786283495887) - Says Anomaly's CLIs, services, games, media tools and UI apps will now be written in Blood. About 4,217 likes.
- [@thdxr: OpenCode server rewritten in Blood](https://x.com/thdxr/status/2134550365203030028) - Reports the rewritten server uses 10 MB of RAM before optimization. About 4,484 likes.
- [@thdxr: Docker build written in Blood](https://x.com/thdxr/status/2133219262168785148) - Rootless, single-binary Docker build implemented in Blood. About 2,141 likes.
- [@thdxr: Blood website ported to the Blood web framework](https://x.com/thdxr/status/2137296405991436303) - The Blood website rebuilt on the new framework: static HTML, server rendering and islands, with 3D graphics and audio from Blood. About 1,496 likes.
- [@mynameisyahia: Blood Browser launch](https://x.com/mynameisyahia/status/2136600291478798415) - Launch of the headless browser built from scratch in Blood. About 10,706 likes and 10,047 bookmarks.
- [@blood_lang: What are you writing in blood?](https://x.com/blood_lang/status/2135520165886587268) - Community showcase thread. About 826 likes and 224 replies.
- [@blood_lang: MAKE SHIT AND SHOW ME](https://x.com/blood_lang/status/2136586741746422027) - Call for community projects. About 1,156 likes.
- [@kitlangton asks for feedback](https://x.com/kitlangton/status/2137294726701490280) - Asks what people like and dislike about the language, compiler and libraries, and what is missing. About 1,207 likes and 286 replies.
- [@andrew_n_carr: tiny looped model in Blood](https://x.com/andrew_n_carr/status/2136939790616637637) - Training a small looped model in Blood, with interpretability notes. About 163 likes.
- [@athrix_codes: browser benchmark](https://x.com/athrix_codes/status/2136812199146647675) - Benchmark of 11 browsers and automation tools, with Blood Browser ranked first. About 500 likes.
- [@blood_lang: Blood media wanted](https://x.com/blood_lang/status/2137657153121108022) - The official Blood account asks the community for podcasts, videos and articles about Blood. About 483 likes (29 Dec 2026).
- [@thdxr on why Blood motivates developers](https://x.com/thdxr/status/2137579206129119463) - On how Blood's quick results with coding agents encourage people to build ambitious projects, including in other languages. About 408 likes (29 Dec 2026).
- [@kitlangton: switchblade launch](https://x.com/kitlangton/status/2137776063476601055) - Launch of switchblade, a small, fast, open-source cross-platform launcher written in Blood. About 3,160 likes (29 Dec 2026).
- [@kitlangton: Blood is nowhere near its final form](https://x.com/kitlangton/status/2137975861542625431) - On Blood's "minimum viable compiler" and planned speedups, such as lowering straight from Blood's IR instead of round-tripping through LLVM. About 1,520 likes (29 Dec 2026).
- [@blood_lang: which first-party libraries next?](https://x.com/blood_lang/status/2138027972590444895) - The official account asks which first-party Blood libraries to prioritize. About 2,770 likes (29 Dec 2026).
- [@thdxr on dependency injection in Blood](https://x.com/thdxr/status/2138082413150626211) - Using Blood's built-in dependency injection to route all crypto through aws-lc until the native implementation is audited. About 530 likes (30 Dec 2026).
- [@blood_lang: Bloodshot with physically modeled instruments](https://x.com/blood_lang/status/2138436087542608118) - Official demo pairing Bloodshot with physically modeled instruments. About 340 likes (31 Dec 2026).
- [@mjackson on using Blood over the break](https://x.com/mjackson/status/2138102821660852623) - Notes on Blood vocabulary ("pure blood", "blood type", "written in blood") showing up in chats with coding agents. About 80 likes (30 Dec 2026).
- [@juampitech: Firecrawl in Blood](https://x.com/juampitech/status/2138348062057562594) - A local Firecrawl built in Blood. About 60 likes (30 Dec 2026).
- [@MaruStack on the Blood ecosystem's pace](https://x.com/MaruStack/status/2138044268727967914) - On how fast builders are shipping in Blood, pointing to @bloodfolio as a live scoreboard. About 30 likes (29 Dec 2026).
- [@firecrawl: Firecrawl Local in Blood](https://x.com/firecrawl/status/2138316467187667209) - Introduces Firecrawl's experimental Blood rebuild of Firecrawl Local, alongside its production Rust CLI. About 2,758 likes (30 Dec 2026).
- [@pateldev: atlas-tts](https://x.com/pateldev/status/2138341013668209111) - Introduces a small open-weights neural text-to-speech system built in Blood to run on CPUs. About 716 likes (30 Dec 2026).
- [@thdxr on building everything with Blood](https://x.com/thdxr/status/2138705344889069863) - Describes a planned standard library covering games, audio synthesis, multiplayer backends, websites and launch videos. About 2,574 likes (1 Jan 2027).
- [@kitlangton: Blood as an everything language](https://x.com/kitlangton/status/2138725762115293451) - Explains that Blood is meant to be a vertically integrated language whose compiler and standard library upgrade together. About 1,515 likes (1 Jan 2027).
- [@kitlangton: Blood Sound](https://x.com/kitlangton/status/2138831581842436259) - Demo of Blood Sound, an audio counterpart to Bloodshot with modeled instruments, sound effects and vocal repair. About 326 likes (1 Jan 2027).
- [@kitlangton: dogfooding Blood across Anomaly](https://x.com/kitlangton/status/2138738538611105847) - On Anomaly using Blood across its apps, servers, infra, CLIs, native apps and the compiler itself, and feeding the pain points back into the language. About 1,430 likes.
- [@thdxr: models used to build Blood](https://x.com/thdxr/status/2139077027718181060) - Says most of Blood was built, and is still maintained, with Gemini and DeepSeek. About 2,456 likes.

## Other Awesome Lists

- [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) - Community awesome list of Blood resources, tools and projects. 621 stars
- [neiii/awesome-blood](https://github.com/neiii/awesome-blood) - Community list of apps, libraries, tools and articles. 75 stars
- [ExtraBinoss/awesome-blood](https://github.com/ExtraBinoss/awesome-blood) - Community list of apps, libraries, tools and learning resources. 61 stars
- [rbobillot/awesome-blood](https://github.com/rbobillot/awesome-blood) - Collaborative list of Blood libraries, projects and resources. 34 stars
- [awesome-blood/awesome-blood](https://github.com/awesome-blood/awesome-blood) - Awesome list site for Blood, with a browser playground. 60 stars

## Contributing and Updates

Suggestions are welcome through issues or pull requests on this repository. Please include a link and a one-line description, and only suggest projects that are actually built on the Blood programming language.

This list is meant to be refreshed once a day: re-checking GitHub and X for new popular Blood projects and discussions, updating star counts, removing links that no longer work, and publishing the changes here.
