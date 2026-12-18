# How far back do the decisions go?

Checked 18 December 2026. Start with the [SDS decisions](spatial.md), [Transport Vision decisions](transport.md) and [four councils’ positions](councils.md). Compare their assumptions in the [regional review](../assumptions.md). Decisions, recommendations and proposed dates carry different weight. This is a targeted history. No complete register of every relevant discussion exists here.

## Meeting coverage

| Period | What we recovered | Limit and next test |
| --- | --- | --- |
| 2017–20 | [64 earlier committee and date pairs](earlier.csv). Indexed meeting histories supplied 58. Six additional scrutiny records came from papers, agendas or minutes. Five entries show cancellations. | Partial lower bound. Follow each body’s earlier and later pages to the first meeting and check for more than one meeting on a date. Verify full meeting IDs and recover advisory board and officer records separately. |
| January 2021 through 3 October 2026 | [159 listings in the frozen archive](archive.md), including 14 future dates. Of the 145 by the cutoff, 11 show cancellations and 134 have detail pages. The [CSV](archive.csv) includes 1,327 item rows. | The archive covers six specific bodies. Some pages refer to adjournments or postponements. The [original register](../../TOOLING.md) flagged 552 unmatched links. The [new check](attachment-gaps.md) found 110 in the later register, leaving 442 across 106 meetings. Check the actual minutes and supporting papers before ruling out an issue. |
| 4 October to 18 December 2026 | Six of those 14 future dates fell within this review. See the checks below. The other eight fall in 2027. | Refresh the full calendar and compare new, changed and cancelled dates. The six checks do not exclude extra meetings. |
| Other routes | [Delegated and mayoral decisions](spatial.md), [transport decisions](transport.md), council minutes and forward plans. | No complete denominator for officer decisions, informal bodies, predecessor boards, the four council systems or recordings. Check constitution changes, delegations and officer registers for the whole period. |

Committee numbers identify the Combined Authority (141), Joint Committee (142), joint meetings (192), Overview and Scrutiny (143), Audit (144) and Employment and Appointments (200). The [committee history](https://westofengland-ca.moderngov.co.uk/ieListMeetings.aspx?CId=141&Year=0) points to joint meetings for January 2020 through October 2021. Later records also use 192. Identify the voting body from each resolution. A common meeting date gives no basis for merging votes. No separate standing WECA Transport Committee series was established in this search. Check the relevant constitution before inferring one.

Earlier records use the linked ModernGov history pages and council papers. Group visible entries by committee and calendar date and retain a source per pair. Read “minutes listed” as an index observation only. The search covered historic names, the Joint Spatial Plan, strategic planning, Joint Transport Study, local transport plans, growth, investment, mass transit, service delivery and officer decisions. Direct committee directory access returned HTTP 403. Indexed records differ in age and completeness.

## Which missing links matter first?

Start with 10 minute links, 23 agendas or packs and 10 supplements or replacements. Check the other 399 attachments against the agenda item and later decision. A missing URL sometimes has a related record elsewhere.

For example, [Scrutiny on 11 October 2021, item 5](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=143&MId=480&Ver=4) links to minutes for 23 June and 20 September (s2979 and s2980). A [separate June draft](https://westofengland-ca.moderngov.co.uk/documents/s2811/Draft%20Minutes%20-%20os%2023%20June%202021.pdf) confirms the body and date on p. 1 (hash prefix `5bc3533a1a9`). Compare any corrections against the approved minutes before treating the draft as final. The other eight minute links belong to Employment and Appointments. Check for changes to delegated roles. [February 2024 scrutiny](archive.md) illustrates how an annual report resolves meeting type despite an empty item list.

## Six follow-up checks

| 2026 date and official record | Evidence seen and remaining action |
| --- | --- |
| [9 October, Employment and Appointments](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=200&MId=767&Ver=4) | [Calendar listing](https://westofengland-ca.moderngov.co.uk/mgCalendarAgendaView.aspx?C=-1&CID=0&D=2&DD=2026&M=9&MR=0&OT=). Verify occurrence and any change in delegated roles. |
| [19 October, Scrutiny](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=143&MId=763&Ver=4) | Agenda items 3, 10 and 11 cover mayoral questions, work plan and upcoming joint meeting. Recover questions, replies and minutes. |
| [23 October, joint meeting](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?MId=759) | Item 12 covers the forward plan. Item 14 notes the transport update. The [officer decision](transport.md) followed in November. Inspect item 12 annexes for deferred milestones. |
| [2 November, Audit](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=144&MId=756&Ver=4) | Agenda and draft minutes available. Items 6 to 8 include report-back, information governance and accounts. Match financial assertions to the final accounts and minutes. |
| [7 December, Audit](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=144&MId=757&Ver=4) | The indexed page predated the agenda. Obtain the later agenda and minutes before excluding relevant financial evidence. |
| [11 December, Employment and Appointments](https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=200&MId=768&Ver=4) | The indexed page predated the agenda. Check appointments or delegations relevant to delivery. |

Search identified recordings for [27 March](https://www.youtube.com/watch?v=fZE288_vBT0) and [23 October](https://www.youtube.com/watch?v=J_A6uLHo1Zc). The review could not retrieve their content. No inference about oral dissent relies on a recording. Reconcile any later transcript against the item and timestamp, retaining the signed minute as the decision record.

## Looking beyond titles

The [paper screen](paper-screen.csv) covers leads and extraction gaps. It contains no raw documents. The TCR source register and originals require separate access. The [archive revision and register hash](../inventory/workload.md) identify the snapshot.

| Publisher | Distinct files | Text available | Spatial leads | Transport Vision leads | Related terms |
| --- | ---: | ---: | ---: | ---: | ---: |
| WECA | 1,861 | 1,858 | 209 | 57 | 305 |
| B&NES | 909 | 892 | 34 | 10 | 75 |
| Bristol | 2,831 | 2,821 | 42 | 27 | 191 |
| North Somerset | 3,134 | 3,128 | 47 | 5 | 219 |
| South Gloucestershire | 7,628 | 7,603 | 255 | 10 | 416 |
| Distinct across all five | 16,355 | 16,295 | 585 | 109 | 1,203 |

1. Select the five exact organisation names in the workload note. Group by SHA-256 and verify the local bytes. A shared hash appears once in the total and once per relevant publisher above.
2. Use the TCR source_text_index.py extract_pdf and extract_html_bytes routines. Decode gzip where present. Extract PDF pages with pdftotext in layout mode. For HTML, inspect structural text blocks. Collapse whitespace within each page or block. Search case-insensitively using whole words.
3. Spatial terms were SDS, spatial development strategy or strategies, joint spatial plan and JSP. Vision used the phrase transport vision. The related set covered JLTP, JLTP4, JLTP5, joint local transport plan, mass transit, strategic transport corridor, future transport zone, regional transport plan, local growth plan, strategic planning board and strategic development location or locations.
4. Keep the first locator per family, one source ID, the observation count and hash. Join the hash to the local register to find all URLs. Related records often cover other business. Acronyms, repeated committee packs and unrelated visions produce false positives. Screened text misses diagrams and some scanned pages.

Of 16,295 readable files, 1,529 matched at least one family, including 644 matching spatial or Vision terms. The other 14,766 produced no hit. A further 53 returned no text and seven had unsupported formats. The CSV holds 1,529 leads and those 60 exceptions. No count here represents decisions or fully reviewed papers. The evidence lead should inspect the exceptions, review the 110 matches and resolve the 442 outstanding links and check missed topics against manually read agendas before making any completeness claim.
