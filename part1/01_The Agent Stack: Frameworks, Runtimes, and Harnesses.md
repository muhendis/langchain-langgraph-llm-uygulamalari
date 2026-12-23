# **Agent Runtime, Framework and Harness**

## **1. Agent Runtime — LangGraph**

**Etymology:** Run (execute) + Time. The environment in which a system executes.

The execution and orchestration layer for agents.

- State management and persistence
- Durable execution and failure recovery
- Workflow orchestration
- Human-in-the-loop
- Streaming

**When to use:** Complex, long-running, stateful workflows requiring fine-grained control.

**Alternatives:** Temporal, Inngest.

## **2. Agent Framework — LangChain**

**Etymology:** Frame (structure) + Work. A supporting structure upon which something is built.

The development layer that simplifies building agents.

- Model and tool integrations
- Agent loop
- Middleware
- Standard abstractions

**When to use:** Rapid agent development and standardisation across engineering teams.

**Alternatives:** OpenAI Agents SDK, Google ADK, CrewAI, LlamaIndex.

## **3. Agent Harness — Deep Agents SDK**

**Etymology:** Old French *harnois*, meaning equipment or harness. Originally used to equip and direct the power of a horse.

The capability layer that equips agents to perform complex tasks autonomously.

- Planning and task management
- Subagent delegation
- File system operations
- Context and token management
- Predefined tools and prompts

**When to use:** Autonomous agents handling complex, multi-step, non-deterministic tasks.

**Alternatives:** Claude Agent SDK.

## **Comparison**

|                   | Runtime       | Framework   | Harness          |
| ----------------- | ------------- | ----------- | ---------------- |
| Primary purpose   | Execute       | Build       | Equip and direct |
| Abstraction level | Low           | Medium      | High             |
| Main focus        | Orchestration | Development | Autonomy         |
| Example           | LangGraph     | LangChain   | Deep Agents      |

## **Architecture**

**Agent Harness — Deep Agents**

Planning · Subagents · Context · Tools

**Agent Framework — LangChain**

Models · Integrations · Agent Loop

**Agent Runtime — LangGraph**

Execution · State · Persistence · Orchestration

*The diagram represents the LangChain ecosystem.*

## **Key Takeaway**

- **Runtime** executes the agent.
- **Framework** provides the structure to build the agent.
- **Harness** equips and directs the agent to accomplish complex tasks autonomously.
