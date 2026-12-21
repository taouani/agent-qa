---
"sf-agent-qa": minor
---

Agent-QA now needs Node.js 24 or later (`engines` is `>=24`, and `agent-qa doctor` fails on an older Node). CI runs on Node 24 and 26, on Ubuntu, Windows and macOS. Node 20 is past its end of life, and Node 22 reaches it in April 2027. If `node --version` shows 20 or 22, install Node 24 before you upgrade.
