---
name: ticket-26
description: Name the primary navigation — last green run 2026-12-21T21-45-23-a6d7
metadata:
  type: project
---

# Ticket 26: Name the primary navigation

- Last green run: 2026-12-21T21-45-23-a6d7
- Changed 2 source file(s): site/index.html, tests/test_site.py
- Key decisions:
  - [scope] Complexity tier: small — cost cap sized to $5 / 500,000 tokens
  - [scope] Work shape: deterministic — The ticket specifies an exact aria-label value and a focused regression test with no design choices required.
  - [Implementation] **Navigation regression**: Follow the existing nested HTMLParser convention to count all nav elements and assert the sole navigation has aria-label="Primary", r…
