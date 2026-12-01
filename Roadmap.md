# Roadmap

This page mirrors the [roadmap in the README](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant#roadmap).

- **Phase 1 — Knowledge base and project setup** ✅
  - [x] Bundle the official ASVS 5.0.0 CSV and verify it by checksum.
  - [x] Requirement lookups, BM25 search with level and chapter filters, and level checklists.
  - [x] CI, Docker image, client examples, contribution workflow.
- **Phase 2 — Static security checks** ✅
  - [x] Scan source code for injection (SQL, OS command, template, `eval`), DOM XSS sinks, path traversal, unsafe deserialization, XXE, disabled TLS verification, JWT verification bypasses, insecure randomness, weak cryptography and password hashing, hardcoded secrets, cookie flags, permissive CORS, debug mode and secrets in logs. Every finding names its ASVS requirement, level and CWE.
  - [x] Audit nginx configuration and HTTP response headers (HSTS, CSP, `frame-ancestors`, `nosniff`, `Referrer-Policy`, COOP, CORS, cookies, version disclosure, TLS settings).
  - [x] Audit a whole project folder read-only and group the findings by ASVS requirement, chapter and level.
  - [x] Code review prompt that combines the scanner with the level checklist.
- **Phase 3 — Working with the PCI DSS compliance assistant** ✅
  - [x] Community mapping between ASVS 5.0.0 and PCI DSS v4.0.1 requirement IDs (61 PCI DSS controls), including where the two standards conflict (password composition and rotation, lockout, idle timeout, reuse).
  - [x] Findings, requirements and checklists from each server carry the other standard's IDs, and each server's instructions explain how to use the other.
  - [x] One review prompt drives both servers for a combined application security and PCI DSS readiness report.
- **Phase 4 — First release**
  - [x] Release workflow: tests, then PyPI (so `uvx mcp-server-asvs-security-assistant` works without cloning), a multi-arch image on `ghcr.io` and the MCP Registry, with a TestPyPI dry run.
  - [ ] Publish `v0.1.0`.
  - [ ] Demo and wiki.
- **Later**
  - [ ] SARIF output for GitHub Code Scanning, and AST-based checks to cut false positives.
  - [ ] Semantic (embedding) search next to BM25.
