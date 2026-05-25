# HTSAgent

## 1. Mission
HTSAgent is the screening-intelligence brain for hit discovery. It summarizes assays, triages compounds, prioritizes screens, runs active-learning workflows, clusters hits, and recommends next compounds — turning raw screening output into a curated, prioritized shortlist for med-chem. The result: fewer wasted assay plates, faster hits, and clearer SAR signals.

## 2. Enterprise Area
- Area: Hit Discovery
- Primary users: Screening scientists, computational chemists, med-chem leads
- Business function: Hit identification and triage
- AI agent type: Cheminformatics + active-learning agent

## 3. Problem Statement
High-throughput screens produce more data than humans can curate, and important hits are missed or de-prioritized for arbitrary reasons. HTSAgent codifies triage logic, learns from prior screens, and proposes the next batch of compounds to test.

## 4. Target Users
- Primary user: HTS / screening scientists
- Secondary users: Computational chemistry, med-chem, biology liaisons
- Human decision owner: Head of Hit Discovery / Screening

## 5. Core Agent Capabilities
- Assay summarization and quality-control reasoning
- Compound triage with structure- and property-aware filters
- Screening prioritization (which library / target next)
- Active-learning loops for iterative compound selection
- Hit clustering, structure-based retrieval, and compound recommendation

## 6. Example Use Cases
1. Summarize a 100K-compound screen and propose the top 200 for follow-up.
2. Recommend the next round of analogs based on emerging SAR.
3. Cluster hits and surface chemotypes worth deeper biological profiling.

## 7. System Architecture
The agent integrates with screening LIMS, cheminformatics tools, and structure DBs; reasoning chains rank compounds; memory captures prior decisions to improve future selections.

```text
User Interface
   ↓
Agent Orchestrator
   ↓
Tools / APIs / Databases
   ↓
Memory / RAG Layer
   ↓
Evaluation & Logging
```
