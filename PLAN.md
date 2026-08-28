# Plan

How we go from current docs to a submitted, working demo. Written for a ~5-hour realistic build budget, with the rest of the ~1 day left for buffer, certification, and submission logistics.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the system design this plan builds, and [AGENTS.md](AGENTS.md) for repo structure and conventions.

## Reality check

5 hours is not enough to build all 6 must-have agents from `ARCHITECTURE.md` well. It's enough to build one thin, working, well-demoed slice. Everything below is scoped to that constraint. Anything cut is listed explicitly — cut on purpose, not by running out of time unexpectedly.

**Guiding rule:** a small system that works end-to-end beats a large system with broken pieces. Judging rewards "Meets Expectations" across every category — a flashy but half-working agent scores worse than a modest one that's solid.

## What we're actually building (the demo slice)

One conversation flow, through the Gemini Enterprise App, that proves the core pitch — *the agent remembers you and adapts*:

1. User: "Hi, I've just been assigned to Project X." → Orchestrator routes to Knowledge Agent, which answers grounded in a small mock knowledge base, with a citation.
2. User: "Quiz me on [tech]." → Quiz Agent generates questions, grades answers, reads current skill state from Profile/Memory first.
3. Profile/Memory already has 2-3 seeded historical results → the quiz visibly adapts (skips a mastered topic, or opens with "welcome back, let's check your React skills again").
4. Dev Plan Agent produces/updates a short study plan based on the new result.

That's the whole demo. Four agents, one story, real memory-driven adaptation.

## In scope (must build)

| # | Component | Minimum bar | Notes |
|---|---|---|---|
| 1 | **Orchestrator Agent** | Detects 2 intents (knowledge question vs. "quiz me"), routes, returns one coherent reply | Keep routing logic dead simple — if/else or basic intent classification is fine |
| 2 | **Knowledge Agent + MCP server** | RAG over a small mock doc set (5-10 short docs), exposed as an MCP tool with a defined JSON schema, answers with citation, declines when ungrounded | The MCP server is not optional — it's an explicit Must in `current state.md` and directly scored under Architecture & Extensibility. Wrapping Knowledge Agent's retrieval as one clean MCP tool (`search_knowledge_base(query) -> {results, sources}`) covers this without extra agents |
| 3 | **Quiz/Assessment Agent** | Generates 5 questions for 1-2 mock tech topics, grades, reads/writes Profile | Hardcode the question bank if generation is unreliable under time pressure — grading + adaptation matters more than novel question generation |
| 4 | **User Profile / Memory Agent** | Stores assessment results, seeded with 2-3 mock historical sessions | Storage = whatever is fastest to wire up (see Data & Storage below) |
| 5 | **Development Plan Agent** | Produces a short plan (3-5 bullet points) from current gaps | Can be a templated response driven by profile data, doesn't need to be fancy |
| 6 | **Mock data set** | Small synthetic project: fake knowledge base docs, fake tech stack, seeded profile history | See Test data section below for exact shape — define this before writing agent code |
| 7 | **Gemini Enterprise App wiring** | The 4-agent flow is actually reachable and demoable through the GE App | Mandatory per hackathon rules — do this early, not last, in case setup has surprises |
| 8 | **Grounding guardrail** | Working refusal path when Knowledge Agent has no relevant match | This one thing is what separates "Medium" from "High" on Agentic Intelligence & Context |

## Explicitly out of scope for the hackathon build

Cut to protect the core loop. Revisit only if the above is done with time to spare.

- **Code/Architecture Agent** (MCP over GitHub/GitLab) — real repo integration is the highest-effort, highest-risk item. Mention it in the deck as designed-but-not-built.
- **Team Intro Agent** — was already a "should," stays cut.
- **Deployment/Monitoring overview** — was already a "should," stays cut.
- **Real scheduler for re-assessment** — architecture supports it conceptually; not built.
- **Terraform/IaC** — deploy manually for the demo, note IaC as a next step in the deck.
- **Memory Bank / Agent Registry / Agent Identity / Agent Gateway evaluation** — no time to evaluate platform-native alternatives. Storage uses a plain JSON file (see Data & storage below), documented honestly in the deck's "Next Steps."
- **High-tier security posture** (Cloud Armor, VPC, audit logging, token rate limiting) — baseline only: no hardcoded secrets, basic auth. Call out the rest as future work.

## Data & storage

**Decided: a JSON file** (`mock_data/seeded_profile.json`, via `profile_store.py`). No in-memory dict, no Firestore, no Memory Bank for the hackathon build — see the decision log. Firestore/Memory Bank stay documented as future upgrades in `ARCHITECTURE.md`, not something to evaluate mid-build.

## Test data (concrete, not "some mock docs")

Define this before writing agent code — vague test data is how build time disappears into bikeshedding mid-sprint. Suggested shape, adjust as needed:

- **Knowledge base**: 6-8 short docs (3-6 sentences each) for one fictional project — e.g. "Project Atlas," a fictional e-commerce platform. Cover: 1 architecture overview, 1-2 tech stack docs, 1 deployment/CI doc, 1 team/org doc, 1-2 "gotcha" docs (things a new hire would ask about). Each doc needs a title/ID to cite.
- **Tech stack for quizzes**: pick exactly 2 topics (e.g. "React" and "PostgreSQL") — matches the knowledge base docs, keeps question-writing bounded.
- **Quiz question bank**: 5 questions per topic, multiple choice, with correct answers and one line of remediation text each. Write these by hand — don't rely on generation being reliable under time pressure.
- **Seeded profile history**: one fictional user (e.g. "Alex"), with 2-3 past assessment records: topic, score, date, 1-2 identified gaps. Make the seeded data deliberately support the demo narrative — e.g. Alex already scored well on topic A (so the agent should skip/lighten it) and poorly on topic B (so the agent should re-test and flag it).
- **One deliberately unanswerable question** for the grounding-refusal test (step 2 of the demo script) — something not covered by any doc, decided in advance so the refusal check isn't improvised live.

Put this in a `mock_data/` folder (or similar) as plain JSON/Markdown, not scattered across code — makes it reusable for both dev and the live demo, and easy for judges to inspect.

## APIs to mock (and what not to bother mocking)

| External dependency | Mock it? | Approach |
|---|---|---|
| GitHub/GitLab API | **N/A for MVP** | Only needed by the Code/Architecture Agent, which is cut. If picked up as a stretch goal, mock repo API responses (fixed JSON) rather than hitting a real repo — avoids rate limits and flaky demo behavior. |
| Org hierarchy / HRIS | **N/A for MVP** | Not used by any in-scope agent. Only relevant if Team Intro Agent is picked up as stretch. |
| Gemini model calls | **Mock in unit tests, real in the demo** | Unit tests for agent logic (routing, grading, refusal threshold) should mock model responses — deterministic, fast, doesn't burn quota. The live demo and any end-to-end quality-gate checks use real model calls, since that's what's actually being judged. |
| Profile/Memory store | **No separate mock needed** | The JSON-file/dict store *is* the mock for hackathon purposes — same implementation for dev and demo, seeded once, not swapped later. |
| Gemini Enterprise App / Agent Engine | **Don't mock — decouple instead** | Can't meaningfully mock the platform you're required to deploy to. Bigger risk: GCP/Agent Engine/GE App access isn't confirmed yet (see Open Questions). Mitigate by keeping agent logic callable through a plain local entry point (script or minimal CLI) independent of ADK hosting, so the team can build and run the quality gates *before* platform access lands, then wire into Agent Engine/GE App last. |

## Tools to use

Pick tools that reduce build time and directly match what's judged — don't spend the 5 hours evaluating options.

| Purpose | Tool | Why |
|---|---|---|
| Agent implementation | **Google ADK** (Python) | Required by the challenge; has ready-made agent/tool scaffolding |
| Tool exposure | **MCP** (Python `mcp` SDK) | Required by the challenge; one small server, one tool, clean schema |
| Model | **Gemini 3.5 Flash** (or equivalent Flash-tier model) | Fast + cheap, good enough for RAG/quiz generation; per decision log, Google models only |
| Hosting | **Agent Engine** | Mandatory target platform |
| End-user surface | **Gemini Enterprise App** | Mandatory UI |
| Storage | **JSON file** | See Data & storage above |
| Secrets | **Secret Manager** or local `.env` (gitignored) for dev | Never hardcode; even a rushed demo shouldn't commit a key |
| Local dev/test | Plain `pytest` for agent logic, manual smoke test for the full flow | No time for a heavy test framework; a few fast unit tests catch obvious breaks before the demo |
| Repo hygiene | `.gitignore`, `.env.example`, pre-commit-style manual secret check before each push | Cheap insurance against an accidental leaked key |

## Quality gates

Checkpoints to pass *before* moving to the next stage — not a full QA process, just enough to avoid discovering a broken demo at hour 4.

1. **After mock data + storage (Sequence steps 2-3):** profile store returns the 2-3 seeded historical sessions correctly. If this doesn't work, nothing downstream can be demoed truthfully.
2. **After Knowledge Agent (step 4):** manually ask 3 questions — one answerable from the mock docs, one clearly not. Confirm citation appears on the first, confirm explicit refusal (not a guess) on the second. This is the single most-scrutinized guardrail — don't skip this check.
3. **After Quiz Agent (step 5):** run one assessment against the seeded profile and confirm the output visibly reflects prior history (different question set or explicit "welcome back" framing). If it doesn't visibly adapt, the core pitch isn't proven — fix this before moving on.
4. **After Dev Plan Agent (step 6):** confirm the plan changes when the profile's gaps change (run it before and after a quiz result, compare output).
5. **After Orchestrator (step 7):** run the full 4-step demo script end-to-end, uninterrupted, at least once before touching the GE App integration.
6. **After GE App wiring (step 8):** run the full demo script again, through the actual GE App UI, not just locally. Things that work locally can break in the hosted UI — this must be caught before recording.
7. **Before recording the demo video:** run the full script live, twice, back to back. If it fails once, don't record yet.
8. **Before submission:** scan the repo for secrets (manual check), confirm README/ARCHITECTURE match what was actually built, confirm no broken links in docs.

If a gate fails and there's no time to fix it, cut scope rather than ship a broken piece — a smaller working demo beats a bigger broken one.

## Deployment documentation

One short `DEPLOYMENT.md` at the repo root, written as you go, not reconstructed after the fact:

- **Local setup**: how to run the agents locally (env vars needed, how to seed mock data, how to start each service).
- **Cloud deployment**: the actual steps taken to get this running on Agent Engine — commands run, not an idealized version. If deployment was partly manual, say so plainly rather than implying full IaC.
- **Environment variables**: list of what's needed (`.env.example` should match this exactly).
- **Known limitations**: anything that only works in the demo environment (e.g. hardcoded mock data path) — better to state this than have a judge discover it.

Keep it short. A `DEPLOYMENT.md` that's accurate and half a page is better than one that's aspirational and wrong.

## Sequence (suggested order, not fixed hours)

Given uncertain team availability, this is ordered by dependency and risk, not by clock time:

1. **Get GCP + Agent Engine + GE App access sorted first.** Assign one person to chase this immediately, in parallel with everything else — but don't let it block the rest: build agent logic behind a plain local entry point (script/CLI) so steps 2-6 can proceed and pass their quality gates before platform access lands.
2. **Build the mock data set** (knowledge docs, tech topics, seeded profile history) — small, fast, and everything else depends on it. Use the shape defined in Test data above.
3. **Build Profile/Memory storage** with the seeded mock history in place. *(Quality gate 1)*
4. **Build Knowledge Agent + wrap it as an MCP tool** against the mock docs, including the refusal path. *(Quality gate 2)*
5. **Build Quiz Agent**, wired to read/write Profile. *(Quality gate 3)*
6. **Build Dev Plan Agent**, wired to read Profile. *(Quality gate 4)*
7. **Build Orchestrator** last — once the specialists exist, routing to them is the easy part. *(Quality gate 5)*
8. **Wire into Gemini Enterprise App.** *(Quality gate 6)*
9. **Rehearse the demo flow end-to-end, live**, at least twice before recording. *(Quality gate 7)*
10. **Record video, assemble deck, write `DEPLOYMENT.md`** — treat this as equally important as the code, not an afterthought. *(Quality gate 8 before final submission)*

## Certification

Get every team member started on Gemini Enterprise certification as early as possible, in parallel with setup/build — it's 20% of the score and doesn't compete with build time if done concurrently by people not actively coding at that moment.

## Documentation to produce alongside the build

Keep these updated as you go, not written retroactively at the end:

- `README.md` — already drafted, update Status/Team sections as things firm up.
- `ARCHITECTURE.md` — already drafted; update to mark which agents actually got built vs. designed-only, once known.
- `DEPLOYMENT.md` — new, see Deployment documentation above.
- Decision log (internal, not shipped in the repo) — log storage choice, any scope changes made mid-build, anything cut under time pressure.
- Presentation deck and demo video — see the hackathon's submission guide for requirements.

## Submission checklist (final hours)

- [ ] All team members registered for Gemini certification (ideally completed)
- [ ] Repo pushed, README/ARCHITECTURE reflect what was actually built
- [ ] No secrets committed (`.env.example` only, real `.env` gitignored)
- [ ] Demo video recorded (≤5 min), uploaded to SharePoint, permissions set to "Everyone at EPAM"
- [ ] Presentation deck (≤10 slides, PDF) uploaded to Garage
- [ ] Files named `[TeamName]_[ProjectNumber]`
- [ ] Project status set to "Complete" in Garage
- [ ] Submitted before Aug 31, 06:00 CEST

## Open questions for the team

- Who's chasing GCP/Agent Engine/GE App access, and when do we expect confirmation?
- Who owns deck + video vs. who owns code, once the full team is confirmed?
