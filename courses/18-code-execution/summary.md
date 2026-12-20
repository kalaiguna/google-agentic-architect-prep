# 18. Build Agents with Code Execution in Gemini for Business (1.25 h) — Section 3/5
- Trusted Agent Runtime (orchestration, credentials) vs isolated Agent
  Sandbox (untrusted generated code). Never run generated code in runtime.
- Sandbox: network containment, tenant isolation, ephemeral TTL
  (resets on each execute_code call), resource limits, no host access.
- State persists across execute_code calls in same sandbox (vars/imports)
  but is not durable storage.
- Files return as Chunk objects (raw bytes + MIME/metadata), not stdout/
  base64 only, not auto-GCS URL — app persists if needed.
- Cleanup: delete Agent Engine force=True cascade-deletes sandboxes.
- ADK: AgentEngineSandboxCodeExecutor for enterprise multi-turn managed
  sandbox (vs BuiltInCodeExecutor); agent loops generate->execute->
  interpret->iterate autonomously.
