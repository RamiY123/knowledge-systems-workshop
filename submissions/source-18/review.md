# Retrieval review — source-18 (Nimbus information classification and retention)

Index: 9 chunks from 3 documents · `text-embedding-3-small`, 512 dimensions · exact cosine ranking, top 5.
Scores are cosine similarities, not confidence probabilities. Evidence files: `evaluation/search-*.json`.

| id | Question | Top-ranked chunk (score) | Relevant? | Supports an answer? |
|---|---|---|---|---|
| q1 | Retention for application and security audit logs, current policy | `source-18-current-policy:660-948` Retention schedule, v2026.2 current (0.7861) | yes | **yes** |
| q2 | Application log retention before 2026-09-01 | `source-18-previous-policy:353-921` Terms before 2026-09-01, v2025.1 historical (0.6814) | yes | **yes**, near-tie with current |
| q3 | Records covered by HOLD-NIM-026; released? | `source-18-operational-record:0-719` Hold notice, v1.0 (0.6721) | yes | **yes** |
| q4 | Does Confidential classification itself grant access? | `source-18-current-policy:1248-1964` Classification versus access, v2026.2 (0.6313) | yes | **yes** |
| q5 | Customer workspace deletion rules (unsupported) | `source-18-current-policy:0-300` Applicability (0.5224) | no | **no**: correct abstention |

## Per-question evidence

**q1.** Rank 1 states "Retain routine application logs for 30 calendar days and security audit logs for 365 calendar days from creation." Rank 2 (0.6800) is the *historical* 14/180-day passage. It is topically similar but superseded, so it must not be used for a "current" question. Missing: nothing.

**q2.** Rank 1 (historical, 0.6814) says "Routine application logs were retained for 14 calendar days". Rank 2 is the current 30-day rule at 0.6810, **only 0.0004 lower**. Similarity barely separates the versions. The `status: historical` / `effective_date` metadata and the "Terms before 2026-09-01" heading are what make the answer reliable. Risk: an answer generator ignoring metadata could have answered "30 days".

**q3.** Rank 1 contains the full hold scope: supplier invoices and procurement approval records for supplier SUP-204 dated 2026-07-01 through 2026-09-30 inclusive. It also states "No release has been recorded in this source." Rank 2 (Holds and disposal) adds the general rule that deletion is suspended until Legal releases the hold in writing. Limitation: the source can only say no release is *recorded here*, not that none exists elsewhere.

**q4.** Rank 1 contains "Classification describes handling needs; it does not itself grant access." Rank 2 is the classification table (Confidential → "Named authorized roles"), which gives the sharing boundary. Missing: nothing.

**q5 (unsupported).** No returned passage states workspace deletion rules. The rank 3 chunk (0.4367) says "Customer workspace deletion has separate lifecycle rules in source-34", which points to another source and does not answer the question. The top scores (~0.52) are low and come from generic "Applicability" passages. **Correct outcome: abstain and refer to source-34.**

## Cited answer demonstration (q1, using only returned passages)

> Under the current Nimbus policy (version 2026.2, effective 2026-09-01), routine application logs are retained for **30 calendar days** and security audit logs for **365 calendar days** from creation [`source-18-current-policy:660-948`, sources/source-18/current-policy.pdf]. The earlier 14-day and 180-day periods belong to the superseded 2025.1 policy and no longer apply [`source-18-previous-policy:353-921`, status historical]. A valid legal hold overrides routine deletion [`source-18-current-policy:0-300`].

Citation check: each quoted figure and clause appears verbatim in the cited chunk text in `search-23f0c7d1b289.json` (ranks 1, 2 and 3).

## Abstention demonstration (q5)

> The retrieved passages do not contain customer workspace deletion rules. The current policy only states that these are covered by separate lifecycle rules in source-34 [`source-18-current-policy:1248-1964`].

## Observations and limitations

- All 4 answerable questions had a supporting passage at rank 1.
- Outdated but similar content ranked high in q1 (rank 2) and q2 (near-tie). Version metadata is essential when answering.
- 5 questions is a small evaluation set; it shows behaviour, it does not measure quality statistically.
