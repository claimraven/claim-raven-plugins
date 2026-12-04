# Claim Raven

Connect your own [Claim Raven](https://claimraven.com) workspace to Claude Code or Codex (read-only by default, with optional opt-in workspace saving). Ask about your tracked conditions, your VA.gov copy (ratings, claims, letters and payments), your deadlines and saved Claim Raven reports, look up exact 38 CFR, 38 U.S.C. and M21 text, calculate VA ratings and back-pay, research conditions, and search 1.38 million Board of Veterans' Appeals decision passages.

## Included skills

- `check-decision-letter`: break down a VA decision letter, missing evidence, rules applied, and review options with dates.
- `prepare-for-cp-exam`: review exam criteria and build talking points in your own words.
- `prepare-personal-statement`: plan and check a first-person lay statement against selected evidence pages.
- `secondary-condition-claim`: check 38 CFR 3.310 rules, existing evidence, and questions for your doctor.
- `whats-due-next`: list upcoming deadlines, tasks, reminders, and open VA claims in soonest-first order.
- `research-condition`: look up service-connection pathways, rating criteria, and Board decision patterns.
- `audit-claim-gaps`: surface urgent deadlines, open review windows, tracked conditions with zero linked evidence records, and unread files in one step.
- `calculate-va-rating`: calculate 38 CFR 4.25 combined ratings, bilateral factor, monthly VA compensation, and retroactive back-pay estimates.

## Setup

Install in Claude Code:

```
/plugin install claim-raven --marketplace claimraven/claim-raven-plugins
```

Then sign in once through Claim Raven Connect (`https://mcp.claimraven.com/mcp`) and choose which permissions to turn on. Connections are read-only by default; if you also turn on **Save notes, drafts and reminders**, the AI can add new notes, personal statement drafts, or deadline reminders when you ask, and it can never edit, delete, or submit anything to VA. You can turn off any permission or disconnect at any time in Claim Raven Settings, Connected AI.

Claim Raven is independent from VA. Answers are general information, not legal or medical advice.

- Documentation: [claimraven.com/docs/mcp](https://claimraven.com/docs/mcp)
- Privacy policy: [claimraven.com/privacy-policy](https://claimraven.com/privacy-policy)
- Terms of service: [claimraven.com/terms-of-service](https://claimraven.com/terms-of-service)
- Support: help@claimraven.com
