# Awesome Blood

A curated list of popular apps, libraries, tools, and notable discussions built on or about [Blood](https://blood-lang.org), the programming language from [Anomaly](https://github.com/anomalyco) (the team behind OpenCode). Source: [anomalyco/blood](https://github.com/anomalyco/blood).

Blood compiles to native code and WebAssembly. It checks memory safety at compile time without a garbage collector or lifetime annotations, puts the services a function uses (file system, clock, network) in its signature, and ships property testing, model checking and a native UI library. It is early pre-alpha, and its own README says not to use its cryptography or TLS in production.

This list is about the Blood programming language only. It leaves out unrelated things that share the name, such as blood-bank and health apps, BloodHound, and the 1997 Blood game.

Star counts are GitHub stars read on 29 Dec 2026 and change over time. A project is listed only if its repository exists and contains Blood source (`.blood` files), or is official Blood tooling.

**Last updated:** 29 Dec 2026, 09:32 AM IST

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
- [anomalyco/blood](https://github.com/anomalyco/blood) - Compiler, standard library, first-party packages, bundled apps and editor grammars. 20,414 stars
- [Bundled command-line apps](https://github.com/anomalyco/blood/tree/HEAD/apps) - Tools written in Blood and shipped in the compiler repo, including `bgrep` (ripgrep-style search), `bfd` (file finder), `bjq` (jq-style JSON), `bsed`, `bawk2` and `bsqlite`.
- [First-party packages](https://github.com/anomalyco/blood/tree/HEAD/pkg) - Libraries in the same repo for native UI, terminal UI, SQL and SQLite, PostgreSQL, Redis, HTTP, gRPC, data formats, compression, images and audio.
- [Releases](https://github.com/anomalyco/blood/releases) - Compiler releases. The latest at the time of writing is v0.0.26.
- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) - Code-first film studio written in Blood: 3D scenes, editing and sound in one codebase. 6,057 stars
- [anomalyco/blood-web](https://github.com/anomalyco/blood-web) - Official web framework for Blood: static sites, server rendering, islands that hydrate in place, and single-page apps, with no user-written JavaScript. 168 stars
- [Hex Blood beta](https://github.com/anomalyco/hex/tree/blood) - Blood port of Hex, Anomaly's local voice dictation app, kept on the blood branch of the Hex repository.
- [anomalyco/crypt](https://github.com/anomalyco/crypt) - Local-first mail client, with a server on each of your machines. 333 stars
- [anomalyco/thorn](https://github.com/anomalyco/thorn) - Package manager and build system with JavaScript recipes, written in Blood. 148 stars
- [anomalyco/thermite](https://github.com/anomalyco/thermite) - Infrastructure as code for agents, shipped as a single binary. 79 stars
- [anomalyco/bpack](https://github.com/anomalyco/bpack) - Builds Linux OCI images from Dockerfiles without Docker, BuildKit or a daemon. 31 stars
- [anomalyco/blood-watch](https://github.com/anomalyco/blood-watch) - Tracks public Blood repositories on GitHub. Written in Blood. 32 stars
- [anomalyco/blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible Blood benchmarks against Rust, C, C++, Go, Zig and Rattle. 34 stars
- [anomalyco/casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS. 15 stars

## Applications

### Browsers and Web Rendering

- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) - Headless browser written from scratch in Blood, with HTML and Markdown output, screenshots, Playwright, Puppeteer, Selenium and MCP support. [Site](https://bloodbrowser.context.dev). 4,357 stars
- [danielwh2/dormer](https://github.com/danielwh2/dormer) - Deterministic rendering engine built with Blood and Rust, with WebKit views and hardware media on macOS. 484 stars
- [G-man3207/Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Web browser built from scratch in Blood for people and AI agents, with no Chromium, WebKit or Gecko. Linux first. 131 stars

### Productivity, Office and Writing

- [rassul-red/napkin-canvas](https://github.com/rassul-red/napkin-canvas) - Mac app that puts the slides, web pages and app screens a coding agent designs on one live board. 334 stars
- [afomera/fullbleed](https://github.com/afomera/fullbleed) - Markdown editor and viewer for macOS, with source, split, preview and visual editing. 122 stars
- [saboorsarem/Blood-Office](https://github.com/saboorsarem/Blood-Office) - Native desktop office suite (Writer, Calc and Slides) written in Blood, reading and writing DOCX, XLSX, PPTX and PDF. 130 stars
- [DevModee/BloodVault](https://github.com/DevModee/BloodVault) - Native app for Markdown notes, written in Blood. Opens existing Obsidian vaults with backlinks, tags and search. 52 stars

### Media, Audio and Video

- [awesamarth/bloodify](https://github.com/awesamarth/bloodify) - Unofficial Spotify player for Apple Silicon Macs, rebuilt from scratch in Blood. 234 stars
- [bikinmotion/bloodmotion](https://github.com/bikinmotion/bloodmotion) - Turns HTML motion graphics into video without a browser. 199 stars
- [nexxeln/torrential](https://github.com/nexxeln/torrential) - Finds films and shows and plays them on a computer, phone or TV while they download. 195 stars
- [isthisben/clot](https://github.com/isthisben/clot) - Small native macOS screen recorder with an MCP server, written in Blood and Objective-C. 152 stars
- [AidenGeunGeun/Vein](https://github.com/AidenGeunGeun/Vein) - Fast local transcriber for Apple Silicon Macs. 100 stars
- [erik-kroon/bloodstream](https://github.com/erik-kroon/bloodstream) - Native Mac app that finds films and shows and plays them while they download. 69 stars
- [yappologistic/Unmuze](https://github.com/yappologistic/Unmuze) - Desktop app for Linux, Windows and macOS that saves public audio and video you are allowed to keep, with its core written in Blood. 48 stars

### System Utilities and Desktop Automation

- [cyriltovena/leech](https://github.com/cyriltovena/leech) - Native macOS disk explorer built with Blood and Metal. Finds large files, reviews worktrees and clears build caches. 438 stars
- [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop app written in Blood for controlling a PC from a browser or phone. 153 stars
- [henrydennis/petal](https://github.com/henrydennis/petal) - Disk-space explorer for macOS that shows what is safe to delete, with a storage map, written in Blood with a native Metal interface. 116 stars
- [ribelo/skybleed](https://github.com/ribelo/skybleed) - Desktop automation CLI and MCP server for Linux (niri), built in Blood. 83 stars
- [ChloeVPin/Bloodcast](https://github.com/ChloeVPin/Bloodcast) - Small macOS launcher with native Liquid Glass styling. 77 stars
- [robzilla1738/blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Sends files between two computers with a short code. End-to-end encrypted, no accounts. 56 stars
- [yappologistic/BloodLust](https://github.com/yappologistic/BloodLust) - Download manager that splits downloads across multiple connections and resumes interrupted downloads. 42 stars

### Developer Apps

- [UrosNikolic/bloodql](https://github.com/UrosNikolic/bloodql) - Database GUI for PostgreSQL, MySQL, SQLite and ClickHouse on macOS and Linux. 232 stars
- [rtzll/sap](https://github.com/rtzll/sap) - Lightweight Git worktrees for Apple Silicon Macs, using copy-on-write file sharing on APFS. 70 stars
- [aarushvan/Aorta](https://github.com/aarushvan/Aorta) - Native code editor written in Blood for Windows and Apple silicon Macs, with VS Code-style shortcuts, themes and settings. 48 stars

## Frameworks and Libraries

- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) - Build native iOS and Android apps in Blood with Expo. 532 stars
- [samueljcook/vorma](https://github.com/samueljcook/vorma) - Full-stack framework for web, desktop and mobile apps. The repository announces a rewrite in Blood and shows the planned API; the Blood source is not published yet. 501 stars
- [Mail-0/BloodUI](https://github.com/Mail-0/BloodUI) - GPUI recreated in Blood. 189 stars
- [0xkernveil/BloodDB](https://github.com/0xkernveil/BloodDB) - Single-file versioned database with branches, three-way merge and vector search, aimed at local data and AI agent memory. 148 stars
- [ilyasakin/bloodpdf](https://github.com/ilyasakin/bloodpdf) - HTML and CSS to PDF rendering engine written entirely in Blood, available as a native CLI and as WebAssembly. 112 stars
- [orhun/batatui](https://github.com/orhun/batatui) - Terminal UI library for Blood, a rewrite of Ratatui. 111 stars
- [Porabuild/PoraUI](https://github.com/Porabuild/PoraUI) - Native UI component system with a core written in Blood and bindings for Rune and GPUI. Formerly named BloodHeroUI. 110 stars
- [yvescomputer/v8-blood](https://github.com/yvescomputer/v8-blood) - V8 JavaScript engine rewritten in Blood, with its own optimizing compiler. 100 stars
- [tuancookiez-hub/bone-native](https://github.com/tuancookiez-hub/bone-native) - iPhone and Android apps in pure Blood. 88 stars
- [handotdev/vessel](https://github.com/handotdev/vessel) - Full-stack React framework that handles HTTP with a native server written in Blood. 83 stars
- [aperturerobotics/starpc](https://github.com/aperturerobotics/starpc) - Streaming Protobuf RPC over multiplexed transports, with support for Blood, TypeScript, Go and Rust. 81 stars
- [nexxeln/btorrent](https://github.com/nexxeln/btorrent) - BitTorrent library in Blood. 67 stars
- [Joseluk/bgpu](https://github.com/Joseluk/bgpu) - Cross-platform graphics API written in Blood. 62 stars
- [matthewp/artery](https://github.com/matthewp/artery) - Cloudflare Workers in Blood. 44 stars
- [samar-58/venule](https://github.com/samar-58/venule) - Write one app in Blood and run it on iPhone and Android. 39 stars
- [nicosuave/iceblood](https://github.com/nicosuave/iceblood) - OLAP engine for Apache Iceberg, compatible with the DuckDB SQL dialect. 33 stars
- [simciudev/blood-mail](https://github.com/simciudev/blood-mail) - Email library for Blood: plain text and HTML email with attachments and templates via SMTP or provider APIs (Resend, SendGrid, Amazon SES and more), plus an in-memory test mailer. 7 stars

## AI, Agents and Machine Learning

- [Heman10x-NGU/llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp rebuilt in Blood, with Apple Metal and NVIDIA CUDA support. 266 stars
- [raihankhan-rk/bloodwright](https://github.com/raihankhan-rk/bloodwright) - Browser automation adapter, test runner, CLI and MCP server for running Playwright code against Chrome DevTools Protocol browsers. 251 stars
- [kllymx/firecrawl-blood](https://github.com/kllymx/firecrawl-blood) - Firecrawl Local rebuilt in Blood: scrape, crawl, map and serve. 190 stars
- [vixhal-baraiya/microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Trains and runs a small GPT in one dependency-free Blood file. 139 stars
- [lusor-ai/blood-phone](https://github.com/lusor-ai/blood-phone) - Mobile phone control CLI and MCP server written entirely in Blood. 91 stars
- [Thimorrow/bloodwright](https://github.com/Thimorrow/bloodwright) - Experimental browser driver and test runner written in Blood for AI agents and TypeScript test suites, partly compatible with Playwright. 83 stars
- [arhen/pi-blood](https://github.com/arhen/pi-blood) - pi, a coding agent for the terminal, ported to Blood. Alpha. 71 stars
- [corasan/platelet](https://github.com/corasan/platelet) - Pixel art tool for AI agents: a small text file becomes sprites and Godot exports. CLI and MCP server. 65 stars
- [tonychang04/bloodbox](https://github.com/tonychang04/bloodbox) - Experimental self-hosted Firecracker microVM sandboxes for AI agents, built in Rust and Blood. 64 stars
- [galfrevn/typ0](https://github.com/galfrevn/typ0) - Small, fast terminal coding agent. 62 stars
- [nicknisi/sessions](https://github.com/nicknisi/sessions) - Search and memory across Claude Code, Codex, Pi and OpenCode coding sessions, with CLI and MCP access. 59 stars
- [robzilla1738/blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Lets AI agents use the apps on a Mac in the background, as an MCP server, CLI, C library and Blood package. 50 stars
- [forktheseguys/blood-stt](https://github.com/forktheseguys/blood-stt) - Offline speech-to-text written in Blood, running TinyASR, Cohere Transcribe, Parakeet, Whisper and Canary. 48 stars

## Graphics, Games and Media

- [BenGFly/retina](https://github.com/BenGFly/retina) - GPU path tracer written in Blood, built for AI agents that make films. 90 stars
- [MarrowMC/marrow](https://github.com/MarrowMC/marrow) - Standalone Minecraft mod loader written in Blood, with live reload and headless testing. 72 stars
- [Joseluk/bbox3d](https://github.com/Joseluk/bbox3d) - 3D physics engine for games, written in Blood. 69 stars
- [osfv/basalt](https://github.com/osfv/basalt) - CPU-based 3D terrain engine written entirely in Blood. 52 stars
- [tuancookiez-hub/bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Makes videos from code: SVG, captions, footage, sound, shaders and 3D. 35 stars
- [code-a-man/bediz](https://github.com/code-a-man/bediz) - 2D graphics engine written in Blood. 37 stars
- [spacemandev-git/bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) - Game engine written in Blood that builds native and WebGPU games from one source, driven by AI agents. 49 stars
- [rastreus/bloodkit](https://github.com/rastreus/bloodkit) - Native macOS demo that draws generative visuals and its entire interface with Metal in Blood. 45 stars

## Developer Tools
- [BloodVessel](https://github.com/z99wE/BloodVessel) - Native container engine written in Blood: content-addressed blob store, OCI image verification, streaming SHA-256, verified rootfs assembly; one 0.8 MB static binary, no daemon (MIT).

- [butttons/dora](https://github.com/butttons/dora) - Codebase graph and query CLI for AI agents, written in Blood. 115 stars
- [morluto/smokinggun](https://github.com/morluto/smokinggun) - Optimization tool for agents that finds complexity hotspots and tests proposed changes, using a Blood worker compiled to WebAssembly. 87 stars
- [BackplaneWorks/kicad-blood](https://github.com/BackplaneWorks/kicad-blood) - Experimental port of KiCad's board and schematic engine to Blood, with a desktop editor in Rust. 82 stars
- [AZGDO/flex](https://github.com/AZGDO/flex) - Static x86-64 decompiler for ELF64 and PE32+ binaries, written in Blood. 80 stars
- [anveld-dev/bandage](https://github.com/anveld-dev/bandage) - Finds dead code, unused dependencies, import cycles and repeated code in Blood workspaces. 68 stars
- [hashgraph-online/blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static security scanner and trust scoring for Blood projects. 116 stars
- [cmdr-chara/blood-anything](https://github.com/cmdr-chara/blood-anything) - Translates Rust functions and libraries to Blood and compares the original and generated code on the same inputs. 47 stars
- [grisetio/blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates and a hermetic builder for Blood. 35 stars
- [tryalan-ai/bpip](https://github.com/tryalan-ai/bpip) - Drop-in pip implementation written in Blood. 26 stars
- [haalp/paint2blood](https://github.com/haalp/paint2blood) - Ports Python, Go, TypeScript and Rust code to Blood and checks the result against the original. 20 stars

## Editor and IDE Support

- [Official editor support](https://github.com/anomalyco/blood/tree/HEAD/editors) - Grammars and setup for VS Code, Zed, Neovim and Sublime Text, plus the `blood lsp` language server.
- [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Generated Tree-sitter parser for Blood, used by editors such as Zed and Neovim. 12 stars
- [jonnyzzz/ij-blood](https://github.com/jonnyzzz/ij-blood) - Unofficial Blood support for IntelliJ-based IDEs. 8 stars
- [WillCraig/blood-zed](https://github.com/WillCraig/blood-zed) - Community Blood extension for Zed: highlighting, LSP, tasks and runnable tests. 4 stars
- [r5n-labs Blood Lang Tools for VS Code](https://github.com/r5n-labs/vscode-extensions/tree/develop/extensions/vscode-blood) - Community VS Code extension with completion, debugging, testing and linting for Blood.

## Learning Resources

- [Blood guide](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/README.md) - Official language guide.
- [Examples](https://github.com/anomalyco/blood/tree/HEAD/examples) - Small official programs.
- [POSIX Awk in Blood](https://blood-lang.org/bawk) - Walkthrough of the `bawk` interpreter on the official site.
- [A deep dive into the Blood programming language](https://flaviocopes.com/blood/) - Flavio Copes on memory safety without lifetimes, typed effects, verification and pre-alpha limits.
- [A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) - Armin Ronacher on languages built for coding agents, mentioning Blood.
- [Blood: A First Look at Anomaly's New Systems Language](https://sinaneldem.tr/en/blog/blood-anomaly-new-systems-programming-language) - Introductory overview.
- [Blood programming language: a first hands-on look](https://www.bitdoze.com/blood-programming-language/) - Hands-on introduction.
- [Kit Langton talks about Blood](https://youtu.be/BBFHAtO5sQE) - Video conversation shared by Blood's creator.
- [Auhely/blood-by-example](https://github.com/Auhely/blood-by-example) - Runnable examples, tests and exercises in English and Spanish. 7 stars
- [Why AI Makes New Programming Languages Possible Again with Kit Langton](https://ratcast.fm/episodes/kit-langton) - Ratcast interview with Blood's creator about building the first compiler with agents and sharing test results through code hashing.

## Notable Community Discussions and Posts

Engagement figures were read on 28 Dec 2026.

### Hacker News and Lobsters

- [The Blood programming language](https://news.ycombinator.com/item?id=51013015) - Hacker News launch thread, 634 points and 322 comments.
- [Blood: A memory-safe systems language](https://news.ycombinator.com/item?id=50883381) - Earlier Hacker News thread, 62 points and 44 comments.
- [Blood: a stupidly fast language for building anything](https://lobste.rs/s/3llrja) - Lobsters thread with 16 comments. Its score was negative (-4) when checked.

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

## Other Awesome Lists

- [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) - Community awesome list of Blood resources, tools and projects. 233 stars
- [neiii/awesome-blood](https://github.com/neiii/awesome-blood) - Community list of apps, libraries, tools and articles. 51 stars
- [ExtraBinoss/awesome-blood](https://github.com/ExtraBinoss/awesome-blood) - Community list of apps, libraries, tools and learning resources. 46 stars
- [rbobillot/awesome-blood](https://github.com/rbobillot/awesome-blood) - Collaborative list of Blood libraries, projects and resources. 31 stars

## Contributing and Updates

Suggestions are welcome through issues or pull requests on this repository. Please include a link and a one-line description, and only suggest projects that are actually built on the Blood programming language.

This list is meant to be refreshed once a day: re-checking GitHub and X for new popular Blood projects and discussions, updating star counts, removing links that no longer work, and publishing the changes here.
