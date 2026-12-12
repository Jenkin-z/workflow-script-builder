# Workflow Script Builder

Turn repetitive business processes into runnable, maintainable, traceable scripts.

Confirm requirements, inputs, outputs, and read/write boundaries first. Then implement and verify the smallest structure that fits: one file for a straight-through task; separate steps only when independent validation, reruns, human intervention, or partial recovery are needed. Choose language and layout based on the project and actual requirements.

## Workflow

```text
Interview → Pre-check inputs → Confirm I/O → Confirm plan → Implement → Verify and deliver
```

Before confirmation, only authorized read-only inspection and planning are allowed. Do not create or modify implementation code.

## Operation policy

| Action | Handling |
|---|---|
| Read, compute, create new files | Execute by default |
| Modify ordinary files | Back up first |
| Overwrite important files, delete, bulk change, external write | Confirm target, scope, and recovery plan |
| Unclear scope or no recovery path | Stop and clarify |

Pre-check external inputs, formats, required fields, dependencies, and output targets. Logs capture results, artifacts, errors, and backup details, with sensitive data redacted.

## Install

```bash
git clone https://github.com/Jenkin-z/workflow-script-builder.git ~/.config/opencode/skills/workflow-script-builder
```

## Usage

Describe the recurring task and available inputs:

```text
Every week, organize supplier quotes. Files are in ~/Downloads/quotes; produce a filterable comparison table.
```

The skill clarifies input formats, fields, duplicate handling, output location, and acceptance criteria before implementation.

## Files

- `SKILL.md`: requirements, planning, implementation, and verification workflow.
- `references/project-contract.md`: language-agnostic input/output, risk, logging, and acceptance rules.

## Companion runner

[Workflow Script Runner](https://github.com/Jenkin-z/workflow-script-runner) runs existing scripts against their contracts. This repository builds and maintains scripts.

## License

MIT
