# 12. Deploy Multi-Agent Systems with Gemini Enterprise Agent Platform (6 h, Adv) — Section 3/4
- ADK: open-source code-first (Python/Java/Go/TS), model-agnostic
  (Gemini optimized; Claude/Llama/Mistral/GPT via LiteLLM).
  Agent = LLM + instructions + tools + sub-agents.
- Why multi-agent: monolith degrades (context bloat, tool confusion);
  specialists with narrow scope, root delegates.
- Orchestration: (1) Hierarchical LLM delegation via sub_agents —
  routing quality = sub-agent description quality; transfer = control
  passes to sub-agent. (2) Workflow agents (deterministic, not LLM):
  SequentialAgent (pipeline via output_key/state), ParallelAgent
  (fan-out, needs merge/synthesis), LoopAgent (critique-refine,
  always cap max_iterations). (3) AgentTool: parent calls agent like
  a function and retains control/synthesis.
- Decision: semantic routing -> LLM delegation; guaranteed order ->
  Sequential; independent subtasks -> Parallel (latency down, tokens
  up); parent must synthesize -> AgentTool, specialist owns chat ->
  transfer.
- State: session key-value; prefixes user: (cross-session), app:
  (global), temp: (invocation-only), none = session. output_key writes
  output to state; {key}/{key?} templating in instructions.
  InMemorySessionService dev only; managed Vertex AI sessions prod.
  Memory Bank = long-term cross-session facts, distinct from state.
  Never secrets in state.
- Callbacks (before/after agent/model/tool): deterministic guardrails,
  logging, caching, transforms; return value short-circuits. Policy
  that must not be bypassed -> callbacks, not instructions.
- Tools: function tools (docstring+type hints = schema), built-in
  (google_search, code exec), MCP, OpenAPI, AgentTool.
- Eval: final response quality + trajectory/tool-use correctness.
  Test files (single), evalsets (multi-turn), adk eval, Web UI, pytest;
  thresholds in eval config. Trace via Cloud Trace env + Logging.
- Deploy: adk deploy agent_engine (Agent Runtime: managed sessions/
  memory/autoscale, staging bucket) vs cloud_run (container control)
  vs GKE. .env GOOGLE_GENAI_USE_VERTEXAI=TRUE + project/location.
- Commands: adk create/run/web/eval/deploy/api_server.
