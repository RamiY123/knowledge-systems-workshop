# Source 19 retrieval review

Four queries against three indexed passages. Each search returned the entire corpus. Cosine similarity measures ranking; a passage must independently support the answer.

## Under the current guide, when must Privacy Operations acknowledge a request, and when does the completion target start?

Acknowledge within three business days. The 30-calendar-day operational completion target runs from receipt. Privacy Operations assesses applicable legal deadlines separately.

- Rank 1, sources/source-19/current-guide.md, version 2026.2, chunk `source-19-current-guide-0-1878`: “Acknowledge within three business days” / “30 calendar days from receipt”

First result: sources/source-19/current-guide.md (cosine 0.5512). [Ranked evidence](search-50aa1357bf78.json)

## How did the acknowledgment target and the requirement to record the affected service change on September 1, 2026?

On September 1, 2026 the acknowledgment target changed from five business days to three. Recording the affected Nimbus service became required. Both versions are needed to establish the change.

- Rank 1, sources/source-19/previous-policy.md, version 2025.1, chunk `source-19-previous-policy-0-896`: “five business days” / “did not require the affected service”
- Rank 2, sources/source-19/current-guide.md, version 2026.2, chunk `source-19-current-guide-0-1878`: “affected Nimbus service” / “three business days”

First result: sources/source-19/previous-policy.md (cosine 0.4839). [Ranked evidence](search-a420d3eb0412.json)

## In case PRIV-731, what must the case owner verify before sending data to the alternate address?

The case owner must verify the requester’s identity and the change of delivery address before releasing the data.

- Rank 1, sources/source-19/operational-record.md, version 1.0, chunk `source-19-operational-record-0-1178`: “verify identity and the delivery change before release”

First result: sources/source-19/operational-record.md (cosine 0.6156). [Ranked evidence](search-2d309162872e.json)

## On what date did Nimbus ultimately release the requested data in case PRIV-731?

The release date is unknown. The case records receipt and publication dates and says no data had been disclosed. Neither policy establishes a later case outcome.

- Rank 3, sources/source-19/operational-record.md, version 1.0, chunk `source-19-operational-record-0-1178`: “Case received: 2026-10-20” / “No data has been disclosed”

First result: sources/source-19/previous-policy.md (cosine 0.6347). [Ranked evidence](search-32e700f96f4c.json)

For the release-date question the historical policy ranked first. It describes general intake rules. Even the case-specific passage, ranked third, supplies no release date, so the answer abstains.
