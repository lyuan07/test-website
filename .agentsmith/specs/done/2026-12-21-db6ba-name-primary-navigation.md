# 2026-12-21-db6ba — verbatim from the ticket

The existing navigation has its required accessible name and focused regression coverage.

Every block below is copied byte for byte out of the ticket. Nothing here is a summary; the segment id is the ticket's own anchor.

## segment 1 (ticket lines 1–1)

Set aria-label on the existing nav element to Primary. Keep its visible text, links and styling unchanged. Do not add another nav. Add a focused regression test without weakening existing tests. Run python3 -m unittest discover -s tests -v. Keep changes limited to the requested site file and tests. Draft PR only. Do not merge or deploy.
