# Deep Agent Refund Assistant

This sample uses the `deepagents.create_deep_agent` API for a more orchestrated
refund assistant with planning, subagents, and working artifacts. The included
evals run locally without API keys by using a deterministic path over stubbed
tools.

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
