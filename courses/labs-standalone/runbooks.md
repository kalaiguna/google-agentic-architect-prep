# Standalone lab runbooks (5 credits each)
## 19. Secure Agent Tools with Agent Identity and Auth Manager (1.5 h)
Agent Identity = distinct per-agent principal (IAM + audit attribution,
not shared SA). Auth Manager OAuth connector brokers consent/tokens;
agent never holds raw user credentials/long-lived secrets; least-
privilege scopes; verify authorized call succeeds, over-scoped denied.
## 14. Build, Run, and Harden Agents with Managed Agents API (1 h)
Declarative agent (model/instructions/tools-MCP/skills/GCS mounts) ->
streaming multi-turn interactions -> harden: egress restriction,
downscoped P4SA credentials, minimal tool/skill surface, verify
disallowed access fails. Control plane vs sandbox data plane.
## 8. Use Skills with ADK Agents (1.5 h)
SKILL.md package + scripts/references/assets; progressive disclosure;
test trigger vs non-trigger prompts; iterate description if misfires.
## Gap flag
Principal Access Boundary, Agent Gateway, Agent Registry: NOT covered
in path materials extracted so far — source from Google docs separately.
