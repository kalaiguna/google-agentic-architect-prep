# 15. Evaluate Generative and Agentic Systems (3 h) — Section 4
- Custom eval > public benchmarks (MMLU != your use case/data/tone/
  safety/tools). Evaluation-driven development: criteria + golden
  dataset first, iterate against it (TDD analog).
- Golden dataset: representative + edge + adversarial + historical
  failures; versioned; dev vs held-out split (anti-overfit); refresh
  from production logs (drift).
- Three methods: deterministic (exact match, schema validity, tool-call
  match, latency/cost — cheap, CI-gateable; BLEU/ROUGE weak open-ended),
  human (gold standard, slow, rubric + adjudication), autorater
  LLM-as-judge (pointwise absolute gates, pairwise A/B more reliable;
  bias risks: verbosity/position/self-preference -> rubrics, temp 0,
  order swap, validate vs human agreement, different judge model).
- Rubrics: atomic criteria with anchors; binary pass/fail often beats
  1-5; adaptive rubrics generate case-specific must-mention criteria.
- Agents: response + trajectory (tool choice/args/order/loops) +
  retrieval (recall@k, precision) vs groundedness separately.
- Offline (pre-release regression/CI) + online (sampled prod autorater,
  user signals, drift) — both required.
- Tool choice: ADK evalset in repo/CI; Gen AI Evaluation Service for
  managed autorater scale/pairwise; custom autoraters for domain
  criteria, calibrated to humans first.
- Gate on critical-metric no-regression even if average improves;
  track cost/latency with quality. Slice results — aggregate hides
  regressions. Synthetic data/user simulation expands coverage,
  validate for distribution mismatch.
- Review topic: image-generation safety gating metrics — distinguish
  violation/classifier accuracy from false-positive rate.
