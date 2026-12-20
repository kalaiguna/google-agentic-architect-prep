# Diagrams (Mermaid, redrawn)

## Multi-agent orchestration
```mermaid
flowchart TD
  U[User] --> R[Root coordinator LlmAgent]
  R -->|description routing / transfer| A[Specialist A + tools]
  R -->|AgentTool: parent retains control| B[Specialist B]
  R --> S[SequentialAgent: Researcher -> Writer -> Editor]
  S -. output_key / session state .-> S
  R --> P[ParallelAgent fan-out] --> Y[Synthesizer merge]
  R --> L[LoopAgent Generator-Critic, max_iterations]
```

## Secure enterprise database agent
```mermaid
flowchart LR
  U[User] --> AG[ADK agent, own identity]
  AG -->|identity-token HTTPS, private ingress| TB[MCP Toolbox on Cloud Run<br/>tools.yaml: sources/tools/toolsets]
  TB -->|parameterized SQL only| DB[(AlloyDB<br/>structured + vector column, ivfflat)]
  SM[Secret Manager] -.-> TB
  IAM[IAM least privilege] -.-> AG
  IAM -.-> TB
```

## Evaluation + hill-climb loop
```mermaid
flowchart TD
  G[Golden dataset, versioned] --> H[Eval harness<br/>deterministic + autorater + trajectory]
  H --> C{CI gate: critical metrics OK?}
  C -->|pass| D[Canary deploy, traffic split]
  C -->|fail| F[Failure slicing / trajectory diagnosis]
  D --> M[Online monitoring: sampled autorater, drift, quality alerts]
  M --> F
  F --> X[One change at chosen layer] --> H
```

## Governance stack
```mermaid
flowchart TD
  subgraph VPC[VPC-SC perimeter]
    GW[Agent Gateway<br/>ingress + egress enforcement]
    AG[Agent, Agent Identity SPIFFE principal]
    MA[Model Armor prompt+response screening]
    GW --> AG --> MA
  end
  REG[Agent Registry: approved tools/MCP/agents] -.-> GW
  POL[IAM + Principal Access Boundary + Unified Access Policies] -.-> GW
  AG -->|OAuth via Auth Manager| T[Tools / APIs]
```

## Managed Agents sandbox
```mermaid
flowchart LR
  C[Client] --> CP[Control plane<br/>blueprint: model, tools, skills, mounts, policy]
  CP --> SB[Ephemeral sandbox<br/>isolated network, downscoped P4SA]
  SB -->|streamed events| C
  SB --> GCS[(Artifacts persisted to GCS)]
```
