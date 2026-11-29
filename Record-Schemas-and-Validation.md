# Record schemas and validation

SFT examples and DPO preference pairs use separate version-1 JSON Schemas generated from Rust types. The validator adds cross-field checks such as secondary competency uniqueness, incompatibilities between negative fixtures and admitted metadata, and distinct chosen and rejected responses for DPO.

```sh
cargo test -p euthymia-schema
cargo run -p euthymia-schema --bin euthymia-validate -- sft data/gold/sft_gold.jsonl data/gold/sft_gold_negative.jsonl
```

Each invalid line is reported with its file and line number. A successful run establishes structural consistency. Gold response review and behavioral approval are separate steps. Regenerate the JSON Schemas with `cargo run -p euthymia-schema --bin schema-gen` after changing a canonical Rust type.

Sources [schema and CLI guide](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/schemas/README.md), [validator command](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/crates/euthymia-schema/src/bin/euthymia-validate.rs), [gold review notes](https://github.com/rmems/euthymia/blob/5242dca54225ae3862d4e5999cab107e927939fa/data/gold/REVIEW_NOTES.md).
