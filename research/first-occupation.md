# Would a late shift work from first occupation?

19 December 2026. A Portishead resident working in Bristol had a scheduled return on the sample Monday, even without a new railway. A six-minute overrun would lose the last X4 under the assumptions below. Neither a nearby stop nor a future rail opening settles the [affordable access test](assessment.md#when-to-return-no-preference).

## One shift across two councils

Take Monday 23 November 2026, a hypothetical 16:00 to 23:50 shift. Allow ten minutes each way between Bristol Bus Station and the workplace, including boarding access. This is a sensitivity assumption, independent of WECA's stop ambition. The home end starts and finishes at Combe Road in North Somerset. No household, employer or home address has been verified.

| Leg | First Bus scheduled times | Consequence |
| --- | --- | --- |
| Outward | Portishead Combe Road B 14:37 to Bristol Bus Station 15:34 | Reach work at 15:44 with 16 minutes spare. The 14:57 arrives at 15:54, four minutes too late after the walk. |
| Return | Bristol Bus Station stand 12 at 00:05 on Tuesday to Combe Road A at 00:42 | The previous departure at 23:35 precedes release. Reaching the stand at midnight leaves five minutes. The return takes 52 minutes from release before the final walk or wheel home. |

Read the [dated X4 timetable](https://www.firstbus.co.uk/api/timetables/pdf?date=2026-11-23&day=mt&opco=3&print=pdf&service=X4), Monday to Tuesday, valid 23 November to 15 December 2026. Use PDF p. 3, middle block, columns 6 and 7, then p. 2, last two Bristol departures. The first Bristol-bound journey from B leaves at 05:41 and reaches the station at 06:24 (p. 2). Check the direction before using the later Combe Road times on p. 4. Those columns show no Bristol Bus Station arrival. The [operator's rolling PDF](https://www.firstbus.co.uk/api/timetables/pdf?day=mt&opco=3&print=pdf&service=X4) gave identical layout text on retrieval. Both links depend on the operator retaining this edition.

With a 23:56 release or a 16-minute step-free route after a 23:50 release, the worker arrives at 00:06. Cancellation of the last bus also removes this return. These results concern one route. The strongest counterexample is the [X14 night bus](https://www.firstbus.co.uk/bristol-bath-and-west/plan-journey/night-bus-network), normally Friday and Saturday nights with separate festive dates. Its [Saturday timetable](https://www.firstbus.co.uk/bristol-bath-and-west/plan-journey/timetables?day=sa&service=X14), 28 November to 19 December, shows stand 11 at 01:15 and 02:15 to The Precinct D at 01:50 and 02:50. Neither covers this Monday night. Recheck the route home from the different stop before counting a weekend fallback.

The [Pill check](pill.md) follows the same buses from a different stop and compares five development schedules with the funded railway. Include the committed project in the reference so no alternative claims the full benefit twice.

## Same shift from Bath and Yate

Keep the same hypothetical Bristol workplace on Monday 23 November. Assume ten minutes each way for Bristol Bus Station and, separately, ten minutes for The Centre stops C1 and C11. The stops differ. No measured workplace path supports equal times. The test below gives the time available for each connection so a route survey or different workplace location would change the result directly. Tuesday times after midnight belong to the Monday night journey.

| Origin and outward service | Return after 23:50 | What changes the result? |
| --- | --- | --- |
| Bath and North East Somerset. [X39, pp. 2 and 4](https://www.firstbus.co.uk/api/timetables/pdf?date=2026-11-23&day=mt&opco=3&print=pdf&service=X39). Bath Bus Station 12/13 at 14:35 to Bristol Bus Station 15:43. Reach work at 15:53. | The final X39 leaves at 20:57. [Route 39, p. 2](https://www.firstbus.co.uk/api/timetables/pdf?date=2026-11-23&day=mt&opco=3&print=pdf&service=39) leaves stands 15/16 at 00:20 and reaches Bath Bus Station at 01:11. Allow 81 minutes from release before the home leg. | With 20 minutes spare at the stand, a six-minute overrun still works. Lose the 00:20 and the 01:20 arrives at 02:06, 55 minutes later. Recheck onward transport and care cover. |
| South Gloucestershire. [Y1, p. 2](https://www.firstbus.co.uk/api/timetables/pdf?date=2026-11-23&day=mt&opco=3&print=pdf&service=Y1). Yate Shopping Centre C at 14:53 to The Centre C1 at 15:39. Reach work at 15:49. [Y2, p. 2](https://www.firstbus.co.uk/api/timetables/pdf?date=2026-11-23&day=mt&opco=3&print=pdf&service=Y2) also runs from C at 15:07 to C1 at 15:44. | The last Y1 leaves The Centre C11 at 23:50, reaching Yate Shopping Centre A at 00:22. The final Y2 leaves C11 at 23:00 (p. 1). Neither allows any positive access time after release. | With ten minutes to C11, release by 23:40 would reach the Y1 at departure with no margin. Test later boarding points along the route before declaring the journey impossible. The Y1 reaches Winterbourne at 00:05. |

Two further Yate checks challenge the apparent gap. The final [Y6, p. 1](https://www.firstbus.co.uk/api/timetables/pdf?date=2026-11-23&day=mt&opco=3&print=pdf&service=Y6) already reaches Yate Shopping Centre D at 22:20. [GWR B8, 23 November to 12 December 2026, PDF p. 4](https://www.gwr.com/-/media/gwr-sc-website/files/timetables/may-26-december-26/B8-train-times-23-November-to-12-December-2026.pdf#page=4) shows the last weekday direct stopping train to Yate leaving Bristol Temple Meads at 22:46 and arriving at 23:07. Read the Yate row across the final block. Later departures serve other destinations. Neither station is the bus stop tested above. Connecting trains, other operators, staff transport and accessible home links remain unchecked. No fare saving follows from a missing return.

All six dated First Bus PDFs cover Mondays and Tuesdays from 23 November to 15 December 2026. The following SHA-256 values identify downloads checked on 19 December. First generates PDFs on request. Compare validity, stops and columns if a fresh file differs.

| File | SHA-256 |
| --- | --- |
| X4, dated link | `aa4fc87cea4074d5b3df3cd961c0a6d9333f672040abbf8dc345ea2182fc1aca` |
| X39 | `6033ca3cdb757420ddaae12f1164fb230e9a759e567fe523c702b5b8def6ddb0` |
| 39 | `8a9a0f623f9d1577614557da2953173cfa79f543d88d4ce038480c24acfc6d18` |
| Y1 | `8f99a137d9671429c2f75dc0d2a9166bd9deb30cf3523eb208d07779535acc71` |
| Y2 | `eaf9e9c7e2eedcd9840a57ebfb8c86e076eb1ad7a57514b155650a796c86711a` |
| Y6 | `d3248cf3318e6f738db27d8f57d020d768ba980ec88e13d56007ad147ce5c383` |
| B8 | `909b2ee060d68372b34ad047b46c1cb51b8b065c61463bf10421557539f3bcab` |

## Which local benchmarks apply?

| Evidence and status | Use in a comparison |
| --- | --- |
| [WECA Transport Vision, February 2026, pp. 12 and 23](https://www.westofengland-ca.gov.uk/wp-content/uploads/2023/07/WE4924-Transport-Vision-for-web_v4.pdf#page=23). Regional ambition. | Report the share within ten minutes' walk of a public transport stop separately from the ambition for 80% within 30 minutes of a major employment centre by public transport, against a reported 50%. Both sampled bus legs alone exceed 30 minutes. The centre list, journey definition and faster alternatives need checking before classifying a household. |
| [North Somerset Highways Development Design Guide, October 2020, §§5.12.3.2 to 3 and 5.12.3.9](https://www.n-somerset.gov.uk/sites/default/files/2022-02/E12%20-%20highways%20development%20design%20guide.pdf#page=33). Council design guidance. | Test actual paths from all dwellings against 400 m maximum, 200 to 300 m desirable in urban areas, shorter on steep gradients. Record any specific justification and council acceptance for up to 600 m. Check safe crossings, lighting, gradients and access in both directions after dark. |
| [WECA A4 Bath to Bristol outline business case, §2.9.5, p. 111](https://www.westofengland-ca.gov.uk/wp-content/uploads/2024/03/Bath-to-Bristol-Strategic-Corridor-OBC-final.pdf#page=111). Corridor design criterion. | The X39 or equivalent 400 m figure measures spacing between stops, subject to population support. Keep this separate from dwelling access. Neither measure confirms operation or space on board. |

## What does the household pay?

[First's adult prices from 4 January 2026](https://www.firstbus.co.uk/bristol-bath-and-west/tickets/upcoming-fare-changes), FirstSingle, FirstDay and FirstWeek tables, give West of England singles of £2.60 up to six miles and £3 beyond, a £7 day and a £30 week. At the upper single fare, two rides cost £6 and ten separate singles cost £30. The [stop and ticket check](travel-cost.md) finds a lower contactless ceiling of £28 or £29 for five overnight shifts depending on the daily cutoff. This is a budget sensitivity in 2026 prices. Verify the charged fare stages, shift calendar, caps and pass validity before quoting expenditure. The [University of Bristol student table](https://www.firstbus.co.uk/bristol-bath-and-west/your-services/bristol-universities/university-bristol) lists £3 over six miles and £27 for a West of England week via the app. An eligible student buying the week saves £3 against ten £3 singles. Check [proof of eligibility](https://www.firstbus.co.uk/bristol-bath-and-west/tickets/ticket-types/young-person-16-21-students), phone access and ability to pay upfront.

[North Somerset's October 2023 housing needs assessment, figure 24 and §§3.37 to 3.41](https://n-somerset.gov.uk/sites/default/files/2026-05/CD6.15%20North%20Somerset%20LHNA%202023.pdf#page=33) illustrates 35% of gross income for rent, then explains why household circumstances matter. Its one-bedroom lower-quartile private rent example implies £18,000 annual gross income using 2021/22 rent evidence. Do not apply 35% to combined costs or mix these prices with 2026 fares.

For each household compare weekly take-home resources including benefits less housing, necessary travel and unavoidable care costs in one price year. Count housing support once. Show the balance against evidenced essential spending excluding costs already deducted. Compare the same household in the reference and each future, including displaced renters. An extra £6 return each week reduces the balance by £6 unless a pass covers the journey or another cost falls. A missed bus leaves the replacement cost unknown until a feasible accessible alternative has a price. A carless worker needs a real way home. A carer also needs cover until arrival. No local minimum residual budget or acceptable loss follows from these sources.

## Evidence needed before preference

The transport lead should repeat both directions for work, health, education and care in Bath and North East Somerset, Bristol, North Somerset and South Gloucestershire. Check rural feeders and weekends separately. Match actual rosters and opening hours to accessible paths, boarding capacity, observed cancellations and available appointments. Count residents with a usable affordable return and destination capacity once among all needing each service. Report unknowns separately and show the range with all unknowns excluded from, then included in, the numerator.

At first occupation and each service change, compare the funded offer with the proposed link removed. A delayed railway leaves the historical bus example conditional on continued operation. A delayed feeder leaves the home leg unproved. Require the operator, start date, recurrent funding through replacement and capacity at rising occupancy for any interim service. The housing and equalities leads should check budgets and group losses against the reference. A second reader should test competing routes and fares before relying on a failure. Regional coverage, affordability and future service continuity are unknown. No future earns a pass or a score here.
