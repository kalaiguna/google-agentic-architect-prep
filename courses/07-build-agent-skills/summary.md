# 7. Build Agent Skills with Google (2.25 h, Interm) — Sections 2/3
- Skill = folder: SKILL.md (YAML name+description, Markdown procedure)
  + scripts/ (deterministic code) + references/ (dense docs on demand)
  + assets/. Open standard, portable across Antigravity/ADK harnesses
  unchanged — drop into skills/ directory.
- Progressive disclosure: startup reads frontmatter only; body loads on
  trigger; references load when needed. Prevents context overload.
- Triggering is description-driven keyword matching: vague/missing
  description = skill never fires, however good the body.
- Skill vs tool vs system prompt: procedure vs capability vs always-on
  identity. Occasional large procedure -> skill, not system prompt,
  not just a bigger context window.
- Layout rule: concise procedure in SKILL.md, tables in references/,
  deterministic computation in scripts/ (never LLM-estimate).
- Scale/share via registry publish/search/install; built-in Google
  skills (e.g. ADK skills) complement custom ones via agents-cli.
- Pitfalls: credentials in frontmatter, stuffing body, swapped
  scripts/references, converting to Python endpoints unnecessarily.
