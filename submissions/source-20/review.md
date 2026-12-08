# Retrieval review: source-20

Model: text-embedding-3-small, 512 dimensions; exact cosine; top_k=5. Generated 2026-12-08T17:27:41Z.
Scores are cosine similarities, not confidence probabilities. Evidence below comes only from saved search results.

## q1: Who must sign a Nimbus contract with a total commitment of USD 20,000 under the current policy?

Search file: `evaluation/search-59bf582f8e5b.json`

| Rank | Chunk | Version / status | Cosine |
| --- | --- | --- | --- |
| 1 | `current-policy:0-285` (Applicability) | 2026.2 / status not stated | 0.5973 |
| 2 | `previous-policy:0-888` (Nimbus contract signatures and legal review - historical (whole document)) | 2025.1 / historical | 0.5741 |
| 3 | `current-policy:287-478` (Signature authority) | 2026.2 / status not stated | 0.5065 |
| 4 | `operational-record:0-1182` (Renewal reminder does not equal termination (whole document)) | 1.0 / notice | 0.4492 |
| 5 | `current-policy:480-802` (Review requirements) | 2026.2 / status not stated | 0.4251 |

- **Relevance:** Answerable. The table chunk (rank 3) supports it; the historical chunk (rank 2) is similar but outdated.
- **Support:** Partly: the evidence is present in top 5 but not at rank 1; ranks 1-2 are the current title block and the historical policy.
- **Missing information:** Nothing missing for the signatory. Whether the USD 20,000 figure is the full non-cancellable commitment before tax is a condition the asker must confirm (rank 5).
- **Evidence quotes (verified in returned text):**
  - `source-20-current-policy:287-478`: "| Up to and including USD 25,000 | Finance director |" ✓
  - `source-20-previous-policy:0-888`: "The Finance director signature ceiling was USD 15,000." ✓
  - `source-20-previous-policy:0-888`: "Status: historical." ✓

## q2: Within how many business days must a fully executed agreement be stored in the contract repository, and how has that changed from the previous policy?

Search file: `evaluation/search-30edbc657686.json`

| Rank | Chunk | Version / status | Cosine |
| --- | --- | --- | --- |
| 1 | `current-policy:804-1129` (Execution and repository) | 2026.2 / status not stated | 0.6287 |
| 2 | `operational-record:0-1182` (Renewal reminder does not equal termination (whole document)) | 1.0 / notice | 0.4908 |
| 3 | `previous-policy:0-888` (Nimbus contract signatures and legal review - historical (whole document)) | 2025.1 / historical | 0.4649 |
| 4 | `current-policy:480-802` (Review requirements) | 2026.2 / status not stated | 0.4309 |
| 5 | `current-policy:0-285` (Applicability) | 2026.2 / status not stated | 0.4117 |

- **Relevance:** Answerable from rank 1 (current) plus rank 3 (historical).
- **Support:** Yes: both versions were returned.
- **Missing information:** None.
- **Evidence quotes (verified in returned text):**
  - `source-20-current-policy:804-1129`: "in the contract repository within two business days" ✓
  - `source-20-previous-policy:0-888`: "Fully executed agreements were filed within five business days." ✓

## q3: Does a repository renewal reminder 30 days before renewal give Nimbus a 30-day termination right?

Search file: `evaluation/search-79726db0c396.json`

| Rank | Chunk | Version / status | Cosine |
| --- | --- | --- | --- |
| 1 | `operational-record:0-1182` (Renewal reminder does not equal termination (whole document)) | 1.0 / notice | 0.6945 |
| 2 | `current-policy:804-1129` (Execution and repository) | 2026.2 / status not stated | 0.4575 |
| 3 | `current-policy:0-285` (Applicability) | 2026.2 / status not stated | 0.4266 |
| 4 | `previous-policy:0-888` (Nimbus contract signatures and legal review - historical (whole document)) | 2025.1 / historical | 0.4260 |
| 5 | `current-policy:480-802` (Review requirements) | 2026.2 / status not stated | 0.3378 |

- **Relevance:** Answerable from rank 1 (notice).
- **Support:** Yes: rank 1 states the rule directly.
- **Missing information:** None.
- **Evidence quotes (verified in returned text):**
  - `source-20-operational-record:0-1182`: "A repository reminder 30 days before renewal does not create a 30-day termination right." ✓

## q4: Does a contract with non-standard terms need Legal review even if its value is low?

Search file: `evaluation/search-dcd31edf63d1.json`

| Rank | Chunk | Version / status | Cosine |
| --- | --- | --- | --- |
| 1 | `current-policy:480-802` (Review requirements) | 2026.2 / status not stated | 0.6584 |
| 2 | `previous-policy:0-888` (Nimbus contract signatures and legal review - historical (whole document)) | 2025.1 / historical | 0.4521 |
| 3 | `current-policy:0-285` (Applicability) | 2026.2 / status not stated | 0.4442 |
| 4 | `operational-record:0-1182` (Renewal reminder does not equal termination (whole document)) | 1.0 / notice | 0.4252 |
| 5 | `current-policy:804-1129` (Execution and repository) | 2026.2 / status not stated | 0.3725 |

- **Relevance:** Answerable from rank 1 (Review requirements).
- **Support:** Yes: rank 1 states the rule directly.
- **Missing information:** None.
- **Evidence quotes (verified in returned text):**
  - `source-20-current-policy:480-802`: "Legal must review non-standard terms before signature, regardless of value." ✓

## q5: What is the name of the current Nimbus chief operating officer?

Search file: `evaluation/search-147969314d39.json`

| Rank | Chunk | Version / status | Cosine |
| --- | --- | --- | --- |
| 1 | `current-policy:0-285` (Applicability) | 2026.2 / status not stated | 0.5079 |
| 2 | `previous-policy:0-888` (Nimbus contract signatures and legal review - historical (whole document)) | 2025.1 / historical | 0.4843 |
| 3 | `current-policy:1131-1777` (Authority boundaries) | 2026.2 / status not stated | 0.3568 |
| 4 | `current-policy:287-478` (Signature authority) | 2026.2 / status not stated | 0.3549 |
| 5 | `operational-record:0-1182` (Renewal reminder does not equal termination (whole document)) | 1.0 / notice | 0.2832 |

- **Relevance:** Unsupported (expected). Returned passages mention the role, never a name.
- **Support:** No passage supports a name; correct outcome is abstention.
- **Missing information:** The person's name is not in this source.
- **Evidence quotes (verified in returned text):**
  - `source-20-current-policy:287-478`: "| Above USD 25,000 | Chief operating officer |" ✓
  - `source-20-current-policy:1131-1777`: "This document does not enumerate all officers" ✓

## Cited answer demonstration (q1, using only returned passages)

**Question:** Who must sign a Nimbus contract with a total commitment of USD 20,000 under the current policy?

**Answer:** The **Finance director**. Under the current policy (version 2026.2, effective 2026-09-01), contracts with a total commitment "Up to and including USD 25,000" are signed by the Finance director [source-20-current-policy:287-478, current-policy.html]. The commitment is calculated "over the full non-cancellable term, including mandatory fees, before tax", and non-standard terms need Legal review regardless of value [source-20-current-policy:480-802]. Note: the historical policy (2025.1) set the Finance director ceiling at USD 15,000 [source-20-previous-policy:0-888], but it is marked historical and superseded on 2026-09-01, so it does not apply to the current question.

## Abstention demonstration (q5)

**Answer:** I can't answer from this source. The returned passages name the *role* ("Chief operating officer") but no person, and the policy states it "does not enumerate all officers" [source-20-current-policy:1131-1777]. A high-ranked candidate existing is not evidence.

## Findings and limitations

- q1 shows the outdated-content risk: the historical chunk (rank 2) outranked the current table (rank 3). The answer stays correct only because the agent reads version/status metadata. A possible improvement (not applied): prefix chunk text with its section heading and version before embedding.
- q2-q4 put the directly supporting passage at rank 1.
- q5 returned candidates with cosine ~0.51 despite having no answer: similarity always returns something.
- Five questions over seven chunks is a small sample; scores are not comparable across different corpora.
