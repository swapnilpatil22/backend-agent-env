# backend-agent-env

An open RL environment where coding agents fix realistic backend bugs in a FastAPI + PostgreSQL service, inside a Docker sandbox, scored by hidden tests.

> **Status: early.** The design is in [`docs/design.md`](docs/design.md). Code lands over the coming weeks, and I post progress on [LinkedIn](https://www.linkedin.com/in/swapnil-patil-2205).

## Why

Coding agents are trained and evaluated in environments: a task, a sandbox to work in, and a grader that decides whether the work is right. Most public coding environments are built from bugs in open-source libraries. This one targets everyday backend work: APIs, migrations, query performance, auth and data bugs.

## How it works

1. **Task:** a repo with a bug or a feature request, plus an issue written like a real ticket.
2. **Sandbox:** a fresh Docker container per attempt (app + Postgres), with no internet and CPU, memory and time limits.
3. **Tools for the agent:** `bash`, `read_file`, `edit_file`, `run_tests`, `submit`.
4. **Grader:** hidden tests pass and the existing tests still pass = reward 1, otherwise 0. Steps, tool calls, tokens and time are logged for every run.
5. **Anti-cheat:** hidden tests are copied in only at grading time, and any edit to a test file fails the attempt.

## Roadmap

- [ ] Sandbox runner and agent tools
- [ ] Grader with anti-cheat checks
- [ ] 10 verified tasks (v0)
- [ ] 50 tasks with a train/test split
- [ ] Baseline leaderboard: API models and small open models
- [ ] Fine-tune a small open model on successful runs; report before/after on held-out tasks
- [ ] Wrapper for Prime Intellect's [verifiers](https://github.com/PrimeIntellect-ai/verifiers), so it can be published on the Environments Hub

## Planned layout

```
backend-agent-env/
  env/             # sandbox runner, tools, grader
  tasks/           # one folder per task
  base_repos/      # small realistic services, written from scratch
  agents/          # baseline agent configs
  verifiers_env/   # wrapper for the Environments Hub
  train/           # data prep and LoRA SFT scripts
  results/         # leaderboards and charts
  docs/design.md
```

## Prior art

Built on ideas from [SWE-bench](https://github.com/SWE-bench/SWE-bench), [SWE-smith](https://github.com/SWE-bench/SWE-smith), [Terminal-Bench](https://github.com/harbor-framework/terminal-bench-2) and [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent).
