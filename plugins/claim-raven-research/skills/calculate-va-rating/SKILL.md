---
name: calculate-va-rating
description: Use when someone wants to calculate a VA combined disability rating under 38 CFR 4.25, check the bilateral factor under 38 CFR 4.26, look up monthly VA compensation by dependent status, or estimate retroactive back-pay between an effective date and an award date. Uses Claim Raven's free research connection, no account needed.
---

# Calculate VA combined rating, monthly pay and back-pay

1. Gather the list of VA disability ratings (each 0 to 100 in steps of 10). If any ratings involve paired extremities (left and right arms or left and right legs), note the body side and limb so the bilateral factor can be checked accurately.
2. Ask about dependent status (spouse, children under 18, school-age children 18 to 23, dependent parents, spouse Aid and Attendance) if they want monthly pay or back-pay, and ask for the effective date and any prior rating if they want a retroactive pay estimate.
3. Call `calculate_va_rating_and_backpay` with `ratings`, plus `dependents`, `rate_year` and `backpay` when given. Never do VA combined math or bilateral rounding by hand.
4. Show the exact step-by-step combination returned by the tool (bilateral factor breakdown when applied, unrounded combined value, and final rounded VA percentage), the monthly compensation amount with its rate year, and any year-by-year back-pay breakdown with the caveats returned by the tool.
5. Remind the user that these numbers are arithmetic estimates based on published VA rate tables and the inputs they gave, not a prediction of VA approval or legal advice.

A free Claim Raven account adds your own claim, your VA.gov copy and condition research: https://claimraven.com/mcp
