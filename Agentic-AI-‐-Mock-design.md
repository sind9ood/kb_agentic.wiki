## Question
You're a senior engineer at a fintech company. Your team is tasked with building an agentic loan underwriting system. The system must:

Accept a loan application as input
Automatically gather data from credit bureaus, internal DBs, and third-party risk APIs
Coordinate multiple specialist agents (credit risk, fraud detection, compliance)
Produce a final approve/deny recommendation with an auditable reasoning trail
Meet strict latency (<10s) and regulatory compliance requirements

Walk me through how you'd design this system. Cover agent architecture, orchestration, data flow, observability, and anything you'd flag as a risk.