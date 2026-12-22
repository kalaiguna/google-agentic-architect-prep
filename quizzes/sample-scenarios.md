# Sample scenario questions (original practice set)

Original questions written for revision, modelled on the official exam
guide sections and weights. Not sourced from exam dumps. Answers and
rationale follow each question; cover them while attempting.

## Section 1 — Low-code agents (~13%)

1. Employees need search and Q&A over connected Drive, SharePoint and
   Confluence sources, permission-aware, no bespoke logic. Best starting
   point?
   A) Custom ADK agent on Cloud Run
   B) Gemini Enterprise app with connectors and Agent Search grounding
   C) Conversational Agents with telephony flows
   D) Managed Agents API sandbox
   **Answer: B.** Rationale: connected enterprise data + employee assistant
   + no custom logic is the Gemini Enterprise sweet spot; ACL-aware
   grounding with citations comes built in.

2. A bank's phone support flow must follow deterministic compliance steps,
   with generative answers only inside approved data stores. Choose:
   A) Pure LLM agent with a long system prompt
   B) Conversational Agents (Dialogflow CX): state flows for control,
      generative playbooks/data stores augmenting
   C) Swarm of specialist agents debating each turn
   D) CX Agent Studio with human handoff disabled
   **Answer: B.** Rationale: deterministic flow control for compliance and
   telephony; generative parts augment, never replace, flow control.

3. Which pairing is correct?
   A) Agent Garden governs your own agents; Agent Registry lists prebuilt ones
   B) MCP connects agents to agents; A2A connects agents to tools
   C) Agent Garden is prebuilt discovery; MCP is agent-to-tool; A2A is
      agent-to-agent
   D) Memory Bank is per-session; session state is long-term
   **Answer: C.** Rationale: the other three invert the definitions, a
   classic trap pattern.

4. A prototype built in a low-code studio now needs custom orchestration,
   MCP tools and A2A delegation. Next step?
   A) Add more prompt text
   B) Move to Gemini Enterprise Agent Platform / ADK with Agent Runtime
   C) Export to a spreadsheet workflow
   D) Increase temperature
   **Answer: B.** Rationale: bespoke logic and protocol integration are the
   signal to graduate from low-code to code-first platform.

## Section 2 — Coding agents (~17%)

5. In spec-driven development with Antigravity, what do you version and
   review most carefully?
   A) Generated code
   B) The spec (scenarios/acceptance criteria); code is disposable
   C) Chat history
   D) Model temperature settings
   **Answer: B.** Rationale: spec is the durable asset; regenerate code
   from it.

6. A skill never triggers in the IDE despite a correct body. Most likely
   cause?
   A) Skill folder too large
   B) Description does not match how users phrase the task; triggering is
      description-driven
   C) Missing API key
   D) Wrong region
   **Answer: B.** Rationale: progressive disclosure loads metadata first;
   the description decides triggering.

7. Playground looks great in three manual tries. Before deploy you still
   need:
   A) Nothing, ship it
   B) Quantitative eval on a golden dataset; playground is qualitative
   C) A bigger model
   D) More tools
   **Answer: B.** Rationale: playground = qualitative exploration, eval =
   measurable gate.

8. Local development auth to Google Cloud should use:
   A) API key committed in .env in the repo
   B) Application Default Credentials (ADC)
   C) A colleague's service account key
   D) No auth, rely on network
   **Answer: B.** Rationale: ADC is the standard ambient credential path;
   embedded keys leak.

9. agents-cli scaffolds target which ADK model?
   A) ADK 1.x LlmAgent only
   B) ADK 2.0 graph Workflow with typed edges and RequestInput HITL
   C) Dialogflow pages
   D) LangGraph
   **Answer: B.** Rationale: agents-cli anchors the 2.0 graph workflow.

## Section 3 — Custom agents (~33%)

10. Downstream system parses agent output as JSON and breaks intermittently.
    Strongest fix?
    A) Ask the model to "be consistent"
    B) Pydantic output_schema with described fields
    C) Lower max tokens
    D) Add few-shot examples only
    **Answer: B.** Rationale: schema guarantees validated fields/types;
    note output_schema disables agent transfers.

11. Root agent must keep control and combine a specialist's result with its
    own reasoning. Use:
    A) Transfer to specialist
    B) AgentTool wrapping the specialist
    C) SequentialAgent
    D) LoopAgent
    **Answer: B.** Rationale: AgentTool returns control; transfer hands the
    conversation away.

12. Research, then write, then edit, always in that order, sharing state via
    output_key. Pattern?
    A) ParallelAgent
    B) SequentialAgent
    C) Swarm
    D) Coordinator with LLM routing
    **Answer: B.** Rationale: fixed pipeline = deterministic workflow agent.

13. Independent sub-analyses should run concurrently and merge. Pattern?
    A) LoopAgent
    B) ParallelAgent fan-out plus synthesizer
    C) BuiltInPlanner
    D) Human-in-the-loop
    **Answer: B.** Rationale: parallel fan-out, then merge/synthesize.

14. State that must survive across sessions for one user, vs scratch data
    for one run. Prefixes?
    A) temp: for both
    B) user: for per-user persistence, temp: for ephemeral run data
    C) app: for per-user, user: for global
    D) No prefixes exist
    **Answer: B.** Rationale: user: per user, app: global, temp: ephemeral.

15. Deterministic guardrail: redact PII from every tool response before the
    model sees it. Mechanism?
    A) System prompt instruction
    B) After-tool callback
    C) Higher safety threshold only
    D) Autorater
    **Answer: B.** Rationale: callbacks are deterministic hooks; prompts are
    probabilistic.

16. Agent needs database answers; security forbids raw SQL from the model.
    Architecture?
    A) Give the model a SQL tool with full access
    B) MCP Toolbox on Cloud Run exposing predefined parameterized tools,
      agent with its own identity, secrets in Secret Manager
    C) Export the database to the prompt
    D) Read replica with public ingress
    **Answer: B.** Rationale: three-tier secure pattern: agent identity,
    toolbox tools, parameterized SQL only.

17. Extraction task must be factual and repeatable. Settings?
    A) Temperature 1.0, Pro model
    B) Low temperature, structured output, Flash-class model if quality holds
    C) Temperature 0.9 with swarm debate
    D) No schema, free text
    **Answer: B.** Rationale: low temperature for factual/extraction;
    prototype on Pro, optimise to Flash.

18. Complex multi-step task where the agent must show its plan before acting:
    A) BuiltInPlanner always
    B) PlanReActPlanner for explicit plan-then-act reasoning
    C) No planner, more tools
    D) LoopAgent with max_iterations 1
    **Answer: B.** Rationale: PlanReAct makes planning explicit; BuiltIn
    uses native thinking.

19. Managed Agents sandbox produces a report file. Correct handling?
    A) Assume sandbox persists for the next session
    B) Persist artifacts to GCS; sandbox is ephemeral with TTL, outputs
       stream in chunks
    C) Email the sandbox state to the user
    D) Increase temperature
    **Answer: B.** Rationale: control plane vs sandbox data plane; persist
    what matters.

20. Skill Registry vs Agent Registry decision:
    A) They are the same service
    B) Skill Registry versions capability packages agents load; Agent
       Registry catalogs deployed agents/tools for discovery and governance
    C) Agent Registry stores only prompts
    D) Skill Registry replaces IAM
    **Answer: B.** Rationale: package library vs service catalog; decide by
    lifecycle managed.

## Section 4 — Evaluate and deploy (~22%)

21. Eval scores improve on the dev set but production quality drops. Likely
    cause and fix?
    A) Model too small; buy bigger
    B) Overfitting to evals; keep a held-out golden set never used for tuning
    C) Temperature too low
    D) Too many tools
    **Answer: B.** Rationale: dev vs held-out separation prevents
    eval overfitting.

22. Final answers look right but tool calls are wasteful and sometimes
    wrong-order. Missing evaluation type?
    A) Response evaluation
    B) Trajectory evaluation
    C) Retrieval evaluation
    D) Human evaluation only
    **Answer: B.** Rationale: trajectory scoring checks path, tools, order
    and arguments.

23. Autorater scores drift upward after a prompt change, humans disagree.
    Mitigations?
    A) Trust the autorater
    B) Calibrate against human labels, check bias, use deterministic checks
       where possible
    C) Remove evals
    D) Raise temperature
    **Answer: B.** Rationale: autoraters need bias mitigation and human
    calibration.

24. Hill-climb order when quality is low?
    A) Change model, prompt, tools and retrieval at once
    B) One change at a chosen layer, re-measure, repeat
    C) Deploy and monitor only
    D) Add agents until it works
    **Answer: B.** Rationale: single-variable changes attribute improvement.

25. New agent revision ready. Safe rollout?
    A) Replace production immediately
    B) CI eval gate, canary traffic split, quality/drift alerts, auto-rollback
    C) Deploy Friday evening
    D) Shadow mode forever
    **Answer: B.** Rationale: gated canary with rollback is the production
    pattern.

26. Cost optimisation metric that actually matters:
    A) Cost per token
    B) Cost per successful task
    C) Cost per agent
    D) Monthly bill only
    **Answer: B.** Rationale: unit economics tied to outcomes, not calls.

27. Event-driven agent: Pub/Sub triggers, occasional duplicate processing.
    Fix?
    A) Poll instead
    B) Idempotency keyed on event id, dead-letter queue, retry with backoff
    C) Bigger model
    D) Disable retries entirely
    **Answer: B.** Rationale: at-least-once delivery demands idempotent
    design.

## Section 5 — Secure and govern (~15%)

28. Grant tool access correctly:
    A) Grant principalSet platformContainer so all agents inherit
    B) Grant the individual agent principal (Agent Identity) least privilege
    C) Share one service account across agents
    D) Use API keys in prompts
    **Answer: B.** Rationale: per-agent SPIFFE principal; container-wide
    grants over-grant every agent.

29. A team tries to save a Model Armor template weaker than org floor
    settings. Result?
    A) Saved with a warning
    B) Rejected at save time
    C) Saved, enforced at runtime only
    D) Silently upgraded
    **Answer: B.** Rationale: floor settings reject weaker templates.

30. Even with broad IAM roles, an agent must never reach a sensitive
    dataset. Control?
    A) Model Armor
    B) Principal Access Boundary capping resource eligibility regardless of
       roles, with Agent Gateway/Registry enforcement
    C) Longer system prompt
    D) VPC firewall only
    **Answer: B.** Rationale: PAB caps eligibility; gateway enforces,
    registry verifies approved destinations.

31. Agent calls a third-party API needing OAuth. Pattern?
    A) Embed refresh token in code
    B) Auth Manager brokers credentials; agent never holds raw secrets
    C) Ask user for password each run
    D) Disable auth
    **Answer: B.** Rationale: brokered auth keeps secrets out of the agent.

32. Prevent data exfiltration from Google Cloud services by agent tooling:
    A) VPC-SC perimeter plus Sensitive Data Protection for PII redaction
    B) Public endpoints with API keys
    C) Autorater screening
    D) Bigger context window
    **Answer: A.** Rationale: perimeter controls exfiltration; SDP handles
    sensitive data discovery/redaction.
