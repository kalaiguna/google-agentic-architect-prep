# PAA Quick Reference — master cheat sheet
Weights: S1 Low-code 13% · S2 Coding agents 17% · S3 Custom agents 33% ·
S4 Evaluate/deploy 22% · S5 Secure/govern 15%. 50–60 MCQ, 2 h, then labs.

## S1 Low-code tool selection
| Need | Choose |
|---|---|
| Employee search/assistant, connected data, no bespoke logic | Gemini Enterprise app + Agent Search (ACL-aware, citations) + Workflow Builder |
| Customer chat/voice, deterministic control, compliance, telephony | Conversational Agents (pages/intents/routes) + data stores/playbooks |
| Accelerate contact-center build, keep CX controls | CX Agent Studio |
| Specialized logic, proprietary actions, full control | Agent Platform + ADK custom code |
Traps: Agent Garden=discovery catalog, Agent Registry=govern your own.
Generative augments flow control, never replaces it. Ignore ACLs = fail.

## S2 Coding agents
- Spec-driven: spec (Gherkin) is asset, code disposable; design is new code.
- Antigravity editor (direct) vs manager (parallel agents); session-start
  prompt prevents drift. Skills/rules/subagents/hooks customize it.
- agents-cli: init → playground (qualitative) → eval (quantitative,
  LLM-as-judge) → deploy → manage. Anchors ADK 2.0 graph Workflow
  (typed edges, function nodes, RequestInput HITL), not 1.x.
- ADC for cloud auth; API keys local prototyping only. uv env isolation.
- Skills: SKILL.md + scripts/ (deterministic) + references/ (dense docs)
  + assets/; progressive disclosure; description drives triggering.

## S3 Custom agents (biggest section)
- Instruction pattern: Identity+Mission+Methodology+Boundaries+few-shot.
  Fix structure before model. output_schema (Pydantic) = integration
  contract; disables transfers/tools normally.
- Model: Pro baseline → Flash if quality holds. Temp 0–0.3 extraction,
  0.4–1.0 chat. Safety BLOCK_LOW_AND_ABOVE strictest (public).
- Planning: BuiltInPlanner (thinking Gemini) vs PlanReActPlanner;
  none for trivial tasks.
- Orchestration: LLM delegation (description=routing) vs Sequential
  (order) / Parallel (independent, merge needed) / Loop (cap iterations)
  vs AgentTool (parent controls) vs transfer (specialist owns).
- State prefixes user:/app:/temp:/session; output_key pipeline bus;
  Memory Bank long-term ≠ session state; InMemory dev-only.
- Callbacks = deterministic guardrails; instructions = probabilistic.
- MCP agent-to-tool; A2A agent-to-agent. MCP Toolbox DB: tools.yaml
  sources/tools/toolsets, parameterized only, agent never raw SQL/creds.
  Hybrid query: structured WHERE + vector ranking (pgvector, ivfflat).
- Managed Agents API: control plane blueprints vs ephemeral sandbox;
  egress deny-by-default, downscoped P4SA, GCS mounts, Skill Registry.
- Code execution: trusted runtime vs isolated sandbox; TTL resets per
  call; files as Chunk bytes+MIME; force=True cascade delete.

## S4 Evaluate & deploy
- EDD: golden dataset + criteria first; dev/held-out split; version it.
- Deterministic (format/tool/latency) vs human (gold/calibration) vs
  autorater (pointwise gates, pairwise A/B; bias: verbosity/position/
  self-preference → rubrics, temp 0, order swap, human agreement).
- Evaluate response + trajectory + retrieval/groundedness separately.
- ADK evalset CI regression; Gen AI Eval Service managed scale;
  custom autoraters calibrated to humans.
- Hill climb: baseline → slice failures → one change → keep/revert+log;
  layers model→prompt→tools→skills→context/state→architecture→UX;
  cost per successful task; p95 latency; redesign on plateau.
- Runtime: Agent Runtime default; Cloud Run container/canary control;
  GKE specialized only. CI gates block critical regression; canary %
  + auto-rollback; shadow traffic; alert on quality/drift, not uptime.
- Troubleshoot: drift, tool latency (trace spans, timeouts/retries/
  cache), reasoning loops (caps), cost spikes (token caps).

## S5 Secure & govern
- Stack: Agent Identity (SPIFFE per-agent principal) → least-privilege
  IAM → Auth Manager OAuth (brokered, agent holds no raw creds) →
  Model Armor (prompt+response; templates; floor settings reject weaker
  templates at save) → sandbox containment → egress restriction →
  audit logs/traces. HITL for irreversible actions.
- Gateway/Registry/PAB: Identity=who, Registry=approved destinations,
  Policies=allowed (IAM/PAB/UAP), Gateway=where enforced (ingress
  Client-to-Agent, egress Agent-to-Anywhere). PAB caps eligibility
  regardless of roles. Model Armor screens content, not destinations.
- Grant individual principal://, never principalSet platformContainer.
- VPC-SC perimeter, private networking, Secret Manager, Sensitive Data
  Protection PII, state/memory encryption + tenant isolation.
- Strategy traps: layers Strategy/Lifecycle/Foundation (not AgentOps);
  value levers revenue/efficiency/cost (not compliance); smart win =
  high impact + high feasibility; CUJ before prototype.

## Diagrams
See diagrams/ (Mermaid): multi-agent orchestration, secure DB three-tier,
eval/hill-climb loop, governance stack, managed sandbox.

## Addendum: registries, event-driven production, design patterns

### Skill Registry vs Agent Registry
- Skill Registry = package library: "which reusable capability should an
  agent load?" Stores skill packages (instructions, code, docs) as a mutable
  Skill with a default revision and immutable SkillRevision snapshots;
  validated on upload, semantic retrieval by intent, agents pin/load a
  revision. Lifecycle: publish, revise, retrieve, attach.
- Agent Registry = service catalog: "which deployed agent should a consumer
  discover and govern?" Unified inventory of agents, MCP servers, endpoints,
  tools and standalone skills, with ownership, A2A agent cards/endpoints and
  IAM/policy integration. Lifecycle: deploy, register, discover, retire.
- Decision constraint: capability content/versioning problem -> Skill
  Registry; fleet visibility/discovery/governance of deployed components ->
  Agent Registry. Overlap trap: Agent Registry can also govern standalone
  skills, so decide by the lifecycle you manage, not by resource type alone.
  Supported runtimes auto-register agents; external/cross-project agents
  need manual registration. Both are project/region scoped (data residency).

### Prototype to production: event-driven, serverless, cost-aware
- Trigger on events, not polling: Pub/Sub / Eventarc -> agent runtime or
  Cloud Run; scale to zero between events keeps cost per task low.
- Keep the agent stateless per event; persist state/artifacts in session
  service, Memory Bank or storage, keyed by a correlation/session id.
- Idempotency first: dedupe on event id, because delivery is at-least-once;
  dead-letter queue + retry with backoff for poison events.
- Bound cost: cap loop iterations and tool calls, route simple events to a
  Flash-class model, reserve Pro-class for hard cases; measure cost per
  successful task, alert on quality/drift, canary new revisions.

### Design patterns (Cloud Architecture Center)
Choose by task characteristics (fixed steps vs open-ended), latency, cost
budget (model calls per request), and human involvement. Start with a
single agent; add structure only when tools/responsibilities degrade it.
- Deterministic (code decides flow; cheap, fast, rigid): Sequential,
  Parallel, Loop, Review and critique / iterative refinement.
- Model-orchestrated (adaptive; more calls, tokens, latency): Coordinator
  (dynamic routing), Hierarchical decomposition, Swarm (debate, ambiguous
  problems), ReAct (thought-action-observation).
- Human-in-the-loop for high-stakes/compliance approvals; Custom logic to
  mix patterns with conditional branches.
- Rule of thumb: flowchart-able -> deterministic workflow; varied inputs
  needing routing -> coordinator; ambiguous/open-ended -> hierarchical or
  swarm; accuracy over latency -> iterative refinement.
