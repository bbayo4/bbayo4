# Hi, I’m Buba

I’m a senior software engineer in Vancouver, Washington, with 10+ years of experience building customer-facing mobile and web applications. I work across the stack, from React, React Native, and TypeScript interfaces to the backend services that power them.

At Beacon Building Products and QXO, I built features that helped customers manage orders, track deliveries, and get quotes. My work also included geospatial search and AI-powered product discovery.

I worked with product and engineering teams to understand business requirements, design systems we could maintain, integrate backend services, and improve reliability in production.

I start with what the customer is trying to do. That shapes my decisions about architecture, performance, security, and how we keep the service reliable once it’s live.

[Portfolio](https://bubabayo.com) · [LinkedIn](https://www.linkedin.com/in/buba-bayo-734887132/)

## What I’m building

**Nyam Platform** · Independent project · 2024–present

I’m building Nyam for local commerce and delivery in The Gambia. Customers order from nearby shops, merchants manage their catalogs, couriers handle deliveries, and an operations team supports all three.

### AI features

- **Order Copilot.** A customer can ask “Where’s my order?” or “What happened to my refund?” I built a Claude tool-calling loop with three read-only tools scoped to the customer’s order. `read_order_snapshot` checks payment, delivery windows, and delays. `read_timeline` explains what happened and who acted. `read_refunds_claims` checks refund amounts and claim status. The API validates the model’s answer against the allowed responses and next steps. If the model times out, the customer still gets an update derived from the order data.
- **Discovery Assistant.** A shopper can ask for a meal within a budget or enough food for a group. I combined keyword search with Voyage AI embeddings in PostgreSQL using pgvector. The backend checks live catalog eligibility, then gives Claude a shortlist to rank. It verifies the reasons shown to the shopper, such as price or serving count, and can return the original search results if the model is unavailable.
- **Merchant Catalog Copilot.** A merchant can paste a price list or CSV to draft items in their shop’s own categories. During onboarding, they can also upload a menu photo or PDF. The model extracts names and prices, the API validates each line, and the merchant reviews the draft before saving it.
- **AI-assisted code review.** I built a pull-request reviewer with separate correctness and security agents. It gives each agent the diff and relevant code context, validates their structured findings, and posts the review to GitHub.

### Backend and engineering tools

| Area | How I built it |
| --- | --- |
| Commerce API | A multi-tenant REST API in TypeScript, Node.js, and NestJS handles catalogs, orders, payments, refunds, merchant payouts, dispatch, and notifications. Three web apps and two Expo mobile apps share a TypeScript SDK. |
| Data and AI services | PostgreSQL and Knex handle application data and migrations. pgvector indexes catalog embeddings. The NestJS API runs the assistants through the Anthropic SDK, with Zod for validation. An auxiliary Python service uses FastAPI, Pydantic, and Uvicorn for health and model-registry endpoints. |
| Testing and evaluation | Catalog extraction evaluations exercise the importer. Automated tests cover order tool calls, discovery fallbacks, and the embedding pipeline. Playwright exercises end-to-end flows, and pytest, Ruff, and mypy check the Python service. |
| Delivery and observability | I use pnpm workspaces, Docker Compose, and GitHub Actions for development, builds, and delivery. OpenTelemetry traces model calls and token use, with Datadog dashboards and GCP monitoring for operations. |

## Recent experience

### QXO · Senior Software Engineer, Mobile & Web · 2025–Aug 2026

- Owned the React Native app for iOS and Android and led the transition from Beacon to QXO while preserving customers’ existing installations.
- Integrated Forter fraud scoring and WorldPay eProtect into mobile checkout. Built live delivery tracking with Mapbox so customers could see delivery status and estimated arrival times.
- Built an on-call portal with 100 automated health checks and 14 runbooks. Engineers could review incident evidence and hand off active issues at shift changes.

### Beacon Building Products · Senior Software Engineer, Mobile Lead · 2021–2025

- Led five engineers from the first app architecture through dozens of iOS and Android releases. We shipped with Ionic, Angular, and Capacitor. I later designed the migration to React Native and set up automated builds, signing, and releases.
- Built a voice-activated shopping assistant using speech recognition and Constructor.io search. I also built interactive storm maps that let users filter hail and wind reports and follow storm paths.

## Tools I work with

| Area | Technologies |
| --- | --- |
| Web and mobile | TypeScript, React, Next.js, React Native, Expo, Angular, Ionic, Capacitor |
| APIs, data, and AI | Node.js, NestJS, Python, FastAPI, PostgreSQL, pgvector, LLM tool calling |
| Delivery and operations | GCP, Docker, GitLab CI, Bitrise, Fastlane, Jest, Crashlytics, Statsig |

## Earlier roles

| Company | Role | Years |
| --- | --- | --- |
| DXC Technology | Senior Application Designer | 2020–2021 |
| Genpact | Lead Front-End Developer | 2019–2020 |
| Big Mirror Labs | Frontend Web Developer | 2018–2020 |
| Tata Consultancy Services | Software Engineer, Consultant | 2016–2017 |
| Macy’s Technology | UI Developer | 2015–2016 |

## Education

- **University of The Gambia** — B.S. in Computer Science
- **Lake Washington Institute of Technology** — System and Application Development
