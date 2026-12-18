# Matched attachment screen

Screened the 110 archive-matched link rows in the [gap register](attachment-gaps.csv) against the read-only TCR source register and local registered PDF bytes. The extraction used `pdftotext -layout`, page text was whitespace-collapsed before case-insensitive whole-word and phrase matching. This is a term screen, not a document review.

## Coverage

- Rows screened: 110, unique source IDs: 110, exact-byte SHA-256 groups: 110.
- Extraction status: screened 110.
- Duplicate byte groups: 0, repeated source IDs: 0.
- Register SHA-256 checks: match 110, mismatch 0.

## Term counts

| Family | Source rows with hits | Occurrences |
| --- | ---: | ---: |
| SDS or Spatial Development Strategy | 17 | 46 |
| JSP or Joint Spatial Plan | 0 | 0 |
| Transport Vision | 5 | 15 |
| Mass Transit | 14 | 28 |
| Local Transport Delivery Plan | 1 | 2 |

Counts combine the explicit acronym and expanded phrase patterns within each family. Page numbers in the CSV list every page with at least one hit. Empty locator fields mean no hit.

## Highest-count leads

Source IDs and page locators only. The [matched screen](matched-screen.csv) contains the complete row-level screen.

| Source ID | Gap row | Count by family | PDF page locators |
| --- | --- | --- | --- |
| `weca-ref-s11274` | `weca:143:716:2026-03-23:page-link:9` | SDS or Spatial Development Strategy 3, Transport Vision 7, Mass Transit 5 | SDS or Spatial Development Strategy: p.11, Transport Vision: p.7, p.8, p.10, p.13, p.14, Mass Transit: p.5, p.13 |
| `weca-ref-b2463` | `weca:192:724:2025-07-18:page-link:5` | SDS or Spatial Development Strategy 8, Transport Vision 1 | SDS or Spatial Development Strategy: p.3, p.4, Transport Vision: p.3 |
| `weca-ref-b2557` | `weca:192:727:2026-03-27:page-link:3` | SDS or Spatial Development Strategy 4, Transport Vision 2, Mass Transit 3 | SDS or Spatial Development Strategy: p.5, Transport Vision: p.3, Mass Transit: p.5 |
| `weca-ref-s11175` | `weca:144:722:2026-03-02:page-link:9` | Transport Vision 4, Mass Transit 2 | Transport Vision: p.3, Mass Transit: p.3 |
| `weca-ref-b1335` | `weca:192:449:2021-01-29:page-link:3` | SDS or Spatial Development Strategy 2, Mass Transit 3 | SDS or Spatial Development Strategy: p.24, Mass Transit: p.8, p.18, p.24 |
| `weca-ref-s6818` | `weca:141:537:2023-03-17:page-link:17` | SDS or Spatial Development Strategy 5 | SDS or Spatial Development Strategy: p.21, p.23 |
| `weca-ref-b1452` | `weca:142:486:2021-12-17:page-link:3` | SDS or Spatial Development Strategy 4 | SDS or Spatial Development Strategy: p.3 |
| `weca-ref-s6590` | `weca:143:544:2023-01-23:page-link:9` | Mass Transit 4 | Mass Transit: p.2, p.6, p.7 |
| `weca-ref-b1862` | `weca:141:537:2023-03-17:page-link:4` | SDS or Spatial Development Strategy 2, Mass Transit 2 | SDS or Spatial Development Strategy: p.6, p.9, Mass Transit: p.9 |
| `weca-ref-s11860` | `weca:144:750:2026-07-06:page-link:9` | Transport Vision 1, Mass Transit 1, Local Transport Delivery Plan 2 | Transport Vision: p.6, Mass Transit: p.5, Local Transport Delivery Plan: p.5, p.6 |
| `weca-ref-s2655` | `weca:192:475:2021-06-25:page-link:20` | SDS or Spatial Development Strategy 2, Mass Transit 1 | SDS or Spatial Development Strategy: p.22, p.25, Mass Transit: p.19 |
| `weca-ref-b1411` | `weca:143:484:2021-09-20:page-link:3` | SDS or Spatial Development Strategy 3 | SDS or Spatial Development Strategy: p.10, p.13, p.21 |
| `weca-ref-b2491` | `weca:192:726:2025-10-17:page-link:4` | SDS or Spatial Development Strategy 3 | SDS or Spatial Development Strategy: p.3, p.4 |
| `weca-ref-s2906` | `weca:192:483:2021-09-21:page-link:13` | SDS or Spatial Development Strategy 2 | SDS or Spatial Development Strategy: p.2, p.5 |
| `weca-ref-s3020` | `weca:143:480:2021-10-11:page-link:9` | Mass Transit 2 | Mass Transit: p.10 |
| `weca-ref-s2995` | `weca:192:476:2021-10-15:page-link:16` | SDS or Spatial Development Strategy 2 | SDS or Spatial Development Strategy: p.62 |
| `weca-ref-b1473` | `weca:141:490:2022-01-28:page-link:3` | SDS or Spatial Development Strategy 2 | SDS or Spatial Development Strategy: p.4, p.5 |
| `weca-ref-b1338` | `weca:192:449:2021-01-29:page-link:4` | SDS or Spatial Development Strategy 1 | SDS or Spatial Development Strategy: p.4 |
| `weca-ref-s2379` | `weca:192:449:2021-01-29:page-link:17` | SDS or Spatial Development Strategy 1 | SDS or Spatial Development Strategy: p.2 |
| `weca-ref-s5113` | `weca:143:542:2022-06-27:page-link:8` | Mass Transit 1 | Mass Transit: p.1 |
| `weca-ref-s5264` | `weca:143:543:2022-09-22:page-link:8` | Mass Transit 1 | Mass Transit: p.1 |
| `weca-ref-b1989` | `weca:141:613:2023-10-06:page-link:4` | Mass Transit 1 | Mass Transit: p.3 |
| `weca-ref-b2067` | `weca:141:614:2024-01-26:page-link:3` | Mass Transit 1 | Mass Transit: p.3 |
| `weca-ref-b2349` | `weca:141:674:2025-01-31:page-link:4` | SDS or Spatial Development Strategy 1 | SDS or Spatial Development Strategy: p.4 |
| `weca-ref-b2352` | `weca:142:669:2025-01-31:page-link:5` | SDS or Spatial Development Strategy 1 | SDS or Spatial Development Strategy: p.4 |

## Limits and gaps

The screen covers only the 110 rows linked to a registered source. The [direct screen](direct-screen.csv) covers the other 442 rows. Exact-byte duplicates are flagged in the CSV by hash group. A hit locates text for follow-up, not a decision or endorsement. A miss does not exclude scanned figures, image-only pages, alternate wording, or an attachment that was absent from the matched set.
