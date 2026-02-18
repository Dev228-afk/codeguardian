# CodeGuardian — Multi-Agent AI Code Review (RAG + Policy)

CodeGuardian automatically reviews pull requests for:
- code quality & correctness
- security footguns
- org-specific standards (RAG policy)

## Architecture
- Agents: Planner → Reviewer → Security → Style/Policy → Summarizer
- RAG: LlamaIndex + vector store for engineering guidelines
- CI: GitHub Actions triggers on PRs

## Demo
(put a GIF or short clip here)

## Quickstart (Docker)
```bash
docker compose up --build
