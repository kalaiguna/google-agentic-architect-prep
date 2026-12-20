# Answer key with explanations
1. B — unspecified behavior means the model improvises tone/scope/tools.
2. B — structured instruction pattern; length alone doesn't specify behavior.
3. Format varies run to run, so downstream parsing/integration breaks.
4. Validated fields and types — system-ready structured data.
5. They tell the model what belongs in each field.
6. Start Pro (quality baseline), move to Flash only if quality holds.
7. Near 0 (0.0–0.3) for consistency.
8. BLOCK_LOW_AND_ABOVE (strictest).
9. Multi-step tasks with dependencies; reactive agents fail these.
10. BuiltInPlanner for thinking-capable Gemini; PlanReActPlanner otherwise.
11. The spec (e.g. Gherkin scenarios); generated code is disposable.
12. Manager = parallel agent orchestration; editor = direct file/terminal work.
13. ADK 2.0 graph Workflow API, not 1.x composition.
14. Reloads spec/context, prevents context dilution and drift.
15. Playground qualitative, eval quantitative (dataset + LLM-as-judge).
16. ADC — identity-based, no embedded keys.
17. D — progressive disclosure loads only what's needed.
18. Missing/unclear YAML description; triggering matches on description.
19. Drop the folder into skills/ unchanged — open standard format.
20. Playground for qualitative checks, eval for quantitative scoring; both.
21. Instructions in SKILL.md, table in references/, script in scripts/.
22. Control plane = durable definitions/blueprints; data plane = ephemeral sandbox interactions.
23. Untrusted code/data isolation; secure by default vs developer credentials.
24. Identity/instructions, model, tools, skills, mounts, network/credential policy.
25. MCP servers for tools, Skill Registry for skills, GCS mounts for data.
26. Streamed event log (tool calls, outputs) then final result/artifacts.
27. State carried across turns in the interaction chain; sandbox itself is ephemeral — persist artifacts.
28. Versioned, reusable agent definitions.
29. Egress deny-by-default + allowlist, downscoped P4SA tokens, least-privilege tools, audit logs.
30. Code-first open-source framework; model-agnostic, Gemini optimized.
31. Managed runtime, sessions/memory, evaluation, governance — not just model hosting.
32. Docstring + type hints.
33. Shared data across agents/turns; user:=cross-session, app:=global, temp:=invocation-only.
34. Sub-agent description quality.
35. Sequential = guaranteed order/pipeline; Parallel = independent concurrent; Loop = iterate to condition with cap.
36. Deterministic orchestration, not LLM reasoning.
37. Transfer: sub-agent owns conversation. AgentTool: parent retains control/synthesis.
38. Requirements file, .env, staging bucket; query via sessions/streaming.
39. Final response quality + trajectory/tool use; trajectory = actions taken before responding.
40. Test file single interactions; evalset multi-turn conversations.
41. Secure predefined DB tools via MCP; agent never gets raw SQL/credentials.
42. sources, tools, toolsets.
43. Parameterized statements — model supplies values, never SQL.
44. Least-privilege tool groups per agent.
45. Secret Manager, never plaintext yaml/code.
46. Private Cloud Run ingress + IAM identity token.
47. Exact -> structured lookup; fuzzy -> semantic vector search; hybrid combines filters + ranking.
48. embedding() keeps data in DB; ivfflat/ScaNN index for ANN speed at scale.
49. Benchmarks measure general ability, not your data/tone/safety/tools.
50. Criteria + golden dataset first, then build/iterate (TDD analog).
51. Deterministic for objective/format/tool checks; human gold standard/calibration; autorater for subjective quality at scale.
52. Pairwise for A/B decisions; pointwise for absolute gates.
53. Clear rubrics, temp 0, order swap, human-agreement validation, different/stronger judge.
54. Case-specific omissions generic rubrics miss.
55. Offline catches regressions pre-release; online covers real distribution/drift.
56. Objective, baseline, slice failures, one change, evaluate vs baseline, keep/revert+log, repeat/plateau-redesign.
57. Model, prompt, tools, skills, framework/context/state, architecture, UX/human control.
58. Plateau or structural failure class; tuning can't fix architecture.
59. Cost per successful task; TTFT and p50/p95 latency.
60. Trustworthy eval, held-out set, budget caps, human promotion approval.
61. Build, Evaluate, Deploy, Govern, Observe, Optimize.
62. Agent Runtime default managed; Cloud Run container/canary control; GKE specialized infra.
63. Block deployment even if aggregate score improves.
64. Gradual traffic % with rollback on SLO breach; shadow = evaluate without user impact.
65. Least-privilege dedicated SA per agent; VPC-SC prevents data exfiltration across perimeter.
66. Prompts and responses; sanitizeUserPrompt / sanitizeModelResponse.
67. Sequential (synchronous) calls — parallel would overlap.
68. Agents fail silently with wrong answers while staying "up".
69. Rejected with error at save; floor is non-weakable minimum.
70. gcloud services enable modelarmor.googleapis.com; log_sanitize_operations=true.
71. gcloud CLI, Python client, REST/curl.
72. Isolated Agent Sandbox; untrusted code must not compromise trusted runtime/host.
73. State persists across calls in same sandbox; TTL resets per call; files as Chunk bytes+MIME.
74. AgentEngineSandboxCodeExecutor for managed enterprise multi-turn.
75. Strategy, Lifecycle, Foundation; AgentOps is not a layer.
76. Revenue, efficiency, cost; compliance is not a lever; smart win = high impact + high feasibility.
77. Distinct auditable per-agent principal for IAM/attribution.
78. Platform/Auth Manager brokers consent and tokens; agent never holds raw credentials.
79. Gemini Enterprise app with connectors + Agent Search grounding.
80. Conversational Agents state flows (+ generative data stores/playbooks).
81. Garden = prebuilt discovery catalog; Registry = govern/register your own.
82. MCP agent-to-tool; A2A agent-to-agent (cards/tasks, cross-vendor).
83. Memory Bank long-term cross-session; session state conversation-scoped.
84. Natural-language instructions that cut flow build time; generative augments flow control.
85. Automating multi-step daily-work flows inside Gemini Enterprise.
86. Permission-aware: retrieves only sources the user may access, with citations.
87. Disable transfers to parent/peers; output_schema agents can't transfer/use tools normally.
88. Grant the individual agent principal; editing platformContainer principalSet over-grants all agents.
