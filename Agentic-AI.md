### 1. Foundation Models (Cognition Layer)
### 2. Planning, Reasoning & Control
* Instruction prompt (vis ADK or Playbook) VS flow/page design (Dialogflow)
### 3. Knowledge & Infrastructure
### 4. Infrastructure & Systems
### 5. Tool Use & Action Layer
* OpenAPI, APIgee for external APIs
### 6. Memory Systems
* Short term memory: Session state - Direct access or through callback context
### 7. Agent orchestration and coordination
#### Pattern A: Supervisor / Orchestrator
```User → Orchestrator Agent → Sub-agents (as tools)```
* One central agent:
  * plans tasks
  * routes to specialized agents
* Other agents are treated as tools
#### Pattern B: Handoff (decentralized agents)
```Agent A → hands off → Agent B → Agent C```
* Control is transferred between agents
* User may interact with different agents dynamically
#### Pattern C: Graph-native multi-agent (LangGraph style)
```Router → Planner → Worker → Evaluator → Router (loop)```
* StateGraph
* conditional edges
* shared state object
#### Pattern D: Planner–Executor (hierarchical)
* Planner agent decomposes tasks
* Executors perform subtasks
* Optional evaluator/refiner loop
#### Key coordination “technologies”
* Control flow
  * Graph edges (LangGraph)
  * Conditional routing
  * Loops / retries
* State management
  * Shared state object
  * Memory stores (vector DB, SQL, etc.)
* Communication
  * Tool-calling (structured)
  * Messages (LLM prompts)
  * External signals (events/webhooks)
* Scheduling & execution
  * Sync vs async execution
  * Durable runtime (checkpointing)
* Observability & governance
  * Tracing (LangSmith)
  * Human-in-the-loop
  * Guardrails / validation
#### Overhead of multiple agents
* Exponential Token Consumption: Each agent interaction requires LLM calls
* "Coordination Tax": Agents must share context, update states, and negotiate, which creates a "coordination tax"
* Increased Latency: What should execute in parallel often gets serialized by coordination steps
* Component Failure: The system becomes more fragile
* Deadlocks
* Debugging Difficulty
### 8. Safety, Alignment & Governance
* Design the roles of help desk agents with allowed activities
* Don't expose sensitive information like acc number
### 9. Evaluation & Monitoring
* Monitoring: Tool failure tracking
* Evaluation: Next Route, Tool calls, States, Success criteria, 
  * Simulation environment, Grounded on historical data
  * Test case management/generation
#### Observability? Debugging
If an agent pipeline fails or produces a wrong result, how would you debug it?
* Observability ≠ debugging. 
The question asked about observability first — that's the proactive instrumentation layer (traces, logs, metrics) that makes debugging possible. Distributed tracing (Trace IDs) across agent hops (like OpenTelemetry), structured logging of every tool call and LLM completion, and latency/cost metrics per agent
* Technologies to consider
  * Checkpointing
  * Human in the loop
  * Prompt debugging
  * Evaluation frameworks: LLM as a judge, Regression test
  * Replay & time travel debugging
### 10. Human Interface
* Chat UI
* Feedback loops
