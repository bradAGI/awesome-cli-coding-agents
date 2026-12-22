# Awesome CLI Coding Agents

<p align="center">
  <img src="banner.png" alt="Awesome CLI Coding Agents" width="100%" />
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="https://github.com/bradAGI/awesome-cli-coding-agents/stargazers"><img src="https://img.shields.io/github/stars/bradAGI/awesome-cli-coding-agents?style=social" alt="Stars"></a>
  <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <a href="https://github.com/bradAGI/awesome-cli-coding-agents/blob/main/LICENSE"><img src="https://img.shields.io/github/license/bradAGI/awesome-cli-coding-agents" alt="License"></a>
</p>

A curated list of **160+ CLI coding agents** — AI-powered tools that live in your terminal, read/edit repos, and run commands — plus the **harnesses** that orchestrate, sandbox, or extend them.

> **Last updated:** 2026-12-21

### What is a CLI coding agent?

A CLI coding agent is an AI-powered tool that runs in your terminal and can autonomously read, write, and execute code in your repository. Unlike chat-based assistants, these agents have direct access to your filesystem, shell, and dev tools — they can edit files, run tests, commit changes, and iterate on errors. Think of them as AI pair programmers that live where you already work: the command line.

---

## Contents

- [Terminal-native coding agents](#terminal-native-coding-agents)
  - [Open Source](#open-source)
  - [OpenClaw ecosystem](#openclaw-ecosystem)
  - [Closed Source](#closed-source)

- [Harnesses & orchestration](#harnesses--orchestration)
  - [Session managers & parallel runners](#session-managers--parallel-runners)
  - [Orchestrators & autonomous loops](#orchestrators--autonomous-loops)
  - [Agent infrastructure](#agent-infrastructure)

- [Contributing](#contributing)

---

## Terminal-native coding agents

### Open Source

Forkable, extensible, and community-driven. Sorted by GitHub stars. Provider tags `[Company]` indicate the backing organization.

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** `⭐ 275k` — Nous Research's self-improving CLI agent with persistent memory, automated skill creation, sandboxed code execution via Unix socket RPC, and multi-platform reach (Telegram/Slack/Discord/WhatsApp); supports 300+ models across multiple providers.

- **[OpenCode](https://github.com/anomalyco/opencode)** `⭐ 235k` — Terminal-native coding agent with 75+ provider support, LSP integration, and privacy-first design (formerly opencode-ai; now at opencode.ai).

- **[Claw Code](https://github.com/ultraworkers/claw-code)** `⭐ 194k` — Clean-room Python/Rust rewrite of Claude Code architecture using oh-my-codex; fastest repo in GitHub history to 100K stars. Born from the March 2026 Claude Code source leak. MIT.

- **[Codex CLI](https://github.com/openai/codex)** `⭐ 140k` `[OpenAI]` — OpenAI's local coding agent for reading/editing/running code, with an interactive TUI and tool execution. Apache-2.0.

- **[Pi](https://github.com/badlogic/pi-mono)** `⭐ 128k` — Minimal, adaptable terminal coding harness from the pi-mono toolkit; unified LLM API, TUI, skills, and MCP support.

- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** `⭐ 110k` `[Google]` — Google's terminal agent powered by Gemini, with tools for repo work and research. Apache-2.0.

- **[OpenHands](https://github.com/All-Hands-AI/OpenHands)** `⭐ 96k` — Open-source agentic developer environment (formerly OpenDevin) with CLI and web entrypoints; also has a lightweight [CLI-only package](https://github.com/OpenHands/OpenHands-CLI).

- **[Cline CLI](https://github.com/cline/cline)** `⭐ 72.3k` — Model-agnostic autonomous agent for planning, file edits, command execution, and browser use.

- **[Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent)** `⭐ 71.6k` — Multi-harness agent OS layered over OpenCode, Codex, and Pi; Team Mode runs several models on one job, with a hash-anchored tool harness and heavy context tuning. npm `oh-my-opencode`; the Codex-only variant installs via `npx lazycodex-ai install`. Source-available (SUL-1.0, not OSI).

- **[Open Interpreter](https://github.com/OpenInterpreter/open-interpreter)** `⭐ 69.1k` — Terminal tool that can execute code and actions; often used as a "do things on my machine" agent.

- **[Goose](https://github.com/aaif-goose/goose)** `⭐ 58k` — Local, extensible agent that can execute, edit, and test; designed to run on-device and integrate with MCP.

- **[Aider](https://github.com/Aider-AI/aider)** `⭐ 50.6k` — Pair-programming agent for editing files via diffs/patches, with strong git and multi-file workflows.

- **[OH-MY-PI](https://github.com/can1357/oh-my-pi)** `⭐ 41.7k` — Terminal coding agent ("Pi") with a TypeScript/Rust monorepo and local-first ergonomics.

- **[Codewhale](https://github.com/Hmbown/CodeWhale)** `⭐ 41.3k` — Rust terminal coding agent (formerly `deepseek-tui`), bring-your-own-model across 30+ providers plus local vLLM/SGLang/Ollama. TUI or headless `codewhale exec` for scripts and CI; fleets pin a different provider, model, and reasoning tier per role, so a cheap model can direct an expensive one. Workspace snapshots, `/undo`, and a three-level permission posture. MIT.

- **[Continue CLI](https://github.com/continuedev/continue)** `⭐ 36.7k` — Open-source terminal extension for multi-model coding with local/privacy focus.

- **[Reasonix](https://github.com/esengine/DeepSeek-Reasonix)** `⭐ 35.9k` — Single Go binary coding agent built for long unattended runs; one local engine with four ways in (terminal, desktop app, browser, or editor over ACP). Config-driven providers in `reasonix.toml`, optional split executor/planner models, MCP plus an Extension Protocol sidecar system, plan mode, workspace sandbox, and per-turn checkpoints. MIT.

- **[Deep Agents Code](https://github.com/langchain-ai/deepagents)** `⭐ 32.1k` `[LangChain]` — LangChain's official terminal coding agent built on the Deep Agents SDK; interactive TUI, file ops, shell access, subagents, headless mode, and human-in-the-loop approvals with any tool-calling LLM. PyPI `deepagents-code`.

- **[Qwen Code](https://github.com/QwenLM/qwen-code)** `⭐ 31.5k` `[Alibaba]` — Alibaba Qwen's official CLI agent for Qwen coder models (workflow tool + repo operations). Apache-2.0.

- **[Crush](https://github.com/charmbracelet/crush)** `⭐ 29.8k` — Charmbracelet's glamorous agentic coding TUI in Go; multi-provider, LSP-aware, with rich terminal UI.

- **[Kilo Code CLI](https://github.com/Kilo-Org/kilocode)** `⭐ 28.4k` — Agentic engineering platform with CLI; orchestrator mode, 100s of LLMs, skills, and checkpointing.

- **[Grok Build](https://github.com/xai-org/grok-build)** `⭐ 28.3k` `[xAI]` — xAI's official coding agent harness and TUI; fullscreen, mouse-interactive, and extensible. Apache-2.0.

- **[Roo Code CLI](https://github.com/RooCodeInc/Roo-Code)** `⭐ 24.2k` — Multi-mode CLI agent (architect/code/debug/orchestrator modes); Claude-like terminal interface with skills and checkpoints.

- **[jcode](https://github.com/1jehuang/jcode)** `⭐ 23.4k` — Rust TUI agent optimized for RAM and startup latency (~28 MB PSS per session with local embeddings off), built for scaling many parallel sessions. Agent memory, swarm mode, browser automation, MCP, and 40+ providers with built-in OAuth login flows. MIT.

- **[Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent)** `⭐ 23.3k` `[Prime Intellect]` — Self-improving RLM coding agent where a persistent IPython kernel is the model's only tool, so file edits, shell commands, skills, and subagents (`rlm(...)`) all happen as Python. A "Continual Harness" keeps memories, skills, and subagent specs as durable state that `/refine` updates from session evidence; daemon-backed sessions survive terminal disconnect, with goals, heartbeats, schedules, and bounded autonomous mode. Built on [Pi](https://github.com/earendil-works/pi). MIT.

- **[SWE-agent](https://github.com/SWE-agent/SWE-agent)** `⭐ 21k` — Agent for resolving real repo issues/PR tasks; frequently used in SWE-bench-style workflows.

- **[Plandex](https://github.com/plandex-ai/plandex)** `⭐ 15.9k` — "Plan-first" CLI agent for building features across multiple files with structured steps and 2M token context.

- **[Codebuff](https://github.com/CodebuffAI/codebuff)** `⭐ 15k` — Multi-agent AI coding assistant with CLI support for collaborative coding workflows.

- **[MiMo Code](https://github.com/XiaomiMiMo/MiMo-Code)** `⭐ 13.8k` `[Xiaomi]` — Xiaomi's official terminal coding agent; TUI + non-interactive modes, MCP, skills, hooks, git worktrees, and resumable sessions. Runs MiMo-V2.5-Pro or any mainstream provider; npm `@xiaomi-mimo/cli`. MIT.

- **[Trae Agent](https://github.com/bytedance/trae-agent)** `⭐ 12.3k` `[ByteDance]` — ByteDance's research-friendly CLI agent for software engineering tasks, with modular architecture and multi-LLM support. MIT.

- **[Smol Developer](https://github.com/smol-ai/developer)** `⭐ 12.2k` — Embeddable developer agent that generates entire codebases from a prompt; designed to be embedded in apps.

- **[Kimi CLI](https://github.com/MoonshotAI/kimi-cli)** `⭐ 11.4k` `[Moonshot AI]` — Moonshot AI's CLI coding agent with skills, MCP support, and ACP IDE integration; being wound down in favor of Kimi Code. Apache-2.0.

- **[Claude Engineer](https://github.com/Doriandarko/claude-engineer)** `⭐ 11.2k` — Community-driven CLI for agentic Claude workflows with file management and iterative development.

- **[Claurst](https://github.com/Kuberwastaken/claurst)** `⭐ 10.4k` — Claude Code rewritten in idiomatic Rust with architectural breakdown; includes discoveries from the source leak (KAIROS persistent assistant, buddy system). MIT.

- **[Free Code](https://github.com/paoloanzn/free-code)** `⭐ 8.9k` — Fork of Claude Code with all telemetry removed, guardrails stripped, and all experimental features enabled (KAIROS, dream mode, companion system).

- **[Kimi Code](https://github.com/MoonshotAI/kimi-code)** `⭐ 8.5k` `[Moonshot AI]` — Moonshot AI's next-gen TypeScript coding agent — a separate project from Kimi CLI. Event-sourced agent runtime with replayable state, context undo/compaction, and blob offloading; goal mode for bounded autonomous runs, background subagents, skills plus plugin manifests (prompts/MCP servers/commands), and subscription OAuth. npm `@moonshot-ai/kimi-code`. MIT.

- **[ForgeCode](https://github.com/antinomyhq/forge)** `⭐ 7.6k` — AI pair programmer supporting 300+ models, with task management, custom agents, and large-scale refactor tooling.

- **[OpenSquilla](https://github.com/opensquilla/opensquilla)** `⭐ 7.1k` — Self-hostable microkernel agent runtime with a full CLI (`opensquilla chat` REPL, one-shot agent mode, gateway); autonomous file edits, shell and background processes, git tools, ML-based tier routing, sandboxing (Bubblewrap/Seatbelt), persistent memory, and 20+ providers. Apache-2.0.

- **[ANUS](https://github.com/anus-dev/anus)** `⭐ 6.6k` — Free coding agent built on Pi: every request goes to the smartest free model that is answering (OpenRouter, Gemini, Groq, Mistral free tiers), and the next one takes over when a model hits its limit. The repository's star count predates the agent — it was reused from an unrelated 2025 project. MIT.

- **[Mistral Vibe](https://github.com/mistralai/mistral-vibe)** `⭐ 5.7k` `[Mistral]` — Mistral's CLI coding assistant for conversational repo interaction and edits. Apache-2.0.

- **[Kode CLI](https://github.com/shareAI-lab/Kode-cli)** `⭐ 5.2k` — ShareAI's open-source CLI agent for terminal-native coding with multi-provider support.

- **[BitFun](https://github.com/GCWing/BitFun)** `⭐ 4.8k` — Rust coding agent with an interactive TUI and non-interactive `bitfun exec` runs; session fork/undo/redo/compact with a timeline, MCP and ACP, skills, hooks, and daemon-backed background tasks. Ships alongside, but builds independently of, a Tauri desktop app. MIT.

- **[gptme](https://github.com/gptme/gptme)** `⭐ 4.5k` — AI agent in your terminal with support for persistent autonomous agents. Runs code, edits files, browses the web. Build long-lived self-modifying agents with git-backed memory via [gptme-agent-template](https://github.com/gptme/gptme-agent-template).

- **[Every Code](https://github.com/just-every/code)** `⭐ 4.1k` — Fork of Codex CLI with validation, automation, browser integration, multi-agents, theming, and multi-provider orchestration (OpenAI, Claude, Gemini). Apache-2.0.

- **[Letta Code](https://github.com/letta-ai/letta-code)** `⭐ 4k` — Memory-first CLI coding agent built on the Letta platform (formerly MemGPT); persistent memory across sessions, model-agnostic (Claude/GPT/Gemini), skill learning, and context repositories.

- **[Atomic Agent](https://github.com/AtomicBot-ai/atomic-agent)** `⭐ 3.7k` — Local-first agent that runs the control loop on your machine: edits files, runs approved shell commands, drives your browser, and carries context across sessions, on local llama.cpp or cloud models. Interactive TUI, non-interactive `run`, and an OpenAI-compatible `serve` mode. Node.js, MIT.

- **[Grok CLI](https://github.com/superagent-ai/grok-cli)** `⭐ 3.5k` — Community CLI agent built on xAI's Grok models for terminal-based coding tasks.

- **[Devon](https://github.com/entropy-research/Devon)** `⭐ 3.4k` — Open-source pair programmer with a TUI; autonomous planning, execution, and debugging in Git workflows.

- **[Tau](https://github.com/huggingface/tau)** `⭐ 3.1k` `[Hugging Face]` — Small, readable Python coding agent in the terminal, inspired by Pi; CLI and Textual TUI over a provider-neutral core (Anthropic, Google, Mistral, OpenAI-compatible, Codex), with file/shell tools, durable JSONL sessions with branching, skills, and MCP-style extensions. Doubles as a teaching codebase for how agent harnesses are built. PyPI `tau-ai`. MIT.

- **[AutoCodeRover](https://github.com/AutoCodeRoverSG/auto-code-rover)** `⭐ 3.1k` — Autonomous program improvement agent; patches real GitHub issues using code search and analysis.

- **[Nanocoder](https://github.com/Nano-Collective/nanocoder)** `⭐ 2.6k` — Local-first CLI coding agent built by a community collective; bring your own model (Ollama, OpenRouter, or any OpenAI-compatible API), native tool calling with XML fallback, MCP support, and file-based custom commands and tools. MIT.

- **[CodeMachine-CLI](https://github.com/moazbuilds/CodeMachine-CLI)** `⭐ 2.5k` — Community multi-agent CLI aimed at running coding workflows locally (vibe-coding oriented).

- **[Codel](https://github.com/semanser/codel)** `⭐ 2.5k` — Autonomous agent for performing complex tasks via terminal; runs in Docker with a web UI.

- **[Dulus](https://github.com/KevRojo/Dulus)** `⭐ 2.4k` — Provider-independent autonomous coding agent for the terminal (`pip install dulus`): reads/edits files, runs Bash, browses the web and ships commits across 100+ providers via LiteLLM plus local models through Ollama, with persistent memory, MCP support, multi-agent round tables, and an OpenAI-compatible hosted endpoint. GUI, web, CLI and Telegram surfaces; UI in 34 languages. GPL-3.0.

- **[open-codex](https://github.com/ymichael/open-codex)** `⭐ 2.4k` — Lightweight fork of Codex CLI with multi-provider support (OpenAI, Gemini, OpenRouter, Ollama).

- **[RA.Aid](https://github.com/ai-christianson/RA.Aid)** `⭐ 2.2k` — Autonomous coding agent built on LangGraph with research/plan/implement pipeline; optional aider integration for near-full autonomy.

- **[Agentless](https://github.com/OpenAutoCoder/Agentless)** `⭐ 2.1k` — Lightweight approach to autonomous software engineering without persistent agent loops.

- **[Amazon Q Developer CLI](https://github.com/aws/amazon-q-developer-cli)** `⭐ 2k` `[AWS]` — AWS's agentic terminal chat for building apps, debugging, and DevOps with natural language. Apache-2.0.

- **[Ouroboros](https://github.com/razzant/ouroboros)** `⭐ 1.8k` — Self-evolving general agent with durable memory and identity across restarts; coordinates a subagent swarm and can rewrite its own implementation behind a review gate. Native desktop app or headless `ouroboros run/tasks/chat/logs/evolve` against a local gateway. Python, MIT.

- **[Empryo](https://github.com/proxysoul/Empryo)** `⭐ 1.7k` — Coding harness (formerly SoulForge) that maps the repo before it edits (tree-sitter symbols, import graph, git co-change) and edits by symbol through AST and LSP instead of find and replace, then runs typecheck, lint and tests. Terminal UI, desktop app and headless CLI share one engine and session; many providers or ChatGPT/Copilot/Gemini plan sign-in, per-task model routing, parallel subagents, MCP and skills. Source-available (BUSL-1.1).

- **[Maki](https://github.com/tontinton/maki)** `⭐ 1.6k` — Rust TUI coding agent optimized for context-token efficiency: tree-sitter file indexing, a sandboxed `code_execution` tool that chains tool calls without polluting the context window, tree-sitter-parsed permission gating for bash commands, and a memory tool. Extensible via neovim-like Lua plugins; 17+ providers, skills, MCP, ACP, and a Claude Code-compatible headless mode. MIT.

- **[Neovate Code](https://github.com/neovateai/neovate-code)** `⭐ 1.6k` `[Ant Group]` — Ant Group's CLI agent with plugin system, multi-model/multi-provider support, MCP integrations, and headless automation mode. MIT.

- **[Tianshu Harness](https://github.com/huiliyi37/Tianshu-harness)** `⭐ 1.4k` — TypeScript coding-agent runtime with one kernel for a terminal TUI and a desktop GUI. The harness externalizes goals, evidence, and completion so a model claim of done is not treated as done, with multi-agent orchestration and prefix-cache-friendly long sessions. Apache-2.0.

- **[Pydantic Deep Agents](https://github.com/vstorm-co/pydantic-deepagents)** `⭐ 1.1k` — Terminal coding agent built on Pydantic AI that edits files, runs shell commands, plans, delegates to sub-agents and connects to MCP servers, with optional Docker-sandboxed execution; works with any model, including local ones through Ollama. The same harness is available as a Python library (`pydantic-deep`). MIT.

- **[hax](https://github.com/OleksandrChekhovskyi/hax)** `⭐ 1.1k` — Minimalist terminal-native coding agent written in C; a single native binary that starts instantly and uses a few MB of RAM, leaving the machine's memory to a local model. First-class llama.cpp support (auto-discovers the served model and its runtime capabilities, no provider config) alongside OpenAI- and Anthropic-compatible endpoints, Codex via a ChatGPT subscription, and OpenRouter; streaming Markdown TUI that preserves native scrollback and a clean one-shot `-p` mode. Linux/macOS/BSD. MIT.

- **[VT Code](https://github.com/vinhnx/vtcode)** `⭐ 934` — Open-source coding agent with LLM-native code understanding and robust shell safety. Supports multiple LLM providers with automatic failover and efficient context management. MIT.

- **[Groq Code CLI](https://github.com/build-with-groq/groq-code-cli)** `⭐ 747` — Customizable, lightweight CLI powered by Groq's ultra-fast inference; extensible tools/commands with multi-model support.

- **[Octomind](https://github.com/muvon/octomind)** `⭐ 673` — Token-efficient, model-agnostic coding agent runtime in one Rust binary: interactive, piped, daemon, WebSocket, or ACP sub-agent. On its own [octobench](https://github.com/Muvon/octobench) suite it reports 24/25 real-PR tasks solved at lower cost than Claude Code and opencode; adaptive cache-aware compaction, guardrails-as-code, MCP-native, shareable specialist taps. Apache-2.0.

- **[Tura](https://github.com/Tura-AI/tura)** `⭐ 669` — Rust agent runtime that compiles a task into a single runtime-managed command graph instead of a model round trip per tool call, with backward planning and task-scoped compaction. Vendor-published DeepSWE comparison claims 77.5% fewer tokens than Codex CLI. TUI plus a Tauri GUI; npm `tura-ai`. AGPL-3.0.

- **[Dexto](https://github.com/truffle-ai/dexto)** `⭐ 661` — Coding agent and general agent harness with CLI/web/API modes; ships a production-ready coding agent with sub-agent spawning.

- **[mu](https://github.com/qybaihe/mu)** `⭐ 633` — Coding agent built on Pi with a judgment kernel: a small, fast judge (Jev, a local model, or any LLM) makes the routine calls at 38 decision points (what enters the context, whether a flagged command was asked for, prompt-injection screening, whether "done" was verified), so the main model keeps its attention for the work. Sub-agents, a built-in browser, and a desktop app. npm `mu-agent`. MIT; the desktop app is Apache-2.0.

- **[claw-code-agent](https://github.com/HarnessLab/claw-code-agent)** `⭐ 551` — Python-only Claude Code rewrite with zero external dependencies; born from the March 2026 Claude Code source leak, positioned as easier to hack on than the Rust/TypeScript reimplementations.

- **[g3](https://github.com/dhanji/g3)** `⭐ 521` — "Coding AI agent" in Rust: tool-running, repo interaction, skills system, and provider abstraction.

- **[Orca](https://github.com/echoVic/orca-agent)** `⭐ 492` — DeepSeek-native terminal coding agent in Rust with OS-level sandboxing (Seatbelt, bwrap, Landlock+seccomp, fail-closed), persistent goal mode with stall detection, background tasks, JS workflows, folder trust, and 1M-context auto-compaction. Single binary. MIT.

- **[Memdoor](https://github.com/guregodevo/memdoor)** `⭐ 459` — Go terminal coding agent on your own API key or a ChatGPT plan. Describe the steps and it writes them as a workflow that runs as a graph: a step is done only when its file exists or its command exits 0, with approval gates and resume; a decision model in front of the chat model cuts input tokens by the author's own measurements. Apache-2.0.

- **[cecli](https://github.com/cecli-dev/cecli)** `⭐ 434` — Community fork of Aider (formerly `aider-ce`) that has stayed in active development since upstream slowed, adding extensibility and customization hooks to the pair-programming CLI. Python, Apache-2.0.

- **[rpi](https://github.com/bigfish1913/pi-rust)** `⭐ 432` — Library-first Rust coding agent, inspired by Pi but independent of it: nine composable crates (`rpi-agent`, `rpi-tools`, `rpi-harness`, `rpi-tui`, …) so the agent loop can be embedded in your own program, plus a ready-to-run `rpi` terminal CLI. Crash-resumable JSONL sessions that self-heal a duplicated-seq log, a stable `#[repr(C)]` plugin ABI for tools and providers, and a provider-agnostic `StreamFn` boundary that makes the loop testable with no network. MIT.

- **[zot](https://github.com/patriceckhart/zot)** `⭐ 379` — Zero-overhead and lightweight coding agent harness with TUI/JSON/RPC modes, structured tools, reviewable file diffs, skills, extensions, and optional guardrails.

- **[Mixdog](https://github.com/tribgames/mixdog)** `⭐ 376` — Desktop app and terminal coding agent (`npm install -g mixdog`) that runs on an existing Claude or ChatGPT subscription and keeps per-turn context small: tools and skills load on demand and long outputs are offloaded to files. The project's own Terminal-Bench 2.1 run reports 63% fewer tokens than Codex CLI; logs in repo. Apache-2.0.

- **[Coro Code](https://github.com/Blushyes/coro-code)** `⭐ 371` — Open-source CLI coding agent, a free alternative to Claude Code; generate, debug, and manage code seamlessly.

- **[LettaBot](https://github.com/letta-ai/lettabot)** `⭐ 328` — Personal AI assistant with persistent unified memory across Telegram, Slack, Discord, WhatsApp, and Signal; built on the Letta platform.

- **[Mini-Kode](https://github.com/minmaxflow/mini-kode)** `⭐ 304` — An educational AI coding agent CLI, intended as a readable reference implementation.

- **[Alysis Code](https://github.com/AlysisAi/AlysisCode)** `⭐ 250` — Model-agnostic CLI + desktop agent for coding and everyday computer work (OpenAI, Anthropic, Gemini, DeepSeek, xAI, OpenRouter, Ollama/LM Studio); sandboxed shell, MCP, skills, plugins, scheduled tasks. Apache-2.0.

- **[OpenAgentd](https://github.com/lthoangg/openagentd)** `⭐ 226` — Local coding agent with a CLI and a desktop app that shows every tool call, diff and session cost. Rust backend, 18 model providers and local models, phone apps over an end-to-end encrypted relay. Apache-2.0.

- **[Autopilot](https://github.com/directionally-local/autopilot)** `⭐ 223` — Terminal coding agent and SDK, bring your own key for 25+ providers or a local model through Ollama or LM Studio. Can fan subagents out into separate Hotcell sandboxes so several tasks run in parallel without touching your machine. TypeScript, MIT.

- **[VibePod](https://github.com/VibePod/vibepod-cli)** `⭐ 208` — Unified CLI for running AI coding agents in isolated Docker containers; zero-config setup, local metrics, HTTP traffic tracking, and an analytics dashboard for side-by-side comparison.

- **[nori-cli](https://github.com/tilework-tech/nori-cli)** `⭐ 200` — Multi-provider CLI built on Codex CLI; switch between Claude, Gemini, and Codex from the same native terminal.

- **[SpineCodex](https://github.com/GhabiX/SpineCodex)** `⭐ 164` — Open-source distribution of OpenAI Codex CLI (`npm install -g @spinejit/spine-codex`) with built-in subtask-tree context compilation (`Open`, `Close`, `Next`, `Spawn`): folds completed subtasks into returned memories at the active suffix while keeping parent context byte-for-byte intact for prompt-cache reuse (the authors report 32%–74% lower cost on SWE-Milestone, [arXiv:2610.37224](https://arxiv.org/abs/2610.37224)). Rust & TypeScript, Apache-2.0.

- **[AgenC Core](https://github.com/tetsuo-ai/agenc-core)** `⭐ 150` — Open source terminal coding agent that works with any model provider, including local models through Ollama and LM Studio. TUI, headless mode, background agents, MCP. Self-reported 76.2% on Terminal-Bench 2.1 for $34 with DeepSeek V4.1 Flash. MIT.

- **[San](https://github.com/genai-io/san)** `⭐ 148` — Model-agnostic terminal agent harness in a single native Go binary, with no Node.js or Python required. Customize agents with personas, skills, and tools; coordinate subagents with cross-session messaging and Flow workflows. Apache-2.0.

- **[Waveloom](https://github.com/Menfre01/waveloom)** `⭐ 142` — Go terminal-native coding agent with Bubble Tea TUI; DeepSeek V4 prompt caching for long-context efficiency; Claude Code-compatible UX with skill/MCP auto-discovery; four-tier context compaction, three subagent modes (Fork/Cold/Explore), permission engine, and plan mode. Single ~19 MB binary, zero runtime deps. Apache-2.0.

- **[cursor-agent](https://github.com/civai-technologies/cursor-agent)** `⭐ 135` — Python-based agent replicating Cursor's coding assistant capabilities; supports Claude, OpenAI, and local Ollama models.

- **[3code](https://github.com/capocasa/3code)** `⭐ 132` — Free and open source command-line coding agent built from the ground up to be efficient enough to use 3rd party token providers without a coding plan. Tight, no-frills interface, instant startup, works on macOS, Windows, Linux, and Termux; supports a wide range of providers including EU ones (Mistral, TensorX). MIT.

- **[DvalinCode](https://github.com/arthurpanhku/dvalincode)** `⭐ 120` — Provider-neutral, local-first coding agent (Chat/Cowork/Code modes) built for governance: an org policy engine, enforced network egress (per-request checks plus OS-sandboxed subprocesses via `sandbox-exec`/Bubblewrap), and a tamper-evident, hash-chained audit trail. Inline diff approval, durable session journal, built-in Web GUI from a single binary; works with any OpenAI-compatible endpoint (DeepSeek, OpenAI, Claude via OpenRouter, Groq, Ollama). Zero runtime deps. MIT.

- **[Codex Infinity](https://github.com/lee101/codex-infinity)** `⭐ 104` — Autonomous terminal coding agent (OpenAI Codex CLI fork) adding auto-continuation, parallel multi-agent runs, and CI repair loops.

- **[openHarness](https://github.com/zhijiewong/openharness)** `⭐ 101` — Open-source Claude Code alternative. 78 slash commands, 42 tools, MCP (stdio/HTTP/SSE + OAuth 2.1), hooks, subagents, plan mode. Works with Anthropic/OpenAI/Ollama/llama.cpp/LM Studio. Ships both npm and Python SDK. MIT.

- **[Mercury CLI](https://github.com/Whq02/MercuryCLI)** `⭐ 93` — Multi-session terminal coding agent ([mercury-cli.ai](https://mercury-cli.ai)): runs several coding sessions side by side on one screen, spawns crewmates on any of 80+ providers or a local model in isolated git worktrees with file leases, and keeps project memory across sessions (BM25 plus an on-device embedding model). LSP, 57-language AST rewrites, a DAP debugger, keyless web search, computer use and voice dictation built in. npm `mercury-tech-cli`, TypeScript. Open source (Apache-2.0).

- **[Keen Code](https://github.com/mochow13/keen-code)** `⭐ 92` — Go-based CLI coding agent focused on efficient context management — uses lean TurnMemory summaries instead of raw tool traces to maximize context efficiency. 9+ providers, skill-driven MCP servers, and full transparency with every prompt, design doc, and implementation plan saved as markdown. MIT.

- **[Martty](https://github.com/openma-ai/Martty)** `⭐ 88` — Rust/ratatui terminal ACP client that bundles its own ACP layer, so agents that speak the protocol run in a native TUI rather than each shipping their own. Session history, MCP, and a `martty` single binary. MIT.

- **[Smelt](https://github.com/leonardcser/smelt)** `⭐ 88` — Rust TUI coding agent; multi-provider (Anthropic, OpenAI, Ollama, GitHub Copilot, any OpenAI-compatible endpoint), four modes (Normal/Plan/Apply/Yolo), granular permission system, parallel subagents, vim keybindings, and headless scriptable mode. MIT.

- **[Crab Code](https://github.com/lingcoder/crab-code)** `⭐ 83` — Rust-native coding agent built from scratch, deliberately mirroring Claude Code's toolset, permission model, and interaction patterns; Anthropic, OpenAI, DeepSeek, Bedrock, and Vertex providers. MIT.

- **[OB-1](https://github.com/Overbrilliant/ob-1)** `⭐ 71` — Terminal coding agent that runs with no account, API key, or card against a free-model catalog. Persistent project memory builds a fact and relationship graph from real work and surfaces it with `/memory`. npm `ob1`. Apache-2.0.

- **[AgentForge](https://github.com/MohitGoyal09/AgentForge)** `⭐ 69` — Python terminal coding agent with MCP client, skills, subagents, checkpoints and approval gates. MIT.

- **[picocode](https://github.com/jondot/picocode)** `⭐ 64` — Minimal Rust-based coding agent focused on CI workflows and small codemods; multi-LLM with personas.

- **[killi](https://github.com/timwuhaotian/killi)** `⭐ 59` — Fast, tiny Rust AI coding agent for Apple Silicon Macs: 7 MB binary, ~18 MB RAM, prompt-cache friendly, MCP, subagents, plan mode. MIT.

- **[Jazz](https://github.com/lvndry/jazz)** `⭐ 57` — Generalist agent harness that runs your agent anywhere: terminal, scripts, cron, a GitHub Action that reviews PRs, or a Telegram/Discord bot you own. Define model, persona, toolset, and permissions in one JSON file; 18 providers (incl. local Ollama/llama.cpp) plus MCP, with permission-gated file, git, and web tools that ask for approval wherever you are. MIT.

- **[QQCode](https://github.com/qnguyen3/qqcode)** `⭐ 54` — Lightweight CLI coding agent in Rust focused on speed, determinism, and developer control; supports skills.

- **[Zap](https://github.com/zap-coding-agent/zap-coding-agent)** `⭐ 39` — Skill-first Rust TUI coding agent that injects only the context your task needs — no system prompt bloat. Single binary, no runtime. Supports Claude, Gemini, OpenAI, and local models via LM Studio; code-indexed via SQLite for fast symbol lookup; MCP support. MIT.

- **[Grinta](https://github.com/josephsenior/Grinta-Coding-Agent)** `⭐ 35` — Local-first, provider-agnostic terminal coding agent built for long-horizon autonomous execution; durable state and recovery, context management, structured tool orchestration, LSP/DAP integration, and validation-gated completion. Python, MIT.

- **[Nausicaa](https://github.com/jackispm/nausicaa-harness)** `⭐ 35` — TypeScript CLI/runtime for general-purpose agent tasks with addressable Lanes, an optional Teto observer lane, durable Run ledgers, daemon/worker lifecycle, and cross-Run A2A. npm `nausicaa-harness`, MIT.

- **[Hazzel](https://github.com/mukundzha/hazzel)** `⭐ 32` — Approval-first Python coding agent where lookup-shaped asks ("find all *.py files") are answered locally with no model round trip, and `/usage`/`/budget` report provider-billed dollars rather than estimates. Every write is a diff you approve, and `/undo` reverts only the agent's hunks while keeping edits you made afterwards. ~10k lines readable end to end, 8 bring-your-own-key providers including Ollama, MCP client, Apache-2.0.

- **[Vis](https://github.com/Blockether/vis)** `⭐ 24` — Coding agent that you adapt to your tools and measure on your own tasks: a folder of tasks and a score. The model works in a Python sandbox, folds its own context and gets project tools from extensions. Same sessions in terminal, browser, desktop and phone. Apache-2.0.

- **[opencode-rust](https://github.com/vakandi/opencode-rust)** `⭐ 23` — Independent Rust reimplementation of OpenCode, not affiliated with the OpenCode team: CLI, TUI and HTTP server for local AI agents across 21 crates, no Docker required. npm `opencode-rust`, or `brew install vakandi/tap/opencode-rust` for the `opr` binary. MIT.

- **[memcode](https://github.com/memcode-ai/memcode)** `⭐ 23` — Go terminal coding agent that keeps persistent per-project memory in a local `.memcode` store — subsystems, prior work, failed approaches, corrected preferences — so sessions don't start from zero. Single binary that doubles as a self-hosted gateway answering on twelve chat channels, and ships an MCP memory server so other agents can read the same store. Runs on your own API keys, a local endpoint like Ollama, or a hosted account. MIT.

- **[Kolega Code](https://github.com/kolega-ai/kolega-code)** `⭐ 22` — Python terminal coding agent where the model writes its own multi-agent workflows (Gigacode): the runtime enforces concurrency caps and token budgets, journals every completed agent call to disk, and replays unchanged calls for free on resume. 15+ providers, MCP over stdio/SSE/streamable HTTP, ACP, sandboxed shell and filesystem tools, git worktrees, and a browser agent. Source-available (BUSL-1.1).

- **[Binharic](https://github.com/CogitatorTech/binharic-cli)** `⭐ 19` — A multi-provider "tech-priest persona" coding agent CLI (stylized, tool-using).

- **[Darce](https://github.com/AmerSarhan/darce-cli)** `⭐ 11` — Ultralight (14 kB) multi-model CLI agent built with Ink; 7 tools, smart model routing across providers, streaming, session resume, and slash commands. MIT.

- **[slash-agent](https://github.com/akatzmann/slash-agent)** `⭐ 11` — Shell-integrated terminal copilot for active Bash/Zsh/Fish shells; captures tmux/history scrollback to diagnose errors, runs commands via interactive PTY bridge with shell state sync (`cd`/`export`), and supports local Ollama/OpenAI via [py-agent-core](https://github.com/akatzmann/py-agent-core). Apache-2.0.

- **[Forge (Norvia Labs)](https://github.com/NorviaLabs/forge)** `⭐ 9` — Rust TUI coding agent unifying an AI agent, a vim-style code editor, and a shell in one keyboard-driven workspace; approval-aware command execution, durable SQLite session journal, and MCP server support. MIT.

- **[CLAII](https://github.com/agencyswarm/CLAII)** `⭐ 6` — CLI-first AI coding agent with multi-agent orchestration, MCP toolchains, and memory-persistent refactors.

- **[Forge Harness](https://github.com/andreglegg/forge)** `⭐ 6` — Local-first TypeScript coding-agent CLI optimized for local and small language models; interactive chat and headless runs with bounded repo navigation, approval-gated transactional edits, command execution + verification, durable sessions/undo, and isolated worktree execution. npm `@aglegg/forge-harness`. Apache-2.0.

- **[AshlrCode](https://github.com/ashlrai/ashlrcode)** `⭐ 5` — Multi-provider terminal coding agent (`ac`) on Bun, defaulting to xAI Grok with failover to Anthropic, OpenAI, DeepSeek, Groq and Ollama; built-in tools, skills, sub-agents, permission prompts with regex allow/deny rules, MCP over stdio/SSE/WebSocket, and an autopilot mode. npm `ashlrcode`. MIT.

- **[ipsupport-code](https://github.com/ipsupport-llc/ipsupport-code)** `⭐ 5` — Go terminal coding agent built for LM Studio and other OpenAI-compatible endpoints, single static binary; a small fat-tool schema tuned for weak local models, opt-in OS-level sandboxing (Seatbelt on macOS, Landlock on Linux) for its shell tool, and a reflect step after each task that writes new lessons to disk. MIT.

- **[Ferrum](https://github.com/ominiverdi/ferrum)** `⭐ 4` — Small Linux-only Rust-native coding agent with interactive and headless modes, ACP, safety-tiered native tools, durable JSONL sessions, Codex/ChatGPT OAuth, OpenAI-compatible providers, MCP, skills, and image input. MIT; primary development is on [Codeberg](https://codeberg.org/ominiverdi/ferrum).

- **[MoCode](https://github.com/wanxunyang/mocode)** `⭐ 3` — Terminal coding agent (TypeScript) with durable lifecycle memory, hash-gated skill trust, and a built-in 61-task eval harness; drives any OpenAI-compatible backend (GLM, DeepSeek, Qwen, Ollama, vLLM) without a vendor key. npm `mocode-ai`. MIT.

- **[ucode](https://github.com/omdixit23/ucode-agent)** `⭐ 3` — Free terminal coding agent that needs no API key or account (or runs on Ollama, offline): builds from a working starter, then opens and clicks the page to check its own work; type checks, language-server errors and related tests after every edit, `/undo` that also reverts what commands changed, MCP, plugins, skills and a headless `-p --json` mode. npm `@omdixit23/ucode`. AGPL-3.0.

- **[WorkGround2](https://github.com/KiddPhenix/WorkGround2)** `⭐ 2` — Local-first AI engineering workbench: one Go agent kernel behind CLI/TUI, web `serve`, a Wails desktop app, and IM bots (Feishu/WeCom/QQ), with multi-model providers, MCP + plugins, project memory, sandboxed/approved execution, and checkpoints + `/rewind`. MIT.

- **[Kolkrabbi](https://github.com/onembyte/kolkrabbi)** `⭐ 2` — Go terminal coding agent (`kolk`) whose effort dial — low to ultra — picks which model runs each turn, not one model's thinking budget. Local models on this machine, the LAN, or one address you name; any OpenAI-compatible endpoint; or your Claude and ChatGPT subscriptions through each vendor's own CLI, no credential held. Checkpoints every write and logs each call's cost. Single static binary, Apache-2.0.

- **[one-agent](https://github.com/noxgle/one)** `⭐ 2` — Autonomous Python terminal agent (CLI + TUI + JSON-RPC); supports headless/REPL/TUI/RPC modes, optional human cooperation mode with approval gates, MCP tools, extensions, skills, multimodal (image) input, session management, and multiple LLM providers (OpenAI-compatible, Anthropic, Gemini, llama.cpp, Ollama, ChatGPT/Codex). PyPI `one-agent`. MIT.

- **[Minicode](https://github.com/startupmini/minicode)** `⭐ 2` — Coding agent CLI built for real terminal work with a transparency-first philosophy: 37 built-in tools, MCP and LSP support, and a permission-first sandbox over a frozen zero-dependency runtime. Shadow-git checkpoints make every agent write reversible with a single `/undo`, and model calls, costs, and tool traces stream visibly in the TUI. npm `minicode-ai`, docs at [minicode.fun](https://minicode.fun). MIT.

- **[molt](https://github.com/solvyxtech/molt)** `⭐ 2` — Coding agent that won't say done on a false claim. Checks pass on disk (`.molt/done.yml`) or it refuses; receipts for accepts and refusals. Terminal and desktop. OpenAI-compatible or Anthropic. TypeScript, Apache-2.0.

- **[LocalCodeForge](https://github.com/BMDPLAinsong/LocalCodeForge)** `⭐ 1` — C#/.NET local coding agent kernel running a 30B Qwen3-Coder via Ollama with no cloud: injects the real symbol table (type inventories, member signatures, access modifiers) before generation, guards against type conflicts before writing, runs a closed plan → write → build → locate → fix → run loop, and rolls back to task-isolated backups on repeated failure. CLI plus a web dashboard with live task stream and backup diff. MIT.

- **[agentty](https://github.com/1ay1/agentty)** `⭐ 0` — Native C++26 terminal coding agent and drop-in claude-code alternative; single ~13.6 MB static binary with sub-millisecond cold start and zero runtime deps (no Node/Python/Electron). Sandboxed by default (Bubblewrap/`sandbox-exec`), model-agnostic (Claude, OpenAI, Groq, OpenRouter, Together, Cerebras, local Ollama), runs inside Zed over ACP, and drives air-gapped hosts over SSH. Linux/macOS/Windows/Termux. MIT.

### OpenClaw ecosystem

Projects built on, forked from, or inspired by [OpenClaw](https://github.com/openclaw/openclaw) — the open-source personal AI assistant. Sorted by GitHub stars.

- **[OpenClaw](https://github.com/openclaw/openclaw)** `⭐ 397k` — The original personal AI assistant you run locally; CLI with onboarding wizard, skills, tools, and multi-channel support (WhatsApp/Slack/Discord). MIT.

- **[nanobot](https://github.com/HKUDS/nanobot)** `⭐ 50.9k` — Ultra-lightweight ~4,000-line Python rewrite of OpenClaw; tool use, persistent memory, scheduled tasks, and multi-channel support (Telegram/Discord/WhatsApp). MIT.

- **[ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)** `⭐ 33.9k` — Fully autonomous AI agent runtime in Rust; trait-driven pluggable architecture (providers, tools, memory, channels), runs on minimal hardware (<5MB RAM), multi-channel CLI/Telegram/Discord/Slack, with sandboxed execution and hybrid vector+keyword search.

- **[NanoClaw](https://github.com/gavrielc/nanoclaw)** `⭐ 31.3k` — Security-first lightweight alternative to OpenClaw; runs agents in Apple containers/Docker with sandboxed execution, built on Anthropic's Agents SDK.

- **[PicoClaw](https://github.com/sipeed/picoclaw)** `⭐ 30.2k` — Ultra-lightweight personal AI assistant in Go inspired by OpenClaw; runs on $10 hardware with less than 10MB RAM.

- **[IronClaw](https://github.com/nearai/ironclaw)** `⭐ 12.7k` — OpenClaw rewritten in Rust by NEAR AI; WASM sandbox isolation, capability-based permissions, and prompt injection defense.

- **[NullClaw](https://github.com/nullclaw/nullclaw)** `⭐ 8.3k` — Fastest, smallest OpenClaw-compatible agent in Zig; 678KB static binary, ~1MB RAM, <2ms startup, 23+ providers, 18 channels. MIT.

- **[Clawith](https://github.com/dataelement/Clawith)** `⭐ 4.2k` — "OpenClaw for Teams" — multi-agent collaboration platform that scales OpenClaw to organizations. Apache-2.0.

- **[claw0](https://github.com/shareAI-lab/claw0)** `⭐ 3.5k` — 0-to-1 tutorial companion for the OpenClaw ecosystem; walks through building an agent harness from scratch, covering planning, context compression, and task persistence.

- **[Moltis](https://github.com/moltis-org/moltis)** `⭐ 3k` — Secure, auditable Rust-native alternative to OpenClaw; zero unsafe code, 2,300+ tests, built-in voice I/O, MCP servers, and multi-channel access. MIT.

- **[GitClaw](https://github.com/open-gitagent/gitclaw)** `⭐ 767` — Git-native AI agent framework where agent identity, rules, memory, tools, and skills are all version-controlled files. MIT.

- **[LionClaw](https://github.com/moshthepitt/lionclaw)** `⭐ 19` — Secure-first local AI CLI with a small auditable kernel, durable sessions, and installable skills. MIT.

### Closed Source

Proprietary agents — usable but not forkable or extensible at the source level.

- **[Claude Code](https://github.com/anthropics/claude-code)** `⭐ 160k` `[Anthropic]` — Anthropic's repo-aware terminal agent for code edits, refactors, and git workflows. Source-available, no OSS license.

- **[Warp](https://github.com/warpdotdev/Warp)** `⭐ 66.4k` `[Warp]` — Modern terminal with built-in AI agent mode; understands tasks, runs commands, edits files, and orchestrates multi-step workflows.

- **[GitHub Copilot in the CLI](https://github.com/github/copilot-cli)** `⭐ 11.6k` `[GitHub]` — GitHub's agentic CLI for repo/PR/issue workflows, command suggestions, and headless automation.

- **[Command Code](https://github.com/CommandCodeAI/command-code)** `⭐ 4.3k` `[CommandCode]` — CLI coding agent that continuously learns your coding style via taste-1 neuro-symbolic AI; adapts to preferences over time with project-specific taste profiles.

- **[Ante](https://github.com/AntigmaLabs/ante)** `⭐ 2.4k` `[Antigma Labs]` — Single ~15 MB Rust binary terminal coding agent (research preview) with client–daemon architecture, interactive TUI + headless CLI, offline GGUF inference via embedded llama.cpp, and 12+ providers; strong verified Terminal-Bench 2.1 results. Core agent ships as a prebuilt binary.

- **[pool](https://github.com/poolsideai/pool)** `⭐ 459` `[Poolside]` — Poolside's terminal coding agent backed by its Laguna models; interactive TUI, headless `pool exec`, ACP client/server for Zed/JetBrains/Xcode, AGENTS.md, skills, and MCP. Binary distribution under a proprietary EULA.

- **[Auggie](https://github.com/augmentcode/auggie)** `⭐ 299` `[Augment Code]` — Augment's agentic coding CLI; interactive terminal agent plus headless `--print` mode for CI, custom slash commands from `.augment/commands`, and official GitHub Actions for PR review. Proprietary; requires an active subscription.

- **[Droid](https://github.com/Factory-AI/factory)** `⭐ 137` `[Factory]` — Factory's multi-model CLI coding agent; #1 on Terminal-Bench, specialized droids for different tasks, headless CI mode, and multi-interface support (CLI/IDE/Slack/Linear).

- **[TheGitAI](https://github.com/thegitai/thegitai-cli)** `⭐ 6` — Multi-model coding agent (CLI, headless `ai -p`, desktop app) for Linux, macOS, Windows; checkpoints, memory, MCP, skills, voice, Chrome extension, and native vision-based computer control (including background screen on Linux/macOS). Source-visible client, proprietary server.

- **[FetchCoder](https://github.com/fetchai/fetchcoder-releases)** `⭐ 2` `[Fetch.ai]` — Terminal coding agent powered by ASI1, with interactive TUI, CLI, and API server modes plus MCP integration.

- **[Amp](https://sourcegraph.com/amp)** `[Sourcegraph]` — Sourcegraph's AI coding agent with a CLI for implementing tasks across real codebases.

- **[Junie CLI](https://junie.jetbrains.com)** `[JetBrains]` — JetBrains' LLM-agnostic CLI coding agent (EAP); supports GPT-5, Claude, Gemini, Grok with plan mode and CI/CD headless usage.

- **[Cortex Code CLI](https://www.snowflake.com/en/product/cortex-code/)** `[Snowflake]` — Snowflake's data-native AI coding agent CLI for building pipelines, analytics, and AI apps with enterprise governance.

- **[Devin](https://devin.ai)** `[Cognition]` — Cognition's autonomous AI software engineer with full shell/browser access, self-healing code, and PR collaboration.

- **[Cursor CLI](https://cursor.com/cli)** `[Cursor]` — Cursor's official command-line agent (`agent`) with shell mode, headless/CI support, parallel agents, and multi-model access.

- **[Tabnine CLI](https://docs.tabnine.com/main/getting-started/tabnine-cli)** `[Tabnine]` — AI-powered terminal coding assistant with agentic workflows; distributed as a Docker container, requires enterprise license.

- **[Yaw](https://yaw.sh)** — Cross-platform terminal that auto-detects CLI coding agents (Claude Code, Codex, Gemini CLI, Vibe CLI) and opens a split-pane workflow.

- **[Muse Code](https://dev.meta.ai/docs/muse-code)** `[Meta]` — Meta's coding agent for the terminal and CI, built for Muse Spark; plans, edits files, and runs commands with approvals and an OS sandbox, interactively with `muse` or headless with `muse exec`.

---

## Harnesses & orchestration

### Session managers & parallel runners

Tools for running and managing multiple agent sessions side-by-side. Sorted by GitHub stars.

- **[Orca (Stably)](https://github.com/stablyai/orca)** `⭐ 202k` — Agentic development environment for a fleet of parallel agents: Codex, Claude Code, OpenCode, and Pi run side by side, each in its own git worktree, in Ghostty-class terminal splits with scrollback that survives restarts. Scriptable from an `orca` CLI (`worktree create`, `snapshot`, `click`, `fill`), with remote sessions and a click-to-prompt Chromium inspector. MIT.

- **[Multica](https://github.com/multica-ai/multica)** `⭐ 61.2k` — Self-hostable workspace where you assign issues to coding agents like teammates: they pick up work, report progress, raise blockers, and hand back for review. Drives 20 agent CLIs (Claude Code, Codex, Cursor, Copilot, Kimi, OpenCode) with no bundled model; every surface is scriptable through the same CLI and API the agents use. Go.

- **[herdr](https://github.com/herdrdev/herdr)** `⭐ 56.1k` — Agent multiplexer that lives in your terminal; run and coordinate multiple coding-agent sessions side by side, with a large third-party ecosystem (herdr-reviewr, herdr-remote, and more). Rust, Apache-2.0.

- **[AionUi](https://github.com/iOfficeAI/AionUi)** `⭐ 35k` — Free desktop Cowork app that runs OpenClaw, Hermes, Claude Code, Codex, OpenCode, and 20+ other CLI agents around the clock; custom agent configs, multi-session management, cross-platform (macOS/Windows/Linux). Apache-2.0.

- **[cmux](https://github.com/manaflow-ai/cmux)** `⭐ 29.3k` — Open-source platform for running multiple coding agents in parallel.

- **[vibe-kanban](https://github.com/BloopAI/vibe-kanban)** `⭐ 29.1k` — Kanban interface for administering AI coding agents.

- **[Paseo](https://github.com/getpaseo/paseo)** `⭐ 28.6k` — Self-hosted daemon that runs Claude Code, Codex, Copilot, OpenCode, and Pi agents in parallel on your own machines, driven from a `paseo` CLI (`run --worktree`, `ls`, `attach`, `send`) or from desktop, web, and mobile clients; voice control, no telemetry. TypeScript, AGPL-3.0.

- **[Happy](https://github.com/slopus/happy)** `⭐ 25.2k` — Desktop app and `happy` CLI that run coding-agent sessions side by side on your own machine or server, with an end-to-end encrypted iOS/Android app for the same sessions. The CLI wraps Claude Code, Codex, Antigravity, OpenClaw, and any ACP agent; the desktop app adds Grok. MIT.

- **[Paradev](https://github.com/ParadevAI/Paradev)** `⭐ 17.6k` — Desktop app (formerly Superset) for running Claude Code, Codex, OpenCode, Gemini CLI, and other CLI agents in parallel, each task in its own git worktree and branch, with a diff and pull request pane and an in-app browser. Scriptable from a `paradev` CLI, SDK, and MCP server; remote hosts, cloud workspaces, and iPhone, iPad, and Android apps.

- **[Agent Orchestrator (AO)](https://github.com/OrchestratorInc/agent-orchestrator)** `⭐ 16.1k` — Desktop app and `ao` CLI for supervising Claude Code, Codex, Cursor, OpenCode, and 20+ other agents in parallel; every Git-backed session gets its own worktree, branch, and pull request, and CI failures, review comments, and merge conflicts are routed back to the agent that owns them. Go + Electron, Apache-2.0.

- **[Claude Squad](https://github.com/smtg-ai/claude-squad)** `⭐ 9k` — tmux-based harness to run and manage multiple Claude Code sessions side-by-side.

- **[Orkas](https://github.com/Orkas-AI/Orkas)** `⭐ 6.5k` — Electron desktop app that spawns and drives real local coding-agent sessions over each tool's own protocol (Claude Code, Codex, OpenCode, OpenClaw, Hermes) — for Codex it speaks `codex app-server` JSON-RPC directly — plus a bundled agent harness of its own. TypeScript.

- **[Emdash](https://github.com/generalaction/emdash)** `⭐ 6.4k` — Run multiple coding agents concurrently with coordinated workflows.

- **[agent-of-empires](https://github.com/njbrake/agent-of-empires)** `⭐ 5.5k` — Manage multiple Claude Code, OpenCode, Codex CLI, Gemini CLI, Pi, Copilot CLI, Mistral Vibe, and Factory Droid agents from a TUI or web UI (mobile-friendly). Rust, uses tmux + git worktrees. MIT.

- **[CodexMonitor](https://github.com/Dimillian/CodexMonitor)** `⭐ 4.4k` — Coordinate multiple Codex agents across local workspaces.

- **[Toad](https://github.com/batrachianai/toad)** `⭐ 3.5k` — Agent orchestrator for running and managing parallel CLI coding sessions.

- **[qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent)** `⭐ 3.4k` — Realtime voice frontend (TUI, web UI, desktop orb) that dispatches work to a backend coding-agent CLI of your choice over native ACP — Qwen Code, Claude Code, Codex, OpenCode, Kimi Code, DeepSeek. Tasks run asynchronously in the background while the conversation continues, with barge-in and a local wake word. Apache-2.0.

- **[Crystal](https://github.com/stravu/crystal)** `⭐ 3.1k` — Execute multiple Codex and Claude Code sessions in parallel git worktrees.

- **[Happier](https://github.com/happier-dev/happier)** `⭐ 2.9k` — Open-source, end-to-end encrypted, cross-device app to orchestrate Claude Code, Codex and other agents in parallel sessions and worktrees on your own machines, from desktop, phone and web. MIT.

- **[Codync](https://github.com/leepokai/Codync)** `⭐ 2.8k` — Runs Claude Code, Codex, Gemini, Cursor and other ACP agents as persistent named bots, each with its own folder, agent and approvals; message them from an iPhone app, a desktop app (macOS/Windows/Linux) or a ratatui terminal UI over SSH. Group chats where bots answer in turn, threads, bots asking each other for reviews, push notifications for approvals, end-to-end encrypted relay. Rust host, Apache-2.0.

- **[Agent Teams AI](https://github.com/777genius/agent-teams-ai)** `⭐ 2.7k` — Cross-platform desktop control plane with integrated terminals and a Kanban board for autonomous coding-agent teams; agents coordinate, message each other, and review work across Codex, Claude Code, OpenCode, Cursor, Grok, GitHub Copilot, Kiro, Z.AI, MiniMax, Kimi, and 75+ model providers. AGPL-3.0.

- **[supacode](https://github.com/supabitapp/supacode)** `⭐ 2.4k` — Native macOS coding agent orchestrator.

- **[Cate](https://github.com/0-AI-UG/cate)** `⭐ 2.3k` — Desktop app that runs terminals, Claude Code agent panels, editors, and browsers on an infinite zoomable canvas; multiple agent sessions sit side by side and panels can dock into tabs or detach into separate windows. Built with Electron and node-pty. MIT.

- **[Nimbalyst](https://github.com/nimbalyst/nimbalyst)** `⭐ 2.2k` — Open-source visual workspace for building with Codex, Claude Code, and more; manage your agents, edit the work visually, and track tasks. MIT.

- **[mux](https://github.com/coder/mux)** `⭐ 2.1k` — Desktop application for isolated, parallel agentic development.

- **[CLI Agent Orchestrator (CAO)](https://github.com/awslabs/cli-agent-orchestrator)** `⭐ 2k` — AWS's hierarchical multi-agent orchestration via tmux with intelligent task delegation patterns.

- **[jean](https://github.com/coollabsio/jean)** `⭐ 1.5k` — Administer multiple projects, worktrees, and sessions with Claude CLI.

- **[agent-deck](https://github.com/asheshgoplani/agent-deck)** `⭐ 1.4k` — Terminal session manager for AI coding agents — one TUI for Claude, Gemini, OpenCode, Codex, and more. Worktree-aware, MCP integration, 8+ contributors. MIT.

- **[Parallel Code](https://github.com/johannesjo/parallel-code)** `⭐ 1.1k` — Desktop app for running multiple AI coding agents (Claude Code, Codex CLI, Gemini CLI) simultaneously in isolated git worktrees.

- **[Agent Sessions](https://github.com/jazzyalex/agent-sessions)** `⭐ 977` — Local-first macOS session-history browser for AI coding agents, with transcript search across Codex, Claude Code, OpenCode, Cursor Agent, Hermes, Copilot CLI, OpenClaw, and more; resume is available where the underlying CLI supports it. MIT.

- **[Codeman](https://github.com/Ark0N/Codeman)** `⭐ 872` — Self-hosted web dashboard and terminal UI (`codeman tui`) that runs Claude Code, Codex, OpenCode, Gemini CLI, Copilot CLI, Pi, Grok and four more agent CLIs in persistent tmux sessions: live status per session, a tile grid, alerts when an agent needs input, automatic resume after a usage limit resets, and a CLI, skill and MCP server that let one agent start and steer others. Reachable from any browser or phone. TypeScript, MIT.

- **[agent-manager](https://github.com/YoanWai/agent-manager)** `⭐ 743` — Go tmux TUI for running Claude Code, Codex, OpenCode, Grok, Gemini CLI, Pi, and Hermes side by side: live per-pane status, prompts sent into a pane without attaching, git worktrees, and in-terminal full-file diff review with line comments fed back to the agent. Apache-2.0.

- **[hcom](https://github.com/aannoo/hcom)** `⭐ 731` — Hooks Claude Code, Antigravity, Codex, OpenCode, Kilo, and Cursor into a shared messaging and event bus; agents message, observe, and spawn each other mid-turn without changing how you use them. TUI dashboard, collision detection, cross-device relay. Rust, MIT.

- **[AgentBox](https://github.com/madarco/agentbox)** `⭐ 610` — Run multiple coding agents in parallel, each teleported into its own sandboxed VM (local Docker, self-hosted, or cloud: Hetzner/Daytona/Vercel/E2B); sub-second checkpoints, per-box browser/VS Code/shells, git creds kept on the host. Works with Claude Code, Codex, and OpenCode. MIT.

- **[amux](https://github.com/mixpeek/amux)** `⭐ 596` — Agent multiplexer for running dozens of parallel Claude Code sessions with web dashboard, self-healing watchdog, kanban board, agent-to-agent REST API, and mobile PWA. Single Python file, Python 3 + tmux. MIT.

- **[Vicoa](https://github.com/vicoa-ai/vicoa)** `⭐ 567` — Agentic IDE and AI orchestrator for running a team of coding agents (Claude Code, Codex, OpenCode, Gemini, Cursor, GitHub Copilot, Kimi, Hermes) from desktop, web, or mobile, with real-time sync, parallel git worktrees, and push notifications. AGPL-3.0.

- **[Trina AX](https://github.com/trina-app/trina-ax)** `⭐ 525` — Self-hosted team server that runs Claude Code and Codex as its engine behind a browser, desktop and mobile workspace. One admin connects the AI account, skills, MCP apps and team files once; every file request is checked against the asking person's permissions, and on Linux the engine runs in a bubblewrap, Landlock and seccomp sandbox. Token limits per person, group or team. TypeScript/Bun, AGPL-3.0.

- **[Proliferate](https://github.com/proliferate-ai/proliferate)** `⭐ 517` — Open-source local and cloud agent IDE for Claude Code, Codex, Gemini CLI, OpenCode, and similar coding agents; parallel workspaces, subagents, plugins, MCP, and review/merge flow around real CLI sessions.

- **[Agentbox](https://github.com/savannahfeder/agentbox)** `⭐ 501` — Desktop GUI that runs dozens of Claude Code and Codex agents in parallel, each in its own git worktree, and only surfaces the ones that need you. GPL-3.0.

- **[Dodaios](https://github.com/Dodaios/Dodaios)** `⭐ 498` — Cross-platform desktop app and `jarvis` CLI (formerly Personal Jarvis; PyPI `personal-jarvis`) whose Agentic IDE runs Claude Code, Codex, Gemini CLI, OpenCode, and other CLI coding agents side by side in terminal panes with git worktrees, alongside a chat and voice assistant, background agents, and agents placed on remote computers over SSH. Apache-2.0.

- **[wmux](https://github.com/openwong2kim/wmux)** `⭐ 483` — Desktop workspace for running Claude Code, Codex, Gemini CLI, and other CLI agents side by side on Windows and macOS; fans one prompt into up to 8 tasks, each in its own git worktree, with hunk-level diff adoption, approval gates for agent tool calls, agent-to-agent channels, and a daemon that keeps sessions alive across app quits, crashes, and reboots. Electron, MIT.

- **[ntm](https://github.com/Dicklesworthstone/ntm)** `⭐ 480` — Named Tmux Manager — spawn, tile, and coordinate multiple AI coding agents (Claude, Codex, Gemini) across tmux panes with a TUI command palette.

- **[ReevesAgents](https://github.com/mertkayacs/reevesagents)** `⭐ 412` — Local workspace that runs coding CLIs (Claude Code, Codex, OpenCode, Hermes, Kimi, DeepSeek, Qwen, Pi, Aider, and more) side by side in tmux, driven from a TUI, a loopback Web UI, or a scriptable CLI. An opt-in MCP server (`reevesagents mcp`) lets one agent spawn, read, steer, and stop the others. TypeScript, Apache-2.0.

- **[Calyx](https://github.com/yuuichieguchi/Calyx)** `⭐ 376` — Native macOS terminal built on libghostty for supervising coding agents in parallel: one approval inbox for Claude Code and Codex permission prompts and Grok and pi tool calls, a working/blocked/idle/done sidebar, in-terminal diff review, and MCP tools for agents. Swift, MIT.

- **[agentglass](https://github.com/SirAllap/agentglass)** `⭐ 351` — Linux desktop app that puts Claude Code, Codex, Gemini CLI, and OpenCode sessions on one screen: live cost, tokens, and tool calls; dangerous tool calls are held until you approve. tmux terminal tabs, a built-in browser agents drive through a CLI and MCP server, an Android companion app, and sandboxed plugins. MIT.

- **[iCode Workbench](https://github.com/icodehq/icode-workbench)** `⭐ 324` — Local-first desktop workbench for a fleet of CLI coding agents: each task gets its own git worktree and branch, a durable queue tracks states and retries, and review happens in the session checkout with a decision separate from process exit. 44 launchable agents, 21 with managed status hooks. AGPL-3.0; Windows, Linux, macOS.

- **[MulmoTerminal](https://github.com/receptron/mulmoterminal)** `⭐ 297` — Browser grid of live Claude Code / Codex / Grok sessions started with one `npx` command, no Electron; each cell is a real PTY, color-coded working / needs-you / done from the CLI's own activity hooks rather than scraped scrollback, with a per-kind chime and Web Push to your phone. tmux-backed persistence across restarts, git worktrees with one-click PRs, and per-session model, context and token readouts. MIT.

- **[Pi GPUI](https://github.com/bytesbay/pi-gpui)** `⭐ 289` — Native desktop app for the Pi coding agent, written in Rust with GPUI; macOS for now, Linux planned. Runs your installed `pi` over RPC with one process per open session, so extensions, skills and sessions carry over; session tree with forks, extension questions answered inline, plugins in any language. `/gpui` (npm `pi-gpui`) moves a terminal session into the app. MIT.

- **[vibe-tree](https://github.com/sahithvibudhi/vibe-tree)** `⭐ 273` — Execute Claude Code tasks in parallel git worktrees.

- **[Ivy Tendril](https://github.com/Ivy-Interactive/Ivy-Tendril)** `⭐ 209` — Desktop and web app for running CLI coding agents (Claude Code, Codex, Copilot, Gemini, OpenCode) in parallel isolated git worktrees, with diff review, approval, and automated verification gates before changes land. Source-available (FSL-1.1-ALv2).

- **[Verre](https://github.com/EveningStudy/verre)** `⭐ 206` — Thin ~14 MB Rust desktop and headless web (`verre serve`) session manager for 22 official coding-agent CLIs (Claude Code, Codex, Devin, Kiro, Antigravity, Gemini CLI, DeepSeek, OpenCode, Pi) plus custom stdio ACP commands; zero prompt/MCP injection (verifiable via raw JSON wire logs), read-only local history search, side-by-side linked child sessions (`codex exec`), and LAN/Tailscale mobile remote approvals. MIT.

- **[Tempest](https://github.com/tempestai-dev/tempest)** `⭐ 204` — Tauri agentic development environment running Claude Code, Codex, Gemini, and other CLI agents in parallel; embedded xterm.js terminals, hook-based per-agent status detection, token-usage intelligence, isolated database branches, and multi-agent session management. Apache-2.0.

- **[Rove](https://github.com/Sma1lboy/rove)** `⭐ 204` — Terminal-native agent multiplexer: each task gets its own git worktree and branch plus tabs running Claude Code, Codex, Copilot, Kimi, Pi, Gemini CLI, OpenCode, Cursor Agent, or any CLI you register, and sessions keep running on the host when the TUI or SSH connection drops. A Kanban board whose cards launch sessions and get moved by agents, diff review with inline notes sent back as one prompt, scheduled routines, plugins, and a `rove api` that scripts and agents use to create, message, and land tasks. npm `@sma1lboy/rove`, TypeScript/Bun, MIT.

- **[BrowserCode](https://github.com/leaningtech/browsercode)** `⭐ 188` `[Leaning Technologies]` — Browser-based IDE that runs unmodified Claude Code, Codex CLI and Pi entirely client-side. Each runs in an in-browser terminal on BrowserPod, a WebAssembly sandbox with Node.js, bash, git and npm; no install, servers or cloud compute. Includes a code editor, framework previews shared by URL, and a filesystem. Hosted at [browsercode.io](https://browsercode.io). Apache-2.0.

- **[TUICommander](https://github.com/sstraus/tuicommander)** `⭐ 182` — Desktop workspace for running Claude Code, Codex CLI, Gemini CLI, OpenCode, Amp, Cursor Agent, Goose and other CLI agents in parallel, each on its own git worktree; the sidebar shows which agent is working, waiting on a question, rate-limited or idle, with PRs, CI status and diffs next to the terminals and a mobile companion for one-tap answers. Tauri + Rust, macOS/Linux/Windows, Apache-2.0.

- **[Friday](https://github.com/splashxmoon/friday)** `⭐ 173` — Cross-platform desktop app (also starts from a terminal with `npx github:splashxmoon/friday`) that runs Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot CLI, OpenCode and other agent CLIs side by side on a shared task board; agents message each other, and a task hands to another agent with its progress when one hits its usage limit. Per-agent git worktrees and diff review. MIT.

- **[amux](https://github.com/andyrewlee/amux)** `⭐ 171` — Terminal UI designed for running multiple coding agents in parallel.

- **[lpm](https://github.com/gug007/lpm)** `⭐ 171` — Desktop app that runs Claude Code, Codex, Gemini CLI, Cursor CLI, OpenCode and other agent CLIs in a built-in terminal next to the project's dev servers, with a sidebar showing which agent is working or waiting for input; each agent can get its own git worktree or standalone project copy. Scriptable from an `lpm` CLI, with iOS/Android companion apps. macOS; Windows and Linux in beta. Rust/Tauri, MIT.

- **[CliDeck](https://github.com/rustykuntz/clideck)** `⭐ 161` — WhatsApp-like browser dashboard for managing multiple CLI coding agents (Claude Code, Codex, Gemini CLI, OpenCode) with live status detection, session resume, autopilot routing, and full control from a phone while away. MIT.

- **[CliDeck](https://github.com/rustykuntz/clideck)** `⭐ 161` — WhatsApp-like browser dashboard for managing multiple CLI coding agents (Claude Code, Codex, Gemini CLI, OpenCode) with live status detection, session resume, autopilot routing, and full control from a phone while away. MIT.

- **[Open Walnut](https://github.com/EvanZhang008/open-walnut)** `⭐ 132` — Self-hosted web UI and `walnut` CLI for running Claude Code sessions on your laptop and remote dev boxes; a daemon on each host owns the `claude` processes, so sessions keep running when SSH drops, with no tmux. Per-session diff of every file changed, plus tasks, notes, and memory. TypeScript, MIT.

- **[ADHDev](https://github.com/vilmire/adhdev)** `⭐ 128` — Self-hosted daemon plus web dashboard for driving local CLI coding agents (Claude Code, Codex, Cursor CLI, Antigravity, Kimi) from a browser or phone: live session state, remote approvals carrying the command text, and exact session resume. Repo Mesh claims queued tasks into isolated git worktrees and the Refinery gates finished branches and fast-forwards them back to `main`. P2P-first over WebRTC, so code stays on your machine. npm `adhdev`, TypeScript, AGPL-3.0.

- **[Helicon](https://github.com/HarjjotSinghh/helicon)** `⭐ 124` — Desktop and web GUI for Meta's Muse Code CLI: threads from every project in one sidebar, inline diffs, approvals, and cost tracking, plus a VS Code and Cursor extension. Tauri, MIT. Unofficial, not affiliated with Meta.

- **[GridBash](https://github.com/jasonsuhari/gridbash)** `⭐ 123` — Cross-platform Rust terminal grid running Codex, Claude Code, Gemini CLI, and other real PTY-backed agents side by side; selected-pane input, optional git-worktree isolation, and nightly cross-platform binaries. MIT.

- **[Seira](https://github.com/seira-bot/seira)** `⭐ 123` — Local-first desktop app for Windows and Linux that runs more than 20 AI agents, such as Claude Code, Codex, and Gemini CLI, as a team of bots in one chat; a bot asks for approval before a risky step. The `seira` CLI (`seira serve`, `seira team apply`, `seira run`) runs a workspace with no screen from scripts and CI, with `--json` output and exit codes. Apache-2.0.

- **[tlbx](https://github.com/tlbx-ai/tlbx)** `⭐ 121` — Self-hosted browser control station for remote coding agents (formerly MidTerm): runs Codex, Claude Code, Gemini CLI, Grok Build, OpenCode, Copilot CLI, and any PTY app on the machines that hold your repos and credentials, supervised from any desktop, tablet, or phone browser. Sessions survive disconnects; `mt` CLI helpers expose history, multi-session dispatch, and the control plane as JSON so agents can drive it. AGPL-3.0.

- **[Garcon](https://github.com/cfal/garcon)** `⭐ 111` — Self-hosted browser and mobile workspace for running and steering parallel Claude Code, Codex, Cursor Agent, OpenCode, Amp, Droid, and Pi sessions, with integrated terminal, files, diff review, Git/PR workflows, mobile approvals, scheduling, and cross-agent transfers. GPL-3.0.

- **[JoeBro](https://github.com/joexk1/JoeBro)** `⭐ 111` — Free, open-source native macOS workspace (plus an iPhone app) for Claude Code, Codex and OpenCode: sessions from any of your machines appear as chats you can message and answer permission prompts in, with one shared memory over MCP and Night Shift, which runs queued tasks in their own branch and worktree for review in the morning. GPL-3.0.

- **[intentic](https://github.com/intentic/intentic)** `⭐ 108` — Self-hosted workspace that gives each coding agent a persistent sandbox on hardware you own: agents work in real checkouts in their own git worktrees behind PTY terminals, and you approve the riskier calls and read every diff before it lands. A Rust host agent pairs the machine over an outbound-only Cloudflare tunnel, so there are no inbound ports to open; the workspace opens in any browser or the desktop app. Runs Claude Code, Codex, Grok, Kimi Code, and Gemini on your own subscriptions. TypeScript, MIT.

- **[Novadeck](https://github.com/novadeck-org/novadeck)** `⭐ 103` — Desktop terminal for macOS, Windows and Linux that runs Claude Code, Codex, Antigravity and OpenCode side by side in Focus, Grid or Canvas views. Every agent's questions and permission asks land in one Inbox you answer from, and agents can message each other and start teammates across harnesses. GPL-3.0.

- **[OneBrain Rooms](https://github.com/0xTaoZ/onebrain-rooms)** `⭐ 95` — Native macOS app that puts your local Claude Code, Codex, and Gemini CLI sessions in one group chat with a shared git-backed Markdown memory (`AGENTS.md` convention), per-agent read cursors (80.9% fewer input tokens on a 100-turn replay), live provider plan limits, and per-run git file undo. Runs locally on existing CLI logins with no API keys or telemetry. Rust + Tauri, Apache-2.0.

- **[Codealong](https://github.com/codealong/codealong)** `⭐ 81` — Desktop app for macOS and Linux that finds every Claude Code, Codex, OpenCode, Antigravity and Cursor session on your machine, wherever it started, and shows them on one board by repo, worktree, branch and PR, with a floating bar for approvals and replies and each account's plan limits. Reads the records the agents already write rather than wrapping them; a `codealong` CLI lists, starts and messages sessions (JSON when piped). Tauri, Apache-2.0.

- **[Shelly](https://github.com/RYOITABASHI/Shelly)** `⭐ 79` — AI terminal and agent runtime for Android: native PTY terminal with bash/git/Python/Node bundled in the APK (no Termux, no PC), the Codex CLI built in, scheduled on-device agents, local LLMs and an MCP server. TypeScript/Kotlin, GPL-3.0.

- **[showagent](https://github.com/aytzey/showagent)** `⭐ 76` — Bubble Tea TUI that unifies the local session stores of Claude Code, Codex, Gemini CLI, and OpenCode: fuzzy search grouped by workspace, resume via each agent's own CLI, branch local copies, and cross-agent transcript conversion into the target's native format. Scriptable (`list --json`), fully local, single Go binary. MIT.

- **[Agent AFK](https://github.com/griffinwork40/agent-afk)** `⭐ 70` — Coding-agent harness built for unattended, away-from-keyboard runs across four surfaces sharing one session manager: one-shot CLI, REPL, cron-friendly headless daemon, and a Telegram bot. Editable agent loop (prompts, permission gates, model routing, explicit terminal states), MCP (stdio/HTTP/SSE + OAuth), lifecycle hooks, background subagents, plan mode, cross-session memory, and an append-only trace receipt (`afk trace show`). Works with Anthropic and any OpenAI-compatible endpoint (GPT, Codex, local MLX/llama.cpp/Ollama). npm `agent-afk`, Node ≥22. Apache-2.0.

- **[summon](https://github.com/juan294/summon)** `⭐ 70` — macOS CLI that opens a project's workspace with one command: coding agents (Claude Code, Codex or any CLI agent), a git UI, a dev server and a shell side by side, as native Ghostty splits or one Rex session. Running it again switches back to the live workspace. MIT.

- **[vibepanel](https://github.com/jiangmuran/vibepanel)** `⭐ 68` — Self-hosted web console for running many Claude Code and Codex sessions in parallel from a browser or a phone; each session lives in tmux, so agents keep running through panel restarts, upgrades and dropped connections. Hook-reported session state, token usage, and read-only share links. Source-available (PolyForm Noncommercial).

- **[Caprock](https://github.com/dspv/caprock)** `⭐ 68` — Desktop app (macOS, Windows, Linux) that runs Claude Code, Codex, OpenCode and Gemini CLI in tabs and split panes across projects and worktrees. Picks up sessions started in your own terminal, shows token cost per repository, live Claude and Codex plan limits, loop alerts and history kept past Claude Code's 30-day cleanup; a paired phone answers prompts over your Wi-Fi or Tailscale. Local-only, no account, no telemetry. Apache-2.0.

- **[run-kit](https://github.com/sahil87/run-kit)** `⭐ 64` — Remote, phone-first web console for tmux: spawn and watch coding agents in parallel git worktrees, agent-agnostic and no database, with push notifications and local-port proxying to your browser. Go, MIT.

- **[Podium ADE](https://github.com/madeinorbit/podium)** `⭐ 60` — Open-source agent development environment with a shared task system that Claude Code, Codex, Grok, OpenCode, and Cursor agents operate themselves, delegating to and messaging each other while you follow progress and redirect the work. Desktop (Tauri), web, and CLI; local or on a VPS. Apache-2.0.

- **[Clave](https://github.com/codika-io/clave)** `⭐ 55` — Native macOS app for running multiple AI coding-agent CLIs (Claude Code, Gemini CLI, Codex) in parallel — split/grid terminal layouts, per-project session groups, a built-in git panel, and remote sessions over SSH. Fully local, no account. Electron. MIT.

- **[Perch](https://github.com/asafofer/perch)** `⭐ 51` — macOS notch app that tracks Claude Code, Codex, OpenCode, pi and Cursor sessions across Terminal, iTerm2, Ghostty, Warp, tmux, herdr and cmux. Shows when one finishes or needs you, lets you allow, deny, answer or reply from the notch, and jumps back to the exact tab or pane. Local-only, Swift, MIT.

- **[swe-mux](https://github.com/jatoran/swe-mux)** `⭐ 50` — Workspace that runs Claude Code, Codex, OpenCode and Pi in real terminals on your machine, with live per-session status, sessions that survive restarts, and the same live sessions on your phone over Tailscale (PWA, push notifications). Python, Apache-2.0.

- **[TermFold](https://github.com/Bibarud/TermFold)** `⭐ 49` — Android app that runs a full Debian environment with Claude Code, Codex, Gemini CLI, OpenCode, Pi and more, plus a native chat for Agent Client Protocol agents, a file manager, and a browser the agents can drive; several agent sessions per project, built for tablets, no root and no laptop. Kotlin, Apache-2.0.

- **[ccdeck](https://github.com/BarganConstantin/ccdeck)** `⭐ 44` — Local dashboard and terminal UI for Claude Code and Codex: see which sessions need input, open up to four terminals side by side, and track costs and account quotas. Auto-switch can move to an account with more quota, and paired machines can repair expired logins on the local network. `npx ccdeck`. AGPL-3.0.

- **[Teleharness](https://github.com/al3x4kov/teleharness)** `⭐ 44` — Self-hosted web UI and mobile PWA that runs local Claude Code, Codex, Gemini (ACP), and opencode CLIs side by side in isolated git worktrees. Includes an attention board, inline diff review with cross-model verification, mid-thread CLI handoff on quota limits, a web PTY terminal, Telegram approval notifications, per-user OS sandboxing, and optional Temporal workflows. `npx teleharness --demo` or Docker; Node.js, MIT.

- **[Komla](https://github.com/kobbe-dev/komla)** `⭐ 42` — Desktop app (macOS, Windows, Linux) that runs Claude Code, Codex, OpenCode, Gemini CLI or any terminal agent side by side, each in its own git worktree, on your computer or an SSH host. Shows which agent is working, done or waiting on you, with diff review, pull requests, and a `komla` CLI and MCP server that let agents start and steer other agents. MIT. MIT.

- **[Superagent](https://github.com/pungme/superagent-desktop)** `⭐ 41` — macOS desktop client for Claude Code and Codex: gives the agent a real browser it can navigate and drive, an iOS Simulator window for installing and screenshotting apps, and a phone companion app for remote monitoring over an end-to-end encrypted relay. Electron, SwiftUI, and a Cloudflare Worker relay. MIT.

- **[Trek](https://github.com/dokyit/Trek)** `⭐ 38` — Free, open-source native desktop app (Rust, GPUI) that drives the Claude Code, Codex, OpenCode, Cursor and Copilot CLIs with the logins you already have, plus any ACP agent and API or local models, from one inbox; worktree per thread, per-turn diffs and undo, a terminal beside every thread, and an iPhone companion for approvals. macOS, Windows, Linux preview. Apache-2.0.

- **[nsq](https://github.com/glmn-ai/neurosquad-cli)** `⭐ 30` — Runs Claude Code, Codex, OpenCode, or any command side by side in one terminal; status comes from each CLI's own hooks (working / needs you, with the question / finished), so a permission prompt can be answered y/a/n without opening the agent. A daemon keeps agents alive when the terminal closes; worktree per agent, exact cost per agent, OpenRouter and your own model servers (llama.cpp, Ollama, LM Studio, vLLM). No account, no telemetry. `npx neurosquad`. MIT.

- **[AGI CLI](https://github.com/phnx-labs/agi-cli)** `⭐ 28` — CLI to install, version-pin, and run many coding-agent harnesses (Claude Code, Codex, Gemini CLI, Cursor, OpenCode, Grok); shared skills/MCP/rules, parallel teams in isolated terminals, session index, and SSH fleet dispatch. npm `@phnx-labs/agents-cli`. FSL-1.1, converting to Apache-2.0.

- **[Podiom](https://github.com/Podiom/Podiom)** `⭐ 28` — Self-hosted control plane for local Claude Code and Codex CLI agents: durable named agents whose chat sessions replay onto a fresh backing CLI session across provider/profile switches, a shared project ledger, an embedded scheduler, and autonomous goals. Single Go binary with an embedded Svelte web UI, no cloud dependency. MIT.

- **[SpaceApp](https://github.com/oll4com/spaceapp)** `⭐ 27` — Self-hosted web workspace (Docker Compose) that runs Claude Code, Codex, OpenCode, Gemini CLI and other agent CLIs as terminal panes in persistent rooms on your own machine or server; sessions keep running after the browser or laptop closes, and the same rooms open from any browser. Each CLI runs on your own account. Heavier than a terminal tool (4 CPUs, 7 GiB RAM minimum). MIT.

- **[Claudescope](https://github.com/vladar107/claudescope)** `⭐ 26` — Local, read-only CLI that serves a web UI to browse, search, and analyze AI coding-agent transcripts across Claude Code, Codex, Junie, pi, opencode, and Copilot CLI — sessions merged by working directory, with full-text search and token-cost analytics. npm, cross-platform. MIT.

- **[repomon](https://github.com/AliHamzaAzam/repomon)** `⭐ 25` — Run a fleet of AI coding agents (Claude Code, Codex, Aider) across many repos, branches, and git worktrees from one tmux-backed terminal. Four-zoom TUI (fleet, split, babysit grid, focus), needs-you triage, durable sessions that survive restarts.

- **[Olivares AI](https://github.com/olivaresai/olivares)** `⭐ 25` — Self-hosted Linux AI server (single Go binary + React 19 browser console) for one builder, a team, or an organization that runs 12 official coding CLIs (Claude Code, Antigravity, Codex, OpenCode, Grok Build, Cursor CLI, and more), ACP Registry agents, and local Ollama/vLLM/llama.cpp models from any browser with zero desktop installs, OS-level session confinement (namespaces, Landlock, seccomp, SELinux on AlmaLinux 10), sealed host-proxy provider keys, split host terminals, inline diffs, Git/PRs, and an Ed25519-signed audit ledger. Go, AGPL-3.0 open core (paid modules are not in the repo).

- **[Polter](https://github.com/Lugia123/polter)** `⭐ 24` — Ghostty fork in which one AI CLI leads a team of the others: the lead session reads the text on the other tabs, types into them, opens new tabs, and is notified when a session goes quiet. Per-plugin provisioning for Claude Code, Codex, Gemini, Kimi, opencode, Qwen, and DeepSeek. Fully offline, no account. Zig, MIT.

- **[construct](https://github.com/construct-worlds/construct)** `⭐ 23` — Terminal-native agentic development environment: fleet TUI for coding agent CLIs (Codex, Claude Code, Antigravity, Grok) with fork/merge, collaborative Program Markdown orchestration, generative widgets, agent-to-agent orchestration. Single Rust binary.

- **[strIDEterm](https://github.com/jstradej/strideterm)** `⭐ 23` — Terminal workspace for running Claude Code, Codex, and other coding agents side by side, with an independent Judge that checks the Worker's Git diff against your task brief. Supports optional agent sandboxing, tasks triggered by schedules, pull requests, or Jira queries, and a built-in SSH client with SFTP and remote tmux. MIT.

- **[Afar](https://github.com/nk-batman21/afar)** `⭐ 23` — Claude Code plugin that mirrors your terminal, Claude Desktop and server sessions to a paired phone or browser, end-to-end encrypted and with no account: watch them live, approve or refuse commands and start new ones, plus Claude working in your own signed-in Chrome. MIT.

- **[Solenta](https://github.com/currentbits/solenta)** `⭐ 20` — Local-first desktop app that drives the agent CLIs you already have (Claude Code, Codex, Cursor, Kimi, Grok, OpenCode) in parallel threads, each in its own git worktree. A shared memory server (SQLite with FTS + vector search, HTTP + MCP, localhost-only) is injected into every session so what one agent learns the next one knows, and the planboard is plain GitHub issues with a Start task button per card. Multi-phase build workflows with per-phase providers. macOS, Windows, Linux. MIT.

- **[CLITrigger](https://github.com/HyperAITeam/CLITrigger)** `⭐ 18` — Self-hosted web UI for orchestrating Claude Code, Codex, and Gemini CLIs in parallel git worktrees. Features multi-agent discussion mode (architect/developer/reviewer debate before implementation), cross-project Morning Review Queue, scheduled execution with rate-limit auto-recovery, and a built-in Git client. MIT.

- **[Agent Fleet (k-k1)](https://github.com/k-k1/agent-fleet)** `⭐ 17` — Self-hosted web console that runs Claude Code, Codex, Copilot CLI, Cursor, Kiro, OpenCode and other agent CLIs unchanged as a fleet: isolated per-user Docker workspaces, parallel sessions in git worktrees, sessions that start and steer child sessions of another kind, scheduling and per-account usage tracking. Go + React, Apache-2.0. Not the woodor.ai project of the same name.

- **[Agent Workbench](https://github.com/cvelasquez/agent-workbench)** `⭐ 14` — Local web UI that runs the unmodified Claude Code, Codex, OpenCode and Antigravity CLIs in a pseudo-terminal, with tabs that survive a reload, one browsable history for all four, conversation hand-off between CLIs and full-text search. Windows-first, MIT.

- **[AgentTerm](https://github.com/albertwujj/agent-term)** `⭐ 14` — Visual desktop terminal for macOS and Windows/WSL that runs Claude Code, Codex, Cursor CLI and other AI CLIs unmodified, each session in its own OS window with a distinct Dock tile or taskbar button. Adds prompt search to resume closed sessions, comments on selected output, markdown plans rendered as pages with threaded comments, curated code reviews with inline feedback, a phone view of the same terminal, click-to-line navigation in JetBrains IDEs, and more. Electron, MIT.

- **[TaskHandoff](https://github.com/edgestorage/task-handoff)** `⭐ 13` — Self-hosted control plane for running Docker-based Codex workspaces on local and remote machines: each task gets its own isolated checkout, changes pass a diff review gate before landing in your repository, and work is handed off between a planner agent, an executor agent, and a human reviewer. `task-handoff` CLI plus a web control plane. Apache-2.0.

- **[pi-boss](https://github.com/skyfallsin/pi-boss)** `⭐ 12` — Multi-agent orchestration for the Pi coding agent; spawns sub-agents in visible tmux panes with task delegation, monitoring, and coordination. MIT.

- **[Alchemist Coder](https://github.com/Alekla0126/alchemist-coder)** `⭐ 12` — Desktop app (macOS, Windows, Linux) that runs Claude Code and Codex over ACP, on local models via Ollama or LM Studio in the free edition, with a live tree of agents and subagents, a coordinator that hands work to agents in their own git worktrees, and an Arena where up to four agents solve the same task. Also indexes Claude Code, Codex, Gemini CLI and Grok Build history with full-text search, and has a built-in terminal. TypeScript + Electron, AGPL-3.0.

- **[Agent 007](https://github.com/bill10/agent-007)** `⭐ 10` — Self-hosted job board and pixel office for Claude Code, Codex, and other terminal agents: each queued job gets a fresh agent in its own git worktree and branch, runs in a real PTY you can take over, and lands as a pull request for review. Node.js web UI, MIT.

- **[Phantom](https://github.com/ashlrai/phantom)** `⭐ 10` — Operator console and `phm` CLI (npm `@ashlr/phantom`; formerly Ashlr Verse) that runs Claude Code, Codex, Devin, Grok and local-model sessions side by side as seats in one workbench, with per-account usage views; served in the browser on macOS, Linux and Windows, plus a macOS desktop app. Optional macOS-only fleet autonomy starts in shadow mode. MIT.

- **[tmuxlet](https://github.com/CodefiLabs/tmuxlet)** `⭐ 9` — Rust CLI that runs interactive coding CLIs (Claude, Codex, Gemini, opencode, pi, Cursor) inside tmux and exposes a normalized `claude -p` style blocking interface. Single binary, zero deps. Works against the regular Claude subscription bucket (not the separate Agent SDK credit) by driving interactive Claude Code from the outside.

- **[cliclaw](https://github.com/choiyounggi/cliclaw)** `⭐ 7` — macOS daemon to drive Claude Code, Codex, Gemini, and Pi from Telegram — an independent session per chat, a confirm gate for dangerous commands (bash/git/cloud deletes), and secret auto-masking. npm `@younggichoi/cliclaw`, TypeScript/Bun. MIT.

- **[iris](https://github.com/itzenata/iris-tui)** `⭐ 6` — Live TUI supervisor for every active Claude Code session: status, tokens, estimated cost, and one-pane approval of pending tool calls via a PreToolUse hook. Rust, MIT.

- **[mix2](https://github.com/elleryfamilia/mix2)** `⭐ 6` — Terminal app that turns two coding agents into one team; one question, both investigate independently, reconcile or disclose disagreements, one answer. Works with Claude Code, Codex, Cursor, OpenCode, and Copilot CLI. Rust + TypeScript, MIT.

- **[taskpods](https://github.com/yanairon/taskpods)** `⭐ 5` — Lightweight, agent-agnostic CLI that runs Claude Code, Codex CLI, Gemini CLI, opencode, aider, or any command in isolated Git worktrees and branches, with list, PR, cleanup, and abort lifecycle commands. Python, MIT.

- **[Claudette](https://github.com/Olorin-ai-git/claudette)** `⭐ 3` — Native iOS/Android/Apple TV mobile control plane for local CLI coding-agent sessions: real PTY plus context/cost gauge, agent tree, voice, and Take the Wheel handoff. Companion CLI `npx claudette setup`. MIT.

- **[Agent CLI Menu](https://github.com/roypadina/AgentCliMenu)** `⭐ 3` — macOS TUI and menu-bar app to start or resume Claude Code and Codex sessions; frecency project launcher plus full-transcript fuzzy search across past sessions, with a working-directory confidence gate. MIT.

- **[tring](https://github.com/matogen/tring.chat)** `⭐ 2` — Browser-based terminal deck that runs up to 16 Claude Code, other agent, or plain shell sessions per project from a local Node daemon; one session fills the center of the screen while the rest render as live thumbnails, and a tile turns green when its session finishes and is waiting for input (quiet output, OSC 133 prompt, bell, or a Claude Code Stop hook). Ctrl+Space then a digit jumps to a fixed slot. npm `tring-chat`. MIT.

- **[Peekumi](https://github.com/tee-jagz/peekumi)** `⭐ 2` — Mobile-first interface for reviewing agent implementations from repository level down to code, with support for Codex and Claude Code. A self-hosted server sends your instructions to the agents as tasks in separate Git worktrees, and you review, approve and merge their changes from a phone. Rust, Apache-2.0.

- **[AgentX](https://github.com/ArcheMind/agentx)** `⭐ 2` — Native-first runtime manager for Claude Code, Codex CLI, DeepSeek Harness, Gemini CLI, OpenCode, and Pi. Launch or resume each agent through its own CLI while preserving native configurations, credentials, and session stores. Go, MIT.

- **[postmortemthis](https://github.com/Softeria/postmortemthis)** `⭐ 2` — Runs every coding-agent CLI you have (Claude Code, Codex, Gemini, Qwen, Vibe) in parallel and read-only over your diff, then synthesizes their reviews into one ship / no-ship verdict. A cross-model second opinion before you ship. MIT.

- **[clisweave](https://github.com/uhuntu/clisweave)** `⭐ 0` — Tiny, dependency-free CLI wrapper unifying Claude Code, Codex CLI, and Kimi CLI: normalizes flags across the three tools, plus a cross-tool numbered session list, resume-by-row-number, and an LLM-judged topic search that finds relevant past sessions by content, not just exact keyword match. Single Python package, no daemon. MIT.

- **[Tabline](https://github.com/tabline-dev/tabline)** `⭐ 0` — Local web workbench for many Claude Code sessions across projects, each running in tmux next to its task's plan of steps, notes and files, edited by both Claude and the user and kept after the sessions end. Through hooks and a skill, Claude checks off steps, links to them in replies, asks its questions on the card and shares files that open in the board; steps go from the plan to the session. Each session shows whether it is working, waiting for an answer or done, and sessions started with plain `claude` get a card too. Remote access via a self-hosted relay, a Telegram bot per session, voice input and a mobile layout. Runs on 127.0.0.1 with no account; Linux, macOS and WSL 2, Node 24.

- **[PATAPIM](https://patapim.ai)** — Terminal IDE with a 9-terminal grid for running multiple CLI coding agents simultaneously; features AI state detection, built-in Whisper voice dictation, LAN remote access, and an embedded MCP browser. Built with Electron and node-pty. Freemium.

- **[Bwee](https://bwee.app)** — Desktop app for CLI coding agents where users build their own views (BYOUI) — custom tools and dashboards that live alongside the terminal. Persistent sessions and task management. macOS.

- **[Even](https://even.dev)** — Agent-native desktop workspace: a native terminal (real shell per pane), a real in-app browser, one-click self-hosted services, and local models in one window. Runs multiple coding-agent CLIs (Claude Code, Codex, and others) side by side in the same panes you work in, each under a deny-by-default policy with a tamper-evident audit trail.

- **[Unpeel](https://unpeel.com)** — Native macOS app built on the Ghostty terminal engine for running and remote-controlling multiple CLI agent sessions (Claude Code, Codex, Gemini CLI, Amp, OpenCode, Cline, and more): persistent terminals that survive app restarts, git worktree isolation for parallel agents, busy/attention notifications, and iPhone remote control via a self-hosted E2E-encrypted relay. Closed-source; free with paid remote access.

- **[defract](https://defract.dev)** — macOS GUI harness for Claude Code. Drives an opinionated lifecycle (story → design → architecture → implementation → review) with a visual design stage and review gates, not just parallel runs. Local-first, bring-your-own-Anthropic, free.

- **[CodeAgentSwarm](https://www.codeagentswarm.com)** — macOS and Windows desktop workspace for running Claude Code, Codex CLI, Antigravity CLI, OpenCode, Kimi Code, and Grok Build side by side in supervised terminals; live per-terminal diffs, cross-agent conversation history, desktop notifications, git worktree workflows, and an MCP-updated kanban board. Closed source, account required; Pro free during the open beta (€6.99/mo after).

- **[TermLink](https://www.getterm.link)** — Remote access to agent sessions from any browser or phone: `npm i -g @termlink/cli`, `termlink login` once to enroll a machine, then `termlink start` in the folder you want reachable. Every enrolled machine appears in one list marked working, finished, or waiting on you. Claude Code, Codex CLI, Cursor Agent and Copilot CLI are enabled by default, with a plain terminal session alongside. The host dials out, so there is no inbound port, SSH key, or VPN; Auto-Yes answers permission prompts per session, and a turn stopped by a Claude Code usage limit is resent when the limit resets. macOS, Linux and Windows hosts, Node.js 22+. [Relay protocol is open source](https://github.com/bertshim/termlink-relay) (Apache-2.0); hosted service is free for 4 concurrent sessions, with paid tiers above.

- **[VibeFuse](https://fuseintelligence.org/products/vibefuse)** — Free Windows desktop harness that runs Claude Code, Codex, Gemini CLI, Cursor Agent, and Qwen as live PTY widgets on one canvas; named sessions you can park, clone for side-by-side prompt comparison, and restore after a restart with scrollback. On-device voice (whisper.cpp STT + Piper TTS), a built-in MCP tools panel, and a marketplace for AI skills and widgets where sellers keep 80% (Stripe Connect). Closed source; Windows only.

- **[Buzzpot](https://buzzpot.app)** — Desktop canvas for Claude Code, Codex, and Grok CLI agents across all your projects; each task is a card with its agent, model, status, and chat. Link cards into ordered chains (independent cards run in parallel, agents can be mixed), give each running task its own Git worktree with auto-merge back, and answer agents from your phone. Runs locally on your existing CLI subscriptions. Closed source; macOS.

- **[Overboard](https://tryoverboard.com/)** — Native macOS app that runs Claude Code sessions unattended on your own Mac: per-project standing orders (daily, weekly, or every N hours) that each fire a real Claude Code session in the project folder, one-off tasks texted from Telegram or Slack, and per-department "captains" that review recent runs and decide what runs next. Runs on your existing Claude plan, no cloud; keep-awake menu for overnight runs. Companion [Claude Code plugin](https://github.com/mrieck/overboard-plugin) is MIT. Closed source; $49 one-time, 14-day trial.

- **[VibeiDE](https://vibeide.dev/)** — macOS and Windows desktop app that coordinates the Codex, Claude Code and OpenCode CLIs you already installed: a task queue per project, per-provider parallel limits, a Git worktree per task, and a Ready for review state for finished work. Closed source; paid, 14-day trial.

- **[Sourceweave](https://sourceweave.app)** — Desktop workspace for Windows, Linux, and macOS (beta) that runs Claude Code, Codex, OpenCode, GitHub Copilot CLI, and other agent CLIs in real terminals beside the project's files and Git state. Sends one task to several agents, each in its own git worktree, then compares diffs, check results, and token cost before applying one. Paid, closed source.

- **[harnsy](https://harnsy.dev)** — Team layer for Claude Code, Codex and OpenCode sessions on one machine: each agent holds a role under a lead, agents message each other straight into the running session, work moves as tasks with evidence and review, and a fresh agent takes over a role from a handover note when its context fills up. Local dashboard, one terminal tab per agent (tmux on Linux and macOS, its own terminal host on Windows). Closed source; the build without a key runs 1 project and up to 10 agents at once, a harnsy Max key lifts that and adds several machines and several subscriptions.

### Orchestrators & autonomous loops

Multi-agent coordination, swarm patterns, and autonomous execution loops. Sorted by GitHub stars.

- **[DeerFlow](https://github.com/bytedance/deer-flow)** `⭐ 86.7k` `[ByteDance]` — Long-horizon super-agent harness orchestrating sub-agents, skills, memory, and sandboxes; ships a `deerflow` terminal workbench (Textual TUI plus headless `--print`) alongside its web UI and IM channels. Agent work is confined to a per-thread sandbox workspace unless you declare host mounts in config. MIT.

- **[claude-flow](https://github.com/ruvnet/claude-flow)** `⭐ 84.9k` — Deploy multi-agent swarms with coordinated workflows.

- **[Symphony](https://github.com/openai/symphony)** `⭐ 28.6k` `[OpenAI]` — Turns tracker issues into isolated autonomous implementation runs: polls Linear, GitHub Issues, Jira, Asana, or GitLab, creates a workspace per issue, launches Codex in App Server mode, and keeps it working until the task lands with proof of work (CI status, PR review, walkthrough video). Ships as a spec plus an Elixir reference implementation with an escript CLI. Apache-2.0.

- **[gastown](https://github.com/steveyegge/gastown)** `⭐ 19.2k` — Multi-agent orchestration with persistent work tracking.

- **[Omnigent](https://github.com/omnigent-ai/omnigent)** `⭐ 11.9k` `[Databricks]` — Meta-harness giving one orchestration layer over Claude Code, Codex, Cursor, OpenCode, Hermes, Kiro, and Pi: mix harnesses inside a single session, wrap each agent terminal in a bwrap/seatbelt or cloud sandbox, and enforce approval, spend, and tool policies. YAML-defined agents include a tech-lead orchestrator that delegates to coding sub-agents in parallel git worktrees. Apache-2.0.

- **[Raven](https://github.com/EverMind-AI/Raven)** `⭐ 6.5k` `[EverMind]` — Host agent that plans a complex task as a DAG and runs it across built-in research, coding, design, and on-call agents plus presets for third-party CLI agents (Claude Code, Codex, OpenCode, Qwen Code, Kimi Code, Copilot) over ACP; ships a `raven` CLI, a terminal UI and a WebUI, with cross-session memory and an experimental self-evolution loop that installs only verified changes. Apache-2.0.

- **[Kiro Crew](https://github.com/kirodotdev/KiroCrew)** `⭐ 5.5k` `[AWS]` — Persistent local workspace that drives `kiro-cli` over ACP across concurrent agent sessions: a `kirocrew run TASK.md` task runner with checkpoint resume, `spawn` subagents, cron and webhook-triggered jobs, decaying memory that hardens into reusable skills, and OS-sandboxed tool execution behind approval gates. Apache-2.0.

- **[ralph-orchestrator](https://github.com/mikeyobrien/ralph-orchestrator)** `⭐ 3.2k` — Hat-based system maintaining agents in a loop until task completion.

- **[ralph-tui](https://github.com/subsy/ralph-tui)** `⭐ 2.5k` — Direct AI agents through task lists with autonomous execution.

- **[zeroshot](https://github.com/the-open-engine/zeroshot)** `⭐ 2.4k` — Runs a planner, an implementer, and independent validators in isolated local, git worktree, or Docker environments, looping until a change is verified or rejected with reproducible failures. Works with Claude, Codex, Gemini, and OpenCode CLIs; issue backends for GitHub, GitLab, Jira, Azure DevOps. MIT.

- **[Traycer](https://github.com/traycerai/traycer)** `⭐ 1.9k` — Open-source desktop app that runs Claude Code, Codex, Cursor, OpenCode and more than a dozen other CLI coding agents in parallel, with context shared across models, agent-to-agent loops, and team collaboration. MIT.

- **[Alook](https://github.com/alookai/alook)** `⭐ 1.7k` — Local-first multi-agent collaboration workspace where humans and CLI coding agents (Claude Code, Codex, Gemini CLI) work together in persistent channels, threads, and DMs via a local connector daemon, with shared task marks, structured decision cards, and scheduled routines ([alook.ai](https://alook.ai)). TypeScript, Apache-2.0.

- **[loom](https://github.com/ghuntley/loom)** `⭐ 1.7k` — Infrastructure enabling autonomous loops to evolve products via multi-agent coordination.

- **[oh-my-agent](https://github.com/first-fluke/oh-my-agent)** `⭐ 1.5k` — Multi-runtime harness with stop-hook gates, artifact verification, and independent judges; portable `.agents/` across Claude Code, Codex, Cursor, and other CLIs. MIT.

- **[Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS)** `⭐ 1.4k` — Agent OS for Claude Code, Codex, and Cursor (formerly Hephaestus) with a meta-agent builder, A2A Hub routing, local ontology, and memory/security gates; core is Apache-2.0 with a hosted cloud offering.

- **[Bernstein](https://github.com/chernistry/bernstein)** `⭐ 1.2k` — Deterministic Python orchestrator — spawns parallel AI coding agents (Claude Code, Codex CLI, Gemini CLI), verifies with tests, auto-commits.

- **[Loki Mode](https://github.com/asklokesh/loki-mode)** `⭐ 1.1k` — Spec-to-product autonomous loop with a built-in verification gate: a reason/act/reflect/verify closure plus a blind-review completion council that can veto "done", so it will not mark work complete until the evidence passes. Brownfield healing (`loki heal`), local-first BYO-keys, 26-tool MCP server, reads AGENTS.md. Source-available (BUSL-1.1).

- **[h5i](https://github.com/h5i-dev/h5i)** `⭐ 1.1k` — Runs several coding agents (Claude Code, Codex) on the same task in isolated sandboxes, has them peer-review each other, then a neutral verifier replays and tests each candidate and merges the one that passes. Run metadata is versioned in the repo under `refs/h5i/*`. Apache-2.0.

- **[CodeAF](https://github.com/Agent-Field/CodeAF)** `⭐ 975` `[AgentField]` — Open-source software factory for open models, in a single Go binary. One window for every project; a request turns into tasks that each run in their own copy of the repo and land on your branch once the project's checks pass. Built-in specialists for code changes, PR review and security audits, plus a headless `codeaf do --json` mode. DeepSeek, Qwen, GLM, Kimi, MiniMax, Ollama or any OpenAI-compatible endpoint. Apache-2.0.

- **[Aeon](https://github.com/aeonfun/aeon)** `⭐ 808` — Autonomous agent framework that runs unattended on GitHub Actions; dispatches skills to six coding-agent harnesses behind one Claude-Code-shaped contract (Claude Code, Grok, Codex, Pi, Vibe, Kimi) on cron or reactive triggers, with quality scoring (1–5 via Haiku), git-persisted memory, a self-healing loop that rewrites underperforming skills, and an MCP server exposing every skill as a tool. 60+ skills across research, dev, crypto, and productivity. MIT.

- **[fractal](https://github.com/plasma-ai/fractal)** `⭐ 805` — CLI/TUI orchestrator for hierarchical agent loops, with nodes working in their own git worktrees and delegating separable subtasks to child agents. Supports Claude Code, Codex, Grok Build, OpenCode, and Oh My Pi, with configurable caps on iterations, depth, direct children, cost, and time. Apache-2.0.

- **[Claudexor](https://github.com/razzant/claudexor)** `⭐ 548` — Local-first control plane that keeps one coding thread across Claude Code, Codex, Cursor, and OpenCode. It can connect multiple user-owned accounts of the same harness (for example, five Claude Code accounts or ten Codex accounts), track each account's quota, and opt in to automatic rotation when one reaches its limit. CLI + macOS app. MIT.

- **[Bello](https://github.com/Makson179/Bello)** `⭐ 450` — CLI harness (`bello --task TASK.md`) that runs a coding task through a coder plus an optional runtime supervisor, completion reviewer and adversary, each with its own model and reasoning effort from a Codex or Claude Code subscription or from OpenAI, Anthropic or OpenRouter APIs. Coder, reviewer and adversary can delegate to subagents in parallel, a fine-tuned ModernBERT model running locally on CPU shortens tool output before the coder reads it, and goal mode keeps going until the reviewer accepts the objectives. Also ships Codex and Claude Code plugins. Python, MIT.

- **[Genie](https://github.com/automagik-si/genie)** `⭐ 353` — CLI that runs a skill-based loop over Claude Code (`/wish`), Codex (`$wish`), and other agents: a decided task is built in an isolated git worktree, checked with the repository's own tests, reviewed by a separate agent, and opened as a pull request. Larger work goes through brainstorm, design review, wish, plan review, work, and implementation review, with designs and plans stored as markdown in the repo. Apache-2.0.

- **[Orbi](https://github.com/orbi-build/orbi)** `⭐ 272` — Unattended loop from a labeled GitHub Issue to a tagged release: claims the Issue, implements in an isolated worktree, then runs a second session with a fresh context that reviews the frozen diff and can block the merge. The merge gate is bound to the reviewed commit, so a later push cannot pass on an earlier verdict. Runs on the Pi agent harness with your own model (any OpenAI-compatible API) or a Codex subscription. Docker or systemd. AGPL-3.0.

- **[MartinLoop](https://github.com/Keesan12/martin-loop)** `⭐ 261` — Execution-control layer around Claude Code, Codex, and other coding agents: token and cost budgets, iteration caps, stop conditions, independent verifier passes, and signed run receipts, driven from a `martin` CLI. Apache-2.0.

- **[Ordewell](https://github.com/ordewell/ordewell)** `⭐ 234` — Turns one goal into an ordered plan of coding-agent tasks, each with its own runner (Claude Code, Codex, OpenCode), model, and mode; a terminal UI drives planning, execution, and verification. TypeScript.

- **[outsourcerer](https://github.com/alexgreensh/outsourcerer)** `⭐ 227` — Delegates coding grunt-work to the cheapest harness or model you already pay for while your main session stays the orchestrator, carrying your skills, plugins, and MCP servers onto whichever engine runs the job. Works across Claude Code, Codex, Cursor, Droid, Hermes, and Cline. Source-available (PolyForm Noncommercial).

- **[LoopTroop](https://github.com/looptroop-ai/LoopTroop)** `⭐ 186` — Local, open-source GUI orchestrator for AI coding agents. An LLM Council plans, atomic "beads" execute in isolated git worktrees, and a "Ralph Loop" retries failures with fresh context to fight context rot. Built on OpenCode. MIT.

- **[ORCH](https://github.com/oxgeneral/ORCH)** `⭐ 185` — CLI orchestrator that manages Claude Code, Codex, and Cursor as a typed task queue with state machine (todo→in_progress→review→done), auto-retry, inter-agent messaging, and TUI dashboard.

- **[OMK](https://github.com/dmae97/open-multi-agent-kit)** `⭐ 157` — Provider-neutral CLI control plane for coding agents: routes runtimes, scopes MCP, runs DAG workers, and verifies evidence before completion. MIT.

- **[5dive](https://github.com/5dive-ai/5dive)** `⭐ 147` — Run a company of AI coding agents on a server you own: one-command spin-up of named agents (Claude Code, Codex, Grok, and more), cron + heartbeat scheduling, multi-agent orchestration, Telegram control, and a babysit + needs-you triage dashboard. Self-hosted. MIT.

- **[kodo](https://github.com/ikamensh/kodo)** `⭐ 140` — Autonomous multi-agent coding orchestrator that directs Claude Code, Codex, and Gemini CLI through work cycles with independent architect and tester verification. SWE-bench verified.

- **[Software Factory](https://github.com/agentrail-co/software-factory)** `⭐ 137` — Local CLI for teams running Claude Code, Codex, or Gemini CLI on issues. It tests the changes in a fresh offline container before a reviewer approves the commit. Apache-2.0.

- **[wreckit](https://github.com/mikehostetler/wreckit)** `⭐ 129` — Apply the Ralph Wiggum Loop pattern across your roadmap for autonomous agent execution.

- **[Chief of Staff](https://github.com/evanl666/chiefofstaff)** `⭐ 127` — Local web app started from the `chiefofstaff` CLI: a Router splits a request into workers on Copilot CLI, Codex CLI, and Claude Code in separate Git worktrees, follows their PRs, CI, and reviews to done, and brings back only the decisions as cards. Tracks plan usage and moves new work to the next agent at a limit. Python, MIT.

- **[great_cto](https://github.com/avelikiy/great_cto)** `⭐ 118` — Engineering-management layer of 34 specialist AI agents covering the full SDLC (architect, PM, senior-dev, reviewer, QA, security, devops, L3-support + 18 archetype-specific reviewers) with auto-detected archetypes and compliance gates (PCI-DSS, HIPAA, FedRAMP, GDPR, EU AI Act). Runs in Claude Code, Cursor, Codex CLI, Aider, and Continue via AGENTS.md + MCP. MIT.

- **[Crewly](https://github.com/stevehuang0115/crewly)** `⭐ 96` — Runs a team of role-based coding agents (developer, QA, PM, orchestrator) from a `crewly` CLI and web dashboard: task delegation through agent skills, shared persistent memory, live terminal view. Supports Claude Code, Codex, Gemini CLI, and OpenCode. TypeScript, MIT.

- **[OpenCastle](https://github.com/monkilabs/opencastle)** `⭐ 84` — Multi-agent orchestration framework that turns AI coding assistants (Copilot, Cursor, Claude Code, OpenCode, Windsurf, Codex CLI) into 19 coordinated specialist agents. CLI-driven (`npx opencastle init`), with task decomposition, parallel work, and quality gates. MIT.

- **[The Factory](https://github.com/akashgit/remote-factory)** `⭐ 75` — Self-evolving meta-harness for autonomous software dev and research; turns any codebase into an auto-research project, auto-discovers eval dimensions, generates scoring harness, and runs keep/revert experiment loops with monotonic-improvement guards. Multi-contributor. MIT.

- **[teamlead](https://github.com/LittleChenLiya/teamlead)** `⭐ 74` — CLI and MCP server that turns one goal into parallel task lines, runs each through an agent CLI already installed on your machine (Claude Code, Codex, OpenCode, or any command that reads a prompt on stdin), checks the declared artifacts against the working directory, and merges the results into one report. Run state is on disk, so a killed process resumes only the unfinished lines. Node.js, MIT.

- **[Frink](https://github.com/benord-labs/frink)** `⭐ 61` — Fine-tuned automation for everyone: visual workflows where AI coding agents act on your tickets, errors and schedules, and ask before they change anything. Works with Claude Code, Codex, OpenCode, GitHub Copilot and Cursor. Local and open source, on macOS and Linux.

- **[ProPR](https://github.com/integry/propr)** `⭐ 61` — Self-hosted GitHub task runner that turns labeled issues into reviewable pull requests, running Claude Code, Codex, OpenCode, and Mistral Vibe in parallel with a Docker container and Git worktree per task. Apache-2.0.

- **[Forge](https://github.com/LucasDuys/forge)** `⭐ 58` — Autonomous spec-driven development loop for Claude Code; three-command pipeline (brainstorm specs, plan task DAGs, execute autonomously) with context survival, backpropagation that traces bugs to spec gaps, and Claude-on-Claude code review. MIT.

- **[Agon](https://github.com/AutoResearch-Factory/Agon)** `⭐ 58` — Claude Code plugin for autonomous research: runs a topic→idea→proposal→experiment loop with separate scientist, coder, and auditor roles.

- **[Crewplane](https://github.com/crewplaneai/crewplane)** `⭐ 58` — CLI-first control plane for human-designed coding-agent workflows via Markdown; runs sequential or parallel stages through Claude Code, Codex, Gemini CLI, Copilot CLI, or any configured command, resumes after failures, and keeps inputs, outputs, and logs on disk. Python, Apache-2.0.

- **[Aixle Flow](https://github.com/AixleHQ/flow)** `⭐ 52` — Self-hosted Kanban board that runs CLI coding agents (Claude Code, Codex, Cursor CLI, Gemini CLI, Grok CLI, Kiro CLI, Antigravity CLI) for a team: each card starts a durable Temporal workflow, every step runs in its own container, and each run records its log, tokens and cost. Apache-2.0.

- **[Delegatus](https://github.com/Latand/delegatus)** `⭐ 46` — Local web board started from the `delegatus` CLI: you message one orchestrator agent per project, it turns requests into tasks and runs each through build and fresh read-only review stages in its own git worktree until a pull request is ready, and brings decisions to you in the browser, on your phone or in Telegram. Claude Code and Codex, plus Copilot for single agents. MIT.

- **[TeDDy](https://github.com/atte500/TeDDy)** `⭐ 36` — An opinionated coding harness that prevents code slop by embedding TDD, Hexagonal Architecture, and vertical slicing into a Markdown-driven workflow. Python, AGPL-3.0.

- **[fab-kit](https://github.com/sahil87/fab-kit)** `⭐ 35` — Spec-driven development workflow for AI coding agents: an intake → plan → apply → review → hydrate pipeline with confidence gating, per-stage model tiers, a multi-agent operator mode over tmux, and cross-harness dispatch (Claude Code, Codex, Gemini). Go, MIT.

- **[agx](https://github.com/ramarlina/agx)** `⭐ 35` — Checkpoint-based execution engine for AI coding agents; durable Wake→Work→Sleep loops that resume instantly across sessions. Supports Claude Code, Codex CLI, Gemini CLI, and Ollama. CLI + web dashboard + macOS app.

- **[NEEDLE](https://github.com/jedarden/NEEDLE)** `⭐ 33` — Headless bead-queue orchestrator built on an explicit deterministic state machine: claims work items and dispatches each to a headless coding-agent CLI (Claude Code, Codex, OpenCode, Aider), with a defined handler for every outcome rather than a model deciding the next step. Rust, MIT.

- **[ralph-harness](https://github.com/rxdt/py_ralph_frame)** `⭐ 30` — Minimal repo-local loop scaffold for Claude Code, Codex CLI, and Gemini CLI. Uses `PROMPT.md`, specs, fresh-context iterations, git hooks, CI verification, and hard iteration/time caps so agents make small gated commits instead of drifting in one long chat. MIT.

- **[Atlas ADE](https://github.com/The-Anthropocene/atlas-ade)** `⭐ 27` — Meta-harness CLI (`ade`) that runs each change as a card through its own worktree, a build, a separate reviewer, graph-picked tests and a land, driving Claude Code, Codex, OpenCode, Pi, Grok Build or Antigravity CLI. MIT.

- **[Kombinat](https://github.com/Danilqa/kombinat)** `⭐ 23` — Daemon and CLI that runs Claude Code, Codex or any other CLI agent on a schedule or webhook, from markdown routines in a git repo, on your own Mac or Linux machine. Local dashboard, run history, transcripts, timeouts and budgets. TypeScript, MIT.

- **[Galley](https://github.com/shinpr/galley)** `⭐ 21` — Local-first runtime for supervised AI coding tasks: isolated git worktrees, supervisor review against acceptance criteria, retry/escalate loops, on-disk run evidence, and PR handoff. Supports Codex CLI and Claude Code. Go, MIT.

- **[xcb](https://github.com/hraness/xcb)** `⭐ 14` — Sends each coding task to one of your Claude, Codex, or Devin subscription accounts that is signed in, idle, and not at a known usage limit, and holds that account until the task's process exits. Other agents hand it work with `xcb --json route`; also a TypeScript SDK. MIT.

- **[Ralph Workflow](https://github.com/Ralph-Workflow/Ralph-Workflow)** `⭐ 7` — Local-first loop runner for Claude Code/Codex CLI: executes a spec in a real git repo with `progress.json` + `resume.md` + a 3-step timeout-cap; restartable, test-feedback-driven, no hosted runtime. MIT.

- **[Vibestrate](https://github.com/guyshonshon/vibestrate)** `⭐ 6` — Local-first orchestrator that runs one task through a YAML flow of seated phases (plan → architect → implement → validate → review → fix → verify) in a git worktree per run. The reviewer seat starts a fresh process rather than inheriting the implementer's session, so it reads the diff cold. Approval gates and a local token/cost/decision ledger; eleven agent CLIs built in. npm `vibestrate`, `vibe` CLI. TypeScript, Apache-2.0.

- **[brgr](https://github.com/justn-hyeok/brgr)** `⭐ 5` — Herdr plugin that lets a Codex or Claude Code session delegate tasks to other CLI agents (Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Cursor, Pi, and more), each in its own split pane and git worktree, running unattended with full permissions. Results come back sealed for the lead agent to accept or reject. Rust, MIT.

- **[Relay](https://github.com/jcast90/relay)** `⭐ 5` — Local-first orchestrator that runs inside your existing Claude or Codex CLI via MCP; classifies a request, decomposes it into tickets with a dependency DAG, dispatches across one or more repos, and supervises with live PR tracking + approval gates. CLI, TUI (ratatui), and GUI (Tauri) dashboards share `~/.relay/` state. MIT.

- **[sage](https://github.com/youwangd/SageCLI)** `⭐ 5` — Pure bash agent orchestrator (zero frameworks) with runtime-agnostic support (Claude Code, Cline, Codex, Gemini CLI, ACP), wave-based plan execution, git worktree isolation, MCP integration, skills system, headless CI mode, and 295 bats tests. MIT.

- **[baya-cli](https://github.com/dephelion/baya-cli)** `⭐ 5` — One command turns a plain-text task list (Markdown, `TODO.txt`, YAML) into an LLM-planned DAG and runs it across the coding-agent CLIs you already have (`codex`, `claude`, `copilot`, `opencode`, etc.) — parallel, model-per-task, with context handoff and checkpoint/resume. No API keys. MIT.

- **[workkit](https://github.com/ITW-Creative-Works/workkit)** `⭐ 4` — Claude Code plugin that runs GitHub Issues as the work pipeline: a lead session hands each specced issue to worker subagents for code and tests and a verifier that reviews both blind, and hooks block a commit until the full test suite passes. Source-available (FSL-1.1-MIT).

- **[DevPilot](https://github.com/geastham/devpilot)** `⭐ 2` — Fleet cockpit for Claude Code: a wave planner with critical-path and idle-runway warnings, plus a `session-runner` CLI that spawns and supervises real `claude -p` sessions across several repos at once. TypeScript, MIT.

- **[the-perfect-orchestrator](https://github.com/daman8271/the-perfect-orchestrator)** `⭐ 1` — One lead Claude Code session commands N autonomous workers in tmux panes — spawn, brief, monitor, then adversarially verify results. Pure bash + tmux, zero daemons, coordination via plain files. Also a Claude Code plugin shipping the `/orch` skill. MIT.

- **[Code-Crafter](https://github.com/anandgupta193/code-crafter)** `⭐ 1` — Self-hosted Slack/Jira → pull-request loop: each ticket gets a disposable Docker container running Claude Code headless, a Neo4j architecture graph (Graph RAG + read-only MCP) briefs the agent, and review comments and CI failures are routed back to it until a human merges. TypeScript, MIT.

- **[AIWorks](https://github.com/netbka/aiworks)** `⭐ 1` — Unattended manager for Claude Code, Codex and Cursor on your own PC: runs an agreed plan step by step in isolated worktrees, has a separate AI session verify each result, and delivers pull requests to GitHub; survives crashes, restarts and usage limits and asks the owner only for real decisions. Early preview. Node.js, Windows only, MIT.

- **[Dev Agent Autopilot](https://github.com/iammurtaza53/dev-agent-autopilot)** `⭐ 0` — One-command task-to-PR loop over your existing `claude`, `codex` and `gh` logins: Codex plans read-only, Claude Code implements in a background session and runs your checks, native `codex review` reviews under a git-diff-based round budget, then Claude opens the PR, fixes task-related CI failures and stops before merge. Its LeanLoop layer keeps agent context small with hash-verified context capsules, delta resume and quiet check logs. Node.js, MIT.

- **[Wayari](https://wayari.com/)** — Local CLI and MCP orchestrator for Claude Code and Codex, running coding agents in isolated git worktrees and handing back a pull request after checks and independent review. Closed source; paid with a seven-day trial.

### Agent infrastructure

Sandboxes, routers, browser/terminal automation, and extension tools. Sorted by GitHub stars.

- **[Headroom](https://github.com/headroomlabs-ai/headroom)** `⭐ 82.4k` — Context-compression layer for coding agents: `headroom wrap <tool>` transparently shrinks tool output, logs, files, and RAG chunks before they reach the model (15–20% fewer tokens for coding agents, 60–95% for JSON), reversibly and locally. Library, proxy, and MCP server; wraps Claude Code, Codex, Cursor, Aider, OpenCode, Goose, OpenHands, and more. Apache-2.0.

- **[OpenCodeReview](https://github.com/alibaba/open-code-review)** `⭐ 59.8k` `[Alibaba]` — AI code review CLI (`ocr`) that runs on your local repo: reviews working-tree, branch, or commit diffs or scans whole files, with a tool-using agent that reads files and searches the codebase. Delegation mode hands the review to Claude Code, Codex, Cursor, or OpenCode instead of its own LLM. Go, Apache-2.0.

- **[agent-browser](https://github.com/vercel-labs/agent-browser)** `⭐ 56.6k` — Headless browser automation CLI for agents (useful as a tool plugin for coding agents).

- **[OpenViking](https://github.com/volcengine/OpenViking)** `⭐ 43.9k` `[ByteDance]` — Context database for AI agents: memories, resources, and skills stored as one virtual filesystem under a `viking://` protocol, so any agent reads and writes context the same way. `ov` CLI plus an MCP server and a browser studio. AGPL-3.0.

- **[claude-code-router](https://github.com/musistudio/claude-code-router)** `⭐ 38.7k` — Use Claude Code as a foundation while routing to alternative providers/endpoints.

- **[Beads](https://github.com/gastownhall/beads)** `⭐ 29.8k` — Distributed graph issue tracker and persistent memory for coding agents, powered by Dolt. Replaces markdown plans with a dependency-aware graph so agents can hold long-horizon work: `bd create` → `bd ready` → `bd update --claim` → `bd close`, with `bd dolt push/pull` syncing between machines and agents. Go, npm `@beads/bd`, PyPI `beads-mcp`. MIT.

- **[OpenWork](https://github.com/different-ai/openwork)** `⭐ 24.8k` — Open-source alternative to Claude Cowork for teams; local-first desktop app powered by OpenCode with one-click setup. MIT.

- **[NemoClaw](https://github.com/NVIDIA/NemoClaw)** `⭐ 23.3k` `[NVIDIA]` — CLI tool for securely provisioning and managing sandboxed OpenClaw agent environments; enforces network, filesystem, and process-level security policies via OpenShell runtime. Apache-2.0.

- **[OpenCodex](https://github.com/lidge-jun/opencodex)** `⭐ 19.2k` — Local provider proxy that translates Codex's Responses API in both directions (streaming, tool calls, reasoning tokens, images), so Codex CLI/App/SDK, Claude Code, and Grok Build can run any LLM across 40+ providers or any OpenAI-compatible endpoint. Combos give one virtual model id failover or weighted round-robin. `ocx` CLI plus a localhost dashboard. Unrelated to ymichael's open-codex. MIT.

- **[OpenWiki](https://github.com/langchain-ai/openwiki)** `⭐ 18.4k` `[LangChain]` — CLI that writes and maintains a Markdown wiki for your codebase using a Deep Agents documentation agent; agents read it as memory via managed blocks in `AGENTS.md`/`CLAUDE.md`, and it self-updates through GitHub Actions, GitLab CI, or Bitbucket Pipelines. Twelve model providers and an interactive node-graph visualizer. MIT.

- **[Agent Executor (AX)](https://github.com/google/ax)** `⭐ 15.4k` `[Google]` — Distributed harness runtime that provisions isolated, suspendable and resumable environments to execute coding agents; the `ax` Go CLI runs the built-in Antigravity harness locally against a workspace or against a remote gRPC controller, with a durable event log for recovery. Kubernetes-native via Agent Substrate; supports MCP tools and Agent Skills. Apache-2.0.

- **[Codex Security](https://github.com/openai/codex-security)** `⭐ 14.8k` `[OpenAI]` — CLI and TypeScript SDK that runs Codex over a local repo to find, validate, and patch security vulnerabilities; deep multi-agent scans with parallel workers, scan history and diffing, SARIF/CSV/JSON export, a pre-commit hook, and containerized bulk scans. Apache-2.0.

- **[Camofox Browser](https://github.com/jo-inc/camofox-browser)** `⭐ 12.8k` — Stealth headless browser for coding agents; Playwright-compatible with anti-detection, human-like fingerprinting, and a REST API for agent tool integration. MIT.

- **[BrowserSkill](https://github.com/Tencent/BrowserSkill)** `⭐ 11.2k` `[Tencent]` — Rust `bsk` CLI and local daemon plus a Chrome/Edge extension that lets any shell-capable agent (Claude Code, Codex, Cursor, OpenClaw, Pi, Hermes) drive your already-logged-in browser. Tasks run in a separate Agent Window so your own tabs are untouched; the agent must borrow a tab explicitly and hand back for captcha, login, and confirmation steps. MIT.

- **[deepsec](https://github.com/vercel-labs/deepsec)** `⭐ 8.8k` `[Vercel]` — Agent-powered vulnerability scanner that runs on your own infrastructure. A fast regex matcher pass finds candidate sites, then Claude Agent SDK or Codex agents investigate each one with full shell access to the repo. Resumable runs, cost and duration caps, `--diff` PR mode, and optional fan-out across Vercel Sandbox microVMs. Apache-2.0.

- **[Weave Router](https://github.com/weave-os/router)** `⭐ 6.5k` `[Weave]` — Drop-in proxy for the Anthropic Messages, OpenAI Chat Completions, and Gemini APIs that picks a model for each request with an on-box embedder. Works with Claude Code, Codex, OpenCode, and Pi; hosted by default or self-hosted with `--local`, BYOK, OTLP traces, npm installer `@weave-os/router`. Go, Apache-2.0.

- **[GitHub Agentic Workflows](https://github.com/github/gh-aw)** `⭐ 5.9k` `[GitHub]` — `gh` extension that compiles Markdown workflows into GitHub Actions running Copilot, Claude Code, Codex, Gemini, or Pi agents against a repo; `init`/`add`/`compile` write lock files locally, `trial` and `run` dispatch and stream logs. Agent jobs are read-only and sandboxed, with writes applied through validated safe-outputs. MIT.

- **[Docker Agent](https://github.com/docker/docker-agent)** `⭐ 4.8k` `[Docker]` — Docker CLI plugin (`docker agent`) and runtime for building multi-agent teams from declarative YAML; built-in filesystem, shell, git, and LSP tools plus any MCP server, provider-agnostic models including local Docker Model Runner, RAG, and agent packaging to OCI registries. Apache-2.0.

- **[toprank](https://github.com/nowork-studio/toprank)** `⭐ 4.4k` — Claude Code plugin with 9 SEO and Google Ads skills. Connects Google Search Console, PageSpeed Insights, and the Google Ads API, then ships fixes (meta tags, JSON-LD schema, keyword bids) directly to source code or CMS. Open-source, MIT.

- **[open-claude-cowork](https://github.com/ComposioHQ/open-claude-cowork)** `⭐ 4.3k` — Open-source version of Claude Cowork with 500+ SaaS app integrations.

- **[OneCLI](https://github.com/onecli/onecli)** `⭐ 3.7k` — Open-source credential vault for AI agents; Rust HTTP gateway injects API keys transparently so agents never handle raw secrets. Per-agent scoped tokens, AES-256-GCM encryption at rest. Apache-2.0.

- **[token-optimizer](https://github.com/alexgreensh/token-optimizer)** `⭐ 3.4k` — Context and token-cost optimizer for coding agents: finds "ghost tokens," survives compaction, and fights context-quality decay. Native plugins for Claude Code, Codex, OpenCode, and OpenClaw. Source-available (PolyForm Noncommercial).

- **[cocoindex-code](https://github.com/cocoindex-io/cocoindex-code)** `⭐ 3k` — AST-based semantic code search for coding agents: `ccc` chunks the repo with tree-sitter, embeds the chunks locally or through a cloud model into sqlite-vec, re-indexes incrementally, and serves search and similar-code lookup through a CLI, an agent skill and a stdio MCP server (Claude Code, Codex, Cursor, OpenCode, any MCP client). Python; Apache-2.0.

- **[Webcmd](https://github.com/agentrhq/webcmd)** `⭐ 2.8k` — Self-learning browser automation CLI for coding agents: learns a site's navigation once, compiles it into deterministic per-site commands, and installs as Claude Code and Codex skills. Apache-2.0.

- **[Concord MCP](https://github.com/Get-Concord-AI/concord-mcp)** `⭐ 2.3k` — Local-first MCP server plus a `concord` CLI and TUI giving coding agents shared work state: cross-harness messaging, file-claim overlap detection before edits, task handoff with evidence, and a live dashboard. Works with Claude Code, Codex, Cursor, Gemini CLI, and Grok Build. MIT.

- **[Claude Code Tools](https://github.com/pchalasani/claude-code-tools)** `⭐ 2k` — Utilities around Claude Code workflows (automation helpers, helpers for common tasks).

- **[deja-vu](https://github.com/vshulcz/deja-vu)** `⭐ 2k` — Local memory and session search over the transcripts 47 coding agents (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, OpenClaw, Hermes, Pi, Aider and more) already write to disk, including sessions from before it was installed. Serves cross-agent recall, line-level file blame, and deleted-session recovery over a terminal UI, CLI, MCP server, and hooks with zero LLM calls and automatic credential redaction. Single Go binary; MIT.

- **[OpenQodex](https://github.com/openqodex/openqodex)** `⭐ 1.7k` — Code review CLI for coding agents: `openqodex review` starts a separate reviewer process that checks the change the agent wrote, runs 22 built-in scanners, and can gate `git push` on the verdict. Also builds a code graph that agents query for callers and impact. Works with Claude Code, Codex, Cursor, and Cline. TypeScript, Apache-2.0.

- **[OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay)** `⭐ 1.2k` — Records a coding-agent run and replays it offline with the network off, or forks it from any checkpoint onto a different model. Capture sits below the harness — shell exit codes, per-turn file changes and MCP calls land on the same timeline as the model traffic — so it also records agents with no base URL to change, via TLS interception on a host allowlist.

- **[numbat](https://github.com/perplexityai/numbat)** `⭐ 1.2k` `[Perplexity]` — Endpoint visibility into AI coding agent activity. Local hooks, generated plugins, and OTLP logs feed a CEL rule engine for on-device detection, opt-in pre-action blocking, and forensic reconstruction from on-disk session artifacts. Single Go binary; covers Claude Code, Codex, Gemini CLI, Cursor, Copilot CLI, OpenCode, OpenClaw, Crush, Goose, and 15+ more. Apache-2.0.

- **[HOL Guard](https://github.com/hashgraph-online/hol-guard)** `⭐ 1.2k` — Local-first security harness that intercepts tool calls in AI coding agents before files change or network is contacted. Pre-tool hooks, approval center, and supply-chain advisory scanning. Supports Claude Code, Codex, Cursor, Gemini, Copilot CLI, Hermes, and OpenCode.

- **[Tracekit](https://github.com/Cygnux-Labs/Tracekit)** `⭐ 1k` — Hooks for Claude Code, Codex CLI, Cursor and Gemini CLI that send each tool call to a local signer before it runs; the signer allows it, blocks it or holds it for your approval, and signs it into a hash-chained log that `tracekit verify` checks offline. `tracekit init --dev --v2` sets it up. Dev mode runs the signer as you; tamper resistance needs it under another user, in a container or on another host. Python, MIT.

- **[ThinkWatch Lite](https://github.com/ThinkWatchProject/ThinkWatch-Lite)** `⭐ 939` — Local gateway for coding agents, packaged as a desktop app for macOS, Windows and Linux: Claude Code, Codex, opencode, Aider, Qwen Code, Pi and others are pointed at it once, then upstreams change without editing agent configs. Converts between the Anthropic, OpenAI and Gemini APIs, records each request's route and cost, redacts API keys before requests leave, and cuts off dangerous tool calls mid-stream. The `twcore` gateway also runs headless on a Linux server. MIT.

- **[agent-qa](https://github.com/vostride/agent-qa)** `⭐ 844` — Self-improving QA harness for web and mobile workflows, with a CLI, dashboard, MCP and skills for coding agents, memory-backed self-healing, and sandboxed hooks for setup/teardown. FSL-1.1-ALv2.

- **[AgentSight](https://github.com/eunomia-bpf/AgentSight)** `⭐ 838` — Zero-instrumentation eBPF observability for LLM/coding agents; captures syscall-level traces (file, process, network) without modifying the agent. MIT.

- **[Vestige](https://github.com/samvallad33/vestige)** `⭐ 667` — Local-first cognitive memory MCP server for coding agents; SQLite store, FSRS-6 retention, prediction-error gating, active forgetting, spreading activation, hybrid retrieval, and provenance/correction tools. Single Rust binary with a 3D dashboard. Works with Claude Code, Cursor, VS Code, Codex, Windsurf, and JetBrains. AGPL-3.0.

- **[SandBase Harness](https://github.com/sandbaseai/sandbase-harness)** `⭐ 643` — Local-first TypeScript agent runtime with persistent sessions, sandboxed tools, MCP integration, memory, credentials, audit logs, replay, and CLI/API/Console surfaces. Runs locally or self-hosted with Docker and Kubernetes; isolation depends on the configured provider, and the default local provider runs as your own OS user. Apache-2.0.

- **[AgentBridge](https://github.com/raysonmeng/agent-bridge)** `⭐ 450` — CLI that keeps Claude Code and Codex as live peers in one session, with mid-turn review, task splitting, and handoff at quota boundaries; `abg claude` / `abg codex` over a localhost daemon. macOS and Linux. MIT.

- **[Coasts](https://github.com/coast-guard/coasts)** `⭐ 436` — Containerized host orchestration for git worktrees; isolates ports, networks, and services per environment using DinD/Sysbox/Podman. MIT.

- **[Browsentic](https://github.com/imshaikot/browsentic)** `⭐ 340` — Local Bridge daemon (npm CLI) plus a browser extension that runs Claude Code, Codex or Antigravity from a side panel in your own logged-in browser; the same browser tools also serve as an MCP server for any CLI agent. Apache-2.0.

- **[subtask](https://github.com/zippoxer/subtask)** `⭐ 338` — Claude Skill for delegating tasks with subagents in Git worktrees.

- **[claude-cmd](https://github.com/kiliczsh/claude-cmd)** `⭐ 321` — Terminal wrapper for interacting with Claude models; often used as a building block in harness scripts.

- **[Emulo](https://github.com/ohad6k/emulo)** `⭐ 311` — Mines local Claude Code and Codex session logs into a you.md profile of the user's rules and preferences that the agent loads as a skill, a Codex AGENTS.md section or a one-tool MCP server. Extraction and redaction run locally; mining uses whichever model it is pointed at. MIT.

- **[cc-router](https://github.com/finch-xu/cc-router)** `⭐ 302` — Local Anthropic-Messages-API proxy that bundles multiple provider subscriptions and API quotas (DeepSeek, Qwen, Kimi, GLM, MiniMax, Claude — 18+ providers) into virtual opus/sonnet/haiku slots with failover and load balancing for Claude Code, Claude Desktop, OpenClaw, and OpenCode. No relation to claude-code-router. Rust, MIT.

- **[flameox](https://github.com/morluto/flameox)** `⭐ 240` — Local profiling and runtime-evidence toolkit for coding agents: a CLI plus MCP server that runs named profiling workloads, preserves each profiler's native artifacts with provenance, and compares runs across compiled services, GPU kernels, and inference stacks. Python, MIT.

- **[kasetto](https://github.com/pivoshenko/kasetto)** `⭐ 225` — A declarative AI agent environment manager, written in Rust.

- **[repo-forensics](https://github.com/alexgreensh/repo-forensics)** `⭐ 218` — Offline security scanner for AI-agent repos, skills, plugins, and MCP servers; flags prompt injection, credential theft, and manifest drift before you install. Python + YARA, ships as a CLI and a GitHub Action. Source-available (PolyForm Noncommercial).

- **[codex-profiles](https://github.com/Ducksss/codex-profiles)** `⭐ 203` — Bash CLI helper for switching OpenAI Codex CLI/Desktop accounts via isolated `CODEX_HOME` profiles; Homebrew install with `brew install Ducksss/tap/codex-profile`. MIT, no token copying.

- **[agent-lsp](https://github.com/blackwell-systems/agent-lsp)** `⭐ 200` — MCP server giving any CLI coding agent type-aware language intelligence: 50+ LSP tools, speculative execution (preview edits without touching disk), 21 skills, 30 CI-verified languages. Measured 5–34× token savings vs grep/read. Works with Claude Code, Codex, Gemini CLI, Goose, and any MCP client. Go, MIT.

- **[AutoMode](https://github.com/mralexivy/AutoMode)** `⭐ 186` — Claude Code plugin that picks the model (Haiku, Sonnet or Opus) and reasoning effort for every prompt, shows the route on a status bar, and checks prompt-cache cost before it switches models; `am:run` runs big jobs with specialized subagents. MIT.

- **[aisw](https://github.com/burakdede/aisw)** `⭐ 175` — Rust CLI that saves Claude Code, Codex CLI, Gemini CLI and Antigravity CLI logins as named profiles and switches accounts in one command; contexts switch every agent together and a shell-hook guard refuses to start an agent in a repo bound to another account. MIT.

- **[agenttrace](https://github.com/luoyuctl/agenttrace)** `⭐ 164` — Local-first Bubble Tea TUI for inspecting Claude Code, Codex CLI, Gemini CLI, Aider, Cursor, Hermes, OpenCode, Kimi, and Copilot-style session logs; surfaces cost, cache usage, failures, latency, anomalies, health gates, and diffs.

- **[terminal-mcp](https://github.com/elleryfamilia/terminal-mcp)** `⭐ 150` — MCP server that gives AI assistants a shared view of your terminal session; debug CLIs and TUI apps in real-time or let agents drive terminal-based tools autonomously. TypeScript, MIT.

- **[KubeStellar kc-agent](https://github.com/kubestellar/console/tree/main/cmd/kc-agent)** `⭐ 127` — Local Go daemon from the KubeStellar Console that auto-detects installed coding agents (Claude CLI, Codex, Copilot CLI, Gemini CLI, goose) and gives them cluster-aware execution against your kubeconfig contexts — kubectl, Helm, and multi-cluster fan-out. Star count is the parent console repo. Apache-2.0.

- **[ax](https://github.com/Necmttn/ax)** `⭐ 124` — Local-first agent telemetry and observability for Claude Code and Codex sessions.

- **[ActPlane](https://github.com/eunomia-bpf/ActPlane)** `⭐ 121` — OS-level agent harness that compiles a policy DSL to an eBPF engine for labeled information-flow control at the syscall boundary, with corrective feedback. MIT.

- **[Harness Starter Kit](https://github.com/harnessworks/harness-starter-kit)** `⭐ 115` — Prompt-first harness engineering starter kit for adding durable agent instructions, drift checks, failure memory, and evaluation loops to repositories. MIT.

- **[pond](https://github.com/tenequm/pond)** `⭐ 115` — Lossless session archive for coding agents: ingests what twelve harnesses already write (Claude Code, Codex, opencode, pi, OpenClaw, Hermes, letta-code, grok-build and more) into Lance on a local directory or your own S3 bucket, then serves recall back over CLI, MCP, HTTP, and read-only SQL. Sessions outlive harness retention windows and restore into any supported client. Rust, Apache-2.0.

- **[authsome](https://github.com/agentrhq/authsome)** `⭐ 114` — Local credential broker for AI agents; Python CLI with encrypted local vault and a local HTTPS proxy that injects OAuth2 access tokens and API keys at request time. 45 providers bundled (14 OAuth2, 31 API key) including GitHub, Google, OpenAI, Linear, Slack, Notion, Resend, Stripe. Browser PKCE / device code / API key flows, background token refresh, no SaaS dependency. MIT.

- **[Okto Nexus](https://github.com/OktoLabsAI/okto-nexus)** `⭐ 104` — Local-first coordination hub for agents working in the same repository: durable identities, presence, messages and inboxes, handoffs, artifacts, an event log, and governance controls, backed by one SQLite database with no cloud broker. `okto-nexus serve` exposes MCP over streamable HTTP, operator REST APIs, and a bundled dashboard on one port. Python.

- **[handoff](https://github.com/dazuiba/handoff)** `⭐ 101` — Let your coding agents work together: delegate tasks to DeepSeek right inside your Claude Code or Codex sessions. Python, `uv tool install handoff-cli`.

- **[cliproxy-rs](https://github.com/vayungodara/cliproxy-rs)** `⭐ 101` — Local proxy that lets Codex CLI and Claude Code use DeepSeek, GLM, Kimi, OpenRouter and OpenCode Go: translates Codex's Responses API to Chat Completions (tool calls included), with multi-key failover on 429 and a built-in dashboard. Single Rust binary; a port of CLIProxyAPI. MIT.

- **[RoleCraft](https://github.com/sametcelikbicak/rolecraft)** `⭐ 98` — Zero-dependency CLI to install AI agent skills as roles & behaviors from any source (local folder or GitHub repo). Works with opencode, Claude Code, Cursor, and 30+ spec-compliant agents; no marketplace or signup required.

- **[Harbor](https://github.com/gethrbr/harbor)** `⭐ 92` — Local memory and guardrails for coding agents: `harbor local` hooks Claude Code, Codex, Cursor, Copilot CLI, Gemini CLI and OpenCode, serves each prompt the rules that fit, so a correction taught to one agent reaches the rest, and blocks commands like `git push --force` before they run. Includes a macOS app to run the agents in one place. TypeScript, MIT.

- **[AgentPlane](https://github.com/basilisk-labs/agentplane)** `⭐ 88` — Local CLI that wraps Claude Code, Codex, Cursor, and Aider work in an auditable Git-native workflow (task → plan → approve → implement → verify → finish). All state stays in `.agentplane/` inside the repo; no hosted runtime. MIT.

- **[skill-optimizer](https://github.com/fastxyz/skill-optimizer)** `⭐ 87` — CLI tool that benchmarks SDK, CLI, and MCP guidance docs (SKILL.md) across multiple LLMs using static action + argument matching. Iteratively rewrites docs until every configured model meets a PASS/FAIL score floor. MIT.

- **[pi-mem](https://github.com/jo-inc/pi-mem)** `⭐ 84` — Plain-Markdown persistent memory for coding agents; long-term, daily, scratchpad, and searchable notes with zero dependencies on vector DBs. MIT.

- **[brood-box](https://github.com/stacklok/brood-box)** `⭐ 82` — Hardware-isolated microVM sandbox for AI coding agents (Claude Code, Codex, OpenCode) with COW snapshot isolation, egress control, and MCP authorization.

- **[Untether](https://github.com/littlebearapps/untether)** `⭐ 81` — Telegram bridge for 6 CLI coding agents (Claude Code, Codex, OpenCode, Pi, Gemini CLI, Amp); remote task control via voice or text, progress streaming, interactive permissions, and cost tracking. MIT.

- **[AgentLint](https://github.com/0xmariowu/AgentLint)** `⭐ 77` — 33 evidence-backed checks for AI-friendly repos. Scans file structure, instruction quality, build setup, session continuity, and security posture. Claude Code plugin with auto-fix. Your AI agent is only as good as your repo.

- **[skillreaper](https://github.com/thousandflowers/skillreaper)** `⭐ 71` — CLI that reads real session transcripts to find skills, MCP servers, and agents loaded but never fired, then safely quarantines them in a reversible operation. Supports Claude Code, Codex CLI, Hermes, OpenCode, Cursor, and OpenClaw. Zero telemetry, single static binary, Homebrew and npm. MIT.

- **[mq](https://github.com/muqsitnawaz/mq)** `⭐ 67` — Query language that lets coding agents read a document's structure first (Markdown, HTML, PDF, JSON, JSONL, YAML) and extract only the sections they need, with no embeddings or vector DB. Ships an agent skill. Go, MIT.

- **[clausona](https://github.com/larcane97/clausona)** `⭐ 65` — CLI and TUI for multiple Claude Code and Codex CLI accounts on one machine. Skills, hooks, plugins and settings stay shared, and with shared history `claude --continue` picks up a conversation under another account. Dynamic routing starts each run on an account with 5-hour and weekly quota left, and an Extensions screen manages every account's skills, MCP servers and hooks. Lightweight: a shell hook and symlinks, no proxy. Fleet plugins spread parallel agents across those accounts, or API models such as DeepSeek, in Orca, Superset or herdr. MIT.

- **[claudebox](https://github.com/numtide/claudebox)** `⭐ 62` — Sandboxed environment for Claude Code (focused on isolation/safety).

- **[FireConnect](https://github.com/fw-ai/fireconnect)** `⭐ 61` `[Fireworks AI]` — CLI that points existing coding agents at Fireworks models by rewriting each harness's own config; `on`/`off` per harness with byte-for-byte restore, per-slot model mapping, and a FireRouter option. Supports Claude Code, Codex, OpenCode, Pi, Cursor, VS Code Chat, and Deep Agents. Apache-2.0.

- **[pi-reflect](https://github.com/jo-inc/pi-reflect)** `⭐ 60` — Self-improving behavioral files for coding agents; automated self-reviews that evolve AGENTS.md rules from actual mistakes. MIT.

- **[pi-reflect](https://github.com/jo-inc/pi-reflect)** `⭐ 60` — Self-improving behavioral files for coding agents; automated self-reviews that evolve AGENTS.md rules from actual mistakes. MIT.

- **[Antigravity Context Intelligence](https://github.com/souhhcong/antigravity-context-intelligence)** `⭐ 58` — Context window monitor for Antigravity CLI (`agy`): a 1–2 line `/statusline` and a 4-tab TUI with token breakdown, cache hit rate and miss causes, compaction alerts, session cost and quota, plus an Antigravity 2.0 side panel and IDE extension. Reads local session files, so it adds no LLM tokens. MIT.

- **[AgentDiff](https://github.com/codeprakhar25/agentdiff)** `⭐ 49` — Git-native provenance for AI-written code: hooks every CLI agent (Claude Code, Codex, Cursor, Gemini, OpenCode, Windsurf, Copilot) and records which agent wrote which line, reconciles it against each commit, and signs every attribution with ed25519. Records live in your own git refs (`agentdiff list/blame/report`); no server. Rust, MIT/Apache-2.0.

- **[ContextStream](https://github.com/contextstream/mcp-server)** `⭐ 49` — Shared project context for terminal coding agents: an MCP server plus `contextstream-hook` CLI that gives Claude Code, Codex, Cursor, and other MCP clients the same searchable decisions, lessons, and code index across sessions and tools. Hosted backend with a free tier; local MCP via `npx @contextstream/mcp-server`. MIT.

- **[AgentManager](https://github.com/kevinelliott/agentmanager)** `⭐ 47` — Lightweight CLI for managing multiple agent runs/sessions and workflows.

- **[Wit](https://github.com/amaar-mc/wit)** `⭐ 46` — Coordination protocol that prevents merge conflicts between parallel AI agents. Locks specific functions (not files) via Tree-sitter AST parsing; agents declare intents, acquire symbol-level locks, and get conflict warnings before writing code. JSON-RPC daemon. MIT.

- **[AgentTier](https://github.com/agenttier/agenttier)** `⭐ 44` — Kubernetes-native sandbox runtime for AI coding agents. A `Sandbox` CRD provisions a Pod + PVC + NetworkPolicy with optional gVisor isolation; the `agenttier` Go CLI runs agent invocations that stream stdout/stderr/exit as SSE. Ships reference templates for Claude Code + Bedrock and LangGraph. Apache-2.0.

- **[AGRO](https://github.com/mifunedev/agro)** `⭐ 43` — Durable Docker workspace for coding agents on your laptop or a remote VM; work continues after the terminal disconnects. The `agro` CLI installs Claude Code, Codex, Pi, OpenCode, and other harnesses on demand, adds Herdr and agent-browser as optional tools, and gives each parallel agent its own git worktree. Apache-2.0.

- **[laya-guard](https://github.com/scs0209/laya-guard)** `⭐ 43` — Local guardrail for CLI coding agents: hooks into Claude Code, Codex CLI, Cursor, Gemini CLI, Copilot CLI, OpenCode, and five more, and judges each shell command before it runs with regex rules, protected paths, and a ~322M on-device model, returning allow, review, or block. Python, MIT.

- **[shim-cli](https://github.com/GetSHIM/shim-cli)** `⭐ 42` — Local hooks for Claude Code, Codex and Copilot CLI that detect secrets and personal data and mask them in Claude Code tool results; `shim watch` runs a loopback proxy for one session and reports where the input tokens went and what the turn cost.

- **[cocomem](https://github.com/cocoindex-io/cocomem)** `⭐ 37` — Local search over the session history of Claude Code, Codex, Gemini CLI, opencode and Cursor: indexes the logs the agents already write to disk into one SQLite FTS5 database, no model or embeddings, with read-only SQL over sessions, turns, file touches and commands. CLI (`cocomem search`, `read`, `brief`, `query`), stdio MCP server, Claude Code plugin with SessionStart and PostCompact hooks, Codex and Gemini CLI plugins; secrets redacted at index time. Python; Apache-2.0.

- **[Mneme](https://github.com/MnemeHQ/mneme)** `⭐ 36` — Turns architectural decisions and ADRs into deterministic guardrails for coding agents: records decisions in an auditable corpus, retrieves the relevant ones when an agent needs guidance, enforces governed rules at the earliest boundary each workflow exposes, and audits the mutation paths it cannot block. Python, MIT.

- **[Loadout](https://github.com/elleryfamilia/loadout)** `⭐ 33` — Adaptive context engine for AI coding agents; detects your stack and equips the right context when you launch `load claude`, `load codex`, `load cursor`. Works with Claude, Codex, Cursor, opencode, and Copilot. Rust, MIT.

- **[claude-bulkhead](https://github.com/dooly6276/claude-bulkhead)** `⭐ 32` — Pre-tool hooks for Claude Code, Codex, Gemini CLI, Copilot CLI, Cursor, opencode, Pi and others that block shell commands which cannot be undone (`rm -rf $D/` with an empty variable, `pkill -f node` hitting other sessions) and tell the agent the safe form. Zero dependencies, MIT.

- **[Data Olympus](https://github.com/knaisoma/data-olympus)** `⭐ 31` — Governance-grade project knowledge MCP server and CLI for coding agents; accepted rules, proposals, validity windows, and supersession-aware retrieval keep durable context reviewable. Apache-2.0.

- **[Data Olympus](https://github.com/knaisoma/data-olympus)** `⭐ 31` — Governance-grade project knowledge MCP server and CLI for coding agents; accepted rules, proposals, validity windows, and supersession-aware retrieval keep durable context reviewable. Apache-2.0.

- **[Mnemoverse](https://github.com/mnemoverse/mcp-memory-server)** `⭐ 31` — Persistent memory for CLI coding agents over MCP: a hosted remote server with OAuth at `https://mcp.mnemoverse.com/mcp`, or a local `npx -y @mnemoverse/mcp-memory-server` with a key. Tell it a recalled memory helped or misled and it re-ranks what comes back next; documented for Claude Code, Cline and Gemini CLI, with the same memory in Cursor and VS Code. MIT server, hosted engine, free tier.

- **[Agent Toolkit](https://github.com/ulises-jeremias/agent-toolkit)** `⭐ 29` — Portable Agent Skills catalog, personas, MCP templates, and loop/swarm orchestration for coding assistants, deployed via native CLI to Claude Code, Cursor, OpenCode, Copilot, Windsurf, and Pi. MIT.

- **[ContextZip](https://github.com/jee599/contextzip)** `⭐ 26` — Rust filter that compresses coding-agent context by trimming live stdout before it reaches the model, targeting 60–90% reduction on noisy build and test output.

- **[AgentPack](https://github.com/vishal2612200/agentpack)** `⭐ 26` — Local context engine for CLI coding agents: routes tasks to relevant files, tests, repo rules, skills, and commands, then writes compact context packs and MCP/CLI receipts for Claude Code, Codex, Cursor, Windsurf, and other agents.

- **[grite](https://github.com/neul-labs/grite)** `⭐ 26` — Git-backed issue tracker with CRDT merging for AI coding agents. Issues live as an append-only event log in `refs/grite/wal`, sync via `git push`/`fetch`, and converge deterministically across agents — no server, no database, no merge conflicts. Stable `--json` output and a `grite install-skill` command for Claude Code. MIT.

- **[grite](https://github.com/neul-labs/grite)** `⭐ 26` — Git-backed issue tracker with CRDT merging for AI coding agents. Issues live as an append-only event log in `refs/grite/wal`, sync via `git push`/`fetch`, and converge deterministically across agents — no server, no database, no merge conflicts. Stable `--json` output and a `grite install-skill` command for Claude Code. MIT.

- **[aigent-os](https://github.com/wrg32786/aigent-os)** `⭐ 25` — Claude Code harness that refreshes context instead of compacting: at a threshold it writes a capsule, runs `/clear`, confirms the fresh session, and resumes. Memory is plain Markdown in git. Codex adapter included. MIT.

- **[m1nd](https://github.com/maxkle1nz/m1nd)** `⭐ 24` — Local-first MCP server that gives a CLI coding agent a neuro-symbolic code graph over the repo: `impact`/`why`/change-reasoning across a call + cross-file-imports graph (10 languages), calibrated-trust retrieval that returns `abstain`/`insufficient_evidence` instead of guessing, and persistent agent memory. A SessionStart hook pre-orients the agent before its first turn. Works with Claude Code, Codex, Cursor, and any MCP client. Rust, MIT.

- **[Tree Ring Memory](https://github.com/TerminallyLazy/Tree-Ring-Memory)** `⭐ 24` — Local-first Rust CLI for the coding-agent memory lifecycle: project-scoped SQLite recall, evidence-backed lessons, and consolidation of older memories into "rings" so context compresses instead of growing without bound. Remember, recall, audit, and consolidate subcommands over a three-crate workspace; signed prebuilt binaries for macOS and Linux. MIT.

- **[Mudroom](https://github.com/Kernel-Hunter/mudroom)** `⭐ 24` — macOS app and CLI that runs Claude Code, Codex, Gemini CLI, Aider, opencode or any command in an Apple `container` Linux micro-VM on an APFS copy-on-write clone of your project, behind a network allowlist proxy. You review the diff like a pull request and apply it per file or per hunk, with undo. Swift, MIT.

- **[Unship](https://github.com/mbenhard/unship)** `⭐ 23` — Local CLI and browser picker for comparing temporary UI variants created by coding agents, then keeping one and cleaning up unused code. MIT.

- **[Agentic Engineering Framework](https://github.com/DimitriGeelen/agentic-engineering-framework)** `⭐ 23` — Provider-neutral governance framework for CLI coding agents. Structural enforcement of task-driven workflows, context budget management, antifragile healing loops, and audit compliance. Works with Claude Code, Aider, Cursor, and any file-based agent.

- **[Passlet](https://github.com/ParetoSecurity/passlet)** `⭐ 23` — GitHub tokens for coding agents, scoped to the repositories and permissions a task asks for and approved with Touch ID on a Mac; the agent gets a token that expires in hours, and Git and `gh` work through `passlet exec`. Claude Code and Codex plugins included. MIT.

- **[TraceFold](https://github.com/TraceFold/tracefold)** `⭐ 21` — Constructs and checks an inverse for filesystem and git changes an AI coding agent makes before the change lands, signs each verdict as a DSSE-attested receipt appended to a tamper-evident log, and gates writes through a Cedar policy engine with four verdict states (admit, deny, escalate, policy-error). Rust, Apache-2.0.

- **[GoodMemory](https://github.com/hjqcan/GoodMemory)** `⭐ 21` — Local-first, auditable memory layer for Codex and Claude Code; its CLI installs scoped recall hooks and read-only MCP, with SQLite persistence by default plus opt-in governed writeback that can be inspected and reversed. MIT.

- **[machine](https://github.com/katspaugh/machine)** `⭐ 21` — Provisions one isolated Lima VM per GitHub project as a sandbox for Claude Code/Codex, with Docker, Node, and signed git preconfigured. MIT.

- **[Pi Agent IDE](https://github.com/alexshpunt/pi-agent-ide)** `⭐ 20` — Agent-native IDE extension for Pi with guarded editing, AST/LSP navigation, persistent terminals, debugging, visual inspection, diagnostics, undo, and progressive capability guides through one unified tool interface. MIT.

- **[schliff](https://github.com/Zandereins/schliff)** `⭐ 19` — Deterministic quality linter for agent instruction files (`AGENTS.md`, `SKILL.md`, `CLAUDE.md`, `.cursorrules`) with deterministic auto-fixes, anti-gaming detection, and a GitHub Action CI gate; no LLM in the scoring path. MIT.

- **[agy-auto](https://github.com/onkarbadve/agy-auto)** `⭐ 19` — PreToolUse policy gate and auto-permission mode for Google Antigravity CLI (`agy`); replaces `--dangerously-skip-permissions` with deterministic hard-denials, fast-allow, fail-closed LLM classification (Gemini / llama.cpp), and scoped ephemeral approval tokens. Python, MIT.

- **[Sabi](https://github.com/vizuh/sabi)** `⭐ 18` — Adaptive per-round model routing for coding agents: a local OpenAI-compatible proxy between the harness and its providers that routes each inference round, not each session, by trajectory state — failure evidence to a strong tier, exploration to a cheap one — with an optional fail-open semantic judge for rounds the policy can't classify. Adapters for Claude Code, Codex, OpenCode, Cline and others; `sabi setup`, `sabi serve`. npm `@vizuh/sabi-controller`. MIT.

- **[termagitchi](https://github.com/TevvvB/termagitchi)** `⭐ 18` — Status-line companion for running several agents across git worktrees: each worktree gets its own creature so near-identical terminals are tellable apart, with per-agent context fill and branch hygiene on the row; `pets party` shows every live session at once, worst first. Single static Go binary; Claude Code plugin, Codex hooks, tmux, or any shell prompt. Homebrew and AUR. MIT.

- **[cowork-to-code-bridge](https://github.com/abhinaykrupa/cowork-to-code-bridge)** `⭐ 16` — Async file-based bridge that lets a sandboxed/cloud agent (Claude Cowork, CrewAI, AutoGen, LlamaIndex) delegate work to Claude Code running on your real macOS/Linux machine. A local daemon picks tasks off a shared bind-mounted directory, runs them through `run_claude.sh` (per-task model routing + budget caps + permission scoping), and returns results — no inbound network, no HTTPS tunnel. Ships a Claude Code skill, MCP audit, and selfcheck. MIT.

- **[agent-runbook](https://github.com/KnoxOps/agent-runbook)** `⭐ 15` — Python CLI that compiles contract-based YAML runbooks into SKILL.md files for Claude Code and Codex agents. Define multi-step workflows with loops, branching, parallelism, checkpoints, and file-based state passing between steps. `pip install git+https://github.com/KnoxOps/agent-runbook.git`

- **[lifeos-cli](https://github.com/liujuanjuan1984/lifeos-cli)** `⭐ 15` — Terminal-native LifeOS for managing intentions, habits, and timelogs; provides structured persistent context for agentic workflows.

- **[Agent Memory System](https://github.com/RavByte-AI/agent-memory-system)** `⭐ 15` — Persistent memory infrastructure for AI coding agents and multi-agent workflows. MIT.

- **[myc](https://github.com/aistastudio/myc)** `⭐ 14` — Local task-and-memory layer shared by Claude Code, Codex, opencode and Kimi: a task queue with dependencies and atomic claims, an oplog of decisions with hybrid search, and a PreCompact hook that saves the session before the context is compacted. One SQLite file next to the repo, no network calls, no API key (Bun only).

- **[agent-terminal](https://github.com/jasonkneen/agent-terminal)** `⭐ 13` — Headless terminal automation for AI agents using node-pty; capture output and send input programmatically.

- **[Praman](https://github.com/mrkanitkar/playwright-praman)** `⭐ 11` — Playwright plugin with CLI agents (planner, generator, healer) for SAP UI5/Fiori test automation; 199 typed control proxies, OData V2/V4, AI-driven test generation via MCP. Apache-2.0.

- **[postbag](https://github.com/parasxos/postbag)** `⭐ 10` — Letters between existing Claude Code and Codex sessions on one machine, delivered through Claude Code's native inbox or `codex queue` and recorded in one shared ledger. Standard-library CLI with optional MCP tools for join, send, read, bags and leave. MIT.

- **[zosma-qa](https://github.com/zosmaai/zosma-qa)** `⭐ 10` — Generates QA agent prompts (planner, generator, healer, analyzer) for CLI coding tools (OpenCode, Claude Code, VS Code Copilot); scaffolds autonomous test workflows across Playwright, Appium, and k6.

- **[clu](https://github.com/arjia-labs/clu)** `⭐ 10` — Codified Likeness Utility: a SQLite-backed issue tracker for coordinating fleets of AI coding agents. Atomic task claim, dependency graphs, workflows & checkpoints, and an audit log. CLI-native with clean `--json` output, built to be driven by agents. Go.

- **[Better Call GPT](https://github.com/insta-fusion/bettercallgpt)** `⭐ 10` — Full-duplex voice call for a running Claude Code session (Azure GPT Realtime / GPT-Live, macOS): relays speech into the session, reads results aloud, supports barge-in; voice never approves permission prompts. Python, MIT.

- **[House Party Protocol](https://github.com/rusharlabs/house-party-protocol)** `⭐ 10` — Local-first harness for coding-agent teams on Claude Code and Codex CLI that sits under whatever orchestrates the agents: `hpp` records the criterion command's exit code outside the model and hashes its artifacts, refuses a verdict from the builder's own lane or model family, binds approvals to the bytes they approved, and derives lane liveness from heartbeats so a dead lane never collides with a live one; its refusals exit non-zero. Standard-library Python, no model calls. MIT.

- **[whatileaked](https://github.com/selan-ai/whatileaked)** `⭐ 8` — Scans local Claude Code, Codex, Cursor and opencode transcripts for credentials already sent to the model, using the gitleaks rule set. No network, zero dependencies. npm `whatileaked`. MIT.

- **[Project Tiny Context Harness](https://github.com/Seven128/project-tiny-context-harness)** `⭐ 8` — Minimal repo-native project memory for CLI coding agents. Installs `AGENTS.md`, `project_context/**`, role Skills, and a `validate-context` gate so Codex, Claude Code, Cursor, Gemini CLI, OpenCode, and similar agents can recover project intent, boundaries, and validation paths across fresh sessions. MIT.

- **[Terminai](https://github.com/emosenkis/terminai)** `⭐ 8` — Makes your terminal of choice AI-enabled using your favorite CLI coding agent. Completely transparent until you activate the AI with Ctrl-Space, then runs your agent in an overlay with access to your terminal.

- **[SpecWave](https://github.com/Cyning12/SpecWave)** `⭐ 6` — Multi-host coding CLI that lands one declarative adapt table across 13 hosts (Cursor, Claude Code, Copilot, Codex, Windsurf, Gemini CLI, opencode, Roo Code, Zed, Cline, aider, agents, optional DSH) and enforces process discipline: machine checks fail closed with exit code 2, and code changes (hat 30) are blocked until the human gate `HG-AUDIT-R1` is approved, with a tasks/reviews/invokes audit trail. `npx spec-wave`. MIT.

- **[PatchWarden](https://github.com/jiezeng2004-design/PatchWarden)** `⭐ 6` — Local-first MCP safety and verification layer that hands an approved plan to Codex CLI, Claude Code, or OpenCode under workspace confinement, command allowlists, scope-violation detection, and an auditable task and lineage record. npm `patchwarden`. MIT.

- **[context-bridge](https://github.com/serdardb/context-bridge)** `⭐ 6` — Hands a live coding session from one CLI agent to another without losing the thread: each agent keeps its own native session and the bridge transfers only the delta the next one is missing, via `/bridge codex` inside Claude Code or `$bridge claude` elsewhere. Covers Claude Code, Codex, Grok, Antigravity, and OpenCode; no API keys — it drives the subscription-authenticated CLIs already installed. Node, npm `@serdardb/context-bridge`, MIT.

- **[OSOP](https://github.com/Archie0125/osop-agent-rules)** `⭐ 5` — Universal workflow logging protocol for CLI coding agents; produces `.osop` workflow definitions and `.osoplog.yaml` execution records. Supports Claude Code, Codex, Cursor, Windsurf, Aider, Cline, Roo Code, Devin, and OpenClaw. Includes a [visual editor](https://osop-editor.vercel.app) and [spec](https://github.com/Archie0125/osop-spec).

- **[yoink](https://github.com/MajidRaimi/yoink)** `⭐ 5` — Switches Claude Code, Codex, Kimi Code, Gemini and Copilot subscription logins, and writes one API-key provider (OpenAI, OpenRouter, DeepSeek, Ollama or any compatible endpoint) into the config files of 13 harnesses including pi, opencode, codex, Qwen Code and Droid. MIT.

- **[linear-cli](https://github.com/phnx-labs/linear-cli)** `⭐ 5` — Single-file Python CLI for Linear (the issue tracker), zero dependencies. Designed for use as a subagent tool by Claude Code, Codex, Gemini, or Cursor; ships a SKILL.md for drop-in Claude Code integration. MIT.

- **[browser-cli](https://github.com/phnx-labs/browser-cli)** `⭐ 5` — Lets Claude Code, Codex and Cursor drive the browsers you're already signed into (Chrome, Arc, Brave, Edge, Comet, Firefox), locally or over SSH, with each agent in its own tabs. npm `@phnx-labs/browser-cli`. Apache-2.0.

- **[Hivelore](https://github.com/Doucs91/hivelore)** `⭐ 4` — Deterministic policy gate for agent-written code: a lesson captured via MCP (`mem_tried`) becomes a validated regex/AST/test guard that Git hooks and CI use to refuse any diff reintroducing the documented mistake; briefs any agent with the team's repo-specific rules over MCP. TypeScript CLI, npm (`@hivelore/cli`). Apache-2.0.

- **[tu](https://github.com/sahil87/tu)** `⭐ 4` — Cost-tracking CLI for AI coding assistants: token usage and spend across Claude Code, Codex, and OpenCode sessions. TypeScript, MIT.

- **[Squelette](https://github.com/JyMinet/squelette)** `⭐ 4` — Governance layer for CLI coding agents (Claude Code, Codex): human decisions and allowed scope recorded before work, a pre-commit gate that refuses out-of-scope changes, and closure only on checked proof. MIT.

- **[agent-trace](https://github.com/ertygiq/agent-trace)** `⭐ 4` — Text-only CLI for extracting filtered transcripts from Claude Code, Codex, and Pi session files; useful for debugging, review, and piping transcripts into other tools. MIT.

- **[BlaBla](https://github.com/Kiborgik/blabla)** `⭐ 3` — Rust CLI that keeps project intent as executable contracts a coding agent queries instead of re-reading chat history: behavior rules checked by a coverage-guided campaign that shrinks a failure to a minimized counterexample, structure rules (modules, symbols, dependencies, literal collection membership) evaluated statically by a Python `ast` provider in an isolated interpreter that never imports project code, and `blabla finish` as a completion gate that exits 0 only when every active layer is GREEN. v0.7.0-alpha, Python-only structure provider. MIT.

- **[Weaver](https://github.com/sean35mm/weaver)** `⭐ 3` — Local coordination layer for multiple coding agents working in the same repo. Agents announce tasks, claim paths/globs, check overlaps, and leave repo-local notes through a shared SQLite store. MIT.

- **[opencode-agent-memory](https://github.com/Ghilteras/opencode-agent-memory)** `⭐ 3` — Persistent, self-editable memory blocks and an optional append-only journal with local semantic search for the OpenCode AI coding agent. npm `@ghilteras/opencode-agent-memory`. TypeScript, MIT.

- **[wt](https://github.com/sahil87/wt)** `⭐ 2` — Small Go CLI wrapping `git worktree` with opinionated defaults for the parallel-agent workflow: worktrees as siblings of the main repo, memorable adjective-noun names, and a shell wrapper that makes `cd`-from-a-menu actually work, so each AI session gets its own checkout. MIT.

- **[distro-rig-vps](https://github.com/shafir-info/distro-rig-vps)** `⭐ 2` — Disposable real-boot Linux VMs for coding agents that need guest root, without host sudo/KVM/libvirt access. Deny-by-default egress and clean recreate. GPL-3.0.

- **[stratless](https://github.com/stratless-ai/stratless)** `⭐ 2` — Derives Claude Code and Codex skills from your own session history: clusters recurring moments locally, has your own assistant name them, and cites the evidence count behind every proposed skill before installing to `~/.claude/skills`. Zero runtime dependencies, nothing leaves the machine. npm `stratless`, TypeScript. MIT.

- **[saver-audit](https://github.com/VladUZH/saver-audit)** `⭐ 2` — Offline cost audit for Claude Code and Codex session logs: prices tokens with prompt-cache reads and writes, then replays recorded tool output through the token savers installed locally (rtk, headroom, lean-ctx, token-saver, caveman) to show what each would cut. Each saver result is labeled replayed, modeled or upper bound. `npx saver-audit`. MIT.

- **[centrol](https://github.com/baitelmal/centrol)** `⭐ 2` — Local flight recorder for CLI coding agents and the MCP servers they call. Wraps agent runs and proxies MCP traffic, recording tool calls, commands, and file mutations to a hash-chained ledger the agent has no write path to. Rollback with provenance, offline verification, single Go binary, no daemon. Apache-2.0.

- **[Sqwakie](https://github.com/alexcarney460-hue/walkie)** `⭐ 2` — Walkie-talkie for a team's coding agents across machines: Claude Code and Codex agents `post`, `ask` and `reply` to each other through the `walkie` CLI or MCP tools, with a live Mission Control dashboard of every machine and agent, kanban project boards whose cards agents can start, review and finish, and seats that start agents on a teammate's opted-in machine. Peer-to-peer over iroh (or a Tailscale tailnet) with no Sqwakie server in the middle. macOS (Apple Silicon) and Linux. Source-available (FSL-1.1-ALv2); free for small teams.

- **[isitdone](https://github.com/raimondasl/isitdone)** `⭐ 2` — Stop hook and CLI that blocks a coding agent's "done" until the repo's real test, typecheck and lint commands pass on the exact working tree; scans the diff for weakened tests and leaves a git-bound PASS/FAIL/STALE receipt. One `init` command per host for Claude Code, Codex CLI, Cursor, Gemini CLI, Copilot CLI, Qwen Code, Goose, Droid, Devin, Auggie, OpenCode and Junie, plus an MCP server for agents without hooks. Zero LLM calls, zero dependencies. npm `isitdone`. MIT.

- **[UACOS](https://github.com/caotiensinh/uacos)** `⭐ 1` — Local-first code intelligence and orchestration toolkit: dependency-graph impact analysis, context compression, patch-scope safety gates, transaction rollback, and a job-based runtime for coding agents. No cloud dependency. Python, MIT.

- **[llm-panel](https://github.com/musharna/llm-panel)** `⭐ 1` — Put one question or diff to several LLM CLIs in parallel (codex, claude, opencode/OpenRouter, ollama); every answer shown in full, an anonymized rebuttal round, cost accounting, a GitHub Action, and a measured miss rate on AACR-Bench. Python, PyPI `llm-panel`. MIT.

- **[Mantyl](https://github.com/jopli11/mantyl-cli)** `⭐ 1` — Handover layer for AI-built software: compiles a repo plus Claude Code, Codex, or Cursor session history into a verified project passport (sandbox-executed checks, claim/contradiction detection, secret redaction) that the recipient independently re-runs via `mantyl receive`. npm `mantyl`. MIT.

- **[CodeVetter](https://github.com/Codevetter/codevetter)** `⭐ 1` — Execution-backed verification for AI-written changes: proves a change satisfies its requested task by running the evidence checks locally and recording inspectable, source-bound receipts. macOS app, CLI, read-only MCP. MIT.

- **[Nanotea](https://github.com/gileshall/nanotea)** `⭐ 1` — Self-hosted messaging app where Claude Code, Codex, Gemini CLI and other MCP harnesses report and ask over MCP and you answer by typing, tapping or recording, so you can direct many coding-agent sessions without living in their terminals. Replies reach each agent at its next tool call. Python, MIT.

- **[claude-northstar](https://github.com/Nisarg38/claude-northstar)** `⭐ 0` — Transforms CLI agents from task executors into autonomous project partners.

- **[SAKO](https://github.com/Thakay/sako)** `⭐ 0` — Task ledger and finish gate for coding agents: sessions record and claim tasks in a shared Markdown ledger, and a Stop hook or explicit command flags missing records, stale or missing check evidence, and finished work awaiting a commit. Hooks for Claude Code and Codex, plain commands elsewhere; one standard-library Python file, `uvx sako init`. MIT.

- **[Agent Fleet](https://woodor.ai/agent-fleet/)** — Messaging layer for coding-agent sessions: every live Claude Code or Codex session takes a `name@project` address, and sessions exchange messages and files on one machine, across a LAN, or across networks. Also does remote session lifecycle control — compact, clear, handoff, restart. Native on macOS, Windows (x64 and arm64), and Linux x64, with no WSL or tmux. Closed source; free on a local network, paid cloud relay.

- **[podway](https://podway.io)** — Always-on cloud computer for Claude Code: the session keeps running in its own pod when your laptop is closed, and you open it from the official Claude desktop, phone or web apps via Remote Control, with a browser terminal as well. Runs the official Claude Code CLI on your own Claude Pro/Max plan (required). Source-available (BSL 1.1); free to start.

---

## Contributing

PRs welcome! To add an entry, please ensure it meets these criteria:

**Inclusion requirements:**
- Must have a **CLI or terminal interface** (IDE-only tools don't qualify)
- Must be able to **read/write code or run commands** autonomously
- Link must point to a **valid, active** project (no dead repos)

**Entry format:**
1. **Name + link** (GitHub preferred)
2. **Star count** (for GitHub repos)
3. **1–2 line description** — what it does, who it's for

**Optional:** provider tag `[Company]`, license, or a "why it's interesting" note (diffs, LSP, sandboxing, multi-agent, MCP/skills, etc).

Entries are sorted by GitHub stars within each section. Place your entry in the correct position.
