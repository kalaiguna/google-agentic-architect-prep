# 17. AgentOps: Operationalize AI Agents (5 h) — Section 4/5
- Lifecycle: Build -> Evaluate -> Deploy -> Govern -> Observe ->
  Optimize -> Build.
- Runtime: Agent Runtime default (managed sessions/memory/governance);
  Cloud Run for container/networking/canary control; GKE specialized
  infra only (highest ops burden).
- CI/CD gates (Cloud Build): lint/unit -> ADK evalset regression ->
  Gen AI Eval Service autoraters -> image -> staging -> canary
  (traffic % split, auto-rollback on SLO breach) -> promote. Block on
  critical-metric regression. Shadow traffic = eval without user impact.
- Continuous eval: sampled prod traffic, drift detection (input shift,
  quality trend, tool failure rate). Alerts on quality, not just uptime
  — agents fail silently.
- Security: dedicated SA per agent least-privilege; VPC Service
  Controls perimeter; private networking; Secret Manager; state/memory
  encryption, tenant isolation, PII retention; tool allowlists +
  approval for sensitive actions.
- Model Armor: templates screening prompts AND responses (injection/
  jailbreak, PII, harmful, malicious URLs), sanitizeUserPrompt/
  sanitizeModelResponse, confidence thresholds, floor settings.
  Defense in depth with instructions + callbacks + IAM.
- Observability: OpenTelemetry/ADK tracing, Cloud Trace spans
  (staircase = sequential calls; find tool latency hotspots),
  structured JSON logs (IDs, tool calls, tokens, latency; redact PII),
  dashboards/alerts, BigQuery export.
- Troubleshoot: drift, tool latency (timeouts/retries/circuit breakers/
  cache), reasoning loops (iteration caps), cost spikes (token caps).
- Review topics: which team owns each AgentOps lifecycle stage, and
  OpenTelemetry span attributes for agent/model/tool calls.
