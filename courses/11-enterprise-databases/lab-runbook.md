# Lab runbook — course 11 (1 credit, 1.5 h)
Build a Foundational AI Agent with Secure Database Access (Cymbal insurance):
1. Data: AlloyDB, enable vector ext, GRANT embedding(), table
   customer_records_data, load records, UPDATE embeddings, top-10
   similarity query, ivfflat index lists=100.
2. API: toolbox-identity SA + roles, Secret Manager password, toolbox
   v0.12.0, tools.yaml (get_record_by_id + find_similar_customer_records
   in customer_data_tools toolset), local run :8080, VPC connector,
   deploy toolbox image to Cloud Run, capture SECURE_API_URL.
3. Agent: pip google-adk toolbox-core, adk create multi_tool_agent
   (Vertex, global), ToolboxSyncClient.load_toolset, adk run; test
   semantic search, exact ID lookup (POL-...), fraud topic search.
