# coding-skills-marketplace

A Claude Code plugin marketplace with coding rules for AI agents. It hosts one plugin, `coding-skills`, which currently ships the `ai-clean-arch` skill: a Python/FastAPI Clean Architecture ruleset for AI coding agents.

## What's inside

```
coding-skills-marketplace/
├── .claude-plugin/
│   ├── marketplace.json        # marketplace "coding-skills-marketplace", lists one plugin
│   └── plugin.json             # plugin "coding-skills"
└── skills/
    └── ai-clean-arch/
        └── SKILL.md            # the Clean Architecture ruleset
```

| Name | Kind | Purpose |
|---|---|---|
| `coding-skills-marketplace` | marketplace | Where Claude Code finds the plugin |
| `coding-skills` | plugin | The bundle you install |
| `ai-clean-arch` | skill | Architecture rules for Python/FastAPI AI backends |

> **Language note:** the skill is written in Vietnamese, and it tells the agent to write Google-style docstrings in Vietnamese. Claude follows it fine from an English conversation, but generated docstrings will be in Vietnamese.

## What `ai-clean-arch` enforces

The skill is a strict ruleset: the agent checks a pre-flight list before writing code, and code that breaks the structure counts as a failure.

- **Dependencies point inward.** Four nested layers (Domain → Application → Infrastructure → Presentation) plus an AI layer, all organised per feature under `src/features/<feature>/`.
- **Pure domain.** Entities, value objects, interfaces and typed exceptions only; no FastAPI, MongoDB, LangChain or OpenAI imports. Every external dependency goes through an interface in `domain/interfaces/`.
- **Thin use cases.** Each use case is a `@dataclass` Command plus a `@dataclass` UseCase whose `execute()` only calls injected collaborators: no private helper methods, no raw dicts or `json.loads`, typed domain exceptions instead of `ValueError`.
- **Infrastructure behind mappers.** Repositories implement domain interfaces; mappers keep database documents apart from entities.
- **AI layer per feature.** `ai/agents` (LangGraph/LangChain), `ai/rag` (vector stores, embeddings, chunkers, retrievers, with framework-prefixed file names), `ai/models`, `ai/providers`. Model weights live in `artifacts/`, outside `src/`.
- **Fixed tooling.** `dependency-injector` for DI (Singleton for clients and repositories, Factory for use cases), `pydantic-settings` for config, a central Loguru logger imported from `src.core.logging`, and `uv` as the only package manager.
- **Tests mirror `src/`.** Domain tests without mocks, use-case tests with every interface mocked, integration tests marked `@pytest.mark.integration`, and names shaped like `test_<what>_when_<condition>_should_<result>`.

## Install

Run these inside a Claude Code session.

1. Add the marketplace:

   ```
   /plugin marketplace add GeneralHawking18/coding-skills-marketplace
   ```

2. Install the plugin:

   ```
   /plugin install coding-skills@coding-skills-marketplace
   ```

3. Reload plugins:

   ```
   /reload-plugins
   ```

## Usage

Call the skill directly:

```
/coding-skills:ai-clean-arch
```

It also triggers on its own when the conversation matches its description: starting a Python/FastAPI project, adding a feature, refactoring towards Clean Architecture, designing use cases, entities or repositories, setting up dependency injection, writing tests per layer, or configuring LLM/RAG/agent code.

## Update

```
/plugin marketplace update coding-skills-marketplace
/plugin update coding-skills@coding-skills-marketplace
/reload-plugins
```

## Uninstall

```
/plugin uninstall coding-skills@coding-skills-marketplace
/plugin marketplace remove coding-skills-marketplace
```

## How it works

`.claude-plugin/marketplace.json` declares the marketplace and points its single plugin at the repository root (`"source": "./"`). Claude Code reads `.claude-plugin/plugin.json` there and picks up every folder under `skills/` as a skill, namespaced by the plugin name, which is why the skill is invoked as `coding-skills:ai-clean-arch`. The skill's `description` front matter decides when Claude loads it automatically.

To add another skill, create `skills/<skill-name>/SKILL.md`, bump `version` in `plugin.json`, and push.
