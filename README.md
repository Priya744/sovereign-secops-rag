# Sovereign SecOps RAG (Privacy-First LLMOps)

[![Sovereign AI CI](https://github.com/Priya744/sovereign-secops-rag/actions/workflows/ci.yml/badge.svg)](https://github.com/Priya744/sovereign-secops-rag/actions/workflows/ci.yml)
[![Sovereign AI Live Eval](https://github.com/Priya744/sovereign-secops-rag/actions/workflows/eval.yml/badge.svg)](https://github.com/Priya744/sovereign-secops-rag/actions/workflows/eval.yml)

A local-first, GDPR/DSGVO-compliant Security Operations Center (SOC) Incident Response Assistant built with **Ollama**, **Qdrant**, **Microsoft Presidio**, **FastAPI**, **SQLite**, **MLflow**, and **Docker Compose**.

## Architecture Highlights
- **Zero External Data Egress:** Embeddings (`nomic-embed-text`) and generation (`qwen3:8b`) run locally via Ollama.
- **Bidirectional PII Redaction:** Microsoft Presidio + custom `EMP-\d{5}` recognizer strips names, emails, phone numbers, internal IPs, and employee IDs before embedding, retrieval, generation, and logging.
- **Compliance Audit Trail:** Every query is logged to SQLite strictly in redacted form (`GET /audit`).
- **Reproducible LLMOps:** `src/eval.py` tracks Retrieval Hit@k, Keyword Recall, Latency, and PII Leak Rate (`0.0%`) in MLflow.
- **Automated CI Guardrails:** GitHub Actions runs `ruff` linting, playbook zero-leak tests, and offline API integration tests on every pull request and commit.

## Quickstart (Local)
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python -m spacy download en_core_web_lg

ollama pull nomic-embed-text
ollama pull qwen3:8b

python -m src.ingest
uvicorn src.api:app --reload
