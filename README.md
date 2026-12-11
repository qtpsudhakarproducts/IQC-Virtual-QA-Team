# IQC Virtual QA Team: a team of agents on an AI-native repository

The sample for **Virtual QA Team** (Swaroop Nadella) at the Indian QA Club meetup,
12 Dec 2026: *every QA engineer becomes a lead; agents are the engineers.*

It builds on the architecture from the previous talk, **AI-Native Test Architecture**
(QTP Sudhakar): [IQC-AI-Native-Architecture](https://github.com/qtpsudhakar/IQC-AI-Native-Architecture).
The shop, the spec, the skills and the quality gates are the same. This repository adds the
team: an orchestrator, four role agents, handoff contracts, an approval gate and a bug judge.
The **QA engineer** leads every agent and runs the team through the orchestrator.

One small shop (IQC Shop), one coupon feature with seven acceptance criteria (AC-1 to AC-7), eight Playwright tests.
One defect is planted on purpose, for the team to find.

```mermaid
flowchart TB
    QE(["QA engineer<br/>leads every agent, owns the spec and the decisions"])
    O["qa-orchestrator<br/>assigns tasks, passes handoffs, keeps the log"]
    QE -->|"/qa-orchestrator task"| O
    O -->|design| DE["test-designer"] -->|specs/ plan| G{"approval gate"}
    QE -->|"Status: approved"| G
    G --> O
    O -->|execute| EX["test-executor"] -->|results/| O
    O -->|triage| TR["defect-triage"] -->|bugs/ draft| O
    O -->|judge| BJ["bug-judge"] -->|verdict| O
    O -->|decisions needed| QE
    H["hooks + pre-commit<br/>block weakened assertions,<br/>hard waits, XPath, skips"] -.guards.-> T["tests/"]
```

Try it without installing anything: open the repository in **GitHub Codespaces** or a
**Dev Container** (`.devcontainer/`). Node.js, Chromium and Claude Code are set up for you.

## Prerequisites

| What | Why |
|---|---|
| Node.js (current LTS) and npm | Runs the shop and Playwright |
| Git | `git diff` and the reset command in the demos |
| VS Code | To read the files during the talk |
| [Claude Code](https://claude.com/claude-code), signed in | Runs the agents. The skills, agents, hook and `CLAUDE.md` are in Claude Code's formats |
| Internet connection | The agents call the model; the tests themselves run offline |

The first time you open the folder in Claude Code:
- approve the **Playwright MCP server** from `.mcp.json`, or the planner, generator and healer cannot drive the browser;
- type `/agents` and check for seven agents: three Playwright agents, plus test-designer, test-executor, defect-triage and bug-judge;
- type `/qa-orchestrator` to check the orchestrator skill is available.

Other tools: GitHub Copilot, Cursor and Codex read `AGENTS.md`. Regenerate the Playwright
agents for them with `npx playwright init-agents --loop=vscode` (or `--loop=opencode`).
The team agents and skills would need adapting.

## Set up

```bash
npm install            # also turns on the commit-time quality gate (.githooks/)
npx playwright install chromium
npm test               # the demo file: 3 passed, 1 failed
npm run test:all       # every acceptance criterion: 6 passed, 2 failed
```

The tests start the shop for you. To look at it yourself: `npm start`, then open
http://localhost:3000.

## Commands

| Command | What it does |
|---|---|
| `npm test` | The demo tests (`tests/checkout-coupon.spec.ts`) |
| `npm run test:all` | Every coupon acceptance criterion, both spec files |
| `npm run coverage` | Which acceptance criterion (AC-n) in `docs/features/coupons.md` each test covers |
| `npm run gate:plan` | Is every plan in `specs/` approved? Exit 1 if not |
| `npm run heals` | Every agent change to `tests/`: allowed and blocked |
| `npm run scan` | The commit-time quality gate, by hand |
| `npm run demo:reset` | Undo everything a demo changed |
| `npm run save-backup -- <folder>` | Copy the agents' real outputs to a folder outside the repo |
| `npm run typecheck` | TypeScript check |

## What is in the repository

| Path | What it is | Foundation |
|------|------------|------------|
| `docs/features/coupons.md` | Acceptance criteria and expected values (the spec) | Context |
| `AGENTS.md`, `tests/AGENTS.md` | Instructions every agent reads; the **Never** section | Instructions |
| `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursor/rules/` | Point Claude Code, Copilot and Cursor at AGENTS.md | Instructions |
| `.claude/skills/` | `design-test-cases`, `debug-failing-test`, `write-bug-report` | Skills |
| `.claude/agents/playwright-test-*.md`, `.mcp.json` | Playwright planner, generator, healer and their browser server (`npx playwright init-agents --loop=claude`) | Tools |
| `tests/` | Specs tagged with the acceptance criterion they cover (`@AC-n`), page object, fixture | Verification |
| `.claude/skills/qa-orchestrator/` | The orchestrator: assigns the team's tasks, stops at the QA engineer's decisions | Team |
| `.claude/agents/test-designer.md` etc. | The virtual QA team: designer, executor, triage, bug judge | Team |
| `handoffs/` | Contracts the QA engineer gives each agent | Team |
| `specs/`, `results/`, `bugs/` | Where the agents put their work | Team |
| `.claude/hooks/`, `.githooks/`, `scripts/` | Quality gates, the approval gate, the heal log | Enforcement |
| `prompts/` | The prompts for the live demo | |
| `exercises/` | Six team exercises to try after the talk | |

## The demo: you are the QA engineer, the lead

The short way, in Claude Code:

```
/qa-orchestrator checkout-coupon-042
```

The orchestrator assigns each task and stops at your two decisions. The step-by-step way,
assigning each agent yourself, is in `prompts/talk2-virtual-team-demo.md`.

The orchestrator is a skill, not an agent, on purpose: in Claude Code a subagent cannot
start other subagents, so the orchestrator runs in your own session and delegates to them.

| Who | Job | Hands over |
|---|---|---|
| **You, the QA engineer** | Start the run: `/qa-orchestrator <task_id>` | The contracts in `handoffs/` |
| `qa-orchestrator` (skill) | Assigns each task, passes the files on, keeps the log, stops for you | `results/orchestration-<task_id>.md` |
| `test-designer` | Turns the acceptance criteria into a test plan with a coverage table | `specs/<feature>.md`, "Status: waiting for approval" |
| **You, the QA engineer** | Review the plan; set its last line to "Status: approved" | The approval gate opens |
| `test-executor` | Runs the approved tests, records evidence (no Edit tool) | `results/run-<task_id>.md` |
| `defect-triage` | Classifies each failure: flaky, test defect, product defect | `bugs/draft-*.md` |
| `bug-judge` | Tries to disprove each bug draft: acceptance criterion, reproduction, other causes | A verdict in each draft |
| **You, the QA engineer** | Decide severity; file the bug, or not | |

The architecture demos (the Playwright healer, the `demo/ui-change` branch) are in
[IQC-AI-Native-Architecture](https://github.com/qtpsudhakar/IQC-AI-Native-Architecture).

## Quality gates the machine enforces

`AGENTS.md` tells agents what never to do. These quality gates enforce the most important items:

| Where | When | What it blocks |
|---|---|---|
| `.claude/hooks/guard-tests.mjs` | Before Claude Code writes a file in `tests/` | A changed or removed `expect(...)`, `waitForTimeout`, XPath, `test.skip`, `test.fixme` |
| `.githooks/pre-commit` → `scripts/scan-tests.mjs` | Before any commit, from any tool or person | The same checks |
| `.claude/hooks/gate-approval.mjs` | Before Claude Code runs the tests | Test runs while a plan in `specs/` is waiting for approval |

Locator fixes go through. Every change and every blocked attempt is logged:
`npm run heals`. "Allowed by the quality gates" still means the QA engineer reviews it.

## Run it in CI

`.github/workflows/tests.yml` runs the tests on demand (Actions → Coupon tests → Run
workflow) and uploads the report and traces. It is expected to end with one failure:
the planted defect.

## Contributing and credits

See [CONTRIBUTING.md](CONTRIBUTING.md). Several ideas come from other open-source
projects: [CREDITS.md](CREDITS.md).

## Licence

[MIT](LICENSE). Indian QA Club · indianqaclub.com
