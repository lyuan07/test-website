---
name: ticket-36
description: Hide decorative feature icons from screen readers — last green run 2026-12-21T22-18-49-6727
metadata:
  type: project
---

# Ticket 36: Hide decorative feature icons from screen readers

- Last green run: 2026-12-21T22-18-49-6727
- Changed 2 source file(s): site/index.html, tests/test_site.py
- Key decisions:
  - [scope] Complexity tier: small — cost cap sized to $5 / 500,000 tokens
  - [scope] Work shape: deterministic — Apply a specified attribute to three existing elements and verify it with a focused regression test and the existing test suite.
  - [Implementation] **Regression scope**: Follow the existing local HTMLParser test convention, tracking the feature-grid div's nesting so the count and aria-hidden assertions appl…
