# Retrieval review - source-26 (Nimbus contractual service credit requests)

Index: 9 section-aware passages from 3 documents, `text-embedding-3-small`, 512 dimensions, exact cosine ranking,
top 5 per query. Five real searches were run; full ranked evidence is in `evaluation/search-*.json`.
Scores are cosine similarities between the question and each passage, not answer confidence.

Passages referred to below (chunk IDs abbreviated):
- **CUR-ELIG** `source-26-current-policy:336-616` - current policy v2026.2 > Eligibility
- **CUR-SCHED** `source-26-current-policy:618-936` - current policy > Illustrative contract schedule
- **CUR-CALC** `source-26-current-policy:938-1251` - current policy > Calculation and treatment
- **CUR-APPL** `source-26-current-policy:0-334` - current policy > title, version, Applicability
- **PREV-TERMS** `source-26-previous-policy:390-938` - historical v2025.1 > Terms before 2026-09-01
- **PREV-SCOPE** `source-26-previous-policy:0-388` - historical v2025.1 > Historical scope
- **REC-CASE** `source-26-operational-record:0-749` - case record 1.0 (ACCT-604)

## q1 - Current request deadline (answerable)
Search `search-52781f74c593.json`. Top: CUR-ELIG 0.749, then CUR-CALC 0.578, CUR-APPL 0.526, REC-CASE 0.520,
PREV-SCOPE 0.497.
- Evidence: CUR-ELIG states "within 15 calendar days after the affected calendar month ends".
- Relevance/support: rank 1 is the right passage and fully supports the answer; clear gap to rank 2.
- Missing: nothing for the question. The historical 10-day rule (PREV-TERMS) was not in the top 5, so it could
  not mislead this answer.

## q2 - Credit at 99.5% under NIM-SLA-2026B (answerable)
Search `search-ce502f7a7e04.json`. Top: CUR-SCHED 0.867, CUR-APPL 0.655, PREV-SCOPE 0.633, CUR-ELIG 0.616,
PREV-TERMS 0.598.
- Evidence: CUR-SCHED "below 99.9% and at least 99.0% yields a 5% credit"; CUR-CALC (cap) was not in this top 5.
- Relevance/support: rank 1 supports the answer directly; highest score of all five queries.
- Missing: the 10% monthly cap and fee basis are in CUR-CALC, which this query did not return; historical passages
  (5% max under 2025A) appear at ranks 3 and 5 and must not be mixed in.

## q3 - Deadline and maximum credit before 2026-09-01 (answerable)
Search `search-05bf71071262.json`. Top: CUR-ELIG 0.628, CUR-CALC 0.579, PREV-TERMS 0.576, PREV-SCOPE 0.567,
REC-CASE 0.557.
- Evidence: PREV-TERMS states "required requests within ten calendar days after month end" and "Its maximum
  monthly credit was 5%".
- Relevance/support: the supporting passage is only rank 3. Ranks 1-2 are the CURRENT rules (15 days; cap 10%),
  which are similar in wording but wrong for this date range.
- Risk: an answer built from rank 1 would wrongly say "15 days" - outdated-vs-current confusion in reverse.
  The carried metadata (PREV-TERMS: version 2025.1, status historical, superseded_by current; CUR-ELIG: effective
  2026-09-01) is what lets the answer select the right passage. Small score gaps (0.628 vs 0.576) show similarity
  alone cannot settle version questions.

## q4 - Can ACCT-604's September credit be calculated now? (answerable)
Search `search-65cb2fabb59e.json`. Top: REC-CASE 0.607, CUR-CALC 0.570, CUR-ELIG 0.541, PREV-SCOPE 0.530,
CUR-APPL 0.512.
- Evidence: REC-CASE "The request does not include the signed SLA reference", "The case owner has not confirmed
  the applicable schedule", "Do not calculate entitlement from the screenshot alone"; CUR-ELIG "Customer Success
  verifies contractual scope before calculating a credit".
- Relevance/support: rank 1 is the case record and supports the answer "not yet"; ranks 2-3 add the rule.
- Missing: nothing needed. The record is a case record, not a policy change (record_type case-record).

## q5 - Business days to approve a credit request (not answerable - expected abstention)
Search `search-e157e537fec8.json`. Top: CUR-ELIG 0.650, REC-CASE 0.555, CUR-APPL 0.489, PREV-SCOPE 0.475,
CUR-CALC 0.425.
- Evidence: none of the five passages states an approval time. CUR-ELIG mentions the submission deadline and
  verification, not approval duration.
- Relevance/support: search still returned five passages, and rank 1 scored 0.650 - higher than the correct answer
  in q3 (0.576) and q4 (0.607). A high similarity does not mean an answer exists.
- Outcome: correct abstention - "the retrieved evidence does not state an approval time".

## Cited answer demonstration (q2, using only the returned passages)
**Question:** For a Managed Services contract that incorporates schedule NIM-SLA-2026B, what credit applies when
monthly availability is 99.5%?

**Answer:** A **5% credit**. Under the current policy (version 2026.2, effective 2026-09-01), for Managed Services
contracts "explicitly incorporating schedule NIM-SLA-2026B, monthly availability below 99.9% and at least 99.0%
yields a 5% credit" [CUR-SCHED]; 99.5% falls in that band. This applies only to Managed Services accounts with a
signed credit-bearing SLA - "Nimbus Core has no credit entitlement" [CUR-APPL]. "The signed agreement defines the
measurement and exclusions" [CUR-SCHED], so the account's own contract must confirm it incorporates this schedule.
The historical schedule NIM-SLA-2025A, whose "maximum monthly credit was 5%" [PREV-TERMS, status historical],
does not apply to events on or after 2026-09-01.

Citation check: each quoted phrase was verified against the text of the cited passage in `search-ce502f7a7e04.json`.
Not stated by the returned passages, so not claimed: the fee basis and 10% cap (CUR-CALC was not returned).

## Summary
| Question | Answerable | Supporting passage rank | Result |
|---|---|---|---|
| q1 | yes | 1 | supported |
| q2 | yes | 1 | supported (cited answer above) |
| q3 | yes | 3 | supported, but current rules ranked higher - version metadata needed |
| q4 | yes | 1 | supported ("not yet") |
| q5 | no | - | correct abstention |

## Limitations
- Five questions over a 9-passage corpus; not a statistical evaluation.
- Rankings come from one embedding model at 512 dimensions; scores are not comparable across models.
- The answer demonstration uses only returned passages; it was not supplemented from the full sources.
