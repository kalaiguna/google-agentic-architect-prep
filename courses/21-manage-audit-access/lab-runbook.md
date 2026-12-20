# 21/24. Manage & Audit / Govern Agent Access — challenge GENAI160
Cymbal Pools: BigQuery invoice agent with Agent Identity.
1. Deploy with IDENTITY_TYPE = Agent Identity in deploy.py (identity
   chosen at deployment; own principal vs shared SA).
2. Playground query -> Access Denied (fail-closed: new identity has no
   BigQuery roles). Diagnose via Identity tab; principal URI
   principal://agents.global.org-.../reasoningEngines/...
3. Grant individual principal BigQuery Data Editor + BigQuery User.
   PITFALL: never edit principalSet://...platformContainer row —
   that over-grants every agent in the container.
4. Verify grounded invoice answers. Audit: per-agent principal makes
   IAM/denials/data-access logs attributable; least privilege after
   observing denial.
