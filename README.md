# coding-skills Plugin

Coding skill set for Claude Code. Currently hosts `ai-clean-arch` — a Python/FastAPI Clean Architecture ruleset for AI agents.

## Install on any account

**Step 1 — Add the marketplace:**
```
/plugin marketplace add GeneralHawking18/coding-skills-marketplace
```

**Step 2 — Install the plugin:**
```
/plugin install coding-skills@coding-skills-marketplace
```

**Step 3 — Reload plugins:**
```
/reload-plugins
```

## Usage

Once installed, invoke the skill in any Claude Code session:

```
/coding-skills:ai-clean-arch
```

It will also auto-trigger when the conversation matches the skill's description (Python/FastAPI, clean architecture, use cases, repositories, etc.).

## Update

To get the latest version after pushing changes to GitHub:

```
/plugin update coding-skills@coding-skills-marketplace
/reload-plugins
```
