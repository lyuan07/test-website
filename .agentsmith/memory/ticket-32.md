---
name: ticket-32
description: Stack footer items on small screens — last green run 2026-12-21T22-05-08-af25
metadata:
  type: project
---

# Ticket 32: Stack footer items on small screens

- Last green run: 2026-12-21T22-05-08-af25
- Changed 2 source file(s): site/styles.css, tests/test_site.py
- Key decisions:
  - [scope] Complexity tier: small — cost cap sized to $5 / 500,000 tokens
  - [scope] Work shape: deterministic — The breakpoint, stacking order, alignment, spacing, and preservation of the desktop layout are explicitly specified.
  - [Implementation] **Responsive footer coverage**: Add a dedicated inclusive 480px media query and dependency-free CSS/HTML assertions matching the existing test style, checking t…
