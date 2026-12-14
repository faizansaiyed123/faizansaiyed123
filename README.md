<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile/hero-light.svg">
    <img src="./assets/profile/hero-light.svg" alt="Faizan Saiyed — Backend Developer focused on Python APIs and systems engineering" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://faizansaiyed123.github.io/portfolio/">Portfolio</a> ·
  <a href="https://drive.google.com/file/d/1e069yLmqTO1nUaSGSyXrx0vTZWsVCM0H/view">Resume</a> ·
  <a href="https://www.linkedin.com/in/faizan-saiyed-52b289228/">LinkedIn</a> ·
  <a href="#open-source-contributions">Open-source contributions</a> ·
  <a href="./docs/ENGINEERING.md">Engineering evidence</a> ·
  <a href="https://github.com/faizansaiyed123?tab=repositories">All repositories</a>
</p>

## I build the systems behind products

I build full-stack products with a backend-first focus: domain APIs, relational data, authentication and authorization, background jobs, third-party integrations, and the interfaces that connect them. My strongest work goes beyond CRUD screens into connected business workflows, tenant boundaries, and reliable state transitions.

<p align="center"><strong>Multi-tenant SaaS · Python APIs · PostgreSQL · Background workers · Realtime systems</strong></p>

## Professional experience

### Backend Developer Intern — [IT Idol Technologies](https://itidoltechnologies.com/)

**Gyansetu AI** · [Product website](https://www.gyansetu.ai/)

Contributed to the Gyansetu AI backend during my internship, working in the existing Python/Flask codebase, refactoring backend code, and working with PostgreSQL.

**Technologies:** Python · Flask · PostgreSQL

---

## Featured systems

### AgencyOS — Agency operations platform

An end-to-end agency workflow connecting CRM and deals with proposals, project delivery, team time, invoicing, reporting, and a client portal.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile/agencyos-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile/agencyos-light.svg">
  <img src="./assets/profile/agencyos-light.svg" alt="AgencyOS workflow from CRM and proposals through projects, time, billing, and the client portal" width="100%">
</picture>

- Proposal acceptance links sales state to project delivery.
- Organization context, PostgreSQL row-level security, audit records, explicit state transitions, and atomic billing operations.
- Background jobs, notifications, webhooks, timesheets, invoice generation, and client access.

**Stack:** FastAPI · PostgreSQL / RLS · SQLAlchemy · React · TypeScript

[Frontend](https://github.com/faizansaiyed123/agencyos_frontend) · [Backend](https://github.com/faizansaiyed123/agencyos_backend)

<details><summary><strong>Implementation paths</strong></summary>

[Proposal workflow](https://github.com/faizansaiyed123/agencyos_backend/blob/main/app/modules/proposals/service.py) · [Billing service](https://github.com/faizansaiyed123/agencyos_backend/blob/main/app/modules/billing/service.py) · [TOTP MFA](https://github.com/faizansaiyed123/agencyos_backend/blob/main/app/modules/identity/mfa.py) · [Worker](https://github.com/faizansaiyed123/agencyos_backend/blob/main/app/worker.py)

</details>

---

### Service Agreement Manager — Service-business operations

A workflow platform for HVAC, plumbing, and related trades, connecting customer equipment and service locations to agreements, renewals, maintenance, work orders, billing, and reporting.

- Agreement management, maintenance schedules, work orders, equipment records, and customer imports.
- Recurring invoices, invoice PDFs, payment/refund/credit flows, exports, and billing events.
- Separate maintenance, billing, notification, SMS, and webhook workers; company-scoped records and cookie-based browser sessions.

**Stack:** FastAPI · PostgreSQL · SQLAlchemy · Alembic · React · Vite · Docker

[Frontend](https://github.com/faizansaiyed123/service-agreement-manager-frontend) · [Backend](https://github.com/faizansaiyed123/service-agreement-manager-backend) · [Product walkthrough](https://github.com/faizansaiyed123/service-agreement-manager-frontend/blob/main/visual.md)

<details><summary><strong>Implementation paths</strong></summary>

[Agreement API](https://github.com/faizansaiyed123/service-agreement-manager-backend/blob/main/app/api/agreements.py) · [Maintenance rules](https://github.com/faizansaiyed123/service-agreement-manager-backend/blob/main/app/services/maintenance.py) · [Recurring billing worker](https://github.com/faizansaiyed123/service-agreement-manager-backend/blob/main/app/workers/billing.py) · [Webhook signing](https://github.com/faizansaiyed123/service-agreement-manager-backend/blob/main/app/core/webhook_crypto.py)

</details>

---

### Nexora — B2B competitive price intelligence

A multi-tenant workspace for private product catalogs, competitors, collection sources, offering matches, price observations, discovery jobs, and change alerts.

<img src="./assets/profile/nexora-dark.svg" alt="Nexora workflow from competitor sources through collection jobs, observations, price history, and alerts" width="100%">

- Scheduled collection with atomic job claims, leases, and fencing tokens.
- Price observations, snapshots, job history, and tenant-scoped alerts.
- URL validation, public-address checks, redirects, HTTP collection, and browser-based discovery.

**Stack:** FastAPI · async SQLAlchemy · PostgreSQL · Redis · Celery · HTTPX · Playwright · React

[Frontend](https://github.com/faizansaiyed123/Nexora-Frontend) · [Backend](https://github.com/faizansaiyed123/Nexora-backend)

<details><summary><strong>Implementation paths</strong></summary>

[Collection API](https://github.com/faizansaiyed123/Nexora-backend/blob/main/src/backend/api/v1/collections.py) · [Collection runner](https://github.com/faizansaiyed123/Nexora-backend/blob/main/src/backend/services/collection_runner.py) · [Discovery service](https://github.com/faizansaiyed123/Nexora-backend/blob/main/src/backend/services/discovery_service.py) · [URL validation](https://github.com/faizansaiyed123/Nexora-backend/blob/main/src/backend/services/url_security.py)

</details>

---

### Telemetry — Realtime infrastructure observability

A platform combining synthetic signals and a repository-provided host agent through one telemetry pipeline.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile/telemetry-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile/telemetry-light.svg">
  <img src="./assets/profile/telemetry-light.svg" alt="Telemetry ingestion, anomaly detection, alerts, persistence, and authenticated WebSocket delivery" width="100%">
</picture>

- Bounded ingestion, host-scoped keys, sequence deduplication, anomaly detection, and sustained alert rules.
- Incident correlation, SLO/error-budget evaluation, audit history, signed notifications, and delivery replay.
- Authenticated WebSockets and a realtime processing path separated from database writes.

**Stack:** FastAPI · PostgreSQL · SQLAlchemy · WebSockets · psutil · React · TypeScript

[Frontend](https://github.com/faizansaiyed123/telemetry-frontend) · [Backend](https://github.com/faizansaiyed123/telemetry-backend)

---

### FrameFlux — Asynchronous media processing

A media-processing platform that moves video, audio, and image work out of HTTP requests and into background jobs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile/frameflux-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile/frameflux-light.svg">
  <img src="./assets/profile/frameflux-light.svg" alt="FrameFlux validated uploads, ARQ workers, and FFmpeg media processing" width="100%">
</picture>

- Direct and resumable chunked uploads with processing status and progress tracking.
- FFmpeg probe/transcode, clip, trim, split, merge, watermark, and overlay operations.
- Upload size/type/signature checks; PostgreSQL metadata and Redis/ARQ job coordination.

**Stack:** FastAPI · PostgreSQL · Redis / ARQ · FFmpeg · Next.js · TypeScript

[Frontend](https://github.com/faizansaiyed123/FrameFlux-Frontend) · [Backend](https://github.com/faizansaiyed123/FrameFlux-Backend)

---

### SupportAI — Knowledge-grounded support assistant

A support platform combining organization knowledge, document ingestion, retrieval-augmented generation, cited answers, conversations, and ticket workflows, with a local Ollama model runtime.

- Background extraction, chunking, embeddings, hybrid search, and reranking.
- Cited responses, low-confidence handling, and explicit treatment of retrieved documents as untrusted reference data.
- Organization-scoped conversations, knowledge documents, customers, and tickets.

**Stack:** FastAPI · PostgreSQL / pgvector · Ollama · Procrastinate · Next.js

[Frontend](https://github.com/faizansaiyed123/supportai_frontend) · [Backend](https://github.com/faizansaiyed123/supportai_backend)

<details><summary><strong>Implementation paths</strong></summary>

[RAG orchestration](https://github.com/faizansaiyed123/supportai_backend/blob/main/app/services/rag.py) · [Hybrid retrieval](https://github.com/faizansaiyed123/supportai_backend/blob/main/app/services/retrieval.py) · [Document worker](https://github.com/faizansaiyed123/supportai_backend/blob/main/app/workers/ingestion.py)

</details>

## More full-stack products

The featured write-ups above go deeper on selected systems. This index brings the other major products together and keeps quick links to the repositories and available product walkthroughs.

| Project | Main engineering scope | Repositories | Product Walkthrough |
|---|---|---|---|
| **AgencyOS** | Agency operations from CRM and proposals through project delivery, team time, billing, reporting, and client portal. | [Frontend](https://github.com/faizansaiyed123/agencyos_frontend) · [Backend](https://github.com/faizansaiyed123/agencyos_backend) | [View walkthrough](https://github.com/faizansaiyed123/agencyos_frontend/blob/main/VISUAL_VERIFICATION.md) |
| **Service Agreement Manager** | HVAC/plumbing service-business workflows for customers, equipment, agreements and renewals, maintenance schedules, work orders, recurring billing, payments, and reporting. | [Frontend](https://github.com/faizansaiyed123/service-agreement-manager-frontend) · [Backend](https://github.com/faizansaiyed123/service-agreement-manager-backend) | [View walkthrough](https://github.com/faizansaiyed123/service-agreement-manager-frontend/blob/main/visual.md) |
| **Nexora** | Multi-tenant competitive price intelligence, leased collection jobs, price observations, discovery, and alerts. | [Frontend](https://github.com/faizansaiyed123/Nexora-Frontend) · [Backend](https://github.com/faizansaiyed123/Nexora-backend) | [View walkthrough](https://github.com/faizansaiyed123/Nexora-Frontend/blob/main/docs/PRODUCT-WALKTHROUGH.md) |
| **Telemetry** | Host-agent ingestion, anomaly detection, correlated incidents, SLOs, and realtime WebSocket delivery. | [Frontend](https://github.com/faizansaiyed123/telemetry-frontend) · [Backend](https://github.com/faizansaiyed123/telemetry-backend) | [View walkthrough](https://github.com/faizansaiyed123/telemetry-frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Autofix** | Automotive service workflows covering appointments, inspections, repair orders, estimates, invoices, payments, inventory, and customer portal. | [Frontend](https://github.com/faizansaiyed123/autofix_frontend) · [Backend](https://github.com/faizansaiyed123/autofix_backend) | [View walkthrough](https://github.com/faizansaiyed123/autofix_frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Cleanflow** | Business operations covering customers, contracts, leads, jobs, invoices/payments, audit history, and notifications. | [Frontend](https://github.com/faizansaiyed123/cleanflow_frontend) · [Backend](https://github.com/faizansaiyed123/cleanflow_backend) | [View walkthrough](https://github.com/faizansaiyed123/cleanflow_frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Sayphora** | Full-stack beauty and cosmetics commerce: catalogue, cart and server-side pricing, orders, stock, reviews, wishlist, loyalty, promotions, AI beauty tools, and admin analytics. | [Repository](https://github.com/faizansaiyed123/Sayphora) | [View walkthrough](https://github.com/faizansaiyed123/Sayphora/blob/main/docs/project-walkthrough/README.md) |
| **PrintOscar** | E-commerce storefront and admin workflows for products, cart, wishlist, orders, inventory, order tracking, reviews, refunds, and payments. | [Frontend](https://github.com/faizansaiyed123/print_oscor_frontend) · [Backend](https://github.com/faizansaiyed123/print_oscor_backend) | — |
| **Fieldline CRM** | Sales pipeline, relationship health, explainable operational intelligence, data quality, automation, imports, merge history, and saved views. | [Frontend](https://github.com/faizansaiyed123/fieldline-crm-frontend) · [Backend](https://github.com/faizansaiyed123/fieldline-crm-backend) | [View walkthrough](https://github.com/faizansaiyed123/fieldline-crm-frontend/blob/main/docs/PRODUCT-WALKTHROUGH.md) |
| **Feature Flag Platform** | Organization/project-scoped flags, targeting, deterministic rollouts, environment controls, and scoped SDK keys. | [Demo](https://feature-flag-platform-frontend-lsf9.vercel.app/) · [Frontend](https://github.com/faizansaiyed123/feature-flag-platform-frontend) · [Backend](https://github.com/faizansaiyed123/feature-flag-platform-backend) | [View walkthrough](https://github.com/faizansaiyed123/feature-flag-platform-frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Product Analytics** | Event ingestion and deduplication, identity merging, project keys, access-scoped analytics queries, and exports. | [Frontend](https://github.com/faizansaiyed123/product_analytics_frontend) · [Backend](https://github.com/faizansaiyed123/product_analytics_backend) | [View walkthrough](https://github.com/faizansaiyed123/product_analytics_frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **LedgerPulse** | Organization-aware invoicing, expenses, customers/vendors, payments, recurring invoices, and scheduled operations. | [Frontend](https://github.com/faizansaiyed123/ledgerpulse_frontend) · [Backend](https://github.com/faizansaiyed123/ledgerpulse_backend) | [View walkthrough](https://github.com/faizansaiyed123/ledgerpulse_frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Marketing Campaign Management** | Campaign scheduling, audiences, durable email delivery, failed-recipient retries, unsubscribe checks, tracking, and reporting. | [Frontend](https://github.com/faizansaiyed123/marketing-campaign-management-frontend) · [Backend](https://github.com/faizansaiyed123/marketing-campaign-management-backend) | [View walkthrough](https://github.com/faizansaiyed123/marketing-campaign-management-frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Flow Desk** | Tenant-scoped clients, projects, tasks, time entries, invoices, API keys, and webhooks. | [Frontend](https://github.com/faizansaiyed123/flow-desk_frontend) · [Backend](https://github.com/faizansaiyed123/flow-desk_backend) | [View walkthrough](https://github.com/faizansaiyed123/flow-desk_frontend/blob/main/docs/testing/VISUAL-TEST-WALKTHROUGH.md) |
| **Jeca Real Estate** | Real estate product with property pages, leads, agent/admin workspaces, and IDX integration plumbing. | [Frontend](https://github.com/faizansaiyed123/jeca-real-estate-frontend) · [Backend](https://github.com/faizansaiyed123/jeca-real-estate-backend) | — |

## Release credits

My Contributions Shipped in Official Releases:

| Project / release | Shipped contribution | Release evidence |
|---|---|---|
| **ci-agent-audit v0.1.4** | [Add Amp CLI signature — PR #31](https://github.com/layer8labs8/ci-agent-audit/pull/31) | [Official release notes](https://github.com/layer8labs8/ci-agent-audit/releases/tag/v0.1.4) · Explicit contributor credit |
| **Sentry JavaScript SDK v11.10.0** | [Cloudflare Workers KV instrumentation — PR #25488](https://github.com/getsentry/sentry-javascript/pull/25488) | [Release notes](https://github.com/getsentry/sentry-javascript/releases/tag/11.10.0) · Contributor credit |
| **Sentry JavaScript SDK v11.20.0** | Contributor credit recorded in the published release; the release notes do not identify a specific PR for this credit. | [Official release notes](https://github.com/getsentry/sentry-javascript/releases/tag/11.20.0) · [Release publication issue](https://github.com/getsentry/publish/issues/10604) · Explicitly credits @faizansaiyed123 |
| **Sentry JavaScript SDK v11.9.0** | [Export the `LoaderSentry` type — PR #25357](https://github.com/getsentry/sentry-javascript/pull/25357) | [Release notes](https://github.com/getsentry/sentry-javascript/releases/tag/11.9.0) · Contributor credit |
| **Sentry Python SDK v2.72.0** | [Move FastAPI active-thread tracking into Starlette — PR #7825](https://github.com/getsentry/sentry-python/pull/7825) | [Release notes](https://github.com/getsentry/sentry-python/releases/tag/2.72.0) · PR author credited |
| **Sentry Python SDK v3.1.0** | [Set `gen_ai.operation.name` attribute for Cohere — PR #8355](https://github.com/getsentry/sentry-python/pull/8355) | [Official release notes](https://github.com/getsentry/sentry-python/releases/tag/3.1.0) · Explicitly credits @faizansaiyed123 |
| **Home Assistant Frontend 20260930.0** | [Fix light color temperature gradient in RTL — PR #54468](https://github.com/home-assistant/frontend/pull/54468) | [Release notes](https://github.com/home-assistant/frontend/releases/tag/20260930.0) · First-contribution credit |

These release pages provide public evidence that the contributions reached published software, in addition to the individual merged pull requests listed below.

## Open-source contributions

Merged contributions to established projects:

- [**Plane #9958 — Fix API support for module sort order updates**](https://github.com/makeplane/plane/pull/9958) — allowed `sort_order` in the public module PATCH request, kept module creation unchanged, and added contract coverage proving the value persists and changes manual module ordering through `modules-lite?order_by=sort_order` (**Python · Django · REST API · PostgreSQL · Pytest · Contract testing**). Merged on December 11, 2026 (UTC).
- [**Sentry Python #8355 — Set the `gen_ai.operation.name` attribute for Cohere**](https://github.com/getsentry/sentry-python/pull/8355) — added the operation-name attribute for non-streaming chat, streaming chat, and embedding spans, with regression assertions across the Cohere integration tests (**Python · OpenTelemetry · Sentry SDK · Instrumentation · Pytest**). Merged on December 2, 2026 (UTC).
- [**ci-agent-audit #76 — Add GitLab CI benchmark cases**](https://github.com/layer8labs8/ci-agent-audit/pull/76) — added four synthetic GitLab CI benchmark cases covering job-level variable taint, safe job-level overrides, multiline script detection, and mixed pinned/unpinned MCP packages; updated the README benchmark totals from 123 to 127 (**Python · GitLab CI · AI agent security · YAML · Benchmarking · Regression testing**). Merged on December 1, 2026 (UTC).

- [**Sentry JavaScript #26768 — Trace WebSocket messages on Nest 12**](https://github.com/getsentry/sentry-javascript/pull/26768) — continued and merged the NestJS WebSocket tracing work originally developed in my [#24862](https://github.com/getsentry/sentry-javascript/pull/24862) contribution; the merged PR explicitly notes that it took over #24862 from @faizansaiyed123 with commits kept (**TypeScript · NestJS · WebSockets · Sentry SDK · Instrumentation · Regression testing**). Merged on November 27, 2026 (UTC).
- [**Frappe #48341 — Small bug fixes across Workflow and other core areas**](https://github.com/frappe/frappe/pull/48341) — the merged PR incorporated the Workflow fix from my [#46169](https://github.com/frappe/frappe/pull/46169) contribution, which prevents read-only users from hitting the orphaned-state count permission error when opening a Workflow; #48341 explicitly credits the change to @faizansaiyed123 (**Python · JavaScript · Frappe Framework · Workflow · Permissions · Bug fixing**). Merged on November 25, 2026 (UTC).
- [**Kombu #2835 — Fix Kafka ack commits for unacked fetched messages**](https://github.com/celery/kombu/pull/2835) — fixed the Confluent Kafka transport's QoS acknowledgement handling so commits use explicit topic/partition/offset metadata and cannot advance past earlier unacknowledged messages; added regression coverage for out-of-order acknowledgements, partition isolation, and Kafka metadata preservation (**Python · Kafka · Celery/Kombu · Message queues · Pytest · Regression testing**). Merged on November 28, 2026 (UTC).
- [**ci-agent-audit #59 — Detect AI agents launched through `uv run`**](https://github.com/layer8labs8/ci-agent-audit/pull/59) — added detection for AI agents invoked through `uv run`, including runner options such as `--with`; added positive OpenHands and Aider coverage and negative cases for `uv run pytest` and `uv run python script.py` to prevent false positives; moved `openhands-cli-through-uv-run` from known gaps to direct-risk coverage and updated the benchmark figures (**Python · CLI detection · Security analysis · YAML · Pytest · Benchmarking · GitHub Actions**). Merged on November 17, 2026 (UTC).
- [**ci-agent-audit #64 — Detect OpenHands CLI approval-bypass flags**](https://github.com/layer8labs8/ci-agent-audit/pull/64) — added command-scoped detection for `--always-approve`, `--yolo`, and `--headless`; moved the three corresponding regression cases from known gaps to direct-risk coverage and updated the benchmark figures to 122 cases, 57 direct cases, 3 remaining gaps, and 96.9% recall (**Python · Security analysis · CLI detection · YAML · Benchmarking · GitHub Actions**). Merged on November 14, 2026 (UTC); all 10/10 CI checks passed, including the Python 3.10–3.13 matrix, package build, and five action self-tests.

- [**ci-agent-audit #62 — Add Factory Droid signature**](https://github.com/layer8labs8/ci-agent-audit/pull/62) — added a YAML signature for the official `Factory-AI/droid-action`, `droid exec`, and `@factory/cli`; covered documented prompt inputs and flags, open actor settings, and high-autonomy/permission-bypass options (`--auto high` and `--skip-permissions-unsafe`) with narrowly scoped detection (**Developer tooling · YAML · CI/CD · Security**). Merged on November 14, 2026 (UTC); YAML parsing and regex smoke checks passed.

- [**Ansible community.postgresql #976 — Respect requested privileges when revoking default privileges**](https://github.com/ansible-collections/community.postgresql/pull/976) — fixed `postgresql_privs` so `state: absent` with `type: default_privs` revokes only the requested `privs` on the requested `objs`, rather than unconditionally revoking all privileges across hard-coded object classes; preserved unrelated default ACLs and existing `state: present` behavior, corrected uppercase `SCHEMAS` handling, and added unit/integration regression coverage for selective revocation, `ALL_DEFAULT`, check mode, and idempotency (**Python · PostgreSQL · Ansible · SQL · Integration testing · Pytest**). Merged on November 11, 2026 (UTC).

- [**rk-deploy #8 — Add Simplified Chinese specification translation**](https://github.com/anguoyang/rk-deploy/pull/8) — translated the technical specification while preserving all fenced code blocks, CLI commands, filenames, paths, identifiers, configuration keys, tables, and exit-code meanings; verified 7 code blocks, 71 inline identifiers, 17 headings, and 37 table rows (**Documentation · Markdown · Simplified Chinese · Technical writing**). Merged on November 5, 2026 (UTC).
- [**rk-deploy #7 — Add fleet-aware uninstall command**](https://github.com/anguoyang/rk-deploy/pull/7) — implemented `rkdeploy uninstall` with fleet-wide inventory, last-deployment protection, safe systemd cleanup, shared-data preservation by default, symlink/path safeguards, and regression tests for failure and recovery cases (**Python · CLI · Linux · Deployment tooling · Safety · Pytest**). Merged on November 5, 2026 (UTC).
- [**ci-agent-audit #58 — Propagate GitLab `before_script` exports**](https://github.com/layer8labs8/ci-agent-audit/pull/58) — propagated exported-variable taint from `before_script` into `script`, supported inherited top-level `default.before_script`, respected `inherit: default: false`, kept `after_script` isolated, and added regression coverage for tainted/static exports and default inheritance (**Python · GitLab CI · Security · Pytest · CI/CD**). Merged on November 4, 2026.
- [**ci-agent-audit #33 — Add Qwen Code signature**](https://github.com/layer8labs8/ci-agent-audit/pull/33) — added signature coverage for the Qwen Code GitHub Action, `qwen` CLI, and `@qwen-code/qwen-code` package, including the `prompt` input, `-p`/`--prompt` flags, and YOLO-mode arguments (**Developer tooling · YAML · CI/CD · Security**). Merged on November 4, 2026.
- [**laya-guard #101 — Allow safe project-relative `chmod` commands**](https://github.com/scs0209/laya-guard/pull/101) — added a narrowly scoped safe-command allowlist for `chmod +x`, `chmod u+x`, and `chmod a+x` on eligible relative project paths, while rejecting recursive operations, unsafe paths, `.git/` targets, numeric modes, and glob-based bypasses; added regression coverage and updated the rule-verdict snapshot (**Python · Security policy · YAML · Pytest · Open source**). Fixes [#94](https://github.com/scs0209/laya-guard/issues/94); merged on November 3, 2026.
- [**Ansible community.postgresql #967 — Handle PostgreSQL prerelease versions in `postgresql_ping`**](https://github.com/ansible-collections/community.postgresql/pull/967) — added a fallback to `current_setting('server_version_num')` for PostgreSQL beta and release-candidate versions, while preserving existing release-version parsing and output; added regression coverage for PostgreSQL 19 beta/RC and regular release versions (**Python · PostgreSQL · Ansible · Testing**). Merged after maintainer approval.
- [**memtomem #2998 — Explain how to add tags when the tag list is empty**](https://github.com/memtomem/memtomem/pull/2998) — improved the CLI empty-state message with a concrete `mm add "..." --tags a,b` example and added regression assertions for the hint (**Python · CLI · Developer experience · Testing**). Merged after maintainer review.
- [**memtomem #2997 — Add IPv6 coverage for CSRF host helpers**](https://github.com/memtomem/memtomem/pull/2997) — added parameterized regression tests for bracketed IPv6 hosts, port stripping, malformed values, and Origin parsing in the CSRF helpers (**Python · IPv6 · CSRF · Testing**). Approved by the maintainer with CI reported green.
- [**rk-deploy #6 — Add a controller-side dry-run deploy preview**](https://github.com/anguoyang/rk-deploy/pull/6) — added `rkdeploy deploy --dry-run` to preview each selected board's package, resolved install root, and fully rendered systemd unit on the controller, with tests verifying that fleet execution, SSH commands, and SCP uploads are not invoked (**Python · CLI · Deployment tooling · Testing**). The maintainer verified the implementation and confirmed all 15 tests passed.
- [**ci-agent-audit #31 — Add Amp CLI signature**](https://github.com/layer8labs8/ci-agent-audit/pull/31) — added a signature covering the `amp` CLI, its package identifiers and execute-mode flags, and the Amp Code Review GitHub Actions container (**Developer tooling · YAML · CI/CD**). Merged and shipped in [ci-agent-audit v0.1.4](https://github.com/layer8labs8/ci-agent-audit/releases/tag/v0.1.4), whose release notes credit @faizansaiyed123 for the Amp contribution.
- [**Home Assistant Frontend #54468 — Fix light color temperature gradient in RTL**](https://github.com/home-assistant/frontend/pull/54468) — RTL-aware light color temperature gradient in the Lovelace light color-temperature card feature (**Web frontend · TypeScript · CSS**).
- [**Sentry JavaScript #25488 — Cloudflare Workers KV instrumentation**](https://github.com/getsentry/sentry-javascript/pull/25488) — added tracing for Workers KV `get`, `getWithMetadata`, `put`, `delete`, and `list`; merged and included in [Sentry JavaScript SDK v11.10.0](https://github.com/getsentry/sentry-javascript/releases/tag/11.10.0).
- [**TrustFlow SDK #586 — Export `isWalletRejection`**](https://github.com/trustflow-protocol/trustflow-sdk/pull/586) — public wallet entry-point export with regression coverage.
- [**Sentry JavaScript #25357 — Export the `LoaderSentry` type**](https://github.com/getsentry/sentry-javascript/pull/25357) — TypeScript type for the CDN loader interface.
- [**Sentry Python #7825 — Move active-thread tracking into Starlette**](https://github.com/getsentry/sentry-python/pull/7825) — centralizes sync-handler thread tracking.
- [**Awesome Claude Agents #12 — Modernize React Component Architect agent for React 19/Next.js 14**](https://github.com/vijaythecoder/awesome-claude-agents/pull/12) — Reworked the React Component Architect agent definition to emphasize React 19, the Next.js App Router, Server Components, and current UI patterns (**Developer tooling · Markdown · React/Next.js guidance**).

## Technical toolkit

| Area | Technologies |
|---|---|
| Backend | Python · FastAPI · Flask · Pydantic · REST · OAuth2 / JWT |
| Data and async | PostgreSQL · SQLAlchemy · Alembic · Redis · ARQ · Celery · Procrastinate |
| Realtime and processing | WebSockets · Server-Sent Events · FFmpeg · background workers |
| Frontend | React · Next.js · TypeScript · Vite · Tailwind CSS |
| Delivery and verification | Docker · GitHub Actions · Pytest · integration testing · Playwright |

I prefer implementation evidence over arbitrary performance numbers, user counts, or decorative statistics. The [engineering evidence guide](./docs/ENGINEERING.md) maps major profile claims to the code that implements them.

<p align="center"><strong>Backend Developer · Python APIs · Full-Stack Systems</strong></p>