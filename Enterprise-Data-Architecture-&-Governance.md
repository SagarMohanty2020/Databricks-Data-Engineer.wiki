# Enterprise Data Architecture & Governance: Comprehensive Question-by-Question Executive Guide (12+ Years Experience)

**Target Industry:** Banking & NBFC (India / Global)  
**Target Roles:** Enterprise Data Architect, Data Governance Lead, Data Architecture Manager, Data Governance Manager, CDO Office  
**Core Tooling & Ecosystem:** Microsoft Purview, Collibra, Cloud Lakehouse (Azure/AWS/Databricks/Snowflake), MDM  
**Regulatory Focus:** RBI Master Directions, BCBS 239, Digital Personal Data Protection (DPDP) Act 2023  

---

## Master Reference Architecture: Modern Banking & NBFC Data Ecosystem

```text
+---------------------------------------------------------------------------------------------------+
|                                   1. SOURCE & EXTERNAL SYSTEMS                                    |
|  [Core Banking (CBS)]  [LOS / LMS]  [CRM / Cards]  [ERP / GL]  [Bureaus / CKYC / Account Aggr.]   |
+-----------------------------------+-------------------------------------+-------------------------+
                                    | (CDC / Kafka / APIs)                | (Batch / SFTP)
                                    v                                     v
+---------------------------------------------------------------------------------------------------+
|                             2. INGESTION & REAL-TIME STREAMING LAYER                              |
|        [Kafka / Event Hubs (Real-Time Fraud & Events)]     [Azure Data Factory / Airbyte]         |
+-----------------------------------+-------------------------------------+-------------------------+
                                    |                                     |
             +----------------------+                                     |
             v                                                            v
+---------------------------------------+     +-----------------------------------------------------+
| 3. MASTER DATA MANAGEMENT (MDM HUB)   |     |           4. ENTERPRISE CLOUD LAKEHOUSE             |
| - Entity Resolution (PAN/CKYC/Mobile) |<--->| [Bronze: Raw] -> [Silver: Cleansed/3NF] -> [Gold]   |
| - Golden Customer Record (UCIC)       |     | - Delta / Iceberg Open Table Format                 |
| - Product & Account Hierarchies       |     | - Domain Data Products (Risk, Finance, Retail)      |
+---------------------------------------+     +--------------------------+--------------------------+
                                                                         |
             +-----------------------------------------------------------+
             |                                                           |
             v                                                           v
+-----------------------------------------------+   +-----------------------------------------------+
| 5. CONSUMPTION & ANALYTICS                    |   | 6. GOVERNANCE, METADATA & PRIVACY PLANE       |
| - RBI Automated Data Flow (ADF) / Regulatory  |   | [Microsoft Purview]: Scans, PII Auto-Tagging, |
| - Credit Risk (CRAR, ECL, IFRS 9) & Fraud ML  |   |   Automated Technical Lineage, RBAC/ABAC      |
| - Customer 360 & GenAI Copilots               |   | [Collibra]: Business Glossary, CDEs, RACI,    |
|                                               |   |   Stewardship Workflows, DQ Scorecards        |
+-----------------------------------------------+   +-----------------------------------------------+
```

---

## 1. DAMA-DMBOK – Data Management Framework

1. **What is DAMA-DMBOK, and why is it important for enterprise data management?**
   * **Explanation:** The Data Management Body of Knowledge (DAMA-DMBOK2) is the global industry-standard framework defining principles, practices, and terminology for managing data as a strategic enterprise asset across its lifecycle. For a 12+ year architect, its primary value is establishing a **shared, vendor-neutral operating language** across Business, Risk, Finance, IT, and Regulators.
   * **Banking Example:** In a bank undergoing RBI scrutiny, DMBOK prevents IT and Finance from debating definitions by providing standardized templates for Metadata, Lineage, Data Quality, and Stewardship.

2. **What are the major knowledge areas of DAMA-DMBOK?**
   * **Explanation:** DMBOK defines **11 Knowledge Areas** arranged as a wheel with Data Governance at the hub:
     1. Data Governance (Center/Hub)
     2. Data Architecture
     3. Data Modeling & Design
     4. Data Storage & Operations
     5. Data Security
     6. Data Integration & Interoperability
     7. Document & Content Management
     8. Reference & Master Data
     9. Data Warehousing & Business Intelligence
     10. Metadata Management
     11. Data Quality Management

3. **Explain the relationship between Data Governance and Data Management.**
   * **Explanation:** **Data Governance** exercises *authority, oversight, and control* (planning, monitoring, and enforcement) over data assets—analogous to the legislative/judicial branch. **Data Management** is the *operational execution* of policies set by governance across the data lifecycle—analogous to the executive branch.
   * **Diagram:**
     ```text
     [Data Governance: Policies, Standards, Ownership, Audits] --(Directs & Monitors)--> [Data Management: Ingestion, ETL, Storage, DQ Ops, Security]
     ```

4. **What is the difference between Data Management, Data Governance and Data Architecture?**
   * **Explanation:**
     * **Data Governance (The "Laws & Accountability"):** Defines *what* rules apply and *who* is accountable (e.g., PAN must be 100% accurate; Retail Head owns Customer data).
     * **Data Architecture (The "Blueprint"):** Designs *how* systems and data models are structured to meet business and governance needs (e.g., Canonical Customer Model, MDM Hub, Cloud Lakehouse).
     * **Data Management (The "Operations"):** Executes daily data movement, cleansing, storage, backup, and quality monitoring.

5. **What are the key principles of an enterprise data management framework?**
   * **Explanation:** (1) Data is an enterprise asset with measurable value; (2) Data management requires shared Business-IT accountability; (3) Metadata is mandatory for trust and lineage; (4) Data quality must be managed at the source ("shift-left"); (5) Governance must be embedded into SDLC/CI-CD workflows rather than bolted on post-facto.

6. **What is the role of a Chief Data Officer (CDO)?**
   * **Explanation:** The CDO is a C-suite executive bridging business strategy, regulatory compliance, and technology. Key responsibilities include chairing the Data Governance Council, owning the Enterprise Data Strategy, enforcing Critical Data Element (CDE) quality for regulatory reporting (BCBS 239/RBI), ensuring privacy compliance (DPDP Act), and enabling AI/analytics monetization.

7. **What is Data Management Maturity Assessment (DMMA)?**
   * **Explanation:** A structured evaluation of an organization's current capabilities across people, processes, policies, technology, and data architecture against industry benchmarks (CMMI DMM, DCAM, or DAMA-DMBOK) to identify gaps and build a prioritized transformation roadmap.

8. **What are the different levels of data management maturity?**
   * **Explanation:** Standard 5-level CMMI/DAMA scale:
     * **Level 1 – Initial / Ad-hoc:** Siloed spreadsheets, manual reconciliations, reactive firefighting during RBI audits.
     * **Level 2 – Repeatable:** Project-level ETL standards, isolated departmental data marts, basic job logging.
     * **Level 3 – Defined:** Enterprise Data Governance Council formed, Business Glossary active, formal Owners/Stewards appointed.
     * **Level 4 – Managed:** Automated DQ rules on CDEs, end-to-end column lineage, SLA-backed data products.
     * **Level 5 – Optimized:** Active metadata-driven automation, predictive DQ anomaly detection, governed self-service Lakehouse/Mesh.

9. **What is the difference between data policy, data standard, data procedure and data guideline?**
   * **Explanation & Banking Example:**
     * **Data Policy (Mandatory Mandate):** High-level rule stating *what* and *why*. *Example:* "All customer PII must be masked in non-production environments."
     * **Data Standard (Mandatory Specification):** Measurable technical/business rule. *Example:* "PAN format must match `[A-Z]{5}[0-9]{4}[A-Z]{1}`; AES-256 encryption at rest."
     * **Data Procedure (Mandatory Step-by-Step):** Operational instructions on *how*. *Example:* "Run Purview scan $\rightarrow$ Tag PII $\rightarrow$ Trigger Databricks dynamic masking."
     * **Data Guideline (Advisory Best Practice):** Recommended approach. *Example:* "Prefer Delta/Parquet format over CSV for analytical staging."

10. **How do you measure the success of an enterprise data management program?**
    * **Explanation:** Tie metrics directly to risk reduction, operational efficiency, and business enablement: (1) Zero repeat RBI/regulatory audit observations; (2) Reduction in manual reconciliation hours between Finance and Risk; (3) % of Tier-1 CDEs meeting DQ SLAs; (4) Time-to-market reduction for launching new analytics/ML models.

11. **How would you implement DAMA-DMBOK principles in a large bank?**
    * **Explanation:** Avoid a "Big Bang" rollout across all 11 knowledge areas simultaneously. Execute a **risk- and value-driven phased rollout**: Start with *Data Governance + Metadata + Data Quality + Lineage* scoped strictly to **Regulatory Reporting (CRAR/NPA)** and **Customer Master (UCIC)**, prove measurable audit/business value in 6 months, then expand domain-by-domain.

12. **How would you establish a Data Governance Council?**
    * **Explanation:** Draft a formal Charter signed by the CEO/MD. Appoint the CDO as Chair, with voting members from Business Domains (Retail, Corporate, Treasury), Risk (CRO office), Finance (CFO office), Compliance, Legal/DPO, and Enterprise Architecture. Establish a monthly cadence with a crisp agenda: policy ratification, cross-domain dispute resolution, CDE SLA reviews, and funding approvals.

13. **How would you align data management initiatives with business objectives?**
    * **Explanation:** Never pitch technical metadata or data modeling in isolation. Map every data initiative to a strategic bank OKR: e.g., *Customer MDM* $\rightarrow$ increases pre-approved cross-sell conversion by 15%; *Regulatory Lineage* $\rightarrow$ eliminates RBI penalties and reduces month-end close by 3 days.

14. **How do you define ownership across different data domains?**
    * **Explanation:** Align data domains to natural business value streams rather than IT applications: e.g., **Party/Customer Domain** (Retail/Corporate Operations Head), **Lending/Credit Domain** (Head of Credit/Lending), **Deposits & Payments Domain** (Head of Liabilities), **Finance/GL Domain** (Financial Controller), **Risk Domain** (Chief Risk Officer).

15. **How would you establish an enterprise-wide data management operating model?**
    * **Explanation:** Implement a **Three-Tier Federated Operating Model**:
      ```text
      +-------------------------------------------------------------------+
      | TIER 1: STRATEGIC (Data Governance Council - CDO, CRO, CFO, CIO)  |
      | -> Ratifies Policies, Resolves Escalations, Approves Funding      |
      +---------------------------------+---------------------------------+
                                        |
      +---------------------------------v---------------------------------+
      | TIER 2: TACTICAL (Data Governance Office - Central CoE)           |
      | -> Owns Collibra/Purview, CDE Standards, Steward Training, Audits  |
      +---------------------------------+---------------------------------+
                                        |
      +---------------------------------v---------------------------------+
      | TIER 3: OPERATIONAL (Federated Domain Pods)                       |
      | -> Business & Technical Stewards in Retail, Corp, Risk, Finance   |
      +-------------------------------------------------------------------+
      ```

16. **How do you assess an organization's current data maturity?**
    * **Explanation:** Conduct a 4-week structured assessment: (1) Stakeholder interviews across Business, Risk, Finance, and IT; (2) Artifact review (policies, architecture diagrams, RBI audit reports); (3) Technical profiling of sample Tier-1 tables; (4) Score each DMBOK capability on a 1–5 rubric and present a heat map to leadership.

17. **What KPIs would you define to measure data management effectiveness?**
    * **Explanation:**
      * *Quality:* % of CDEs passing DQ thresholds ($>99.5\%$ for regulatory CDEs).
      * *Traceability:* % of regulatory report cells with automated column-level lineage.
      * *Stewardship:* Mean Time to Remediate (MTTR) P1 data defects ($<48$ hours).
      * *Catalog Adoption:* Monthly active business users searching Collibra/Purview.

18. **How do you prioritize data management initiatives across multiple business units?**
    * **Explanation:** Use a weighted 2x2 scoring matrix: **Axis X = Business & Revenue Impact** (cross-sell, underwriting speed, cost savings); **Axis Y = Regulatory & Risk Urgency** (RBI audit deadlines, BCBS 239, DPDP compliance). Mandatory regulatory items execute first, paired with one high-ROI business quick win (e.g., Customer 360 for Retail).

19. **A bank has multiple customer records across Core Banking, LOS, LMS and CRM. How would you apply DAMA principles to solve this?**
    * **Explanation:** Apply four DMBOK areas together:
      1. *Data Architecture & Modeling:* Design a canonical `Party` model.
      2. *Data Governance:* Assign Retail Operations Head as Owner; declare PAN, CKYC ID, and Mobile as CDEs.
      3. *Data Quality:* Enforce real-time NSDL PAN and CKYC validation at LOS/CRM onboarding.
      4. *Master Data Management:* Deploy Coexistence MDM to match/merge records into a single **Unique Customer Identification Code (UCIC)** synchronized back to all four systems.

20. **How would you establish an enterprise data governance framework across Retail, Corporate and Treasury businesses?**
    * **Explanation:** Create a **hub-and-spoke federated model**. Central DGO sets global policies (PII classification, UCIC standards, metadata schemas), while each business line operates its own Governance Working Group tailored to its nuances—e.g., high-volume retail KYC/bureau checks vs. complex corporate parent-child legal entity hierarchies vs. Treasury real-time market/counterparty risk feeds.

21. **How would you align DAMA-DMBOK with RBI regulatory expectations?**
    * **Explanation:** Map DMBOK knowledge areas directly to RBI mandates:
      * *Architecture & Lineage* $\rightarrow$ **BCBS 239** (Risk Data Aggregation) & **RBI Automated Data Flow (ADF)**.
      * *Data Security & Privacy* $\rightarrow$ **RBI Master Direction on IT Governance, Digital Lending Guidelines, & DPDP Act 2023**.
      * *Master & Reference Data* $\rightarrow$ **RBI KYC Master Direction (UCIC & CKYC)** & **Large Exposures Framework (Group hierarchies)**.

22. **How would you establish a data management framework for a rapidly growing NBFC?**
    * **Explanation:** Avoid heavy enterprise bureaucracy that slows lending velocity. Build a **"Minimum Viable Governance" (MVG)** framework focused on three survival pillars: (1) **UCIC / Customer MDM** to prevent duplicate lending; (2) **Pre-submission Bureau & CKYC DQ gates** to eliminate credit bureau rejections; (3) **Automated 90+ DPD & NPA lineage** to comply with RBI Scale Based Regulation (SBR).

23. **How would you handle data ownership conflicts between Risk, Finance, Compliance and Business teams?**
    * **Explanation:** Distinguish **Originating Data Ownership** (Operations owns `Loan_Sanction_Date`) from **Derived Metric Ownership**. Never force two departments to share an overloaded term name; instead, define distinct governed terms in Collibra—e.g., `Principal_Outstanding_GL` (Finance Owner, reconciled to General Ledger) vs. `Total_Exposure_EAD` (Risk Owner, includes undrawn limits)—both sourcing from the same certified base loan table.

24. **How would you establish a data maturity roadmap for an organization with fragmented data management practices?**
    * **Explanation:** Structure a 3-horizon roadmap:
      * *Horizon 1 (0–6 Months – Stabilize):* Form Governance Council, inventory top 100 CDEs, establish automated reconciliation for regulatory reporting.
      * *Horizon 2 (6–18 Months – Standardize):* Deploy Cloud Lakehouse, Customer MDM (`UCIC`), Purview/Collibra catalog, and automated CDE DQ monitoring.
      * *Horizon 3 (18–36 Months – Optimize):* Transition to domain-oriented Data Products, active metadata privacy enforcement, and AI/ML feature stores.

---

## 2. Enterprise Data Architecture

1. **What is Enterprise Data Architecture?**
   * **Explanation:** Enterprise Data Architecture (EDA) is the comprehensive, organization-wide blueprint of canonical data models, integration patterns, storage platforms, metadata standards, and governance controls that align enterprise data assets with long-term business and regulatory strategy.

2. **What are the key components of enterprise data architecture?**
   * **Explanation:** (1) Source & Ingestion Layer (Batch, CDC, Streaming); (2) Integration & Master Data Layer (MDM, Reference Data); (3) Storage & Processing Layer (Cloud Lakehouse: Bronze/Silver/Gold); (4) Semantic & Consumption Layer (BI Marts, Feature Stores, APIs); (5) Cross-Cutting Governance, Metadata, Lineage, Security & Privacy Plane (Purview/Collibra).

3. **Explain conceptual, logical and physical data models.**
   * **Explanation & Banking Example:**
     * **Conceptual Model:** High-level business entities and relationships (`Customer` *applies for* `Loan` *secured by* `Collateral`). Built with business stakeholders.
     * **Logical Model:** Adds detailed attributes, primary/foreign keys, and normalization independent of database technology (`Customer_ID`, `PAN`, `UCIC`, `Sanction_Amount`).
     * **Physical Model:** Platform-specific DDL, data types (`DECIMAL(18,2)`), partitioning (`PARTITIONED BY (business_date)`), clustering/Z-ordering, and column encryption.

4. **What is the difference between Data Architecture and Solution Architecture?**
   * **Explanation:** **Enterprise Data Architecture** sets macro-level guardrails, canonical models, and target platforms across the entire bank (3–5 year horizon). **Solution Architecture** designs the specific end-to-end technical implementation for a single project (e.g., integrating a new Digital Personal Loan LOS) while adhering to EDA standards.

5. **What is the difference between OLTP and OLAP?**
   * **Explanation:** **OLTP (Online Transaction Processing)** powers high-concurrency, low-latency operational writes/reads using 3NF normalized schemas (e.g., Core Banking, UPI Switch). **OLAP (Online Analytical Processing)** powers complex historical aggregations, risk modeling, and BI queries using denormalized/columnar storage (e.g., Lakehouse Gold Marts, Snowflake).

6. **Explain Data Warehouse, Data Lake and Lakehouse architectures.**
   * **Explanation:**
     * **Data Warehouse (EDW):** Schema-on-write, ACID-compliant relational store optimized for structured BI/regulatory reporting, but expensive and unable to handle unstructured data.
     * **Data Lake:** Low-cost cloud object storage (ADLS Gen2/S3) storing raw structured, semi-structured, and unstructured data (schema-on-read), often prone to becoming an unmanageable "data swamp" without ACID transactions.
     * **Lakehouse:** Unifies both by bringing ACID transactions, schema enforcement, time-travel, and fine-grained governance directly onto low-cost object storage using open table formats (**Delta Lake** or **Apache Iceberg**).

7. **What is the difference between centralized and decentralized data architecture?**
   * **Explanation:** **Centralized Architecture** consolidates all enterprise data into a single platform managed by one central data engineering team (strong consistency, potential bottleneck). **Decentralized Architecture (Data Mesh)** distributes data ownership and pipeline execution to domain teams (Retail, Cards, Treasury) connected via federated governance and data contracts.

8. **What is an Operational Data Store (ODS)?**
   * **Explanation:** An ODS is a subject-oriented, integrated, volatile, near-real-time database holding current operational state across multiple OLTP systems.
   * **Banking Example:** An ODS aggregates real-time account balances from CBS, card limits from VisionPLUS, and loan EMIs from LMS to power the **Contact Center Customer 360 screen** and real-time credit limit checks.

9. **What is the role of enterprise data models?**
   * **Explanation:** An Enterprise Data Model (e.g., IBM BDW / FSDM or custom canonical model) provides a standardized semantic blueprint for core banking entities (`Party`, `Agreement/Account`, `Arrangement`, `Transaction`, `Collateral`), preventing every project from reinventing customer or loan schemas.

10. **What is the difference between normalized and denormalized data models?**
    * **Explanation:** **Normalized (3NF / Data Vault)** eliminates data redundancy and update anomalies—ideal for OLTP and the Lakehouse Silver integration layer. **Denormalized (Star Schema / One Big Table)** pre-joins dimension attributes into fact tables to minimize expensive runtime joins—ideal for Gold analytical marts and Power BI.

11. **What is the difference between batch, streaming and real-time data architecture?**
    * **Explanation:**
      * **Batch:** Scheduled periodic processing (e.g., EOD CBS batch at 11:30 PM for T+1 regulatory returns).
      * **Streaming (Near-Real-Time):** Continuous event/micro-batch ingestion in seconds (e.g., Kafka CDC from LMS updating collections dashboards).
      * **Real-Time:** Sub-second synchronous request-response processing (e.g., <50ms UPI/Credit Card fraud scoring during authorization).

12. **What are data contracts?**
    * **Explanation:** Machine-enforceable YAML/JSON agreements between upstream data producers (LOS engineering) and downstream consumers (Risk/Data Platform). They codify schema definitions, data types, semantic meanings, PII tags, DQ assertions, and SLAs—preventing silent upstream schema breaks in CI/CD.

13. **How do you design an enterprise-wide data architecture for a bank?**
    * **Explanation:** Anchor on a **Medallion Cloud Lakehouse** paired with **Coexistence MDM** and a **Dual-Speed Ingestion Layer** (Kafka for real-time events + Metadata-driven ADF/Spark for batch), governed end-to-end by **Purview** (technical metadata/PII) and **Collibra** (glossary/workflows).

14. **How do you define enterprise data architecture principles and standards?**
    * **Explanation:** Publish concise, enforceable principles ratified by the Architecture Review Board (ARB): (1) *Ingest Once, Reuse Many* (no point-to-point spaghetti); (2) *API/Event-First Integration*; (3) *Open Table Formats (Delta/Iceberg)* to avoid vendor lock-in; (4) *Governance & Privacy by Design*; (5) *Single Source of Truth for Master Data (UCIC)*.

15. **How would you design a scalable architecture integrating 50+ source systems?**
    * **Explanation:** Build a **Metadata-Driven Ingestion Framework**. Instead of hand-coding 50+ bespoke pipelines, store connection strings, watermark columns, schema contracts, and PII flags in a central Control Database. Generic parameterized ADF/Databricks jobs read this metadata at runtime to ingest, validate, and land tables automatically.

16. **How do you handle structured, semi-structured and unstructured data?**
    * **Explanation:**
      * *Structured (CBS/LMS RDBMS):* Ingest via CDC/JDBC into Delta tables.
      * *Semi-Structured (Credit Bureau XML, Account Aggregator JSON):* Land raw in Bronze, parse via Spark/SQL schema-on-read into flattened Silver tables.
      * *Unstructured (KYC PDFs, Legal Agreements, Call Audio):* Store in encrypted ADLS/S3 buckets, extract text/entities via Azure AI Document Intelligence/OCR, and store embeddings in a Vector DB + metadata links in the Lakehouse.

17. **How would you design a data architecture supporting regulatory reporting?**
    * **Explanation:** Create an isolated, immutable **Regulatory Reporting Zone** in the Gold layer: (1) Enforce strict DQ gates before loading; (2) Partition by `reporting_date` and `submission_version` (immutable snapshots for audit replay); (3) Reconcile control totals against Finance GL; (4) Capture automated column lineage from source to RBI ADF/XBRL templates.

18. **How do you ensure data consistency across multiple applications?**
    * **Explanation:** Use (1) **Coexistence MDM** to synchronize canonical Customer/Product master data; (2) **Event-Driven Architecture (Kafka)** with outbox pattern so state changes propagate reliably; (3) **Idempotent pipelines** and daily automated cross-system control-total reconciliations.

19. **How do you design data integration between Core Banking, CRM, LOS, LMS and ERP?**
    * **Explanation:** Eliminate point-to-point interfaces. Use an **Enterprise Integration Backbone** combining an **API Gateway** (for synchronous real-time calls like LOS checking CBS existing customer limits) and **Kafka Event Bus** (for asynchronous domain events like `LoanDisbursed` updating CRM, LMS, and ERP General Ledger).

20. **How do you manage schema evolution in an enterprise data platform?**
    * **Explanation:** Enforce **Schema Registry** (Avro/Protobuf) on Kafka topics and **Data Contracts** in Git CI/CD. Allow non-breaking additive changes (`ADD COLUMN`) automatically via Delta Lake `mergeSchema`, while blocking breaking changes (`DROP/RENAME COLUMN` or type narrowing) unless a versioned migration (`v2`) is approved by downstream consumers.

21. **How would you design a cloud-based enterprise data architecture?**
    * **Explanation:** Deploy a multi-zone cloud landing zone (Hub-Spoke VNet, Private Endpoints, Customer-Managed Keys in Key Vault) hosting ADLS Gen2 (Bronze/Silver/Gold), Databricks/Snowflake compute, Azure Data Factory/Kafka ingestion, and Purview/Collibra governance—strictly enforcing Indian data residency regions (Central/South India) per RBI mandates.

22. **How do you balance performance, scalability, security and cost?**
    * **Explanation:**
      * *Performance:* Liquid clustering/Z-ordering, partitioning, materialized views, Redis caching for real-time APIs.
      * *Scalability:* Decoupled storage and auto-scaling serverless compute clusters.
      * *Security:* Zero-trust private networking, Entra ID RBAC, column/row-level dynamic masking.
      * *Cost (FinOps):* Auto-termination on idle clusters, spot instances for non-critical batch, lifecycle tiering (hot $\rightarrow$ cool $\rightarrow$ archive storage for 7-year RBI logs).

23. **Design an end-to-end enterprise data architecture for a bank covering customer onboarding, loan origination, loan servicing, collections and regulatory reporting.**
    * **Diagram & Flow:**
      ```text
      [Onboarding/LOS] --(API)--> [MDM: Mint/Link UCIC] --(Kafka)--> [CBS / LMS Servicing]
             |                                                            | (CDC)
             v                                                            v
      [External: CKYC / NSDL / Bureaus] -------------------> [Lakehouse: Bronze -> Silver -> Gold]
                                                                    |                |
                                                    +---------------+                +---------------+
                                                    v                                                v
                                     [Collections & Fraud ML Mart]                    [RBI ADF Regulatory Mart]
      ```

24. **A bank has 100+ applications with multiple customer identifiers. How would you establish a unified enterprise customer data architecture?**
    * **Explanation:** Implement a **Centralized/Coexistence Customer MDM Hub** as the sole authority for minting the **UCIC**. Build an Enterprise Identity Cross-Reference (XREF) table mapping `UCIC` $\leftrightarrow$ `{CBS_CIF, LMS_Borrower_ID, CRM_Contact_ID, Card_ID}`. Mandate that all analytical and regulatory joins in the Lakehouse resolve through `UCIC`.

25. **How would you design a centralized data platform for credit risk, fraud detection, regulatory reporting and customer analytics?**
    * **Explanation:** Build a **Unified Cloud Lakehouse** with shared Bronze/Silver layers (ensuring all four functions use identical cleansed data) feeding specialized Gold domain marts: (1) *Risk Mart* (PD/LGD/EAD, IFRS 9 ECL); (2) *Streaming Fraud Engine* (Kafka + Flink + Feature Store); (3) *Immutable Regulatory Mart* (CRAR, NPA); (4) *Customer 360 Mart* (Next-Best-Offer ML).

26. **How would you architect an enterprise data platform for an NBFC operating across multiple lending products?**
    * **Explanation:** Design a **Canonical Lending Data Model** in the Lakehouse Silver layer that abstracts product-specific nuances (Personal, Vehicle, Home, MSME Loans) into unified `Loan_Contract`, `Repayment_Schedule`, `Collateral`, and `DPD_Snapshot` entities—allowing unified portfolio risk and RBI SBR reporting across disparate product LOS/LMS platforms.

27. **How would you integrate external data sources such as credit bureaus, CKYC, payment gateways and partner ecosystems?**
    * **Explanation:** Route synchronous real-time calls (CKYC, NSDL PAN, CIBIL underwriting pull) through an **Enterprise API Gateway** with response payload logging to Bronze storage. Ingest batch bureau scrub files, payment gateway settlement files, and co-lending partner SFTP feeds via encrypted, schema-validated landing zones with strict PII tokenization.

28. **How would you ensure consistency between operational systems and analytical platforms?**
    * **Explanation:** Use log-based **Change Data Capture (CDC)** rather than fragile timestamp queries, enforce idempotent upserts (`MERGE INTO`), and run automated **Control-Total Reconciliation Gates** comparing operational GL balances and row counts against Lakehouse Silver before releasing Gold marts.

29. **How would you design an architecture supporting near-real-time fraud detection?**
    * **Explanation:**
      ```text
      [UPI/Card Switch] -> [Kafka Event Topic] -> [Apache Flink / Spark Streaming]
                                                         |--> [Redis Feature Store (5-min velocity, geo-hop)]
                                                         |--> [ML Fraud Scoring Endpoint (<30ms)]
                                                         v
                                            [Score > Threshold -> Block/Alert Case Mgmt]
      ```

30. **How would you handle data migration from legacy on-premises platforms to cloud data platforms?**
    * **Explanation:** Execute the **Strangler Fig Pattern**: (1) Establish secure ExpressRoute & dual-ingestion to Cloud Lakehouse; (2) Migrate historical data via validated bulk transfer with SHA-256 checksums; (3) Run **parallel regulatory reporting runs** (On-Prem EDW vs. Cloud Lakehouse) for 2–3 monthly cycles until zero variance is certified; (4) Cut over BI/consumers and decommission legacy hardware.

---

## 3. Data Governance

1. **What is Data Governance, and why is it important for banks and NBFCs?**
   * **Explanation:** Data Governance is the system of decision rights, accountabilities, policies, and controls that ensures enterprise data is accurate, consistent, secure, and auditable. In Banking/NBFCs, it is existential—preventing RBI regulatory penalties, inaccurate capital/provisioning calculations, KYC breaches, and flawed credit underwriting.

2. **What are the key pillars of Data Governance?**
   * **Explanation:** (1) Operating Model & Organization (Council, Owners, Stewards); (2) Policies, Standards & Procedures; (3) Metadata & Business Glossary; (4) Critical Data Elements (CDEs) & Data Quality; (5) Data Lineage & Auditability; (6) Data Privacy & Access Governance.

3. **What is the difference between Data Governance and Data Management?**
   * **Explanation:** Governance defines *rules, ownership, and oversight* ("doing the right things with data"); Management executes *technical lifecycle operations* ("doing things right with data").

4. **Explain Data Ownership, Data Accountability and Data Custodianship.**
   * **Explanation:**
     * **Data Owner (Accountable):** Senior business executive (e.g., Head of Retail Assets) who approves definitions, quality SLAs, and access policies.
     * **Data Steward (Responsible):** Business/Technical SME who curates glossary terms, defines DQ rules, and drives issue remediation.
     * **Data Custodian (IT Execution):** Data Engineers/DBAs responsible for physical storage, pipelines, encryption, backups, and technical access implementation.

5. **What is a Data Governance Operating Model?**
   * **Explanation:** The organizational structure, RACI matrix, decision forums (Council, Working Groups), and workflows defining how governance decisions are made and enforced across Business and IT.

6. **What are Data Governance policies, standards and procedures?**
   * **Explanation:** *Policies* set high-level mandates; *Standards* define quantifiable rules/formats; *Procedures* provide step-by-step operational SOPs to comply with standards.

7. **What is a Business Glossary?**
   * **Explanation:** A centralized, governed repository of business terms, plain-English definitions, calculation formulas, synonyms, and owners (e.g., standardizing what *Gross NPA* or *Active Customer* means across the entire bank).

8. **What is a Critical Data Element (CDE)?**
   * **Explanation:** High-priority data attributes whose failure directly impacts regulatory reporting, financial statements, credit risk decisions, or customer identity (e.g., `PAN`, `DPD_Days`, `Principal_Outstanding`, `Collateral_Value`).

9. **What is the difference between CDE, KPI and business metric?**
   * **Explanation:** A **CDE** is an atomic foundational data attribute (`DPD_Days`, `Loan_Balance`). A **Business Metric** is a calculated measure (`Total_NPA_Balance`). A **KPI** is a strategic metric tracked against a target threshold (`Gross_NPA_Ratio < 2.5%`).

10. **What is a Data Governance Council?**
    * **Explanation:** The executive steering committee (chaired by CDO, comprising CRO, CFO, CIO, and Business Heads) that ratifies enterprise data policies, approves CDEs, resolves cross-departmental disputes, and monitors governance KPIs.

11. **What is a Data Governance Maturity Model?**
    * **Explanation:** A framework measuring governance progression from Level 1 (Ad-hoc/Reactive) to Level 5 (Automated/Optimized) across dimensions like Policy, Ownership, Glossary, DQ, and Lineage.

12. **How would you establish a Data Governance framework from scratch?**
    * **Explanation:** (1) Secure executive sponsorship (CEO/CRO/CFO); (2) Charter the Data Governance Council; (3) Publish core Data Governance & Classification Policies; (4) Identify top 100 Regulatory & Customer CDEs; (5) Appoint Domain Owners & Stewards; (6) Deploy Collibra/Purview and automate DQ/lineage on those CDEs.

13. **How do you identify and define Critical Data Elements?**
    * **Explanation:** Trace backward from **Tier-1 Outputs**: (1) RBI Regulatory Returns (CRAR, NPA, ALM); (2) Audited Financial Statements; (3) Credit Underwriting/ECL Risk Models; (4) KYC/AML Compliance. Any input attribute materially affecting these outputs is designated a CDE and ratified by the Council.

14. **How do you assign Data Owners and Data Stewards?**
    * **Explanation:** Map data domains to business P&L/functional heads as **Data Owners** (e.g., Head of Credit owns Loan Origination data). Each Owner nominates senior operational SMEs as **Business Stewards**, paired with IT lead **Technical Stewards**.

15. **How do you establish data ownership across business and IT?**
    * **Explanation:** Enforce a strict **RACI split**: Business owns *meaning, rules, quality thresholds, and access approval*; IT acts as *Custodian* owning *pipelines, availability, security implementation, and technical lineage*. IT never invents business definitions.

16. **How do you implement a data issue management process?**
    * **Explanation:**
      ```text
      [1. Detect (DQ Rule / Audit)] -> [2. Log & Classify Severity in Collibra] -> [3. Root Cause Analysis] -> [4. Remediate Source + Backfill] -> [5. Steward Sign-off & Close]
      ```

17. **How do you establish data governance KPIs and KRIs?**
    * **Explanation:** **KPIs** measure program progress (% CDEs mapped, % lineage coverage); **KRIs (Key Risk Indicators)** signal danger (% regulatory CDEs failing DQ thresholds, count of unmasked PII columns in non-prod, overdue RBI audit actions).

18. **How do you handle disagreements between business data owners?**
    * **Explanation:** Facilitate a structured working session via the Data Governance Office: check if terms are genuinely distinct concepts (create two separate glossary terms) or truly conflicting; quantify downstream impact; if unresolved within 10 days, escalate to the **Data Governance Council** for a binding ruling.

19. **How do you implement governance across a federated enterprise?**
    * **Explanation:** Establish **"Centralized Guardrails, Decentralized Execution"**—a central Data Governance Office defines common metadata standards, toolsets (Collibra/Purview), and enterprise policies, while embedded domain governance pods tailor and execute controls locally.

20. **How do you ensure business adoption of data governance policies?**
    * **Explanation:** Make governance frictionless and value-led: embed checks directly into existing Jira/CI-CD workflows, automate metadata harvesting so stewards don't fill endless spreadsheets, and solve real business pain points (like eliminating monthly Finance-Risk reconciliation wars).

21. **How would you create a 12-month Data Governance implementation roadmap?**
    * **Explanation:**
      * *Q1:* Charter Council, ratify policies, stand up Collibra/Purview, onboard top 50 regulatory CDEs.
      * *Q2:* Appoint Owners/Stewards, publish Business Glossary v1, launch Issue Management workflow.
      * *Q3:* Automate CDE DQ rules & column lineage for CRAR/NPA returns, deploy PII scanning.
      * *Q4:* Publish Executive DQ Scorecards, onboard remaining Tier-1 domains, run mock RBI audit.

22. **RBI identifies deficiencies in customer data quality during an inspection. How would you address the issue through Data Governance?**
    * **Explanation:** (1) Log finding in Collibra and quantify exact blast radius; (2) Execute controlled data cleansing/re-KYC drive; (3) Implement **preventive validation controls** at LOS/CBS onboarding (blocking activation without verified PAN/CKYC); (4) Assign Retail Operations Head as Owner with monthly DQ KRI reporting to the Board Risk Committee.

23. **Customer information is inconsistent across Core Banking, CRM and loan management systems. Who should own the issue, and how would you resolve it?**
    * **Explanation:** **Retail/Customer Operations Head** owns Customer Master quality. Resolve by establishing **Customer MDM (`UCIC`)** with deterministic/probabilistic matching, defining survivorship rules (e.g., CBS verified KYC overrides CRM), and syncing updates back via APIs/events.

24. **Finance and Risk teams calculate the same exposure metric differently. How would you establish a common definition?**
    * **Explanation:** Conduct a joint reconciliation workshop: separate accounting carrying value from credit exposure. Define distinct, unambiguous terms in Collibra (`GL_Principal_Outstanding` vs. `Basel_Exposure_At_Default`), document exact mathematical formulas, and source both from a single reconciled sub-ledger snapshot.

25. **How would you govern customer, account, loan, collateral and transaction data across a bank?**
    * **Explanation:** Treat each as a distinct **Enterprise Data Domain** with a dedicated Owner, canonical entity model, CDE catalog, survivorship rules (MDM for Customer/Account/Collateral), and automated reconciliation checks (Transactions reconciled daily to GL).

26. **How would you establish governance for regulatory reporting data?**
    * **Explanation:** Mandate a **Regulatory Reporting Control Framework**: (1) 100% CDE tagging for all regulatory line items; (2) Automated pre-submission DQ gates; (3) Automated end-to-end column lineage; (4) Immutable report snapshots; (5) Maker-checker sign-off in Collibra before RBI ADF submission.

27. **How would you implement governance for outsourced data processing and third-party data providers?**
    * **Explanation:** Enforce **Third-Party Data Governance Annexures** in vendor contracts: mandate schema Data Contracts, India data localization, encryption standards, strict purpose limitation (no secondary data monetization), breach notification SLAs, and right-to-audit logs.

28. **How would you ensure data governance adoption across 20+ business and technology teams?**
    * **Explanation:** Appoint **Governance Champions/Stewards** in each of the 20+ teams, provide self-service templates, integrate governance checks into mandatory project SDLC gates, and publish monthly transparent adoption/DQ leaderboards to senior leadership.

29. **How would you demonstrate governance effectiveness to senior management and regulators?**
    * **Explanation:** Present a **Live Executive Governance & Audit Readiness Dashboard** showing: (1) CDE DQ trend lines ($>99.5\%$); (2) End-to-end clickable lineage from CBS/LMS to RBI reports; (3) Closed-loop audit trail of resolved data defects; (4) Zero manual spreadsheet overrides in regulatory submissions.

---

## 4. Data Mesh

1. **What is Data Mesh?**
   * **Explanation:** A decentralized socio-technical data architecture paradigm (coined by Zhamak Dehghani) that treats analytical data as a product owned by domain teams closest to the business context, supported by self-service platform infrastructure and automated federated governance.

2. **What are the four fundamental principles of Data Mesh?**
   * **Explanation:** (1) Domain-Oriented Decentralized Data Ownership; (2) Data as a Product; (3) Self-Service Data Infrastructure as a Platform; (4) Federated Computational Governance.

3. **Explain Domain-Oriented Decentralized Data Ownership.**
   * **Explanation:** Instead of dumping raw data over the wall to a central data team that lacks business context, business domains (Retail Lending, Cards, Payments, Treasury) own and maintain both their operational microservices and their analytical data pipelines end-to-end.

4. **What is Data as a Product?**
   * **Explanation:** Domains must package and serve analytical datasets with product-grade quality—adhering to the **DATSIS** principles: **D**iscoverable, **A**ddressable, **T**rustworthy, **S**elf-describing, **I**nteroperable, and **S**ecure, backed by clear SLAs and a Data Product Owner.

5. **What is Self-Service Data Infrastructure?**
   * **Explanation:** A central Platform Engineering team provides abstracted, automated infrastructure templates (storage provisioning, Spark/SQL pipelines, CI/CD, catalog auto-registration, IAM) so domain teams can build and publish data products rapidly without managing low-level cloud plumbing.

6. **What is Federated Computational Governance?**
   * **Explanation:** A governance model where global interoperability, security, privacy, and compliance standards are defined by a federated council of domain owners and **enforced automatically as code** (policy-as-code, automated PII masking, schema contract validation) across every domain's pipelines.

7. **What is the difference between Data Mesh and traditional centralized data architecture?**
   * **Explanation:** Traditional architectures centralize ingestion, transformation, and ownership inside one monolithic EDW/Lake team (creating bottlenecks). Data Mesh decentralizes ownership and pipeline execution to business domains while standardizing infrastructure and governance centrally.

8. **What is a Data Product?**
   * **Explanation:** The atomic architectural quantum of Data Mesh—an encapsulated, self-contained unit comprising code, data tables/streams, metadata, schema contracts, DQ assertions, and well-defined input/output ports (SQL views, Delta tables, APIs).

9. **What is a Data Product Owner?**
   * **Explanation:** The domain leader accountable for the lifecycle, roadmap, business definitions, quality SLAs, and consumer satisfaction of a specific Data Product (e.g., *Card Transactions Data Product Owner*).

10. **What is the difference between a Data Lakehouse and Data Mesh?**
    * **Explanation:** **Lakehouse** is a *technology stack* (Delta/Iceberg storage + compute). **Data Mesh** is an *organizational and architectural operating pattern*. Most banks implement Data Mesh **on top of** a Cloud Lakehouse using isolated domain workspaces/catalogs.

11. **How would you identify business domains for implementing Data Mesh?**
    * **Explanation:** Align with **Domain-Driven Design (DDD) Bounded Contexts** and the bank's organizational value streams: e.g., *Customer Master Domain*, *Deposits Domain*, *Retail Lending Domain*, *Credit Cards Domain*, *Payments Domain*, *Risk & Collections Domain*, and *Finance/GL Domain*.

12. **How do you define data product ownership?**
    * **Explanation:** Assign ownership to the business unit that **generates and understands** the source business events, documented in Collibra/Purview with explicit RACI responsibilities for schema changes, DQ SLA compliance, and access approvals.

13. **How do you establish data product SLAs and SLOs?**
    * **Explanation:** Codify measurable commitments inside the Data Product's YAML contract: e.g., **Freshness SLO** (*Updated daily by 05:30 AM IST*), **Availability SLO** (*99.9% uptime*), **Completeness/Accuracy SLO** (*Zero null UCICs; 100% GL reconciliation*), and **Support SLA** (*P1 incident response within 2 hours*).

14. **How do you implement data contracts across domains?**
    * **Explanation:** Store machine-readable YAML contracts in Git alongside domain pipeline code. Integrate CI/CD validation gates that automatically block deployment if a producer breaks backward compatibility or violates enterprise CDE metadata standards.

15. **How do you enforce enterprise governance in a decentralized architecture?**
    * **Explanation:** Through **Computational Governance (Policy-as-Code)**: bake mandatory checks into the self-service platform templates—every new Data Product automatically inherits Purview PII scanning, Unity Catalog/RBAC security policies, OpenLineage emission, and UCIC join validation.

16. **How would you implement security and access controls across data domains?**
    * **Explanation:** Use centralized Identity (Entra ID) paired with decentralized Domain Owner approval workflows in Collibra/Purview, enforced uniformly via **Attribute-Based Access Control (ABAC)** and dynamic column masking at the Lakehouse engine layer.

17. **How do you handle cross-domain data dependencies?**
    * **Explanation:** Domains only consume **certified Output Ports** of upstream Data Products (never raw internal Bronze/Silver tables of another domain), governed by explicit consumer-producer Data Contracts and tracked via end-to-end lineage graphs.

18. **How do you measure Data Mesh maturity?**
    * **Explanation:** Track: (1) Number of certified domain Data Products published; (2) Average lead time to create a new Data Product using self-service templates; (3) Cross-domain reuse ratio; (4) % of Data Products with automated policy-as-code compliance.

19. **What are the challenges of implementing Data Mesh in a traditional enterprise?**
    * **Explanation:** (1) Shortage of skilled Data Engineers within business domains; (2) Risk of recreating fragmented data silos if governance is weak; (3) Duplication of compute/storage costs; (4) Cultural resistance from central IT teams relinquishing control.

20. **Can Data Mesh coexist with a centralized data warehouse?**
    * **Explanation:** **Yes—this Hybrid Mesh pattern is the norm in banking.** Operational domains publish domain Data Products, while a central Enterprise Risk & Finance function consumes those certified products to run consolidated regulatory reporting (CRAR, Basel, General Ledger) inside a centralized Lakehouse/Warehouse.

21. **How would you implement Data Mesh across Retail Banking, Corporate Banking, Risk, Finance and Treasury?**
    * **Explanation:** Structure **Source-Aligned Domains** (*Retail*, *Corporate*, *Treasury*) that publish clean operational Data Products, and **Consumer-Aligned / Aggregate Domains** (*Risk*, *Finance*) that combine upstream products to produce Basel Risk Marts, ECL models, and RBI regulatory returns.

22. **How would you design a Customer Data Product?**
    * **Explanation:** Owned by the **Customer MDM Domain**. Consumes raw KYC/profile feeds from CBS, LOS, CRM, and CKYC; performs entity resolution and survivorship; exposes a certified Gold `Enterprise_Customer_360` output port keyed by `UCIC`, with PII masked by default via ABAC policies.

23. **How would you design a Loan Portfolio Data Product?**
    * **Explanation:** Owned by the **Lending Domain**. Integrates LMS disbursements, repayment schedules, collateral valuations, and DPD calculations; enforces automated GL reconciliation; exposes daily historical snapshots (`as_of_date`) for Risk, Finance, and Collections consumers.

24. **How would you establish federated governance across Risk and Finance domains?**
    * **Explanation:** Form a joint **Finance-Risk Interoperability Working Group** under the DGC that standardizes shared CDEs (`Contract_ID`, `UCIC`, `Principal_Balance`, `NPA_Status`) and enforces unified Data Contracts so Risk and Finance reconcile automatically.

25. **How would you prevent different domains from publishing inconsistent customer information?**
    * **Explanation:** Enforce a global **Master Data Interoperability Standard**: individual domains (Cards, Loans, Payments) are prohibited from publishing master customer attributes independently; they must reference the authoritative `UCIC` published by the **Customer MDM Domain Product**.

26. **How would you implement a regulatory reporting data product?**
    * **Explanation:** Build a **Consumer-Aligned Regulatory Data Product** owned by Regulatory Finance/Risk. It ingests certified upstream Domain Products, applies RBI-mandated aggregation/risk-weight rules, runs 100% DQ reconciliation gates, locks immutable versioned snapshots, and exposes audit-ready lineage in Collibra/Purview.

27. **How would you manage cross-domain data products used for credit risk and fraud analytics?**
    * **Explanation:** Expose dual-speed output ports from core domains—batch Delta tables for Credit Risk PD/LGD model training, and low-latency Kafka streams for real-time Fraud feature computation—governed by a shared Feature Store catalog.

28. **Would you recommend Data Mesh for a mid-sized NBFC? Explain your architectural decision.**
    * **Explanation:** **No.** A mid-sized NBFC typically has a lean IT/data team and lacks independent engineering pods inside every lending vertical. Pure Data Mesh would create duplication and governance gaps. Instead, recommend a **Centralized Cloud Lakehouse with Domain-Oriented Gold Marts**, which delivers faster compliance and lower TCO.

29. **Is Data Mesh always the right architecture for a bank? What organizational prerequisites must exist before adopting it?**
    * **Explanation:** **No.** Prerequisites for a bank to adopt Data Mesh successfully: (1) Mature domain-aligned engineering teams (DevOps/DataOps capability); (2) A robust self-service cloud platform; (3) Strong executive CDO mandate for federated computational governance; (4) High baseline data literacy across business units.

---

## 5. Data Fabric

1. **What is Data Fabric?**
   * **Explanation:** Data Fabric is an integrated, metadata-driven architectural layer that uses **active metadata, knowledge graphs, AI/ML, and data virtualization/integration** to connect, discover, govern, and serve distributed data across hybrid on-premises and multi-cloud environments without requiring full physical consolidation.

2. **What are the key components of Data Fabric architecture?**
   * **Explanation:** (1) Augmented Data Catalog & Active Metadata Engine; (2) Semantic Knowledge Graph; (3) AI/ML Automation Layer (auto-discovery, classification, schema mapping); (4) Multi-Modal Data Integration & Virtualization Layer (ETL, Streaming, Federated Query); (5) Unified Governance & Policy Enforcement Plane.

3. **What is metadata-driven data integration?**
   * **Explanation:** Using technical, business, and operational metadata dynamically at runtime to automate ingestion, schema mapping, transformations, and routing—eliminating hardcoded point-to-point ETL scripts.

4. **What is Active Metadata?**
   * **Explanation:** Unlike passive metadata (static catalog entries read by humans), **Active Metadata** continuously harvests usage logs, query patterns, lineage, and DQ metrics, applying AI to *trigger automated operational actions* (e.g., auto-masking newly detected PII, recommending joins, or alerting downstream consumers of schema drift).

5. **What is the role of AI and automation in Data Fabric?**
   * **Explanation:** AI/ML powers automated PII/sensitive data classification, semantic entity matching across disparate schemas, automated lineage inference, query performance optimization, and anomaly detection in data pipelines.

6. **What is the difference between Data Fabric and Data Mesh?**
   * **Explanation:** **Data Mesh** is *organizational/socio-technical* (decentralizing data ownership to business domains). **Data Fabric** is *technology/metadata-centric* (using active metadata, knowledge graphs, and virtualization to unify heterogeneous data landscapes). They are highly complementary.

7. **How does Data Fabric support data discovery?**
   * **Explanation:** By continuously crawling all on-prem and cloud stores, building a searchable semantic knowledge graph, and using AI to suggest relevant certified datasets, relationships, and join keys based on user role and query history.

8. **What is semantic integration?**
   * **Explanation:** Mapping disparate physical schemas (`CUST_NO` in CBS, `BORROWER_ID` in LMS, `CLIENT_CD` in CRM) to a shared business ontology/knowledge graph so users and applications can query `Customer` seamlessly without knowing underlying physical table structures.

9. **How does Data Fabric support data virtualization?**
   * **Explanation:** Through a distributed federated query engine (e.g., Denodo, Starburst/Trino) that queries data *in place* across on-prem Oracle/DB2 and cloud Lakehouse sources, joining results on the fly without physical data replication.

10. **What are the benefits and limitations of Data Fabric?**
    * **Explanation:**
      * *Benefits:* Faster time-to-insight across hybrid legacy/cloud estates; reduced data duplication; automated metadata-driven governance.
      * *Limitations:* Heavy analytical joins across slow legacy OLTP databases via virtualization can degrade source system performance; high licensing cost for full-suite fabric platforms.

11. **How would you design a Data Fabric architecture for an enterprise?**
    * **Explanation:**
      ```text
      +-----------------------------------------------------------------------------------+
      |                  CONSUMPTION (BI, Risk Analytics, GenAI, APIs)                    |
      +-----------------------------------------+-----------------------------------------+
                                                |
      +-----------------------------------------v-----------------------------------------+
      |           UNIFIED DATA ACCESS & VIRTUALIZATION LAYER (Trino / Denodo)             |
      +-----------------------------------------+-----------------------------------------+
                                                |
      +-----------------------------------------v-----------------------------------------+
      |    ACTIVE METADATA, SEMANTIC KNOWLEDGE GRAPH & AI GOVERNANCE (Purview/Collibra)   |
      +--------------------+--------------------+--------------------+--------------------+
                           |                    |                    |
      +--------------------v---+  +-------------v------+  +----------v--------------------+
      | On-Prem Legacy CBS/ERP |  | Cloud Lakehouse    |  | External SaaS / CRM / Bureaus |
      +------------------------+  +--------------------+  +-------------------------------+
      ```

12. **How do you integrate data across on-premises and cloud platforms?**
    * **Explanation:** Combine secure private connectivity (ExpressRoute/Direct Connect) with hybrid metadata scanners (Purview SHIR), event streaming (Kafka MirrorMaker), and a federated query layer that abstracts physical location from consumers.

13. **How does metadata enable automated data discovery?**
    * **Explanation:** Automated scanners harvest technical schemas, statistical profiles, and business glossary links into a graph database, allowing AI search engines to rank and recommend datasets by trust score, freshness, and business domain.

14. **How do you implement policy enforcement across distributed data sources?**
    * **Explanation:** Define centralized **Attribute-Based Access Control (ABAC)** policies tied to metadata classification tags (e.g., `Sensitivity = High_PII`). Policy enforcement points (Ranger, Unity Catalog, Denodo, Purview) dynamically mask or block unauthorized access regardless of where the data resides.

15. **How would you implement automated lineage discovery?**
    * **Explanation:** Deploy native platform connectors (ADF, Databricks, Power BI), OpenLineage event hooks, and automated SQL/ETL log parsers into the metadata graph to reconstruct end-to-end lineage continuously without manual mapping.

16. **How do you implement a unified data access layer?**
    * **Explanation:** Deploy a semantic virtualization/query federation layer (Starburst/Denodo) backed by Single Sign-On (Entra ID) and centralized ABAC policies, giving analysts a single SQL/API endpoint across Lakehouse and operational stores.

17. **How would you integrate Data Fabric with an enterprise data catalog?**
    * **Explanation:** The Enterprise Data Catalog (Purview + Collibra) serves as the **Metadata & Semantic Core** of the Data Fabric—feeding classifications, glossary mappings, and quality scores directly to the virtualization and integration engines.

18. **How do you ensure governance across heterogeneous data platforms?**
    * **Explanation:** Decouple governance policy definition (in Collibra/Purview) from platform-specific enforcement, pushing standardized classification tags and RBAC/ABAC rules down to Azure, AWS, Snowflake, and on-prem RDBMS via automated connectors.

19. **A bank has customer information spread across 50 applications. How would Data Fabric help?**
    * **Explanation:** Purview automatically scans and tags customer PII across all 50 apps; the semantic knowledge graph maps disparate customer IDs to the canonical `Customer` ontology; and the virtualization/integration layer exposes a unified, masked view without waiting years to decommission all 50 legacy systems.

20. **How would you provide a unified view of customer data without physically consolidating all data?**
    * **Explanation:** Combine a lightweight **Registry/Hybrid MDM** (maintaining `UCIC` cross-references) with a **Data Virtualization layer (Denodo/Starburst)** that dynamically queries and joins real-time customer attributes from CBS, Cards, and CRM on demand.

21. **How would you use Data Fabric for regulatory reporting?**
    * **Explanation:** Use the Data Fabric's semantic layer to standardize regulatory definitions across source systems, active metadata to verify data freshness and DQ thresholds prior to report execution, and automated lineage graphs to provide instant audit traceability for RBI examiners.

22. **How would you implement metadata-driven access controls for sensitive financial data?**
    * **Explanation:** Purview auto-tags columns (`PAN`, `Aadhaar`, `Salary`, `Account_Balance`) $\rightarrow$ Tags sync to Databricks/Snowflake/Starburst $\rightarrow$ Dynamic ABAC rules automatically apply hash/partial masking for general analysts while granting clear-text access only to authorized Compliance/KYC roles.

23. **How would you integrate legacy banking systems with cloud-based analytics platforms?**
    * **Explanation:** Use non-invasive **Log-Based CDC** (Debezium/Qlik Replicate) for high-volume CBS/LMS tables into the Cloud Lakehouse, paired with **Data Virtualization** for low-volume ad-hoc lookups against legacy mainframes/AS400 systems.

24. **How would Data Fabric support real-time risk analytics?**
    * **Explanation:** Active metadata routes streaming Kafka transaction events and real-time operational ODS balances into an in-memory/federated risk computation layer, enabling intraday liquidity and counterparty credit exposure monitoring.

25. **How would you combine Data Fabric and Data Mesh in a large bank?**
    * **Explanation:** Use **Data Mesh** as the organizational operating model (domain teams owning Data Products) and **Data Fabric** as the intelligent technical foundation (automated metadata discovery, semantic knowledge graph, cross-domain virtualization, and policy-as-code enforcement).

---

## 6. Master Data Management (MDM)

1. **What is Master Data Management?**
   * **Explanation:** MDM is the technology-enabled discipline in which Business and IT work together to ensure the uniformity, accuracy, stewardship, semantic consistency, and accountability of the enterprise's official shared master data assets.

2. **What are the different types of master data?**
   * **Explanation:** In Banking/NBFCs: (1) **Party/Customer** (Retail individuals, Corporates, Co-borrowers, Guarantors); (2) **Account/Agreement** (Savings, Current, Loan, Card accounts); (3) **Product** (Loan schemes, interest rate templates, deposit products); (4) **Location/Organization** (Branches, ATMs, Cost Centers, Legal Entities); (5) **Employee/Agent** (Relationship Managers, DSAs, Collection Agents).

3. **Explain Customer, Product, Account, Supplier and Reference Data.**
   * **Explanation:** *Customer* identifies who we do business with; *Product* defines what financial instruments we offer; *Account* represents the contractual relationship binding Customer and Product; *Supplier/Vendor* tracks third-party service providers/fintechs; *Reference Data* provides standardized classification codes (ISO Currency, RBI Sector Codes, NPA Asset Classes).

4. **What is the difference between Master Data and Transactional Data?**
   * **Explanation:** **Master Data** represents core business nouns (`Customer Rahul Sharma`, `Home Loan Product`), is relatively static/slowly changing, and has low volume. **Transactional Data** represents business events (`EMI Payment of ₹45,000 on 05-Nov-2026`), is immutable, and has massive volume.

5. **What is a Golden Record?**
   * **Explanation:** The single, authoritative, deduplicated, and most accurate version of a master data entity (e.g., a Customer) synthesized from multiple conflicting source systems and assigned an enterprise **Unique Customer Identification Code (UCIC)**.

6. **What is a Single Customer View?**
   * **Explanation:** Synonymous with the Golden Customer Record—a consolidated, deduplicated profile proving that `Cust_101` in CBS, `Bor_509` in LMS, and `Card_882` in VisionPLUS belong to the exact same individual.

7. **What is a Customer 360-degree view?**
   * **Explanation:** The **Single Customer View (Golden Record)** enriched with all **transactional history, product holdings, balances, credit bureau scores, risk ratings, complaints, and digital interactions** to power hyper-personalized service, underwriting, and collections.

8. **What is Entity Resolution?**
   * **Explanation:** The algorithmic process of identifying, linking, and disambiguating records across disparate data sources that refer to the same real-world entity (person or organization) despite variations in spelling, formatting, or missing identifiers.

9. **What is data matching and merging?**
   * **Explanation:** **Matching** compares records using deterministic and probabilistic rules to calculate similarity scores and group candidate duplicates. **Merging** consolidates matched records into a single Golden Record using survivorship rules while preserving source lineage cross-references (XREF).

10. **What are survivorship rules?**
    * **Explanation:** Business rules dictating which source system's attribute value "wins" and survives into the Golden Record when matched sources conflict (e.g., *Source Trust Rank*, *Most Recent Update Timestamp*, *Most Complete/Longest String*).

11. **What is the difference between deterministic and probabilistic matching?**
    * **Explanation:**
      * **Deterministic Matching:** Requires an exact match on unique, high-confidence identifiers (`PAN`, `CKYC_ID`, `Passport_No`). Zero ambiguity, low false positives, but misses records with typos or missing IDs.
      * **Probabilistic Matching:** Uses fuzzy string algorithms (Jaro-Winkler, Soundex) and weighted scoring across multiple attributes (`Name` + `DOB` + `Mobile` + `PIN Code`) to detect matches despite typographical variations.

12. **What is the difference between MDM and Data Warehouse?**
    * **Explanation:** **MDM** is an *operational/analytical master hub* focused on cleansing, deduplicating, and synchronizing core entities (`Customer`, `Product`) back to operational and analytical systems. A **Data Warehouse/Lakehouse** is an *analytical store* focused on aggregating historical transactional metrics for BI and reporting.

13. **What is the difference between MDM and Reference Data Management?**
    * **Explanation:** **MDM** manages complex, multi-attribute, evolving entities (`Customer` with hierarchies and fuzzy matching). **Reference Data Management (RDM)** manages standardized lookup tables, code sets, and cross-walks (`RBI Occupation Codes`, `State Codes`, `NPA Categories`) with strict version control.

14. **Explain the different MDM architectural styles: Registry, Consolidation, Coexistence and Centralized.**
    * **Explanation:**
      * **Registry:** Stores only source IDs and the enterprise `UCIC` cross-reference; attributes stay in source systems. Lightweight, read-only, non-intrusive.
      * **Consolidation:** Extracts records from sources into MDM to build a Golden Record solely for **downstream analytical/regulatory reporting** (no write-back to sources).
      * **Coexistence:** Golden Record is maintained in MDM and **bidirectionally synchronized** with operational sources (CBS, CRM, LOS). *Most common in mature banks.*
      * **Centralized (Transactional):** MDM is the single authoring system of record where all master data is created first and pushed downstream.

15. **How do you design an enterprise MDM solution?**
    * **Explanation:** (1) Define canonical entity & relationship model (`Party`, `Account`, `Address`, `Identifier`); (2) Standardize/cleanse inputs (address standardization, phone formatting); (3) Configure tiered deterministic + probabilistic match rules; (4) Define attribute-level survivorship rules; (5) Configure Steward suspect-merge UI queues; (6) Expose real-time APIs and Kafka events.

16. **How do you define customer matching rules?**
    * **Explanation:** Use a **Multi-Pass Funnel**:
      * *Pass 1 (Exact Hard ID):* Exact `PAN` OR Exact `CKYC_ID` $\rightarrow$ Auto-Merge.
      * *Pass 2 (Composite Fuzzy):* Fuzzy `Full_Name` ($\ge 88\%$) + Exact `DOB` + Exact `Mobile` $\rightarrow$ Auto-Merge.
      * *Pass 3 (Suspect Review):* Fuzzy `Full_Name` ($\ge 82\%$) + Exact `DOB` + Fuzzy `Address` ($\ge 80\%$) $\rightarrow$ Route to Data Steward Queue.

17. **How do you establish golden record survivorship rules?**
    * **Explanation:** Define attribute-by-attribute survivorship in Collibra with Business Owner sign-off:
      * `Legal_Name`, `DOB`, `KYC_Status` $\rightarrow$ **Source Priority** (CBS/CKYC verified wins over CRM/LOS lead).
      * `Mobile_Number`, `Email_ID` $\rightarrow$ **Most Recent Verified Timestamp** (with OTP verification flag).
      * `Mailing_Address` $\rightarrow$ **Most Recent KYC-Verified Address**.

18. **How do you handle duplicate customer records?**
    * **Explanation:** High-confidence duplicates auto-merge into a single `UCIC` while preserving old source IDs in the XREF table (preventing broken downstream foreign keys). Medium-confidence "suspects" enter a Collibra/MDM Steward workflow for manual verification; false merges can be **unmerged** cleanly using audit history.

19. **How do you manage master data synchronization across applications?**
    * **Explanation:** Use **Hybrid Sync**: Synchronous REST APIs (`SearchBeforeCreate` during LOS onboarding) to prevent duplicate creation at entry, paired with asynchronous **Kafka Event Publishing** (`CustomerGoldenRecordUpdated`) so CBS, CRM, and Lakehouse stay synchronized in near-real-time.

20. **What is the role of hierarchy management in MDM?**
    * **Explanation:** Models complex multi-level relationships critical for banking risk and sales: (1) **Corporate Legal Hierarchies** (Ultimate Parent $\rightarrow$ Subsidiary $\rightarrow$ Joint Venture) for RBI Large Exposure Limits; (2) **Household/Family Hierarchies** for Wealth Management; (3) **Branch/Region/Zone Hierarchies** for MIS reporting.

21. **How do you manage slowly changing master data?**
    * **Explanation:** Maintain **SCD Type 2 (Slowly Changing Dimension)** history (`effective_from_date`, `effective_to_date`, `is_current_flag`) in the MDM history store and Lakehouse so regulators and risk models can reconstruct a customer's exact risk rating, address, or corporate parent on any historical date.

22. **How do you manage master data quality?**
    * **Explanation:** Run pre-MDM standardization (parsing names, validating PAN regex, standardizing PIN codes against India Post directory), enforce mandatory CDE checks prior to Golden Record publication, and monitor duplicate creation rates daily.

23. **How do you integrate MDM with Core Banking and CRM systems?**
    * **Explanation:** Embed real-time MDM API calls into CRM/LOS onboarding screens (`SearchBeforeCreate`), ingest CBS EOD/CDC customer changes into MDM, and push updated Golden Records (`UCIC`, merged KYC fields) back to CRM and CBS via API/ESB adapters.

24. **A customer has three different customer IDs across Savings Account, Credit Card and Loan Management systems. How would you create a Golden Customer Record?**
    * **Explanation:**
      ```text
      [CBS: CIF_101 (PAN: ABCDE1234F)] ----+
      [Cards: CRD_992 (PAN: ABCDE1234F)] --+--> [MDM Match & Merge Engine] --> [Golden UCIC: 90000001]
      [LMS: LON_554 (CKYC + Mobile)] ------+        (XREF stores all 3 IDs)
      ```
      Ingest all three profiles into MDM $\rightarrow$ Match deterministically via `PAN` and probabilistically via `Name+DOB+Mobile` $\rightarrow$ Apply survivorship rules (CBS wins for KYC fields, Cards wins for latest email) $\rightarrow$ Mint `UCIC: 90000001` and link all three IDs in the XREF table.

25. **How would you implement Customer MDM across Core Banking, CRM, LOS, LMS and Collections?**
    * **Explanation:** Deploy **Coexistence MDM**: (1) Initial bulk load and historical deduplication across all 5 systems to backfill `UCIC`; (2) Real-time `SearchBeforeCreate` API integrated into CRM and LOS; (3) Event-driven sync pushing updated contact details and `UCIC` links to LMS and Collections so collection agents see total customer exposure across all loans before calling.

26. **How would you handle joint account holders, co-borrowers and guarantors?**
    * **Explanation:** Never embed co-borrowers as flat columns inside the primary customer record. Model every individual as a distinct `Party` with their own `UCIC`, and link them to the `Loan/Account` via a **Party-Account Role Bridge Entity** (`Role_Type: Primary_Applicant, Co_Borrower, Guarantor, Mandate_Holder`).

27. **How would you establish customer identity matching using PAN, Aadhaar references, mobile number and other identifiers?**
    * **Explanation:**
      * **PAN & CKYC ID:** Primary deterministic match keys (normalized uppercase, trimmed).
      * **Aadhaar:** Never store raw Aadhaar in MDM/Lakehouse per UIDAI/RBI regulations; match using the **Aadhaar Data Vault Reference Token** or last-4 digits combined with Name+DOB+PIN.
      * **Mobile Number:** Use *only* as a supporting probabilistic attribute (combined with Name + DOB), never as a standalone auto-merge key, because family members frequently share mobile numbers.

28. **How would you manage changes in customer KYC information across systems?**
    * **Explanation:** Designate the **KYC/Onboarding Workflow** as the trusted source for KYC updates. When a customer updates their address or re-KYC in CBS/Digital App with OVD proof, MDM validates the change, updates the Golden Record, increments version history, and publishes a `CustomerKYCUpdated` event to CRM, LMS, and Cards.

29. **How would you integrate MDM with CKYC and credit bureau data?**
    * **Explanation:** During onboarding, LOS/MDM queries the **CKYC Registry** using PAN/Aadhaar token to auto-populate verified KYC attributes into the Golden Record. Store the `CKYC_Number` as a top-tier deterministic match key in MDM, and link credit bureau (`CIBIL/Experian`) subject IDs to `UCIC` for unified portfolio monitoring.

30. **How would you ensure that customer deduplication does not incorrectly merge two different individuals?**
    * **Explanation:** Guard against **False Positives (Over-Merging)**—which cause severe privacy breaches in banking—by: (1) Prohibiting auto-merge on non-unique attributes alone (e.g., identical Father/Son names at the same address); (2) Adding **Negative/Exclusion Rules** (e.g., *Never merge if two records have different valid PAN numbers or DOBs differing by >1 year*); (3) Routing borderline scores ($75\text{--}89\%$) to human Data Stewards.

31. **How would you implement Account and Product MDM?**
    * **Explanation:**
      * **Product MDM:** Centralized Product Catalog defining canonical product codes, interest calculation methods, fees, and regulatory classifications mapped to CBS, LOS, LMS, and GL.
      * **Account MDM:** Maintains canonical `Account_ID` cross-references linking `Party (UCIC)` $\leftrightarrow$ `Product` $\leftrightarrow$ `Servicing System` for unified statementing and exposure roll-up.

32. **How would you govern customer hierarchies for corporate banking and group lending?**
    * **Explanation:** Model multi-tier **Legal Entity & Economic Group Hierarchies** in MDM using Corporate CIN, GSTIN, LEI (Legal Entity Identifier), and Promoter PANs. Govern via Corporate Credit Data Stewards to compute total **Borrower Group Exposure** automatically per RBI Large Exposures Framework limits.

33. **How would you measure MDM effectiveness?**
    * **Explanation:** Track: (1) Duplicate creation rate ($<0.2\%$); (2) Auto-match vs. Steward manual review ratio ($>90\%$ automated); (3) False-merge unmerge rate ($<0.01\%$); (4) Cross-sell conversion lift and onboarding time reduction from CKYC/MDM pre-fill.

---

## 7. Data Lineage

1. **What is Data Lineage?**
   * **Explanation:** Data Lineage is the end-to-end visual and metadata map tracing data's origin, movement, transformations, and dependencies across systems from point of creation to final consumption in reports or models.

2. **What are the different types of data lineage?**
   * **Explanation:** (1) **Business Lineage** (conceptual flow across business processes/reports); (2) **Technical Lineage** (table- and column-level ETL/SQL transformation logic); (3) **Operational Lineage** (execution timestamps, job run IDs, row counts, and load status).

3. **Explain Business Lineage, Technical Lineage and Operational Lineage.**
   * **Explanation:** *Business Lineage* tells an RBI auditor: *"NPA balance comes from LMS Loan Master via the Risk Mart."* *Technical Lineage* tells an engineer: *"Column `gold_risk.npa_amt` is derived via `SUM(lms.prin_os)` filtered by `lms.dpd > 90`."* *Operational Lineage* proves: *"Job #4412 executed on 31-Oct-2026 at 02:15 AM and processed 1.42M rows with zero errors."*

4. **What is end-to-end data lineage?**
   * **Explanation:** Unbroken traceability spanning the entire lifecycle: **Source OLTP Application $\rightarrow$ Ingestion/CDC $\rightarrow$ MDM/Silver Integration $\rightarrow$ Gold Analytical/Risk Marts $\rightarrow$ Regulatory Return / BI Dashboard**.

5. **What is column-level lineage?**
   * **Explanation:** Granular lineage mapping exact attribute-to-attribute transformations (including expressions, joins, filters, and aggregations) rather than merely showing coarse table-to-table arrows.

6. **What is source-to-target mapping (STTM)?**
   * **Explanation:** A detailed specification artifact (traditionally Excel, now generated/ingested into Collibra/Purview) documenting source table/column, target table/column, data type conversions, business transformation rules, and filter conditions.

7. **What is the difference between data lineage and data traceability?**
   * **Explanation:** **Data Lineage** maps the *structural/architectural flow and transformation logic* of datasets. **Data Traceability** tracks *specific data instances/records* across lifecycle states and audit logs for compliance verification.

8. **What is impact analysis?**
   * **Explanation:** Forward-looking traversal of the lineage graph from an upstream source column/table to identify every downstream pipeline, data product, risk model, and regulatory report that will be affected by a proposed schema or business-rule change.

9. **What is data provenance?**
   * **Explanation:** The verifiable historical origin, authenticity, and chain of custody of a data asset—proving it came from an authoritative system and was not tampered with.

10. **Why is lineage important for regulatory reporting?**
    * **Explanation:** Under **BCBS 239** and **RBI inspection norms**, banks must prove the accuracy, completeness, and auditability of reported numbers (CRAR, LCR, NPA). Automated lineage eliminates manual "black-box" spreadsheets and cuts audit response times from weeks to minutes.

11. **How do you implement end-to-end data lineage?**
    * **Explanation:** Combine (1) Native catalog scanners (Purview scanning ADF, Databricks, Power BI); (2) OpenLineage event instrumentation on Spark/Airflow/dbt pipelines; (3) Automated SQL/ETL parsers (Manta/Collibra Lineage) for legacy databases; and (4) Business-level linking in Collibra connecting technical columns to regulatory report cells.

12. **How do you capture lineage across multiple source systems?**
    * **Explanation:** Register all source RDBMS, mainframes, and file interfaces in Purview/Collibra, harvest their physical schemas, and link them to ingestion pipelines via metadata-driven control tables or OpenLineage APIs.

13. **How do you capture lineage across ETL, ELT and API pipelines?**
    * **Explanation:** *ETL/ELT (ADF, Informatica, dbt, Databricks):* Harvest via native Purview/Collibra connectors and SQL AST parsing. *APIs/Streaming (Kafka, Microservices):* Emit standardized **OpenLineage** JSON events from producers/consumers into the metadata catalog.

14. **How do you implement column-level lineage?**
    * **Explanation:** Enable column-level lineage extraction in Databricks Unity Catalog / Purview / Collibra SQL Lineage, which parses SQL `SELECT`, `JOIN`, `CASE WHEN`, and `GROUP BY` expressions into column-level directed acyclic graphs (DAGs).

15. **How do you capture lineage for data transformations?**
    * **Explanation:** Parse SQL queries, Spark logical plans (via Spline/OpenLineage), and dbt manifest files so the exact transformation formula (`CASE WHEN dpd > 90 THEN 'NPA' ELSE 'STD' END`) is stored as an inspectable edge attribute between source and target columns.

16. **What are the challenges of automated lineage discovery?**
    * **Explanation:** (1) Dynamic SQL constructed at runtime; (2) Legacy proprietary stored procedures/mainframe COBOL; (3) Custom Python/Pandas scripts lacking OpenLineage instrumentation; (4) Broken links across file drops (SFTP) or manual Excel steps.

17. **How do you handle lineage for stored procedures and complex SQL?**
    * **Explanation:** Deploy specialized **Automated SQL Lineage Parsers** (e.g., Collibra Data Lineage / Manta / Octopai) capable of static code analysis across complex Oracle PL/SQL, T-SQL, and Teradata stored procedures, supplemented by targeted manual STTM stitching for black-box legacy binaries.

18. **How do you validate lineage accuracy?**
    * **Explanation:** Perform **Lineage Certification**: compare auto-discovered graphs against documented STTMs for Tier-1 regulatory reports, trace sample canary accounts end-to-end to verify values match transformation logic, and require Technical Steward sign-off.

19. **How do you integrate lineage with a Data Catalog?**
    * **Explanation:** Ingest technical lineage into Purview/Collibra and stitch physical columns to **Business Glossary Terms** and **Regulatory Report Assets**, enabling users to toggle seamlessly between Business Lineage (for auditors) and Technical Column Lineage (for engineers).

20. **How do you perform impact analysis before changing a source field?**
    * **Explanation:** Query the downstream lineage graph in Purview/Collibra for the target source column $\rightarrow$ export list of all affected Silver/Gold tables, ML features, and RBI reports $\rightarrow$ notify respective Data Owners via automated workflow before approving the change request.

21. **RBI asks a bank to demonstrate the lineage of its Capital Adequacy Ratio (CRAR). How would you respond?**
    * **Explanation:** Open the certified `CRAR` report asset in Collibra/Purview and walk examiners live through:
      ```text
      [CBS Balances + Collateral Haircuts + Basel Risk Weights] -> [Lakehouse Silver Exposure] -> [Gold Basel RWA Engine] + [ERP Tier 1/2 Capital] -> [RBI Schedule RC-A CRAR]
      ```
      Show exact SQL transformation logic, business definitions, latest DQ pass rates ($>99.9\%$), and GL reconciliation sign-off.

22. **How would you establish lineage for NPA reporting?**
    * **Explanation:** Trace `First_Unpaid_EMI_Date`, `DPD_Count`, `Restructuring_Flag`, and `Security_Value` from LMS $\rightarrow$ CDC ingestion $\rightarrow$ Silver Loan Snapshot $\rightarrow$ Gold IRAC Asset Classification Engine $\rightarrow$ Provisioning Calculation $\rightarrow$ RBI NPA Returns, capturing operational run IDs for each month-end close.

23. **How would you trace a loan outstanding figure from LMS to the regulatory reporting platform?**
    * **Explanation:** Use column-level lineage in Purview/Collibra tracing `lms.loan_acct.prin_os_amt` $\rightarrow$ `silver.loan_daily_pos.principal_outstanding` (currency conversion & GL reconciliation check) $\rightarrow$ `gold.reg_exposure.funded_os_amt` $\rightarrow$ `rbi_adf_return_cell_402`.

24. **How would you establish lineage for customer exposure and credit risk metrics?**
    * **Explanation:** Stitch lineage across multiple product sources (CBS overdrafts, LMS term loans, Cards, Treasury derivatives) through the **MDM `UCIC` and Corporate Group Hierarchy** into the Gold Credit Risk Exposure aggregation mart.

25. **A source system changes the definition of an interest rate field. How would you identify downstream impacts?**
    * **Explanation:** Run a downstream lineage impact query on the interest rate column in Purview/Collibra to immediately pinpoint every downstream EIR (Effective Interest Rate) Ind-AS accounting calculation, ALM repricing bucket, Risk stress model, and customer statement template.

26. **How would you demonstrate end-to-end lineage for financial statements?**
    * **Explanation:** Connect operational sub-ledgers (CBS, LMS, Treasury) $\rightarrow$ Accounting Rules Engine / ERP General Ledger $\rightarrow$ Consolidation Mart $\rightarrow$ Balance Sheet / P&L line items in Collibra, backed by automated sub-ledger-to-GL reconciliation controls.

27. **How would you capture lineage across Core Banking, Data Warehouse, Risk Mart and regulatory reporting systems?**
    * **Explanation:** Deploy Purview SHIR to scan on-prem CBS/EDW, native Azure/Databricks scanners for the Cloud Lakehouse/Risk Mart, and Collibra Lineage connectors for the regulatory reporting layer—unifying all hops into a single end-to-end graph.

---

## 8. Metadata Management

1. **What is Metadata Management?**
   * **Explanation:** The end-to-end discipline of collecting, integrating, governing, and activating descriptive, structural, and operational information about data ("data about data") so humans and machines can discover, trust, and govern enterprise data assets.

2. **What are the different types of metadata?**
   * **Explanation:** (1) **Business Metadata** (meaning, definitions, owners, classifications); (2) **Technical Metadata** (schemas, data types, keys, ETL/SQL mappings, lineage); (3) **Operational Metadata** (job runtimes, row counts, freshness, DQ scores, access logs).

3. **Explain Business Metadata, Technical Metadata and Operational Metadata.**
   * **Explanation:** For table `gold_risk.npa_summary`: *Business Metadata* states `"Owned by CRO Office; represents 90+ DPD loans per RBI IRAC norms"`; *Technical Metadata* states `"Delta table, column npa_amt DECIMAL(18,2), derived from silver.loans"`; *Operational Metadata* states `"Refreshed daily at 04:10 AM, 99.98% DQ pass rate"`.

4. **What is Active Metadata?**
   * **Explanation:** Metadata that goes beyond passive catalog display—using continuous analytics and AI on metadata signals (lineage, DQ, usage logs) to automate governance actions (auto-masking PII, deprecating unused tables, alerting on SLA delays).

5. **What is a Metadata Repository?**
   * **Explanation:** The underlying graph/relational database storing all harvested business, technical, and operational metadata and their semantic relationships (e.g., Microsoft Purview Data Map + Collibra Repository).

6. **What is metadata harvesting?**
   * **Explanation:** The automated process of scanning databases, data lakes, ETL tools, and BI platforms via connectors/APIs to extract schemas, data profiles, and lineage into the central metadata repository.

7. **What is metadata classification?**
   * **Explanation:** Categorizing data assets and columns using standardized tags based on sensitivity, privacy, or domain (e.g., `Public`, `Internal`, `Confidential`, `Restricted_PII`, `Regulatory_CDE`).

8. **What is a Business Glossary?**
   * **Explanation:** The authoritative enterprise vocabulary of business terms, definitions, formulas, and owners—independent of physical IT systems.

9. **What is a Data Dictionary?**
   * **Explanation:** The technical catalog of physical database objects—tables, columns, data types, nullability, primary/foreign keys, and constraints within specific applications.

10. **What is the difference between a Business Glossary and a Data Dictionary?**
    * **Explanation:** A **Business Glossary** is *conceptual/business-facing* (*"What is Customer Exposure?"*), whereas a **Data Dictionary** is *physical/IT-facing* (*"Column `EXP_AMT FLOAT` in `RISK_DB.TBL_EXP`"*). Linking them bridges the Business-IT divide.

11. **How do you establish enterprise metadata management?**
    * **Explanation:** Define a canonical **Enterprise Metamodel** $\rightarrow$ Deploy automated scanners (Purview) for technical/operational metadata $\rightarrow$ Stand up Collibra for business glossary & stewardship workflows $\rightarrow$ Enforce mandatory metadata population in SDLC release gates.

12. **How do you automate metadata collection?**
    * **Explanation:** Schedule recurring automated scans in Purview/Collibra across databases, ADLS/S3, Databricks, ADF, and Power BI, supplemented by CI/CD webhooks and OpenLineage emitters for real-time updates.

13. **How do you integrate metadata from multiple databases?**
    * **Explanation:** Use standardized native connectors (JDBC/ODBC, cloud APIs) in Purview/Collibra that normalize heterogeneous catalog schemas (Oracle, SQL Server, PostgreSQL, Snowflake, Delta) into a unified metamodel.

14. **How do you establish relationships between technical and business metadata?**
    * **Explanation:** Use AI-assisted glossary term matching in Collibra/Purview to suggest mappings between physical columns and business terms, followed by a Steward certification workflow that locks the `Column [represents] Business Term` relation.

15. **How do you govern metadata changes?**
    * **Explanation:** Route edits to approved Business Glossary terms, CDE definitions, and classification tags through BPMN approval workflows in Collibra requiring Business Steward and Data Owner sign-off before publication.

16. **How do you manage metadata versioning?**
    * **Explanation:** Maintain temporal version histories (`v1.0`, `v1.1`, `effective_dates`) in Collibra/Git for glossary definitions, regulatory formulas, and schema contracts so historical RBI returns can be audited against the exact rules active at that time.

17. **How do you implement metadata standards across business domains?**
    * **Explanation:** Publish a mandatory **Enterprise Metadata Standard** specifying required attributes for every Tier-1 asset (Business Name, Plain-English Description, Data Owner, Technical Steward, Sensitivity Classification, CDE Flag, Refresh SLA).

18. **How do you integrate metadata management with lineage and data quality?**
    * **Explanation:** Enrich catalog assets with live **Operational & DQ Metadata**—displaying current DQ scores and end-to-end lineage directly inside the asset's catalog profile so analysts immediately see whether a dataset is trustworthy before querying it.

19. **How would you measure metadata completeness?**
    * **Explanation:** Track a **Metadata Completeness Score** across Tier-1 assets: `% of critical tables/columns populated with Business Description + Owner + Steward + Sensitivity Tag + Glossary Link` (target $>95\%$).

20. **What are the challenges in managing metadata across hybrid cloud environments?**
    * **Explanation:** Network/firewall barriers scanning on-prem legacy systems (solved via Purview SHIR), inconsistent metadata formats across legacy mainframes vs. modern cloud engines, and synchronizing changes between technical catalogs and business governance tools.

21. **How would you establish a metadata repository covering Core Banking, CRM, LOS, LMS and Finance?**
    * **Explanation:** Deploy Purview SHIR inside the on-prem network to scan CBS, LOS, LMS, and ERP schemas; use cloud connectors for CRM; ingest all technical schemas into Purview Data Map; and sync Tier-1 tables into Collibra mapped to domain Business Glossaries.

22. **How would you capture business definitions for customer exposure, outstanding balance and NPA?**
    * **Explanation:** Convene Risk, Finance, and Lending Stewards to draft formal glossary definitions in Collibra specifying inclusions/exclusions (e.g., accrued interest, off-balance-sheet limits, 90-day DPD threshold per RBI master circular), route for CRO/CFO sign-off, and link to physical Gold columns.

23. **How would metadata help identify sensitive customer information?**
    * **Explanation:** Automated classifiers scan column names and data patterns across all databases, tagging `PAN`, `Aadhaar`, `Mobile`, and `Account_Number` with `PII_Restricted` metadata—creating an enterprise PII heat map for DPDP Act compliance and automated masking.

24. **How would you use metadata to support RBI audits?**
    * **Explanation:** Provide examiners instant self-service access to Collibra/Purview showing documented regulatory CDE definitions, approved Data Owners, automated column-level lineage, historical DQ pass logs, and audit trails of issue remediations.

25. **How would you implement metadata management across different banking applications?**
    * **Explanation:** Onboard applications in prioritized waves (Tier 1: Core/Lending/Finance/Risk; Tier 2: Cards/Payments/Treasury; Tier 3: Ancillary), enforcing mandatory metadata registration as a gate in the bank's Enterprise Architecture Review Board (ARB) process.

26. **How would you maintain consistency in definitions of financial and regulatory metrics?**
    * **Explanation:** Establish a single **Enterprise Financial & Regulatory Glossary** in Collibra with strict change control—prohibiting local BI teams from creating duplicate/shadow KPIs and binding Power BI semantic models directly to certified glossary metrics.

---

## 9. Data Stewardship

1. **What is Data Stewardship?**
   * **Explanation:** The operational practice of executing data governance policies day-to-day—ensuring data assets are accurately defined, documented, profiled, cleansed, and protected on behalf of the Data Owner.

2. **What is the difference between Data Owner, Data Steward and Data Custodian?**
   * **Explanation:**
     * **Data Owner (Accountable Executive):** Approves definitions, quality thresholds, and access policies.
     * **Data Steward (Responsible SME):** Curates metadata/glossary, defines DQ rules, investigates defects, and coordinates fixes.
     * **Data Custodian (IT Execution):** Builds pipelines, manages databases, implements security/masking, and executes technical fixes.

3. **What are the responsibilities of a Business Data Steward?**
   * **Explanation:** Authoring business glossary definitions, identifying CDEs, defining business DQ rules and acceptable thresholds, triaging business-impacting data defects, and reviewing access requests for their domain.

4. **What is the role of a Technical Data Steward?**
   * **Explanation:** Mapping physical tables/columns to business glossary terms, coding automated DQ checks, maintaining technical lineage, performing root-cause analysis on pipeline/schema defects, and coordinating source/ETL fixes.

5. **What is a Data Stewardship Operating Model?**
   * **Explanation:** The structured framework defining steward types (Domain, Business, Technical, Project), reporting lines, time allocation (typically 15–25% capacity for embedded SMEs), escalation paths, and Collibra workflows.

6. **What is the relationship between Data Stewardship and Data Governance?**
   * **Explanation:** Data Governance sets the **strategy, policies, and decision rights**; Data Stewardship is the **hands-on execution arm** that turns governance policies into daily operational reality.

7. **What are Data Stewardship KPIs?**
   * **Explanation:** (1) % of domain CDEs with approved glossary definitions and DQ rules; (2) Average SLA turnaround time to triage/resolve data quality tickets; (3) % of domain assets certified in the catalog; (4) Reduction in recurring source defects.

8. **What is a Data Issue Management Process?**
   * **Explanation:** Standardized closed-loop workflow: **Log Issue $\rightarrow$ Triage & Prioritize (P1–P4) $\rightarrow$ Root Cause Analysis $\rightarrow$ Remediate (Source Fix + Historical Backfill) $\rightarrow$ Validate & Owner Sign-Off $\rightarrow$ Close**.

9. **How do you identify and appoint Data Stewards?**
   * **Explanation:** Do not hire external theorists; look for the **"go-to" operational SMEs** in Risk, Finance, Lending Ops, and IT whom colleagues already call when report numbers look wrong. Have Domain Owners formally nominate them into the Collibra RACI matrix.

10. **How do you define Data Stewardship responsibilities?**
    * **Explanation:** Publish a clear **Stewardship Charter & RACI Matrix** distinguishing Business Steward duties (definitions, rules, approvals) from Technical Steward duties (mapping, SQL checks, lineage) so there is zero ambiguity or overlap.

11. **How do you establish stewardship workflows?**
    * **Explanation:** Automate workflows inside **Collibra** (Glossary Term Approval, CDE Onboarding, Data Quality Issue Remediation, Access Request Approval) with built-in SLA timers, email/Teams notifications, and automatic escalations.

12. **How do you handle data quality issues raised by business teams?**
    * **Explanation:** Route submissions through a standardized Collibra intake form $\rightarrow$ Business Steward validates business impact and assigns severity $\rightarrow$ Technical Steward traces lineage to pinpoint root cause (source vs. ETL) $\rightarrow$ Fix deployed and verified before closing ticket.

13. **How do you resolve conflicts between Data Owners and Data Stewards?**
    * **Explanation:** Stewards recommend solutions based on SME analysis, while the **Data Owner holds final decision accountability** within their domain. If a Steward flags a regulatory compliance breach that an Owner resists fixing, the Steward escalates to the **Data Governance Office / CRO**.

14. **How do you measure Data Steward effectiveness?**
    * **Explanation:** Track domain DQ score improvements, SLA compliance on issue resolution, glossary/metadata certification completeness, and business user satisfaction scores.

15. **How would you implement a federated Data Stewardship model?**
    * **Explanation:** Embed Business and Technical Stewards inside each functional domain (Retail, Corporate, Cards, Risk, Finance) coordinated by a central **Stewardship Community of Practice** led by the DGO to share best practices and align cross-domain dependencies.

16. **How do you drive accountability without direct reporting authority?**
    * **Explanation:** (1) Embed stewardship KPIs into annual performance appraisals co-signed by Business Heads; (2) Publish transparent monthly **Domain DQ & Governance Scorecards** to the C-suite; (3) Make stewardship sign-off a mandatory gate for launching new products/reports.

17. **Who should own Customer Master Data in a bank?**
    * **Explanation:** **Head of Retail / Customer Operations** (for retail individuals) and **Head of Corporate Banking Coverage** (for corporate entities), governed jointly through the Customer MDM Council.

18. **Who should be responsible for Loan Account data quality?**
    * **Explanation:** **Lending Operations Head** owns origination and servicing attributes (Sanction Date, Tenure, Collateral), while the **Financial Controller** owns accounting balances (Principal, Interest Accrued, GL reconciliation).

19. **How would you establish Data Stewardship across Risk, Finance, Operations and Compliance?**
    * **Explanation:** Appoint dedicated functional Stewards in each of the four pillars and link them in a **Cross-Functional Regulatory Stewardship Pod** that meets bi-weekly to align CDEs, reconcile numbers, and prepare for RBI inspections.

20. **A Data Steward identifies incorrect customer PAN information. What process should follow?**
    * **Explanation:** Log P2 DQ incident in Collibra $\rightarrow$ Quarantine affected record from regulatory/bureau feeds $\rightarrow$ Verify authentic PAN against CKYC/NSDL API and physical OVD scan $\rightarrow$ Trigger source update in CBS/LOS $\rightarrow$ Confirm propagation to MDM and Lakehouse $\rightarrow$ Document audit trail and close.

21. **How would you manage stewardship for regulatory reporting data?**
    * **Explanation:** Assign specialized **Regulatory Stewards** within Finance and Risk who review every RBI circular update, update regulatory CDE mappings in Collibra, verify pre-submission DQ gates, and co-sign final submission packages.

22. **How would you resolve ownership conflicts between business and IT teams?**
    * **Explanation:** Reiterate the core governance boundary: **Business owns the data (meaning, rules, quality); IT owns the systems/pipelines (custodianship).** Escalate persistent deadlocks to the CDO and CIO at the Data Governance Council.

---

## 10. Data Quality Management

1. **What is Data Quality Management?**
   * **Explanation:** The continuous lifecycle of profiling, defining rules, monitoring, cleansing, and preventing data defects so enterprise data remains fit for its intended operational, analytical, and regulatory purposes.

2. **What are the six commonly used data quality dimensions?**
   * **Explanation:** (1) Accuracy, (2) Completeness, (3) Consistency, (4) Validity, (5) Uniqueness, and (6) Timeliness.

3. **Explain Accuracy, Completeness, Consistency, Validity, Uniqueness and Timeliness.**
   * **Explanation & Banking Examples:**
     * **Accuracy:** Reflects real-world truth (*Customer DOB matches verified PAN/Passport*).
     * **Completeness:** Required fields are non-null (*100% of active borrowers have PAN or Form 60*).
     * **Consistency:** Matches across systems (*LMS Principal Outstanding equals ERP General Ledger*).
     * **Validity:** Conforms to format/domain rules (*Interest rate between* $0\%$ *and* $36\%$*; valid ISO currency*).
     * **Uniqueness:** Zero unintended duplicates (*One active UCIC per individual*).
     * **Timeliness:** Available within SLA (*EOD CBS batch loaded into Risk Mart by 05:30 AM IST*).

4. **What is a Data Quality Rule?**
   * **Explanation:** A specific, executable business or technical assertion applied to a column or table (e.g., `IF Account_Status = 'ACTIVE' THEN PAN IS NOT NULL AND REGEXP_LIKE(PAN, '^[A-Z]{5}[0-9]{4}[A-Z]$')`).

5. **What is a Data Quality Score?**
   * **Explanation:** A quantified metric ($0\text{--}100\%$) representing the pass rate of executed DQ rules across a dataset, CDE, or domain, typically weighted by rule criticality.

6. **What is Data Profiling?**
   * **Explanation:** Statistical discovery and assessment of source data (null counts, distinct values, min/max distributions, regex pattern frequencies) performed prior to ingestion or rule design to uncover hidden anomalies.

7. **What is Data Cleansing?**
   * **Explanation:** Detecting and correcting or standardizing corrupt, incomplete, or improperly formatted records (e.g., standardizing state names to ISO codes, trimming whitespace, enriching missing PIN codes).

8. **What is Data Reconciliation?**
   * **Explanation:** Cross-system verification comparing record counts, hash totals, and financial balances (`SUM(Principal_OS)`) between source systems, staging layers, and target regulatory reports to prove zero data loss or distortion.

9. **What is a Data Quality Threshold?**
   * **Explanation:** The minimum acceptable DQ score boundary separating Green (Pass), Amber (Warning), and Red (Critical Breach—blocks downstream pipeline/report). Example: Regulatory CDEs require $\ge 99.8\%$ pass rate.

10. **What is the difference between preventive and detective data quality controls?**
    * **Explanation:** **Preventive Controls (Shift-Left)** block bad data at the point of entry (UI input masks, mandatory fields, API schema validation). **Detective Controls** identify defects after data has been stored or ingested (nightly DQ batch rules, GL reconciliations).

11. **How do you implement an enterprise data quality framework?**
    * **Explanation:** Prioritized 5-step execution: (1) Scope to Tier-1 CDEs; (2) Profile baseline data; (3) Define rules & thresholds with Business Stewards; (4) Automate rule execution in pipelines (Great Expectations / Soda / Purview DQ); (5) Integrate alerts with Collibra issue remediation workflows and scorecards.

12. **How do you identify Critical Data Elements?**
    * **Explanation:** Trace backward from RBI regulatory reports, financial statements, credit risk models, and KYC/AML obligations—selecting the 150–300 atomic attributes whose corruption creates material financial or compliance risk.

13. **How do you define data quality rules for each CDE?**
    * **Explanation:** Map each CDE against the 6 DQ dimensions with the Business Steward (e.g., for `PAN`: Completeness = Not Null; Validity = 10-char regex; Accuracy = NSDL API verified; Uniqueness = Unique per active retail UCIC).

14. **How do you calculate data quality scores?**
    * **Explanation:** Compute rule-level pass rate: $\text{PassRate} = \frac{\text{Valid Records}}{\text{Total Evaluated Records}} \times 100$, then aggregate to Domain/Executive level using criticality weights: $\text{Domain DQ Score} = \frac{\sum (W_i \times \text{PassRate}_i)}{\sum W_i}$.

15. **How do you implement data quality monitoring?**
    * **Explanation:** Embed automated DQ checks directly inside ETL/ELT DAGs (Databricks/ADF) at Silver and Gold boundaries so metrics are captured on every run and streamed to Collibra/Power BI dashboards.

16. **How do you establish data quality issue remediation workflows?**
    * **Explanation:** When a rule breaches its Red threshold, a webhook automatically opens a ticket in Collibra assigned to the domain Steward, logs sample failing keys (masked), tracks SLA timers, and requires verified source remediation before closure.

17. **How do you prioritize data quality issues?**
    * **Explanation:** Score by **Severity Matrix**: (1) Direct impact on RBI regulatory filing or financial misstatement (P1); (2) Customer/KYC/fraud impact (P2); (3) Internal management BI impact (P3).

18. **How do you implement data quality checks at source versus target?**
    * **Explanation:** Enforce **format, completeness, and referential integrity at Source/Ingestion (Bronze $\rightarrow$ Silver)** via Data Contracts, and enforce **cross-system business rules, aggregations, and GL reconciliations at Target (Silver $\rightarrow$ Gold)**.

19. **How do you establish data quality SLAs?**
    * **Explanation:** Co-sign SLAs between Data Producers and Consumers specifying minimum pass thresholds (e.g., $99.9\%$), pipeline freshness cut-offs (`05:30 AM`), and maximum defect remediation turnaround (`24 hours` for P1).

20. **How do you integrate data quality with Data Governance?**
    * **Explanation:** Link DQ rules directly to **Business Glossary Terms and CDEs** in Collibra so every asset displays live trust badges, and route threshold breaches into governed Stewardship workflows.

21. **How do you automate data quality monitoring?**
    * **Explanation:** Use declarative DQ-as-code frameworks (Soda Core, Great Expectations, Delta Live Tables Expectations) integrated into CI/CD and orchestrated via Airflow/ADF.

22. **How do you prevent recurring data quality issues?**
    * **Explanation:** Never stop at downstream ETL patching—conduct 5-Whys Root Cause Analysis and push **preventive validation controls upstream** into LOS/CBS UI forms and API gateways.

23. **Customer PAN is missing in 15% of customer records. How would you identify the root cause and remediate it?**
    * **Explanation:** Profile missing records segmented by `Account_Open_Date`, `Product_Type`, `Branch`, and `Channel` $\rightarrow$ isolate root cause (e.g., a legacy savings product or fintech partner API where PAN was optional) $\rightarrow$ patch API/UI to enforce mandatory PAN/Form 60 (preventive) $\rightarrow$ run batch CKYC/NSDL lookup to backfill valid records and launch customer re-KYC outreach.

24. **Loan outstanding amounts differ between Core Banking and the Data Warehouse. How would you investigate?**
    * **Explanation:** Check in sequence: (1) **Batch Cut-off Timing** (CBS EOD vs. ETL extraction timestamp); (2) **Scope Filters** (written-off, closed, or securitized pool accounts); (3) **Formula Differences** (principal-only vs. principal + accrued/penal interest); (4) **ETL Pipeline Drops/Duplicates** $\rightarrow$ implement automated daily control-total reconciliation gate.

25. **How would you define data quality rules for NPA classification?**
    * **Explanation:** Enforce rules on: (1) *Completeness:* `First_Unpaid_EMI_Date` and `DPD` non-null for all active loans; (2) *Validity:* `Asset_Class` $\in \{\text{STD, SUB, DBT, LOSS}\}$; (3) *Cross-Account Consistency (Borrower-wise NPA per RBI norms):* If one facility of a `UCIC` is $>90$ DPD, all other facilities of that same `UCIC` must be flagged NPA.

26. **How would you monitor data quality for regulatory reporting?**
    * **Explanation:** Implement **"Hard Stop" Pre-Submission Quality Gates**: automated checks validate 100% of regulatory CDEs, cross-schedule consistency, and GL control totals; any P1 failure halts report generation and alerts Regulatory Stewards immediately.

27. **How would you implement data quality controls for customer KYC?**
    * **Explanation:** Real-time API validation at onboarding against NSDL (PAN), UIDAI/Vault (Aadhaar), CKYC, and India Post PIN master, paired with nightly batch screening for expired OVDs and mandatory Beneficial Owner completeness for corporate accounts.

28. **How would you establish data quality for credit bureau submissions?**
    * **Explanation:** Run a **Pre-Bureau Scrub Pipeline** prior to monthly/weekly CIBIL/Experian/CRIF submission checking mandatory bureau segments (Name, DOB, ID, Account Status, DPD, Amount Overdue), reducing bureau rejection rates to $<0.1\%$.

29. **How would you identify and resolve duplicate customer records?**
    * **Explanation:** Run profiling using phonetic/fuzzy keys (`Soundex(Name) + DOB + PAN/Mobile`) to quantify duplicate clusters, feed into MDM deterministic/probabilistic match-merge rules, and route mid-confidence suspects to Data Stewards.

30. **How would you implement data quality checks for loan disbursement and repayment transactions?**
    * **Explanation:** Enforce idempotency keys (preventing duplicate transaction ingestion), validate `Disbursement_Amount <= Sanctioned_Amount`, verify `Transaction_Date` validity, and reconcile daily transaction sums against ERP General Ledger suspense/loan accounts.

31. **How would you establish a data quality scorecard for senior management?**
    * **Explanation:** Build a concise **Executive DQ Scorecard** in Collibra/Power BI displaying Domain-wise DQ Scores (Red/Amber/Green), Regulatory CDE compliance %, open P1/P2 defects with aging, and month-over-month trend lines.

32. **A regulatory report has incorrect figures due to poor source data. How would you establish accountability and prevent recurrence?**
    * **Explanation:** Trace lineage to pinpoint the originating source system $\rightarrow$ log formal finding against the **Originating Domain Data Owner** $\rightarrow$ mandate source-system preventive validation fix + automated pre-report DQ rule $\rightarrow$ track remediation to closure at the Data Governance Council.

---

## 11. Data Catalog

1. **What is an Enterprise Data Catalog?**
   * **Explanation:** A centralized, searchable inventory of an organization's data assets powered by metadata, enabling users to discover, understand, evaluate trust in, and request governed access to data.

2. **What are the key components of a Data Catalog?**
   * **Explanation:** (1) Automated Metadata Crawlers/Connectors; (2) Search & Discovery Engine; (3) Business Glossary & Semantic Links; (4) Data Lineage Visualizer; (5) Data Profiling & DQ Score Display; (6) Classification & PII Tagging; (7) Certification & Access Request Workflows.

3. **What is the difference between a Data Catalog and Business Glossary?**
   * **Explanation:** A **Business Glossary** defines *business concepts and terminology* (`Net Interest Margin`, `Gross NPA`). A **Data Catalog** inventories *all technical and analytical data assets* (tables, files, APIs, BI reports) and links them to Glossary terms, lineage, owners, and quality scores.

4. **What is data discovery?**
   * **Explanation:** The ability for analysts, data scientists, and auditors to search across the enterprise data estate using natural language or business terms, inspect sample schemas/lineage/trust badges, and find the right dataset without tribal knowledge.

5. **What is data classification?**
   * **Explanation:** Assigning standardized categorical labels to datasets and columns based on sensitivity, privacy, or regulatory criticality (e.g., `PII_Restricted`, `Confidential`, `Basel_CDE`).

6. **What is data tagging?**
   * **Explanation:** Attaching flexible key-value metadata labels (`Domain: Retail`, `Tier: Gold`, `Retention: 7_Years`) to catalog assets to improve search filtering, FinOps tracking, and automated policy enforcement.

7. **What is data certification?**
   * **Explanation:** A formal governance endorsement workflow where a Business Owner and Technical Steward verify that a dataset meets schema, lineage, and DQ standards—awarding a visible **"Certified / Gold"** trust badge.

8. **What is a trusted data asset?**
   * **Explanation:** A certified dataset with a named Data Owner, linked Business Glossary terms, documented end-to-end lineage, active DQ monitoring above threshold, and enforced privacy controls.

9. **How does a Data Catalog improve data discoverability?**
   * **Explanation:** Replaces scattered spreadsheets and tribal IT knowledge with a single Google-like search interface indexed by business terms, column names, descriptions, owners, and popularity rankings.

10. **What is the relationship between Data Catalog, Metadata Management and Data Lineage?**
    * **Explanation:** **Metadata Management** is the underlying discipline and repository; **Data Lineage** provides the transformation dependency graph; and the **Data Catalog** is the user-facing storefront unifying metadata, lineage, quality, and access workflows.

11. **How would you implement an enterprise Data Catalog?**
    * **Explanation:** Define collection/domain hierarchy $\rightarrow$ Configure automated Purview/Collibra scanners for Tier-1 sources $\rightarrow$ Import Business Glossary & CDEs $\rightarrow$ Enable AI classification & term mapping $\rightarrow$ Launch certification & access-request workflows $\rightarrow$ Drive adoption via analyst training.

12. **How do you onboard new data sources into the catalog?**
    * **Explanation:** Establish a standardized **Catalog Onboarding Checklist** integrated into SDLC: register source in Purview Collection $\rightarrow$ configure scan schedule $\rightarrow$ apply PII classifiers $\rightarrow$ assign Technical/Business Owners $\rightarrow$ link Tier-1 columns to Glossary.

13. **How do you establish data asset ownership?**
    * **Explanation:** Inherit domain ownership automatically from the Purview Collection / Collibra Domain hierarchy, requiring explicit Data Owner and Steward assignment before any asset can be promoted to `Certified` status.

14. **How do you integrate a Data Catalog with enterprise data platforms?**
    * **Explanation:** Integrate Purview/Collibra natively with Databricks Unity Catalog, Snowflake, ADLS Gen2, ADF, and Power BI so schemas, lineage, classification tags, and access approvals synchronize bi-directionally.

15. **How do you establish business glossary mappings?**
    * **Explanation:** Prioritize mapping **CDEs and Gold Analytical Mart columns** first using automated AI term-matching suggestions, followed by Business Steward verification rather than attempting to map raw Bronze staging columns.

16. **How do you automate data classification?**
    * **Explanation:** Configure automated pattern-matching and ML classifiers in Purview (`IN_PAN`, `IN_AADHAAR`, `Credit_Card`, `IBAN`, `Mobile`) to scan schemas and data samples continuously, tagging columns automatically upon ingestion.

17. **How do you implement data asset certification?**
    * **Explanation:** Configure a multi-stage Collibra workflow: *Candidate* $\rightarrow$ *Technical Steward Verification (Lineage & Schema)* $\rightarrow$ *Business Owner Approval (Glossary & DQ SLA)* $\rightarrow$ *Certified Badge Published*.

18. **How do you measure Data Catalog adoption?**
    * **Explanation:** Track Monthly Active Users (MAU), search-to-access-request conversion rate, % of Tier-1 datasets certified, and reduction in ad-hoc "where do I find this data?" IT support tickets.

19. **How do you prevent duplicate or inconsistent business definitions?**
    * **Explanation:** Configure Collibra's **Duplicate Term Detection** during glossary creation, restrict term publication to approved Domain Stewards, and deprecate uncertified shadow tables in search results.

20. **How do you establish a data discovery process for business users?**
    * **Explanation:** Train analysts to search by Business Term $\rightarrow$ filter by `Certification = Gold` $\rightarrow$ inspect business definition, lineage, and DQ score $\rightarrow$ click `"Request Access"` directly from the catalog asset page.

21. **How would you build a centralized data catalog for 100+ banking applications?**
    * **Explanation:** Execute a **3-Wave Prioritized Rollout**: Wave 1 (Core Banking, LOS, LMS, GL, Lakehouse Gold — 15 core systems covering 80% of regulatory/business value); Wave 2 (Cards, Payments, Treasury, Risk Engines — 35 systems); Wave 3 (Long-tail operational apps via automated metadata-driven onboarding).

22. **How would a Risk Analyst discover trusted customer exposure data?**
    * **Explanation:** Analyst searches `"Customer Credit Exposure"` in Collibra/Purview $\rightarrow$ selects the `Certified (Gold)` Exposure Data Product $\rightarrow$ verifies the CRO-approved definition and $99.9\%$ DQ score $\rightarrow$ submits an automated access request routed to the Risk Data Owner.

23. **How would you help Finance identify certified data assets for financial reporting?**
    * **Explanation:** Create a dedicated **Finance Certified Domain / Collection** in Collibra/Purview containing only GL-reconciled Gold datasets tagged with `Certified_For_Financial_Reporting`, hiding unverified Bronze/Silver tables from Finance BI users.

24. **How would you identify sensitive data across the enterprise?**
    * **Explanation:** Run enterprise-wide Purview automated scans with custom Indian banking regex/dictionary classifiers (`PAN`, `Aadhaar`, `CKYC`, `Account_No`, `Card_PAN`) to generate a real-time Sensitive Data Inventory across all databases and data lakes.

25. **How would you use a catalog to improve audit readiness?**
    * **Explanation:** Provide internal and RBI auditors read-only access to the catalog where they can independently inspect CDE definitions, ownership sign-offs, column lineage, classification tags, and DQ audit trails without manual IT preparation.

26. **How would you ensure that users access only approved and certified data?**
    * **Explanation:** Restrict general business/BI user RBAC permissions exclusively to the **Gold Certified Layer**, locking Bronze/Silver layers to Data Engineering service principals, and surfacing only certified assets by default in catalog search.

27. **How would you establish a catalog for customer, loan, account and transaction data?**
    * **Explanation:** Organize into four core Enterprise Domains in Collibra/Purview (`Party/Customer`, `Lending/Loans`, `Accounts/Deposits`, `Transactions`), link each to canonical Glossary terms, map physical tables across CBS/LMS/Lakehouse, and certify Gold master/fact tables.

---

## 12. Data Privacy

1. **What is Data Privacy?**
   * **Explanation:** The ethical and legal governance of personal data—ensuring customer information is collected, processed, shared, and retained strictly in accordance with customer consent and privacy laws (such as India's **DPDP Act 2023** and **GDPR**).

2. **What is the difference between Data Privacy and Data Security?**
   * **Explanation:** **Data Privacy** governs *rights, consent, and lawful purpose* ("Who is allowed to use data and why?"). **Data Security** implements *technical safeguards*—encryption, IAM, firewalls, DLP ("How is data protected from unauthorized access or breach?").

3. **What is Personally Identifiable Information (PII)?**
   * **Explanation:** Any data that can directly or indirectly identify a specific natural person (`Full Name`, `PAN`, `Aadhaar`, `Mobile Number`, `Email`, `Passport`, `Biometric Data`, `Device ID`).

4. **What is Sensitive Personal Data?**
   * **Explanation:** High-risk subset of personal data whose exposure causes severe harm—financial account numbers, credit/debit card details, passwords, biometric/health data, and government national IDs.

5. **What is Data Classification?**
   * **Explanation:** Categorizing data into sensitivity tiers (`Public`, `Internal`, `Confidential`, `Restricted / High-PII`) to dictate mandatory encryption, masking, access control, and retention policies.

6. **What is Data Masking?**
   * **Explanation:** Obfuscating real sensitive values with realistic fictional substitutes (`XXXX-XXXX-4512`). *Dynamic Masking* hides data at query runtime based on user role; *Static Masking* permanently overwrites data when cloning production to UAT/Dev.

7. **What is Data Anonymization?**
   * **Explanation:** Irreversibly stripping, generalizing, or adding differential noise to personal identifiers so the individual can **never** be re-identified—removing the dataset from privacy law scope for open research/macro analytics.

8. **What is Data Pseudonymization?**
   * **Explanation:** Replacing direct identifiers (`Aadhaar`, `PAN`) with a reversible surrogate token/key stored separately in a hardened cryptographic vault (e.g., **RBI Aadhaar Data Vault**). Re-identification is possible *only* by authorized systems holding the vault key.

9. **What is Data Minimization?**
   * **Explanation:** Collecting, processing, and storing only the minimum personal data attributes strictly necessary to fulfill the stated business purpose (e.g., not scraping customer phone contacts or call logs during loan onboarding, per RBI Digital Lending Guidelines).

10. **What is Purpose Limitation?**
    * **Explanation:** Ensuring personal data collected for one explicit consented purpose (e.g., *KYC verification for a Savings Account*) is not repurposed for an unrelated purpose (e.g., *third-party insurance telemarketing*) without fresh explicit consent.

11. **What is Consent Management?**
    * **Explanation:** Capturing, storing, versioning, and enforcing granular customer consent preferences (Opt-in, Purpose, Timestamp, Withdrawal/Revocation) across all operational and analytical systems in real time.

12. **What is a Data Retention Policy?**
    * **Explanation:** Governance rules defining exact minimum and maximum storage durations per data category—balancing statutory banking retention mandates (e.g., **5–10 years under PMLA/RBI KYC norms**) against privacy mandates to purge expired data.

13. **What is the Right to Erasure?**
    * **Explanation:** The individual's statutory right (under DPDP Act 2023 / GDPR) to request deletion of their personal data once the consented purpose is fulfilled—subject to statutory legal/regulatory retention overrides.

14. **What is Privacy by Design?**
    * **Explanation:** Embedding privacy controls (data minimization, tokenization, consent tagging, RBAC/ABAC, automated retention timers) directly into data architectures and SDLC blueprints from inception rather than retrofitting post-breach.

15. **How do you establish an enterprise data privacy framework?**
    * **Explanation:** Appoint a **Data Protection Officer (DPO)** $\rightarrow$ Publish Privacy & Classification Policies $\rightarrow$ Automate PII discovery (Purview) $\rightarrow$ Deploy Consent Management & Aadhaar/PII Token Vaults $\rightarrow$ Enforce non-prod static masking and prod dynamic ABAC masking $\rightarrow$ Conduct DPIAs and breach drills.

16. **How do you identify and classify PII across enterprise systems?**
    * **Explanation:** Configure automated Microsoft Purview classifiers (built-in + custom Indian regex/dictionary rules for `PAN`, `Aadhaar`, `Voter ID`, `IFSC`, `Mobile`) across all databases and data lakes to build a continuously updated **Enterprise PII Inventory**.

17. **How do you implement data masking in non-production environments?**
    * **Explanation:** Enforce a strict **"Zero Raw Production Data in Non-Prod"** policy. Build an automated **Test Data Management (TDM) Subset & Static Masking Pipeline** (Delphix / Informatica TDM / Spark deterministic masking) that masks `Name`, `PAN`, `Mobile`, and `Account_No` while preserving referential integrity across tables.

18. **How do you implement role-based access controls (RBAC)?**
    * **Explanation:** Map job functions to Entra ID (Azure AD) security groups following **Least Privilege**, enforcing table/schema permissions in Databricks Unity Catalog / Snowflake / RDBMS with periodic quarterly access recertification by Data Owners.

19. **How do you implement purpose-based data access?**
    * **Explanation:** Combine **Attribute-Based Access Control (ABAC)** with Consent Metadata: queries dynamically join user purpose claims (`Purpose = Collections` vs. `Purpose = Cross_Sell_Marketing`) against the customer's active consent flags, automatically filtering out opted-out customers.

20. **How do you manage customer consent across multiple systems?**
    * **Explanation:** Deploy a centralized **Enterprise Consent Management Platform (CMP)** integrated with Mobile/Web Banking, CRM, and the Lakehouse—publishing real-time `ConsentRevoked` events via Kafka so marketing and analytics pipelines suppress opted-out records immediately.

21. **How do you implement data retention and deletion policies?**
    * **Explanation:** Tag datasets with retention metadata (`Retention_Class = PMLA_5Yr_Post_Closure`), automate storage lifecycle policies for archival, and execute scheduled **Cryptographic Erasure / Purge Jobs** once statutory retention windows expire.

22. **How do you conduct a Data Protection Impact Assessment (DPIA)?**
    * **Explanation:** Mandatory risk assessment prior to launching high-risk processing (e.g., AI credit scoring, Account Aggregator ingestion, third-party fintech sharing): map data flows, verify consent/lawful basis, assess breach/bias risks, and document technical mitigations approved by the DPO.

23. **How do you manage cross-border data transfers?**
    * **Explanation:** Enforce **RBI Data Localization** (all payment system data stored exclusively in India) and **DPDP Act 2023** cross-border restrictions via geo-fenced cloud regions, Data Loss Prevention (DLP) policies, and Standard Contractual Clauses (SCCs).

24. **How do you handle privacy incidents?**
    * **Explanation:** Execute Incident Response SOP: Contain & isolate breach $\rightarrow$ Forensically assess compromised PII scope using Purview PII inventory $\rightarrow$ Notify DPO, CISO, and Legal $\rightarrow$ Issue mandatory notifications to **Data Protection Board of India (DPB), CERT-In (within 6 hours), RBI, and affected customers**.

25. **How do you integrate privacy controls into data architecture?**
    * **Explanation:** Isolate PII into a tokenized **PII Vault Zone**, store pseudonymized `UCIC` tokens in analytical Silver/Gold layers, enforce dynamic column masking via Unity Catalog/Purview policies, and embed consent filters into semantic views.

26. **A bank stores customer PAN, Aadhaar, mobile number and account details across 30 systems. How would you identify and classify sensitive data?**
    * **Explanation:** Onboard all 30 systems into Microsoft Purview (using SHIR for on-prem) $\rightarrow$ run automated scans with custom `IN_PAN`, `IN_AADHAAR`, `IN_MOBILE`, and `BANK_ACCT` classifiers $\rightarrow$ review classification heat map $\rightarrow$ migrate raw Aadhaar instances immediately into an RBI-compliant **Aadhaar Data Vault**.

27. **How would you implement masking of customer information in development and testing environments?**
    * **Explanation:** Automate an overnight CI/CD-integrated **TDM Masking Pipeline** that extracts a referentially intact 10% production subset, applies deterministic format-preserving encryption (FPE) to `PAN`, `Name`, `Mobile`, and `Account_No` (so `UCIC` joins still work in UAT), and blocks direct production-to-UAT database restores.

28. **How would you ensure that only authorized employees access customer financial data?**
    * **Explanation:** Implement Zero-Trust identity (Entra ID MFA + Conditional Access), enforce row-level security (branch/relationship manager scoping) and dynamic column masking (hiding balances/PAN from unauthorized roles), and log 100% of queries in an immutable SIEM audit trail.

29. **How would you handle a customer data deletion request while meeting applicable banking record-retention requirements?**
    * **Explanation:** Under **DPDP Act 2023**, statutory compliance overrides erasure. The Consent Engine checks active obligations: (1) If the customer has an active loan or closed account within the **5-year PMLA / RBI KYC retention window**, deny deletion with documented statutory notice, suppress all marketing consents, and place data in a restricted **Legal Hold Archive**; (2) Once the statutory timer expires, execute automated purge across Lakehouse and backups.

30. **How would you govern customer data shared with credit bureaus, fintech partners and third-party vendors?**
    * **Explanation:** Enforce **Data Processor Agreements (DPAs)** per DPDP Act, share minimal necessary fields via encrypted APIs/SFTP with tokenization, prohibit vendor sub-contracting or secondary retention, and require certified deletion proofs upon contract termination.

31. **How would you establish privacy controls for data used in AI/ML credit scoring?**
    * **Explanation:** Train models exclusively on **pseudonymized `UCIC` tokens** (stripping Name, PAN, Address), exclude protected/discriminatory attributes (religion, caste, gender proxies), verify explicit customer underwriting consent, and log feature lineage for explainability.

32. **How would you handle a suspected customer data breach?**
    * **Explanation:** Immediately revoke compromised credentials/API keys $\rightarrow$ query Purview metadata & SIEM logs to determine exact tables/columns exposed $\rightarrow$ mobilize CISO, DPO, and Legal $\rightarrow$ file mandatory regulatory disclosures (**CERT-In within 6 hours**, RBI, and DPB/customers under DPDP Act) and remediate vulnerability.

---

## 13. Regulatory Compliance – Banking/NBFC

1. **What is Regulatory Data Governance?**
   * **Explanation:** Specialized application of data governance ensuring that all data feeding statutory and regulatory returns (RBI, SEBI, Basel, Tax) is accurate, complete, reconciled to financial ledgers, traceable via lineage, and auditable.

2. **What is the difference between regulatory compliance and data governance?**
   * **Explanation:** **Regulatory Compliance** is the *legal obligation* to obey laws and submit accurate reports to regulators. **Data Governance** is the *enterprise capability* (people, processes, controls, lineage) that proves and sustains compliance systematically.

3. **What are Critical Data Elements in regulatory reporting?**
   * **Explanation:** The specific input attributes that drive statutory calculations—such as `Tier_1_Capital`, `Risk_Weighted_Assets`, `DPD_Days`, `Collateral_Haircut`, `SLR_Eligible_Securities`, and `Borrower_Group_ID`.

4. **What is BCBS 239?**
   * **Explanation:** The Basel Committee on Banking Supervision's standard (*Principles for Effective Risk Data Aggregation and Risk Reporting*), establishing 14 principles requiring banks to aggregate risk data accurately, completely, and rapidly during normal and stress periods.

5. **What are the principles of effective risk data aggregation and risk reporting?**
   * **Explanation:** Grouped into four pillars: (1) *Overarching Governance & Infrastructure* (Board oversight, integrated architecture); (2) *Risk Data Aggregation Capabilities* (Accuracy & Integrity, Completeness, Timeliness, Adaptability); (3) *Risk Reporting Practices* (Accuracy, Comprehensiveness, Clarity, Frequency, Distribution); (4) *Supervisory Review*.

6. **What is the importance of data accuracy in regulatory reporting?**
   * **Explanation:** Inaccurate regulatory data distorts systemic risk visibility, leads to miscalculated capital adequacy (CRAR) or under-provisioning for NPAs, and triggers severe RBI monetary fines, business restrictions, and reputational damage.

7. **What is the difference between regulatory reporting and management reporting?**
   * **Explanation:** **Regulatory Reporting** follows strict statutory definitions, templates, and cut-off dates mandated by regulators (RBI/Basel) with zero tolerance for estimation. **Management Reporting (MIS)** is internal, flexible, and forward-looking for executive strategy and P&L management.

8. **What is an audit trail?**
   * **Explanation:** An immutable, chronological log recording who created, modified, approved, or accessed data and regulatory reports, including timestamps and before/after values.

9. **What is regulatory data lineage?**
   * **Explanation:** Documented and automated end-to-end traceability proving how every single cell in a regulatory return is sourced, transformed, reconciled, and aggregated from originating operational systems.

10. **What is the importance of data retention and archival policies?**
    * **Explanation:** Banking laws (PMLA, RBI KYC, Income Tax Act) mandate retaining customer KYC and transaction logs for 5–10+ years for forensic/regulatory audits, while DPDP Act requires purging expired personal data—making tiered, automated archival essential.

11. **What are the key RBI expectations relevant to data governance in banks?**
    * **Explanation:** (1) **Automated Data Flow (ADF):** Straight-through regulatory reporting directly from source systems/EDW without manual Excel intervention; (2) **BCBS 239 compliance** for D-SIBs and major banks; (3) **Master Direction on IT Governance, Risk, Controls & Assurance**; (4) **KYC/UCIC uniqueness**; (5) **Strict India Data Localization**.

12. **How does RBI's Scale Based Regulation (SBR) framework affect NBFC governance?**
    * **Explanation:** SBR classifies NBFCs into Base, Middle, Upper (NBFC-UL), and Top Layers based on asset size and systemic risk. **NBFC-UL and Middle-Layer NBFCs** are subjected to bank-grade governance—requiring Board-approved IT/Data Governance frameworks, robust risk data aggregation, automated NPA/Ind-AS ECL reporting, and heightened cyber/privacy controls.

13. **What are the data governance considerations for KYC compliance?**
    * **Explanation:** Enforcing unique `UCIC` deduplication, real-time CKYC upload/download synchronization, tracking Beneficial Ownership (BO) hierarchies for corporate entities, and automated alerts for periodic re-KYC expiry.

14. **What are the data governance requirements for AML monitoring?**
    * **Explanation:** High completeness and timeliness of customer occupation/income profiles, accurate counterparty/beneficiary metadata on SWIFT/NEFT/UPI transactions, low false-positive entity resolution against sanctions/PEP watchlists, and immutable audit trails for STR (Suspicious Transaction Report) filings.

15. **What is the importance of the Digital Personal Data Protection (DPDP) Act, 2023, for financial institutions?**
    * **Explanation:** Positions Banks/NBFCs as **Data Fiduciaries** (likely *Significant Data Fiduciaries*), mandating verifiable granular consent, purpose limitation, DPO appointment, DPIAs, strict vendor processor governance, and penalties up to **₹250 Crore** per breach instance.

16. **How would you align enterprise data governance with BCBS 239?**
    * **Explanation:** Establish Board/RMCB reporting on risk data quality; build an integrated canonical Risk-Finance Lakehouse; automate column lineage from CBS/LMS to Risk Marts; enforce $>99.8\%$ DQ thresholds on risk CDEs; and benchmark stress-testing aggregation speed.

17. **How would you establish regulatory reporting controls?**
    * **Explanation:** Implement a **4-Gate Regulatory Control Framework**: Gate 1 (Source Completeness & Freshness Check) $\rightarrow$ Gate 2 (CDE Automated DQ Rule Validation) $\rightarrow$ Gate 3 (Sub-Ledger to General Ledger Control-Total Reconciliation) $\rightarrow$ Gate 4 (Maker-Checker Sign-off in Collibra prior to RBI ADF submission).

18. **How would you maintain audit evidence for regulatory data?**
    * **Explanation:** Store immutable, versioned reporting snapshots (`as_of_date` Delta time-travel), archive DQ execution logs, GL reconciliation sign-offs, and Collibra workflow approval histories in WORM (Write-Once-Read-Many) compliant storage.

19. **How do you establish a regulatory data ownership model?**
    * **Explanation:** Assign **Reporting Owners** (CFO for Financial/Capital returns; CRO for Risk/Credit returns) accountable for final report accuracy, supported by **Originating Domain Owners** (Retail/Corporate/Treasury) accountable for upstream source data quality.

20. **How do you manage regulatory changes affecting data definitions and reporting?**
    * **Explanation:** Operate a **Regulatory Change Management Workflow** in Collibra: Compliance logs new RBI circular $\rightarrow$ Impact analysis via lineage identifies affected CDEs and Gold tables $\rightarrow$ Stewards update Glossary/formulas $\rightarrow$ Engineering deploys & tests changes prior to regulatory effective date.

21. **RBI requests end-to-end lineage for a regulatory submission. How would you demonstrate it?**
    * **Explanation:** Present the interactive lineage graph in Collibra/Purview tracing the exact regulatory return field backward through Gold regulatory tables, Silver transformations, MDM `UCIC` joins, and CDC ingestion to the originating CBS/LMS tables—accompanied by the executed SQL logic and GL reconciliation certificate.

22. **A regulatory report has incorrect loan exposure figures. How would you identify the root cause?**
    * **Explanation:** Trace backward along the column lineage graph $\rightarrow$ compare run-time operational metadata and control totals at each hop (Gold $\rightarrow$ Silver $\rightarrow$ Bronze $\rightarrow$ LMS) $\rightarrow$ isolate whether the discrepancy stems from a missing product filter, currency conversion bug, off-balance-sheet CCF rule error, or late EOD batch.

23. **How would you establish a CDE framework for Basel and risk reporting?**
    * **Explanation:** Inventory all Basel III/CRAR/LCR/NSFR templates $\rightarrow$ extract atomic input attributes $\rightarrow$ register them as `Tier-1 Regulatory CDEs` in Collibra $\rightarrow$ assign CRO/CFO Owners $\rightarrow$ implement automated daily DQ rules and lineage monitoring.

24. **How would you govern data used in CRAR calculations?**
    * **Explanation:** Govern both numerator (`CET1`, `AT1`, `Tier 2 Capital` sourced from Finance GL) and denominator (`Credit, Market, and Operational RWA` sourced from Risk engines), enforcing strict reference data governance over Basel risk-weight tables and collateral haircut schedules.

25. **How would you establish data quality controls for NPA and provisioning data?**
    * **Explanation:** Automate daily checks on `DPD` calculation accuracy, enforce **UCIC-level cross-facility NPA contagion rules** (per RBI IRAC guidelines), validate collateral valuation expiry dates, and reconcile total provision figures against ERP GL.

26. **How would you ensure consistency between Finance and Risk regulatory submissions?**
    * **Explanation:** Build a **Unified Finance-Risk Data Foundation (Integrated Sub-Ledger)** in the Lakehouse Silver/Gold layer so both Finance returns (Form A / Balance Sheet) and Risk returns (CRAR / Credit Exposure) compute from the exact same reconciled contract balances.

27. **How would you manage regulatory reporting data across multiple subsidiaries?**
    * **Explanation:** Enforce a **Group Canonical Data Model & Chart of Accounts** across parent bank and NBFC/insurance subsidiaries, ingesting standardized subsidiary feeds into a Group Consolidation Lakehouse with automated inter-company elimination rules and subsidiary-level lineage.

28. **How would you demonstrate data governance maturity during an RBI inspection?**
    * **Explanation:** Conduct a structured walkthrough showcasing: (1) Board-approved Data Governance Charter & BCBS 239 self-assessment; (2) Live Collibra/Purview CDE catalog & automated lineage; (3) Zero manual spreadsheet interventions in RBI ADF pipelines; (4) Closed-loop DQ remediation logs.

29. **How would you handle conflicting data definitions across regulatory reports?**
    * **Explanation:** Document report-specific regulatory nuances explicitly in Collibra using qualified Glossary terms (e.g., `Exposure_Basel_CRAR` vs. `Exposure_RBI_Large_Exposure_Framework`), mapping both transparently to the same underlying base contract attributes.

30. **How would you build a regulatory data governance framework for a rapidly growing NBFC?**
    * **Explanation:** Align with **RBI Scale Based Regulation (SBR)**: prioritize automated NPA/ECL provisioning lineage, CKYC/Bureau DQ gates, UCIC deduplication, and automated RBI XBRL/ADF return generation on a governed Cloud Lakehouse.

---

## 14. Microsoft Purview

1. **What is Microsoft Purview?**
   * **Explanation:** Microsoft's unified cloud data governance, metadata management, data catalog, and compliance platform designed to scan, classify, map lineage, and govern data across hybrid on-premises and multi-cloud estates.

2. **What are the major components of Microsoft Purview?**
   * **Explanation:** (1) **Data Map** (automated scanning, metadata graph, classifications, lineage); (2) **Unified Data Catalog** (Business Glossary, Data Products, Data Estate Health, Data Quality); (3) **Information Protection & Compliance** (sensitivity labels, DLP, insider risk).

3. **What is a Data Map?**
   * **Explanation:** The foundational, graph-based metadata engine of Purview that stores technical schemas, automated classifications, and lineage relationships across all registered data sources.

4. **What is a Unified Data Catalog?**
   * **Explanation:** The business-facing discovery and governance portal built on top of the Data Map, allowing business users to search assets, browse Glossary terms, view Data Products, and monitor Data Quality/Health.

5. **What is a Collection?**
   * **Explanation:** A hierarchical organizational container inside Purview Data Map used to group data sources/assets by business domain or environment and enforce granular **Role-Based Access Control (RBAC)**.

6. **What is a Data Source?**
   * **Explanation:** Any registered operational database, data lake, warehouse, or BI service (e.g., Oracle CBS, Azure SQL, ADLS Gen2, Snowflake, Power BI) configured for metadata scanning in Purview.

7. **What is a Scan?**
   * **Explanation:** An automated metadata harvesting job executed by Purview (using Azure IR or Self-Hosted IR) that crawls schemas, samples data rows, and applies classification rules without moving raw data into Purview.

8. **What is a Classification?**
   * **Explanation:** Metadata tags automatically attached to columns or files during scanning when data patterns or column names match specific rules (e.g., `PAN`, `Credit Card Number`, `Email`).

9. **What are built-in and custom classifications?**
   * **Explanation:** **Built-in Classifications** include 200+ out-of-the-box Microsoft rules (SSN, IBAN, Credit Card). **Custom Classifications** are organization-specific regex or dictionary rules created for local banking identifiers (e.g., Indian `PAN`, `Aadhaar`, `CKYC_ID`, `IFSC`).

10. **What is a Glossary Term?**
    * **Explanation:** A governed business definition created inside Purview's Business Glossary (supporting hierarchy, synonyms, acronyms, and stewards) and linked to physical Data Assets/columns.

11. **What is a Data Asset?**
    * **Explanation:** Any individual technical or logical entity cataloged in Purview—such as a SQL table, ADLS Parquet file, Synapse view, ADF pipeline, or Power BI dataset.

12. **What is the difference between Microsoft Purview Data Map and Unified Catalog?**
    * **Explanation:** **Data Map** is the *backend technical ingestion, scanning, and graph storage layer*; **Unified Catalog** is the *frontend business governance, discovery, curation, and quality consumption layer*.

13. **Explain the end-to-end architecture of Microsoft Purview.**
    * **Explanation:**
      ```text
      [On-Prem Sources (Oracle/SQL)] ---> [Self-Hosted IR (SHIR)] ---+
      [Azure/Cloud (ADLS/Databricks)] --> [Azure Managed IR] --------+--> [Purview Data Map (Graph + Classifiers)]
                                                                                |
                                                                                v
                                                                 [Unified Data Catalog (Glossary, Lineage, DQ)]
      ```

14. **How do you register a data source in Purview?**
    * **Explanation:** Navigate to Purview Data Map $\rightarrow$ Select target **Collection** $\rightarrow$ Click `Register` $\rightarrow$ Choose source type (e.g., Oracle, ADLS Gen2, Snowflake) $\rightarrow$ Provide endpoint/credentials via **Azure Key Vault** $\rightarrow$ Save and configure Scan.

15. **What is the purpose of a Self-hosted Integration Runtime (SHIR)?**
    * **Explanation:** A lightweight agent installed on an on-premises/private-VNet Windows VM that scans behind-the-firewall databases (like on-prem Core Banking Oracle/DB2) securely over ExpressRoute/VPN, transmitting only encrypted metadata to Purview.

16. **How do you configure scanning for on-premises databases?**
    * **Explanation:** Deploy a high-availability SHIR cluster in the bank's on-prem network $\rightarrow$ install required JDBC/ODBC drivers $\rightarrow$ store read-only database scan credentials in Azure Key Vault $\rightarrow$ register the on-prem DB in Purview and schedule incremental scans during off-peak hours.

17. **How do you implement automated classification?**
    * **Explanation:** Create custom regex/dictionary classifications for Indian banking PII (`PAN`, `Aadhaar`, `IFSC`) $\rightarrow$ attach them to a **Custom Scan Rule Set** $\rightarrow$ associate the rule set with scheduled scans so Purview auto-tags sensitive columns across all scanned tables.

18. **How do you create and manage business glossary terms?**
    * **Explanation:** Define custom term templates (including CDE Flag, Regulatory Reference, Formula) $\rightarrow$ bulk-import or author terms in Purview Unified Catalog $\rightarrow$ assign Stewards/Experts $\rightarrow$ enable approval workflows before publishing.

19. **How do you establish data ownership in Purview?**
    * **Explanation:** Assign **Data Owners** and **Data Experts/Stewards** directly on the `Contacts` tab of each Data Asset or at the **Data Product / Collection** level in Unified Catalog.

20. **How does Purview capture data lineage?**
    * **Explanation:** (1) Native push integration from Azure Data Factory, Synapse Pipelines, Azure Data Share, and Power BI; (2) Native connectors for Databricks Unity Catalog and Snowflake; (3) Custom push via **Apache Atlas / OpenLineage REST APIs** for third-party ETL/Spark jobs.

21. **What are the limitations of automated lineage discovery?**
    * **Explanation:** Purview does not natively parse complex legacy on-prem stored procedures (Oracle PL/SQL, Informatica PowerCenter, IBM DataStage) or custom Python scripts out-of-the-box—requiring OpenLineage instrumentation or third-party SQL lineage bridges.

22. **How do you integrate Purview with Azure Data Factory (ADF)?**
    * **Explanation:** Connect the ADF instance to the Purview account in Azure Portal (`Manage -> Microsoft Purview`); once linked, every Copy Activity, Mapping Data Flow, and Executed Pipeline automatically pushes table- and column-level lineage to Purview on run.

23. **How do you integrate Purview with Azure SQL, ADLS Gen2 and Synapse?**
    * **Explanation:** Grant Purview's Managed Identity `Storage Blob Data Reader` on ADLS Gen2 and `db_datareader` on Azure SQL/Synapse, register them in collections, and run scheduled scans; for Synapse pipelines, link the workspace directly to capture execution lineage.

24. **How do you implement role-based access control (RBAC)?**
    * **Explanation:** Assign Entra ID security groups to Purview's built-in roles (*Collection Admin, Data Source Admin, Data Curator, Data Reader*) scoped at specific levels of the **Collection Hierarchy** so domain teams only curate their own metadata.

25. **How do you manage collections and access permissions?**
    * **Explanation:** Mirror the bank's organizational domains (`Root -> Retail Banking -> Loans / Deposits`, `Root -> Risk & Finance`) in the Collection tree, using permission inheritance selectively so Domain Curators manage their branch while Enterprise Auditors hold read-only access at Root.

26. **How do you monitor scan failures?**
    * **Explanation:** Monitor the **Purview Monitoring Hub** and route Purview Diagnostic Logs to **Azure Monitor / Log Analytics** to trigger automated PagerDuty/ServiceNow alerts whenever a scheduled scan fails due to expired credentials or firewall blocks.

27. **How would you establish an enterprise-wide Purview onboarding framework?**
    * **Explanation:** Create a repeatable 4-step factory pattern: (1) Provision Domain Collection & RBAC; (2) Configure Key Vault credentials & SHIR/Managed IR; (3) Run initial scan with banking Custom Classification Rule Set; (4) Certify metadata completeness & handover to Domain Technical Steward.

28. **How would you onboard 100+ banking data sources into Microsoft Purview?**
    * **Explanation:** Automate bulk source registration and scan creation using **Purview REST APIs / Python (`pyapacheatlas`) / Terraform** driven by the bank's CMDB application inventory, executing in 3 prioritized waves over 16 weeks.

29. **How would you identify customer PII across Core Banking and CRM?**
    * **Explanation:** Configure custom regex/dictionary classifications (`IN_PAN`, `IN_AADHAAR`, `IN_MOBILE`, `CUST_NAME`), scan Core Banking (via SHIR) and CRM (via cloud connector), and export the **Classification Insight Report** to pinpoint every table containing unmasked customer PII.

30. **How would you build a business glossary for customer, loan, account and transaction data?**
    * **Explanation:** Structure top-level Glossary hierarchies by domain (`Customer`, `Loan`, `Account`, `Transaction`), import standardized definitions ratified by the Data Governance Council, and map terms to Gold Lakehouse and CBS/LMS physical columns.

31. **How would you establish lineage for regulatory reporting pipelines?**
    * **Explanation:** Connect ADF/Databricks ingestion and transformation pipelines to Purview, ingest legacy SQL lineage via OpenLineage/Atlas API, and link the final Gold regulatory tables to Power BI / RBI ADF report assets for unbroken end-to-end traceability.

32. **How would you configure Purview for a hybrid on-premises and Azure environment?**
    * **Explanation:** Deploy Purview with Private Endpoints inside Azure VNet, deploy load-balanced **SHIR nodes** inside the on-prem data center connected via ExpressRoute, and use Azure Managed IR for cloud-native ADLS/Databricks/Synapse sources.

33. **How would you implement enterprise-wide data classification?**
    * **Explanation:** Align Purview classifications with the bank's 4-tier Information Security Policy (`Public`, `Internal`, `Confidential`, `Restricted_PII`), apply Microsoft Purview Sensitivity Labels across structured tables and unstructured files, and propagate labels to Power BI exports.

34. **How would you manage access to sensitive customer datasets?**
    * **Explanation:** Combine Purview classification tags with **Purview Data Policies / Databricks Unity Catalog ABAC**, automatically masking `Restricted_PII` columns for general users and routing self-service access requests to Data Owners.

35. **How would you use Purview to support RBI audit requirements?**
    * **Explanation:** Use Purview's **Data Estate Health** reports to prove PII discovery/classification coverage, showcase automated column lineage for CRAR/NPA pipelines, and export audit logs of data ownership and access approvals.

36. **How would you integrate Purview with existing enterprise data governance processes?**
    * **Explanation:** Embed Purview scan registration into the bank's SDLC/ARB deployment checklist (no new database goes live without Purview onboarding) and integrate Purview metadata/classifications with **Collibra** for formal stewardship workflows.

37. **What are the limitations of Microsoft Purview for a large banking enterprise?**
    * **Explanation:** (1) Lighter BPMN governance/stewardship workflow engine compared to Collibra; (2) Limited out-of-the-box SQL parsing for complex legacy on-prem stored procedures/ETL; (3) Less customizable metamodel for intricate multi-tier regulatory report sign-offs—which is why large banks often pair Purview with Collibra.

---

## 15. Collibra

1. **What is Collibra?**
   * **Explanation:** An enterprise-grade Data Intelligence and Governance platform specializing in Business Glossaries, customizable operating metamodels, BPMN 2.0 stewardship workflows, Critical Data Element (CDE) governance, data quality tracking, and regulatory traceability.

2. **What are the key modules of Collibra?**
   * **Explanation:** (1) **Data Catalog** (discovery, shopping-cart access requests); (2) **Business Glossary** (terms, KPIs, policies); (3) **Data Lineage** (technical & business lineage); (4) **Data Quality & Observability** (predictive/rule-based DQ); (5) **Data Privacy** (GDPR/DPDP DPIA, ROPAs); (6) **Workflow Engine** (BPMN 2.0).

3. **What is a Collibra Operating Model?**
   * **Explanation:** The configurable structural blueprint inside Collibra defining **Communities, Domains, Asset Types, Attributes, Relations, Statuses, and Roles/Responsibilities** tailored to the enterprise's governance methodology.

4. **What is a Community?**
   * **Explanation:** The highest-level organizational container in Collibra, typically mirroring business lines or major functions (e.g., *Retail Banking*, *Corporate Banking*, *Risk Management*, *Finance*, *Enterprise Standards*).

5. **What is a Domain?**
   * **Explanation:** A logical folder within a Community grouping assets of compatible types—such as a *Glossary Domain* (holding Business Terms), a *Physical Data Dictionary Domain* (holding Tables/Columns), or a *Governance Domain* (holding Policies/CDEs).

6. **What is an Asset?**
   * **Explanation:** The fundamental atomic unit of governance in Collibra (e.g., a specific Business Term `Gross NPA`, a CDE `PAN`, a physical table `LMS.LOAN_MASTER`, or a regulatory report `RBI Form A`).

7. **What is an Assignment?**
   * **Explanation:** Configuration binding specific **Attribute Types, Relation Types, Domain Types, and Statuses** to an Asset Type—controlling what metadata fields and links are valid for a given asset.

8. **What is an Asset Type?**
   * **Explanation:** The template/class defining an Asset's schema and behavior (e.g., `Business Term`, `KPI`, `Critical Data Element`, `Table`, `Column`, `Report`, `Data Issue`, `Policy`).

9. **What is a Business Glossary?**
   * **Explanation:** Collibra's flagship module housing governed business definitions, formulas, acronyms, statuses (`Candidate`, `Approved`, `Deprecated`), and semantic relations to technical assets and reports.

10. **What is the relationship between Business Glossary and Data Dictionary?**
    * **Explanation:** In Collibra's metamodel, a **Business Term / CDE** (in a Glossary Domain) connects via typed semantic relations (`is represented by` / `maps to`) to one or more physical **Columns** (in a Physical Data Dictionary Domain).

11. **What is a Responsibility Assignment?**
    * **Explanation:** Mapping specific **Resource Roles** (`Data Owner`, `Business Steward`, `Technical Steward`, `Subject Matter Expert`) to user groups at either the Community, Domain, or individual Asset level to drive permissions and workflow task routing.

12. **What is a Workflow?**
    * **Explanation:** An executable **BPMN 2.0** process inside Collibra automating multi-step governance actions—such as Glossary Term Approval, CDE Certification, Data Quality Issue Triage, and Data Access Requests—complete with SLA timers and escalations.

13. **Explain Collibra's enterprise architecture.**
    * **Explanation:** Cloud-hosted SaaS **Collibra Data Intelligence Cloud** (Repository, Search, BPMN Workflow Engine, Lineage Service) connected via **Collibra Edge** (hybrid containerized agent deployed inside the bank's VNet/on-prem) to securely harvest metadata, push down policies, and run DQ jobs without exposing raw data externally.

14. **How do you configure Communities and Domains?**
    * **Explanation:** Design a clean 2-tier hierarchy: Create top-level **Communities** aligned to Business Domains (`Retail`, `Corporate`, `Treasury`, `Risk`, `Finance`) plus an `Enterprise Governance Community` (holding global policies and regulatory reporting), with standardized sub-domains (`Business Glossary`, `CDE Registry`, `Physical Catalog`) inside each.

15. **How do you define asset types and relationships?**
    * **Explanation:** Leverage Collibra's out-of-the-box Operating Model first (avoiding unnecessary over-customization), adding targeted custom Asset Types (e.g., `RBI Regulatory Return`, `Data Contract`) and semantic relations (`Report [aggregates] CDE`, `CDE [is sourced from] Column`).

16. **How do you establish Data Owner and Data Steward responsibilities?**
    * **Explanation:** Configure **Role-Based Responsibility Assignments** on each Community/Domain so whenever a new asset is created or ingested, Collibra automatically inherits the designated Business Owner, Business Steward, and Technical Steward.

17. **How do you design governance workflows?**
    * **Explanation:** Keep BPMN workflows lean (3–4 human steps max to prevent approval fatigue): *Draft/Propose* $\rightarrow$ *Steward Peer Review* $\rightarrow$ *Owner Approval* $\rightarrow$ *Published/Certified*, with automated reminders at Day 3 and escalation to the DGO at Day 5.

18. **How do you configure approval workflows for business glossary terms?**
    * **Explanation:** Configure the out-of-the-box **Approval Workflow** triggered on term creation/edit: checks for duplicate term names $\rightarrow$ assigns task to Domain Business Steward to validate definition/formula $\rightarrow$ routes to Data Owner for final sign-off $\rightarrow$ changes status from `Candidate` to `Approved`.

19. **How do you integrate Collibra with enterprise data platforms?**
    * **Explanation:** Deploy **Collibra Edge** inside the bank's cloud VNet to connect natively to Databricks, Snowflake, Azure SQL, Oracle, and Power BI—ingesting technical schemas, profiles, and lineage automatically.

20. **How does Collibra integrate with ETL and lineage tools?**
    * **Explanation:** Use **Collibra Data Lineage** (native SQL/ETL harvester supporting Informatica, DataStage, ADF, dbt, Snowflake, Oracle PL/SQL) or ingest Purview/OpenLineage graphs via Collibra REST APIs.

21. **How do you implement automated metadata ingestion?**
    * **Explanation:** Configure scheduled **Collibra Edge Synchronization Jobs** (or Purview-to-Collibra API sync pipelines) that automatically ingest new tables/columns, update modified schemas, and mark deleted source objects as `Missing from Source`.

22. **How do you establish data certification workflows?**
    * **Explanation:** Build a **Dataset Certification Workflow**: Technical Steward verifies schema mapping, lineage, and DQ rules ($>99\%$) $\rightarrow$ Business Owner signs off on fitness-for-use $\rightarrow$ Collibra stamps the asset with a green `Certified` badge visible to all catalog shoppers.

23. **How do you manage data quality issues in Collibra?**
    * **Explanation:** Use the built-in `Data Issue` asset type linked directly to the affected CDE and Table: DQ monitoring tools trigger Collibra APIs to log the issue $\rightarrow$ BPMN workflow routes triage to Steward $\rightarrow$ tracks root cause, SLA, and closure audit trail.

24. **How do you implement role-based permissions?**
    * **Explanation:** Integrate Collibra with **Entra ID (SAML/OIDC SSO)**, map AD groups to Collibra Global Roles (`Consumer`, `Author`, `Admin`) and Domain Resource Roles (`Steward`, `Owner`), enforcing strict read-only access for general consumers and edit rights strictly within assigned domains.

25. **How do you manage workflow exceptions and escalations?**
    * **Explanation:** Configure **Boundary Timer Events** in BPMN workflows: if an Owner/Steward fails to act within SLA (e.g., 72 hours for P1 regulatory issue), Collibra automatically sends escalation alerts to the Domain Head and Data Governance Office.

26. **How would you design Collibra for an enterprise with multiple business domains?**
    * **Explanation:** Isolate domain-specific glossaries and physical catalogs inside dedicated **Domain Communities** for autonomy, while centralizing enterprise-wide policies, reference data, and regulatory reporting assets inside a shared **Enterprise Governance Community**.

27. **How would you implement Collibra across Retail Banking, Corporate Banking, Risk and Finance?**
    * **Explanation:** Stand up four domain Communities (`Retail`, `Corporate`, `Risk`, `Finance`) with aligned metamodels, establish cross-community relations linking Retail/Corporate source columns to Risk/Finance CDEs, and govern shared terms via a federated Steward Council.

28. **How would you create a business glossary for banking data?**
    * **Explanation:** Seed the glossary with existing regulatory definitions (RBI circulars, Basel definitions) and Finance/Risk KPI dictionaries $\rightarrow$ standardize attributes (Definition, Calculation Formula, Domain, CDE Flag) $\rightarrow$ run domain workshops to ratify the top 250 core banking terms.

29. **How would you establish ownership of customer and loan data?**
    * **Explanation:** Assign Retail/Corporate Operations Heads as Owners of `Customer` assets and Lending/Finance Heads as Owners of `Loan` assets directly via Collibra Responsibility Assignments, making ownership visible on every asset page.

30. **How would you configure CDE governance workflows?**
    * **Explanation:** Create a specialized `Critical Data Element` asset type with mandatory relations to `Business Term`, `Physical Column`, `DQ Rule`, and `Regulatory Report`. Enforce a workflow requiring CRO/CFO delegate sign-off before any CDE is marked `Approved`.

31. **How would you implement approval workflows for regulatory data definitions?**
    * **Explanation:** Configure a multi-tier **Regulatory Sign-Off Workflow**: Regulatory Steward drafts definition $\rightarrow$ Finance & Risk Stewards validate cross-report consistency $\rightarrow$ Legal/Compliance reviews RBI circular alignment $\rightarrow$ CFO/CRO Data Owner grants final binding approval.

32. **How would you use Collibra to manage data quality issues?**
    * **Explanation:** Connect Collibra DQ (or external Soda/Great Expectations alerts) to Collibra's Issue Management workflow so every threshold breach automatically creates a linked `Data Issue` asset, displays a warning banner on the catalog dataset, and tracks remediation to closure.

33. **How would you establish lineage for CRAR and NPA reporting?**
    * **Explanation:** Ingest physical schemas and SQL transformations from CBS, LMS, Lakehouse, and Risk engines into Collibra Data Lineage, then stitch the final Gold columns to `CRAR` and `NPA` Report Assets so auditors can trace any regulatory line item end-to-end.

34. **How would you integrate Collibra with Microsoft Purview?**
    * **Explanation:** Use **Collibra Edge / Purview REST API integration**: Purview handles automated technical scanning, PII classification, and Azure/Databricks lineage, pushing harvested schemas, PII tags, and lineage into Collibra, while Collibra pushes approved Business Glossary terms and `Certified` statuses back to Purview.

35. **How would you implement a Data Stewardship framework using Collibra?**
    * **Explanation:** Configure Collibra Dashboards personalized for Stewards showing their assigned pending tasks, unmapped CDEs, and open DQ tickets—turning Collibra into the daily operational workbench for Business and Technical Stewards.

36. **How would you measure Collibra adoption and business value?**
    * **Explanation:** Track active Steward/Consumer logins, number of approved Glossary terms & certified datasets, workflow SLA adherence, reduction in audit preparation man-hours, and self-service data access turnaround time.

---

## 16. Microsoft Purview vs Collibra – Comparative Architecture

1. **What is the difference between Microsoft Purview and Collibra?**
   * **Explanation:** **Microsoft Purview** excels as a cloud-native *Technical Metadata, Automated Scanning, PII Discovery, and Azure/Microsoft Ecosystem Lineage* engine. **Collibra** excels as an enterprise-grade *Business Governance, Customizable Metamodel, BPMN Workflow, Stewardship, and Regulatory Traceability* platform.

2. **Which platform is better for enterprise data governance, and why?**
   * **Explanation:** Neither is universally "better"—it depends on enterprise complexity:
     * **Purview alone** is ideal for Azure-centric mid-sized banks/NBFCs seeking rapid technical scanning, PII discovery, and lower licensing TCO.
     * **Collibra (or Purview + Collibra)** is superior for large, heavily regulated banks requiring complex BPMN approvals, multi-domain CDE governance, and deep RBI/BCBS 239 regulatory traceability.

3. **Can Microsoft Purview and Collibra coexist in the same enterprise?**
   * **Explanation:** **Yes—this is the gold-standard pattern in Tier-1 banks.** They operate in a clean division of labor: **"Purview Scans & Classifies; Collibra Governs & Orchestrates."**

4. **How would you design an integration architecture between Purview and Collibra?**
   * **Diagram & Integration Flow:**
     ```text
     +-----------------------------------------------------------------------------------+
     |                        COLLIBRA (Business Governance Plane)                       |
     | [Business Glossary]  [Regulatory CDEs]  [RACI & Stewardship]  [BPMN Workflows]    |
     +---------------------------------+-------------------------------------------------+
                                       ^                               |
          (1) Sync Technical Schemas,  |                               | (2) Push Approved Glossary Terms,
              Lineage & PII Tags       |                               |     CDE Flags & Certification Status
                                       |                               v
     +---------------------------------+-------------------------------------------------+
     |               INTEGRATION BRIDGE (Collibra Edge / Purview REST APIs)              |
     +---------------------------------+-------------------------------------------------+
                                       ^                               |
                                       |                               v
     +-----------------------------------------------------------------------------------+
     |                    MICROSOFT PURVIEW (Technical Metadata Plane)                   |
     | [Data Map & SHIR Scans]  [Automated PII Discovery]  [ADF/Databricks Lineage]      |
     +-----------------------------------------------------------------------------------+
     ```

5. **How would you avoid duplicate metadata across both platforms?**
   * **Explanation:** Establish strict **System-of-Record (SoR) Mastery Rules** with unidirectional synchronization per metadata category—never allow bi-directional edits on the same attribute.

6. **Which platform should own the Business Glossary?**
   * **Explanation:** **Collibra** must be the sole System of Record for the Business Glossary, CDE definitions, and approval workflows, publishing approved terms read-only to Purview if needed for Azure developer visibility.

7. **Which platform should manage technical metadata?**
   * **Explanation:** **Microsoft Purview** should be the System of Record for automated technical metadata harvesting across Azure/on-prem sources (via SHIR), syncing curated Tier-1 schemas into Collibra.

8. **How would you synchronize data classifications?**
   * **Explanation:** Purview executes automated PII/regex scanning at the storage/database level and syncs detected classification tags (`PAN`, `Aadhaar`, `Confidential`) into Collibra asset attributes via API/Edge so Stewards can govern privacy compliance.

9. **How would you establish end-to-end lineage across both platforms?**
   * **Explanation:** Capture technical pipeline lineage (ADF, Databricks, Power BI) in Purview and legacy SQL/ETL lineage in Collibra Lineage, stitching them together inside Collibra's end-to-end graph linking physical columns up to Business Terms and RBI Regulatory Reports.

10. **How would you manage Data Stewardship workflows?**
    * **Explanation:** Execute all human governance workflows (Glossary approvals, CDE sign-offs, DQ issue remediation, certification, access approvals) exclusively inside **Collibra's BPMN 2.0 engine**.

11. **How would you integrate both tools with Azure Data Factory, Databricks and enterprise data warehouses?**
    * **Explanation:** Connect ADF, Databricks Unity Catalog, and Azure SQL/Snowflake natively to Purview for automated scanning and runtime lineage capture, then ingest that curated metadata graph into Collibra via Collibra Edge / REST APIs.

12. **How would you establish a unified data discovery experience?**
    * **Explanation:** Position **Collibra Data Catalog** as the single "front door" for Business Analysts, Risk, Finance, and Auditors (where certified assets, glossary definitions, and access shopping carts live), while Data Engineers use Purview / Unity Catalog during pipeline development.

13. **How would you manage access controls across both platforms?**
    * **Explanation:** Centralize identity in **Entra ID (SSO)** with synchronized security groups; users request dataset access via Collibra's governed workflow $\rightarrow$ upon Owner approval, an automated webhook provisions the corresponding Entra ID group / Unity Catalog / Purview policy.

14. **How would you define ROI for both tools?**
    * **Explanation:**
      * *Purview ROI:* Automated PII discovery across 100+ apps (avoiding DPDP fines), zero-effort Azure lineage capture, and low TCO via existing Microsoft enterprise agreements.
      * *Collibra ROI:* 60% faster RBI audit response times, elimination of manual regulatory reconciliation errors, and reusable certified data products across Risk and Finance.

15. **A bank has already implemented Collibra and is adopting Azure Data Lake, Azure Data Factory, Azure Databricks and Microsoft Purview. Would you replace Collibra or retain both?**
    * **Explanation:** **Retain both in a Coexistence Architecture.** Replacing Collibra would destroy established business glossaries, regulatory CDE mappings, and BPMN stewardship workflows that Purview cannot natively match; meanwhile, Purview provides superior native Azure/ADF/PII scanning.

16. **How would you define the authoritative source for each metadata category?**
    * **Explanation:**
      * *Technical Schemas, Automated PII Tags & Azure Lineage:* **Microsoft Purview**.
      * *Business Glossary, Regulatory CDEs, Ownership RACI, Workflows & Certification Status:* **Collibra**.

17. **How would you prevent conflicting ownership of business and technical metadata?**
    * **Explanation:** Enforce role separation in both tools: Technical Stewards manage Purview scan configurations and physical mappings, while Business Stewards manage Collibra definitions and approvals—synchronized via automated nightly API jobs.

18. **How would you establish a target-state architecture for both tools in a large bank?**
    * **Explanation:** Deploy Purview as the automated **Technical Metadata & Security Scanning Fabric** across on-prem (SHIR) and Azure, integrated via Collibra Edge/APIs into Collibra as the **Enterprise Governance Control Plane**—enforcing a single source of truth per metadata domain.

---

## 17. Enterprise Architecture & Governance – End-to-End Case Studies

1. **A bank has 100+ applications, multiple customer identifiers, fragmented ownership, poor data quality and inconsistent regulatory reporting. How would you design an enterprise-wide Data Governance transformation?**
   * **Executive Solution:**
     1. *Governance Setup:* Charter CDO-led Data Governance Council; establish 3-tier federated operating model; assign Domain Owners across Retail, Corporate, Risk, and Finance.
     2. *Target Architecture:* Build a Cloud Lakehouse (Bronze/Silver/Gold) + **Coexistence Customer MDM (`UCIC`)** + **Purview** (technical scanning/PII) + **Collibra** (glossary/CDEs/workflows).
     3. *Regulatory Stabilization:* Identify top 200 Regulatory CDEs, enforce automated DQ & GL reconciliation gates, and establish end-to-end column lineage for RBI ADF returns.

2. **How would you assess the current-state data governance maturity and define the target-state architecture?**
   * **Executive Solution:** Execute a 4-week DAMA-DMBOK / BCBS 239 maturity assessment across people, process, technology, and data quality (typically scoring Level 1.5–2.0 in fragmented banks), benchmark against peer D-SIBs, and define a Level 4 target-state architecture featuring automated lineage, MDM `UCIC`, and policy-as-code governance.

3. **How would you create a 12-month and three-year Data Governance roadmap?**
   * **Executive Solution:**
     * *12-Month Roadmap:* Q1 (Council, Policies, Collibra/Purview setup, Top 50 CDEs) $\rightarrow$ Q2 (Owners/Stewards, Glossary v1, Issue Workflow) $\rightarrow$ Q3 (Customer MDM `UCIC` & Automated Regulatory DQ/Lineage) $\rightarrow$ Q4 (Executive Scorecards & Mock RBI Audit).
     * *3-Year Roadmap:* Year 1 (Regulatory & Customer Master Stabilization) $\rightarrow$ Year 2 (Domain Data Products, Full DPDP Privacy Automation) $\rightarrow$ Year 3 (Federated Data Mesh/Fabric & Governed GenAI Copilots).

4. **An NBFC operates across Personal Loans, Business Loans, Vehicle Finance and Home Loans. How would you design Customer MDM?**
   * **Executive Solution:** Deploy **Coexistence Customer MDM** ingesting applicant/borrower feeds from all four product LOS/LMS platforms, resolving individuals and corporate entities into a single enterprise `UCIC`, and syncing the Golden Record back to all loan servicing and collections systems.

5. **How would you identify a unique customer across different systems?**
   * **Executive Solution:** Build an enterprise **Identity Cross-Reference (XREF) Hub** linking `UCIC` to `{PL_Cust_ID, BL_Cust_ID, VF_Cust_ID, HL_Cust_ID}` using government KYC anchors (`PAN`, `CKYC_ID`, `Corporate CIN/GSTIN`) combined with composite fuzzy matching (`Name + DOB + Mobile + PIN`).

6. **How would you define matching, merging and golden record survivorship rules?**
   * **Executive Solution:** *Matching:* Tier 1 Exact (`PAN` or `CKYC_ID`) auto-merges; Tier 2 Probabilistic (`Fuzzy Name >= 88%` + `Exact DOB` + `Mobile`) auto-merges; Tier 3 (`75–87%`) routes to Steward review, with negative rules preventing false merges across differing PANs. *Survivorship:* CKYC/CBS verified KYC fields win over LOS lead fields; latest OTP-verified contact details win for communication.

7. **How would you integrate Customer MDM with CKYC and credit bureau information?**
   * **Executive Solution:** During underwriting, MDM orchestrates real-time API calls to **CKYC Registry** (auto-populating verified OVD KYC attributes and capturing `CKYC_ID`) and **Credit Bureaus (CIBIL/Experian)** (linking bureau subject IDs to `UCIC` and storing total cross-product exposure).

8. **A bank cannot explain the source and transformation of figures reported to regulators. How would you establish end-to-end regulatory data lineage?**
   * **Executive Solution:** Inventory critical RBI returns $\rightarrow$ extract STTM logic $\rightarrow$ deploy automated SQL/ETL lineage scanners (Purview + Collibra Data Lineage) across CBS, LMS, Lakehouse, and Risk engines $\rightarrow$ stitch technical columns to regulatory report cells in Collibra $\rightarrow$ certify lineage with Stewards.

9. **How would you identify regulatory CDEs and implement source-to-target mappings?**
   * **Executive Solution:** Deconstruct each RBI return schedule (CRAR, NPA, LCR) into atomic input fields (`Tier-1 Regulatory CDEs`), register them in Collibra with approved formulas, and automate STTM generation directly from code/SQL parsers so documentation never drifts from production pipelines.

10. **How would you establish reconciliation and data quality controls for regulatory reporting?**
    * **Executive Solution:** Implement automated **"Hard Stop" Pre-Submission Gates** checking: (1) Source completeness/freshness; (2) CDE DQ rule pass rates ($\ge 99.8\%$); (3) Control-total reconciliation against Finance General Ledger (`Variance = 0`); and (4) Immutable report snapshot locking.

11. **An NBFC is migrating from legacy on-premises databases to a cloud-based Lakehouse architecture. How would you design the target-state architecture?**
    * **Executive Solution:** Design a **Medallion Cloud Lakehouse (Bronze/Silver/Gold)** on ADLS Gen2 + Databricks/Snowflake using open Delta/Iceberg formats, CDC ingestion from on-prem LMS/CBS, a canonical multi-product Lending Silver model, and Purview/Collibra governance deployed from Day 1.

12. **Would you recommend Data Mesh, Data Fabric or a centralized Lakehouse? Explain your decision.**
    * **Executive Solution:** For an NBFC migrating off legacy on-prem databases, recommend a **Centralized Cloud Lakehouse with Domain-Aligned Gold Marts**. Pure Data Mesh requires mature decentralized domain engineering teams that rarely exist during initial cloud migration, whereas a governed Lakehouse delivers rapid regulatory compliance, unified risk analytics, and lower TCO.

13. **How would you define domain boundaries and data products?**
    * **Executive Solution:** Organize Gold layer datasets around core lending value streams (*Customer 360 Product*, *Loan Origination Product*, *Portfolio Servicing & DPD Product*, *Collections Product*, *Regulatory & Finance Product*), each with a named Data Product Owner, YAML schema contract, and freshness/DQ SLAs.

14. **How would you establish metadata-driven governance during cloud migration?**
    * **Executive Solution:** Bake governance into the migration factory: no table migrates to the cloud without automated Purview schema registration, PII classification tagging, dynamic masking rules for sensitive columns, and CDE mapping in Collibra.

15. **Risk and Finance report different loan outstanding balances. How would you investigate and resolve the discrepancy?**
    * **Executive Solution:** Quantify variance by product/GL code $\rightarrow$ check 4 root causes: (1) *Batch cut-off timing*; (2) *Written-off/securitized account inclusion*; (3) *Accounting adjustments (Ind-AS EIR unamortized fees/accrued interest vs. contractual principal)*; (4) *ETL pipeline logic bug* $\rightarrow$ align definitions and automate daily reconciliation.

16. **How would you identify the authoritative source for loan outstanding?**
    * **Executive Solution:** Establish the **LMS General Ledger Sub-Ledger** (reconciled daily to ERP GL) as the single authoritative source of record for accounting principal balances, prohibiting downstream Risk or BI systems from recalculating balances from raw transaction logs independently.

17. **How would you establish business definitions, reconciliation rules and preventive controls?**
    * **Executive Solution:** Publish distinct, reconciled Glossary definitions in Collibra (`GL_Carrying_Amount` vs. `Credit_Exposure_EAD`), build a single shared **Finance-Risk Contract Snapshot** table in Silver, and enforce an automated daily reconciliation alert blocking downstream reporting if variance exceeds threshold.

18. **How would you communicate the issue to senior management?**
    * **Executive Solution:** Deliver an executive, solution-focused brief to CRO/CFO/CDO covering: (1) Exact rupee variance and confirmation of zero regulatory/financial misstatement impact; (2) Plain-English root cause (e.g., Ind-AS fee amortization vs. contractual principal); (3) Immediate manual reconciliation bridge; (4) Permanent automated fix date.

19. **How would you design a Customer 360 architecture across multiple banking applications?**
    * **Executive Solution:** Combine **Coexistence Customer MDM (`UCIC`)** + **Kafka Event Streaming** + **Lakehouse Gold Customer 360 Mart** + **Low-Latency ODS/API Layer**—unifying demographic Golden Records, real-time account/card balances, bureau scores, and interaction history for both CRM agents and ML personalization engines.

20. **How would you integrate enterprise architecture, MDM, Data Quality, Lineage, Catalog and Privacy into one governance framework?**
    * **Executive Solution:** Embed all six capabilities into a single **Governed Data Lifecycle**: *Architecture* defines the canonical Lakehouse/MDM blueprint $\rightarrow$ *Privacy* auto-classifies and masks PII at ingestion $\rightarrow$ *MDM* resolves `UCIC` $\rightarrow$ *Data Quality* gates enforce CDE thresholds $\rightarrow$ *Lineage* captures transformations $\rightarrow$ *Catalog (Purview + Collibra)* certifies and serves trusted assets to consumers.

---

## 18. Leadership, Strategy and Stakeholder Management

1. **How have you defined an enterprise data strategy?**
   * **Explanation:** Anchor the strategy on business and regulatory outcomes rather than technology buzzwords: (1) Assess current maturity & pain points; (2) Align 3-year target architecture (Lakehouse, MDM, Governance) directly to CEO/CRO/CFO priorities; (3) Define operating model, FinOps guardrails, and a phased 12–36 month execution roadmap with clear ROI metrics.

2. **How do you translate business objectives into data architecture initiatives?**
   * **Explanation:** Map every executive goal to a concrete data capability: e.g., *"Reduce NPA credit losses"* $\rightarrow$ Early Warning Signal (EWS) streaming data platform + unified `UCIC` group exposure MDM; *"Pass RBI inspection with zero observations"* $\rightarrow$ Automated CDE DQ gates + end-to-end column lineage.

3. **How would you present a Data Governance roadmap to the CIO and CDO?**
   * **Explanation:** Frame around **Risk Mitigation, Speed, and ROI**: present a crisp 1-page executive dashboard showing current regulatory/audit exposure, a phased quarterly delivery plan with clear milestones, resource/tool TCO, and measurable outcomes (hours saved, audit readiness, AI enablement).

4. **How do you prioritize multiple enterprise data initiatives?**
   * **Explanation:** Score initiatives on a transparent **Value vs. Risk/Urgency Matrix** ratified by the Data Governance Council—giving top priority to mandatory regulatory deadlines (RBI/BCBS 239/DPDP), followed by foundational enablers (`UCIC` MDM) and high-ROI business quick wins.

5. **How do you build consensus between Business, Risk, Finance, Compliance and IT?**
   * **Explanation:** Act as an objective **Enterprise Translator**: facilitate joint working sessions focused on shared outcomes, use concrete data profiling evidence rather than opinions, separate distinct semantic concepts in the Glossary so no team loses its needed view, and codify agreements in formal Data Contracts.

6. **How do you handle resistance from business stakeholders?**
   * **Explanation:** Replace governance jargon (*"DAMA-DMBOK compliance"*) with **WIIFM ("What's In It For Me")**: show how governance eliminates their monthly reconciliation fire-drills, automates audit evidence, and gives them faster, self-service access to trusted data.

7. **How do you establish accountability without direct authority?**
   * **Explanation:** Leverage **Institutional Mechanisms**: (1) Executive mandate from the CEO/CRO/CFO via the Data Governance Council; (2) Formal RACI embedded into annual manager KRAs; (3) Monthly transparent Domain DQ Scorecards reviewed at executive risk committees.

8. **How do you manage multiple vendors and implementation partners?**
   * **Explanation:** Retain **Enterprise Architecture, Metamodel Design, and Governance Ownership strictly in-house** (never outsource architecture authority); hold vendors to outcome-based milestones, strict Data Contracts, knowledge-transfer SLAs, and automated code/metadata quality gates.

9. **How do you evaluate data governance tools?**
   * **Explanation:** Run a weighted **Proof of Value (PoV)** using the bank's actual complex banking schemas and legacy SQL: evaluate (1) Hybrid scanning & SHIR security; (2) Automated SQL/column lineage accuracy; (3) BPMN workflow flexibility; (4) API extensibility; (5) Total Cost of Ownership (TCO) and vendor roadmap.

10. **How do you establish governance budgets and demonstrate ROI?**
    * **Explanation:** Frame the budget as **Risk Insurance + Productivity Multiplier**: quantify hard cost avoidance (RBI fines, audit remediation consulting fees), operational savings (15,000+ analyst hours reclaimed from manual reconciliations), and revenue uplift (higher cross-sell conversion from Customer 360).

11. **How do you define enterprise data architecture principles?**
    * **Explanation:** Co-author 8–10 crisp, actionable principles (*Statement, Rationale, Implications*) with senior architects, ratify them through the Architecture Review Board (ARB), and enforce them via automated CI/CD checks and project funding gates.

12. **How do you manage architecture exceptions?**
    * **Explanation:** Enforce a formal **Architecture Waiver Process**: any project requesting a tactical shortcut (e.g., temporary point-to-point extract) must submit a risk assessment, compensating security/DQ controls, remediation cost estimate, and a binding **6-to-12-month sunset date** approved by the ARB.

13. **How do you build and mentor a data architecture and governance team?**
    * **Explanation:** Build a blended team of **Domain Data Architects, Metadata/Catalog Engineers, and Governance Analysts**; establish weekly Architecture Guild reviews, pair junior architects with senior leads on regulatory use cases, and foster a culture of pragmatic, business-first engineering.

14. **How do you manage a failed data transformation initiative?**
    * **Explanation:** Conduct an objective, blameless **Post-Mortem**: identify root causes (typically over-ambitious "Big Bang" scope, lack of business ownership, or poor source data profiling), reset expectations transparently with leadership, descope to a high-value 90-day pilot, and rebuild trust through incremental delivery.

15. **What would be your first 90 days in a new Enterprise Data Architect or Data Governance Lead role?**
    * **Explanation:**
      * *Days 1–30 (Listen & Assess):* Interview CRO, CFO, CIO, Business Heads, and Internal Audit; inventory Tier-1 systems, Collibra/Purview maturity, and open RBI audit findings.
      * *Days 31–60 (Align & Launch Quick Win):* Revitalize Data Governance Council; ratify top 100 Regulatory/Customer CDEs; launch a high-impact 60-day Quick Win (e.g., automated lineage & DQ scorecard for NPA/CRAR reporting).
      * *Days 61–90 (Scale & Institutionalize):* Publish the 12-Month Target Architecture & Governance Roadmap; embed Purview/Collibra onboarding into mandatory SDLC release gates.

16. **How would you handle competing priorities between regulatory compliance and business transformation?**
    * **Explanation:** **Never treat them as mutually exclusive—build once, serve twice.** Design foundational initiatives (like `Customer MDM UCIC` and the `Cloud Lakehouse Silver Layer`) so they simultaneously satisfy RBI KYC/BCBS 239 mandates *and* power Customer 360 cross-sell analytics.

17. **How would you demonstrate the business value of Data Governance to senior leadership?**
    * **Explanation:** Speak in business outcomes rather than technical metrics: highlight faster loan turnaround times from trusted CKYC/MDM data, reduced credit losses from accurate group exposure tracking, faster month-end financial close, and clean RBI inspection reports.

18. **How would you establish a sustainable enterprise Data Governance operating model?**
    * **Explanation:** Avoid project-mode governance that dies when consultants leave: embed governance into **Business-As-Usual (BAU) DNA** via funded permanent Steward roles, automated policy-as-code in CI/CD pipelines, mandatory ARB release gates, and quarterly Data Governance Council reviews.