# 2026-12-21-9427a — verbatim from the ticket

The existing footer adapts to small screens with focused regression coverage while preserving its desktop layout.

Every block below is copied byte for byte out of the ticket. Nothing here is a summary; the segment id is the ticket's own anchor.

## segment 1 (ticket lines 1–1)

At viewport widths up to and including 480px, stack the existing footer logo above the tagline, left align both and set a 12px gap. Keep the current horizontal footer above 480px. No HTML changes. Add a focused regression test without weakening existing tests. Run python3 -m unittest discover -s tests -v. Keep changes limited to the requested site file and tests. Draft PR only. Do not merge or deploy.
