# Awesome-Event-Driven-Webhooks

## Top Event-Driven Webhooks Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Inbound & Outbound Webhook Gateways, Alert & Incident Webhook Automation, Low-Code Event Workflows, HMAC Signature Verification & Standard Webhooks, Local Webhook Tunnels & Durable Event Workers*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Event-Driven Webhooks**. These webhook brokers, workflow automation engines, alert routers, and local inspection tunnels capture real-time HTTP events from observability tools, payment gateways, CRMs, and Git forges—verifying HMAC signatures, smoothing burst traffic, transforming JSON payloads, executing multi-step conditional workflows, and guaranteeing delivery with exponential retries and dead-letter queues.



**Examples** include Dynatrace Problem Notifications & Workflows (Webhooks), Svix, Hookdeck, Zapier, Make (formerly Integromat), Pipedream, Workato, Tray.ai (Tray.io), n8n Cloud, and PagerDuty Event Orchestration (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, visual event & webhook workflow engines (n8n, Activepieces, Kestra, Windmill, Automatisch, Node-RED, Huginn), bidirectional & outbound webhook gateways (Convoy, Svix OSS, Outpost, Hook0, Webhook), incident/alert webhook routers (Keep, Grafana OnCall, Shuffle), and local webhook debugging/tunneling utilities (Webhook.site OSS, Pangolin, frp, bore) — ideal for backend engineers, SREs, integration architects, and DevOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Dynatrace Webhooks & AutomationEngine](https://dynatrace.com)** | Enterprise observability webhook and workflow platform pushing real-time Davis AI root-cause problem notifications and custom JSON payloads into ITSM, ChatOps, and auto-remediation pipelines. | **$7/mo per host** (Foundation & Discovery) or **$29/mo per host** (Infrastructure) | **15-day free trial** (sandbox access to full observability & automation platform) | **~$13B–$15B Market Cap** (~$2.18B TTM Revenue) |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service (iPaaS) offering high-throughput HTTP webhook listeners, event-driven recipes, RBAC governance, and 1,200+ enterprise connectors. | **$75/mo** (Pro, 2,500 credits/mo, up to 3 users) | **Free forever:** 50,000 one-time credits; Enterprise free trials via sales | **$5.7B Valuation** (Series E) |
| **[Zapier](https://zapier.com)** | Ubiquitous no-code automation platform connecting instant Webhooks by Zapier with 7,000+ cloud SaaS applications, multi-step filters, formatters, and conditional branching. | **$19.99/mo** billed annually ($29.99/mo monthly; Professional, 750 tasks/mo) | **Free forever:** 100 tasks/mo, 2-step Zaps only, 15-min polling | **$5.0B Valuation** (~$300M+ ARR) |
| **[PagerDuty (Event Orchestration & Webhooks)](https://pagerduty.com)** | Real-time digital operations platform ingesting monitoring webhooks, deduplicating/enriching alerts via Event Orchestration rules, and triggering outbound incident webhooks and on-call escalations. | **$21/user/mo** billed annually ($25/user/mo monthly; Professional) | **Free forever:** up to 5 users, 1 schedule, 1 escalation policy, 100 SMS/phone notifications/mo | **~$1.3B Market Cap** (~$496M TTM Revenue) |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable AI and universal iPaaS automation platform empowering enterprise teams to build multi-step webhook workflows, data transformations, and AI agent automations. | **$50/mo** starting (Pro/entry production, sales-led) | **Sales-led free trial** (no self-serve free tier; trial length & limits arranged via sales) | **$600M Valuation** (~$150M raised) |
| **[Make (formerly Integromat)](https://make.com)** | Visual no-code/low-code event workflow platform featuring instant custom webhooks, JSON/XML parsers, iterators, error-handling routes, and thousands of SaaS app modules. | **$9/mo** billed annually ($12/mo monthly; Core, 10,000 credits/mo) | **Free forever:** 1,000 credits/mo, 2 active scenarios, 15-min min interval | **~$50M–€100M+ ARR** (Acquired by Celonis, $13B parent valuation) |
| **[Svix](https://svix.com)** | Enterprise-grade Webhooks-as-a-Service platform enabling SaaS providers to deliver signed, reliable outbound webhooks with exponential retries, delivery logs, and an embeddable customer portal. | **$20/mo** (Basic; Professional starts at $490/mo) | **Free forever:** 50,000 messages/mo, 50 msg/sec, 7-day retention | **~$52M+ Est. Valuation** (~$3.4M–$5M ARR) |
| **[n8n Cloud](https://n8n.io)** | Managed cloud hosting for the source-available n8n workflow engine uniting instant webhook triggers, visual node routing, custom JavaScript/Python code, and AI agents. | **€20/mo** (~$24/mo) billed annually (Starter, 2,500 executions/mo) | **14-day free trial** (1,000 workflow executions, Pro features); Self-hosted Community Edition is free forever | **~$20M+ Funding** (Open-core, Sequoia-backed; valuation undisclosed) |
| **[Pipedream](https://pipedream.com)** | Developer-first event-driven integration platform uniting instant HTTP webhook endpoints, managed OAuth across 2,000+ APIs, and serverless Node.js/Python code execution. | **$29/mo** (Developer) / **$99/mo** billed annually (Connect Startup) | **Free forever:** 3 active workflows, daily test runtime quota (750s/day), 10 dev users on Connect | **~$20M–$22.4M Funding** (Acquired by Workday) |
| **[Hookdeck](https://hookdeck.com)** | Event gateway and asynchronous message queue for incoming and outgoing webhooks offering burst rate-limit smoothing, payload filtering/transformations, automatic retries, and dead-letter recovery. | **$39/mo** base + usage (Team, includes 10,000 events, 7-day retention) | **Free forever:** 10,000 events/mo, 3-day retention, 5 events/sec (Outpost: 50,000 events/mo) | **~$2.7M–$5.5M Funding** (~$300K–$900K est. ARR) |



## Open-Source GitHub Projects



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Flagship self-hostable workflow automation platform uniting instant HTTP/webhook triggers, custom response nodes, payload transformations, JavaScript/Python scripting, and 400+ SaaS/database integrations.



- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Modern, TypeScript-first open-source Zapier and Make alternative featuring instant webhook triggers, extensible npm-based "Pieces" connectors, human-in-the-loop approvals, and self-hosted Docker deployment.



- **[Convoy (`frain-dev/convoy`)](https://github.com)**  

  High-performance open-source bidirectional webhooks gateway written in Go handling both incoming webhook ingestion (from Stripe, GitHub, Shopify, Dynatrace) and outgoing customer webhook fan-out at scale.



- **[Svix Open-Source (`svix/svix-webhooks`)](https://github.com)**  

  Leading open-source outbound webhook delivery server written in Rust providing cryptographic HMAC signing, exponential-backoff retries, circuit breaking, and delivery audit logs.



- **[Outpost (`hookdeck/outpost`)](https://github.com)**  

  Modern open-source outbound event and webhook delivery engine built by Hookdeck supporting multi-destination fan-out (Webhooks, AWS SQS, RabbitMQ, GCP Pub/Sub), retries, and customer portals.



- **[Hook0 (`hook0/hook0`)](https://github.com)**  

  Self-hostable open-source Webhooks-as-a-Service (WaaS) platform written in Rust offering multi-tenant event subscriptions, HMAC signatures, automatic retries, and a React management UI.



- **[Webhook (`adnanh/webhook`)](https://github.com)**  

  Lightweight, zero-dependency open-source incoming webhook server written in Go creating HTTP endpoints that validate HMAC signatures/headers and trigger shell scripts or deployment hooks.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Modern open-source AIOps and alert webhook router (PagerDuty Event Orchestration alternative) ingesting, deduplicating, enriching, and routing alert webhooks across Dynatrace, Prometheus, Datadog, Sentry, and Slack.



- **[Grafana OnCall (`grafana/oncall`)](https://github.com)**  

  Developer-first open-source incident response and webhook escalation engine receiving alert webhooks from Prometheus, Alertmanager, Datadog, and Dynatrace to drive multi-step on-call paging.



- **[Shuffle (`Shuffle/Shuffle`)](https://github.com)**  

  Open-source Security Orchestration, Automation, and Response (SOAR) platform turning security alert webhooks into automated enrichment, containment, and ticketing workflows.



- **[Kestra (`kestra-io/kestra`) & Windmill (`windmill-labs/windmill`)](https://github.com)**  

  Modern open-source event-driven orchestration and developer automation platforms reacting to incoming webhooks with YAML workflows or high-speed Rust-executed Python/TypeScript/Go scripts.



- **[Automatisch (`automatisch/automatisch`)](https://github.com)**  

  Open-source, self-hosted Zapier and Make alternative built with Node.js enabling organizations to connect webhooks and cloud apps while retaining full data sovereignty.



- **[Node-RED (`node-red/node-red`)](https://github.com)**  

  Ubiquitous open-source flow-based visual wiring tool built on Node.js with native HTTP-in/HTTP-response nodes and thousands of community plugins for rapid webhook prototyping.



- **[Inngest (`inngest/inngest`) & Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com)**  

  Developer-first open-source event-driven durable workflow engines turning incoming webhook events into rate-limited, fault-tolerant, multi-step TypeScript and Python background jobs.



- **[Standard Webhooks (`standard-webhooks/standard-webhooks`)](https://github.com)**  

  Open-source industry specification and multi-language SDK suite standardizing webhook payload envelopes, timestamp replay protection, and HMAC-SHA256 signature verification.



- **[Webhook.site Open-Source (`webhooksite/webhook.site`)](https://github.com)**  

  Self-hosted open-source edition of Webhook.site built with Laravel and Angular for inspecting, debugging, transforming, and forwarding incoming HTTP webhook payloads privately.



- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com)**  

  Ultra-fast, single-binary open-source stream processor written in Go ingesting high-volume HTTP webhooks and routing transformed events into Kafka, NATS, SQS, PostgreSQL, or S3.



- **[Pangolin (`fosrl/pangolin`) & Cloudflare `cloudflared` (`cloudflare/cloudflared`)](https://github.com)**  

  Self-hosted tunneled reverse-proxy managers and outbound-only tunnel daemons exposing local development or private webhook receivers securely over HTTPS without opening firewall ports.



- **[bore (`ekzhang/bore`) & frp (`fatedier/frp`)](https://github.com)**  

  Minimalist, ultra-fast open-source TCP/HTTP tunneling tools written in Rust and Go (self-hosted ngrok alternatives) for forwarding live webhook traffic to `localhost` during development.



- **[Valkey (`valkey-io/valkey`) & BullMQ (`taskforcesh/bullmq`)](https://github.com)**  

  Battle-tested open-source in-memory datastore and distributed queue engine implementing exponential backoff retries, concurrency throttling, and dead-letter queues for webhook workers.
