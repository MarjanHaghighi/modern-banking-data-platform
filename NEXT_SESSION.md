# Next Session – Project Continuity

## Project Information

**Project:** Modern Banking Data Platform – From Data Warehouse to Lakehouse

**Project Type:** Independent Technical Portfolio and Professional Development

**Current Session:** Session 00b – Environment Setup and Repository Alignment (completed)

**Next Session:** Week 1, Day 1 – The Data Modeling Lifecycle and the 3NF Banking Core

**Phase:** 01 – Data Warehouse and Dimensional Modeling

**Planned Session Duration:** 3 Hours

**Last Updated:** December 3, 2026

## Current Checkpoint

- Project scope, objectives, and six-week roadmap defined.
- Repository structure initialized and documentation aligned with the plan.
- Oracle FreeSQL (Oracle AI Database 26ai) and Databricks Free Edition verified.
- Technical implementation and testing have not yet started.

## Next Session Learning Objectives

- Explain conceptual, logical, and physical data models and their audiences.
- Apply 1NF, 2NF, and 3NF to a banking example.
- Understand the Party model and party roles (customer, guarantor, signatory).
- Model supertypes and subtypes (individual and organization).
- Resolve many-to-many relationships with associative entities (joint account holders).
- Compare identifying and non-identifying relationships.
- Compare surrogate and natural keys.

## Next Session Practical Activities

- Draw the banking conceptual model (Party, Customer, Account, Product, Transaction, Branch).
- Create the 3NF banking core in Oracle FreeSQL (party, individual, organization, product, account, account_holder, txn).
- Add a branch table and its foreign key.
- Write an analytical query using a CTE and window functions.
- Normalize a flat legacy extract and document each normal-form violation.
- Answer and record ten data modeling interview questions.

## Expected Deliverables

- `01-data-warehouse/models/` – conceptual model diagram
- `01-data-warehouse/sql/` – Oracle DDL and analytical query scripts
- `01-data-warehouse/docs/` – normalization exercise and design notes
- `01-data-warehouse/tests/` – validation queries and results
- Updated PROJECT_STATUS.md, LEARNING_LOG.md, and NEXT_SESSION.md

## Upcoming Topics (Week 1)

| Day | Topic |
|---|---|
| Day 1 | Modeling lifecycle, 3NF, banking Party model |
| Day 2 | Normalization 1NF–BCNF, 4NF/5NF, denormalization trade-offs |
| Day 3 | Keys, cardinality, relationship types, supertype/subtype |
| Day 4 | ERwin / Oracle Data Modeler: subject areas, domains, naming standards, forward and reverse engineering |
| Day 5 | Kimball vs. Inmon vs. Data Vault, bus matrix, grain |
| Day 6 | Review and mock interview |

## Session Workflow

1. Review the previous session checkpoint.
2. Review completed deliverables and unresolved issues.
3. Assess current technical knowledge.
4. Study the next technical concepts.
5. Complete hands-on exercises.
6. Develop project deliverables.
7. Execute and document validation tests.
8. Review technical decisions.
9. Commit completed work to GitHub.
10. Update PROJECT_STATUS.md.
11. Update LEARNING_LOG.md.
12. Update NEXT_SESSION.md.

## Continuity Policy

Each new session must resume from the latest documented checkpoint rather than restart the project.

Completed work, conceptual designs, implemented solutions, tested results, and unresolved issues must be clearly distinguished.

All portfolio documentation and technical deliverables must be maintained in English.

All datasets must be synthetic.

## Current Blockers and Dependencies

- None. Azure and AWS account access will be verified before Week 5.

## Next Milestone

Complete the Week 1 deliverables: the 3NF banking core model, Oracle DDL, and modeling documentation.
