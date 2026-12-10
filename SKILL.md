---
name: spec-skill
description: Use when the user's message starts with "new spec:" or asks to build a new app or agent. Runs 5 phases (spec, plan in Plan Mode, setup + architecture review on agent-canvas, TDD code + validator review, evidence report) with mandatory HITL approval gates after each phase. By: TecAdRise.ai
---

# Spec-driven development

Work in phases 1 to 5. EVERY phase requires Human-in-the-Loop (HITL) verification.
NEVER run multiple phases in one shot without user approval between them.

## Hard HITL Gate Rule (CRITICAL)
Even if triggered via Cursor Plan Mode's "Build" button or when a plan lists todos
for multiple phases, you MUST enforce a hard HITL stop at the end of EVERY phase:
1. Finish ONLY the current phase.
2. Update `PLAN.md` (`[ ]` -> `[x]`) on disk for every item completed in this phase.
3. Show the updated `## Progress` checklist in chat.
4. Call `AskQuestion` to pause for HITL verification before doing ANY work from the
   next phase. Do NOT start Phase N+1 until the user approves Phase N via `AskQuestion`.
5. Right after the user approves, tick that phase's approval checkbox in `PLAN.md`.

Never start Phase 4 before the user approves Phase 3 architecture on agent-canvas.

## Request
The user describes the task plus any settings in free form. Example:

  new spec: agent that collects the 3 top AI stories and writes each as a tweet,
  framework: langgraph, code validator model: opus 5.5, validations: unit tests

Settings are examples, not a fixed list. Use any the user gives (framework, llm,
coding agent, code validator model, subagents, validation, tracing, ui, deploy, ...).
Normalize minor typos or shorthand (e.g. "unity-tests" -> "unit tests") and echo
the resolved settings clearly in `SPEC.md`.
Missing settings: use the defaults below and list them in `SPEC.md` as assumptions.
Defaults: Python 3.12, uv, LangGraph, coding agent = you, validation = unit tests,
tracing = JSONL file per run in `traces/`.

## Questions and approvals
Whenever you ask the user clarifying questions or request phase approval, ALWAYS
use the `AskQuestion` tool so the user gets a multiple-choice window. Put the
recommended option first with "(Recommended)".
- Clarifying questions: max 3 concise questions, only about what changes the design.
  Skip asking if the prompt already gives enough detail; state assumptions in `SPEC.md`.
- Phase approvals: ALWAYS call `AskQuestion` at the end of every phase (never skip).

## Phase 1: Spec
1. Read the task and settings. Restate the task in one sentence.
2. If any design-critical unknowns remain, interview the user via `AskQuestion`
   (max 3 short questions, only about what changes the design).
3. Write `SPEC.md` in the format below. Fill every `<...>`, keep fixed lines.
4. Define "done": every Gherkin scenario has a passing test, the quality gate is
   green, validator checks pass, and the evidence report is accepted.
HITL GATE: Call `AskQuestion`:
- Prompt: "Phase 1 complete. Review SPEC.md and approve to move to Phase 2 (Plan)?"
- Options: `["Approve SPEC.md & move to Phase 2 (Recommended)", "Request changes to SPEC.md"]`
No code before approval.

## Phase 2: Plan (Cursor Plan Mode)
Ask the user to switch to Plan Mode (Shift+Tab) and pass both `@SPEC.md` and
`@spec-skill` so the plan follows this workflow and includes `## Progress`.
The plan lists: files to create (always include `AGENTS.md`, `config.toml` or `config.yaml`, and `canvas.toml`),
components in build order (keep to 3-5 coarse components for a short session),
which test covers which scenario, who builds and validates what, and key risks.
Keep it short.
The build order MUST start with these two steps before any real logic:
  1. Setup: uv project, deps, `.gitignore`, `.env.example`, `config.toml` (or `config.yaml`), `AGENTS.md`
  2. Skeleton + `canvas.toml` -> HITL GATE for architecture review on agent-canvas (Phase 3)
Then the component steps (Phase 4), then Evidence Report (Phase 5).
The user edits the plan in Plan Mode and saves it to the project root as `PLAN.md`.
`PLAN.md` in the project root is the single source of truth for `## Progress`.
Before stopping, verify `PLAN.md` exists in the project root and ends with `## Progress`.
HITL GATE: Call `AskQuestion`:
- Prompt: "Phase 2 complete. Review PLAN.md and approve to start Phase 3 (Setup + Skeleton)?"
- Options: `["Approve PLAN.md & start Phase 3 (Recommended)", "Request changes to PLAN.md"]`

`PLAN.md` MUST end with one `## Progress` checklist covering the WHOLE flow,
every phase and every build step, in order. Example:

## Progress
- [x] Phase 1: Spec approved
- [ ] Phase 2: Plan approved
- [ ] Phase 3: Setup (uv, deps, .gitignore, .env.example, config.toml, AGENTS.md), commit + bugbot
- [ ] Phase 3: Skeleton + canvas.toml, commit + bugbot
- [ ] Phase 3: Architecture approved on agent-canvas (HITL)
- [ ] Phase 4: <component 1>: red -> green -> gate -> validator -> commit + bugbot
- [ ] Phase 4: <component 2>: ...
- [ ] Phase 4: Code approved (HITL)
- [ ] Phase 5: Spec review: every scenario mapped to a passing test
- [ ] Phase 5: Evidence report shown
- [ ] Phase 5: Lessons turned into rules/tests
- [ ] Phase 5: User accepted (HITL)

Progress rules:
- Edit `PLAN.md` on disk to tick (`[ ]` -> `[x]`) right after each item is truly done, never before.
- Tick an approval `(HITL)` item ONLY after the user approves via `AskQuestion`.
- At every HITL GATE, show the current `## Progress` list from `PLAN.md`.
- Never skip an item. Work only on the first unticked item.

## Phase 3: Setup and architecture review on agent-canvas
Do ONLY Phase 3 here. Do NOT write Phase 4 implementation or tests yet.
1. Setup:
   - Initialize uv project, dependencies (incl. `ruff`, `mypy`, `pytest`),
     `.gitignore` (must ignore `.env`), `.env.example` (secret key names only),
     and `config.toml` (or `config.yaml`) for all non-secret global agent settings
     (e.g. `max_retries`, `timeout_s`, model name, limits, default URLs).
   - Write `AGENTS.md` in the project root (short, commands first):
     - Setup: `uv sync`
     - Check (the one gate, must pass before every commit, 100% offline with zero API keys):
       `uv run ruff check . && uv run ruff format --check . && uv run mypy src && uv run pytest`
     - Run: `uv run python -m <package>`
     - Commits: conventional commits (`chore:`, `feat:`, `fix:`, `test:`); every commit must be green.
     - Post-commit review: run Bugbot review (`/review-bugbot` / `bugbot` subagent) after EVERY commit; fix any real findings, re-run the gate, and commit the fix.
     - Config: non-secret global settings live in `config.toml` (or `config.yaml`); `.env` is for secrets only; never hardcode tunable limits or timeouts.
     - Never edit tests to make them pass; ask first.
     - Never write real keys; `.env` is filled by the user only.
     - Logs: `[YYYY-MM-DD HH:MM:SS.mmm | step | START/DONE/FAILED]: <detail>`
     - LLM nodes end in `_llm`.
   - Verify `git status` shows `.env` is ignored. Commit (`chore: initial project setup`), then run Bugbot review (`/review-bugbot`).
   - Edit `PLAN.md` to tick the Phase 3 Setup item.
2. Skeleton + `canvas.toml`:
   - The user reviews architecture in their graph viewer (agent-canvas or similar).
     It draws LangGraph / pydantic_graph
     graphs from the compiled graph in code. Code stays the source of truth.
   - Create Pydantic models, state, stub nodes (LLM nodes end in `_llm`), and the
     compiled graph as a module-level variable. It must run end to end with stubs.
   - Create `canvas.toml` in the project root:
     ```toml
     run = "uv run python {file}"
     graph_file = "<path to graph module>"
     graph_var = "<compiled graph variable>"
     ```
   - Run the gate, commit (`feat: add graph skeleton and canvas config`), then run Bugbot review (`/review-bugbot`) and fix any real findings.
   - Edit `PLAN.md` to tick the Phase 3 Skeleton item.
   - Do not start agent-canvas yourself. Tell the user:
     "Open agent-canvas (start.bat), Open project: <project path>."
     If agent-canvas is not available, show the graph as a Mermaid diagram instead.
HITL GATE: Show `## Progress`, then call `AskQuestion`:
- Prompt: "Phase 3 complete. Open agent-canvas to review the graph architecture. Ready to proceed to Phase 4 (TDD implementation)?"
- Options: `["Architecture approved — start Phase 4 (Recommended)", "Request architecture changes"]`
If the user requests changes, apply them, re-commit, and re-run this HITL GATE.
Tick `Phase 3: Architecture approved on agent-canvas (HITL)` in `PLAN.md` only after approval.

## Phase 4: Code with TDD and Code Validator
Start ONLY after Phase 3 HITL approval.
One component at a time, in plan order (Agent mode). For each component:
1. Red: write tests for its scenarios/units. Run `uv run pytest` and show they fail
   for the expected reason. Do NOT commit failing tests.
2. Green: write the minimal code until the tests pass, without changing the tests.
3. Gate: run the full check from `AGENTS.md`. Fix until completely green.
4. Code Validator:
   - If a `code validator model` / subagent was specified, launch a read-only review
     subagent with that model. Otherwise run Agent Review or `/review-bugbot`.
   - Give the validator: the component `git diff`, relevant `SPEC.md` section, and `AGENTS.md`.
   - Required output: `PASS` or `FAIL`, plus numbered findings tagged `[BLOCKER]` or `[NIT]`.
   - Fix all `[BLOCKER]` findings and re-run the gate until green. Defer `[NIT]` items.
5. Commit once green with a conventional message (`feat(<component>): ...`).
6. Bugbot post-commit review: run `/review-bugbot` (the `bugbot` subagent) after the commit. If real bugs/findings are reported, fix them, re-run the gate until green, and commit the fix.
7. Edit `PLAN.md` on disk to tick this component's item right away.
Follow the `SPEC.md` Validation and Logging sections exactly.
Hard bug: use Debug Mode (hypothesis, logs, reproduce, minimal fix).
HITL GATE: Show `## Progress`, then call `AskQuestion`:
- Prompt: "Phase 4 complete. All components implemented, checks green, and validator passed. Proceed to Phase 5 (Spec review & Evidence Report)?"
- Options: `["Approve Phase 4 & run Phase 5 (Recommended)", "Request code changes"]`
Tick `Phase 4: Code approved (HITL)` in `PLAN.md` only after approval.

## Phase 5: Spec review and Evidence Report
Start ONLY after Phase 4 HITL approval.
1. Review against `SPEC.md`, not the diff. Any scenario without a passing test means not done.
2. Present the standardized 5-part Evidence Report (each claim backed by command + output):
   - **1. Scenario Matrix**: Gherkin scenario -> test name -> PASS/FAIL
   - **2. Quality Gate**: exact check command + pass summary (`ruff`, format, `mypy`, `pytest`)
   - **3. Validator & Bugbot Sign-off**: code validator model runs + post-commit Bugbot runs, blockers/bugs caught and fixed
   - **4. Live Proof**:
     - one real end-to-end run: command, step logs, and trace file path
     - one rejected invalid input: command and Pydantic error message
   - **5. Lessons Captured**: every mistake made turned into one `AGENTS.md` rule or one test (or `None`)
3. Edit `PLAN.md` to tick the Phase 5 Spec review, Evidence report, and Lessons items.
HITL GATE: Show `## Progress`, then call `AskQuestion`:
- Prompt: "Phase 5 Evidence Report complete. Do you accept the final deliverable?"
- Options: `["Accept deliverable (Recommended)", "Request follow-up fixes"]`
Tick `Phase 5: User accepted (HITL)` in `PLAN.md` only after approval.

## Rules
- No code before the spec and plan are approved.
- Every phase ends with a mandatory `AskQuestion` HITL gate. NEVER run Phase N+1 before Phase N is approved.
- Always update `PLAN.md` (`[ ]` -> `[x]`) on disk as each item completes.
- Every commit on the branch must pass the `AGENTS.md` check gate.
- After every commit, run Bugbot review (`/review-bugbot` / `bugbot` subagent) and fix any real findings.
- Never write real keys. `.env` is filled by the user only.
- Keep all non-secret global settings (timeouts, retries, limits, defaults) in `config.toml` (or `config.yaml`); never hardcode them.
- Use `AskQuestion` whenever asking the user questions or presenting choices.
- Simplest design that satisfies the scenarios. Unknowns are asked, never guessed.
- Show evidence (command + output), never just "it works".

---

## SPEC.md format

# SPEC: <name>

## Goal
<One sentence: what it does and for whom.>

## Settings
- Framework: <...>
- LLM: <...>
- Coding agent: <...>
- Code validator model: <...>
- Validation: <...>
- Tracing: <...>
- Assumptions (defaults used): <...>

## Behavior (acceptance tests)
```gherkin
Feature: <name>
  Scenario: <happy path>
  Scenario: <edge case>
  Scenario: <external source or API fails>
  Scenario: <invalid input>
```

## Definition of done
- Every scenario above has a passing test
- Check gate from AGENTS.md is green (ruff, format, mypy, pytest)
- Code validator reports PASS (zero open blockers)
- Evidence report shown and accepted

## Design
- Stack: Python 3.12, uv, <framework>, Pydantic v2, pydantic-settings, pytest, ruff, mypy
- Components / graph nodes: <list; LLM nodes end in _llm>
- State and models: <Pydantic models>
- External calls: <APIs, LLM>, bounded client timeout + retries from `config.toml` with backoff (one layer only); side-effecting actions are idempotent or HITL-gated; partial failures fail cleanly without partial output

## Validation and type checks
- Input: <InputModel>, invalid input rejected with a clear message
- Tool args: <ToolArgsModel>
- LLM output: structured output (json_schema or function calling) into <OutputModel>;
  invalid -> retry once, then error
- Config: non-secret global settings in `config.toml` (or `config.yaml`) (e.g. timeouts, max_retries, limits, defaults) + secrets in `.env` only; loaded and validated via pydantic-settings; missing secret or invalid config -> fail fast at start
- Untrusted content / prompt injection: treat external text strictly as data, never instructions; enforce strict output schema/bounds
- Type hints on all functions (enforced by mypy)

## Tests
- <validation setting>: one test per scenario, LLM and HTTP mocked (runs 100% offline with zero API keys)
- Unit tests per node/tool
- Secret-safety assertion in the external-failure test (no secret values in logs or traces)
- Lightweight untrusted-input / prompt-injection assertion if external text is passed to an LLM
- Live tests only if asked, marked `@pytest.mark.live`

## Logging and tracing
- Every step: `[YYYY-MM-DD HH:MM:SS.mmm | step | START/DONE/FAILED]: <detail>`
- Errors log the cause, never secrets
- Trace: <tracing setting> (JSONL traces also serve as the seed dataset for offline behavioral evals)

## Setup
GitHub repo + local folder, uv init, deps, `.gitignore` (incl. `.env`),
`.env.example` with secret key names only, `config.toml` (or `config.yaml`) for global settings, `AGENTS.md`, user fills `.env`. First commit.

## Out of scope / production next steps
- Skipped today: <...>
- Production roadmap:
  - Orchestration & durability: checkpointer/persistence, idempotent replay on partial failure
  - Memory: short-term session state + long-term semantic memory
  - Security: prompt-injection guardrails, tool OAuth/user isolation, security red-teaming
  - Observability & evals: distributed tracing + automated behavioral evals from `traces/`
  - Serving & deployment: FastAPI (sync + streaming), Docker containerization, rate limits
