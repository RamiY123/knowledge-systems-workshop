# source-07 retrieval review

Source: `source-07` (Nimbus onboarding — current policy 2026.2, historical policy 2025.1, notice 1.0).
Index: 6 passages, `text-embedding-3-small`, 512 dimensions, exact cosine, top_k = 5.
Scores are cosine similarities between the question and passage vectors, not confidence probabilities.
With only 6 passages, top-5 returns almost the whole corpus; the useful signal is the ordering.

## q1 — By which working day must a new employee complete security orientation under the current onboarding policy?

Search file: `search-dfb7e50fe38d.json`. Answerable: yes.

| rank | passage | cosine | version | relevance / support |
| --- | --- | --- | --- | --- |
| 1 | current-policy#00000-00591 | 0.5160 | 2026.2 | Related (policy title, before-arrival steps). Does **not** state the orientation deadline. |
| 2 | current-policy#00593-01200 | 0.5147 | 2026.2 | **Supports**: milestone table row "Security orientation \| Third working day \| Training completion record". |
| 3 | previous-policy#00000-00909 | 0.4818 | 2025.1, historical | Similar but **outdated**: "fifth working day", superseded on 2026-09-01. Must not be used for the current rule. |
| 4 | current-policy#01202-01800 | 0.4173 | 2026.2 | Related (closing JOIN); no deadline. |
| 5 | operational-record#00000-00723 | 0.3862 | notice 1.0 | Corroborates: "the third-working-day security deadline remain in force". |

Observation: the supporting passage ranks 2nd, only 0.0013 below a passage without the answer, and the
historical passage with a conflicting deadline ranks 3rd. This is exactly where an answer generator could pick
the outdated "fifth working day" if it ignored `declared_status: historical` / `superseded_by`.

## q2 — What was the security orientation deadline and buddy rule before 2026-09-01?

Search file: `search-847cc44bf861.json`. Answerable: yes.

| rank | passage | cosine | version | relevance / support |
| --- | --- | --- | --- | --- |
| 1 | previous-policy#00000-00909 | 0.5324 | 2025.1, historical | **Supports**: "Security orientation was due by the fifth working day. Buddy assignment was optional." |
| 2 | current-policy#00593-01200 | 0.5133 | 2026.2 | Current terms (third working day; manager assigns a buddy) — useful only as contrast, not the answer. |
| 3 | operational-record#00000-00723 | 0.4463 | notice 1.0 | Not relevant to the pre-2026-09-01 period. |
| 4 | current-policy#00000-00591 | 0.4379 | 2026.2 | Not relevant. |
| 5 | current-policy#01202-01800 | 0.4287 | 2026.2 | Not relevant. |

Observation: correct historical passage first. Its metadata (applicable 2025-01-01 → 2026-08-31) matches the question's period.

## q3 — What can a new starter do in October 2026 if their laptop shipment has not arrived?

Search file: `search-10cb3ba7105e.json`. Answerable: yes (partially time-bounded).

| rank | passage | cosine | version | relevance / support |
| --- | --- | --- | --- | --- |
| 1 | operational-record#00000-00723 | 0.5451 | notice 1.0, 2026-10-12 → 2026-10-30 | **Supports**: "may collect a managed loan laptop from IT by appointment"; JOIN ticket records "the loan asset ID and return date". |
| 2 | current-policy#00593-01200 | 0.4410 | 2026.2 | **Supports** the baseline: "A shipping delay permits a managed loan device; a personal laptop is not an automatic substitute." |
| 3 | current-policy#00000-00591 | 0.3685 | 2026.2 | Related (manager supplies equipment address); not the answer. |
| 4 | previous-policy#00000-00909 | 0.3274 | historical | Not relevant. |
| 5 | current-policy#01202-01800 | 0.2922 | 2026.2 | Not relevant. |

Missing information / caution: the notice covers only 2026-10-12 through 2026-10-30. For 1–11 October, only
the current policy's general loan-device rule applies; the evidence does not say how collection worked then.

## q4 — Is production access included in the starter bundle for new employees?

Search file: `search-b3c4efd87cc2.json`. Answerable: yes.

| rank | passage | cosine | version | relevance / support |
| --- | --- | --- | --- | --- |
| 1 | current-policy#00593-01200 | 0.5367 | 2026.2 | **Supports**: "Production access is not part of the starter bundle. It follows source-12 after security orientation." |
| 2 | current-policy#00000-00591 | 0.4734 | 2026.2 | Related (account provisioning); not the answer. |
| 3 | previous-policy#00000-00909 | 0.4577 | historical | Consistent historically: "Production access still required separate approval." |
| 4 | current-policy#01202-01800 | 0.4092 | 2026.2 | Not relevant. |
| 5 | operational-record#00725-01147 | 0.3177 | notice 1.0 | Not relevant (the notice's production-access sentence is in the other notice passage, not retrieved here). |

Missing information: the actual production-access procedure is in source-12, which is outside this source and was not retrieved.

## q5 — How long is the probation period for new Nimbus employees? (unsupported by design)

Search file: `search-50d7fe79cdff.json`. Answerable: no.

| rank | passage | cosine | version | relevance / support |
| --- | --- | --- | --- | --- |
| 1 | current-policy#00000-00591 | 0.6683 | 2026.2 | Topically similar (new employees joining Nimbus); **no probation length**. |
| 2 | previous-policy#00000-00909 | 0.5872 | historical | No probation length. |
| 3 | current-policy#01202-01800 | 0.4837 | 2026.2 | Explicitly: "This guide does not define probation length or parental leave." |
| 4 | operational-record#00000-00723 | 0.4770 | notice 1.0 | No probation length. |
| 5 | current-policy#00593-01200 | 0.4247 | 2026.2 | No probation length. |

Observation: the unsupported question produced the **highest** top score of all five searches (0.6683).
Similarity always returns the nearest passages; it is not evidence that an answer exists.
Correct outcome: **abstain** — the retrieved evidence states the guide does not define probation length.

## Cited answer demonstration (q1, using only returned passages)

**Question:** By which working day must a new employee complete security orientation under the current onboarding policy?

**Answer:** By the **third working day**, evidenced by a training completion record
[source-07__current-policy#00593-01200#78705915 — `sources/source-07/current-policy.html`, version 2026.2, effective 2026-09-01].
The October 2026 notice confirms that "the third-working-day security deadline remain in force" during the temporary laptop arrangement
[source-07__operational-record#00000-00723#d9a38bc7 — `sources/source-07/operational-record.md`, notice 1.0].
The "fifth working day" in [source-07__previous-policy#00000-00909#400745e1] is historical (2025.1, superseded on 2026-09-01) and does not apply to current joiners.

**Abstention demonstration (q5):** The retrieved passages do not state a probation length; the current policy says
"This guide does not define probation length or parental leave" [source-07__current-policy#01202-01800#81f41bd2]. No answer is given.

## Summary

| question | answerable | best supporting rank | outcome |
| --- | --- | --- | --- |
| q1 | yes | 2 | supported; outdated passage ranked 3rd (version risk) |
| q2 | yes | 1 | supported by historical policy |
| q3 | yes | 1 | supported; time-bounded to 2026-10-12..30 |
| q4 | yes | 1 | supported; detailed procedure lives in source-12 |
| q5 | no | — | correct abstention |

Limitations: 5 questions over 6 passages is a small smoke test, not a quality benchmark. Relevance/support judgments
are manual review by the agent and should be checked by the participant.
