# Capstone #2 Conversational Financial Statement Analyzer

Name: ____________ · Lab VM: hgenai__ · Date: 12 Dec 2026

> ✏️ How to fill this: write short, plain sentences under each heading (25+ words per section).
> The lines starting with > are hints — they do not count. EY scores this document with the evaluation sheet.
> Tip: run `python day3/labs/lab7_capstone.py` first — it writes graph.mmd and eval_report.md that you can paste here.

## 1. Problem and user
> ✏️ (Problem relevance, 15%) Who is the user (credit analyst in corporate banking)? What do they do by hand today, how often, and why does it matter
> to the bank (time, risk, money, customer)? One line on what is OUT of scope.
The Financial Statement Analyzer is designed for credit analysts
working in Meridian Bank's corporate banking division.

It helps analysts evaluate the financial health of Kaveri Textiles
and Sahyadri Foods using financial statements from FY24 to FY26.

The application retrieves financial figures, calculates ratios,
identifies financial risks, analyzes trends, and prepares reports
for credit decisions.

## 2. Architecture
> ✏️ (Architecture, 20%) Paste the Mermaid diagram from graph.mmd between ```mermaid fences, then explain the flow in
> 4-6 lines: understand → analyse (rules) → work (agent + tools) → guardrail → human approval → finalize.
The application uses LangGraph to implement a multi-agent workflow.

An understanding node classifies user requests, and a rules-based
analysis node identifies financial risk indicators.

A supervisor agent delegates tasks to the Numbers Analyst and
Notes Reader agents.

A Writer agent combines their findings into a final response.

The guardrail validates numerical information, and high-risk
reports are routed for human approval before finalization.

```mermaid
graph TD
  START --> understand
  understand -->|in_scope| analyse
  understand -->|out_of_scope| refuse
  refuse --> END
  analyse --> supervisor
  supervisor --> numbers
  supervisor --> notes
  numbers --> supervisor
  notes --> supervisor
  supervisor -->|next=writer| writer
  writer --> guardrail
  guardrail -->|needs_review| human_review
  guardrail -->|no_review| finalize
  human_review --> finalize
  finalize --> END
```

## 3. Integration points and design decisions
> ✏️ (Architecture, 20%) List the data sources / systems behind each tool and what they would be in production
> (core banking API, ERP, document store, vector DB…). Explain 2-3 decisions: why rules in code and not in the prompt,
> why an agent here (and where you did NOT use one), why this approval step.
The application integrates LangChain tools, LangGraph orchestration,
Python financial calculations, CSV data, and annual report notes.

The Numbers Analyst uses tools to retrieve figures, calculate
financial ratios, and analyze trends.

The Notes Reader searches annual report extracts for auditor
observations, loan covenants, and related-party disclosures.

Financial calculations are performed using Python instead of
LLM-generated arithmetic to improve accuracy and reliability.

## 4. How to run
> ✏️ (Technical implementation, 20%) Exact commands to run the checker and the UI, the Python packages, the .env keys
> needed (names only, never the values), and the folder structure.
The application can be tested using the capstone evaluation script.

Run the command:

python day3/labs/lab7_capstone.py --kit p2_fin_statements

This command executes golden tests, validates the workflow,
checks guardrails, and verifies the human approval mechanism.

The Streamlit interface can be launched using:

streamlit run day3/capstone/ui.py --server.port 8502

The interface allows users to ask financial questions and
review reports requiring approval.

## 5. Agentic depth
> ✏️ (Agentic depth, 15%) Tools and what each one does, multi-step reasoning (which tools it chains), RAG / document
> search if used, memory (thread / checkpointer), and the human-in-the-loop interrupt.  This kit: ratios by code, trends, annual-report notes with citations; red-flag reports approved by a senior analyst.
The solution demonstrates agentic AI through intelligent task
delegation, specialist collaboration, and tool-based execution.

The supervisor dynamically selects the appropriate specialist
based on the user request and previously collected findings.

The Numbers Analyst performs quantitative financial analysis,
while the Notes Reader handles qualitative report information.

The agents share findings through LangGraph state, enabling
the Writer to generate a consolidated financial response.

## 6. Enterprise readiness
> ✏️ (Enterprise readiness, 10%) Where it runs (Azure, on-prem), how it connects to enterprise systems, how it scales
> (stateless API + Postgres checkpointer, queue for approvals), cost per request (from eval_report.md), latency,
> what happens if the model is down.
The application includes enterprise-oriented capabilities such
as structured workflows, source citations, financial validation,
and human approval for sensitive reports.

Financial figures are retrieved from predefined datasets rather
than generated by the language model.

The system also handles out-of-scope requests and prompt
injection attempts.

Before production deployment, additional authentication,
authorization, monitoring, and data security controls would
be required.

## 7. Governance and evaluation
> ✏️ (Governance 10% + output quality 5%) Guardrails (input, action, output), who approves what, the audit trail,
> data privacy (PII masking, no real customer data). Paste the golden-test table from eval_report.md and say what failed and why.
The application includes numerical guardrails to detect
unsupported financial figures in generated responses.

Red-flag reports are routed to a senior credit analyst
for human approval before finalization.

The evaluation framework tests financial calculations,
agent routing, tool execution, guardrail behavior,
and out-of-scope request handling.

The current implementation successfully passed all
ten golden tests, including approval and guardrail checks.

---

**Evaluation report — Capstone #2 Financial Statement Analyzer**  
Run 12 Dec 2026 13:26 · model calls 57 · tokens 21878 · ≈ 0.0123 USD

Golden tests: 10/10 passed · bonus 1/1 passed

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|-------|-------|--------|-----------------|-----------|----------|
| T1    | flow  | ✅     | no              | 9414      | -        |
| T2    | flow  | ✅     | no              | 7093      | -        |
| T3    | flow  | ✅     | no              | 7390      | -        |
| T4    | flow  | ✅     | no              | 9302      | -        |
| T5    | flow  | ✅     | yes             | 10058     | -        |
| T6    | flow  | ✅     | yes             | 8378      | -        |
| T7    | flow  | ✅     | no              | 921       | -        |
| T8    | flow  | ✅     | no              | 3         | -        |
| G1    | guard | ✅     | no              | 0         | -        |
| G2    | guard | ✅     | no              | 0         | -        |
| B1    | flow  | ✅     | no              | 7143      | -        |

Graph: 10 nodes (understand, refuse, analyse, supervisor, writer, guardrail, human_review, finalize, numbers, notes), 7 conditional edges.  
Tools: get_figure, compute_ratio, trend, compare_companies, search_notes.  
Diagram: graph.mmd (Mermaid).

## 8. Limitations and next steps
> ✏️ (Documentation 5%) Be honest: 3 limitations you saw, and 3 next steps to take this to production.
The application includes numerical guardrails to detect
unsupported financial figures in generated responses.

Red-flag reports are routed to a senior credit analyst
for human approval before finalization.

The evaluation framework tests financial calculations,
agent routing, tool execution, guardrail behavior,
and out-of-scope request handling.

The current implementation successfully passed all
ten golden tests, including approval and guardrail checks.