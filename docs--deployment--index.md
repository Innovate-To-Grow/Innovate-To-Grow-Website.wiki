<!-- Managed by the docs-to-wiki workflow. -->
# Deployment Guide

How to run, build, and deploy the Innovate To Grow platform across local, CI, and production environments.

## In this section

- [Local Development](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--local-development) — Setting up and running the project locally
- [Environments](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--environments) — Configuration differences across dev, CI, and production
- [Backend Deployment](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--backend) — Docker, ECS Fargate, and Uvicorn
- [Frontend Deployment](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--frontend) — Vite build and AWS Amplify
- [CI/CD](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--ci-cd) — GitHub Actions pipelines
- [Production Deployment Approval](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--production) — One protected approval gate for all production targets

## Operations ([`docs/operations/`](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/tree/main/docs/operations))

Runbooks, security controls and operator tools:

- [Code scanning](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--operations--code-scanning) — How CodeQL, Semgrep and Trivy alerts are fixed or dismissed, and the triage of the backlog
- [Send verification](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--operations--send-verification) — Self-hosted ALTCHA + destination quotas for email/SMS codes
- [Legacy read-only viewer](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--operations--legacy-view) — Private CloudFront gateway to the retired Flask site, launched from Admin
- [WAF rate limits](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--operations--waf-rate-limits) — Campus-aware AWS WAF rules for the unauthenticated auth endpoints
- [Operations runbook (skeleton)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--operations--ops-runbook) — Owners, expiry calendar, deploy and rollback, incident playbooks; values live in the private ops doc
- [MCP server](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--operations--mcp-server) — Claude, ChatGPT and Codex operate I2G Admin at `/mcp` as the approving Admin (OAuth 2.1, audited, rollback)

## Related integrations

- [Assistant and AI search limits](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--limits--assistant-limits) — Per-visitor/member and global token budgets, sizing and alarm
- [Email monitoring](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--messaging--email-monitoring) — Email telemetry, Graph bounce processing in the background worker, the dashboard and its settings
- [AWS SMS](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--messaging--aws-sms) — SMS opt-out sync in the background worker (IAM `sms-voice:DescribeOptedOutNumbers`), quiet hours, links in SMS (off until the number's registration allows them), ticket texts

## Who this is for

Engineers setting up a local development environment, deploying changes, or debugging environment-specific issues.

## Infrastructure overview

| Component | Local | CI | Production |
|-----------|-------|-----|------------|
| Backend | Django dev server (port 8000) | Docker build + PostgreSQL service | ECS Fargate (Uvicorn, port 8000) |
| Frontend | Vite dev server (port 5173) | npm build validation | AWS Amplify (S3 + CDN) |
| Database | SQLite | PostgreSQL 16 (GH Actions service) | PostgreSQL + SSL |
| Cache | LocMemCache | LocMemCache | Redis if `REDIS_URL` is set, else per-container file cache (production today); plus the in-process `throttle` alias everywhere |
| File storage | Local filesystem | Local filesystem | S3 via django-storages |
| Email | Console (stdout) | Console (stdout) | AWS SES / SMTP / [Microsoft Graph](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--messaging--microsoft-graph-email) / [Gmail API](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--messaging--gmail-api-email), paced per channel ([Delivery rates](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--limits--delivery-rates)) |
| Load balancer | None | None | ALB with health probes |

## Quick start

```bash
# Backend
cd src
cp .env.example .env          # Edit with your values
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # Prompts for email
python manage.py runserver

# Frontend (separate terminal)
cd pages
npm ci
npm run dev
```

Open `http://localhost:5173` — the Vite dev server proxies API calls to Django.

## Related sections

- [Architecture](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--architecture--index) — System design and app structure
- [Google Sheets: Operations](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--integrations--google-sheets--operations) — Integration setup
- [CMS & Admin: Operations](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--operations) — Admin operational guidance
