# Workflow Script Builder

> Turn a vague, repetitive business process into a stable, maintainable, traceable script project.

An Agent Skill that **settles requirements and input/output contracts before writing any code**. It is built for people who don't write code: they only need to describe what is annoying and what they want to save time on. The skill interviews them, pre-checks every external input, grades the risk of each action, picks the smallest suitable structure, then implements and verifies.

It is **not** a template generator, and **not** a tool for authoring Skills.

---

## The problem

Most attempts at "let AI write me a script" fail in three places:

1. **Requirements were never settled** — where inputs come from, where outputs go, what happens on name collisions, all left to the model to guess.
2. **Wrong shape** — a three-line job becomes a multi-stage project; a genuinely complex flow gets crammed into one function.
3. **Nothing is recoverable** — a mandatory dry-run makes everyone run everything twice, or the opposite: an important file gets overwritten.

This skill turns all three into hard constraints: confirm first, size the structure to the work, and treat actions according to their consequences.

## Core principles

### 1. Execute by default, plan by consequence

"Writes something" is not the same as "dangerous". Anything reversible and clearly scoped is simply done.

| Consequence | Default behavior |
|---|---|
| Reading, computing, creating new files, no overwrite | Execute |
| Modifying an ordinary file | Back up first, then execute |
| Overwriting important files, deleting, bulk changes, writing to a database or external system | State target and recovery path, get confirmation, then execute |
| Unclear scope, no reliable backup, or no recovery path | Stop and ask |

If a backup fails, the high-impact change does not proceed. New files are written to a temp file and atomically replaced after verification.

### 2. No built-in templates

No `single-python` / `node-light` template matrix. Language, layout, and dependencies follow the requirement and the existing environment:

- Straight-line task → one script file, plus a config only if needed.
- Independently verifiable/retryable stages, inter-stage artifacts, human checkpoints, or partial-failure recovery → split into steps with a single entry point.
- Existing project → follow its conventions; never overwrite user code.

No framework, SQLite, task engine, or multi-language layout is introduced just for uniformity.

### 3. Pre-check every external input

Before any business processing: existence, readability, format, required fields, time range, runtime dependencies, output directory, backup capability. All problems reported in one pass; if the check fails, no business step runs.

### 4. Structure follows the process, not the stack

Single file for simple jobs, automatic step decomposition for complex ones. Users never have to choose a language, framework, or database.

## Workflow

```text
User describes the annoyance in plain words
  → Active interview, restatement, examples (3–5 questions per round)
  → External-input pre-check and a confirmed input/output sheet
  → Smallest suitable structure with an executable plan
  → User confirms facts, paths, and read/write scope
  → Implementation (input checks, risk grading, logging, backups)
  → Verification with real samples, then delivery
```

**Until confirmation, only read-only inspection, interviewing, and planning are allowed — no implementation code.** Anything affecting data meaning, target locations, overwrites/deletions, or external writes must be confirmed before implementation.

## Safety and traceability

- No hardcoded absolute paths, credentials, or volatile business parameters.
- Credentials stay in a local secure location; never pasted into chat, echoed, or logged.
- Logs answer: when it ran, what inputs it used, what it produced, what it modified or backed up, where it failed, how to recover.
- Logs are recursively redacted and truncated; no secrets, no unnecessary full business data.
- Logs are not a resume checkpoint; no state store unless resumption is genuinely required.
- Failures exit non-zero with location, cause, and a next diagnostic step.

## Install

Clone into your agent's skills directory. For OpenCode:

```bash
git clone https://github.com/Jenkin-z/workflow-script-builder.git \
  ~/.config/opencode/skills/workflow-script-builder
```

Other agents: use their equivalent skills/rules directory and keep `SKILL.md` at the root of the folder.

## Usage

Just describe the job — no prompt template required:

```text
Every week I get supplier quotes and need one comparison table.
Files are in ~/Downloads/quotes, and I want a filterable web page as the result.
```

The skill asks the few questions that most affect the result (recursive scan? which fields? how to handle duplicate quotes? where should output go?), returns a requirements sheet and a plan, and only then starts building.

## Layout

```text
workflow-script-builder/
├── SKILL.md                       # Interview → plan → build → verify
└── references/
    └── project-contract.md        # Language-agnostic contract: I/O, risk, logs, acceptance
```

## Relation to workflow-script-runner

| | Responsibility |
|---|---|
| **workflow-script-builder** (this repo) | Start from requirements; create or refactor the script project |
| **[workflow-script-runner](https://github.com/Jenkin-z/workflow-script-runner)** | Safely run an existing script against its contract |

The builder makes it; the runner runs it. If the user is still describing what they need, the runner hands off to the builder instead of designing while executing.

## When to use / when not to

**Good fit**: recurring data cleanup, report generation, file batch processing, validation and reconciliation, small automations that need pre-checks and logs.

**Not a fit**: one-off calculations (just do them), GUI products or server deployments, prompt-only or document-only tasks.

## License

MIT
