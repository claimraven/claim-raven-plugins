---
name: audit-claim-gaps
description: Use when a veteran wants a whole-claim checkup of what is urgent, which tracked conditions have no linked evidence records, which decision letters need review, and what deadlines are coming up next. Needs the Claim Raven connection.
---

# Audit claim gaps and upcoming deadlines

1. Call `audit_claim_gaps` (passing `horizon_days` if the veteran asks for a specific lookahead window).
2. Summarize urgent items first (proposed VA reductions or changes, open VA document requests, expiring Intent to File dates, and open 1-year review windows), then tracked conditions with zero linked evidence records and unread uploaded files.
3. When synced VA account data is included, note the `from_va_gov_as_of` date. State plainly which sections were omitted if any data classes were not turned on.
4. If the veteran wants to dig into one specific condition surfaced by the audit, call `prepare_condition_brief` with that `condition`.

Check every deadline and decision date directly against official VA letters. This is general information, not legal or medical advice.
