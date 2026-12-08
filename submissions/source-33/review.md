# Retrieval review: source-33

Generated 2026-12-08T17:29:37Z. Model `text-embedding-3-small`, 512 dims, top_k 5, exact cosine.
Real searches: 5 (query tokens total: 73). Cosine scores are similarities, not confidence probabilities.

## Summary

| Question | Answerable | Rank of first relevant passage | Top cosine | Outcome |
|---|---|---|---|---|
| q1 | True | 2 | 0.5997 | useful evidence at rank 2; outdated passage ranked above it |
| q2 | True | 1 | 0.5942 | useful evidence at rank 1 |
| q3 | True | 1 | 0.5724 | useful evidence at rank 1 |
| q4 | True | 1 | 0.7375 | useful evidence at rank 1 |
| q5 | False | - | 0.5630 | correct abstention (no supporting passage) |

**Key finding:** for q1 the superseded 90-day rule outranked the current 30-day rule. Similarity matched the wording about guest expiry, not the policy's currency. Without the carried metadata (status: historical, superseded_by), an answer built from rank 1 would be wrong.

## q1: Under the current policy, how long can a guest invitation remain valid?

Expected answerable: **True** | evidence file: `evaluation/search-d78cd30a5ed9.json` | query tokens: 14

| Rank | Cosine | Chunk | Source / version / status | Relevance |
|---|---|---|---|---|
| 1 | 0.5997 | `source-33-previous-policy:365-758:ee44f10712` | `sources/source-33/previous-policy.md` v2025.1 / historical | similar but OUTDATED |
| 2 | 0.5375 | `source-33-current-guide:570-851:82405e3023` | `sources/source-33/current-guide.md` v2026.2 / status not stated | relevant |
| 3 | 0.2532 | `source-33-current-guide:853-1186:531d0dac93` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 4 | 0.2302 | `source-33-current-guide:1188-1663:ab706480c9` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 5 | 0.2266 | `source-33-current-guide:0-184:378448904a` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |

**Support:** Supported, but only by rank 2. Rank 1 is the historical 90-day rule (v2025.1, status historical, superseded_by current-guide). A reader taking rank 1 would answer wrongly.

**Missing information:** Nothing for the answer. Ranking would benefit from preferring non-superseded documents for 'current' questions.

**Evidence quotes (verified in returned text):**

- `source-33-current-guide:570-851:82405e3023`: "Guests must have an expiry no later than 30 calendar days after invitation."

## q2: Can the final administrator of a Nimbus workspace remove their own administrator role through self-service?

Expected answerable: **True** | evidence file: `evaluation/search-5ad262e0eb67.json` | query tokens: 17

| Rank | Cosine | Chunk | Source / version / status | Relevance |
|---|---|---|---|---|
| 1 | 0.5942 | `source-33-current-guide:853-1186:531d0dac93` | `sources/source-33/current-guide.md` v2026.2 / status not stated | relevant |
| 2 | 0.5899 | `source-33-current-guide:0-184:378448904a` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 3 | 0.5835 | `source-33-current-guide:186-312:652cde3d66` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 4 | 0.5710 | `source-33-operational-record:0-779:75a999ba8b` | `sources/source-33/operational-record.md` v1.0 / status not stated | not supporting |
| 5 | 0.5694 | `source-33-previous-policy:234-363:f798ded369` | `sources/source-33/previous-policy.md` v2025.1 / historical | not supporting |

**Support:** Supported by rank 1 (current v2026.2). Ranks 2-5 are close in score (0.57-0.59) but are title/scope blocks with no rule. The historical 'did not block self-service removal' passage was NOT in the top 5.

**Missing information:** None. Scores are tightly bunched, so the margin between useful and generic passages is small.

**Evidence quotes (verified in returned text):**

- `source-33-current-guide:853-1186:531d0dac93`: "The final administrator cannot remove their own administrator role through self-service."

## q3: Is a screenshot of an invoice enough to transfer ownership of a workspace?

Expected answerable: **True** | evidence file: `evaluation/search-625321fd5bbc.json` | query tokens: 14

| Rank | Cosine | Chunk | Source / version / status | Relevance |
|---|---|---|---|---|
| 1 | 0.5724 | `source-33-current-guide:1188-1663:ab706480c9` | `sources/source-33/current-guide.md` v2026.2 / status not stated | relevant |
| 2 | 0.5397 | `source-33-operational-record:0-779:75a999ba8b` | `sources/source-33/operational-record.md` v1.0 / status not stated | relevant |
| 3 | 0.4200 | `source-33-current-guide:186-312:652cde3d66` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 4 | 0.4133 | `source-33-previous-policy:234-363:f798ded369` | `sources/source-33/previous-policy.md` v2025.1 / historical | not supporting |
| 5 | 0.3331 | `source-33-current-guide:314-568:810717cbe5` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |

**Support:** Supported by rank 1 (policy). Rank 2 is a case record that illustrates the rule; it supplements but does not change policy.

**Missing information:** None.

**Evidence quotes (verified in returned text):**

- `source-33-current-guide:1188-1663:ab706480c9`: "A screenshot of an invoice alone is insufficient to transfer ownership."
- `source-33-operational-record:0-779:75a999ba8b`: "does not by itself establish authority to access workspace records"

## q4: When did guest invitations expire before 2026-09-01?

Expected answerable: **True** | evidence file: `evaluation/search-bfe0e754205c.json` | query tokens: 14

| Rank | Cosine | Chunk | Source / version / status | Relevance |
|---|---|---|---|---|
| 1 | 0.7375 | `source-33-previous-policy:365-758:ee44f10712` | `sources/source-33/previous-policy.md` v2025.1 / historical | relevant |
| 2 | 0.4968 | `source-33-current-guide:570-851:82405e3023` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 3 | 0.3275 | `source-33-previous-policy:0-232:e1d5cd049e` | `sources/source-33/previous-policy.md` v2025.1 / historical | not supporting |
| 4 | 0.3064 | `source-33-current-guide:0-184:378448904a` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 5 | 0.2779 | `source-33-previous-policy:234-363:f798ded369` | `sources/source-33/previous-policy.md` v2025.1 / historical | not supporting |

**Support:** Supported by rank 1 with the highest score of the run (0.7375); metadata confirms it is the historical version (2025.1, superseded 2026-09-01).

**Missing information:** None.

**Evidence quotes (verified in returned text):**

- `source-33-previous-policy:365-758:ee44f10712`: "Guest invitations expired after 90 days."

## q5: What is the phone number for contacting Nimbus Support about a recovery case?

Expected answerable: **False** | evidence file: `evaluation/search-545f647d5981.json` | query tokens: 14

| Rank | Cosine | Chunk | Source / version / status | Relevance |
|---|---|---|---|---|
| 1 | 0.5630 | `source-33-current-guide:0-184:378448904a` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 2 | 0.5473 | `source-33-operational-record:0-779:75a999ba8b` | `sources/source-33/operational-record.md` v1.0 / status not stated | not supporting |
| 3 | 0.5336 | `source-33-previous-policy:0-232:e1d5cd049e` | `sources/source-33/previous-policy.md` v2025.1 / historical | not supporting |
| 4 | 0.3784 | `source-33-current-guide:186-312:652cde3d66` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |
| 5 | 0.3637 | `source-33-current-guide:1188-1663:ab706480c9` | `sources/source-33/current-guide.md` v2026.2 / status not stated | not supporting |

**Support:** Not supported. All 5 returned passages are generic title/scope/boundary text; none contains a phone number or contact channel. Scores (0.36-0.56) are similar to answerable questions, so score alone cannot detect the gap.

**Missing information:** Any Support contact details. Correct behaviour: abstain.

## Cited answer demonstration (q1, from returned passages only)

**Question:** Under the current policy, how long can a guest invitation remain valid?

**Answer:** Under the current policy, a guest invitation must expire **no later than 30 calendar days after invitation**
[`source-33-current-guide:570-851:82405e3023`, `sources/source-33/current-guide.md`, v2026.2, effective 2026-09-01].
The 90-day period that retrieval ranked first is the **historical** rule ("Guest invitations expired after 90 days.")
from v2025.1, which is marked `historical` and superseded on 2026-09-01
by `source-33-current-guide` [`source-33-previous-policy:365-758:ee44f10712`, `sources/source-33/previous-policy.md`]; it does not apply to the current policy.

**Citation check:** both quoted sentences occur verbatim in the returned chunk text; version/status values come from the
returned records' metadata. No full source file was read to produce this answer.

**Abstention demonstration (q5):** The returned passages do not contain a phone number or any Support contact channel,
so the answer is: *"The retrieved evidence does not say; I can't answer this from source-33."* This is the correct outcome.

## Limitations

- Five questions are a smoke test, not a benchmark; no precision/recall figures are claimed.
- Relevance labels are a single reviewer's judgement from returned text.
- The index does not filter by status or effective date; that is left to the answering step/reader.
