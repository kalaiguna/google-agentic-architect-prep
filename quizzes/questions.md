# Practice questions (answers in answers.md)
Paraphrased from course quizzes/knowledge checks for revision.

## Course 4 — Optimize Agent Behavior
1. Why do vague instructions fail? A) model too small B) behavior unspecified, model improvises C) temperature
2. Best fix? A) longer prompt B) structured identity/mission/methodology/boundaries + examples C) more tools
3. Why does unpredictable output break integrations?
4. What does a Pydantic output_schema guarantee?
5. What role do schema field descriptions play?
6. Pro vs Flash: where do you start, and when do you switch?
7. Temperature for extraction/factual tasks?
8. Safety threshold for public/children-facing agents?
9. When do complex tasks need planning before acting?
10. BuiltInPlanner vs PlanReActPlanner: which when?

## Course 6 — Antigravity and Agents CLI
11. In spec-driven development, what is the durable asset?
12. Antigravity manager surface vs editor view: purpose of each?
13. Which ADK model does agents-cli anchor on?
14. Why a session-start prompt?
15. Playground vs eval: qualitative or quantitative, which is which?
16. ADC vs embedded API keys for cloud auth?

## Course 7 — Build Agent Skills
17. Staff copy-paste a 50-page compliance handbook into prompts. Fix? A) bigger context window B) hard-code in system prompt C) static PDF D) package as skill
18. A refund skill never triggers in Antigravity. Likely cause?
19. How do you share a verified local skill with a standalone agent?
20. Pre-deploy verification: playground and eval roles?
21. Organize a skill with pricing table, 500-line script, 4 instructions: what goes where?

## Course 13 — Managed Agents API
22. Control plane vs data plane in Managed Agents API?
23. Why run agents in a sandbox?
24. What does a declarative agent definition contain?
25. How are external tools/data added? (MCP, Skill Registry, GCS mounts)
26. How do interaction results/events reach the client?
27. How is multi-turn state handled? Is the sandbox durable?
28. What are blueprints for?
29. Production hardening essentials? (network, credentials, privilege)

## Course 12 — Deploy Multi-Agent Systems
30. ADK: what kind of framework, which models?
31. What does Gemini Enterprise Agent Platform provide?
32. Function-tool schema comes from what?
33. Session state purpose; state prefixes user:/app:/temp:?
34. Sub-agent routing is driven by what?
35. SequentialAgent vs ParallelAgent vs LoopAgent: when each?
36. Workflow agents: LLM reasoning or deterministic?
37. Transfer/handoff vs AgentTool: who keeps control?
38. Agent Runtime deployment requirements?
39. Two evaluation areas? What is a trajectory?
40. Test file vs evalset?

## Course 11 — Enterprise Databases
41. MCP Toolbox purpose vs direct SQL access for the agent?
42. tools.yaml three sections?
43. How is SQL injection prevented?
44. Toolsets: what do they scope?
45. Where do DB secrets live?
46. Agent -> toolbox call security in production?
47. Exact ID vs fuzzy topic: which tool type?
48. In-DB embedding() + vector index: when/why?

## Courses 15/16 — Evaluate & Hill Climb
49. Why custom evaluation over public benchmarks?
50. Evaluation-driven development order?
51. Deterministic vs human vs autorater: when each?
52. Pairwise vs pointwise judging?
53. Autorater bias mitigations?
54. Adaptive rubrics catch what?
55. Offline vs online evaluation: why both?
56. Hill-climbing loop steps; one variable rule?
57. Optimization layer order by leverage/cost?
58. When redesign instead of tweak?
59. Cost metric that matters; latency percentiles?
60. Automated self-climbing guardrails?

## Course 17 — AgentOps
61. AgentOps lifecycle stages?
62. Runtime selection: Agent Runtime vs Cloud Run vs GKE?
63. CI/CD quality gate behavior on critical regression?
64. Canary + auto-rollback; shadow traffic purpose?
65. Per-agent identity and VPC-SC purpose?
66. Model Armor screens what, via which APIs?
67. Trace staircase pattern means what?
68. Why alert on quality/drift, not only uptime?

## Courses 20/18/3/5 + labs — Security & Strategy
69. Template weaker than floor settings: what happens on save?
70. Enable Model Armor API command? Full sanitize logging flag?
71. Model Armor supported access methods?
72. Sandbox vs runtime: where does generated code run, why?
73. Sandbox state/TTL behavior; file outputs format?
74. AgentEngineSandboxCodeExecutor vs BuiltIn: enterprise choice?
75. Transformation framework three layers? Which is NOT a layer?
76. Value levers; which is NOT a lever? Smart win definition?
77. Agent Identity vs shared service account?
78. Auth Manager OAuth: who holds tokens/credentials?

## Course 2 — Understand Google Cloud Agents
79. Employee search over Drive/SharePoint, no bespoke logic: which tool?
80. Customer voice flow needing deterministic control/compliance: which?
81. Agent Garden vs Agent Registry?
82. MCP vs A2A?
83. Memory Bank vs session state?
84. Playbooks in Conversational Agents do what?
85. Workflow Builder is for what?
86. Agent Search ACL behavior?
87. output_schema agent transfer restriction (badge 10)?
88. principal:// vs principalSet:// grant pitfall (badge 21)?
