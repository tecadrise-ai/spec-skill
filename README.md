# spec-skill

> A Cursor / Grok Build agent skill for spec-driven development: spec, plan, architecture review, TDD and an evidence report, with a human approval gate after every phase.

![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Type: Agent Skill](https://img.shields.io/badge/type-agent%20skill-blue.svg)
![Works with: Cursor](https://img.shields.io/badge/works%20with-Cursor%20%2F%20Grok%20Build-black.svg)
![Stack: Python 3.12 + uv](https://img.shields.io/badge/default%20stack-Python%203.12%20%2B%20uv-yellow.svg)

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Workflow](#workflow)
- [Tech stack (defaults)](#tech-stack-defaults)
- [Install](#install)
- [Usage](#usage)
- [What it produces](#what-it-produces)
- [Project structure](#project-structure)
- [Verifying it works](#verifying-it-works)
- [Roadmap](#roadmap)
- [License](#license)

## Overview

AI coding agents are fast, but left alone they guess requirements, skip tests and declare "done" without proof. `spec-skill` turns a one-line request into a disciplined, reviewable build. The agent writes a spec with acceptance scenarios, plans in Plan Mode, sets up the project and a stub graph for architecture review, implements each component test-first, and finishes with an evidence report that maps every scenario to a passing test.

The agent stops after every phase and asks for approval, so the human stays in control of the design while the agent does the typing.

## Features

- **Five gated phases.** The agent stops after each phase and asks for approval through a multiple-choice prompt (`AskQuestion`). It never runs two phases in one go, even when started from Plan Mode's Build button.
- **Spec first.** `SPEC.md` has a goal, resolved settings, Gherkin acceptance scenarios (happy path, edge case, external failure, invalid input) and an explicit definition of done.
- **Plan Mode native.** Planning happens in Cursor Plan Mode (`Shift+Tab`) and is saved as `PLAN.md` with a `## Progress` checklist the agent ticks on disk.
- **Architecture review before code.** A runnable stub graph plus `canvas.toml` lets you review the graph visually, or as a Mermaid diagram, before any real logic is written.
- **Strict TDD.** For each component the agent writes failing tests, commits them, then codes until they pass without editing the tests.
- **One quality gate.** `ruff check`, `ruff format --check`, `mypy` and `pytest` must be green before every commit.
- **Review after every commit.** Bugbot review (`/review-bugbot`) runs after each commit, and only real findings get fixed.
- **Evidence, not claims.** The final report shows commands and their output: the gate, a real run's logs and trace, and a rejected invalid input.
- **Safe by default.** Secrets live only in a git-ignored `.env` that the user fills in. Tunable settings live in `config.toml`, never hardcoded.
- **Offline gate.** The whole check runs 100% offline with zero API keys: LLM and HTTP calls are mocked.
- **Resilient external calls.** Timeouts and retries come from `config.toml` with backoff in one layer only; side-effecting actions are idempotent or human-approved, and partial failures fail cleanly.
- **Prompt-injection aware.** External text is treated as data, never instructions, with a strict output schema and a test for untrusted input when it reaches an LLM.
- **Production roadmap in every spec.** Durability, memory, security, observability and evals from traces, and serving and deployment.
- **Lessons become rules.** Every agent mistake ends up as one `AGENTS.md` rule or one test.

## Workflow

```mermaid
flowchart LR
    R["new spec: ..."] --> P1["1. Spec<br/>SPEC.md"]
    P1 -->|approve| P2["2. Plan<br/>Plan Mode, PLAN.md"]
    P2 -->|approve| P3["3. Setup + skeleton<br/>AGENTS.md, canvas.toml"]
    P3 -->|architecture approved| P4["4. TDD per component<br/>tests, code, gate, review"]
    P4 -->|approve| P5["5. Spec review<br/>evidence report"]
    P5 -->|accept| D["Done"]
```

| Phase | The agent does | You approve |
|---|---|---|
| 1. Spec | Restates the task, asks at most 3 design questions, writes `SPEC.md` | The spec and its scenarios |
| 2. Plan | You switch to Plan Mode with `@SPEC.md @spec-skill`; the plan is saved as `PLAN.md` | Files, build order, progress checklist |
| 3. Setup and architecture | uv project, `AGENTS.md`, `config.toml`, `.env.example`, stub graph, `canvas.toml` | The graph architecture |
| 4. Code with TDD | Failing tests, commit, code to green, gate, Bugbot review, commit | Each component |
| 5. Spec review | Scenario-to-test table, evidence report, lessons captured | The final deliverable |

## Tech stack (defaults)

Any setting you give overrides these. The skill lists the defaults it used as assumptions in `SPEC.md`.

- Python 3.12 with uv
- LangGraph (or the framework you name, such as pydantic_graph)
- Pydantic v2 and pydantic-settings for validation and config
- pytest, ruff and mypy
- JSONL trace file per run in `traces/`
- Structured LLM output (JSON schema or function calling)

## Install

The skill is one file, `SKILL.md`. Put it in a folder named `spec-skill` inside your skills directory.

**Global (all projects):**

```bash
# macOS / Linux
git clone https://github.com/tecadrise-ai/spec-skill.git ~/.cursor/skills/spec-skill
```

```powershell
# Windows
git clone https://github.com/tecadrise-ai/spec-skill.git "$env:USERPROFILE\.cursor\skills\spec-skill"
```

**Per project:** copy `SKILL.md` to `.cursor/skills/spec-skill/SKILL.md` in the repo.

Start a new agent chat afterwards so the skill is picked up.

## Usage

Start a chat with `new spec:` followed by the task and any settings in free form:

```text
new spec: agent that collects the 3 top AI stories and writes each as a tweet,
framework: langgraph, code validator model: <model>, validations: unit tests
```

Settings are open-ended (framework, llm, coding agent, code validator model, validation, tracing, ui, deploy, and so on). Minor typos are normalized and echoed back in `SPEC.md`.

At Phase 2, switch to Plan Mode (`Shift+Tab`) and mention both `@SPEC.md` and `@spec-skill`, so the plan follows the workflow and includes the progress checklist.

## What it produces

```text
your-project/
├── SPEC.md          # goal, settings, Gherkin scenarios, definition of done
├── PLAN.md          # plan from Plan Mode + ## Progress checklist
├── AGENTS.md        # setup, check gate, run command, project rules
├── config.toml      # non-secret settings (timeouts, retries, limits, model)
├── canvas.toml      # graph file and variable for architecture review
├── .env.example     # secret key names only
├── .gitignore       # includes .env
├── src/<package>/   # models, nodes (LLM nodes end in _llm), compiled graph
├── tests/           # one test per scenario + unit tests, LLM and HTTP mocked
└── traces/          # JSONL trace per run
```

## Project structure

```text
spec-skill/
├── SKILL.md   # the skill: phases, gates, rules and the SPEC.md template
├── README.md
└── LICENSE
```

## Verifying it works

1. Install the skill and open a new agent chat in an empty folder.
2. Send a small `new spec:` request.
3. Check that the agent writes `SPEC.md` and then stops with an approval question instead of starting the plan.
4. Keep approving phase by phase. At the end, every Gherkin scenario should map to a passing test in the evidence report.

## Roadmap

- Optional live-test phase (`@pytest.mark.live`) with a real LLM
- Eval step built from real traces (error analysis first, then binary pass/fail checks)
- Templates for more frameworks and TypeScript projects
- Generated production roadmap items as ready-to-run follow-up specs

## License

[MIT](LICENSE) © TecAdRise.ai
