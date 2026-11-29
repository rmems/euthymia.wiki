Overview
Purpose and Scope
Euthymia provides synthetic data for Emotional Resilience Engineering (ERE) — training and evaluation data designed to teach models to respond to emotional distress with directness, warmth, accountability-as-agency, and long-term resilience rather than flattery, shame, or dependency 
README.md
#1-6
 The system is governed by a canonical behavioral contract located at contract/BEHAVIORAL_CONTRACT.md 
README.md
#27-31
 
contract/BEHAVIORAL_CONTRACT.md
#1-6

The core pipeline orchestrates data from canonical governance down to public distribution through a sequential flow:

contract → taxonomy → generation → verification → assembly → Hugging Face
README.md
#64-66

Every record, rubric score, and evaluation test answers to the six fundamental competencies defined in the contract (§1 Six Competencies): emotional awareness, cognitive discipline, personal accountability, behavioral control, healthy boundaries, and long-term resilience 
README.md
#14-26
 
contract/BEHAVIORAL_CONTRACT.md
#33-76

Sources: 
README.md
#1-80
 
contract/BEHAVIORAL_CONTRACT.md
#1-76
 
Cargo.toml
#1-34

Architectural Mapping: Natural Language Space to Code Entity Space
The following diagrams bridge the natural language requirements defined in the behavioral contract and data pipeline to the concrete repository structures and pipeline stages that implement them.

Pipeline Data Flow and Governance
Governs

Feeds

Produces

Outputs

Publishes

Pipeline Data Flow and Governance

contract/BEHAVIORAL_CONTRACT.md

taxonomy/

data/raw/

crates/euthymia-schema/src/validate.rs

data/admitted/

HuggingFaceHub

Sources: 
README.md
#27-80
 
contract/BEHAVIORAL_CONTRACT.md
#1-30

Natural Language to Code Entity Space Mapping
ImplementedBy

Classifies

Enforces

Excludes

Natural Language to Code Entity Space Mapping

NaturalLanguageSpace

CodeEntitySpace

SixCompetencies

taxonomy/coverage-matrix.csv

CriticalFailures

eval/ and crates/euthymia-schema/src/validate.rs

PrivacyRule

.gitignore and data/raw/

Sources: 
README.md
#14-44
 
contract/BEHAVIORAL_CONTRACT.md
#33-149

[Repository Layout and Document Status](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/euthymia/page/1.1?branch=main)
The repository maintains a clean directory structure separating canonical contracts, taxonomies, dataset tiers, evaluation harnesses, and Rust workspace crates 
README.md
#27-44
 The core governance document, contract/BEHAVIORAL_CONTRACT.md, holds Canonical status at version V0.1.0 
contract/BEHAVIORAL_CONTRACT.md
#1-6

For full details on directory scaffolding, the .gitkeep convention, and document status, see Repository Layout and Document Status.

Sources: 
README.md
#27-44
 
contract/BEHAVIORAL_CONTRACT.md
#1-6

[Citation Scheme](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/euthymia/page/1.2?branch=main)
Downstream components reference normative rules using a strict citation format: §<n> <Section Name> @ <Version> for sections and §<n>.<m> <Rule Name> @ <Version> for individual rules 
contract/BEHAVIORAL_CONTRACT.md
#13-20
 Embedding the version string is mandatory for every citation to ensure historical records and scores resolve to the exact rule text that governed their execution 
contract/BEHAVIORAL_CONTRACT.md
#18-20

For a comprehensive breakdown of the citable sections table and versioning requirements, see Citation Scheme.

Sources: 
contract/BEHAVIORAL_CONTRACT.md
#13-30