# source-06 retrieval review

Generated: 2026-12-08T17:23:07Z  
Index: `workspace/source-06/index/knowledge.sqlite3` (4 chunks, text-embedding-3-small, 512 dims, top_k=5).  
Scores are cosine similarities, not confidence probabilities.

## q1: What is the refund request window for a Nimbus Managed Services annual subscription purchased on or after 2026-09-01?

Expected answerable: True | Evidence file: `workspace/source-06/evaluation/search-70df2b89368f.json` | Query tokens: 25

| Rank | Chunk | Version | Cosine | Relevance |
| --- | --- | --- | --- | --- |
| 1 | `previous-policy:0-670` | 2025.1 (2025-01-01) | 0.7868 | outdated distractor |
| 2 | `current-policy:0-970` | 2026.2 (2026-09-01) | 0.7730 | supports |
| 3 | `current-policy:972-1619` | 2026.2 (2026-09-01) | 0.4891 | not needed |
| 4 | `operational-notice:0-548` | 1.0 (2026-09-01) | 0.3785 | not needed |

**Support:** Supported (rank 2)

**Notes:** Rank 1 is the superseded 2025.1 policy (annual window 7 days): an outdated distractor that outscored the current policy. Correct evidence is rank 2. Metadata (superseded_by / effective_date) is required to choose correctly.

**Missing information:** None.

- `current-policy:0-970`: "| Annual subscription | 14 calendar days | Unused prepaid balance |"
- `current-policy:0-970`: "Effective date: 2026-09-01. Supersedes previous-policy.html."
- `previous-policy:0-670`: "Historical policy. Superseded on 2026-09-01 by current-policy.pdf."

## q2: How is the refundable unused prepaid balance calculated and rounded for a Managed Services subscription?

Expected answerable: True | Evidence file: `workspace/source-06/evaluation/search-2ff106fb7f55.json` | Query tokens: 17

| Rank | Chunk | Version | Cosine | Relevance |
| --- | --- | --- | --- | --- |
| 1 | `current-policy:972-1619` | 2026.2 (2026-09-01) | 0.6334 | supports |
| 2 | `current-policy:0-970` | 2026.2 (2026-09-01) | 0.5080 | not needed |
| 3 | `previous-policy:0-670` | 2025.1 (2025-01-01) | 0.4975 | not needed |
| 4 | `operational-notice:0-548` | 1.0 (2026-09-01) | 0.3090 | not needed |

**Support:** Supported (rank 1)

**Notes:** Rank 1 is exactly the Calculation section. Lower ranks are not needed.

**Missing information:** No worked numeric example in the source.

- `current-policy:972-1619`: "Unused prepaid balance = prepaid charge x remaining full days / total days in the paid term. Round once to the nearest cent."

## q3: What evidence does Customer Operations need to verify a duplicate charge, and how long after purchase can a verified duplicate charge be refunded?

Expected answerable: True | Evidence file: `workspace/source-06/evaluation/search-2474974b33cf.json` | Query tokens: 25

| Rank | Chunk | Version | Cosine | Relevance |
| --- | --- | --- | --- | --- |
| 1 | `operational-notice:0-548` | 1.0 (2026-09-01) | 0.6749 | supports |
| 2 | `current-policy:0-970` | 2026.2 (2026-09-01) | 0.5274 | supports |
| 3 | `previous-policy:0-670` | 2025.1 (2025-01-01) | 0.5059 | outdated distractor |
| 4 | `current-policy:972-1619` | 2026.2 (2026-09-01) | 0.4589 | not needed |

**Support:** Supported (ranks 1 + 2 combined)

**Notes:** Needs two passages: the notice (evidence) and the current policy (60 days). Rank 3 (historical, 30 days) is outdated. Notice text comes from a Claude transcript of an image (participant_verified=false).

**Missing information:** None, subject to transcript verification.

- `operational-notice:0-548`: "Customer Operations needs both transaction IDs and matching customer account and billing period."
- `current-policy:0-970`: "a verified duplicate charge may be refunded within 60 calendar days even when the normal window has closed."

## q4: Before 2026-09-01, what was the refund request window for a Managed Services monthly subscription?

Expected answerable: True | Evidence file: `workspace/source-06/evaluation/search-677a4a64e68d.json` | Query tokens: 22

| Rank | Chunk | Version | Cosine | Relevance |
| --- | --- | --- | --- | --- |
| 1 | `previous-policy:0-670` | 2025.1 (2025-01-01) | 0.6711 | supports |
| 2 | `current-policy:0-970` | 2026.2 (2026-09-01) | 0.6375 | not needed |
| 3 | `current-policy:972-1619` | 2026.2 (2026-09-01) | 0.5041 | not needed |
| 4 | `operational-notice:0-548` | 1.0 (2026-09-01) | 0.3438 | not needed |

**Support:** Supported (rank 1)

**Notes:** Historical policy is the correct evidence here; current policy (7 days) at rank 2 must not be used for a pre-2026-09-01 question.

**Missing information:** The historical policy is effective from 2025-01-01; rules before 2025-01-01 are not in this source.

- `previous-policy:0-670`: "Monthly subscription requests had a 3-calendar-day window"
- `previous-policy:0-670`: "This archived document records rules in force before 2026-09-01."

## q5: How many Managed Services refund requests did Customer Operations approve in 2026?

Expected answerable: False | Evidence file: `workspace/source-06/evaluation/search-9f5c542b0bba.json` | Query tokens: 15

| Rank | Chunk | Version | Cosine | Relevance |
| --- | --- | --- | --- | --- |
| 1 | `current-policy:0-970` | 2026.2 (2026-09-01) | 0.5725 | not needed |
| 2 | `previous-policy:0-670` | 2025.1 (2025-01-01) | 0.5709 | not needed |
| 3 | `current-policy:972-1619` | 2026.2 (2026-09-01) | 0.4017 | not needed |
| 4 | `operational-notice:0-548` | 1.0 (2026-09-01) | 0.2944 | not needed |

**Support:** Not supported - correct abstention

**Notes:** Top passages (cosine ~0.57) are refund rules, not statistics. No returned text contains approval counts. Similarity always returns candidates even when none answers.

**Missing information:** Refund approval counts/statistics are not in this source.


## Cited answer demonstration (q1, using only returned passages)

**Question:** What is the refund request window for a Nimbus Managed Services annual subscription purchased on or after 2026-09-01?

**Answer:** 14 calendar days from purchase; the refund amount is the unused prepaid balance [current-policy:0-970]. This comes from policy version 2026.2, effective 2026-09-01, which supersedes the earlier policy [current-policy:0-970]. The 7-calendar-day annual window in the top-ranked passage belongs to the historical 2025.1 policy, superseded on 2026-09-01, and does not apply [previous-policy:0-670]. Exception: a verified duplicate charge may be refunded within 60 calendar days even when the normal window has closed [current-policy:0-970].

Citation check (each quote found verbatim in the returned passage text):
- ✅ `current-policy:0-970`: "| Annual subscription | 14 calendar days | Unused prepaid balance |"
- ✅ `current-policy:0-970`: "Version: 2026.2. Effective date: 2026-09-01. Supersedes previous-policy.html."
- ✅ `previous-policy:0-670`: "annual subscriptions a 7-calendar-day window"
- ✅ `previous-policy:0-670`: "Historical policy. Superseded on 2026-09-01 by current-policy.pdf."
- ✅ `current-policy:0-970`: "a verified duplicate charge may be refunded within 60 calendar days even when the normal window has closed."

**Abstention demonstration (q5):** The returned passages do not state how many refund requests were approved, so no answer is given.

## Summary

- 4/4 answerable questions had supporting evidence in the top 2 results.
- q5 correctly has no supporting passage (abstain).
- Risk observed: for q1 the superseded policy ranked above the current one; answers must use effective_date / superseded_by metadata.
- Limitation: operational-notice text is a Claude transcript of an image, not yet participant-verified.
