# 2026-12-21-1193a — verbatim from the ticket

The existing Customers navigation link resolves to the customer trust section through a unique anchor.

Every block below is copied byte for byte out of the ticket. Nothing here is a summary; the segment id is the ticket's own anchor.

## segment 1 (ticket lines 1–1)

Add id="customers" to the existing trust section so the existing Customers link scrolls to it. Ensure exactly one element has this ID. Keep existing copy, links and styles. Add a focused regression test without weakening existing tests. Run python3 -m unittest discover -s tests -v. Keep changes limited to the requested site file and tests. Draft PR only. Do not merge or deploy.
