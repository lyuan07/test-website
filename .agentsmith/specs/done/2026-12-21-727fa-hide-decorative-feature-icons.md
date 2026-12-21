# 2026-12-21-727fa — verbatim from the ticket

The three decorative feature icons are hidden from screen readers while the visible page remains unchanged.

Every block below is copied byte for byte out of the ticket. Nothing here is a summary; the segment id is the ticket's own anchor.

## segment 1 (ticket lines 1–1)

Add aria-hidden="true" to each of the three existing .feature-grid .icon elements only. Keep their symbols visible and headings, paragraphs and styles unchanged. Add a focused regression test without weakening existing tests. Run python3 -m unittest discover -s tests -v. Keep changes limited to the requested site file and tests. Draft PR only. Do not merge or deploy.
