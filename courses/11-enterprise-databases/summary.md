# 11. Build AI Agents with Enterprise Databases (4 h, Adv) — Section 3/5
- Three-tier secure pattern: ADK agent -> MCP Toolbox for Databases
  (Cloud Run, private) -> AlloyDB. Agent never holds DB credentials
  or raw SQL; only approved parameterized tools.
- tools.yaml: sources (alloydb-postgres/cloud-sql/bigquery...),
  tools (named parameterized postgres-sql ops), toolsets (least-
  privilege groups per agent). Secrets via Secret Manager, never yaml.
- Auth: per-tier service accounts (toolbox-identity: alloydb.client,
  secretmanager.secretAccessor, serviceusage.serviceUsageConsumer;
  deployer needs iam.serviceAccountUser); Cloud Run private ingress
  + IAM identity token agent->toolbox; VPC connector to AlloyDB.
  allow-unauthenticated = lab shortcut only.
- Vector search in AlloyDB: pgvector + google_ml_integration
  embedding() in SQL; <=> cosine/L2; ivfflat index (lists=100) or
  ScaNN at scale. Hybrid: structured WHERE filters + vector ranking.
- Tool design: exact lookup tool + semantic search tool; agent picks
  by query type; descriptions drive selection; bound parameters
  prevent SQL injection.
- ADK: toolbox-core ToolboxSyncClient(url).load_toolset(name).
- Gotchas: regional Gemini endpoint 404 -> GOOGLE_CLOUD_LOCATION=global;
  IAM propagation 403s; missing vector extension/GRANT; no index =
  slow scans; test tools standalone before agent integration.
