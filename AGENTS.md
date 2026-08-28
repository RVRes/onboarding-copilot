# Agent Instructions

This file tells any AI coding agent (and human contributors) how to work in this repo.

## Writing style

All text you write — docs, README, comments, commit messages, decision log entries — should be clean, concise, and human. Short sentences. No filler, no repeated restatements, no marketing tone or unnecessary superlatives. If a sentence doesn't add information, cut it.

## Decision log

Every meaningful decision (architecture choice, scope cut, tech pick, naming convention) goes in the team's internal decision log. Add entries automatically as decisions are made — don't wait to be asked, and don't ask for confirmation first. Newest entry at the top. Each entry: what we decided, why, what it rules out.

## Project structure

- `README.md` — project overview, problem, solution, features.
- `ARCHITECTURE.md` — system design, agent breakdown, diagrams.
- `PLAN.md` — build plan and sequencing for the hackathon scope.

The repo root holds only project-facing files: docs meant for judges/contributors, source code, config. Internal working notes (decision log, inbound reference docs) are kept outside the repo and are not part of this project structure.

## Repository Structure

What's actually in the repo, scoped to the hackathon build in [`PLAN.md`](PLAN.md). Agents live behind a plain Python entry point first (`local_runner.py`), independent of ADK hosting — this lets the team build and test locally before Agent Engine/GE App access is confirmed, then wire in last.

```
.
├── AGENTS.md                  # this file — repo conventions and structure
├── ARCHITECTURE.md            # system design, agent breakdown, diagrams
├── README.md                  # project overview
├── DEPLOYMENT.md              # local + cloud deploy steps
├── .env.example                # required env vars, no real values
├── .gitignore
├── pyproject.toml              # or requirements.txt
│
├── mock_data/                  # test data, see PLAN.md "Test data"
│   ├── knowledge_base/          # 6-8 short docs, one per file, with titles for citation
│   ├── quiz_bank.json           # hand-written questions per topic
│   └── seeded_profile.json      # fictional user + 2-3 historical assessment records
│
├── src/
│   └── onboarding_copilot/
│       ├── orchestrator.py      # intent routing, session/user context
│       ├── agents/
│       │   ├── knowledge_agent.py    # RAG + citations + refusal
│       │   ├── quiz_agent.py         # generate/grade, reads Profile
│       │   └── dev_plan_agent.py     # plan from Profile gaps
│       ├── mcp_servers/
│       │   └── knowledge_base_server.py   # exposes search_knowledge_base tool
│       ├── memory/
│       │   └── profile_store.py      # JSON/Firestore-backed, see decision log
│       └── local_runner.py      # CLI/script entry point for local dev + demo rehearsal
│
├── tests/
│   ├── test_knowledge_agent.py  # includes the grounding-refusal check
│   ├── test_quiz_agent.py       # includes the adaptation-on-history check
│   └── test_orchestrator.py
│
└── deploy/
    └── agent_engine/            # deployment config/scripts for Agent Engine + GE App
```

Not scaffolded yet: `agents/code_architecture_agent.py`, `agents/team_intro_agent.py` — cut for the hackathon build, see [`PLAN.md`](PLAN.md) for what's cut and why. Add them here if picked up as stretch goals.

## Before making changes

- Check the team's internal decision log first if unsure why something is the way it is — the reasoning is probably already recorded there.
- If you're about to make a call that future contributors would want to know the "why" behind, log it.

## Hackathon context

We're building in Stream 2 (Custom Agent Challenge — ADK, MCP, Agent Engine) of the Gemini Global Enterprise Hackathon. Constraints affecting technical decisions (security posture, certification, submission format) come from the hackathon's rules and judging criteria.
