# 16. Hill Climb Generative and Agentic Systems (3.25 h) — Section 4
- Loop: objective+constraints -> baseline -> failure slicing/trajectory
  diagnosis -> ONE change -> evaluate vs baseline same dataset ->
  keep/revert + log experiment -> repeat; plateau -> redesign.
- Layers by leverage/cost: model (Pro->Flash, temperature, thinking
  budget, routing) -> prompt -> tools (descriptions/schemas/errors/
  idempotency; fewer well-scoped tools) -> skills -> framework/
  context/state -> architecture (multi-agent, caching, routing) ->
  UX/human control.
- Quality/cost/latency triangle: win = objective improves without
  breaking constraints (Pareto). Cost per successful task, not per call.
  Latency: TTFT + p50/p95; smaller model, streaming, parallel tools,
  context/prompt caching, fewer hops, trim context.
- Keep change only if gain exceeds eval noise; held-out set guards
  overfit/judge hacking. Automated self-climbing needs trustworthy
  eval + budget caps + human promotion approval.
- Redesign triggers: plateau, structural failure class (overloaded
  single agent -> multi-agent; free-form -> workflow graph; no
  grounding -> RAG/tools), unreachable cost/latency floor.
- Stalled? Check eval validity first (noisy judge, tiny set, misaligned
  metric), baseline reproducibility, drift.
