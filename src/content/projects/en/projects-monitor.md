---
title: Every Claude Code session at a glance, across all your VS Code windows
kicker: Projects Monitor · Open source · Developer tools
summary: A VS Code extension that shows what each Claude Code session is doing in every window, alerts you when one needs you and takes you there in one click. It also keeps track of the hours worked on each project. Published on the VS Code Marketplace and Open VSX.
order: 8
size: small
status: Published · Open source
role: Design and development (personal project)
period: Nov 2026 — now
stack: [TypeScript, VS Code Extension API, Claude Code hooks, PowerShell, Node.js test runner, GitHub Actions, vsce]
outcome: { value: '0', label: 'network calls or telemetry' }
links:
  - { href: 'https://marketplace.visualstudio.com/items?itemName=theviderlab.projects-monitor', label: 'VS Code Marketplace' }
  - { href: 'https://open-vsx.org/extension/theviderlab/projects-monitor', label: 'Open VSX' }
  - { href: 'https://github.com/theviderlab/projects-monitor', label: 'GitHub repository (MIT)' }
shots:
  - { src: projects-monitor/cover, label: 'The project tree in the side bar and the session counts in the status bar' }
  - { src: projects-monitor/time-report, label: 'Time report: total hours, daily bars and table' }
---

## The problem

When you work on several projects at once, each one has its own VS Code window and its own Claude Code session. The agent moves on by itself, but it doesn't tell you when it finishes or when it is waiting for you to approve a permission. To find out, you have to hop from window to window.

That wastes time in both directions: Claude sits blocked waiting for an approval and you don't notice, or you switch to a window where it was still working, or where it had stopped on a usage limit or an authentication error.

## The core idea

Claude Code exposes **hooks**: points in the agent's lifecycle that run a command of your own. Projects Monitor uses them to learn, without changing anything in the agent, when a turn starts, when it needs a permission, when it finishes and when it fails, and shows all of it in one place.

## What it does

- **Six states per session:** Working, Needs permission, Needs answer, Idle, Error and Ended. The key difference is between *needs you* (a process is stopped waiting for you) and *idle* (all good), which lets the list sort by urgency without noise.
- **Project tree** in its own activity bar view, built from a folder of `.code-workspace` files, with each project marked by the most urgent state of its sessions. Click to jump to its window or open it.
- **Status bar and quick pick** (`Ctrl+Alt+M`) with every session sorted by urgency.
- **Notifications** with Go, Snooze and Dismiss, shown once in the window you are looking at; a Windows notification when no VS Code window is focused; priority projects with sound.
- **Hours per project, without timers:** Claude's working time, the time your window is focused and manual entries, combined into a report with CSV export and *Copy as Image*.

## Design decisions

- **Passive monitoring.** The reporter only writes to its own data folder, always exits successfully and never blocks a tool: it doesn't change how Claude behaves.
- **Transparent about what it touches.** Installing the hooks shows every change to Claude Code's settings first and saves a backup; uninstalling the extension removes them. A *Check Setup* command diagnoses the installation.
- **Private by design.** Nothing leaves your machine: no network calls, no telemetry, and prompts are never stored.
- **Many windows, one view.** The VS Code windows coordinate through shared files, with atomic writes and locks, so each alert is shown only once.
- **Honest limits.** When Claude Code gives no signal (for example, a permission approved by hand), the session shows as *probably answered* instead of keeping a false alarm.

## Quality

242 unit tests with Node's test runner, using real Claude Code hook events as fixtures, plus tests for the PowerShell reporter. CI on Windows runs type checks, tests, packaging and a check of the package contents; releases are triggered by tag. Every design choice is recorded in an architecture document and 69 written decisions, after spikes that validated each assumption.

## Getting started

Requirements: Windows 10 or 11, VS Code 1.90+ and Claude Code. Install **Projects Monitor** from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=theviderlab.projects-monitor) or [Open VSX](https://open-vsx.org/extension/theviderlab/projects-monitor), accept *Install Hooks…* on first start and restart your open Claude Code sessions. Details are in the [repository README](https://github.com/theviderlab/projects-monitor#readme).
