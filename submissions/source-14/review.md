# source-14 retrieval review

Real searches with text-embedding-3-small (512 dimensions), top 5 of 11 chunks.
Prepared by the participant's AI agent from the returned passages only.
Scores are cosine similarities, not confidence.

## q1: What approvals does quote Q-NIM-318 need before Nimbus commits to it?

- Returned: supplier checks (0.597), the Q-NIM-318 case record (0.564), current policy header,
  historical header, urgent requests.
- Relevance: partial.
- Supported: the quote says the supplier will receive customer email addresses, and supplier checks require
  Security review and a signed data-processing agreement before transfer. The record says only budget-owner
  approval exists and Security review is pending.
- Missing: **the "Approval thresholds" and "Calculating value" sections were not returned**, so the
  value-based approvers cannot be determined from this evidence.
- Verdict: retrieval failure for the main part of the question. Do not give a complete approver list.

## q2: What is required before a supplier can receive Nimbus customer data?

- Returned first: current policy, supplier checks (0.766).
- Relevance: high. Support: complete. Verdict: pass.

## q3: For a purchase in 2025, above what value did Procurement review begin?

- Returned first: historical policy, terms before 2026-09-01 (0.612).
- Relevance: high. Support: above USD 2,500. Verdict: pass. The historical version was correctly ranked
  above the current threshold table.

## q4: Which suppliers are on the Nimbus approved supplier list? (unsupported)

- Returned: policy headers, supplier checks, applicability, case record (top score 0.631).
- Support: none of the passages lists approved suppliers.
- Verdict: correct to abstain. Note the top score is higher than q1's, so a score alone cannot detect
  unanswerable questions.

## Cited answer demonstration (q2)

Before any transfer, a supplier receiving Nimbus customer data needs a Security review and a signed
data-processing agreement, regardless of price. Procurement also confirms vendor identity and tax details.

Citation: `source-14-current-policy:838-1136:6e1e9165` (sources/source-14/current-policy.html,
version 2026.2, effective 2026-09-01).

## Limitations and possible improvements

- Chunks split at headings do not carry the document title or neighbouring context.
- Possible experiments (not applied): prefix the title to each chunk, or retrieve more than 5 passages.
- No human has reviewed these judgments yet.
