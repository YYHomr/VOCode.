<p align="center">
  <img src="https://i.ibb.co/rnL8TG0/rounded-corners.png" )" alt="VOCode Logo" width="120" />
</p>

<h1 align="center">VOCode</h1>

<p align="center">
  <strong>AI-powered vibe coding tool</strong><br/>
  Build software by describing what you want — the AI handles the rest.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="Version" />
  <img src="https://img.shields.io/badge/electron-30-47848f" alt="Electron" />
  <img src="https://img.shields.io/badge/license-ISC-green" alt="License" />
  <img src="https://img.shields.io/badge/platform-Win%20%7C%20Mac%20%7C%20Linux-lightgrey" alt="Platform" />
</p>

---

## What is VOCode?

**VOCode** is an AI-powered **vibe coding** desktop application built with [Electron](https://www.electronjs.org/). It combines a full-featured code editor with a conversational AI assistant to let you build software by simply describing what you want — in the spirit of "vibe coding" where the AI handles the heavy lifting and you guide it with natural language.

Developed by **Antigravity**, VOCode is more than a chatbot bolted onto a text editor. It provides an integrated environment where the AI is deeply woven into the editing, file management, version control, and execution workflow.

---

## Core Features

### 1. AI-Powered Chat Interface

- Converse with AI models directly within the app to write, refactor, explain, or debug code.
- Supports multiple AI providers and models:
  - **Gemini** (Google Generative Language API)
  - **Qwen** (via Qwen API / Groq)
  - **OpenRouter** (multi-model router)
  - **VOCode Chat** (first-party models)
- Model selector lets you switch between available models on the fly.
- System instructions can be customized in **Settings**.
- Code mode toggle for optimized code generation vs. general chat.

### 2. Built-in Code Editor

- Powered by **Monaco Editor** (the engine behind VS Code).
- Full syntax highlighting, multi-cursor editing, find & replace, and more.
- Tab-based editing for working on multiple files simultaneously.

### 3. IDE Mode (Agent Panel)

- Switch between **Chat mode** and **IDE mode** with one click.
- IDE mode provides:
  - **File Explorer** sidebar — browse, create, rename, delete files and folders.
  - **Agent Panel** — ask the AI agent questions about your codebase, get explanations, and request changes.
  - **Split view** — editor on the left, agent panel on the right.
- The agent has context of your workspace files and can make targeted edits.

### 4. Workspace Management

- Open any local folder as a workspace.
- File tree with directory-first, alphabetical sorting.
- <kbd>Ctrl</kbd>+<kbd>K</kbd> quick file search (fuzzy file picker).
- Global **"Search in Files"** to find text across the entire workspace.
- Recently opened files and chat history.

### 5. GitHub Integration

- Connect via **Personal Access Token**.
- Browse your repositories, view branches, and navigate file trees.
- Open any GitHub file directly in the editor.
- Clone repos locally, commit, push, and pull — all from within the app.
- View repository status and working tree changes.

### 6. Terminal

- Built-in terminal with live streaming output.
- Execute shell commands (`cmd.exe` on Windows, `/bin/sh` on Linux/macOS).
- Kill running processes from the UI.

### 7. Authentication & Cloud

- **Email + password** login with verification codes.
- **QR code login** — scan with your phone for instant authentication.
- **Browser-based login** via deep links (`vocode://` protocol).
- **VOCloud** — browse and upload files from cloud storage.
- User profile and session management.

### 8. Setup Wizard

- First-launch wizard guides you through API key configuration and workspace selection.
- Supports both **Gemini API keys** and **VOCode account-based** authentication.

### 9. Cross-Platform

- Built with Electron, runs on **Windows**, **macOS**, and **Linux**.
- Packaged as an installable app (NSIS installer) or portable executable.
- Custom frameless window with custom title bar and window controls.

### 10. CLI Mode

A CLI interface (`vocode` command) for headless or terminal-based usage.

---

## Architecture

| Layer | Technology |
| :---- | :--------- |
| **Frontend** | HTML, CSS, Vanilla JS |
| **Code Editor** | Monaco Editor (via CDN) |
| **Desktop Shell** | Electron 30 |
| **Markdown Rendering** | marked.js |
| **AI Backend** | Gemini API, Qwen API, OpenRouter, VOCode API |
| **Version Control** | simple-git (Node.js) |
| **Protocol** | `vocode://` deep link protocol |
| **Auth Backend** | VOCode Auth API (ngrok-forwarded) |

<details>
<summary><strong>Main Process Responsibilities</strong> (click to expand)</summary>

The main process (`main.js`) handles:

- File system operations (read, write, delete, move, recursive search)
- Terminal spawning and management
- AI API calls (bypassing browser CORS)
- GitHub API integration
- Authentication flows
- Settings persistence
- Custom protocol (`vocode://`) handling

The renderer process handles all UI — chat, editor, file tree, settings modals, and agent panel.

</details>

---

## How It Works

| Step | Action |
| :--- | :----- |
| **1. Launch** | VOCode starts with a setup wizard (first time) or directly into the main interface. |
| **2. Authenticate** | Sign in via email/code, browser, or QR scan. |
| **3. Open a workspace** | Choose any folder on your machine. |
| **4. Chat** | Type what you want to build or change. The AI responds with code, explanations, or both. |
| **5. Edit** | Use the Monaco editor to tweak generated code, or ask the agent panel for targeted changes. |
| **6. Run** | Use the built-in terminal to execute your code. |
| **7. Version control** | Connect GitHub to clone, commit, and push changes. |

---

## Why "Vibe Coding"?

The term **vibe coding** refers to a development style where you focus on intent and direction while the AI handles the mechanics. VOCode is purpose-built for this workflow — you describe what you want, the AI generates it, and you iterate through conversation rather than manual keystrokes.

---

## Getting Started

1. **Download** and install VOCode.
2. Provide a **Gemini API key** (or sign in with a VOCode account).
3. Select a **workspace folder**.
4. Start typing prompts in the chat input.

> [!TIP]
> Use <kbd>Ctrl</kbd>+<kbd>K</kbd> to quickly search and open files in your workspace.

---

## Project Structure

```
VOCode/
├── main.js                 # Electron main process
├── preload.js              # Context bridge for IPC
├── index.html              # App shell / UI
├── style.css               # Global styles
├── app.js                  # App initialization
├── ide.js                  # IDE mode logic
├── vocode.js               # Core chat logic
├── gemini.js               # Gemini API integration
├── qwen.js                 # Qwen API integration
├── openrouter.js           # OpenRouter API integration
├── auth.js                 # Authentication flows
├── github.js               # GitHub integration
├── cli.js                  # CLI entry point
├── file-manager.js         # File operations
├── workspace-manager.js    # Workspace state
├── coding-tools.js         # Code generation helpers
├── diff-utils.js           # Diff display utilities
├── cloudagent.js           # Cloud agent polling
├── assets/                 # Icons, images
└── package.json
```

---

## Technologies at a Glance

| Category | Tool |
| :------- | :--- |
| **Desktop Shell** | Electron 30 |
| **Code Editor** | Monaco Editor |
| **AI Models** | Gemini, Qwen, OpenRouter |
| **Git** | simple-git |
| **Markdown** | marked.js |
| **Auth & Cloud** | VOCode Auth API |
| **Repository Mgmt** | GitHub REST API |

---

## License

ISC License. See [package.json](package.json) for details.

---

<p align="center">
  Built by <strong>Antigravity</strong> — Powered by <a href="https://github.com/anomalyco/opencode">VOAI</a>
</p>
