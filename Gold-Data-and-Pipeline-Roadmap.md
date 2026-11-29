# Gold data and pipeline roadmap

```mermaid
flowchart LR
    A[Behavioral contract] --> B[Scenario taxonomy]
    B --> C[Candidate generation]
    C --> D[Behavioral and privacy verification]
    D -->|Admitted| E[Assembly and splits]
    D -->|Rejected| F[Labeled rejection evidence]
    E --> G[Hub publication]
```

The checked-in positive SFT rows calibrate the contract. The negative rows carry expected rejection labels for critical failures. Use the review notes as the index and check for `PENDING_HUMAN_REVIEW` before treating an exemplar as reviewed.

The intended downstream sequence is candidate generation, behavioral and privacy verification, admission or rejection, then deduplication, splits, and Hub publication. At the pinned source revision, taxonomy, schemas, validation, and gold calibration are present. Generation, behavioral admission, evaluation, and publication are roadmap stages at that revision.

Sources [project workflow](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/README.md), [gold review notes](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/data/gold/REVIEW_NOTES.md), [conformance and privacy rules](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/contract/BEHAVIORAL_CONTRACT.md).
