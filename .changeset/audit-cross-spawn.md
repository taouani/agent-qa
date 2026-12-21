---
"sf-agent-qa": patch
---

Security: `cross-spawn` now needs 7.1.2 or later, which fixes three Windows command and argument injection advisories (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f). Agent-QA uses it to start the host repo's test run, type check and BDD generator. The lock file also moves `@hono/node-server` to 2.1.13 (through the MCP SDK) and `minimatch` to 11.0.21 (through ts-morph), which fixes their moderate advisories. `npm audit --omit=dev` reports no vulnerabilities again.
