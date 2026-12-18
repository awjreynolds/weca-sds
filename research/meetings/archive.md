# Which meetings did the archive cover?

18 December 2026. The [archive CSV](archive.csv) reproduces a six-body search captured on 3 October 2026. Filter record_type to event for meetings and item for agenda entries. Join on event_id. Titles show up to 90 characters. The public extract leaves out long context, attachment lists and personal contact details. Use the agenda link on the event row for the source. The [coverage review](README.md) deals with earlier dates, later activity and missing evidence.

## What the numbers mean

The original search observed 218 list pages. The six bodies yielded 159 unique committee and meeting ID pairs, including 11 cancelled entries and 14 future listings. Researchers opened the other 134 agenda pages. The search includes postponements and reconvened meetings. A page or planned date alone never proves a meeting took place.

The 1,327 agenda items include 706 broad leads and 621 other rows. All 159 event counts reconcile to the item register. Opening a page establishes neither substantive review nor a vote.

Three Spatial Development Strategy titles stand out. Find meeting 724 item 12, meeting 726 item 12 and meeting 727 item 15. Eight items matched the name or acronym in the archived title and context screen. The Transport Vision phrase occurs under Chair’s Announcements in meeting 716 item 4. The same screen flagged 11 growth strategy or plan references and 91 earlier transport leads. The flags overlap. Check the [actual publication decision](transport.md) separately. No title search would settle whether a delegated decision occurred.

## Reproduce the checks

The underlying TCR snapshot at revision 773fd814247d049e720293cf394a64a30db6fe2a requires separate access. Match these SHA-256 values in its data/coverage directory before comparing the events and grouped item counts. The public CSV supports the checks below without a sibling checkout.

| Source | SHA-256 |
| --- | --- |
| weca-meetings.json | `1def5be6321384a840055d3d600689f05ac2990af71d89fd06e0d08b41d889f3` |
| weca-coverage.json | `bdd259540f29ca1580f2778cfd993675c07d4f6c4b187a63dee3e9396c966186` |
| weca-item-dispositions.json | `351f0c03acfab76bacd3c539ab2ab6820d08c0fbc7856b038cce8d3b46d59d94` |

Run from the repository root with Python 3.

```python
from collections import Counter
import csv

with open("research/meetings/archive.csv", encoding="utf-8", newline="") as source:
    rows = list(csv.DictReader(source))
events = [r for r in rows if r["record_type"] == "event"]
items = [r for r in rows if r["record_type"] == "item"]
assert len(events) == len({(r["body_id"], r["meeting_id"]) for r in events}) == 159
assert sum(r["agenda_page_fetched"] == "true" for r in events) == 134
assert Counter(r["meeting_exclusion_reason"] for r in events) == {
    "": 134, "future_reference_after_cutoff": 14, "publisher_lists_cancelled": 11
}
assert len(items) == len({r["item_id"] for r in items}) == 1327
counts = Counter(r["event_id"] for r in items)
assert all(counts[r["event_id"]] == int(r["joined_item_row_count"]) for r in events)
assert Counter(r["item_classification"] for r in items) == {
    "broad_scope_title_context_lead": 706, "nonlead_title_scan_record": 621
}
```

Of the 134 opened pages, three have no joined items. Two were postponed (meetings 672 and 557). [Scrutiny on 9 February 2024](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=143&MId=628&Ver=4) was informal. The [annual report, §3.12 and PDF p. 11](https://westofengland-ca.moderngov.co.uk/documents/s8701/OS%20Annual%20Report%20for%20Committee%20Appx.pdf#page=11) records carbon accounting, training and delivery assurance (archive hash prefix `bf0b1ead`). This resolves the meeting type. The original agenda and any informal notes remain missing. The report supplies no formal SDS vote.
