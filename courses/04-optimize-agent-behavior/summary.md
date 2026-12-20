# 4. Optimize Agent Behavior (1 h, Intro) — Section 3
- Instruction = behavior specification. Structured pattern: Identity +
  Mission + Methodology + Boundaries + few-shot examples. Reusable
  parameterized templates > one-off prompts.
- Inconsistent behavior -> fix instruction structure before changing model.
- Structured output: Pydantic BaseModel + Field descriptions passed as
  LlmAgent output_schema = validated contract to downstream systems.
  Free text breaks integrations; never regex-parse agent output.
- Model per task: Gemini Pro = quality baseline/complex reasoning;
  Flash = cost/latency for simple high-volume. Start Pro, downgrade if
  quality holds.
- Temperature: 0.0-0.3 facts/extraction/code; 0.4-1.0 balanced chat;
  higher = creative. Safety: BLOCK_LOW_AND_ABOVE strictest (public/
  children), BLOCK_MEDIUM_AND_ABOVE standard business, permissive only
  deliberately for internal tools.
- Planning: BuiltInPlanner (native Gemini thinking) for multi-step
  dependent tasks; PlanReActPlanner for non-thinking models. No planner
  for trivial tasks (latency/cost overhead).
- APIs: google.adk.agents.LlmAgent(name, model, instruction,
  output_schema, generate_content_config, planner);
  google.genai.types.GenerateContentConfig; google.adk.planners.*
