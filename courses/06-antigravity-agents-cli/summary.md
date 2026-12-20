# 6. Accelerate Agent Development with Antigravity and Agents CLI (1 h, Adv) — Section 2
- Spec-Driven Development: spec (Gherkin Given/When/Then) is the asset,
  generated code is disposable. Developer = architect.
- Antigravity: editor view (direct manipulation) + manager surface
  (parallel agent orchestration).
- agents-cli scaffolds/manages ADK projects anchored on ADK 2.0 graph
  Workflow API (typed edges, function nodes, RequestInput HITL) —
  not ADK 1.x composition. ADK skill set teaches coding agent current
  patterns to avoid hallucinated old APIs.
- Loop: init -> playground (qualitative) -> eval dataset + LLM-as-judge
  (quantitative) -> deploy (Cloud Run / Agent Runtime) -> Cloud Trace
  + BigQuery telemetry. Playground alone is not validation.
- Session-start prompt reloads spec/context (prevents drift/dilution).
- uv for env isolation; ADC for cloud auth (identity-based), API keys
  only for local Gemini prototyping. Never hard-code keys.
- Commands: agents-cli init / playground / eval / deploy / manage.
