# 13. Build with the Managed Agents API (1.5 h, Adv) — Sections 3/4/5
- Declarative API-first agents: durable control plane (agent
  definitions/blueprints, versioned) vs ephemeral data plane
  (interactions running in isolated Linux sandboxes, Antigravity harness).
- Sandbox = filesystem + code/command execution + tools, secure by
  default; contrast code-first frameworks running with developer creds.
- Definition: identity/instructions, model, tools, skills (regional
  Skill Registry), GCS mounts, network + credential policy.
- Extend via built-in tools + MCP servers; mount data via GCS/registry
  instead of embedding in prompt.
- Lifecycle: create interaction -> streamed events (tool calls, outputs)
  -> result/artifacts; multi-turn state across turns; sandbox is
  ephemeral — persist artifacts to GCS.
- Hardening: egress deny-by-default + allowlist, downscoped P4SA
  per-agent tokens (least privilege, no long-lived keys), resource
  limits, audit via event logs.
- When: code/filesystem/multi-step tool work with untrusted input ->
  managed sandbox; simple Q&A -> plain model call.
