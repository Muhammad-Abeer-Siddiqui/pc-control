# pc-control

An agent skill for controlling a Windows PC: Chrome, desktop apps, and remote access. It works with any agent that can run terminal commands on your PC. No MCP needed.

> **Status: untested first version.** Expect to fix a few things.

## Install

Open PowerShell in your project folder and run:

```powershell
mkdir .agents\skills\pc-control -Force
curl.exe -L -o .agents\skills\pc-control\SKILL.md https://raw.githubusercontent.com/Muhammad-Abeer-Siddiqui/pc-control/main/SKILL.md
```

Freebuff reads `.agents/skills`. For Claude Code, use `.claude\skills\pc-control` instead. For other agents, check which skills folder they read.

## Before first use

1. Install Node.js 20 or newer.
2. Make a separate Chrome profile for the agent, with no banking or main email.
3. Add "Playwright Extension" to that profile from the Chrome Web Store.

Then tell your agent:

> Use pc-control. Open Wikipedia in my agent Chrome profile and tell me today's featured article.

The agent should ask before it installs the tools it needs.

## Safety

The skill tells the agent to ask before it sends, buys, deletes or installs anything. Those are instructions, not a lock, and a model can ignore them. Keep your agent's own approval prompts on.

## Tools it uses

- [Playwright CLI](https://github.com/microsoft/playwright-cli) for the browser
- [Open Computer Use](https://github.com/iFurySt/open-codex-computer-use) for desktop apps

These are separate projects. Look them over before you install them.
