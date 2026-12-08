# Retrieval review: source-05

Index: `index/knowledge.sqlite3` (7 chunks, text-embedding-3-small, 512 dims, exact cosine, top_k=5).
Searches: 5 real OpenAI query embeddings, 115 query tokens in total (18 + 18 + 31 + 31 + 17).
Evidence files: listed in `search-index.json`. **Scores are cosine similarities, not confidence
probabilities.** Similarity always returns 5 candidates, even when none answers the question.

Legend: **R** = relevant to the question; **S** = supports the answer (contains the needed fact);
**⚠** = similar but outdated or misleading.

---

## q1: Partner key create-order limit under the current policy
Evidence: `search-e5b37039127b.json`

| Rank | Cosine | Chunk | Version / status | Assessment |
|---|---|---|---|---|
| 1 | 0.6457 | previous-policy#c454-800 | 2025.1 historical | ⚠ R, **not S**: historical, and it gives no partner create-order limit at all (only partner *read* 180) |
| 2 | 0.6221 | current-policy#c294-815 | 2026.2 current | **R, S**: table row `Create order \| 30 \| 90` |
| 3 | 0.4629 | current-policy#c989-1379 | 2026.2 current | Mentions create-order retries, no limit |
| 4 | 0.4236 | previous-policy#c0-452 | 2025.1 historical | States the historical status, no limit |
| 5 | 0.4198 | current-policy#c0-292 | 2026.2 current | Version/effective date of the current policy |

**Ranking explained.** The top hit is the *outdated* passage. Both limit passages talk about
"create-order requests per minute" by key type, so they embed close together (0.703 to each other).
The query's word "current" does not move the ranking enough. Retrieval found the right evidence
(rank 2), but **only the metadata (`status: historical`, `superseded_by: source-05/current-policy`) and
the in-text line "does not govern transactions after that date" stop an answer from using rank 1.**
Missing information: none.

## q2: Sandbox key limit and what happens when traffic exceeds a limit
Evidence: `search-fd3dfeaf5c62.json`

| Rank | Cosine | Chunk | Version / status | Assessment |
|---|---|---|---|---|
| 1 | 0.6221 | current-policy#c294-815 | 2026.2 current | **R, S**: "sandbox keys may make only 10 requests per minute for any operation, regardless of plan. Excess traffic returns HTTP 429." |
| 2 | 0.5661 | previous-policy#c454-800 | 2025.1 historical | ⚠ "Sandbox keys were limited to 5 requests per minute": outdated |
| 3–5 | ≤0.331 | idempotency, current-policy title, notice | | Not relevant |

**Why the chunk decision mattered.** The table and the sandbox exception were kept in one chunk at the
chunk step, so rank 1 returns both together. A table-only chunk could have led to an answer of "30".
⚠ Rank 2 offers the outdated value 5/min; metadata marks it historical. Missing information: none.

## q3: Wait before the third retry (no Retry-After), and what a retried create-order needs
Evidence: `search-8baa8d891d41.json`

| Rank | Cosine | Chunk | Version / status | Assessment |
|---|---|---|---|---|
| 1 | 0.5862 | current-policy#c989-1379 | 2026.2 current | **R, S**: "Retrying a create-order request requires the original Idempotency-Key." |
| 2 | 0.4857 | current-policy#c817-987 | 2026.2 current | **R, S**: "Backoff delay in seconds = min(2^attempt, 32), with attempt starting at 0." |
| 3–5 | ≤0.384 | limits / historical | | Not relevant |

Both needed passages are ranks 1–2. **Missing information / ambiguity:** the passage defines `attempt`
starting at 0 but not whether attempt 0 is the original request or the first retry. If attempt 0 is the
first retry, the third retry is attempt 2 → min(4, 32) = **4 s**. If attempt 0 is the original request,
it is attempt 3 → **8 s**. The evidence does not decide this. An answer should state the formula and the
assumption rather than a single number. (The ambiguity is in the test question I wrote at collect,
as well as in the source.)

## q4: Standard read-order limit before 2026-09-01, and were exports unavailable on 2026-10-30
Evidence: `search-bd7dc2f7d94e.json`

| Rank | Cosine | Chunk | Version / status | Assessment |
|---|---|---|---|---|
| 1 | 0.6078 | previous-policy#c454-800 | 2025.1 historical | **R, S**: "Standard keys allowed 60 read-order requests … per minute" (correct here, because the question asks about the past) |
| 2 | 0.5290 | operational-notice#c0-549 | 1.0 temporary | **R, S**: "Effective 2026-10-30 only, from 01:00 to 02:00 UTC. New export jobs will return HTTP 503. Existing exports remain downloadable." |
| 3 | 0.4657 | current-policy#c294-815 | 2026.2 current | ⚠ R but wrong period: 120/min applies from 2026-09-01 |
| 4–5 | | historical title, idempotency | | Context only |

Both parts are supported. Note the nuance: exports were **not** wholly unavailable. Only *new* export
jobs failed, for one hour; existing exports stayed downloadable. Here the historical passage is the
*right* evidence, so historical records must be kept, not deleted. Missing information:
for 2026-02-01 through 2026-08-31, previous-policy says source-02 supplemented the read-order limit.
That passage is not in this index, so "before 2026-09-01" is fully answered only for dates before 2026-02-01.

## q5: Monthly price of upgrading to a partner key (unanswerable by design)
Evidence: `search-f04c1ee44982.json`

| Rank | Cosine | Chunk | Assessment |
|---|---|---|---|
| 1 | 0.4548 | current-policy#c294-815 | Mentions partner keys and limits. **No price.** |
| 2 | 0.4279 | previous-policy#c454-800 | Partner key limits (historical). No price. |
| 3–5 | ≤0.349 | title, historical title, notice | No price |

Retrieval still returned 5 passages because similarity always returns candidates. None contains any price,
plan cost, or upgrade procedure. **Correct outcome: abstain.** The top score (0.455) is lower than for the
answerable questions (0.586–0.646), but there is no reliable threshold. Support must be judged by reading the
text, not by the score.

---

## Summary

| Q | Needed evidence retrieved? | Rank of best support | Outdated or similar trap present? |
|---|---|---|---|
| q1 | Yes | 2 | **Yes: rank 1 is historical** |
| q2 | Yes | 1 | Yes: rank 2 (historical 5/min) |
| q3 | Yes (both parts) | 1, 2 | No; ambiguity in "third retry" |
| q4 | Yes (both parts) | 1, 2 | Rank 3 (current 120/min, wrong period) |
| q5 | Nothing to retrieve | none | Abstention required |

**Could outdated but similar content cause a wrong answer?** Yes. In q1 the historical passage outranks the
current one. Ranking alone is not enough. Answers must check `status`, `effective_date`/`effective_until` and
`superseded_by`. Possible improvements (not applied here): filter or re-rank by `status` and the question date
at query time, or add the version and effective period into the embedded text.

---

## Cited answer demonstration (only returned passages; citations verified by `scripts/verify_citations.py`)

### q1: How many create-order requests per minute can a partner API key make under the current policy?

**Answer: 90 requests per minute.** Under the current policy (v2026.2, effective 2026-09-01), the limits table
lists `| Create order | 30 | 90 |` with columns Standard key / Partner key
[current-policy#c294-815-dd67f938, `sources/source-05/current-policy.pdf`]. Limits apply separately per API key
and operation. Sandbox keys are an exception: "sandbox keys may make only 10 requests per minute for any operation,
regardless of plan" [same chunk].

*Evidence not used:* rank 1 (previous-policy#c454-800, v2025.1) is marked `historical`, superseded by
current-policy, and states "It does not govern transactions after that date". It also gives no partner create-order figure.

### q5: What is the monthly price of upgrading from a standard API key to a partner key?

**Abstain.** None of the 5 returned passages states any price or upgrade cost. They describe only request limits
for standard and partner keys [current-policy#c294-815-dd67f938; previous-policy#c454-800-bd73726b]. The source does
not support an answer. Ask the Developer Platform owner.
