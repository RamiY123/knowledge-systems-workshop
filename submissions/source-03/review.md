# Retrieval review: source-03

Model `text-embedding-3-small`, 512 dimensions, exact cosine over 3 stored chunks. Reviewed from the saved `evaluation/search-*.json` files; no source files were read to supplement the evidence. Scores are similarities, not confidence.

## q1: How many days after the first payment can a Nimbus Core customer request a refund?
Expected answerable: **True** · evidence file: `search-c42c7df0402b.json`

| Rank | Chunk | Source | Version | Effective | Status | Cosine |
|---|---|---|---|---|---|---|
| 1 | `source-03-doc-01-c01-0-583-65969d28` | `sources/source-03/refunds-current.html` | 2026.1 | 2026-03-01 | supersedes source-03-doc-02 | 0.7833 |
| 2 | `source-03-doc-02-c01-0-471-ee14a712` | `sources/source-03/refunds-previous.md` | 2025.1 | 2025-03-01 | superseded by source-03-doc-01 | 0.7691 |
| 3 | `source-03-doc-03-c01-0-707-0e66ef30` | `sources/source-03/support-priorities.md` | 2026.1 | 2026-03-01 | none stated | 0.5235 |

- **Relevance:** Rank 1 is the current policy; rank 2 is the superseded policy with a near-identical score.
- **Support:** Supported. Rank 1 states the 30-day window.
- **Missing information:** Nothing.

## q2: What was the refund window before the current policy took effect?
Expected answerable: **True** · evidence file: `search-19d9c0119762.json`

| Rank | Chunk | Source | Version | Effective | Status | Cosine |
|---|---|---|---|---|---|---|
| 1 | `source-03-doc-01-c01-0-583-65969d28` | `sources/source-03/refunds-current.html` | 2026.1 | 2026-03-01 | supersedes source-03-doc-02 | 0.5294 |
| 2 | `source-03-doc-02-c01-0-471-ee14a712` | `sources/source-03/refunds-previous.md` | 2025.1 | 2025-03-01 | superseded by source-03-doc-01 | 0.5099 |
| 3 | `source-03-doc-03-c01-0-707-0e66ef30` | `sources/source-03/support-priorities.md` | 2026.1 | 2026-03-01 | none stated | 0.3100 |

- **Relevance:** Both refund policies are returned, but the answer-bearing passage is rank 2. Rank 1 only says it supersedes refunds-previous.md.
- **Support:** Supported by rank 2 (historical, version 2025.1), which states 14 calendar days and is marked superseded by doc-01.
- **Missing information:** The first-ranked passage does not itself state the earlier window. Reading only rank 1 would miss the answer.

## q3: What is the target initial response time for a P2 support issue?
Expected answerable: **True** · evidence file: `search-a33bce3a8212.json`

| Rank | Chunk | Source | Version | Effective | Status | Cosine |
|---|---|---|---|---|---|---|
| 1 | `source-03-doc-03-c01-0-707-0e66ef30` | `sources/source-03/support-priorities.md` | 2026.1 | 2026-03-01 | none stated | 0.5739 |
| 2 | `source-03-doc-01-c01-0-583-65969d28` | `sources/source-03/refunds-current.html` | 2026.1 | 2026-03-01 | supersedes source-03-doc-02 | 0.2849 |
| 3 | `source-03-doc-02-c01-0-471-ee14a712` | `sources/source-03/refunds-previous.md` | 2025.1 | 2025-03-01 | superseded by source-03-doc-01 | 0.2435 |

- **Relevance:** Rank 1 is the support priorities table; the refund passages are far lower.
- **Support:** Supported. The P2 row gives the target initial response.
- **Missing information:** Nothing. The passage notes a target is not a resolution guarantee.

## q4: Are renewal payments eligible for a refund under the Nimbus Core policy?
Expected answerable: **True** · evidence file: `search-6c5d3644f998.json`

| Rank | Chunk | Source | Version | Effective | Status | Cosine |
|---|---|---|---|---|---|---|
| 1 | `source-03-doc-01-c01-0-583-65969d28` | `sources/source-03/refunds-current.html` | 2026.1 | 2026-03-01 | supersedes source-03-doc-02 | 0.7885 |
| 2 | `source-03-doc-02-c01-0-471-ee14a712` | `sources/source-03/refunds-previous.md` | 2025.1 | 2025-03-01 | superseded by source-03-doc-01 | 0.7872 |
| 3 | `source-03-doc-03-c01-0-707-0e66ef30` | `sources/source-03/support-priorities.md` | 2026.1 | 2026-03-01 | none stated | 0.5227 |

- **Relevance:** Both refund policies are returned with scores 0.7885 and 0.7872, effectively tied.
- **Support:** Supported. Both versions state renewal payments are not covered, so the versions agree on this point.
- **Missing information:** Nothing for renewals. Version still matters for any window question.

## q5: How many uptime credits does a customer receive after a P1 outage?
Expected answerable: **False** · evidence file: `search-c5fd412e809f.json`

| Rank | Chunk | Source | Version | Effective | Status | Cosine |
|---|---|---|---|---|---|---|
| 1 | `source-03-doc-03-c01-0-707-0e66ef30` | `sources/source-03/support-priorities.md` | 2026.1 | 2026-03-01 | none stated | 0.5297 |
| 2 | `source-03-doc-01-c01-0-583-65969d28` | `sources/source-03/refunds-current.html` | 2026.1 | 2026-03-01 | supersedes source-03-doc-02 | 0.3663 |
| 3 | `source-03-doc-02-c01-0-471-ee14a712` | `sources/source-03/refunds-previous.md` | 2025.1 | 2025-03-01 | superseded by source-03-doc-01 | 0.3444 |

- **Relevance:** Rank 1 is the priorities passage (P1 is in it), but it contains no credit amount.
- **Support:** NOT supported. The passage says: 'This policy does not specify uptime credits.' Correct outcome is abstention.
- **Missing information:** The number or terms of uptime credits are absent from every returned passage.

## Cited answer demonstration (answers use only returned passages)

**q1.** A customer can request a refund within **30 calendar days** of the first subscription payment under the current policy (version 2026.1, effective 2026-03-01) [chunk `source-03-doc-01-c01-0-583-65969d28`, `sources/source-03/refunds-current.html`]. Renewal payments are not covered [same chunk].

**q2.** Before the current policy, the window was **14 calendar days** (version 2025.1, effective 2025-03-01) [chunk `source-03-doc-02-c01-0-471-ee14a712`, `sources/source-03/refunds-previous.md`]. That policy is marked superseded by `source-03-doc-01` (2026.1, effective 2026-03-01), which is why 14 days is historical, not current [same chunk; supersession also stated in chunk `source-03-doc-01-c01-0-583-65969d28`].

**q5.** I cannot answer. The retrieved passages do not state any uptime-credit amount; the closest passage says the support-priorities policy 'does not specify uptime credits' [chunk `source-03-doc-03-c01-0-707-0e66ef30`, `sources/source-03/support-priorities.md`]. Abstaining is the correct result.

## Observations

- Retrieval found the right evidence for every answerable question; q3 and q1 ranked the right document first.
- Outdated content could cause a wrong answer. For q1, the 14-day policy scored 0.7691 against 0.7833 for the current one, and for q4 the two were within 0.002. For q2 the answer-bearing chunk was rank 2. Answers must check the carried version, date and supersession fields, not just rank.
- Similarity does not signal missing evidence. q5 (unsupported) scored 0.5297 at rank 1, about the same as the answerable q2 (0.5294). A score threshold alone would not have caught the unsupported question.
- Each chunk is a whole document, so every passage carries its own version and applicability, but also unrelated sections (for example, the refund chunk returned for a priorities question).
- Limitations: 5 questions over 3 documents; this is a small teaching check, not a measured retrieval benchmark.
