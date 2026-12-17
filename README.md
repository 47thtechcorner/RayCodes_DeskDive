<div align="center">
  <a href="https://youtu.be/ePyMdzQKNdU">
    <img src="https://img.youtube.com/vi/ePyMdzQKNdU/0.jpg" alt="DeskDive Github: 16MB Tool Beats OpenAI Skydive?! Run a Full Desktop AI Agent in 5.74ms">
  </a>
  <h3>📺 <a href="https://youtu.be/ePyMdzQKNdU">Watch the full tutorial on YouTube</a></h3>
</div>

# DeskDive — 16MB Desktop AI Agent for Google Antigravity

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-orange.svg)](https://github.com/lymvista/DeskDive)
[![Binary Size](https://img.shields.io/badge/Rust%20Binary-16.3%20MB-blue.svg)](https://github.com/lymvista/DeskDive/releases)
[![Platforms](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20macOS-green.svg)](https://github.com/lymvista/DeskDive)
[![MCP Ready](https://img.shields.io/badge/MCP-stdio%20Server-purple.svg)](https://github.com/lymvista/DeskDive)

> **A 16.3 MB native Rust desktop AI agent that connects directly to Google Antigravity over MCP—giving your coding agent real screen sight, millisecond window checks, and a human-only Confirm lock with zero Electron bloat.**

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| --- | --- | --- | --- |
| Notepad & Calculator OS Check | Switches apps and checks window titles fast | Built-in Notepad and Calculator apps | Speed report comparing focus checks |
| Messy Expense Sheet Auto-Filler | Reads messy rows and fills web forms | Messy team expense sheet and form | Clean audit page matching every row |
| Safe Folder Cleanup Audit | Sorts files and pauses before deleting | Cluttered folder with draft text files | Before and after safety chart |

---

## Installation & Setup (Google Antigravity MCP)

Because **Google Antigravity** acts as the brain over MCP, **you do not need to install Ollama or heavy local models** to run these workflows.

### Step 1: Installation Prompt (Inside Antigravity)

Paste this prompt into **Google Antigravity** so it knows the exact official DeskDive GitHub repository and Windows installer:

```text
Install DeskDive from the official GitHub repo (https://github.com/lymvista/DeskDive) using the Windows installer (https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.ps1). Run deskdive doctor --json, get the MCP config with deskdive mcp --print-config, and add DeskDive to my Antigravity MCP config without changing other servers.
```

### Step 2: Phase 1 — Initial App Check & Input Scans

Once installed and MCP is refreshed, run Phase 1 to test Notepad/Calculator and open the sample inputs:

```text
Using DeskDive, open Notepad, type "DeskDive OS Check", switch to Calculator, compute 9 times 9, and check that both windows opened cleanly. Then open the inputs folder and read through the expense sheet and cluttered sample files so we are ready for Phase 2.
```

### Step 3: Phase 2 — Build All Outputs

Now run Phase 2 to fill the expense form, test the Confirm lock, and generate the final outputs:

```text
Using DeskDive, clean up the messy expense rows we just read and enter each one into the local expense form, then save an audit report. Next, sort the cluttered folder into keep and archive, trigger DeskDive's Confirm lock on the draft delete file without deleting it, save a before-and-after chart, and update the generation benchmark report with the run timings.
```

### Optional: Standalone Offline Mode (Ollama)

Ollama is **not required** when using Antigravity MCP. Only install it if you want to run DeskDive standalone without Antigravity:

```powershell
ollama pull qwen3-vl:2b-instruct
deskdive run --config deskdive.example.toml
```

---

## Practical Use Cases

- 🛡️ **Safe File & System Maintenance:** Preview cleanup steps and lock any risky delete behind a physical human `Confirm` click.
- 🧾 **Hands-Free Form & Data Entry:** Read messy spreadsheets or receipts and type clean entries into local desktop or web forms.
- ⚡ **Instant App Switching & QA:** Verify window focus in microseconds and test desktop UI flows without slow screenshot loops.
- 🎯 **Live Visual Guidance:** Highlight buttons and errors on screen with click-through overlays that stay invisible to AI capture frames.
- 🛑 **Instant Human Takeover:** Nudge your physical mouse or double-tap `Escape` to halt automation in `10.74 ms`.

---

## Future Feature Roadmap

- 🪟 **Expanded Windows UWP Verification:** Smoother window-title settling for modern Windows 11 apps like Calculator and Settings.
- 🖱️ **Background Cursor Isolation:** Optional virtual cursor mode on Windows so your physical mouse stays free during long form runs.
- 🎙️ **Built-In Offline Voice Shortcut:** One-command local Whisper toggle paired directly with Antigravity MCP tasks.
- 📊 **Live Latency Overlay Widget:** Real-time millisecond step counter inside the capture-excluded status pill.

---

<sub>Keywords: deskdive github, deskdive mcp, deskdive windows, deskdive ai, openai skydive alternative, chatgpt skydive alternative, skydive windows alternative, open source skydive, windows desktop automation, computer use agent, freefall github</sub>

