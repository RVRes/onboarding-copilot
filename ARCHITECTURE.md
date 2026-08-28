# Architecture

How Onboarding Copilot is put together: the agents, how they talk to each other, where data lives, and the guardrails that keep it grounded and safe. This is a living document — the hackathon build will simplify parts of it for the 36-hour window, called out below.

## Design Principles

1. **Grounded over clever.** Every answer that claims a fact about a project, person, or codebase must be traceable to a source (doc, code, org record). If it can't be grounded, the agent says so instead of guessing.
2. **One agent, one job.** Each specialist agent has a narrow, well-defined responsibility and a limited tool scope — easier to reason about, test, and secure.
3. **Memory is a first-class citizen.** The whole value proposition (adaptive, continuous companion vs. one-shot chatbot) depends on persistent state surviving across sessions.
4. **MCP as the integration boundary.** Anything that touches an external system (source control, knowledge base, org data) is exposed as an MCP tool with a clean schema — not baked into agent prompts.
5. **Gemini Enterprise App is the only UI.** All agent capability must be consumable through it; no side-channel UI is the "real" product.

## High-Level Diagram

```mermaid
flowchart TD
    UI["Gemini Enterprise App (UI)"] --> ORCH["Orchestrator Agent<br/>intent routing · session & user context"]

    ORCH --> KA["Knowledge Agent<br/>RAG + citations"]
    ORCH --> CA["Code/Architecture Agent<br/>repo → tech stack summary"]
    ORCH --> QA["Quiz / Assessment Agent<br/>quiz, grade, remediation"]
    ORCH --> DPA["Development Plan Agent<br/>study/task plan"]
    ORCH --> TIA["Team Intro Agent<br/>bios from commits/PRs"]

    KA --> MCPKB[("MCP Server<br/>Knowledge base / RAG")]
    CA --> MCPGIT[("MCP Server<br/>GitHub / GitLab")]
    TIA --> MCPGIT

    QA <--> PROFILE[("User Profile / Memory Agent<br/>Firestore-backed")]
    DPA <--> PROFILE

    classDef ui fill:#e8f0fe,stroke:#4285f4,color:#1a1a1a;
    classDef orch fill:#fff3cd,stroke:#f4b400,color:#1a1a1a;
    classDef agent fill:#e6f4ea,stroke:#34a853,color:#1a1a1a;
    classDef mcp fill:#fce8e6,stroke:#ea4335,color:#1a1a1a;
    classDef memory fill:#f3e8fd,stroke:#a142f4,color:#1a1a1a;

    class UI ui;
    class ORCH orch;
    class KA,CA,QA,DPA,TIA agent;
    class MCPKB,MCPGIT mcp;
    class PROFILE memory;
```

All agents are implemented with **Google ADK** and deployed to **Agent Engine**. External systems (source control, knowledge base) are reached exclusively through **MCP servers**.

## Agents

### Orchestrator Agent
The single conversational entry point. Responsible for:
- Detecting intent ("I've just joined Project X" → onboarding flow; "quiz me on React" → assessment flow).
- Loading session and user context (who is this, what project, what's their current profile state).
- Routing to the right specialist agent(s) and composing their responses into one coherent reply.

*Does not* answer domain questions itself — it delegates. This keeps it simple and testable.

### Knowledge Agent
RAG over the project's knowledge base (wiki/Confluence-style docs). Every response includes citations back to source documents. If nothing relevant is retrieved above a confidence threshold, it explicitly declines to answer rather than fabricating an answer — this is the primary anti-hallucination guardrail for factual/project-context questions.

### Code/Architecture Agent
Talks to source control via an MCP server (GitHub/GitLab). Generates:
- Tech stack summary (languages, frameworks, key dependencies).
- Architecture overview (UI → backend → DB layering, key services).
- Dev tooling and standards in use, inferred from repo structure/config.

### Quiz / Assessment Agent
Generates 5–10 questions per technology in the project's stack, grades answers, and links remediation study material for anything missed. Reads current skill state from the Profile Agent to calibrate difficulty (harder questions for topics where the engineer already scored well; refresher questions for stale topics).

### User Profile / Memory Agent
The persistent backbone of the "companion, not chatbot" pitch. Stores, per engineer per project:
- Assessment history (topic, score, date).
- Identified skill gaps.
- Progress over time.

Long-term design target is **Firestore** (or Memory Bank, see platform-native services below). For the hackathon build, backed by a plain **JSON file** (see decision log) — seeded with 2–3 mock historical assessment sessions so we can demonstrate adaptive behavior without needing weeks of real usage.

### Development Plan Agent
Reads the profile's current gaps and (where available) role/career goals, and produces a personalized plan: study material, stretch tasks, mentoring suggestions. Regenerates/adjusts the plan whenever a new assessment result comes in.

### Team Intro Agent *(should-have)*
Generates light, human bios from commit/PR history ("Sergei mainly worked on UI, Oleksandr did a lot of security work") to help a new hire quickly understand who's who. Nice-to-have for the "delight" factor, not core to the assessment/memory loop.

### Deployment/Monitoring Overview *(should-have)*
Surfaces how the project is deployed and monitored, typical change-request ticket structure, and deployment doc structure — pulled from existing docs rather than a dedicated agent.

## Data & Grounding Sources

| Source | Used by | Access method |
|---|---|---|
| Org hierarchy | Orchestrator, Team Intro | MCP tool (org data) |
| Project knowledge base / wiki | Knowledge Agent | MCP tool (RAG retrieval) |
| Project source code (GitHub/GitLab) | Code/Architecture, Team Intro | MCP server |
| User profile / assessment history | Profile Agent, Quiz, Dev Plan | JSON file (hackathon build); Firestore (design target) |

## Guardrails Against Hallucination

- **Grounding-first responses**: the Knowledge Agent only answers when retrieval returns relevant context; otherwise it says it doesn't have grounded information.
- **Citations**: every knowledge-grounded answer references its source document(s).
- **Scoped tools**: each agent only has access to the MCP tools it actually needs (least privilege at the tool level, not just IAM level).
- **Human escalation path**: when the agent can't answer confidently, it points to a person/channel rather than guessing.

## Memory & Continuity Loop (the "companion" proof point)

This is the core architectural bet we need to prove live during the demo:

1. Seed a mock user profile with 2–3 simulated historical assessment sessions.
2. Run a new assessment — show the Quiz Agent picking difficulty/topics based on that history (e.g. skip what they've already mastered, refresh what's gone stale).
3. Show the Development Plan Agent updating its recommendations based on the new result.

True long-term persistence (e.g. scheduled re-assessment nudges, months of real history) isn't fully built in 36 hours — the goal is to prove the *architecture supports it*, not to fully implement the scheduler.

## Deployment Model

- Agents built with **Google ADK**, deployed to **Agent Engine** on GCP.
- Exposed to end users exclusively through the **Gemini Enterprise App**.
- MCP servers run as separate deployable services with defined tool schemas (JSON schema per tool), independent of any one agent — reusable across agents and, ideally, across projects.
- Models are Google first-party only (Gemini family) — no third-party models anywhere in the pipeline, per hackathon rules.
- Infrastructure provisioned via IaC (Terraform), not manual console setup.

See [`AGENTS.md`](AGENTS.md) for the repository/code structure.

### Platform-native services to use instead of building custom

The Gemini Enterprise Agent Platform provides several capabilities that overlap with things we'd otherwise build ourselves. Default to the platform version; only build custom if it doesn't fit:

| Need | Platform service | Custom fallback |
|---|---|---|
| Persistent user profile/memory | **Memory Bank** | Firestore, or a plain JSON file for the hackathon build (see decision log) |
| Agent discovery/routing config | **Agent Registry** | Hand-rolled config |
| Per-agent auth/identity | **Agent Identity** | Shared service account |
| API gateway in front of agents | **Agent Gateway** | Custom ingress |
| Grounding/quality evaluation | **Evaluation services** | Custom test harness |
| Model access | **Model Garden** (Gemini models only) | N/A |

## Security & Governance Notes

- No secrets in code or prompts — configuration and credentials via Secret Manager (local dev: `.env`, gitignored).
- Standard GCP IAM roles, least-privilege per agent/service.
- Each MCP tool call is scoped to what that agent needs (e.g. Code/Architecture Agent gets read access to repos, not write).
- Audit logging on profile reads/writes (assessment history is sensitive per-employee data) — post-hackathon, see `PLAN.md` for what's cut from the hackathon build.
- Deployed via Cloud Run at minimum; Cloud Armor, VPC controls, and granular auth are stretch goals if time allows.

## Open Questions / Risks

- **Knowledge base source for the demo**: real project wiki vs. realistic mock corpus — mock is safer for a live demo, but weakens the "grounded in real data" story. Decision needed early.
- **Scope cut risk**: Team Intro Agent and the Deployment/Monitoring overview are marked "should," not "must" — first things to drop if time runs short.
- **Re-assessment trigger**: demoed via manual trigger rather than a real scheduler for the hackathon; needs to be clearly framed as "architecture supports it" rather than claimed as fully built.

## Next Steps (Post-Hackathon, "enterprise-ready")

- Real scheduler for periodic re-assessment nudges.
- Broader org-hierarchy and HRIS integration beyond MCP mock data.
- Multi-project support per engineer (profile portability across project rotations).
- Formal evaluation harness for the Knowledge Agent's grounding accuracy.
- Evaluate Memory Bank vs. Firestore for the profile store, and migrate off the hackathon-build JSON file.
