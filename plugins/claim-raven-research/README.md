# Claim Raven Research

Free, no-account VA law and benefits reference plugin for Claude Code and Codex powered by [Claim Raven](https://claimraven.com). Connects to `https://mcp.claimraven.com/research`.

## Included skills

- `look-up-va-rule`: retrieve verified text from 38 CFR, 38 U.S.C., M21-1 and M21-5 with official links and confirmation dates.
- `find-va-law`: search statutes, regulations, M21 manuals, precedential court decisions and VA General Counsel opinions for a VA benefits question.
- `check-presumptive`: check PACT Act, Agent Orange, Gulf War, radiation and Camp Lejeune presumptive rules by condition or service location.
- `find-va-form`: identify the right VA form for a filing, review, statement or release, with links to VA.gov and Claim Raven's free form filler.
- `find-accredited-help`: look up free veterans service officers and VA-accredited attorneys and claims agents by state, city or ZIP code.
- `calculate-va-rating`: calculate 38 CFR 4.25 combined ratings, 38 CFR 4.26 bilateral factor, monthly VA compensation by dependent status, and multi-year back-pay estimates.

## Setup

Install in Claude Code:

```
/plugin install claim-raven-research --marketplace claimraven/claim-raven-plugins
```

Start asking VA law or reference questions right away. No sign-in is required; daily rate limits apply. Answers are general information, not legal or medical advice.

## Privacy

- No account, and no access to anyone's Claim Raven records or claims.
- The tools take what you send them, such as a question, a condition, a ZIP code, service dates or ratings. That input is used only to answer and is never written to logs.
- Daily limits count calls by network address. The stored counter holds a keyed hash, not the address.

## Result notices

Results are general research from public VA law, not a reading of anyone's file and not legal advice. They carry no advertisements, affiliate links or Claim Raven plan promotion.

- Documentation: [claimraven.com/docs/mcp](https://claimraven.com/docs/mcp)
- Privacy policy: [claimraven.com/privacy-policy](https://claimraven.com/privacy-policy)
- Terms of service: [claimraven.com/terms-of-service](https://claimraven.com/terms-of-service)
- Support: help@claimraven.com
