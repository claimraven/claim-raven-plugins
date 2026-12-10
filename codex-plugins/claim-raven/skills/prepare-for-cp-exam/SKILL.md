---
name: prepare-for-cp-exam
description: Use when a veteran has a VA compensation and pension (C&P) exam coming up for a condition and wants to know what the examiner will ask and measure and what to tell them. Needs the Claim Raven connection.
---

# Prepare for a C&P exam

1. Ask which condition the exam is for, if the veteran has not said.
2. Call `prepare_cp_exam_packet` with `condition` to pull the VA exam scope, rating criteria, current standing, upcoming exam deadlines, and matching notes and record excerpts in one step.
3. If `prepare_cp_exam_packet` is unavailable or you need the full text of a specific rule or record page, use `research_condition` (with `exam` or `rating`), `lookup_va_rules`, or `read_record_pages`.
4. Ask the veteran about symptoms on a bad day, how often they happen, and how they affect work and daily life. Do not invent or suggest symptoms they have not described.
5. Help them make a short list of points to tell the examiner, in their own words.

Cite every source with its date. Say plainly what you could not check. This is general information, not medical or legal advice.
