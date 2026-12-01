### Hi, I'm Yunseok Jang (JangYS) 👋

> **Note:** 실무 금융·통신 Java/Spring 코드는 사내 비공개 저장소이며, 개인 GitHub에는 DB·보안·개발자 유틸리티 CLI 위주로 공개하고 있습니다.

I build zero-upload, browser-memory-only developer utilities at **[NerdKit (global-utils.com)](https://global-utils.com/en)** so teams can inspect production files (`.parquet`, `.har`, PostgreSQL `EXPLAIN ANALYZE`, WebAuthn CBOR, `mcp.json`, `docker-compose.yml`) without uploading sensitive data to remote servers.

#### Open-Source Zero-Dependency MIT Tools
- **[pg-explain-hotspot](https://github.com/JangYS0/pg-explain-hotspot)** — Flag PostgreSQL `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` row-estimate mismatches and sequential scans · [Browser SQL Explain Visualizer](https://global-utils.com/en/sql-explain-visualizer)
- **[jwt-audit-cli](https://github.com/JangYS0/jwt-audit-cli)** — Offline JWT decoder & security claim auditor CLI (`alg:none`, missing claims) · [Browser JWT Decoder](https://global-utils.com/en/jwt-decoder)
- **[har-redact](https://github.com/JangYS0/har-redact)** — Strip Bearer tokens, cookies, query secrets, and GraphQL variables from Chrome `.har` exports · [Browser HAR Analyzer](https://global-utils.com/en/har-analyzer)
- **[uuidv7-inspect](https://github.com/JangYS0/uuidv7-inspect)** — RFC 9562 UUIDv7 generator & 48-bit timestamp decoder CLI · [Browser UUID Generator](https://global-utils.com/en/uuid-generator)
- **[csp-lint-cli](https://github.com/JangYS0/csp-lint-cli)** — Static Content-Security-Policy (CSP) XSS header auditor CLI · [Browser CSP Generator](https://global-utils.com/en/csp-generator)
- **[redos-lint](https://github.com/JangYS0/redos-lint)** — Static CLI linter for catastrophic backtracking (ReDoS) regexes · [Browser Regex Visualizer](https://global-utils.com/en/regex-visualizer)
- **[nerdkit-mcp](https://github.com/JangYS0/nerdkit-mcp)** — Local Node.js `stdio` MCP server (`redact_har_secrets`, `analyze_postgres_explain`, `calculate_llm_vram`, `lint_mcp_config`) · [Browser MCP Inspector](https://global-utils.com/en/mcp-inspector)
- **[openapi-zod-lint](https://github.com/JangYS0/openapi-zod-lint)** — OpenAPI 3.1 & LLM Structured Output strict JSON Schema linter CLI · [Browser OpenAPI Converter](https://global-utils.com/en/openapi-converter)
- **[edge-crypto-check](https://github.com/JangYS0/edge-crypto-check)** — Detect Node-only `crypto`/`Buffer`/`fs` APIs in Edge Middleware & Workers
- **[llm-vram-calc](https://github.com/JangYS0/llm-vram-calc)** — Estimate GQA & DeepSeek MLA KV-cache GPU VRAM · [Browser GPU VRAM Calculator](https://global-utils.com/en/gpu-vram-calculator)
