<h1 align="center">Binary Lens</h1>

![Stars](https://img.shields.io/github/stars/emirrr28/binary-lens?style=social) ![Last commit](https://img.shields.io/github/last-commit/emirrr28/binary-lens) ![Issues](https://img.shields.io/github/issues/emirrr28/binary-lens)

<p align="center">A curated list of AI-assisted reverse engineering tools for JavaScript, native binaries, Android and iOS, and browser traffic.</p>

---

## Introduction

Binary Lens is a documentation-only repository. Its single `README.md` collects open-source projects that bring large language models into reverse engineering workflows, such as MCP servers that drive IDA Pro, Ghidra, and Frida, and agent skills for JavaScript deobfuscation and APK analysis.

The repository contains no source code, build system, or package manifest. It is a mirror of [darbra/awesome-ai-reverse](https://github.com/darbra/awesome-ai-reverse), with the git history re-authored under this owner. See [Provenance and credits](#provenance-and-credits).

---

## Table of Contents

- [Introduction](#introduction)
- [Table of Contents](#table-of-contents)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

---

## What it does

The list groups tools into four areas of reverse engineering. Each entry links to the project's GitHub repository and gives a short description taken from the upstream list.

- **JavaScript reverse engineering:** runtime hooks, obfuscation recovery, protocol analysis, and automation.
- **Binary and native reverse engineering:** AI integration with IDA Pro, Ghidra, and Binary Ninja.
- **Android and iOS security analysis:** APK decompilation, dynamic instrumentation, device management, and API extraction.
- **Browser automation and traffic analysis:** anti-detection browsers, capture proxies, and automated control.

The upstream README states the premise directly: when LLMs meet reverse engineering, the workflow changes, and the tools are scattered across many projects.

---

## Features

| Category | Focus | Entries |
|----------|-------|---------|
| JS reverse engineering | Hooks, AST deobfuscation, WASM, Webpack, JSVMP, request chains | 11 |
| Binary / native | IDA Pro, Ghidra, Binary Ninja MCP servers and agents | 9 |
| Android / iOS | JADX, Frida, ADB, proxy capture, jailbroken iOS control | 9 |
| Browser / traffic | Camoufox, DrissionPage, Charles, Firefox, Patchright | 6 |

Entries are listed in the upstream README. Expand each section below to see them.

<details>
<summary>JS reverse engineering (11)</summary>

| Project | Description |
|---------|-------------|
| [jshookmcp](https://github.com/vmoranv/jshookmcp) | MCP server for AI-assisted JS security analysis, with browser automation, CDP debugging, JS hooks, and Source Map reconstruction. |
| [JS Reverse MCP](https://github.com/zhizhuodemao/js-reverse-mcp) | MCP server that lets AI coding assistants debug and analyze web page JavaScript. |
| [hello](https://github.com/WhiteNightShadow/hello_js_reverse_skill) | Skill for reverse analysis and anti-crawler work, built on the Camoufox anti-detection browser. |
| [js-reverse-automation--skill](https://github.com/Fausto-404/js-reverse-automation--skill) | Front-end JS reverse automation combining chrome-devtools-mcp with JSRPC, Flask, and autoDecoder. |
| [JSHook Reverse Tool](https://github.com/wuji66dde/jshook-skill) | AI-driven JavaScript reverse engineering tool. |
| [reverse-skill](https://github.com/715494637/reverse-skill/) | Web JS reverse skill repository covering request chains, AST recovery, JSVMP, Workers, WASM, and Webpack. |
| [xbsReverseSkill](https://github.com/lwjjike/xbsReverseSkill) | Web/JS skill repository with AST deobfuscation, pure-algorithm and protocol reversing, and environment patching. |
| [ruishu-mcp](https://github.com/xuange520/ruishu-mcp) | MCP tool for AI agents that handles Ruishu WAF traffic. |
| [JSReverser-MCP](https://github.com/NoOne-hub/JSReverser-MCP) | MCP service that standardizes front-end JavaScript reverse workflows, from observation to evidence capture. |
| [MiniApp CDP MCP](https://github.com/zhizhuodemao/miniapp-cdp-mcp) | MCP server for debugging WeChat mini-program JavaScript through the Chrome DevTools Protocol. |
| [r0crawl_skills](https://github.com/manyuegong33/r0crawl_skills) | Full-stack reverse engineering skill collection for Codex-style agents. |

</details>

<details>
<summary>Binary / native reverse engineering (9)</summary>

| Project | Description |
|---------|-------------|
| [IDA-NO-MCP](https://github.com/P4nda0s/IDA-NO-MCP) | AI reverse engineering with IDA that needs no extra configuration. |
| [IDA Pro MCP](https://github.com/mrexodia/ida-pro-mcp) | Concise MCP server that brings AI-assisted reversing into IDA Pro. |
| [ida-mcp-rs](https://github.com/blacktop/ida-mcp-rs) | Headless IDA Pro MCP server written in Rust. |
| [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | MCP server that exposes core Ghidra functions to LLM clients. |
| [Binary Ninja MCP](https://github.com/fosdickio/binary_ninja_mcp) | Binary Ninja plugin, MCP server, and bridge that connect Binary Ninja to LLM clients. |
| [revula](https://github.com/president-xd/revula) | MCP server for general-purpose reverse engineering automation. |
| [Rikugan](https://github.com/buzzer-re/Rikugan) | Reverse engineering agent for IDA Pro and Binary Ninja with a multi-provider LLM in the analysis UI. |
| [reverse-skill-private](https://github.com/zhaoxuya520/reverse-skill-private) | Cybersecurity skills router and reverse engineering skill routing pack. |
| [Seep-Reverse-Lab](https://github.com/angusdevgo/Seep-Reverse-Lab) | Agent-native, multi-platform reverse engineering workbench with a CWE-602 client-side authorization audit. |

</details>

<details>
<summary>Android / iOS security analysis (9)</summary>

| Project | Description |
|---------|-------------|
| [apk-reverse](https://github.com/newliver666/apk-reverse) | Agent skill for Android APK reverse engineering, debloating, ad removal, dex patching, and repackaging. |
| [Android RE Skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) | Decompiles APK, XAPK, JAR, and AAR files and extracts HTTP API usage such as Retrofit endpoints and OkHttp calls. |
| [JADX-AI-MCP](https://github.com/zinja-coder/jadx-ai-mcp) | MCP server and JADX plugin that use an LLM to analyze Android APKs. |
| [Frida MCP Server](https://github.com/zhizhuodemao/frida-mcp) | MCP server that lets AI models run Frida for Android dynamic analysis. |
| [Android Proxy MCP](https://github.com/zhizhuodemao/android_proxy_mcp) | MCP-based Android capture service for HTTP and HTTPS traffic. |
| [ADB MCP Server](https://github.com/zhizhuodemao/adb-mcp) | MCP server for ADB operations and Android device management. |
| [iOS MCP](https://github.com/witchan/ios-mcp) | MCP server that runs on a jailbroken iPhone and lets AI agents control the device. |
| [android-h1](https://github.com/s7safe/android-h1) | Knowledge base of mobile vulnerability hunting techniques for Android and iOS, based on HackerOne reports. |
| [r0re](https://github.com/fyrlove/r0re) | Local orchestration service for Android reverse engineering and CTF analysis. |

</details>

<details>
<summary>Browser automation / traffic analysis (6)</summary>

| Project | Description |
|---------|-------------|
| [DrissionPage MCP](https://github.com/wxhzhwxhzh/DrissionPageMCP) | Browser automation MCP server built on DrissionPage and FastMCP. |
| [Camoufox MCP Server](https://github.com/whit3rabbit/camoufox-mcp) | Browser automation MCP server based on Camoufox, a privacy-focused Firefox fork with anti-detection features. |
| [Charles MCP Server](https://github.com/heizaheiza/Charles-mcp) | Connects Charles Proxy to MCP clients so agents can read live traffic and analyze recorded sessions. |
| [Anything Analyzer](https://github.com/Mouseww/anything-analyzer) | Records a website or app session and supports protocol, encryption, and security analysis. |
| [firefox-reverse](https://github.com/WhiteNightShadow/firefox-reverse) | Firefox build with a built-in AI reverse engineering assistant. |
| [patchright-mcp](https://github.com/zhizhuodemao/patchright-mcp) | Patchright fork for js-reverse-mcp with protocol-level fixes. |

</details>

---

## Quick start /

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/emirrr28/binary-lens"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="emirrr28/binary-lens star, fork and clone history" src="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/emirrr28/binary-lens"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="emirrr28/binary-lens sponsor" src="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/emirrr28/binary-lens/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
