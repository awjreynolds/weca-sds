# Attachment link gap reconciliation

Prepared 18 December 2026 from the 3 October 2026 WECA item-disposition extract. This file covers its 552 meeting-page links labelled `linked_but_no_matching_retained_source_or_failure_record`, across 107 meetings. It does not include item-level link rows.

## Reconciliation

Compared exact request URLs and decoded `/documents/` host and path identities against the current TCR source and failure registers. Display query parameters are ignored only for `/documents/` paths. Dynamic endpoint query IDs stay part of identity. The source register held 17,237 records (SHA-256 `fbce70c40de30bd786b7051fdcdc5100b28bb447244af3da2ba548beb79a7e16`). The failure register held 1,970 records (SHA-256 `a8f2d4e2aa7cf0a7d7c6fd1379e8546be0f208d88736921f88e9d2e93fb00e08`).

- 109 links match a retained source record by exact URL.
- 1 additional link matches a retained source record by decoded host and path, with a different exact URL. This is document `s10579` for 2025-10-13, body 143, meeting 717, “Items from the Public (Questions, Statements and Petitions) PDF 120 KB”. The source record is `weca-bus-reform-questions-2025-10-13`.
- 442 links across 106 meetings have no match in either register. This is an unresolved register gap, not evidence that a linked file is unavailable or irrelevant.
- 0 links match a failure record.
- All 552 exact request URLs are unique. There are no exact URL repeats in the 552-link set.

A register match establishes a retained source record only. It does not establish reviewed content, a meeting occurrence, a decision, or implementation. The single path-only match is the only additional match recovered through decoded public document ID and path comparison. No same-content hash comparison was made.

## Link types

| Kind from source register | Links | No source or failure match |
| --- | ---: | ---: |
| attachment | 502 | 399 |
| agenda_or_pack | 26 | 23 |
| minutes | 13 | 10 |
| supplement_or_replacement | 11 | 10 |

The [link register](attachment-gaps.csv) preserves each date, body, meeting, link kind, visible document label, public document ID/path, exact request URL, and any matched source IDs. Labels and paths are public link metadata, not document contents. The row-level priority flag and terms reproduce the source screen.

## Review first

The source screen flags 93 links using visible title/context scope terms. All 93 flagged links now match source records by exact URL. Review their retained documents first, then record content locators and trace any cited decisions. The title flags are triage clues only.

| Visible scope-term set | Links |
| --- | ---: |
| scrutiny | 41 |
| audit | 20 |
| climate | 12 |
| bus | 5 |
| transformation | 5 |
| procurement | 3 |
| investment | 2 |
| governance | 2 |
| bus + procurement | 1 |
| budget | 1 |
| transport | 1 |

The 442 unmatched links have no visible configured scope term in this screen. Keep them open for recovery, since a title non-hit does not establish irrelevance. The CSV retains their date, body, document label, public link and kind so a later pass can trace them without copying document text.
