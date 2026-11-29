# Repository layout and document status

| Area | Status at the source revision |
|---|---|
| `contract/` | Canonical behavioral contract, version V0.1.0 |
| `taxonomy/` | Checked-in family coverage, difficulty targets, and secondary-competency pools |
| `crates/euthymia-schema/` and `schemas/` | Rust record types, generated JSON Schema, and structural validation |
| `data/gold/` | Positive calibration exemplars and deliberately failing examples. Human review is pending. |
| `data/raw/`, `data/admitted/`, `data/rejected/` | Staging and verification output areas |
| `eval/` and `scripts/` | Scaffolding for downstream workflow |

The root Cargo manifest defines the Rust workspace and common dependencies. The tracked placeholder files reserve directory structure for later stages.

Sources [repository layout](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/README.md), [workspace](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/Cargo.toml), [gold review notes](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/data/gold/REVIEW_NOTES.md).

[Corresponding Devin workspace page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/euthymia/page/1.1?branch=main).
