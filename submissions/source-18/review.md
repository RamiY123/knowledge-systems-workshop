# Retrieval review: source-18

Index: 9 passages from 3 documents, `text-embedding-3-small` at 512 dimensions, exact cosine ranking, top 5.
Each search below was run with `tools/retrieval.py search`. Scores are cosine similarities, not
confidence. The review uses only the passages that were returned.

Documents:
- `source-18-doc-01`: current-policy.pdf, version 2026.2, effective 2026-09-01; supersedes doc-03.
- `source-18-doc-02`: operational-record.md, hold notice HOLD-NIM-026, version 1.0, effective 2026-10-16.
- `source-18-doc-03`: previous-policy.md, version 2025.1, status historical; superseded by doc-01.

## q1: Under the current policy, how long must security audit logs be retained?
Evidence: `search-3398d51cca73.json`. Expected: answerable.

| Rank | Chunk | Cosine | Version | Relevant? | Supports answer? |
|---|---|---|---|---|---|
| 1 | source-18-doc-01:660-948:cec3d4b2 (Retention schedule) | 0.6321 | 2026.2 | yes | **yes**: "security audit logs for 365 calendar days from creation" |
| 2 | source-18-doc-03:362-935:491a052f (Terms before 2026-09-01) | 0.5918 | 2025.1 historical | topical | no: historical 180 days; must not be used for "current" |
| 3 | source-18-doc-03:0-358:8061a50a | 0.4050 | 2025.1 historical | context | no: only shows doc-03 is superseded |
| 4 | source-18-doc-01:0-300:43cf91bd | 0.4021 | 2026.2 | context | partial: confirms version, effective date, and supersession |
| 5 | source-18-doc-02:0-725:b91b3bd8 | 0.3874 | 1.0 | no | no |

Result: **useful evidence at rank 1.** The outdated 180-day value is a close second (0.59 compared with 0.63).
The metadata (`status: historical`, `superseded_by`) is what keeps it from being treated as the current rule.

## q2: Before 2026-09-01, how long were routine application logs retained?
Evidence: `search-3366e5269a44.json`. Expected: answerable.

| Rank | Chunk | Cosine | Version | Relevant? | Supports answer? |
|---|---|---|---|---|---|
| 1 | source-18-doc-01:660-948:cec3d4b2 (Retention schedule) | 0.6972 | 2026.2 | topical | **no**: the current 30-day rule applies from 2026-09-01 |
| 2 | source-18-doc-03:362-935:491a052f (Terms before 2026-09-01) | 0.6886 | 2025.1 historical | yes | **yes**: "Routine application logs were retained for 14 calendar days" |
| 3 | source-18-doc-03:0-358:8061a50a | 0.5136 | 2025.1 | context | partial: effective 2025-01-01, superseded 2026-09-01 |
| 4 | source-18-doc-01:0-300:43cf91bd | 0.4969 | 2026.2 | context | partial: current policy effective 2026-09-01 |
| 5 | source-18-doc-02:0-725:b91b3bd8 | 0.4318 | 1.0 | no | no |

Result: **the supporting evidence is retrieved, but at rank 2.** The current-policy passage outranks it by only 0.009.
A naive "take the top hit" answer would wrongly say 30 days. The question's date and the passages'
version metadata settle it: 14 calendar days (from 2025-01-01, version 2025.1, until 2026-09-01).
This is the clearest case in this source where similar content from the wrong version could cause an incorrect answer.

## q3: Which records does hold HOLD-NIM-026 require Nimbus to preserve, and how quickly must custodians acknowledge it?
Evidence: `search-3d18ce102eae.json`. Expected: answerable.

| Rank | Chunk | Cosine | Version | Relevant? | Supports answer? |
|---|---|---|---|---|---|
| 1 | source-18-doc-02:0-725:b91b3bd8 (Hold notice) | 0.7379 | 1.0 | yes | **yes**: both parts of the question |
| 2 | source-18-doc-03:0-358:8061a50a | 0.7014 | 2025.1 historical | partial | general: "a valid legal hold overrides routine deletion" |
| 3 | source-18-doc-01:0-300:43cf91bd | 0.6970 | 2026.2 | partial | general: same rule, current version |
| 4 | source-18-doc-01:950-1246:302ebcb2 (Holds and disposal) | 0.5606 | 2026.2 | yes | context: Legal releases the hold in writing |
| 5 | source-18-doc-03:362-935:491a052f | 0.5569 | 2025.1 | no | no |

Result: **useful evidence at rank 1.** See the cited answer below.

## q4: Who may receive Restricted information such as credentials or identity evidence?
Evidence: `search-a2454f3ae304.json`. Expected: answerable.

| Rank | Chunk | Cosine | Version | Relevant? | Supports answer? |
|---|---|---|---|---|---|
| 1 | source-18-doc-01:302-658:aee97083 (Classification table) | 0.4941 | 2026.2 | yes | **yes**: row "Restricted, Credentials, identity evidence, Explicitly approved custodians" |
| 2 | source-18-doc-01:0-300:43cf91bd | 0.4446 | 2026.2 | context | no |
| 3 | source-18-doc-01:1248-1964:4b03e611 (Classification versus access) | 0.4291 | 2026.2 | yes | qualification: "it does not itself grant access" |
| 4 | source-18-doc-03:0-358:8061a50a | 0.3983 | 2025.1 | no | no |
| 5 | source-18-doc-02:729-1153:8e59b670 | 0.3538 | 1.0 | no | no |

Result: **useful evidence at rank 1.** This works because the table row stayed intact during extraction.
Missing: the passages do not say how custodians are approved.

## q5: Which encryption algorithm must be used for Restricted data at rest? (unsupported)
Evidence: `search-c0c5088f3159.json`. Expected: **not answerable**.

All five passages score low (0.29 to 0.34) compared with 0.49 to 0.74 for the answerable questions. None of them
mentions encryption or any algorithm. The top passages (Classification versus access, Classification table)
are about Restricted data only in general terms.

Result: **correct abstention.** The source collection does not specify an encryption algorithm.
Similarity search still returned five candidates, which shows why scores are not answers.

## Cited answer demonstration (q3, using returned passages only)

**Question:** Which records does hold HOLD-NIM-026 require Nimbus to preserve, and how quickly must custodians acknowledge it?

**Answer:** Hold HOLD-NIM-026 requires Nimbus to preserve "supplier invoices and procurement approval records for
supplier SUP-204 dated 2026-07-01 through 2026-09-30 inclusive" [source-18-doc-02:0-725:b91b3bd8]. Custodians must
"acknowledge within two business days and confirm that matching scheduled deletion is suspended"
[source-18-doc-02:0-725:b91b3bd8]. The hold is narrow: it "does not cover all Nimbus data or authorize new access", and
other records stay on their normal schedules [source-18-doc-02:0-725:b91b3bd8]. It has been effective since 2026-10-16
"until written release by Nimbus Legal", and "No release has been recorded in this source"
[source-18-doc-02:0-725:b91b3bd8]. Under the current policy, owners "suspend deletion for matching records until Legal
releases the hold in writing" [source-18-doc-01:950-1246:302ebcb2].

Sources: `sources/source-18/operational-record.md` (hold notice v1.0), `sources/source-18/current-policy.pdf` (v2026.2).

## Overall
- 4 of 4 answerable questions retrieved supporting evidence within the top 2, and 3 of 4 at rank 1.
- 1 of 1 unsupported questions was correctly abstained.
- Risk: for q2, the outdated-versus-current ranking is nearly tied, so answers must check version and effective date.
- Limitations: a 9-passage corpus and 5 questions are a small test. Cosine scores are not calibrated probabilities.
