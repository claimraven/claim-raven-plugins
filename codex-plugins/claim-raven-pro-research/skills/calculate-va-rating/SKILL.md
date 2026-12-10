---
name: calculate-va-rating
description: Use when an accredited representative or attorney wants exact 38 CFR 4.25 combined rating math, 38 CFR 4.26 bilateral factor calculations, monthly compensation by dependent status, or multi-year historical back-pay and staged-rating estimates. Uses Claim Raven Pro research, no client records.
---

# Calculate VA combined rating, monthly pay and back-pay

1. Gather the ratings (0 to 100 in steps of 10), paired extremity side and limb details for the bilateral factor, dependent counts, and any effective date, staged rating dates, or prior rating for retroactive pay estimation. Do not paste client identifying information.
2. Call `calculate_va_rating_and_backpay` with `ratings`, plus `dependents`, `rate_year` and `backpay` when applicable. Do not compute VA combined percentages or historical COLA periods by hand.
3. Present the step-by-step combination, bilateral factor comparison (38 CFR 4.26(d) exclusion check when applied), rounded VA percentage, monthly compensation for the selected rate year, and the year-by-year back-pay breakdown with direct-pay fee cap reference and caveats from the tool.

Estimates use published VA pay tables and standard 38 U.S.C. 5111 payment-start rules and must be verified against official VA award and offset records.
