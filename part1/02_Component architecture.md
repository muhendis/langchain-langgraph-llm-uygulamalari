# LangChain Component Architecture

LangChain provides reusable components for building AI applications, RAG systems, and agents.

## 1. Core Components

| Component | Purpose | Examples |
| --- | --- | --- |
| Models | Reason and generate | Chat models, embedding models |
| Tools | Perform external actions | APIs, databases, functions |
| Memory | Preserve context and state | Conversation history |
| Retrievers | Find relevant information | Semantic search |
| Document Processing | Prepare raw data | Loaders, splitters |
| Vector Stores | Store and search embeddings | Milvus, FAISS |
| Agents | Coordinate models, tools and decisions | Tool-calling agents |

## 2. How Components Work Together

```mermaid
graph TD
    U["User Request"] --> A["Agent"]
    A --> M["Chat Model"]
    M --> A
    A --> T["Tools"]
    T --> A
    A --> S["Memory"]
    S --> A
    A --> R["Retriever"]
    R --> V[("Vector Store")]
    V --> R
    R --> A
    T --> X["External Systems"]
    A --> O["Final Response"]
```

Not every application needs all components. The architecture depends on the use case.

## 3. Common Architecture Patterns

### Pattern 1 — RAG

Retrieve knowledge before generating a response.

**Data ingestion**

```mermaid
graph LR
    D["Data Sources"] --> L["Document Loader"]
    L --> S["Text Splitter"]
    S --> E["Embedding Model"]
    E --> V[("Vector Store")]
```

**Retrieval and generation**

```mermaid
graph TD
    Q["User Question"] --> R["Retriever"]
    R --> V[("Vector Store")]
    V --> C["Relevant Context"]
    Q --> M["Chat Model"]
    C --> M
    M --> O["Final Response"]
```

Example: Enterprise knowledge base chatbot.

### Pattern 2 — Tool-Calling Agent

Decide which tools to use and act on their results.

```mermaid
graph TD
    U["User Request"] --> A["Agent"]
    A --> D{"Tool Required?"}
    D -->|Yes| T["Execute Tool"]
    T --> E["Tool Result"]
    E --> A
    D -->|No| F["Final Response"]
```

Example: An agent that queries Kubernetes APIs.

### Pattern 3 — Multi-Agent System

Delegate complex tasks to specialised agents.

```mermaid
graph TD
    U["Complex Task"] --> S["Supervisor Agent"]
    S --> A["Log Analysis Agent"]
    S --> B["Monitoring Agent"]
    A -->|Result| S
    B -->|Result| S
    S --> F["Coordinated Response"]
```

Example: Autonomous IT operations.

## 4. Key Takeaway

| Component | Responsibility |
| --- | --- |
| Model | Reason and generate |
| Tool | Act |
| Memory | Remember |
| Retriever | Find |
| Vector Store | Store and search |
| Agent | Decide and coordinate |

**RAG** extends knowledge. **Tools** extend capabilities. **Agents** coordinate intelligence and actions.
