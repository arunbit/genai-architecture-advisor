# GenAI Architecture Advisor

GenAI Architecture Advisor explores how business requirements and workload behavior drive AI architecture decisions. The goal is to explain which design fits, what it costs, which alternatives to rule out and what evidence would change the recommendation.

**Status — offline Python prototype.** The code produces deterministic sample reports. The [pattern cards](cards/) document architecture choices for people to review. Live model inference, selective retrieval and tool calls are planned.

## Two kinds of architecture decisions

**How should an application find the information it needs?** The [restaurant chatbot example](profiles/example1.json) calls for multi-document synthesis across 5,000 documents. One Python developer has one week and a $300 monthly operating limit. Those are hard constraints. A three-second response is a negotiable target. The first five cards cover full-context prompting, vector and hybrid retrieval, hierarchical summaries and query decomposition.

**Where should inference state live?** The AI memory wall becomes a design constraint when GPU memory capacity or the time to move data limits useful work. [CARD-006 — Reuse or recompute a prompt prefix?](cards/card-06.md) examines repeated questions about a long technical manual. If the next request lands on another GPU worker, is it worth fetching cached state from shared storage? The case weighs first-token latency and cost per answer against a local cache with recomputation on misses.

## What runs today

1. Validate a JSON workload profile against the [input schema](schemas/profile.schema.json). Invalid input returns structured feedback before retrieval.
2. Load every Markdown card in filename order with `StuffEverythingRetriever`. Combine the cards, profile and [synthesis instructions](prompts/synthesis.md).
3. Use `FakeSynthesizer` to exercise the report format. With constraints present, it cites the first card and first constraint and uses the second card as an alternative. Without constraints, it asks for clarification.
4. Validate the [report structure](schemas/report.schema.json) and write JSON and Markdown. Card and constraint IDs let readers trace references back to the inputs.

The sample demonstrates how data flows through the system. It does **not** evaluate which design meets the requirements. The memory-wall case is a worked example in the card. Recommendation quality is unmeasured and the application does not calculate costs.

## Planned extensions

| Extension | What to test |
| --- | --- |
| **LLM synthesis** | Add an opt-in language model behind the existing `Synthesizer` interface. Limit recommendations to supplied patterns. Check citations, mandatory constraints, rejected alternatives and how the decision changes when a requirement changes. Keep the offline path for regression tests. |
| **Retrieval-augmented generation (RAG)** | Start with all cards, then compare a selective `Retriever` using the same model, instructions and cases. Track missed evidence, recommendation quality, latency and cost as the corpus grows. |
| **Model Context Protocol (MCP)** | Connect a local sizing tool that estimates key-value (KV) cache transfer time from bytes and effective bandwidth. Show inputs, units and calculated results separately from model interpretation and measured latency. |

## Quick start

Python 3.13 is currently tested.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python test.py profiles/example1.json
```

Inspect the input alongside `reports/example1.json` and `reports/example1.md`. No model credentials are required.

## Verification

```bash
python -m pytest
ruff check .
ruff format --check .
```
