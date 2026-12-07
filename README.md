# VERDICT — Release Readiness Console

**AI-assisted release readiness for safety-critical railway software**

Academic team project · ChallengePolito_ByFirms · Politecnico di Torino · June 2026

> Portfolio review copy. Public redistribution clearance is pending. This prototype is not a certified safety or compliance system and must not be used to approve real production releases.

## Overview

VERDICT was developed by the PoliTracks team for the challenge *Generative AI for smart synchronization in hybrid railway software systems*. It addresses the manual effort involved in collecting test evidence, tracing requirements and preparing release documentation in railway software workflows.

The console combines deterministic release-readiness rules, AI-assisted analysis and a centralized user interface. The objective is to prepare evidence for human reviewers, not to replace their approval responsibility.

## Engineering features

- **Release readiness:** rule-based GO/HOLD recommendations for promotion from development to test and production environments.
- **Test evidence:** analysis of requirements coverage, test execution and unresolved defects.
- **AI-assisted review:** pull-request analysis against available requirements and test documentation; retrieval-augmented generation (RAG) primitives support contextual analysis.
- **Version documentation:** drafting of Version Description Documents (VDDs) from release evidence.
- **Orchestration:** structured agent handoffs, dependency policies and traceable findings.
- **Monitoring:** dashboard for deployment health, approvals, releases and issue tracking.

These features describe the original academic prototype; external integrations are not enabled or validated in this portfolio copy.

## Demonstration

![VERDICT live monitoring — original academic demonstration](docs/images/live-monitoring.png)

*Source: PoliTracks final presentation, 9 June 2026, slide 15. Redistribution of this image requires clearance.*

| Demonstration scenario | Error rate | P99 latency | Active probes |
| --- | ---: | ---: | ---: |
| Healthy | 0% | 54 ms | 4 |
| Unhealthy | 25% | 900 ms | 3 |

These values are displayed in the original demonstration, not independently measured industrial benchmarks.

## System architecture

```mermaid
flowchart TD
    UI[React dashboard] --> API[FastAPI backend]
    API --> B[Brain orchestrator]
    B --> A4[Agent 4: release readiness]
    A4 --> A5[Agent 5: test evidence]
    A5 --> A6[Agent 6: VDD draft]
    API --> A7[Agent 7: production monitoring]
    API --> PR[LLM pull-request review]
    API --> VD[LLM VDD drafting]
    DATA[Synthetic evidence fixtures] --> B
    A6 --> H[Human review]
    A7 --> H
    PR --> H
    VD --> H
```

The diagram is a simplified functional view, not a complete runtime dependency graph. The core decision pipelines separate evidence ingestion, normalization, deterministic policy evaluation, explanation and structured output. In these pipelines, optional LLM narration does not override the policy decision. Standalone LLM review and drafting modules serve separate purposes; their output requires human review.

## Technology stack

| Layer | Technologies |
| --- | --- |
| User interface | React, Vite, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic |
| Agent pipelines | LangChain-compatible orchestration, deterministic policies |
| AI integration | LLMs via OpenRouter, RAG utilities |
| Infrastructure | Docker, Kubernetes, Helm, Argo CD |
| Testing | pytest, Vitest, Testing Library |

## Repository structure

```text
agents/             Decision agents, orchestration, LLM and RAG modules
backend/            FastAPI application and integration bridges
frontend/           React dashboard
datasets/synthetic/ Synthetic evaluation fixtures
deploy/             Container and illustrative deployment configuration
scripts/            Evaluation and development utilities
tests/              Automated test source files
docs/               Architecture, design decisions and portfolio notes
```

## Local exploration

The commands below are a proposed local development setup derived from the retained configuration. They have not been executed against this sanitized copy. Use an isolated environment, without production credentials, and do not connect to external repositories or clusters.

Prerequisites: Python 3.11 and Node.js 20 (versions used in the original Dockerfile), npm, and PowerShell on Windows.

From the repository root, start the backend in one terminal:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
.\.venv\Scripts\python.exe -m uvicorn backend.app:app --host 127.0.0.1 --port 8001
```

In a second terminal, start the frontend:

```powershell
cd frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Open the local address reported by Vite. The development proxy forwards `/api` requests to port 8001. The dashboard may show unavailable integrations or missing-data errors. The supplied `.env.example` files document configuration names only; leave credentials empty for local review. Do not configure production tokens or run deployment and approval operations.

For source-level exploration, begin with [architecture](docs/architecture.md), the [design decisions](docs/design-decisions.md) and the agent modules. Some original documentation refers to assets intentionally omitted from this copy.

### Testing and deployment status

The repository retains test source files and Docker/Helm configuration for inspection. Backend tests, frontend build, container build and Kubernetes deployment have not been validated after sanitization. Some tests depend on removed data. No active GitHub Actions workflow is included. Deployment configuration is illustrative only.

## Limitations and future work

- Original company document templates, APCS bundles and infrastructure instructions are excluded. DOCX VDD export and some integrations may be unavailable.
- The original prototype depends on structured, high-quality project documentation and has limited support for multi-repository workflows.
- LLM output variability, rate limits and integration with legacy enterprise systems remain challenges.
- Industrial-scale validation, persistent audit storage and enterprise requirements integration remain future work.
- The retained synthetic fixtures are useful for reviewing the design, but no new performance or compliance claims are made here.

## Team and acknowledgements

Developed collaboratively by **PoliTracks** during ChallengePolito_ByFirms at Politecnico di Torino, in the railway software challenge associated with Hitachi Rail.

- Pranav Tripathi
- Federico Mameli
- Daria Tkachenko
- Giulia Campini
- Francesco Leopizzi



## Portfolio preparation and rights

See [portfolio preparation notes](docs/portfolio-notes.md) for exclusions and configuration changes. No license was provided with the original archive. No new license is granted here. Confirm authorization from the relevant rights holders for code, synthetic datasets, documentation and imagery before uploading or publishing this copy.
