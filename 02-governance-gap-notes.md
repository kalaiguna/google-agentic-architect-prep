# Governance gap notes (exam guide topics absent from path materials)
Source: Google Cloud docs (Agent Gateway managed overview).
- Agent Gateway: fully managed traffic governance/security enforcement
  for agents in Agent Runtime + Gemini Enterprise; access rules, mTLS
  termination, safety guardrails.
- Two modes: Client-to-Agent (ingress; client/user identity) and
  Agent-to-Anywhere (egress; workload-bound agent identity, SPIFFE ID
  or WIF token).
- Agent Registry: registers outbound destinations (tools, MCP servers,
  agents) for Agent-to-Anywhere; gateway verifies destination is
  registered, enabling per-resource/tool-level policy. Unregistered
  destination needs explicit IAM policy targeting its URL.
- Enforcement chain (egress): intercept -> IAP evaluates IAM Unified
  Access Policies (iap.resources.egressViaIAP) + Principal Access
  Boundary policies -> Registry verification -> allow/deny.
- Principal Access Boundary (PAB): caps which resources an identity is
  eligible to access at all, regardless of granted roles — isolation to
  designated boundary. (Allow policies grant; PAB limits eligibility;
  deny policies block specific permissions.)
- Mental model: Identity = who (Agent Identity SPIFFE principal);
  Registry = what destinations are approved; Policies = what allowed
  (IAM/PAB/UAP); Gateway = where enforced. Model Armor screens content,
  not destinations; VPC-SC controls data perimeter.
