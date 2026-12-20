# Exam-guide gap check — official guide vs the 25-activity path

Checked against the official Professional Agentic Architect
exam guide (services.google.com/fh/files/misc/professional_agentic_architect_exam_guide_english.pdf),
linked from cloud.google.com/learn/certification/agentic-architect.
Paraphrased for study; the guide itself is the authority.

## Section weights — where the marks are

| Section | Weight | ~Questions of 50–60 | Path activities feeding it |
|---|---|---|---|
| 1. Building agents using low-code tools | ~13% | 7–8 | 2, 3, 23 (partly) |
| 2. Using coding agents for application development | ~17% | 9–10 | 5, 6, 9, 22, plus 7/8 skills |
| 3. Developing custom agents | ~33% | 17–20 | 2, 4, 7, 8, 10, 11, 12, 13 |
| 4. Evaluating and deploying agentic workflows | ~22% | 11–13 | 5, 12, 13, 14, 15, 16, 17, 25 |
| 5. Securing and governing agentic workflows | ~15% | 8–9 | 11, 14, 17, 18, 19, 20, 21, 23, 24 |

**Sections 3 + 4 are ~55% of the exam.** Revision-time rule of thumb for
every 10 hours: ~3.5 h custom agents, ~2 h evaluation/deployment,
~1.5–2 h coding agents, ~1.5 h security/governance, ~1 h low-code.
That argues against over-investing in the 8-hour course 2's low-code
modules beyond its ADK/security parts, and for protecting time for
courses 12, 15, 16, 17 and badge 25.

## Why course 9 matters more than it looked

Section 2 (~17%) is Antigravity-centred: configuring coding agents with
MCP servers/custom skills/tool access, secure sandboxes (GKE, Cloud
Workstations, Antigravity), refactoring/optimising/patching with coding
agents, and creating skills/plugins/hooks/rules/subagents, augmented by
Agents CLI. Course 9 (Develop and Validate Agents with Google
Antigravity) is entitlement-gated on the public path, and
badge 22 is partner-only — so Section 2 is the thinnest-covered section
from public extraction. Cover it from partner-path completion notes
plus courses 5/6, and flag any Antigravity-specific detail as
verify-from-memory rather than extracted.

## Verify-during-extraction checklist

These exam-guide topics/tools do **not** appear in the 25 activity
titles or descriptions, so they may be buried in lessons — or missing.
During extraction, explicitly search each P0 course for them and mark
covered / not covered; anything not covered gets a short supplement
note in the quick reference instead of being assumed known.

- Section 1: Workflow Builder state-based flows (pages, transition
  routes, event handlers), CX Agent Studio, in-console prompt templates
  (few-shot, chain-of-thought), Agent Search enterprise data connection,
  multimodal (video/audio/image) ingestion.
- Section 2: Claude Code on Google Cloud, Cloud Workstations and GKE
  sandboxes, Antigravity plugins/hooks/rules/subagents, Skill Registry.
- Section 3: model selection trade-offs (LLM vs SLM, self-hosted vs SaaS,
  OSS vs proprietary; Model Garden), Memory Bank and managed sessions,
  Agents CLI agent-vs-human mode, RAG pipeline design (embeddings,
  similarity scoring, reranking; Vector Search, Agent Retrieval, RAG
  Engine), Agent Registry, A2A protocol and multiagent handoff patterns
  (parallel/sequential/graph), data-store choice (Firestore, Cloud SQL,
  Memorystore for Redis, BigQuery, Cloud Storage).
- Section 4: golden datasets/edge cases, continuous evaluation
  pipelines, ADK evalsets vs Gen AI evaluation service vs custom
  autoraters, runtime choice (Agent Runtime vs Cloud Run vs GKE),
  troubleshooting drift / reasoning loops / tool latency, Cloud Trace
  and Cloud Logging.
- Section 5: OAuth 2.0 agent-to-tool calls, Principal Access Boundary
  policies, Agent Gateway (traffic monitoring, identity propagation),
  Agent Registry + Model Armor governance, HITL guardrails, Sensitive
  Data Protection.

## Adjusted extraction order

1. Section 3/4 P0s first: 12, 17, 15, 16, 11, 4, 13 (+ badge 25 runbook).
2. Section 2 rescue pack: 6, 5, then course-9/badge-22 reconstruction.
3. Section 5: 20, 21, lab 19 runbook, badges 23/24.
4. Section 1 last and lightest: the relevant parts of 2 and 3.
