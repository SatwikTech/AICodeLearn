# E-Commerce Order Fulfillment Platform

## Project Overview
Build an E-Commerce Order Fulfillment Platform using AI-assisted engineering.

### Technology Stack
- Frontend: React + Vite
- Backend: Python + FastAPI
- Database: PostgreSQL
- Backend Testing: Pytest
- UI and E2E Testing: Playwright

## Engineering Operating Model

This project follows an AI-Native Engineering model.

The human engineer acts as:
- Architect
- Specification author
- AI agent supervisor
- Guardrail and workflow configurator
- Quality gatekeeper
- Merge Request reviewer

Claude Code agents are responsible for implementing application code, tests, and database migrations.

## Mandatory Instructions

1. Read and follow `.claude/rules/development-governance.md` before performing development work.
2. Read the relevant application specifications under `docs/specifications/` before implementation.
3. Never generate implementation that contradicts approved specifications.
4. Use synthetic data exclusively.
5. Work on feature branches. Never commit directly to `main`.
6. Generate production code, tests, and migrations through Claude Code agents.
7. Do not commit or push unless explicitly authorized.
8. Explain implementation decisions and report files created or modified.
9. Run appropriate tests and report their results before requesting review.
10. Ask for human approval when a specification is missing, ambiguous, or requires a change.

## Development Workflow

1. Understand the task and relevant specifications.
2. Identify the appropriate agent or agents.
3. Plan the implementation.
4. Generate the implementation through agents.
5. Execute tests and quality checks.
6. Report results and outstanding issues.
7. Prepare changes for human review through a GitLab Merge Request.

## Project Documentation

- Application specifications: `docs/specifications/`
- Agent definitions: `.claude/agents/`
- Agent skills: `.claude/skills/`
- Agent hooks: `.claude/hooks/`
- Governance rules: `.claude/rules/`
