# ai-dev-playbook

How I build software **with** AI — and how I keep it honest.

AI writes a lot of my first drafts now. That makes the parts it can't do
more important: deciding what to build, giving it a clear brief,
and catching it when it's confidently wrong. This repo is my working playbook.

> Living document. Updated as my workflow changes.

---

## 1. Principles

1. **I own the result, not the AI.** Anything that ships, I can explain line by line.
2. **Brief before you build.** A vague prompt gets plausible-looking code that solves the wrong problem.
3. **Small steps, verified.** One change → run it → test it → commit. Never let the AI run ten steps unchecked.
4. **Tests are the contract.** If the AI's code passes my tests, good. If I can't write the test, I don't understand the task yet.
5. **Trust varies by task.** Boilerplate: high trust. Security, concurrency, money, health data: read every line.

## 2. My workflow

```
Brief  →  Plan  →  Build in small steps  →  Verify  →  Review  →  Log lessons
```

| Step | What I do | What the AI does |
|---|---|---|
| **Brief** | Write the goal, constraints and "done" criteria in `CLAUDE.md` / the task | Asks clarifying questions |
| **Plan** | Approve or change the plan before any code | Proposes files, steps, risks |
| **Build** | Keep each step small and reviewable | Writes the code |
| **Verify** | Run it on real inputs, not only the happy path | Writes and runs tests |
| **Review** | Read the diff like a senior reviewer | Explains choices on request |
| **Log** | Add anything surprising to [Failure log](#4-failure-log) | — |

## 3. Briefing the AI

Every repo I build with AI gets a `CLAUDE.md` (or `AGENTS.md`).
Template: [`templates/CLAUDE.md`](templates/CLAUDE.md)

What makes a brief good:
- **Context the AI can't guess** — hardware limits, who the users are, what already exists
- **Explicit "don't"s** — don't add dependencies, don't change the public API, don't touch `/legacy`
- **Definition of done** — the command that must pass, the output that must appear
- **How to check itself** — test command, lint command, sample input

## 4. Failure log

Where AI went wrong on my projects, and how I caught it. This is the most useful part of the playbook.

| # | Project | What the AI did | How I caught it | Rule I added |
|---|---|---|---|---|
| 1 | _coming soon_ | | | |

Common patterns I watch for:
- **Invented APIs** — functions or flags that don't exist in the library version I use
- **Silent scope creep** — "while I was here I also refactored…"
- **Tests that test nothing** — asserting the mock instead of the behaviour
- **Happy-path only** — works on the sample video, breaks at night / in rain / on a shaky camera
- **Confident numbers** — performance or accuracy claims that were never measured

## 5. Agentic work

When an agent runs many steps on its own:
- Give it a **sandbox**, not production credentials
- Require a **plan checkpoint** before it starts editing
- Cap the scope: one feature, one branch, one PR
- Read the **full diff** at the end, not just the summary it writes about itself

## 6. Evals for AI features

When an LLM is *inside* the product (not just writing the code):
- Keep a small **golden set** of real inputs with expected outputs
- Run it on every prompt or model change, the same way as unit tests
- Track **failure types**, not only a single score

---

Built and maintained by [@northps](https://github.com/northps).
