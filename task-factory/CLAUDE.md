# Innodata AI Hackathon — Track 1: Coding Task Factory

Build an **automated pipeline** that reads a local clone of ONE starter repo at a chosen commit and produces **5 distinct, validated feature-development task packages** in Harbor 0.25.x format. Deadline: 6 Dec 2026, 11:55 PM IST. Full plan: `PLAN.md`.

## Hard rules (check every design choice against these)

- Starter repo: exactly one of `pallets/click` (chosen, Python/pytest), `colinhacks/zod`, `open-source-parsers/jsoncpp`.
- **FORBIDDEN stack: Django, Flask, FastAPI, React, Java, Kotlin.** Never use them, even for a demo/report UI. The pipeline is a plain Python CLI; the report is static HTML.
- Tasks are **new features / behaviour changes only. NO bug fixes.** Never start from a modified repo. Start commit = real release tag where build + all existing tests pass; full **40-char hash** in `task.toml` `base_commit`. The feature must **not exist upstream**.
- No tests needing external network or real credentials. No vulnerability/malware tasks.
- 5 tasks must differ in behaviour, rules or interactions; rewording/renaming is not variation.
- Package: `instruction.md` (the ONLY thing the evaluated AI sees; no test names, no solution code), `solution/` (patch + `solve.sh`), `tests/` (`test.sh`, feature tests, `fail_to_pass.json`, `pass_to_pass.json`), `environment/Dockerfile` (repo at base commit), `task.toml`.
- Reward: any regression fails → 0.0; all feature tests pass → 1.0; else fraction of feature tests passing.
- **Hard gates per task:** `harbor run -p <task_dir> -a nop -k 1 -o <out_dir> --no-delete -y` → 0.0 and `-a oracle` → 1.0.
- Every generated task runs with the repo's own language, dependencies and test runner. Harbor `0.25.*`, Docker must be running.
- Declare every model/tool used in the technical doc. API keys only in environment variables, never committed.

## Priorities (judging)

1. Implementation & repeatability — automated reliability beats manual fixes; judges re-run in a standard Docker env (pin versions, LLM record/replay, one command).
2. Validity & evidence — nop/oracle logs, flakiness ×3, mutation testing (strongly recommended), failure cases.
3. Task quality & novelty — realistic features, clear requirements, meaningful variation.

## Working agreement

- No hand-edited task outputs; fix the generator and re-run.
- Update `docs/TECHNICAL.md` as decisions are made; keep evidence under `evidence/`.
