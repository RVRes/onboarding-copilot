# Onboarding Copilot

A persistent AI companion that helps engineers ramp up on a new project fast — and keeps growing with them afterward.

> Gemini Global Enterprise Hackathon 2026 — Stream 2: Custom Agent Challenge (High-Code & MCP)

## The Problem

New hires and engineers rotating onto a project lose days to weeks navigating scattered onboarding material — org charts, wikis, source code, deployment docs, and knowledge that only lives in people's heads. Mandatory security/compliance training doesn't cover any of this project-specific context.

It doesn't stop at day one, either. Once "official" onboarding ends, there's no structured way to track an engineer's actual skill growth, no adaptive guidance on what to learn next, and no record connecting early skill gaps to later development. Managers rely on informal, inconsistent check-ins.

## The Solution

Onboarding Copilot is not a one-time onboarding bot — it's a companion agent that stays with an engineer for the life of a project. It:

- **Onboards conversationally** — "Hi, I've just been assigned to Project X" — grounding every answer in the project's real knowledge base, codebase, and org data.
- **Assesses skills periodically**, not just on day one, generating quizzes per technology in the stack and tracking real proficiency over time.
- **Remembers the engineer** — a persistent profile of assessment results, identified gaps, and progress, so guidance adapts instead of treating every conversation like day one.
- **Builds a personalized development plan** — study material, stretch tasks, mentoring suggestions — and revises it as skills evolve.
- **Stays available** as a knowledge companion for architecture, deployment/ops practices, and team context.

It explicitly **supplements, never replaces**, mandatory security/compliance training and formal performance reviews.

## Who It's For

New hires and engineers transferring between client projects — and the same engineers throughout their time on that project.

## Key Features

| Priority | Agent | What it does |
|---|---|---|
| Must | **Orchestrator** | Conversational entry point; routes intent; keeps session/user context |
| Must | **Knowledge Agent** | RAG over project docs/wiki, with citations |
| Must | **Code/Architecture Agent** | MCP server over GitHub/GitLab; auto-generates tech stack & architecture summary |
| Must | **Quiz/Assessment Agent** | Generates 5–10 questions per topic, grades answers, links remediation material |
| Must | **User Profile / Memory Agent** | Persistent record of assessment results & skill state (Firestore-backed) |
| Must | **Development Plan Agent** | Generates and updates a personalized study/task plan from profile + gaps |
| Should | **Team Intro Agent** | Light team bios generated from commit/PR history |
| Should | **Deployment/Monitoring overview** | Surfaces CR ticket templates, deploy doc structure |
| Should | **Periodic re-assessment trigger** | e.g. "It's been 4 weeks since your last React check-in — want a refresher?" |

See [ARCHITECTURE.md](ARCHITECTURE.md) for how these agents fit together.

## Tech Stack

- **Google ADK** — agent implementation
- **MCP servers** — tool interfaces (GitHub/GitLab, knowledge base)
- **Gemini Enterprise Agent Platform** (Agent Engine) — hosting/runtime on GCP
- **Gemini Enterprise App** — mandatory end-user UI
- **Memory Bank** (or Firestore as fallback) — persistent user profile / memory store
- **Gemini models only** (e.g. gemini-3.5-flash) — no third-party models, per hackathon rules

## Why Now / Why AI

Gemini Enterprise + ADK + MCP make it possible to ground an agent in live project data (code, docs, org structure) and maintain a persistent, evolving picture of an individual engineer's proficiency — turning onboarding from a one-time event into a continuous, adaptive companion.

## Success Metrics (Hackathon Demo)

- Orchestrator + specialist agents working end-to-end on real (or realistic mock) project data.
- A working MCP server with a clean, reusable tool schema.
- Visible guardrails against hallucination: grounding, citations, refusal-to-answer when ungrounded.
- The lifecycle loop: seed a mock profile with 2–3 historical assessment sessions, then show the agent adapting quiz difficulty and study plan based on that history.

Illustrative business KPIs for the deck: time-to-first-meaningful-commit, senior engineer mentoring hours saved, self-assessment pass rate, re-assessment score improvement over time.

## Non-Goals

- Not a replacement for mandatory security/compliance training.
- Not a replacement for formal performance reviews.

## Status

🚧 Just kicked off — architecture and scope defined, build in progress. See [ARCHITECTURE.md](ARCHITECTURE.md) for current design and open questions.

## Team

_TBD — names, roles, Gemini certification status._

## Links

- [Hackathon home](https://wearecommunity.io/events/gemini-global-enterprise-hackathon)
- [Judging criteria](https://wearecommunity.io/events/gemini-global-enterprise-hackathon/judging-criteria)
- [Timeline](https://wearecommunity.io/events/gemini-global-enterprise-hackathon/timeline)
