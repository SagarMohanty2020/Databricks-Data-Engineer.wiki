# Enterprise Databricks Architecture & Data Platform Design Handbook 
With Discussion of 57 Questions
*Targeting Senior Principal / Lead Data Architects (10+ Years Experience)*

---

## SECTION A: Enterprise Lakehouse Architecture

### 1. Design an enterprise lakehouse on Databricks for multiple business domains and source systems.

#### Architecture Blueprint
An enterprise multi-domain lakehouse requires strict isolation between storage accounts, compute isolation per domain, unified governance through Unity Catalog, and an automated deployment model.

```
+---------------------------------------------------------------------------------------------------------+
|                                    ENTERPRISE UNITY CATALOG METASTORE                                   |
|   +--------------------+  +--------------------+  +--------------------+  +-------------------------+  |
|   | Catalog: finance   |  | Catalog: supply    |  | Catalog: marketing |  | Catalog: common_cross   |  |
|   +--------------------+  +--------------------+  +--------------------+  +-------------------------+  |
+---------------------------------------------------------------------------------------------------------+
                                                     |
             +---------------------------------------+---------------------------------------+
             |                                       |                                       |
+--------------------------+            +--------------------------+            +--------------------------+
|  FINANCE DATA DOMAIN     |            |  SUPPLY CHAIN DOMAIN     |            |  ENTERPRISE SERVING      |
|  [ Dedicated VNet / Sub ]|            |  [ Dedicated VNet / Sub ]|            |  [ Databricks SQL Server]|
|                          |            |                          |            |                          |
|  Compute:                |            |  Compute:                |            |  Compute:                |
|  - Ingestion (Autoloader)|            |  - CDC Pipelines (DLT)   |            |  - Serverless SQL WH     |
|  - Modeling (Jobs Clust) |            |  - Feature Engineering   |            |  - BI Large Warehouse   |
|                          |            |                          |            |                          |
|  Storage (ADLS Gen2):    |            |  Storage (ADLS Gen2):    |            |  Storage:                |
|  - abfss://fin-bronze/   |            |  - abfss://sc-bronze/    |            |  - Federated Views /     |
|  - abfss://fin-silver/   |            |  - abfss://sc-silver/    |            |  - Gold Data Products    |
|  - abfss://fin-gold/     |            |  - abfss://sc-gold/      |            |                          |
+--------------------------+            +--------------------------+            +--------------------------+
```

#### Core Components
1. **Unified Identity & Governance**: Single account-level Unity Catalog metastore bound across multiple regional cloud subscriptions/tenants.
2. **Decoupled Physical Storage**: Each domain owns independent ADLS Gen2 / S3 storage accounts with private endpoints. Unity Catalog accesses them via isolated **Storage Credentials** and **External Locations**.
3. **Workspace Topologies**:
   * **Domain Workspaces**: Domain engineers work within dedicated workspaces (e.g., `ws-finance-prod`, `ws-supplychain-prod`).
   * **Central Consumption Workspace / SQL Warehouses**: Downstream reporting and BI users execute queries against serverless SQL warehouses connected across shared catalog views.

---

### 2. Explain the medallion architecture. When would you deviate from the Bronze-Silver-Gold pattern?

#### Standard Flow
* **Bronze**: Raw, append-only, immutable ingestion zone. Stores incoming source data with metadata columns (`_rescued_data`, `_ingest_timestamp`, `_source_file`).
* **Silver**: Validated, cleansed, enriched, and conforming zone. Standardizes schemas, resolves types, enforces data quality expectations, and performs deduplication and change data capture (CDC).
* **Gold**: Consumption-ready, aggregated business domain models. Modeled as dimensional star schemas, Data Vault marts, or specialized feature stores for BI and ML consumption.

#### Scenarios for Deviation
```
1. Streaming Telemetry / IoT Skip-Silver Pattern:
   [ IoT Sensors ] ===> (Kafka) ===> [ Bronze Raw ] ===> [ Gold Downsampled Aggregates ]
                                                 \
                                                  +-> (Bypasses row-level Silver curation
                                                       due to cost/volume of micro-events)

2. Read-Heavy Enterprise Semantic Virtualization:
   [ Core Silver ] ===> [ Dynamic Gold Metric Views / Semantic Virtual Layer ]
                        (No physical Gold Parquet files written;
                         relies on Photon / Materialized Views to save storage and I/O)

3. Raw Compliance Archival (Drop-through):
   [ Source Regulatory Feeds ] ===> [ Bronze Deep-Archive (Glacier/Cold Tier) ]
                                    (Zero processing downstream until subpoena/audit)
```

---

### 3. How would you separate storage, compute, workloads, and environments?

#### Multi-Tier Separation Strategy
```
+---------------+------------------------+------------------------+------------------------+
| Dimension     | Development (DEV)      | Staging / UAT (STAGE)  | Production (PROD)      |
+---------------+------------------------+------------------------+------------------------+
| Storage       | Isolated Cloud Storage | Isolated Cloud Storage | Isolated Cloud Storage |
|               | Account (dev-storage)  | Account (uat-storage)  | Account (prod-storage) |
| Compute       | Shared Auto-terminating| Job Clusters /         | Isolated Job Clusters, |
|               | All-Purpose Clusters   | Serverless Pipelines   | Serverless SQL, Zero   |
|               |                        |                        | Interactive Nodes      |
| Workspace     | dev-workspace.az.db    | uat-workspace.az.db    | prod-workspace.az.db   |
| Metastore Org | `catalog_dev`          | `catalog_stage`        | `catalog_prod`         |
+---------------+------------------------+------------------------+------------------------+
```

* **Storage Separation**: Enforce physical boundary separation via IAM/Role-based access controls to prevent accidental writes from lower environments to production buckets.
* **Compute Separation**: Production batch runs strictly on isolated Single-Node or Multi-Node ephemeral **Job Clusters** with distinct cluster policies. BI/Ad-hoc workloads run on autoscaling Serverless SQL Warehouses to isolate resource contention.
* **Network Separation**: Workspaces utilize customer-managed VNets/VPCs with private subnets, egress firewalls, and storage access via Azure Private Endpoints / AWS PrivateLink.

---

### 4. What criteria would you use to choose between a lakehouse, a traditional data warehouse, and a hybrid architecture?

| Evaluation Criteria | Lakehouse (Databricks) | Traditional EDW (Snowflake / Synapse) | Hybrid Architecture |
| :--- | :--- | :--- | :--- |
| **Data Types** | Structured, semi-structured, unstructured (audio, images, free text) | Predominantly structured and relational JSON | Structured in EDW; Raw & Unstructured in Lake |
| **Workload Diversity** | Unified: Streaming, Batch, SQL, ML, GenAI, and Feature Serving | Optimized heavily for SQL, BI, and fixed relational reporting | SQL in EDW; ML and heavy data transformation in Spark |
| **Open Standards** | Open formats (Delta, Parquet, Iceberg) preventing vendor lock-in | Proprietary storage formats; egress-expensive | Split formats; requires ongoing synchronization |
| **Scale vs Cost** | Low-cost object storage decoupled from elastic compute | High storage charges; compute bound to warehouse credits | High operational complexity; dual licensing costs |

**Architectural Recommendation**: Choose the **Lakehouse** as the primary default. Only choose a **Hybrid** topology when legacy regulatory requirements demand an existing on-premises EDW (e.g., Teradata) to serve legacy operational reports while the Lakehouse runs advanced analytics and ML.

---

### 5. How do you design a multi-tenant Databricks platform for multiple business units?

```
                                  ACCOUNT LEVEL (Unity Catalog)
                                                |
               +--------------------------------+--------------------------------+
               |                                                                 |
     WORKSPACE ISOLATION                                               COMPUTE CONTROLS
  [ ws-marketing-prod ]                                            - Cluster Policies per BU
  [ ws-finance-prod   ]                                            - Budget Policies per BU
  [ ws-operations-prod]                                            - Autoscaling caps & quotas
               |
               v
     STORAGE ACCESS CONTROLS
  - Catalog: marketing_prod  ==> External Location: adls://marketing/ (Marketing IAM Principal)
  - Catalog: finance_prod    ==> External Location: adls://finance/   (Finance IAM Principal)
```

1. **Workspace Boundary**: Deploy domain-specific workspaces per business unit to eliminate UI clutter, ensure distinct user access lists, and restrict development environments.
2. **Shared Central Catalog**: Connect all workspaces to a single **Unity Catalog** metastore. Cross-business-unit data sharing is managed through explicit SQL grants (`GRANT SELECT ON CATALOG finance.gold TO marketing_analysts`).
3. **Billing and Cost Chargeback**:
   * Assign workspace-level tags and configure **Databricks Budget Policies** with cost attribution tags (`CostCenter: BU-1049`).
   * Read consumption logs directly from `system.billing.usage` to automate internal showback/chargeback.

---

### 6. How would you support batch, streaming, BI, data science, and machine learning on the same platform?

```
+---------------------------------------------------------------------------------------+
|                                    SHARED STORAGE                                     |
|                           Delta Lake Tables (ACID, CDF, Time Travel)                 |
+---------------------------------------------------------------------------------------+
        ^                       ^                      ^                     ^
        |                       |                      |                     |
+----------------+     +----------------+     +----------------+     +----------------+
| STREAMING      |     | BATCH ETL      |     | BI & REPORTING |     | DS & ML        |
| - Delta Live   |     | - Workflows    |     | - Serverless   |     | - Databricks   |
|   Tables       |     | - Ephemeral    |     |   SQL Ware-    |       ML Runtimes    |
| - Autoloader   |     |   Job Clusters |         houses       |     | - MLflow       |
| - Low-latency  |     | - Photon Opti- |     | - Direct BI    |     | - Feature Store|
|   micro-batches|     |   mized nodes  |     |   Connectors   |     | - GPU Clusters |
+----------------+     +----------------+     +----------------+     +----------------+
```

* **Storage Level**: Standardize all storage on Delta Lake, which allows real-time streaming writers and high-concurrency SQL/BI readers to access the same table concurrently without read-write conflicts.
* **Compute Level**: Isolate workloads across distinct engines:
  * **Batch & Streaming**: Spark engine managed via Databricks Workflows or Delta Live Tables.
  * **BI & SQL**: Serverless SQL Warehouses leveraging the **Photon** vectorized C++ engine.
  * **Data Science & ML**: Databricks ML Runtimes configured with GPU drivers, distributed training libraries (TorchDistributor), and integrated with Unity Catalog Feature Store and MLflow model registries.

---

### 7. Explain domain-oriented data architecture and how you would apply data mesh principles with Databricks.

Data Mesh shifts data architecture from a centralized platform model to a decentralized, domain-driven architecture organized around four core pillars:

```
+---------------------------------------------------------------------------------------+
| 1. Domain Ownership: Business domains (e.g., Sales, Logistics) own their data end-to-end |
| 2. Data as a Product: Domain data is delivered with defined SLAs, schemas, and contracts |
| 3. Self-Serve Platform: Central team provides automated infrastructure (IaaC, UC, DLT)   |
| 4. Federated Governance: Central security policies enforced across decentralized domains  |
+---------------------------------------------------------------------------------------+
```

#### Databricks Implementation Pattern
1. **Domain Ownership**: Domains are allocated dedicated catalogs in Unity Catalog (`sales_domain`, `logistics_domain`). The domain team owns schema evolution, pipeline logic, and deployment.
2. **Data as a Product**: Products are exposed via curated schemas within the catalog. Metadata, documentation, and data quality metrics are published directly in Unity Catalog.
3. **Self-Serve Infrastructure**: The platform engineering team maintains Terraform blueprints and Databricks Asset Bundles (DABs), enabling domain teams to provision compliant clusters and pipelines without manual platform intervention.
4. **Federated Governance**: Global policies (tagging, attribute-based access control, row filters, column masks) are defined centrally by InfoSec and automatically applied across all domain catalogs.

---

### 8. How do you design for high availability, disaster recovery, and regional failure?

```
PRIMARY REGION (East US 2)                               SECONDARY REGION (Central US)
+------------------------------------+                  +------------------------------------+
| Workspace: ws-prod-east            |                  | Workspace: ws-prod-central (Standby)|
| Storage:   adls-east-prod          |                  | Storage:   adls-central-prod       |
+------------------------------------+                  +------------------------------------+
                  |                                                        |
                  |====== Storage Replication (Delta Deep Clone / GRS) ====>|
                  |                                                        |
                  +========= CI/CD Deployment of DABs / Workflows =========+
```

* **Control Plane DR**: Databricks manages multi-zone failover within a region. Cross-region disaster recovery requires deploying an active-passive or active-active workspace via Terraform.
* **Data Plane DR (Storage)**:
  * Use **Delta Deep Clone** on critical Gold tables to copy data asynchronously to a secondary storage account in the paired cloud region.
  * *Alternative*: Enable cloud-level asynchronous geo-redundant storage (GRS/CRR). Note: GRS can break Delta ACID log guarantees if JSON logs and Parquet files are replicated out of sequence. Deep Clone is the safer, recommended approach.
* **Metastore DR**: Unity Catalog supports account-level metastores. Workspaces in both regions bind to catalogs referencing regional disaster recovery storage locations.
* **Compute / Pipeline Failover**: Workflows are packaged as Databricks Asset Bundles (DABs) in Git. During a regional outage, CI/CD pipelines trigger deployment to the secondary region workspace, switching DNS routing.

---

### 9. What architecture decisions would you make for a platform handling petabytes of data?

1. **Storage Layout & Clustering**: Eliminate static directory-based partitioning (e.g., date hierarchies) on multi-billion-row tables. Transition completely to **Liquid Clustering (`CLUSTER BY`)** to avoid file skew and directory enumeration overheads.
2. **File Sizing & Data Skipping**: Configure target file sizes to 256MB–512MB (`delta.targetFileSize`). Ensure data skipping statistics collection is optimized for high-cardinality lookup columns.
3. **Shuffling & Network Bottlenecks**:
   * Enforce **Adaptive Query Execution (AQE)** with automatic partition coalescing and dynamic skew join resolution.
   * Standardize cluster hardware on memory-optimized, local NVMe SSD-backed instances (e.g., Azure E-series or AWS r5d/r6id) to support high-throughput intermediate shuffle spill.
4. **Metadata Scalability**: Rely exclusively on Unity Catalog's managed internal index to bypass cloud blob storage `LIST` API rate limits (`SlowDown` / HTTP 503 errors).

---

### 10. How do you balance standardization with the autonomy of individual data teams?

```
           CENTRAL PLATFORM TEAM                    EMPOWERED DOMAIN TEAMS
+-------------------------------------------+    +----------------------------------+
| - Enterprise Unity Catalog                |    | - Business Logic & Transform     |
| - Base Terraform Workspace Modules        |    | - Pipeline Scheduling (DABs)     |
| - Standardized Cluster Policies           | -> | - Custom Python/dbt Logic        |
| - Security, Encryption, and Auditing      |    | - Metric Views & Domain Schemas  |
| - Core Ingestion Frameworks (Auto Loader) |    | - Data Product SLA Guarantees    |
+-------------------------------------------+    +----------------------------------+
```

* **Non-Negotiable Standards**:
  * Infrastructure provisioning strictly via enterprise Terraform templates.
  * Access controls governed by Unity Catalog (no legacy table ACLs or IAM tokens).
  * Enforced cost guardrails using Cluster Policies.
* **Domain Autonomy**:
  * Freedom to choose pipeline frameworks (PySpark, SQL, Delta Live Tables, dbt-databricks).
  * Control over internal domain schema designs, release cadences, and business metrics.
  * Autonomous data access grants within domain catalogs, managed by designated domain stewards.

---

### 11. How do open table formats (Delta, Iceberg, UniForm) affect interoperability and vendor lock-in?

#### UniForm (Universal Format)
UniForm allows Delta Lake tables to be read as Apache Iceberg or Apache Hudi without duplicating the underlying data files.

```
+---------------------------------------------------------------------------------------+
|                                    DATA PLANE                                         |
|                    Single Shared Set of Parquet Data Files                            |
+---------------------------------------------------------------------------------------+
          |                                               |
          v                                               v
+-----------------------------+               +-----------------------------+
|    Delta Lake Transaction   |               |   Iceberg Metadata Files    |
|             Log             |               |   (Auto-generated by UniForm|
|      (_delta_log/*.json)    |               |    metadata translation)    |
+-----------------------------+               +-----------------------------+
          |                                               |
          v                                               v
  Databricks Photon Engine                     External Engines (Snowflake /
                                               Trino / AWS Athena)
```

* **Mitigating Vendor Lock-in**: Parquet remains the foundational storage layout. If an organization migrates away from Databricks, external query engines can read the Delta transaction log directly via open-source libraries or read translated Iceberg metadata via UniForm.
* **Architectural Strategy**: Write using Delta Lake to take advantage of native write performance, deletion vectors, and Liquid Clustering. Enable UniForm to allow external engines to read the tables as native Iceberg tables.

---

### 12. When would you use Lakehouse Federation instead of ingesting data into the lakehouse?

```
                      DATABRICKS UNITY CATALOG
                                  |
            +---------------------+---------------------+
            |                                           |
   [ Native Lakehouse ]                        [ Lakehouse Federation ]
   Physical Ingestion via Auto Loader           Zero-ETL Virtual Query
   - High-throughput analytics                  - Low-frequency operational lookups
   - Historical time-series                     - Sensitive sources that cannot leave VPC
   - Heavy data transformations                 - Quick exploration / POC
            |                                           |
     ADLS / S3 Storage                           Postgres / Snowflake / BigQuery
```

#### Selection Matrix
* **Use Lakehouse Federation when**:
  * Operational systems (e.g., PostgreSQL, Snowflake, Redshift) require real-time lookup queries without building complex CDC pipelines.
  * Regulatory or security restrictions forbid replicating source data outside its native boundary.
  * Validating data models during exploratory phases before committing to full ingestion pipelines.
* **Use Physical Lakehouse Ingestion when**:
  * Running analytics on large datasets ($> 100\text{ GB}$) where network bandwidth and source database IOPS would create bottlenecks.
  * Data requires historical snapshotting, point-in-time time travel, or machine learning model training.

---

### 13. How do you design the serving layer for AI/GenAI workloads (feature store, vector search, model serving)?

```
+---------------------------------------------------------------------------------------+
|                                  DATA PREPARATION                                     |
| Silver/Gold Tables ===> Streaming / Batch Feature Eng ===> Unity Catalog Feature Store|
+---------------------------------------------------------------------------------------+
                                                                 |
                                       +-------------------------+-------------------------+
                                       |                                                   |
                                       v                                                   v
                       +-------------------------------+                   +-------------------------------+
                       | VECTOR EMBEDDING PIPELINE     |                   | REAL-TIME FEATURE SERVING     |
                       | Unstructured Data (Docs, PDF) |                   | - Low-latency Online Store    |
                       |              |                |                   |   (DynamoDB / CosmosDB /      |
                       |              v                |                   |    Lakehouse Online Tables)   |
                       | Databricks Vector Search      |                   +-------------------------------+
                       | (HNSW Index / Auto-sync)      |                                   |
                       +-------------------------------+                                   |
                                       |                                                   |
                                       +-------------------------+-------------------------+
                                                                 |
                                                                 v
+---------------------------------------------------------------------------------------+
|                                    SERVING LAYER                                      |
| Databricks Model Serving (Serverless REST Endpoints)                                  |
| - Auto-scaling GPUs / CPUs                                                            |
| - Retrieves real-time features + Vector Search embeddings                             |
| - RAG orchestration powered by MLflow                                                 |
+---------------------------------------------------------------------------------------+
```

1. **Unity Catalog as the Feature Store**: Store batch and streaming features directly as Delta tables in Unity Catalog. Online Tables provide low-latency lookups for real-time model inference.
2. **Databricks Vector Search**: Automatically builds and updates vector indexes on Delta text tables using managed embedding endpoints (e.g., BGE, OpenAI, or custom LLMs) without separate operational infrastructure.
3. **Model Serving**: Host models on serverless inference endpoints with autoscaling to zero. The endpoint automatically queries the Vector Search index for RAG lookups, joins incoming payloads with Online Table features, and logs all inference inputs and outputs back to Delta Lake for monitoring.

---

## SECTION B: Data Modeling and Storage Strategy

### 14. How do you decide between dimensional modeling, Data Vault, and denormalized lakehouse tables?

```
Complexity / Agility Spectrum:
[ Denormalized Flat Tables ] <====> [ Dimensional (Kimball) ] <====> [ Data Vault 2.0 ]
- Fastest read performance         - Standard BI consumption         - Maximum auditability
- Higher data redundancy           - Conformed dimensions            - High join complexity
- Best for Ad-hoc & ML             - Enterprise-wide reporting       - Multi-source integration
```

* **Dimensional Modeling (Kimball - Fact & Dimension)**: Best for Gold enterprise serving layers where business analysts consume data via Power BI, Tableau, or Databricks SQL.
* **Data Vault 2.0 (Hubs, Links, Satellites)**: Best for complex Silver layers in enterprise environments that ingest data from dozens of source systems with conflicting schemas. Provides full auditability and separates structural keys from business attributes.
* **Denormalized Flat Tables (One Big Table - OBT)**: Best for large-scale analytics, ad-hoc queries, and machine learning pipelines. Eliminates shuffle joins and leverages Photon and columnar Parquet compression to maximize scan performance.

---

### 15. Design a dimensional model for a retail or financial reporting platform.

#### Financial Retail Banking Architecture (Star Schema)

```
                 +-----------------------------+
                 |     dim_account             |
                 +-----------------------------+
                 | account_sk (PK)             |
                 | account_id (Natural Key)    |
                 | account_type                |
                 | customer_sk (FK)            |
                 | is_current, start_dt, end_dt|
                 +-----------------------------+
                                | 1
                                |
                                | N
+--------------------+   +-----------------------------+   +--------------------+
|     dim_date       |   |      fact_transaction       |   |    dim_merchant    |
+--------------------+   +-----------------------------+   +--------------------+
| date_sk (PK)       |1  | transaction_id (Degenerate) |  1| merchant_sk (PK)   |
| full_date          |---| transaction_date_sk (FK)    |---| merchant_name      |
| fiscal_quarter     | N | account_sk (FK)             |N  | merchant_category  |
| fiscal_year        |   | merchant_sk (FK)            |   | city, country      |
+--------------------+   | transaction_amount          |   +--------------------+
                         | balance_after_transaction   |
                         +-----------------------------+
```

* **Facts**: `fact_transaction` tracks banking mutations at transaction grain. Modeled with Liquid Clustering on `(transaction_date_sk, account_sk)`.
* **Dimensions**:
  * `dim_account`: SCD Type 2 tracking historical changes to risk tiers and account types.
  * `dim_merchant`: SCD Type 1 tracking merchant master definitions.
  * `dim_date`: Conformed integer dimension (`YYYYMMDD`) to accelerate join filtering.

---

### 16. How do you manage SCD Type 1 and Type 2 at enterprise scale?

#### Enterprise SCD Type 2 Execution via Delta Lake
To avoid slow, full-table scans when managing billions of records, use a two-phase staging merge:

```sql
-- Step 1: Stage new records alongside changes that need their prior version expired
WITH staged_updates AS (
  -- Records that have changed: generate a record to expire the existing row
  SELECT 
    updates.customer_id as merge_key,
    updates.*
  FROM source_customer_updates updates
  JOIN silver.dim_customer target 
    ON updates.customer_id = target.customer_id AND target.is_current = true
  WHERE updates.hash_diff != target.hash_diff

  UNION ALL

  -- Historical inserts and the updated new versions to append
  SELECT 
    NULL as merge_key,
    updates.*
  FROM source_customer_updates updates
)
-- Step 2: Merge the staged updates into the dimension table
MERGE INTO silver.dim_customer AS target
USING staged_updates AS source
ON target.customer_id = source.merge_key AND target.is_current = true
-- Expire the existing active record
WHEN MATCHED AND source.hash_diff != target.hash_diff THEN
  UPDATE SET target.is_current = false, target.end_date = source.effective_date
-- Insert new version (alongside brand-new customers)
WHEN NOT MATCHED THEN
  INSERT (customer_id, address, segment, hash_diff, is_current, start_date, end_date)
  VALUES (source.customer_id, source.address, source.segment, source.hash_diff, true, source.effective_date, NULL);
```

* **Optimization Keys**:
  * Cluster target tables by `(customer_id, is_current)`.
  * Pre-compute a cryptographic hash (`sha2(concat_ws('||', colA, colB), 256)`) to speed up change-detection comparisons.
  * Enable **Deletion Vectors** to make the expiration step a soft-delete rather than rewriting entire Parquet files.

---

### 17. How would you implement a canonical data model across multiple source systems?

```
Source Systems                    Ingestion & Staging                 Canonical Silver Layer
+---------------+
| SAP ERP (Cust)| ----> [ Auto Loader ] ----> [ bronze.sap_customer ] ---\
+---------------+                                                         \
                                                                           +--> [ Canonical Transformation ]
+---------------+                                                         /     - Standardization (ISO-3166)
| Salesforce CRM| ----> [ Auto Loader ] ----> [ bronze.sfdc_contact ] ---/      - Global Identity Resolution
+---------------+                                                               - Schema Mapping
                                                                                       |
                                                                                       v
                                                                            [ silver.core_customer ]
                                                                            - global_party_id (UUID)
                                                                            - standard_tax_identifier
                                                                            - unified_address_struct
```

1. **Ingest Raw Structures (Bronze)**: Ingest sources directly into raw, source-aligned schemas without cross-source transformations.
2. **Standardize and Map (Staging)**: Transform source data into standard types (e.g., convert local dates to UTC, normalize telephone numbers to E.164, map country codes to ISO-3166).
3. **Identity Resolution**: Resolve source identities into a unified business key (`global_party_id`) using deterministic rule matching or probabilistic graph clustering.
4. **Canonical Serving (Silver)**: Write conformed records to shared domain tables (`silver.parties`, `silver.transactions`), ensuring downstream Gold models read from a unified schema.

---

### 18. How do you manage schema evolution and breaking changes in shared data products?

#### Contract-Based Evolution Architecture
* **Non-Breaking Changes** (Adding nullable columns, widening numeric types): Automatically handled by Delta Lake using `mergeSchema`:
  ```python
  df.write.format("delta").mode("append").option("mergeSchema", "true").saveAsTable("silver.orders")
  ```
* **Breaking Changes** (Dropping columns, changing data types, renaming fields):
  * **Semantic Versioning for Tables**: Treat tables as shared APIs. Introduce versioned names for breaking structural changes (e.g., promote `silver.orders_v1` to `silver.orders_v2`).
  * **View-Based Compatibility Layer**: Route downstream consumer queries through a view layer. Expose legacy column names from the new schema using view projections to give downstream teams a migration window.
  * **Deprecation Windows**: Broadcast deprecation timelines via Unity Catalog tags (`deprecation_date = '2026-12-31'`) to alert downstream consumers.

---

### 19. How do you determine partitioning, clustering, file sizing, and retention policies?

* **Partitioning**: Avoid traditional directory-based partitioning for tables smaller than 1 TB. Even for tables over 1 TB, avoid columns with cardinalities $> 10{,}000$ to prevent small-file proliferation and high cloud metadata overhead.
* **Liquid Clustering (`CLUSTER BY`)**: The modern default for Databricks tables. Cluster on 1 to 4 columns frequently used in query filters and join conditions:
  ```sql
  CREATE TABLE gold.orders CLUSTER BY (order_date, customer_id);
  ```
* **Target File Sizing**: Default target size is 128 MB to 512 MB. For scan-heavy Gold tables accessed by external SQL engines, set target file sizes to 512 MB or 1 GB to minimize file listing overhead:
  ```sql
  ALTER TABLE gold.orders SET TBLPROPERTIES (delta.targetFileSize = '536870912'); -- 512MB
  ```
* **Retention Policies**: Configure log retention and file deletion windows based on operational requirements:
  ```sql
  ALTER TABLE gold.orders SET TBLPROPERTIES (
    delta.logRetentionDuration = 'interval 30 days',
    delta.deletedFileRetentionDuration = 'interval 7 days'
  );
  ```

---

### 20. How would you design data contracts between ingestion and consumption teams?

```
                       DATA CONTRACT BOUNDARY
                       
   PRODUCER PIPELINE                         CONSUMER SPECIFICATION
+-----------------------+                 +----------------------------+
| Software Service /    |                 | Expected Schema & Types    |
| Upstream Ingestion    |                 | Nullability Constraints    |
| Team                  |                 | Distribution Limits        |
+-----------------------+                 | Freshness SLA (< 15 mins)  |
           |                              +----------------------------+
           v                                            |
+-------------------------------------------------------v--------------+
|                         CONTRACT VALIDATION LAYER                     |
| - CI/CD Schema Validation (Pre-Commit / Release checks)              |
| - Delta Live Tables Expectations:                                     |
|   @dlt.expect_or_fail("contract_chk", "amount > 0 AND id IS NOT NULL")|
| - Great Expectations / Soda Checks                                    |
+----------------------------------------------------------------------+
           |
           +---> Passes: Writes to Silver Data Product Table
           |
           +---> Fails:  Routes to Quarantine Queue + Alerts PagerDuty
```

#### Contract Definition Artifact (YAML)
Contracts are versioned in Git repositories alongside application code:
```yaml
contract_version: 1.2.0
dataset: gold.finance_invoices
owner: billing-platform-team@enterprise.com
sla:
  freshness_hours: 1
  max_missing_records: 0
schema:
  - name: invoice_id
    type: string
    nullable: false
    tests: [unique, not_null]
  - name: invoice_total
    type: decimal(18,2)
    nullable: false
    tests: ["value >= 0.00"]
```

---

### 21. How do you handle master data, reference data, and inconsistent business keys?

1. **Reference Data Management (RDM)**: Store canonical reference lookup tables in a shared Unity Catalog (`common_reference.geography`, `common_reference.currencies`). Manage and update these reference sets using version-controlled CSV/dbt seed workflows.
2. **Master Data Management (MDM) Survivorship Rules**: When combining overlapping records from multiple source systems, define deterministic survivorship rules:
   ```sql
   -- Source priority survivorship logic: Salesforce takes precedence over SAP
   COALESCE(sfdc.contact_email, sap.email_address, 'UNKNOWN') AS verified_email
   ```
3. **Surrogate Key Generation**: Decouple operational system keys from internal analytical identifiers. Generate surrogate keys using distributed, deterministic cryptographic hashes:
   ```sql
   sha2(concat_ws('||', COALESCE(source_system_id, ''), COALESCE(business_key, '')), 256) AS enterprise_sk
   ```

---

### 22. How do you design semantic layers / metric views so that KPIs are defined once and reused?

```
+---------------------------------------------------------------------------------------+
|                                    GOLD DATA MARTS                                    |
|              gold.fact_orders, gold.dim_product, gold.dim_customer                    |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                        DATABRICKS METRIC VIEWS / SEMANTIC LAYER                       |
| - Central business logic: Standardize equations for MRR, Churn, ARR, Gross Margin    |
| - Built-in dimensional filtering, access controls, and measure aggregations           |
+---------------------------------------------------------------------------------------+
                                           |
              +----------------------------+----------------------------+
              |                                                         |
              v                                                         v
   Power BI / Tableau (Direct Lake / DirectQuery)       Ad-hoc SQL & AI BI Assistants
```

* **Implementation Pattern**: Avoid defining critical metrics directly in BI tool reporting layers (e.g., Power BI DAX or Tableau calculated fields), which leads to logic drift across teams.
* **Semantic Layering via Unity Catalog**: Define metrics in centralized **Metric Views** or semantic models using dbt-metricflow or Cube.js on top of Databricks SQL Warehouses.

```sql
CREATE OR REPLACE VIEW gold.v_metric_sales_performance AS
SELECT 
  d.fiscal_year,
  d.fiscal_quarter,
  p.product_category,
  SUM(f.net_amount) AS total_revenue,
  -- Canonical KPI definition
  (SUM(f.net_amount) - SUM(f.cost_amount)) / NULLIF(SUM(f.net_amount), 0) AS gross_margin_percentage
FROM gold.fact_transactions f
JOIN gold.dim_date d ON f.transaction_date_sk = d.date_sk
JOIN gold.dim_product p ON f.product_sk = p.product_sk
GROUP BY ALL;
```

---

### 23. How do you model for both point-in-time (as-of) reporting and current-state reporting?

```
Two-Pronged Analytical Model:
1. Current-State Reporting: Reads dim_customer WHERE is_current = true (Fast, un-versioned lookups)
2. Point-In-Time Reporting: Joins fact records to dim_customer records valid at event occurrence time
```

```sql
-- Point-in-time join pattern matching transaction date against dimension validity ranges
SELECT 
  t.transaction_id,
  t.transaction_timestamp,
  t.transaction_amount,
  c.customer_name,
  c.credit_risk_tier -- Reflects credit tier AT THE EXACT MOMENT of transaction
FROM silver.fact_transactions t
JOIN silver.dim_customer_scd2 c 
  ON t.customer_id = c.customer_id
  AND t.transaction_timestamp >= c.effective_start_date
  AND (t.transaction_timestamp < c.effective_end_date OR c.effective_end_date IS NULL);
```

* **Performance Optimization**: Joining fact tables to historical SCD Type 2 dimensions on timestamp intervals can trigger expensive range joins. Address this by building an intermediate **Point-in-Time (PIT) lookup table** containing daily pre-resolved surrogate keys for high-frequency analysis paths.

---

## SECTION C: Governance, Security, and Compliance

### 24. Explain Unity Catalog architecture and its role in enterprise governance.

```
+---------------------------------------------------------------------------------------+
|                                    CONTROL PLANE                                      |
|                                                                                       |
|   +-------------------------------------------------------------------------------+   |
|   |                       UNITY CATALOG CENTRAL METASTORE                         |   |
|   | - Unified 3-Level Namespace (catalog.schema.table)                           |   |
|   | - Centralized Access Control (ANSI SQL Grants)                                |   |
|   | - Central Data Lineage Tracking & System Tables                               |   |
|   | - Identity Sync (SCIM via Entra ID / Okta)                                    |   |
|   +-------------------------------------------------------------------------------+   |
|                                           |                                           |
+-------------------------------------------|-------------------------------------------+
                                            | Secured Metadata & Authorization
                                            v
+---------------------------------------------------------------------------------------+
|                       DATA PLANE (Customer Cloud Subscription)                        |
|                                                                                       |
|   +-----------------------+     +-----------------------+     +-------------------+   |
|   | Dev Workspace         |     | Stage Workspace       |     | Prod Workspace    |   |
|   | - Interactive Clusters|     | - DLT Pipelines       |     | - Serverless SQL  |   |
|   +-----------------------+     +-----------------------+     +-------------------+   |
|                                           |                                           |
|                                           v                                           |
|       +-----------------------------------------------------------------------+       |
|       | Cloud Storage (ADLS Gen2 / S3) - Access via Storage Credentials       |       |
|       +-----------------------------------------------------------------------+       |
+---------------------------------------------------------------------------------------+
```

* **Core Principles**: Unity Catalog runs within the Databricks control plane and serves as a centralized governance layer across workspaces.
* **Key Components**:
  * **Three-Level Namespace**: References data using the standard `catalog.schema.table` hierarchy, replacing legacy two-level namespaces (`default.table`).
  * **Identity Federation**: Synchronizes enterprise groups and users directly at the account level (via Azure Entra ID or Okta SCIM) rather than managing credentials independently in each workspace.
  * **Storage Credentials & External Locations**: Encapsulates cloud identity permissions (Managed Identities or AWS IAM Roles) within storage credentials, decoupling end-user identity from physical storage keys.

---

### 25. How would you design catalogs, schemas, permissions, and ownership across business domains?

#### Catalog Organization Pattern
Standardize catalogs using an **Environment_Domain** naming convention:

```
Metastore
  |-- prd_finance_catalog/
  |     |-- raw_invoices/        (Bronze)
  |     |-- curated_general_ledger/ (Silver)
  |     |-- mart_financial_ratios/ (Gold)
  |-- prd_marketing_catalog/
  |-- dev_finance_catalog/
```

#### Ownership and Permission Model
* Catalogs are owned by **Domain Service Principals** or Domain Lead Groups (not individual user accounts).
* Follow the principle of least privilege, managing permissions using standard ANSI SQL grants:

```sql
-- Grant catalog usage to marketing analysts
GRANT USAGE ON CATALOG prd_finance_catalog TO `marketing_analyst_group`;

-- Grant schema access
GRANT USAGE ON SCHEMA prd_finance_catalog.mart_financial_ratios TO `marketing_analyst_group`;

-- Grant read access strictly to curated Gold views
GRANT SELECT ON VIEW prd_finance_catalog.mart_financial_ratios.v_quarterly_spend TO `marketing_analyst_group`;
```

---

### 26. How would you implement row-level security, column masking, and least-privilege access?

```
+---------------------------------------------------------------------------------------+
|                                  USER QUERY EXECUTION                                 |
|                       SELECT * FROM gold.customer_360;                                |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                              UNITY CATALOG AUTHORIZATION                              |
|                                                                                       |
|   ROW-LEVEL FILTER FUNCTION:                                                          |
|   IS_ACCOUNT_GROUP_MEMBER('finance_emea')                                             |
|        |                                                                              |
|        +---> True  ===> Returns EMEA Rows                                             |
|        +---> False ===> Returns Only Authorized Regional Rows                         |
|                                                                                       |
|   COLUMN-LEVEL MASKING FUNCTION:                                                      |
|   CASE WHEN IS_ACCOUNT_GROUP_MEMBER('pii_access') THEN ssn ELSE 'XXX-XX-XXXX' END     |
+---------------------------------------------------------------------------------------+
```

#### Code Implementation
```sql
-- 1. Create a Column Masking Function
CREATE OR REPLACE FUNCTION masks.mask_ssn(ssn STRING)
RETURN CASE 
  WHEN IS_ACCOUNT_GROUP_MEMBER('compliance_officers') THEN ssn
  ELSE CONCAT('XXX-XX-', RIGHT(ssn, 4))
END;

-- 2. Apply the Mask to a Table Column
ALTER TABLE silver.customers ALTER COLUMN ssn SET MASK masks.mask_ssn;

-- 3. Create a Row Filter Function
CREATE OR REPLACE FUNCTION filters.region_filter(region STRING)
RETURN 
  IS_ACCOUNT_GROUP_MEMBER('global_executives') OR 
  (IS_ACCOUNT_GROUP_MEMBER('emea_sales') AND region = 'EMEA') OR
  (IS_ACCOUNT_GROUP_MEMBER('apac_sales') AND region = 'APAC');

-- 4. Apply the Row Filter to the Table
ALTER TABLE silver.customers SET ROW FILTER filters.region_filter ON (region);
```

---

### 27. How do you manage sensitive data, PII, encryption, and auditability?

1. **Encryption**:
   * **In-Transit**: Enforce TLS 1.3 across all cluster nodes and client endpoints.
   * **At-Rest**: Encrypt cloud storage buckets using customer-managed keys (CMK) stored in Azure Key Vault or AWS KMS, with annual key rotation policies.
   * **Double Encryption**: Enable local DBFS/scratch disk encryption using transient keys.
2. **PII Management (Crypto-Shredding)**:
   * Encrypt user identities using a keyed cryptographic algorithm before writing to Bronze tables:
     $$\text{Encrypted ID} = E(\text{Clear Text ID}, K_{\text{user}})$$
   * Store individual user encryption keys ($K_{\text{user}}$) in an external, access-controlled key management service.
   * To execute a GDPR/CCPA deletion request, delete the user's specific key $K_{\text{user}}$, rendering all associated downstream data permanently unrecoverable without requiring complete historical Delta table rewrites.
3. **Auditability**: Ingest `system.access.audit` telemetry to monitor all queries, access attempts, and permission grants.

---

### 28. How would you implement end-to-end lineage and data discovery?

```
Source File (S3) ===> Bronze Table ===> Silver View ===> Gold Table ===> BI Dashboard
       \                                                                      /
        +--------------------------------------------------------------------+
                                          |
                                          v
                      [ UNITY CATALOG AUTOMATED LINEAGE ENGINE ]
                      - Column-Level Lineage
                      - Query Execution Lineage
                      - Notebook, DLT, and Job Run Tracking
```

* **Automated Lineage Capture**: Unity Catalog traces table and column lineage at the AST parsing level during runtime across interactive sessions, DLT pipelines, and SQL Warehouses without requiring external agents.
* **Data Discovery**: Enrich data products with descriptions, Markdown documentation, and business definitions directly within Unity Catalog. Leverage automated classification tags to identify sensitive attributes:
  ```sql
  COMMENT ON TABLE gold.fact_revenue IS 'Verified financial revenue fact table; audited quarterly by financial governance';
  ```

---

### 29. How do you enforce governance without creating bottlenecks for engineering teams?

```
                         ENGINEERING BOTTLENECK REMOVAL
                         
   MANUAL GOVERNANCE (Anti-Pattern)                 AUTOMATED GOVERNANCE (Scalable)
+------------------------------------+           +------------------------------------+
| 1. Submit ticket for table creation |           | 1. Terraform provisions catalogs   |
| 2. Security review meeting          |    ===>   | 2. RBAC via Entra ID groups        |
| 3. Manual SQL grant scripts        |           | 3. Automated quality checks in DLT |
| 4. Audit via manual log export     |           | 4. System tables monitor policies  |
+------------------------------------+           +------------------------------------+
```

* **Self-Service via Infrastructure as Code (IaC)**: Provide engineering teams with reusable Terraform templates for catalogs, schemas, and service principals, automating environment provisioning through CI/CD pipelines.
* **Role-Based Group Synchronization**: Assign permissions to functional Entra ID/Okta security groups (e.g., `grp-dataeng-supplychain`, `grp-bi-finance`) rather than individual developers.
* **Policy Inheritance**: Take advantage of permission inheritance across Unity Catalog namespaces:
  ```
  CATALOG (USAGE) -> SCHEMA (USAGE, CREATE) -> TABLES (SELECT, MODIFY)
  ```
  Granting permissions at the catalog or schema level avoids the need to manage individual grants for hundreds of downstream tables manually.

---

### 30. What is your approach to data retention, deletion requests, and regulatory compliance?

```
                             GDPR / CCPA PIPELINE
                                       |
                     [ Ingestion of Deletion Request ]
                                       |
                                       v
                    +------------------------------------+
                    | 1. Soft-Delete Target Current Rows |
                    |    (MERGE / DELETE with DVs)       |
                    +------------------------------------+
                                       |
                                       v
                    +------------------------------------+
                    | 2. Re-write Active Parquet Blocks  |
                    |    (Run OPTIMIZE to purge deleted  |
                    |     rows from storage files)       |
                    +------------------------------------+
                                       |
                                       v
                    +------------------------------------+
                    | 3. Purge Historical Commits        |
                    |    (VACUUM table RETAIN 0 HOURS)   |
                    +------------------------------------+
```

1. **Transaction Log Retention**: Set `delta.deletedFileRetentionDuration = 'interval 7 days'` to support regular time-travel needs while maintaining compliance deletion timelines.
2. **Handling Deletions**:
   * Run targeted delete statements across Bronze, Silver, and Gold tables using primary keys.
   * Run `OPTIMIZE` to consolidate files and remove deleted rows from storage blocks.
   * Run `VACUUM` with a zero-hour retention period (after temporarily disabling safety checks) to remove historical Parquet files containing the deleted records.

---

### 31. How would you establish a data quality and observability framework across hundreds of pipelines?

```
+---------------------------------------------------------------------------------------+
|                                PIPELINE EXECUTION (DLT)                               |
|   @dlt.expect_or_quarantine("valid_amt", "amount > 0")                                |
|   @dlt.expect_or_fail("valid_key", "customer_id IS NOT NULL")                         |
+---------------------------------------------------------------------------------------+
                                           |
                                           v Metrics Published to Event Log
+---------------------------------------------------------------------------------------+
|                           CENTRAL MONITORING & OBSERVABILITY                          |
|                                                                                       |
|   1. Lakehouse Monitoring: Auto-calculates data profile, null counts, distribution drift|
|   2. System Event Log: Ingests run-level data quality validation metrics              |
|   3. Anomaly Detection: Flags unexpected volume drops or schema drift                 |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                     ALERTING (PagerDuty / Slack / Datadog Webhooks)                   |
+---------------------------------------------------------------------------------------+
```

* **Databricks Lakehouse Monitoring**: Enable managed monitors on critical Silver and Gold tables to track data profiles, distribution drift, and missingness metrics over time without writing custom aggregation queries.
* **Automated Quarantine Patterns**: Route non-compliant records to quarantine tables for analysis rather than stopping execution, ensuring operational pipelines continue processing healthy data.

---

### 32. How do you use Delta Sharing for internal and external data sharing, and what are its security considerations?

```
                                  DATA PROVIDER (Databricks)
                                               |
                   +---------------------------+---------------------------+
                   |                                                       |
         DATABRICKS-TO-DATABRICKS                                OPEN DELTA SHARING
         (Direct Metastore Sharing)                              (External Consumer)
                   |                                                       |
                   v                                                       v
        Target Databricks Workspace                             External Tools / Platforms
        - No credentials exchanged                              (Python, Power BI, Apache Spark)
        - Unity Catalog manages access                          - Token-based bearer authentication
        - Zero data movement                                    - Read via secure pre-signed URLs
```

* **Core Concept**: Delta Sharing is an open standard for securely sharing live data across platforms without copying files to intermediate locations.
* **Internal Sharing**: Share live data between independent Unity Catalog metastores across regions or cloud providers without data duplication.
* **External Sharing**: Authorize external consumers using temporary credential files. External clients query the Delta Sharing server, which authenticates the token and issues short-lived pre-signed cloud storage URLs for reading data files directly.
* **Security Controls**:
  * Set short token expiration windows for external shares (e.g., 30 to 90 days).
  * Enforce IP-restricted access lists on Delta Sharing endpoints.
  * Audit all read operations using `system.access.audit` to monitor external data consumption.

---

### 33. How do you use tags, ABAC (attribute-based access control), and data classification in Unity Catalog?

* **Data Classification & Tagging**: Apply classification tags to schemas, tables, and columns to identify sensitive data categories:
  ```sql
  ALTER TABLE silver.customers ALTER COLUMN ssn SET TAGS ('PII' = 'True', 'Confidentiality' = 'Restricted');
  ```
* **Attribute-Based Access Control (ABAC)**: Dynamically control user access using policy functions based on user attributes and data tags, avoiding the need to maintain explicit user-by-user permissions across tables.

```sql
-- Governance Policy: Restrict access to columns tagged as 'Restricted'
CREATE OR REPLACE FUNCTION masks.abac_pii_mask(col_value STRING)
RETURN CASE
  WHEN IS_ACCOUNT_GROUP_MEMBER('compliance_team') THEN col_value
  WHEN CURRENT_USER() = 'service_principal_auditor' THEN col_value
  ELSE '***REDACTED***'
END;
```

---

## SECTION D: Platform Engineering and Optimization

### 34. How do you choose between serverless, classic compute, SQL warehouses, and specialized compute?

```
                           COMPUTE SELECTION FLOWCHART
                                        |
                            What is the workload type?
                                        |
     +-----------------+----------------+----------------+-----------------+
     |                 |                                 |                 |
     v                 v                                 v                 v
[ Pure BI / SQL ]   [ Standard ETL Pipelines ]     [ ML / Deep Learning ] [ Long-running Streaming ]
     |                 |                                 |                 |
Serverless SQL      Serverless Compute for Jobs     Classic Compute with   Classic Job Clusters
Warehouses          or Classic Job Clusters         GPU instances (A100)   (Reserved instances /
(Fast spin-up,      (Cost-efficient, short-lived,   with ML Runtimes       spot instances to
Photon-accelerated) auto-scaling)                                          control continuous costs)
```

| Compute Category | Provisioning Time | Architectural Sweet Spot | Trade-offs |
| :--- | :--- | :--- | :--- |
| **Serverless SQL** | $< 15$ seconds | BI queries, Tableau/Power BI, Ad-hoc SQL | No custom JVM/native library configuration |
| **Serverless for Jobs** | $< 20$ seconds | Automated batch ETL, python transformations | Limited to supported runtimes and packages |
| **Classic Job Clusters** | 3 to 6 minutes | Heavy distributed jobs with custom network needs | Longer cluster spin-up times |
| **Classic All-Purpose** | 3 to 6 minutes | Collaborative data science and ad-hoc exploratory work | High risk of idle compute costs if left running |

---

### 35. How do you implement infrastructure as code and automated workspace provisioning?

#### Terraform Module Structure
Deploy Databricks infrastructure using a layered Terraform architecture to separate platform provisioning from workspace configuration:

```
terraform-root/
  |-- modules/
  |     |-- networking/        (VNets, Subnets, NSGs, Private Endpoints)
  |     |-- unity_catalog/     (Access Connectors, Storage Credentials, Metastore)
  |     |-- workspace/         (Databricks Workspace, CMK Keys, Storage Accounts)
  |     |-- policy_grants/     (Cluster Policies, UC Catalog definitions, Entra Sync)
  |-- environments/
        |-- dev/               (Environment-specific tfvars)
        |-- prod/
```

```hcl
# Example: Deploying an Enterprise Unity Catalog Metastore Assignment
resource "databricks_metastore_assignment" "this" {
  workspace_id         = azurerm_databricks_workspace.prod_ws.workspace_id
  metastore_id        = databricks_metastore.enterprise_metastore.id
  default_catalog_name = "prd_enterprise_catalog"
}
```

---

### 36. What is your approach to CI/CD, environment promotion, and configuration management?

```
+---------------------------------------------------------------------------------------+
|                                    DEVELOPMENT                                        |
| Developer Branch in Git ===> Code in Databricks Repos / Local IDE ===> PR Opened      |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                                AUTOMATED CI (GitHub Actions)                          |
| - Pre-commit hooks validate formatting (Black, Flake8)                                |
| - Bundle validation: `databricks bundle validate -t stage`                           |
| - Run Unit Tests (pytest on ephemeral compute)                                       |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                           STAGING DEPLOYMENT & INTEGRATION TESTS                      |
| - Deploy via Databricks Asset Bundles (DABs) to Staging Workspace                     |
| - Execute end-to-end integration tests using shallow-cloned production tables         |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                                 PRODUCTION RELEASE                                    |
| Merge to main ===> Tag Release ===> Deploy DABs to Production via Service Principal   |
+---------------------------------------------------------------------------------------+
```

* **Databricks Asset Bundles (DABs)**: Standardize all pipeline deployments using DABs (`databricks.yml`). Treat all notebooks, wheel files, and pipeline configurations as version-controlled code artifacts deployed using service principals.
* **Environment Promotion**: Move pipelines through dev, staging, and production environments using parameterized configuration files that map to the appropriate catalog names and storage paths for each tier.

---

### 37. How would you design workload isolation for competing ETL and BI workloads?

```
                                  INCOMING WORKLOADS
                                           |
            +------------------------------+------------------------------+
            |                                                             |
            v                                                             v
    [ ETL & INGESTION ]                                           [ ANALYTICS & BI ]
            |                                                             |
            v                                                             v
  - Ephemeral Job Clusters                                      - Serverless SQL Warehouses
  - Isolated Virtual Networks                                   - Auto-scaling clusters (Min: 1, Max: 10)
  - Memory-optimized compute                                    - Photon Engine enabled
  - Writes data to Silver/Gold Delta Tables                     - Query result caching
            |                                                             |
            +------------------------------+------------------------------+
                                           |
                                           v
                          [ SHARED DELTA STORAGE ENGINE ]
                Concurrency managed via Optimistic Concurrency Control
```

* **Compute Isolation**: Decouple workloads by hosting ETL jobs on dedicated **Job Clusters** and BI users on **Serverless SQL Warehouses**. This prevents heavy batch write jobs from starving interactive BI queries of compute capacity.
* **Storage Concurrency**: Leverage Delta Lake's **Optimistic Concurrency Control (OCC)** to allow readers and writers to access the same tables simultaneously without locking storage resources.

---

### 38. How do you measure and optimize platform cost per data product or business domain?

#### Cost Attribution Architecture
Query the Databricks system billing tables to analyze usage across workspaces, tags, and data products:

```sql
-- Track daily cost by Data Product using workspace tags
SELECT 
  usage_date,
  custom_tags['DataProduct'] AS data_product_name,
  custom_tags['OwnerDomain'] AS domain_name,
  sku_name,
  SUM(usage_quantity) AS total_dbus,
  -- Calculate cost using negotiated contract DBU pricing
  SUM(usage_quantity * 0.40) AS estimated_usd_cost
FROM system.billing.usage
WHERE custom_tags['DataProduct'] IS NOT NULL
GROUP BY ALL
ORDER BY usage_date DESC, estimated_usd_cost DESC;
```

#### Cost Optimization Strategies
* Set aggressive auto-termination limits (15–20 minutes) on interactive development clusters.
* Transition recurring batch jobs from All-Purpose clusters to ephemeral **Job Clusters** (which run at roughly 50% lower DBU rates).
* Replace single-node interactive clusters running repetitive queries with shared, autoscaling SQL Warehouses to take advantage of query caching.

---

### 39. How would you design platform monitoring, service-level objectives, and operational ownership?

```
+---------------------------------------------------------------------------------------+
|                                    DATA PRODUCERS                                     |
|              Pipelines emit execution metrics, task latencies, and row counts        |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                             CENTRAL LOGGING & METRICS HUB                             |
| - Databricks System Tables (`system.lakeflow.jobs`, `system.compute.clusters`)        |
| - Diagnostic settings stream JSON logs to Azure Log Analytics / Datadog               |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                           SERVICE LEVEL OBJECTIVE (SLO) ENGINE                        |
|                                                                                       |
|   Gold Serving Freshness SLO: $SLA_{\text{delivery}} \le 07:00\text{ AM EST}$         |
|   Platform Error Budget:      $< 0.1\%$ failed jobs per rolling 30-day window         |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                     INCIDENT RESPONSE (PagerDuty / IT Service Alerts)                 |
+---------------------------------------------------------------------------------------+
```

* **Operational Ownership**: Establish a shared responsibility model where the central platform team manages workspace uptime and infrastructure health, while individual domain teams own pipeline execution, data freshness, and data quality SLAs.

---

### 40. How do you standardize reusable ingestion frameworks and shared engineering libraries?

```
+---------------------------------------------------------------------------------------+
|                        CENTRAL DATA PLATFORM ENGINEERING REPO                         |
|                                                                                       |
|   enterprise_framework_core/                                                          |
|     |-- autoloader/      (Unified wrapper handling standard schema evolution)         |
|     |-- scd/             (Standardized SCD Type 1 & 2 Merge functions)                |
|     |-- security/        (PII encryption and tokenization routines)                   |
|     |-- telemetry/       (Custom metrics logging to system tables)                    |
+---------------------------------------------------------------------------------------+
                                           |
                                           v Packaged as Python Wheel
+---------------------------------------------------------------------------------------+
|                      ENTERPRISE ARTIFACT REPOSITORY (Azure DevOps / JFrog)           |
+---------------------------------------------------------------------------------------+
                                           |
                                           v Installed via Cluster Policy
+---------------------------------------------------------------------------------------+
|                             DOMAIN PIPELINE DEPLOYMENT                                |
|   import enterprise_framework_core as efc                                             |
|   efc.autoloader.ingest_source(source_path="...", target_table="...")                 |
+---------------------------------------------------------------------------------------+
```

* **Standardizing Core Logic**: Package shared engineering logic into enterprise-wide Python wheels. Install these wheels across cluster nodes automatically using **Cluster Policies** to ensure all teams use approved ingestion, deduplication, and logging methods.

---

### 41. How would you evaluate new Databricks features before enterprise-wide adoption?

1. **Architecture Advisory Council**: Review vendor roadmap announcements and assess architectural alignment against company strategy and compliance requirements.
2. **Sandbox Environment Testing (Proof of Concept)**: Enable preview features strictly within an isolated sandbox environment. Run synthetic workloads to validate performance improvements, cost profiles, and reliability.
3. **Security Assessment**: Verify identity integration, encryption boundaries, and audit logging coverage with the enterprise InfoSec team.
4. **Gradual Enterprise Rollout**:
   * Pilot the feature with a designated domain team.
   * Document implementation patterns and create standard Terraform deployment modules.
   * Provide training sessions and promote the pattern for wider adoption across other business units.

---

### 42. How do you use cluster policies, budget policies, and tagging to enforce cost guardrails?

#### Enforcing Policy Constraints via JSON Policy
Cluster policies prevent development teams from spinning up oversized, expensive compute nodes:

```json
{
  "spark_version": {
    "type": "regex",
    "pattern": "14\\.[0-9]\\.x-scala2\\.12",
    "defaultValue": "14.3.x-scala2.12"
  },
  "node_type_id": {
    "type": "allowlist",
    "values": ["Standard_D4ds_v5", "Standard_D8ds_v5"],
    "defaultValue": "Standard_D4ds_v5"
  },
  "autotermination_minutes": {
    "type": "range",
    "maxValue": 30,
    "defaultValue": 15
  },
  "custom_tags.CostCenter": {
    "type": "nonempty"
  }
}
```

* **Budget Policies**: Assign workspace-level budget policies that cap DBU usage, alert managers when consumption approaches thresholds, and automatically throttle non-production resources when budgets are exceeded.

---

### 43. How do you size and scale SQL warehouses for high BI concurrency?

```
Concurrency Spike (e.g., Monday 9 AM Executive Reporting)
Incoming Concurrent Queries: 200+
                                  |
                                  v
+-------------------------------------------------------------------+
|               SERVERLESS SQL WAREHOUSE AUTO-SCALING               |
|                                                                   |
|   Scale-Out Strategy:                                             |
|   Cluster Size: 'Medium' (Photon-Optimized)                       |
|   Min Clusters: 1   <=====================>   Max Clusters: 8     |
|                                                                   |
|   Cluster 1: [ Q1, Q2, Q3 ... Q25 ]                               |
|   Cluster 2: [ Q26, Q27 ... Q50 ]  (Spun up in seconds)           |
|   Cluster 3: [ Q51, Q72 ... Q75 ]  (Auto-scales out elastically)  |
|                                                                   |
|   Intelligent Query Router directs light queries to local cache    |
+-------------------------------------------------------------------+
```

* **Scaling Dimensions**:
  * **Warehouse Size (T-Shirt Sizing: Small, Medium, Large)**: Increases compute power for individual queries, improving the execution speed of complex, scan-heavy transformations.
  * **Scaling Bounds (Min/Max Clusters)**: Adds clusters horizontally to process concurrent queries in parallel, preventing queries from waiting in queuing backlogs during reporting spikes.
* **Performance Tuning**:
  * Keep cluster sizes moderate (Medium) and configure scaling boundaries to expand horizontally (`Min: 1`, `Max: 6`) during peak business hours.
  * Enable the **Photon Engine** and turn on **Predictive I/O** to maximize query throughput and optimize Parquet reads.

---

## SECTION E: Architecture Case Studies

### 44. Design a modern data platform for 100 source systems, 500 TB of data, and 2,000 concurrent analytical users.

```
+---------------------------------------------------------------------------------------------------------+
|                                    100 ENTERPRISE SOURCE SYSTEMS                                        |
|   (RDBMS, Salesforce, Kafka Streams, REST APIs, Third-Party SFTP Flat Files)                            |
+---------------------------------------------------------------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
|                                        INGESTION PLATFORM                                               |
| - Databricks Auto Loader (cloudFiles) using Notification Queues for file feeds                           |
| - Structured Streaming micro-batches for real-time Kafka messaging topics                               |
| - Lakehouse Federation for operational queries requiring zero-ETL                                       |
+---------------------------------------------------------------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
|                                      MEDALLION DATA PROCESSING                                          |
| Bronze (Raw Append) ===> Silver (Standardized & De-duped) ===> Gold (Liquid Clustered Dimensional Marts)|
+---------------------------------------------------------------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
|                                     SERVING & CONSUMPTION LAYER                                         |
|                                                                                                         |
|   2,000 CONCURRENT USERS                                                                                |
|   - Serverless SQL Warehouse Clusters (Autoscaling: 1 to 15 horizontal instances)                       |
|   - Result-level caching & Photon vectorized reads                                                      |
|   - Direct Lake integration with Power BI to bypass extract refreshes                                   |
+---------------------------------------------------------------------------------------------------------+
```

* **Storage Architecture**: Store data across cloud object storage using Delta Lake. Apply Liquid Clustering on Gold analytical tables based on high-frequency query filter columns.
* **Serving Layer**: Route queries through autoscaling Serverless SQL Warehouses configured with horizontal clustering boundaries (`Min: 2`, `Max: 15`), keeping query response times below three seconds for concurrent users.

---

### 45. An enterprise has five independent Databricks workspaces with duplicated data. How would you consolidate or federate them?

```
                     CONSOLIDATION & FEDERATION PATHWAY
                     
LEGACY (Siloed & Duplicated)                         FUTURE STATE (Consolidated UC)
+-------------------------------+               +-----------------------------------------+
| Workspace A: Native Storage A |               |      ENTERPRISE UNITY CATALOG METASTORE |
+-------------------------------+               +-----------------------------------------+
| Workspace B: Native Storage B |                                    |
+-------------------------------+               +--------------------+--------------------+
| Workspace C: Native Storage C |               |                                         |
+-------------------------------+   ===>        v                                         v
| Workspace D: Native Storage D |      [ Unified Gold Storage ]                  [ Workspace Federation ]
+-------------------------------+      Shared Storage Account via                Existing domain workspaces
| Workspace E: Native Storage E |      Storage Credentials                       bound to central catalog;
+-------------------------------+      (Duplicate storage eliminated)            cross-querying via UC
```

1. **Deploy an Enterprise Unity Catalog Metastore**: Create a centralized metastore at the account level and bind all five workspaces to it.
2. **Reorganize Data Namespaces**: Create dedicated catalogs for each business domain (`finance`, `marketing`, `logistics`) within the central metastore.
3. **Consolidate Duplicate Storage Paths**:
   * Identify duplicate tables across workspaces using data profiling and metadata queries.
   * Migrate redundant schemas into a single, shared canonical Silver/Gold location using Delta deep clones.
   * Update downstream pipelines to point to the unified tables and decommission the duplicate legacy copies.
4. **Implement Central Access Controls**: Replace inconsistent local workspace access control lists (ACLs) with standardized ANSI SQL grants managed centrally through Unity Catalog.

---

### 46. Design a cross-region disaster recovery strategy with explicit RPO and RTO targets.

#### Business Objectives
* **Recovery Point Objective (RPO)**: $< 15\text{ minutes}$ (maximum acceptable data loss window).
* **Recovery Time Objective (RTO)**: $< 60\text{ minutes}$ (maximum acceptable pipeline downtime).

```
PRIMARY REGION: US-East                               SECONDARY REGION: US-West (Warm Standby)
+---------------------------------+                   +---------------------------------+
| Workspace: ws-useast-prd        |                   | Workspace: ws-uswest-prd        |
| Compute: Active Clusters        |                   | Compute: Standby / Scaled to 0  |
| Storage: adls-useast-prod       |                   | Storage: adls-uswest-prod       |
+---------------------------------+                   +---------------------------------+
                 |                                                     |
                 |======== Asynchronous Delta Deep Clone Sync =========>|
                 |         (Executed on a 15-minute schedule)          |
                 |                                                     |
                 +======== Infrastructure as Code (Terraform) =========+
                           (Configuration & Workflows mirrored)
```

1. **Storage Tier Replication**: Run automated **Delta Deep Clone** jobs every 15 minutes to copy updates from primary tables to secondary regional storage accounts, satisfying the 15-minute RPO.
2. **Platform & Workspace Deployment**: Maintain the secondary workspace as a warm standby using identical Terraform templates and Databricks Asset Bundles (DABs).
3. **Failover Process (RTO $< 60\text{ mins}$)**:
   * **Step 1**: Trigger failover automation via GitHub Actions to update regional DNS endpoints.
   * **Step 2**: Point the secondary workspace's Unity Catalog external locations to the replicated regional storage paths.
   * **Step 3**: Spin up active compute clusters and resume scheduled Workflows in the secondary region.

---

### 47. How would you migrate a legacy EDW and ETL estate to Databricks without disrupting business reporting?

```
                  PARALLEL EXECUTION RUNWAY (Phased Migration)
                  
                  +-------------------------------------------------+
                  |         Upstream Source Transaction Systems     |
                  +-------------------------------------------------+
                               |                       |
                               v                       v
                  +----------------------+   +----------------------+
                  | LEGACY DATA PLATFORM |   | DATABRICKS LAKEHOUSE |
                  | - Teradata / Netezza |   | - Auto Loader & DLT  |
                  | - Legacy ETL Tools   |   | - Unity Catalog      |
                  | - Core Legacy Marts  |   | - Gold Delta Tables  |
                  +----------------------+   +----------------------+
                               |                       |
                               v                       v
                  +-------------------------------------------------+
                  |           AUTOMATED DUAL-RUN AUDITING           |
                  | Cross-platform data reconciliation (Row counts, |
                  | checksums, and aggregate metric validations)    |
                  +-------------------------------------------------+
                                           |
                                           v
                  +-------------------------------------------------+
                  | PHASED BI RE-POINTING (Cutover by Department)   |
                  | 1. Finance Mart  ==> Re-pointed to Databricks   |
                  | 2. Ops Mart      ==> Re-pointed to Databricks   |
                  | 3. Decommission Legacy EDW                      |
                  +-------------------------------------------------+
```

1. **Ingest Raw Data in Parallel**: Ingest raw source data concurrently into both the legacy platform and Databricks storage paths.
2. **Migrate Pipeline Logic**: Translate legacy ETL jobs (e.g., Informatica or stored procedures) into Databricks Workflows, PySpark, or dbt-databricks pipelines.
3. **Automate Dual-Run Validation**: Run both pipeline implementations in parallel for 30 days. Automatically compare outputs between systems using checksum queries and row-count audits to verify parity.
4. **Phased Consumer Cutover**: Switch downstream business reports to point to Databricks SQL Warehouses department by department. Once all teams are migrated, decommission the legacy hardware.

---

### 48. How would you choose between centralized and domain-owned data products?

```
                                  GOVERNANCE SPECTRUM
                                           |
                    Is the data common across multiple business units?
                                           |
                        +------------------+------------------+
                        |                                     |
                       YES                                    NO
                        |                                     |
                        v                                     v
           [ CENTRALIZED DATA PRODUCT ]             [ DOMAIN-OWNED DATA PRODUCT ]
           - Customer Master Data (MDM)             - Supply Chain Routing Logs
           - Enterprise Chart of Accounts           - Marketing Clickstream Attribution
           - Unified Date / Geography Dims          - Local Operational Telemetry
           - Owned by Enterprise Core Team          - Owned by Local Domain Team
```

* **Centralize when**: The data product represents shared enterprise entities (e.g., core customer profiles, chart of accounts, product master lists) where inconsistent definitions across departments would cause reporting conflicts.
* **Decentralize (Domain-Owned) when**: The data is specific to a single business function (e.g., operational manufacturing metrics, marketing campaign clickstreams), and the local domain team has the specialized context needed to build and evolve the models effectively.

---

### 49. A platform's cloud bill has doubled, but business volume has increased only 15%. How would you investigate and redesign it?

```
                      COST SPIKE INVESTIGATION WORKFLOW
                                      |
                     [ Query `system.billing.usage` ]
                                      |
          +---------------------------+---------------------------+
          |                                                       |
[ Finding: Compute Churn ]                              [ Finding: Inefficient Pipelines ]
- Interactive clusters left running overnight           - Unbounded shuffle spill to disk
- Over-provisioned SQL Warehouses                       - Full-table scans on billions of rows
- Jobs run on expensive All-Purpose compute             - Missing cluster autotermination
          |                                                       |
          +---------------------------+---------------------------+
                                      |
                                      v
                        [ ARCHITECTURAL REDESIGN ]
  1. Enforce Cluster Policies: Restrict node types and set 15-min auto-stop.
  2. Transition workloads: Move scheduled jobs from All-Purpose to Job Clusters.
  3. Optimize Storage: Replace full scans with Liquid Clustering on key filter columns.
  4. Right-size compute: Configure SQL Warehouse horizontal auto-scaling bounds.
```

---

### 50. Design a migration from Hive metastore to Unity Catalog for 10,000+ tables with zero reporting downtime.

```
+---------------------------------------------------------------------------------------+
|                                HIVE METASTORE MIGRATION                               |
+---------------------------------------------------------------------------------------+
|                                                                                       |
|   PHASE 1: METADATA UPGRADE (Non-destructive)                                         |
|   - Run Databricks UC Upgrade Wizard / `SYNC` command                                  |
|   - Generates Unity Catalog definitions that reference original Parquet/Delta files   |
|   - Tables remain operational in Hive metastore for uninterrupted legacy access       |
|                                                                                       |
|   PHASE 2: DUAL-METASTORE ROUTING LAYER                                               |
|   - Configure views in legacy Hive namespaces that point to the new UC catalogs       |
|                                                                                       |
|   PHASE 3: SHADOW RE-POINTING                                                         |
|   - Update BI connections and scheduled Workflows to use the 3-level UC namespace     |
|   - Track query history in `system.query.history` to confirm legacy usage drops to 0  |
|                                                                                       |
|   PHASE 4: COMPLETE CUTOVER                                                           |
|   - Decommission Hive metastore connections and unbind legacy workspace links        |
+---------------------------------------------------------------------------------------+
```

```sql
-- Sync Hive tables to Unity Catalog schemas without moving data files
SYNC SCHEMA hive_metastore.sales TO prd_sales_catalog.sales;
```

---

## SECTION F: Leadership and Architectural Governance

### 51. How do you document architecture decisions and communicate trade-offs to executive stakeholders?

#### Architecture Decision Records (ADRs)
Document architectural decisions using version-controlled ADR templates stored in the project's Git repository:

```markdown
# ADR-042: Migration from Directory Partitioning to Liquid Clustering

## Status
Accepted

## Context
Our core Gold transaction table contains 12 billion records across four years. 
The current daily partitioning layout creates over 20,000 small files, causing 
high file listing overhead and slowing downstream queries.

## Decision
Transition to Liquid Clustering using the `CLUSTER BY (transaction_date, account_id)` syntax.

## Consequences
- Positive: Eliminates directory listing overhead; improves query performance by 40%.
- Negative: Table rewrites require a one-time maintenance window.
```

#### Communicating with Executive Stakeholders
* Frame technical decisions around business impact, focusing on **Cost, Risk, SLA Delivery, and Strategic Flexibility**.
* Present trade-offs clearly using decision matrices that compare initial implementation cost against long-term maintenance overhead.

---

### 52. Describe a situation where you rejected a technically attractive solution because of operational or business constraints.

* **Scenario**: The engineering team proposed deploying a bleeding-edge, open-source streaming framework deployed on custom Kubernetes infrastructure to deliver sub-second data streaming.
* **Architectural Review**: While the sub-second latency was technically impressive, business reporting only required updates every 15 minutes. Operating custom Kubernetes infrastructure would require dedicated DevOps support, 24/7 on-call rotations, and custom security tooling.
* **Pragmatic Decision**: Rejected the custom Kubernetes architecture in favor of managed **Databricks Structured Streaming with `availableNow=True`** running on serverless compute. This approach met the business SLA while lowering annual operating costs and eliminating ongoing infrastructure maintenance.

---

### 53. How do you establish architecture standards while allowing teams to move independently?

```
Guardrails vs. Gates Framework:
+-----------------------------------------------------------------------+
| FIRM GUARDRAILS (Platform Enforced - Non-negotiable)                  |
| - Authentication strictly via Entra ID / Okta SSO                     |
| - Storage access managed centrally through Unity Catalog              |
| - Compute provisioning governed by standardized Cluster Policies     |
| - Infrastructure deployed using approved Terraform modules           |
+-----------------------------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------+
| AUTONOMOUS CHOICES (Domain Discretion - Unblocked Execution)          |
| - Programming language: PySpark, SQL, or Scala                        |
| - Orchestration tool: Databricks Workflows, dbt-databricks, or Airflow|
| - Modeling approach: Dimensional Star Schema, OBT, or Data Vault      |
| - Internal schema designs and daily release schedules                 |
+-----------------------------------------------------------------------+
```

---

### 54. How do you assess technical debt and prioritize platform modernization?

```
                        TECHNICAL DEBT EVALUATION MATRIX
                                       |
           +---------------------------+---------------------------+
           |                                                       |
HIGH REVENUE IMPACT / RISK                              LOW REVENUE IMPACT
[ Priority 1: Immediate Modernization ]                 [ Priority 3: Opportunistic Tech Debt ]
- Insecure storage access using legacy root keys        - Inconsistent variable naming conventions
- Critical pipelines running on unsupported runtimes    - Minor duplicate views in lower environments
           |                                                       |
           +---------------------------+---------------------------+
                                       |
           +---------------------------+---------------------------+
           |                                                       |
HIGH MAINTENANCE COST                                   LOW MAINTENANCE COST
[ Priority 2: Planned Architectural Refactoring ]       [ Priority 4: Accepted System Friction ]
- Fragile legacy ETL jobs requiring daily re-runs       - Isolated legacy scripts scheduled to be
- Small-file proliferation driving up storage bills       deprecated with upcoming source changes
```

* **Prioritization Framework**: Evaluate technical debt based on **operational risk, financial cost, and business impact**. Allocate 15–20% of engineering capacity in each sprint to platform modernization and debt reduction.

---

### 55. How do you mentor senior engineers and review critical architectural designs?

* **Focus on Architecture Reviews**: Guide design reviews to focus on system-level considerations—such as failure modes, scalability limits, security boundaries, and operational costs—rather than simply reviewing syntax or code style.
* **Constructive Questioning**: Encourage critical thinking by asking guiding questions:
  * *"What happens to this pipeline if source volumes spike by $10\times$ overnight?"*
  * *"How would we recover this table state if an accidental merge update corrupts historical records?"*
  * *"If our cloud region experiences an outage, what is the recovery path for this pipeline?"*
* **Empowerment**: Pair with senior engineers during the authoring of Architecture Decision Records (ADRs) to help them evaluate trade-offs and communicate technical designs effectively to executive leadership.

---

### 56. How do you run an architecture review board (ARB) without slowing delivery?

```
                     FAST-TRACK ARB OPERATIONAL MODEL
                                     |
                          [ PR / Design Submitted ]
                                     |
                 Does the design use approved standard patterns?
                  (e.g., standard Terraform, DLT, Serverless SQL)
                                     |
                    +----------------+----------------+
                    |                                 |
                   YES                                NO
                    |                                 |
                    v                                 v
        [ FAST-PATH APPROVAL ]              [ ARB DESIGN REVIEW ]
        - Automated CI architecture checks  - Asynchronous review of the ADR
        - Instant self-serve rollout        - 30-minute targeted discussion
        - Zero scheduling delays            - Approvals delivered within 48 hours
```

* **Eliminate Bureaucratic Gates**: Pre-approve validated, compliant architecture patterns (e.g., standard Auto Loader to Delta Bronze-to-Silver pipelines deployed via DABs). Pipelines matching these patterns bypass formal ARB review entirely.
* **Asynchronous-First Culture**: Conduct architecture reviews asynchronously via Git pull requests and collaborative RFC documents. Reserve live review meetings for novel architectures, shared infrastructure modifications, or high-risk initiatives.

---

### 57. How do you handle disagreement with a senior stakeholder who wants a different technology choice?

1. **Understand Business Motivations**: Listen actively to understand the stakeholder's underlying drivers (e.g., prior experience with a vendor, perceived cost savings, team skillset familiarity).
2. **Focus on Objective Evaluation Criteria**: Reframe the conversation away from personal preferences toward documented business and operational requirements:
   * **Total Cost of Ownership (TCO)**: Include software licensing fees, infrastructure costs, and ongoing maintenance overhead.
   * **Operational Complexity**: Account for engineering headcount, training needs, and on-call operational requirements.
   * **Scalability & Security Constraints**: Compare how each option fits enterprise security standards and governance policies.
3. **Run an Evidence-Based Proof of Concept (POC)**:
   * Define clear, agreed-upon evaluation criteria upfront.
   * Test both technologies using realistic production workloads and datasets.
   * Present the results objectively to leadership, providing a data-backed recommendation while remaining aligned with broader executive direction.