# Attachment link gap reconciliation

[19 December follow-up](passage-review.md). Use the page index and its coverage limits to distinguish submissions from decisions.

Prepared 18 December 2026 from the 3 October 2026 WECA item-disposition extract. This file covers its 552 meeting-page links labelled `linked_but_no_matching_retained_source_or_failure_record`, across 107 meetings, keyed by event, body and meeting ID. It does not include item-level link rows.

## Archive reconciliation

Compared exact request URLs and decoded `/documents/` host and path identities against the current TCR source and failure registers read for this pass. Display query parameters are ignored only for `/documents/` paths. Dynamic endpoint query IDs stay part of identity. The source register held 17,237 records (SHA-256 `fbce70c40de30bd786b7051fdcdc5100b28bb447244af3da2ba548beb79a7e16`). The failure register held 1,970 records (SHA-256 `a8f2d4e2aa7cf0a7d7c6fd1379e8546be0f208d88736921f88e9d2e93fb00e08`).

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

The source screen flags 93 links using visible title/context scope terms. All 93 flagged links now match source records by exact URL. The [matched screen](matched-screen.md) now records page locations for all 110 matches. The title flags are triage clues only.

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

## Direct recovery on 18 December

All 552 flagged links now lead to checked PDFs. The archive and live checks answer different questions. The earlier 442 still lack entries in the frozen register. A title miss hid 140 links with a relevant text match.

| Source of PDF | Rows | SDS | Joint Spatial Plan | Transport Vision | Mass transit | Local Transport Delivery Plan | Any family |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Archive matches](matched-screen.csv) | 110 | 17 | 0 | 5 | 14 | 1 | 26 |
| [Direct recovery](direct-screen.csv) | 442 | 37 | 13 | 22 | 117 | 11 | 140 |
| Total link rows | 552 | 54 | 13 | 27 | 131 | 12 | 166 |

Join both screens to [the original register](attachment-gaps.csv) by gap_id. For direct requests encode spaces in the original path and retain the query. 441 URLs returned PDFs directly. The [meeting 480 menu](https://westofengland-ca.moderngov.co.uk/mgChooseDocPack.aspx?ID=480) returned HTTP 403 to the first request. A browser showed four choices. Use the [main pack](https://westofengland-ca.moderngov.co.uk/documents/g480/Public%20reports%20pack%2011th-Oct-2021%2013.00%20West%20of%20England%20Combined%20Authority%20Overview%20Scrutiny%20Com.pdf?T=10) for the menu row. The other three choices already occupy rows 3 to 5 for this meeting. HTTP status in the direct screen describes the resulting PDF. Page 13 repeats the September discussion also found in s2980.

Hash the PDF bytes with SHA-256. Apply pdftotext in layout mode, split at page breaks and collapse whitespace. Search whole words without regard to case. Include the short and full forms of SDS and JSP. The direct screen also accepts the plural “spatial development strategies”. Blank page fields indicate no text match. Images and differently worded discussions still need review.

The 552 PDF results contain 551 distinct hashes. Scrutiny meetings 625 link 7 and 687 link 9 share identical bytes. Packs also repeat individual papers with different hashes. Two of the 441 distinct hashes from direct recovery already appear elsewhere in the wider TCR register under different references. Reconcile by hash before extending the [five-publisher screen](README.md#looking-beyond-titles). Avoid adding paper counts across screens.

Use the [decision reviews](README.md) for findings. The 166 rows locate passages, including public statements, replies and duplicated papers. They establish neither 166 decisions nor a complete record of debate. No original PDFs have been added to this repository.
