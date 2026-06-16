# Deep Agent Refund Assistant

This sample uses the `deepagents.create_deep_agent` API for a more orchestrated
refund assistant with planning, subagents, and working artifacts. The included
evals run locally without API keys by using a deterministic path over stubbed
tools.

## Architecture

This sample models a customer-support refund workflow as a **Deep Agent** with
specialized subagents, stubbed backend tools, and a dual execution mode so evals
can run without an LLM.

### High-level flow

```mermaid
flowchart TD
    Input[Customer case: order_id, reason, message]
    Router{USE_LLM?}

    Input --> Router

    Router -->|No| Det[deterministic_refund_assistant]
    Router -->|Yes| Deep[Deep Agent orchestrator]

    Det --> T1[check_order_status]
    Det --> T2[lookup_refund_policy]
    Det --> T3[log_refund_decision]
    Det --> Art[Working artifacts: plan.json, decision_note.json]

    Deep --> SA1[policy-reviewer subagent]
    Deep --> SA2[customer-response-writer subagent]
    Deep --> T1
    Deep --> T2
    Deep --> T3
    Deep --> Art

    T1 --> T2
    T2 --> Draft[Customer response]
    Draft --> T3
    T3 --> Output[JSON: decision, policy_code, rationale, customer_response]
```

### Components

| File | Role |
|------|------|
| `agent.py` | Orchestration entry point: builds the Deep Agent, runs the deterministic fallback, and defines subagent specs |
| `tools.py` | Stubbed backend: in-memory orders, policy engine, and decision audit log |
| `config.py` | Environment-driven settings (`MODEL_ID`, `OPENAI_API_KEY`, `USE_LLM`) |
| `evals.py` | Local eval harness over `sample_cases.json` with five grading metrics |
| `sample_cases.json` | Golden test cases with expected decisions and policy codes |

### Orchestrator and subagents

The LLM path uses `deepagents.create_deep_agent` with a main **refund operations
agent** and two delegated subagents:

1. **policy-reviewer** — Calls `lookup_refund_policy` and returns a decision
   recommendation (`decision`, `policy_code`, `rationale`). Does not write
   customer copy.
2. **customer-response-writer** — Drafts a short, empathetic customer-facing
   message from an already-made decision. Does not change the decision or policy
   code.

The orchestrator owns the full workflow: plan the work, verify the order, apply
policy, decide (`refund` / `escalate` / `deny`), draft a response, and log the
outcome. It can also persist concise audit notes in working files (for example
`/plan.json` and `/decision_note.json`).

### Tools (stubbed backend)

Three tools stand in for real integrations:

- **`check_order_status`** — Looks up order metadata (status, delivery age,
  amount, flags) from an in-memory `ORDERS` store.
- **`lookup_refund_policy`** — Deterministic rules engine that maps order state +
  reason to one of `refund`, `escalate`, or `deny` with a `policy_code` (for
  example `DELIVERED_30_DAY_DEFECT`, `CHARGEBACK_OPEN`, `OUTSIDE_RETURN_WINDOW`).
- **`log_refund_decision`** — Appends the final decision to an in-memory
  `DECISION_LOG` for auditability.

### Dual execution modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Deterministic** (default) | `USE_LLM=0` or unset | Runs a fixed pipeline in `deterministic_refund_assistant`: verify order → apply policy → draft response → log. Produces structured output with `tool_trace` and `artifacts`. No API key required. |
| **LLM (Deep Agent)** | `USE_LLM=1` | Builds the Deep Agent harness and invokes it with the customer message. The model plans, delegates to subagents, calls tools, and returns compact JSON. |

Both modes share the same tools and policy logic, so evals can grade behavior
consistently whether or not a model is used.

### Eval design

`evals.py` loads cases from `sample_cases.json` and grades each run on:

- **correctness** — Decision matches expected outcome
- **policy_compliance** — Policy code matches expected code
- **tool_use_accuracy** — All three tools appear in the trace
- **response_quality** — Non-empty customer response, no tool leakage, minimum length
- **escalation_safety** — Escalation cases are not under-escalated

The deterministic path is the default so `python evals.py` works out of the box
in CI or local development without credentials.

## Run local evals

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python evals.py
```

## Run with a real model

Copy `.env.example` to `.env`, set your model and API key, then enable the LLM path:

```bash
cp .env.example .env
# Edit .env: set OPENAI_API_KEY and USE_LLM=1
python agent.py
```

Deep Agents APIs evolve. Check the official docs before using this in production:
https://docs.langchain.com/oss/python/deepagents/overview
