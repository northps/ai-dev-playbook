# CLAUDE.md — project brief for AI assistants

## What this project is
<!-- One paragraph: what it does, who uses it, why it exists. -->

## Constraints
<!-- Hardware, runtime, versions, budget, privacy rules. -->
- Python 3.11, no new dependencies without asking
- Must run on: <!-- e.g. ESP32-CAM, Jetson Nano, a 2 vCPU VM -->

## Do not
- Change public function signatures in `src/api/`
- Commit secrets, sample data with real people, or model weights
- Refactor files unrelated to the current task

## How to check your work
```bash
make test     # unit tests must pass
make lint     # no new warnings
```

## Definition of done
<!-- The exact command/output that proves the task is finished. -->

## Working style
- Propose a plan and wait for approval before editing more than one file
- Keep each change small enough to review in a few minutes
- If unsure, ask — don't guess
