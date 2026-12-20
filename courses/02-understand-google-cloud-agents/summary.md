# 2. Understand Google Cloud Agents (8 h, Intro; newer version) — Section 1
## Tool selection (core decision table)
- Gemini Enterprise app: employee search/assistant over connected
  enterprise data; connectors + permission-aware Agent Search grounding
  with citations; premade agents; Workflow Builder multi-step automation.
  Choose: employees + connected sources + no bespoke logic.
- Conversational Agents (Dialogflow CX): customer chat/voice,
  deterministic state flows (pages/intents/parameters/routes/webhooks)
  + generative data stores/playbooks/generators. Choose: conversation
  control, compliance, telephony, predictable paths. Generative
  augments, never replaces, flow control.
- CX Agent Studio: AI-assisted CX creation (generate sub-agents/
  instructions/tools), context across turns/channels, human handoff.
- Gemini Enterprise Agent Platform + Gemini API: custom code,
  Model Garden choice, multimodal ingestion, MCP tools, A2A agent
  comms, Agent Runtime, Memory Bank, Agent Garden discovery.
- ADK: code-first multi-agent orchestration/control over build speed.
## Key distinctions (quiz traps)
- Agent Garden = prebuilt catalog/discovery. Agent Registry =
  registering/governing YOUR agents/tools. Not interchangeable.
- MCP = agent-to-tool. A2A = agent-to-agent (agent cards, tasks,
  cross-framework/vendor).
- Memory Bank = long-term memory; session state = conversation scope.
- Agent Search: ACL-aware retrieval — only what user may see; grounding
  + citations vs hallucination. Data stores also serve Conversational Agents.
- Security: per-agent identity (not shared SA), VPC, Model Armor,
  Sensitive Data Protection (DLP) PII redaction, audit/Trace/Logging,
  eval before promotion, staged rollout + deployment snapshots/rollback.
- Pitfalls: custom code when Gemini Enterprise suffices; pure-LLM
  customer flow needing deterministic control; ignoring source ACLs.
