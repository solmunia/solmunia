# VALDEX Gacha

[Open the live site](https://cnvalgacha.com/) · Chinese interface · Browser storage

## Keeping a collection intact

A player can spend hours filling an album. Changing domains leaves the old browser storage behind. The transfer dialog lets the player export a code, then import it on the new domain. It explains which progress will be replaced.

![Empty transfer dialog from an isolated local build with no player data](val.png)

*Local build. The empty field accepts a save code. The two actions copy the current save or import another.*

The save update checks the current state inside an exclusive lock before writing. It records enough information to roll back an interrupted update. In a controlled two-tab test, two competing exchanges produced one purchase. A separate full-storage test preserved both the balance and the item count. Those checks used synthetic saves in Chromium and WebKit.

## Why mobile matters

Mobile accounted for 72.70% of active users in the GA4 snapshot. A local regression covered 29 interface states at each of two sizes, 390 × 844 and 1440 × 900. The report recorded no failed checks or uncaught page exceptions.

| 100-card reveal at 390 × 844 | First flip | Ready to continue |
| --- | ---: | ---: |
| First run | 837 ms | 3,975 ms |
| Repeat | 779 ms | 3,938 ms |
| Thumbnail requests delayed by 240 ms | 792 ms | 5,853 ms |

The delayed run started flipping quickly but took nearly two seconds longer to finish than the first run. Tracking both milestones makes that wait visible. Each row is one local Chromium sample with local asset responses and DOM timing. Real mobile network performance remains unmeasured.

## Reading the audience data

![Daily active users for the five days with reported activity](valdex.png)

GA4 reported **7,592 total users**, **7,576 active users** and **9,602 sessions** for Nov 29–Dec 6, 2026 across the property. The snapshot ends around 1:45 pm New York time on Dec 6. The first three days showed zero, with tracking coverage uncertain. The daily session series adds to 9,511, a discrepancy of 91 from the summary. The cause remains unresolved.

These are analytics identities across tracked hosts. Registered accounts, lifetime audience and individual people cannot be inferred from these numbers.


[Back to selected work](README.md)
