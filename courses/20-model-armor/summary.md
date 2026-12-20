# 20. Model Armor: Securing AI Deployments (2.5 h) — Section 5
- Managed screening both sides: sanitize prompt before model,
  sanitize response before user/downstream. Defense in depth, never a
  substitute for IAM least privilege / tool allowlists / network controls.
- Filters: prompt injection/jailbreak, harmful content, sensitive
  data/PII (block or redact), malicious URLs.
- Templates = per-use-case policy (filters, confidence thresholds,
  handling, enforcement). Floor settings = org/project minimums:
  a template weaker than the floor is REJECTED at save (error), not
  silently overridden. Teams may only strengthen.
- Thresholds: false positives vs false negatives; tune per filter,
  validate with benign + adversarial sets.
- Setup: gcloud services enable modelarmor.googleapis.com; templates
  in right project/region; least-privilege IAM for callers; test benign/
  injection/PII/URL/unsafe-response cases.
- Logs: violations in Logs Explorer; log_sanitize_operations=true logs
  full prompt/response (audit power, PII risk — treat logs sensitive).
- Access: gcloud CLI, Python client, REST/curl (not kubectl/Docker).
