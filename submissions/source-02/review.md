# Retrieval review: source-02 (Order API and webhooks)

- Index: `workspace/source-02/index/knowledge.sqlite3`, 3 chunks (one per document)
- Model: `text-embedding-3-small`, 512 dimensions, exact cosine, top_k = 5
- Review date: 2026-12-08 (UTC). Scores are cosine similarities, not confidence.
- With only 3 chunks, every search returns all 3; the test is ranking order and
  whether the returned text actually supports an answer.

## Chunks

| Chunk | Version | Applicability (metadata) |
|---|---|---|
| `source-02:api-current#0-560-9d168731` | 2.1, effective 2026-02-01 | through 2026-08-31; superseded by `sources/source-05/current-policy.pdf` from 2026-09-01 |
| `source-02:api-previous#0-234-57ca057c` | 2.0, effective 2025-02-01 | superseded by `source-02:api-current`; end date not stated |
| `source-02:webhooks#0-378-f404bf32` | 1.0, effective 2026-02-01 | no end date stated |

## Per-question review

### q1: What is the current request rate limit for GET /v2/orders per API key?
Evidence file: `search-1546817110c2.json`

| Rank | Score | Chunk | Relevance | Support |
|---|---|---|---|---|
| 1 | 0.6600 | api-previous (v2.0) | High topical match | **Outdated**: 60/min, "Superseded by api-current.html" |
| 2 | 0.5980 | api-current (v2.1) | High | 120/min, but only "from 2026-02-01 through 2026-08-31" |
| 3 | 0.3145 | webhooks | Low | None |

Finding: the superseded version ranks first. A top-1 answer would be wrong (60/min).
Even v2.1 does not support "current" as of 2026-12-08: its text says source-05
supersedes it from 2026-09-01. Missing information: the source-05 policy (outside
this source's index). Verdict: **partially supported**; answer must state the
version window and abstain on today's limit. See the cited answer below.

### q2: Previous version's limit and when it took effect?
Evidence file: `search-fc6cd7f1c7e8.json`

| Rank | Score | Chunk | Relevance | Support |
|---|---|---|---|---|
| 1 | 0.6320 | api-current (v2.1) | Medium | Identifies that it "Supersedes api-previous.md" |
| 2 | 0.6250 | api-previous (v2.0) | High | "Version: 2.0. Effective date: 2025-02-01." and "60 requests per minute per API key" |
| 3 | 0.3332 | webhooks | Low | None |

Verdict: **supported** by rank 2 (60 requests/min, effective 2025-02-01). The
near-tie (0.632 vs 0.625) shows version phrasing alone does not separate versions;
the metadata `version` / `superseded_by` fields are what disambiguate.

### q3: How should a client retry after receiving HTTP 429?
Evidence file: `search-b326ea0ce7a8.json`

| Rank | Score | Chunk | Relevance | Support |
|---|---|---|---|---|
| 1 | 0.5855 | api-previous (v2.0) | Medium | Mentions HTTP 429 only; **no retry guidance** |
| 2 | 0.5723 | api-current (v2.1) | High | "When provided, honor the Retry-After response header. Otherwise use exponential backoff with jitter." |
| 3 | 0.4871 | webhooks | Low/misleading | Webhook retry schedule (1/5/30 min) is a different mechanism |

Verdict: **supported** by rank 2 for 2026-02-01 to 2026-08-31. Risk: the webhook
retry schedule is semantically close and must not be presented as API 429 handling.
After 2026-09-01 source-05 governs retries (not in this index).

### q4: Webhook retry timing and duplicate handling?
Evidence file: `search-d42fb7c2c700.json`

| Rank | Score | Chunk | Relevance | Support |
|---|---|---|---|---|
| 1 | 0.6057 | webhooks (v1.0) | High | "Failed deliveries are retried at 1 minute, 5 minutes, and 30 minutes." and "Use the event ID to deduplicate deliveries. Delivery is at least once." |
| 2 | 0.3603 | api-current | Low | Only confirms the webhook guide "remains applicable" |
| 3 | 0.2729 | api-previous | Low | None |

Verdict: **fully supported** by rank 1, with a clear score gap (0.61 vs 0.36).

### q5 (unsupported by design): How long does Nimbus retain webhook event data?
Evidence file: `search-ab604e1120f0.json`

| Rank | Score | Chunk | Relevance | Support |
|---|---|---|---|---|
| 1 | 0.7405 | webhooks (v1.0) | High topical match | Explicitly: "This document does not specify data-retention duration." |
| 2 | 0.5120 | api-current | Low | None |
| 3 | 0.4933 | api-previous | Low | None |

Verdict: **correct abstention**. This is the highest score of all five searches,
yet the passage says the answer is not specified. High similarity ≠ answer.

## Cited answer demonstration (q1, from returned passages only)

> **Question:** What is the current request rate limit for GET /v2/orders per API key?
>
> The retrieved evidence does not establish today's (2026-12-08) limit.
>
> - The Nimbus API limits guide version 2.1 states "GET /v2/orders allows 120
>   requests per minute per API key" and that "Excess requests return HTTP 429"
>   [source-02:api-current#0-560-9d168731, `sources/source-02/api-current.html`].
> - That guide applies "from 2026-02-01 through 2026-08-31", and "From 2026-09-01,
>   ../source-05/current-policy.pdf supersedes this limits guide"
>   [source-02:api-current#0-560-9d168731].
> - The older limit of "60 requests per minute per API key" comes from version 2.0,
>   which is "Superseded by api-current.html" and must not be used as current
>   [source-02:api-previous#0-234-57ca057c, `sources/source-02/api-previous.md`].
>
> **Answer:** 120 requests per minute per API key for 2026-02-01 to 2026-08-31.
> For the period from 2026-09-01 the governing document is source-05, which was
> not among the returned passages, so I abstain on the present-day limit.

Citation check: every quoted phrase above was verified verbatim against the
returned chunk text (see `citation_check.json`).

## Abstention demonstration (q5)

> The returned webhook delivery guide states "This document does not specify
> data-retention duration." [source-02:webhooks#0-378-f404bf32]. No retention
> period can be given from this source.

## Lessons and limitations

- Similar but outdated content ranked first for q1 and q3. Retrieval must be read
  with `version`, `effective_date`, `applicable_until` and `superseded_by`.
- Scores across questions are not comparable confidence values (q5 scored highest).
- The corpus is tiny (3 chunks); ranking quality here does not predict behavior at
  scale. No answer used content outside the returned passages.
