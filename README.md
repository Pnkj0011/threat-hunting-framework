# threat-hunting-framework
Open-source, on-premises threat hunting framework with Wazuh SIEM integration, hunt workflow management, and explainable anomaly analysis.
# Threat Hunting Framework

An open-source, on-premises-first framework for hypothesis-driven threat hunting. The initial connector targets Wazuh Indexer alerts using read-only searches.

> **Status:** Initial scaffold, not production-ready. Automated tests use mocked HTTP responses; no live Wazuh deployment has been tested. Hunt persistence, complete RBAC/OIDC, frontend, and anomaly workers are planned, not implemented in this scaffold.

## Goals

- Make hunts repeatable, evidence-led, and reviewable.
- Search authorized Wazuh alert data with least-privilege credentials.
- Surface explainable anomaly leads for analyst validation—not automatic incident verdicts.
- Keep SIEM-specific behavior behind a connector boundary for future integrations.
- Start with self-hosted/on-prem deployment.

## Repository structure

```text
backend/                 FastAPI API and Wazuh Indexer connector
backend/tests/           Mock-based unit tests
deploy/docker-compose.yml Development deployment foundation
docs/                    Methodology, architecture, Wazuh, security, deployment, testing
.env.example             Configuration template (no real secrets)
