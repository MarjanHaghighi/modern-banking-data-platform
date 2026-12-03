# Modern Banking Data Platform
### From Data Warehouse to Lakehouse

## Project Overview

An independent, hands-on technical portfolio project focused on designing and developing a modern enterprise banking data platform using traditional data warehousing and modern cloud-based lakehouse architectures.

The project explores scalable data modeling, data integration, data governance, and analytical solutions using synthetic banking data.

## Business Domain

- Customer Information Management
- Individual and Corporate Customers
- Banking Accounts
- Financial Transactions
- Corporate Hierarchies
- Analytical Reporting
- Data Quality and Governance

## Project Objectives

- Design conceptual, logical, and physical data models.
- Develop normalized 3NF and dimensional data models.
- Implement Star and Snowflake schemas.
- Design an enterprise canonical data model integrating multiple source systems.
- Model the integration layer with Data Vault 2.0 (hubs, links, satellites).
- Produce source-to-target mappings, data dictionaries, and naming conventions.
- Apply model governance through documented model reviews.
- Explore Data Warehouse, Data Lake, and Lakehouse architectures.
- Develop Bronze, Silver, and Gold data layers.
- Explore cloud-based data storage and processing.
- Develop ETL/ELT pipelines and data quality controls.
- Document architecture, business rules, and technical decisions.
- Build AI/ML use cases (fraud detection) on curated Gold-layer data.

## Technology Stack

| Category | Technologies |
|---|---|
| Data Modeling | ERwin / Oracle SQL Developer Data Modeler, ERD, 3NF, Dimensional Modeling, Canonical Data Model, Data Vault 2.0 |
| Data Architecture | Data Warehouse, Data Lake, Lakehouse |
| Azure | Azure Databricks, ADLS, Azure Data Factory |
| AWS | Amazon S3, Amazon Redshift |
| Databases | Oracle Database (SQL, PL/SQL), PostgreSQL |
| Data Processing | SQL, Python, PySpark, Spark SQL |
| Data Storage | Delta Lake, Parquet |
| Architecture Pattern | Medallion Architecture |
| Version Control | Git, GitHub |
| Governance | Unity Catalog, Data Dictionary, Metadata, Naming Conventions, Model Reviews, Data Quality, Data Lineage |
| AI/ML | PySpark MLlib, scikit-learn (fraud detection) |

## Project Roadmap

Planned as a six-week, hands-on program (about 3 hours per day). Each phase below maps to a folder in this repository.

- [ ] Phase 1 – Banking Data Warehouse and Dimensional Modeling
- [ ] Phase 2 – Data Lake and Lakehouse Architecture
- [ ] Phase 3 – Modern Cloud Data Modeling and Medallion Architecture
- [ ] Phase 4 – Azure Databricks, Parquet, and Delta Lake
- [ ] Phase 5 – Azure and AWS Data Platforms
- [ ] Phase 6 – ETL/ELT and Data Processing Pipelines
- [ ] Phase 7 – Integrated Banking Data Platform

## Project Status

In Progress — Independent Technical Portfolio Development.

The technologies listed above represent the planned project scope. Implementation details, testing results, and completed components will be documented throughout the project.

## Data Privacy

All datasets used in this project are synthetic. No confidential banking information or real customer data is included.

## Repository Structure

| Folder | Content |
|---|---|
| `01-data-warehouse` | Conceptual, logical, physical, 3NF and dimensional models; Oracle DDL |
| `02-data-lake-lakehouse` | Lake and lakehouse architecture and modeling |
| `03-cloud-data-modeling` | Medallion layers, canonical model, Data Vault 2.0 |
| `04-databricks-delta-lake` | PySpark, Spark SQL, Delta Lake notebooks |
| `05-azure-aws-platforms` | Azure (ADLS, ADF) and AWS (S3, Redshift) designs |
| `06-etl-elt-pipelines` | ETL/ELT pipelines, CDC, data quality |
| `07-integrated-banking-solution` | End-to-end platform and AI/ML use case |
| `architecture` | Architecture diagrams and decision records |
| `datasets` | Synthetic banking datasets and generators |
| `documentation` | Requirements, data dictionary, mappings, standards |

Progress is tracked in [PROJECT_STATUS.md](PROJECT_STATUS.md), [LEARNING_LOG.md](LEARNING_LOG.md), and [NEXT_SESSION.md](NEXT_SESSION.md).

## License

Released under the [MIT License](LICENSE).

## Author

Marjan Haghighi

Data Modeler | Oracle SQL & PL/SQL Developer | Cloud Data Architecture
