# Exam guide map — partner path (25 activities, ~60.5 h)

Source: `partner-path-inventory.md`.
Note: the extract's own summary says 19 courses / 3 labs / 4 skill badges,
but the table actually lists **17 courses, 3 labs, 5 skill badges = 25**.

Official exam ability areas (cloud.google.com/learn/certification/agentic-architect):
- A. Build agents using low-code tools
- B. Use coding agents for application development
- C. Develop custom agents
- D. Evaluate and deploy agentic workflows
- E. Secure and govern agentic workflows

| # | Activity | Type | Time | Domain | Revision priority |
|---|----------|------|------|--------|-------------------|
| 1 | Build a Certification Study Guide: PAA Exam Prep | Course | 0.5 h | meta | P2 — use its Gemini Notebook method |
| 2 | Understand Google Cloud Agents | Course | 8 h | A, C | P0 — broadest foundation |
| 3 | Agentic Strategy: Discover, Design, and Prototype | Course | 3 h | A, C | P1 — transformation framework, value quantification |
| 4 | Optimize Agent Behavior | Course | 1 h | C | P0 — instructions, model selection, planning, structured outputs |
| 5 | Agentic Engineering: Build and Ship | Course | 2.75 h | B, D | P1 — six-step lifecycle |
| 6 | Accelerate Agent Development with Antigravity and Agents CLI | Course | 1 h | B, C | P0 — ADK + Antigravity + Agents CLI |
| 7 | Build Agent Skills with Google | Course | 2.25 h | C | P0 — skills lifecycle, scaling/sharing |
| 8 | Use Skills with ADK Agents | Lab | 1.5 h | C | P1 — lab runbook |
| 9 | Develop and Validate Agents with Google Antigravity | Course | 1.75 h | B, C | P0 — MCP server integration, declarative skills |
| 10 | Engineer AI Agents with ADK | Skill badge | 1.75 h | C | P1 — challenge-lab runbook |
| 11 | Build AI Agents with Enterprise Databases | Course | 4 h | C, E | P0 — MCP Toolbox for Databases, secure tools, embeddings |
| 12 | Deploy Multi-Agent Systems with Gemini Enterprise Agent Platform | Course | 6 h | C, D | P0 — parent/child agents, flows |
| 13 | Build with the Managed Agents API on Gemini Platform | Course | 1.5 h | C, D | P0 — managed sandboxes, infra-first vs code-first |
| 14 | Build, Run, and Harden Agents with Managed Agents API | Lab | 1 h | D, E | P1 — lab runbook, hardening pattern |
| 15 | Evaluate Generative and Agentic Systems | Course | 3 h | D | P0 — eval frameworks, guardrails, business outcomes |
| 16 | Hill Climb Generative and Agentic Systems | Course | 3.25 h | D | P0 — baselines, quality/latency/cost trade-offs |
| 17 | AgentOps: Operationalize AI Agents on Google Cloud | Course | 5 h | D, E | P0 — observability, CI/CD quality gates, securing infra |
| 18 | Build Agents with Code Execution in Gemini for Business | Course | 1.25 h | C, E | P1 — sandbox security boundary |
| 19 | Secure Agent Tools with Agent Identity and Auth Manager | Lab | 1.5 h | E | P0 — lab runbook, Agent Engine + Cloud Run + Auth Connectors |
| 20 | Model Armor: Securing AI Deployments | Course | 2.5 h | E | P0 — LLM risks, Model Armor features |
| 21 | Manage and Audit Agent Access in Gemini Enterprise | Course | 1.25 h | E | P0 — SPIFFE Agent Identity, access failures |
| 22 | Accelerate Development with Antigravity | Skill badge | 1.75 h | B | P1 — challenge-lab runbook |
| 23 | Deploy Gemini with Workspace Data Sources and Model Armor | Skill badge | 1.5 h | A, E | P1 — grounding + compliance scenario |
| 24 | Govern Agent Access with Gemini Platform | Skill badge | 2 h | E | P1 — BigQuery agent, Agent Runtime scenario |
| 25 | Evaluate and Improve ADK Agents | Skill badge | 1.5 h | D | P0 — ADK eval tools, hill climbing in practice |

## Extraction order (sprint)
1. P0 courses first — they carry the architect decision content
   (2, 12, 17, 11, 15, 16, 4, 6, 7, 9, 13, 20, 21).
2. Lab/badge runbooks next (19, 25, 8, 14, 10, 22, 23, 24) —
   these double as Part 2 hands-on lab preparation.
3. P1/P2 courses last (3, 5, 18, 1).

## Open questions
- Partner-only delta: partner #22–25 (all skill
  badges). Public #1–21 match partner #1–21. See public-path-inventory.md.
- #9 outline is entitlement-gated on the public path.
- Exam-guide cross-check: see 00b-exam-guide-gap-check.md
  (official weights: S3 33% + S4 22% = ~55%; verify-during-extraction list).

## Official exam section weights (official exam guide PDF)
- Section 1 Low-code agents: ~13%
- Section 2 Coding agents: ~17%
- Section 3 Custom agents: ~33%  <- biggest; ADK, model selection,
  sessions/memory, RAG/vector retrieval, MCP/A2A orchestration
- Section 4 Evaluate & deploy: ~22% — golden datasets, eval tooling
  (ADK evalset, Gen AI evaluation service, autoraters), runtime choice
  (Agent Runtime vs Cloud Run vs GKE), troubleshooting drift/loops/latency
- Section 5 Secure & govern: ~15% — OAuth tool calls, Principal Access
  Boundary, Agent Gateway, Agent Registry, Model Armor, HITL guardrails

Implication: extraction/revision time should roughly follow 33/22/17/15/13.
Gap-watch topics to verify path coverage: RAG pipelines + reranking,
Memory Bank/managed sessions, A2A handoffs, Agent Gateway + PAB policies,
deployment runtime selection criteria.
