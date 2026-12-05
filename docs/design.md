# Design

This is the working design for backend-agent-env. It will change as the first tasks are built.

## Goals

- Realistic backend tasks that an agent can attempt in a few minutes.
- A grader that is hard to game.
- Cheap to run: one machine with Docker for the environment; a rented GPU only for open models and fine-tuning.
- Usable from any agent, and publishable on Prime Intellect's Environments Hub.

## Task format

One folder per task:

```
tasks/<task-id>/
  issue.md          # what the agent sees
  break.patch       # applied to a base repo commit to create the bug
  hidden_tests/     # never visible to the agent
  solution.patch    # reference fix
  meta.yaml         # base repo, difficulty, tags, time limit, split (train/test)
```

Every task is checked twice before it counts: the broken repo fails the hidden tests, and the broken repo with `solution.patch` applied passes them.

## Sandbox

- A fresh Docker container per attempt: the app plus PostgreSQL, started with docker-compose.
- No network access from inside the sandbox.
- CPU, memory and wall-clock limits per attempt.
- Reset by throwing the container away, never by cleaning it.

## Agent tools

| Tool | Does |
|---|---|
| `bash(cmd)` | Runs a shell command in the repo, returns output (truncated) and exit code |
| `read_file(path)` | Returns a file's contents |
| `edit_file(path, old, new)` | Replaces one exact string in a file |
| `run_tests(selector?)` | Runs the visible test suite |
| `submit()` | Ends the attempt and triggers grading |

## Grader

1. Diff the repo against the starting state; any change under a test directory fails the attempt.
2. Copy the hidden tests in.
3. Run hidden tests and the existing tests.
4. Reward is 1 only if both pass, otherwise 0.
5. Log steps, tool calls, tokens, wall time and the final diff as JSONL.

Partial credit is left out on purpose for v0: a binary reward is easier to trust.

## Base repos

2–3 small services written from scratch for this project (no third-party or employer code), for example a dealer inventory and leads API. Tasks are made by breaking working code, the method SWE-smith uses: remove a validation, add an N+1 query, drop an index, break timezone handling.

## Train/test split

At least 15 tasks are held out and never used for training. The held-out set is the only one used to report fine-tuning results.

## Starter tasks (v0 picks 10)

1. Endpoint returns 500 on a missing query param → return 422 with a clear message
2. List endpoint has no pagination → add limit/offset with stable ordering
3. N+1 query in the leads endpoint → fix with a join or eager load (grader counts queries)
4. Slow vehicle search by make/model → add the right index through a migration
5. Alembic migration: add a nullable column and backfill existing rows
6. Expired JWT still accepted → enforce expiry
7. Client retry creates a duplicate lead → add an idempotency key
8. Timestamps stored without a timezone → store UTC, return ISO 8601 with the offset
9. Flaky external API call → retry with exponential backoff (tests mock the failures)
10. CSV import loads the whole file into memory → stream it in batches
11. Price filter off by one (`<=` vs `<`)
12. Soft-deleted rows leak into list results
13. Race condition on a stock count update → transaction with a row lock
14. Pydantic v1-style validators break on v2 → migrate them
15. Add rate limiting to the public endpoint

## Open questions

- Partial credit for tasks with several hidden tests?
- How strict should the time limit be per task?
- Verifiers wrapper first, or an OpenEnv adapter too?
