# Agent Architecture

## 1. Runtime, Framework and Harness

| Layer         | Etymology                                                                                         | Purpose                                                                                             | Example         |
| ------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------- |
| **Runtime**   | **Run** (execute) + **Time** (period of execution)                                                | Provides the execution environment, manages state, persistence and orchestration.                   | LangGraph       |
| **Framework** | **Frame** (supporting structure) + **Work** (activity)                                            | Provides a reusable foundation for building agents with models, tools and middleware.               | LangChain       |
| **Harness**   | Old French *harnois* (equipment). Later associated with equipment used to direct a horse's power. | Equips and directs an LLM's intelligence through planning, subagents, tools and context management. | Deep Agents SDK |

- **Runtime:** State, persistence, durable execution, human-in-the-loop.
- **Framework:** Models, tools, agent loop, middleware.
- **Harness:** Planning, subagents, file system, context management.

```mermaid
graph TD
    H["Harness - Deep Agents SDK"] --> F["Framework - LangChain"]
    F --> R["Runtime - LangGraph"]
```
**Runtime** executes. 
**Framework** structures. 
**Harness** equips and directs.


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

### RAG — Extend knowledge

```mermaid
graph LR
    D["Documents"] --> E["Split and Embed"]
    E --> V[("Vector Store")]
    Q["Question"] --> R["Retriever"]
    R --> V
    V --> C["Relevant Context"]
    C --> M["Model"]
    Q --> M
    M --> O["Answer"]
```

### Tool-Calling Agent — Extend capabilities

```mermaid
graph TD
    U["Request"] --> A["Agent"]
    A --> D{"Tool Required?"}
    D -->|Yes| T["Execute Tool"]
    T -->|Result| A
    D -->|No| O["Response"]
```

### Multi-Agent — Delegate responsibilities

```mermaid
graph TD
    U["Task"] --> S["Supervisor"]
    S --> A["Specialist Agent A"]
    S --> B["Specialist Agent B"]
    A -->|Result| S
    B -->|Result| S
    S --> O["Response"]
```

