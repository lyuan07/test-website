---
name: ticket-24
description: Clarify the footer tagline — last green run 2026-12-21T21-33-51-cbbe
metadata:
  type: project
---

# Ticket 24: Clarify the footer tagline

- Last green run: 2026-12-21T21-33-51-cbbe
- Changed 2 source file(s): site/index.html, tests/test_site.py
- Key decisions:
  - [scope] Complexity tier: small — cost cap sized to $5 / 500,000 tokens
  - [scope] Work shape: deterministic — The ticket specifies an exact text replacement and a focused regression test with a prescribed test command.
  - [Implementation] **Footer regression**: Follow the existing regex-based section tests and scope the new tagline and exact logo-anchor assertions to the footer, preserving every…
