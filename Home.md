The Innovate To Grow website supports UC Merced’s School of Engineering. Its Django REST Framework backend and React/TypeScript frontend power the public website, project catalog, events, CMS, and admin console.

## Architecture

- [System overview](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/system-overview.md) explains the platform and how its components fit together.
- [Architecture index](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/index.md) lists the technical guides.
- [Backend architecture](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/backend.md) and [frontend architecture](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/frontend.md) cover how the codebase is organized.
- [Request flow](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/request-flow.md) follows requests from the browser to Django. [Integrations](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/integrations.md) covers the external services the platform uses.
- [Member import review](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/architecture/member-import-review.md) explains how imports are staged, reviewed, and applied.

## Deployment

- [Deployment guide](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/index.md) links to setup and release procedures.
- [Local development](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/local-development.md) explains how to run the project. [Environments](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/environments.md) describes local, CI, and production configuration.
- [Backend deployment](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/backend.md) covers Docker and Amazon ECS. [Frontend deployment](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/frontend.md) covers the Vite build and AWS Amplify.
- [CI/CD](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/ci-cd.md) describes the GitHub Actions workflows. [Production deployment approval](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/deployment/production.md) explains the release approval process.

## Operations

- [Operations runbook outline](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/operations/ops-runbook.md) covers responsibilities, renewals, rollback, and incident response.
- [Admin CLI](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/operations/cli-admin.md) documents how to use `i2g-admin`.
- [Code scanning](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/operations/code-scanning.md) describes alert triage and remediation.
- [Send verification](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/operations/send-verification.md) covers email and SMS verification controls. [WAF rate limits](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/operations/waf-rate-limits.md) documents traffic limits for authentication endpoints.
- [Legacy read-only viewer](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/operations/legacy-view.md) explains how operators access the retired site.

## Staff Handbook

- [Staff handbook](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/staff/README.md) lists published and planned guides for staff and student assistants who use the admin console.
- [Members and import](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/staff/02-members-and-import.md) covers managing members and reviewing spreadsheet imports.
- [Blasts and email monitoring](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/docs/staff/03-blasts-and-email-monitoring.md) covers sending email blasts and checking delivery status.

For other topics, see the [README documentation index](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/blob/main/README.md#documentation).
