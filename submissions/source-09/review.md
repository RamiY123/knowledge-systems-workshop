# source-09 retrieval review

Model: text-embedding-3-small, 512 dimensions. 11 chunks embedded (770 reported tokens). Exact cosine search, top 5. Scores are similarities, not confidence.

| Q | Question | Top evidence (rank) | Relevant? | Supports answer? | Notes |
|---|---|---|---|---|---|
| q1 | Annual ceiling for courses/exams (current) | current-policy "Annual allowances" (1, 0.643) — search-8c3c5801ed43.json | Yes | Yes: USD 900 | Historical USD 600 terms ranked 4 (0.566): similar but outdated; version metadata needed to reject it. |
| q2 | Paid study days before Sep 2026 | previous-policy "Terms before 2026-09-01" (2, 0.542) — search-b833e18c2f12.json | Yes (rank 2) | Yes: two working days | Rank 1 was the CURRENT table (3 days). Answering from rank 1 alone would be wrong; effective_date/supersedes metadata resolves it. |
| q3 | Deadline to submit invoice + approval | current-policy "Eligibility and reimbursement" (1, 0.629) — search-0c5121563609.json | Yes | Yes: 30 calendar days after purchase | Clear margin over rank 2 (0.388). |
| q4 | Course balance after provider cancellation + refund | operational-record notice (1, 0.533) — search-d41f99081897.json | Yes | Yes: Finance restores refunded amount to the same year's course balance once the refund settles | Notice effective 2026-10-08 onward; supplements, does not supersede, the policy. |
| q5 | Master's degree tuition (unsupported) | previous-policy "Historical scope" (1, 0.566) — search-8804b8fb8380.json | No | No | No returned passage mentions degrees or tuition. Correct outcome: abstain. Similarity still returned candidates. |

## Cited answer demonstration (q1, using only returned passages)

Under the current policy (version 2026.2, effective 2026-09-01), the calendar-year ceiling for courses and certification exams is USD 900, and it requires manager approval before purchase [source-09-current-policy:310-612:17535641; sources/source-09/current-policy.html]. The older USD 600 shared ceiling applied only before 2026-09-01 [source-09-previous-policy:362-934:989ccc52].

Citation check: both quoted values appear verbatim in the cited chunk texts.

## Abstention demonstration (q5)

The retrieved passages do not say whether Nimbus pays for master's degree tuition, so no answer is given.

## Observations
- Version confusion is the main risk (q2, q1): current and historical chunks score close together.
- Retrieval found the needed evidence in the top 2 for all four answerable questions.
