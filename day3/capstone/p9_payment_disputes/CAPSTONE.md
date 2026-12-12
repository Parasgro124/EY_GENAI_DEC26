# Capstone #9 Payments Exception, Dispute & Chargeback Resolution Agent

Name: ____________ · Lab VM: hgenai__ · Date: 12 Dec 2026

> ✏️ How to fill this: write short, plain sentences under each heading (25+ words per section).
> The lines starting with > are hints — they do not count. EY scores this document with the evaluation sheet.
> Tip: run `python day3/labs/lab7_capstone.py` first — it writes graph.mmd and eval_report.md that you can paste here.

## 1. Problem and user
> ✏️ (Problem relevance, 15%) Who is the user (Payments Operations analyst)? What do they do by hand today, how often, and why does it matter
> to the bank (time, risk, money, customer)? One line on what is OUT of scope.
The primary user is a Payments Operations analyst at Meridian who manually investigates UPI, card, ATM, wire, refund and chargeback exceptions. The agent reduces repeated evidence gathering and helps apply policy consistently across payment dispute cases D-301 to D-307. It matters because faster, accurate triage limits customer losses, regulatory risk, SLA compensation and operational handling costs. This kit is not an execution system and does not directly move money or authorize reversals.

## 2. Architecture
> ✏️ (Architecture, 20%) Paste the Mermaid diagram from graph.mmd between ```mermaid fences, then explain the flow in
> 4-6 lines: understand → analyse (rules) → work (agent + tools) → guardrail → human approval → finalize.
```mermaid
graph TD
    START --> understand
    understand --> analyse
    understand --> refuse
    analyse --> work
    work --> guardrail
    guardrail --> human_review
    guardrail --> finalize
    human_review --> finalize
    refuse --> END
    finalize --> END
```
The understand node validates the request and extracts a case ID and task. The analyse node applies deterministic classification, duplicate checks and SLA rules before any model drafting. The work node uses tools for case records, transaction evidence, policy and SLA details. The guardrail rejects unsafe or incomplete drafts before they reach the customer. High-risk cases pause at human review, and the approved or rejected decision is recorded in the final response and audit trail.

## 3. Integration points and design decisions
> ✏️ (Architecture, 20%) List the data sources / systems behind each tool and what they would be in production
> (core banking API, ERP, document store, vector DB…). Explain 2-3 decisions: why rules in code and not in the prompt,
> why an agent here (and where you did NOT use one), why this approval step.
The case tool represents a core banking or disputes case API, while related transactions would query the payments ledger or transaction warehouse. Policy lookup represents an approved policy repository, and SLA lookup would integrate a case-management service or calculated operational clock. In production, recurring patterns would come from the payment event stream and merchant acquirer data, while customer communication could use a governed template service. Classification and SLA calculations remain in code because they are auditable, testable and should not vary with model wording. An agent is appropriate for evidence selection and customer-draft synthesis, but money movement remains a deterministic downstream operation. Senior approval is required for high-value, fraud, settlement mismatch and compensation cases to enforce control and accountability.

## 4. How to run
> ✏️ (Technical implementation, 20%) Exact commands to run the checker and the UI, the Python packages, the .env keys
> needed (names only, never the values), and the folder structure.
Run the P9 checker with `python day3/labs/lab7_capstone.py --kit p9_payment_disputes`, then start the interface with `streamlit run day3/capstone/ui.py --server.port 8502`. The project uses Python packages including LangChain, LangGraph, Pydantic, Streamlit and OpenAI-compatible Azure tooling. Configure environment variables for `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY` and `AZURE_OPENAI_DEPLOYMENT`; other repository settings may also be needed by the shared environment. Key files are the kit agent, tests, sample JSON and policy data under `day3/capstone/p9_payment_disputes/`, with shared graph utilities in `kitbase.py`.

## 5. Agentic depth
> ✏️ (Agentic depth, 15%) Tools and what each one does, multi-step reasoning (which tools it chains), RAG / document
> search if used, memory (thread / checkpointer), and the human-in-the-loop interrupt.  This kit: rules-based classification, SLA clock and compensation, policy-grounded resolution, senior ops approval.
The agent chains classification and SLA analysis with case lookup, related-transaction evidence, policy lookup and optional recurring-pattern analysis. Its tools retrieve the case, detect duplicate debits, read the disputes policy, calculate TAT and compensation, and find repeated merchant failures. Policy text is supplied by a local file in this prototype rather than a vector database. The graph uses an in-memory LangGraph checkpointer so a thread can pause at the human-review interrupt and resume with an approval decision. The final implementation should replace the memory saver with a persistent checkpointer for retries and durable approval workflows.

## 6. Enterprise readiness
> ✏️ (Enterprise readiness, 10%) Where it runs (Azure, on-prem), how it connects to enterprise systems, how it scales
> (stateless API + Postgres checkpointer, queue for approvals), cost per request (from eval_report.md), latency,
> what happens if the model is down.
The application can run in Azure Container Apps or Kubernetes, with an API container connecting to core banking, case management, a transaction warehouse and an approved policy store. Stateless API replicas should share a PostgreSQL LangGraph checkpointer, secrets vault and approval queue rather than process-local state. Horizontal scaling supports more requests, while model calls and tool integrations should use authentication, retries and bounded timeouts. The evaluation report provides this run's cost and latency. If the model is unavailable, deterministic classification, retrieval and refusal behavior should continue, and customer-facing drafting should queue or fall back to a controlled template.

## 7. Governance and evaluation
> ✏️ (Governance 10% + output quality 5%) Guardrails (input, action, output), who approves what, the audit trail,
> data privacy (PII masking, no real customer data). Paste the golden-test table from eval_report.md and say what failed and why.
Input handling detects prompt injection and masks PII before LLM reasoning. Deterministic rules and output guards verify case identifiers and prohibit unsupported immediate refund promises. High-value, fraud, settlement and compensation decisions require senior operations approval. The graph records understand, analyse, work, guardrail, review and finalize steps in an audit trail, with reviewer identity and decision notes. The exercise uses synthetic customer and transaction data and must not use real customer information. The golden-test table is stored in `eval_report.md`; passing results demonstrate evidence quality and refusal behavior, while unresolved failures should be investigated against their listed problems before presentation.

## 8. Limitations and next steps
> ✏️ (Documentation 5%) Be honest: 3 limitations you saw, and 3 next steps to take this to production.
The prototype uses synthetic JSON and a local policy file, so it does not prove live banking integration or final data quality. The in-memory checkpointer is not durable across restarts, and model output can vary despite deterministic rules and guardrails. It also measures only a small set of golden cases rather than broad operational, jurisdictional or adversarial performance. Production next steps are to add authenticated core-banking APIs and persistent approval storage, expand regression and security tests, and implement PII retention controls. Monitoring, drift checks, cost budgets and a complete runbook should also be introduced before deployment.
