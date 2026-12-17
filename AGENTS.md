# AGENTS.md

Serverless solar-farm operations platform on AWS: ingests live AEMO NEMWeb output, scores
each farm against the weather, and answers questions through a tool-calling copilot, RAG
over `src/solarops/knowledge/`, a REST API and an MCP server.

## Before you start

Restate the task in your own words: the goal, the expected output, what is out of scope, and
open questions. Wait for confirmation if anything is unclear.

## Commands

```bash
pip install -r requirements-dev.txt
ruff check .
PYTHONPATH=src python -m solarops.evals --min-accuracy 1.0        # copilot routing gate
PYTHONPATH=src python -m solarops.rag.evaluate --min-hit-at-3 0.9 # retrieval gate
pytest -v          # Postgres tests need TEST_DATABASE_URL (see .github/workflows/ci.yml)
cfn-lint template.yaml infra/bootstrap.yaml
```

## Done means

- Every command above passes. CI runs the same gates, so a red CI is not done.
- New copilot behaviour gets a case in `evals/golden.json`; new knowledge gets a case in
  `evals/retrieval.json`. Never lower a gate threshold to make it pass.
- Check the behaviour you changed, not just the build: run the CLI or API against a sample
  and show the output.
- Report what passed, what failed and what you did not test.

## Conventions

- SQL schema changes go in a new numbered file in `src/solarops/sql/`; never edit an old one.
- Keep the stack under the US$5/month AWS budget. Flag anything that adds always-on cost.

## Needs a human

Deploys (`deploy.yml`, `infra/`), IAM, database migrations and anything that spends money.
Open a pull request; do not merge it yourself.
