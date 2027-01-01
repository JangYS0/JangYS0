### Yunseok Jang (장윤석) — Senior Backend Engineer

> **Note:** 실무 금융·통신 Java/Spring 코드는 사내 비공개 저장소이며, 개인 GitHub에는 **결제·정산 레퍼런스 아키텍처**(Java 21/Spring Boot)와 **DB·보안 유틸리티 CLI**를 공개하고 있습니다.

10+ years building and operating high-reliability **Java / Spring** backend systems across **financial payment** (Woori Card, LG PAY) and **telecom / cloud** (KT GiGA Genie, KT Cloud) domains.

---

#### Core Stack
![Java](https://img.shields.io/badge/Java-21-1e293b?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x_%2F_4.x-166534?style=flat-square)
![JPA](https://img.shields.io/badge/JPA_%2F_MyBatis-334155?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1e3a8a?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle_%2F_Tibero-7f1d1d?style=flat-square)
![ALTIBASE](https://img.shields.io/badge/ALTIBASE_%2F_MariaDB-334155?style=flat-square)
![Vue 3](https://img.shields.io/badge/Vue_3-14532d?style=flat-square)

---

#### Featured Java / Spring Boot Reference Architecture
- **[payment-idempotency-settlement](https://github.com/JangYS0/payment-idempotency-settlement)** — Java 21 / Spring Boot / JPA reference architecture for financial payment & settlement:
  - **Idempotency & Payload Hash Guard:** `uk_payment_idempotency_key` + SHA-256 request fingerprint prevents duplicate PG approvals under 16-thread bursts & flags mismatched replays (`409 Conflict`).
  - **Transaction-Scope Minimization:** `REQUIRES_NEW` split keeps slow PG HTTP I/O outside database transactions (protecting HikariCP pools).
  - **PG Timeout Net-Cancel (망취소):** Automatic compensation retries on `PgTimeoutException` with `RECONCILIATION_REQUIRED` fallback.
  - **Decoupled Daily Settlement Batch:** Composite-index (`status, settled, approved_at`) paged aggregation with `BigDecimal` precision and idempotent re-run guard.

---

#### Enterprise Backend Highlights
- **Payment Integrity & Financial Systems (Woori Card, LG PAY):** Built easy-payment approval/cancellation flows with duplicate-request blocking & timeout auto-rollback, plus MyData 1st/2nd standard API portals.
- **Zero-Incident Operations & Query Tuning (KT GiGA Genie):** Maintained **4+ consecutive years with 0 critical incidents** on auth, subscription, and billing back-office; cut bulk-query API latency by **~30%** via execution-plan analysis and composite index redesign.
- **Settlement Automation (KT Cloud Marketplace):** Automated partner onboarding, review, contract, and settlement pipelines with Spring Boot/JPA & Vue 3, cutting manual processing time by **~50%**.

---

#### Systems Engineering Lab & Live Benchmarks
- **[jangys0.github.io](https://jangys0.github.io/)** ([한국어 허브](https://jangys0.github.io/ko/)) — Interactive KV-cache VRAM sizer, PostgreSQL `EXPLAIN BUFFERS` disk-spill calculator, strict LLM JSON Schema linter, and CLI specifications.

#### Open-Source Zero-Dependency CLI Tools (MIT) — [NerdKit](https://global-utils.com/en)

| Area | Repository | Description | Web Tool |
|---|---|---|---|
| **DB / SQL** | **[pg-explain-hotspot](https://github.com/JangYS0/pg-explain-hotspot)** | PostgreSQL `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` hotspot & row-skew detector | [SQL Explain Visualizer](https://global-utils.com/en/sql-explain-visualizer) |
| **Security** | **[jwt-audit-cli](https://github.com/JangYS0/jwt-audit-cli)** | Offline JWT decoder & claim security auditor (`alg:none`, missing `exp`/`iss`/`aud`) | [JWT Decoder](https://global-utils.com/en/jwt-decoder) |
| **Privacy** | **[har-redact](https://github.com/JangYS0/har-redact)** | Scrub Bearer tokens, cookies, query & GraphQL secrets from Chrome `.har` exports | [HAR Analyzer](https://global-utils.com/en/har-analyzer) |
| **Backend ID** | **[uuidv7-inspect](https://github.com/JangYS0/uuidv7-inspect)** | RFC 9562 UUIDv7 generator & 48-bit timestamp decoder CLI | [UUID Generator](https://global-utils.com/en/uuid-generator) |
| **Security** | **[csp-lint-cli](https://github.com/JangYS0/csp-lint-cli)** | Static Content-Security-Policy (CSP) XSS header auditor CLI | [CSP Generator](https://global-utils.com/en/csp-generator) |
| **Security** | **[redos-lint](https://github.com/JangYS0/redos-lint)** | Static linter for catastrophic backtracking (ReDoS) regex patterns | [Regex Visualizer](https://global-utils.com/en/regex-visualizer) |
| **MCP / AI** | **[nerdkit-mcp](https://github.com/JangYS0/nerdkit-mcp)** | Local Node.js `stdio` MCP server (`redact_har_secrets`, `analyze_postgres_explain`, `calculate_llm_vram`) | [MCP Inspector](https://global-utils.com/en/mcp-inspector) |
| **API / Schema** | **[openapi-zod-lint](https://github.com/JangYS0/openapi-zod-lint)** | OpenAPI 3.0/3.1 & LLM Structured Output JSON Schema linter | [OpenAPI Converter](https://global-utils.com/en/openapi-converter) |
| **Runtime** | **[edge-crypto-check](https://github.com/JangYS0/edge-crypto-check)** | Detect Node-only `crypto`/`Buffer`/`fs` APIs in Edge Middleware & Workers | [NerdKit](https://global-utils.com/en) |
| **AI Infra** | **[llm-vram-calc](https://github.com/JangYS0/llm-vram-calc)** | Estimate GQA, DeepSeek HCA+CSA, and Qwen3.5 Gated DeltaNet GPU VRAM sizing | [GPU VRAM Calculator](https://global-utils.com/en/gpu-vram-calculator) |
| **ORM / DDL** | **[sql-to-drizzle-cli](https://github.com/JangYS0/sql-to-drizzle-cli)** | Convert PostgreSQL/MySQL DDL to Drizzle ORM & Prisma schemas offline | [SQL to Drizzle](https://global-utils.com/en/sql-to-drizzle) |
| **Kubernetes** | **[compose-to-k8s-cli](https://github.com/JangYS0/compose-to-k8s-cli)** | Translate Docker Compose services to K8s manifests (`/bin/sh -c`, `Mi`/`Gi`, RFC 1123) | [Compose to K8s](https://global-utils.com/en/docker-to-k8s) |
| **Design CSS** | **[tailwind-oklch-cli](https://github.com/JangYS0/tailwind-oklch-cli)** | Generate Tailwind CSS v4 `@theme` 50–950 OKLCH ramps with WCAG 2.1 contrast | [Tailwind v4 Studio](https://global-utils.com/en/tailwind-v4-theme) |

#### Featured Zero-Upload Browser AI Cost & Engineering Calculators — [NerdKit](https://global-utils.com/en)
- **[Dec 2026 Frontier LLM Token & Cost Calculator](https://global-utils.com/en/llm-token-calculator)** — 31 official models (Gemini Helium, GPT-6.3 Astra, Claude Fable 5.2/5.5, DeepSeek V4.1, Qwen4-Max, Grok 4.7, Mistral Large 4/Small 4, Llama 4) with Batch/Priority/Off-Peak tiers & cache write break-even.
- **[Multi-Turn AI Agent Loop & GPU TCO Calculator](https://global-utils.com/en/ai-agent-cost-calculator)** — Per-turn quadratic carry-forward context math, multimodal/search/RAG fees, and 730h/mo self-hosted GPU break-even.
- **[Dec 2026 31-Model Pricing Cheat Sheet (Public Gist)](https://gist.github.com/JangYS0/a326e73c679fe8ad9f85148a3b3e1690)** — Copy-ready Markdown pricing matrix.
