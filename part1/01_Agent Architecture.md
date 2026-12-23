# Agent Architecture

## 1. Runtime, Framework and Harness

| Layer         | Etymology                                                                   | Purpose                                                                                             | Example         | Alternatives                                                     |
| ------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------- | ---------------------------------------------------------------- |
| **Runtime**   | **Run** (execute) + **Time** (execution period)                             | Manages execution, state, persistence and workflow orchestration.                                   | LangGraph       | Temporal, Inngest                                                |
| **Framework** | **Frame** (supporting structure) + **Work** (activity)                      | Provides reusable components for building agents, including models, tools and middleware.           | LangChain       | OpenAI Agents SDK, Google ADK, CrewAI, LlamaIndex, Vercel AI SDK |
| **Harness**   | Old French *harnois* (equipment). Equipment used to direct a horse's power. | Equips and directs an LLM's intelligence through planning, subagents, tools and context management. | Deep Agents SDK | Claude Agent SDK, Manus                                          |

*Alternatives serve similar architectural purposes but do not necessarily provide equivalent capabilities.*

**Runtime** executes. 
**Framework** structures. 
**Harness** equips and directs.

```mermaid
graph TD
    H["Harness - Deep Agents SDK"] --> F["Framework - LangChain"]
    F --> R["Runtime - LangGraph"]
```



## 2. Core Components

| Component | Responsibility |
| --- | --- |
| Model | Reason and generate |
| Tool | Perform external actions |
| Memory | Preserve context and state |
| Retriever | Find relevant knowledge |
| Vector Store | Store and search embeddings |
| Document Processing | Load and split data |
| Agent | Decide and coordinate |

```mermaid
graph TD
    U["User Request"] --> A["Agent"]
    A --> M["Model"]
    A --> T["Tools"]
    A --> S["Memory"]
    A --> R["Retriever"]
    R --> V[("Vector Store")]
```

## 3. Common Patterns

### 3.1 RAG — Extend Knowledge

**Telco Example:** A customer asks about roaming charges.
The system retrieves relevant tariff documents and generates an answer.

```mermaid
graph LR
    Q[Question] --> R[Retriever]
    R --> K[Knowledge Base]
    K --> M[LLM]
    Q --> M
    M --> A[Answer]
```

### 3.2 Tool-Calling Agent — Extend Capabilities

**Telco Example:** A customer asks why their bill increased.
The agent checks billing, CRM and usage APIs to explain the charges.

```mermaid
graph TD
    U[Customer Request] --> A[Agent]
    A --> B[Billing API]
    B --> A
    A --> C[CRM API]
    C --> A
    A --> D[Usage API]
    D --> A
    A --> R[Response]
```

### 3.3 Multi-Agent — Delegate Responsibilities

**Telco Example:** A network outage occurs.
A supervisor delegates network, log and customer impact analysis
to specialist agents.

```mermaid
graph TD
    I[Network Incident] --> S[Supervisor Agent]
    S --> N[Network Agent]
    S --> L[Log Analysis Agent]
    S --> C[Customer Impact Agent]
    N -->|Results| S
    L -->|Results| S
    C -->|Results| S
    S --> R[Recommended Action]
```

### Pattern Comparison

| Pattern | Telco Example | Purpose |
| --- | --- | --- |
| RAG | Roaming information | Retrieve knowledge |
| Tool-Calling | Billing enquiries | Access live systems |
| Multi-Agent | Network incident management | Coordinate specialised tasks |
