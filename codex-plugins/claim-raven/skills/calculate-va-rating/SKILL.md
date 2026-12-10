---
name: calculate-va-rating
description: Use when a veteran wants to calculate a VA combined disability rating under 38 CFR 4.25, check the bilateral factor under 38 CFR 4.26, look up monthly VA compensation by dependent status, or estimate retroactive back-pay for an earlier effective date or staged rating. Needs the Claim Raven connection.
---

# Calculate VA combined rating, monthly pay and back-pay

1. If the veteran wants to start from their saved ratings, read `get_va_summary` (or `list_conditions` if synced VA account data is not connected) and state the `from_va_gov_as_of` date when synced VA ratings are used.
2. Confirm the ratings to combine (0 to 100 in steps of 10), any paired left and right arm or leg ratings for the bilateral factor, dependent status, and any effective date or prior rating for a back-pay estimate.
3. Call `calculate_va_rating_and_backpay` with `ratings`, plus `dependents`, `rate_year` and `backpay` when given. Never calculate VA combined ratings or bilateral math by hand.
4. Report the step-by-step combined math, bilateral factor breakdown when applied, rounded VA rating, monthly compensation with its rate year, and any year-by-year back-pay breakdown and caveats returned by the tool.

These numbers are arithmetic estimates from published VA pay tables and the inputs provided, not a rating prediction or legal advice.
