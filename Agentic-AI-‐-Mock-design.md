## Question
You're a senior engineer at a fintech company. Your team is tasked with building an agentic loan underwriting system. The system must:

Accept a loan application as input
Automatically gather data from credit bureaus, internal DBs, and third-party risk APIs
Coordinate multiple specialist agents (credit risk, fraud detection, compliance)
Produce a final approve/deny recommendation with an auditable reasoning trail
Meet strict latency (<10s) and regulatory compliance requirements

Walk me through how you'd design this system. Cover agent architecture, orchestration, data flow, observability, and anything you'd flag as a risk.

## Answer
### Agent architecture
* Document parser
* Planning agent 
* Special agents (for credit check, fraud detection, compliance check)
* Decision-making agent
* MCP / A2A

### Orchestration & Data flow
* planning agent first, then fanning out specialist agents in parallel is the optimal pattern for the <10s latency constraint
* Planning agent as orchestrator — correct architectural choice, separating routing logic from execution logic
* Fallback process in failure mode

### Observability
* The audit trail requirement was largely unaddressed — and in fintech/regulated industries, this is often the hardest requirement. Every agent decision, tool call, data source queried, and reasoning step needs to be logged with a trace ID for regulatory review. This is where OpenTelemetry + immutable append-only logs become critical
* Human-in-the-loop escalation path — what happens for borderline cases (e.g. credit score right on the threshold)? A senior design has a confidence threshold below which the system escalates to a human underwriter rather than auto-deciding.

### Other considerations
* Latency consideration
* Data privacy & compliance — you're passing PII (SSN, financial data) between agents. How is that scoped? Agents should operate on minimal data, and inter-agent communication should be encrypted. In a regulated fintech context, this is a flag interviewers specifically listen for.

