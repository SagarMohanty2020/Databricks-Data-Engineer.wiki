# Azure Data Engineer (10+ Years Experience) — Technical Master Reference Manual

## SECTION A: Azure Data Factory (ADF) and Orchestration

### 1. Explain Azure Data Factory architecture and the roles of pipelines, activities, datasets, linked services, and triggers.

#### Architecture Model
```
+-----------------------------------------------------------------------------------+
|                           AZURE DATA FACTORY SERVICE                              |
|                                                                                   |
|  [ Trigger ] (Schedule / Tumbling Window / Storage Event)                         |
|      |                                                                            |
|      v                                                                            |
|  [ Pipeline ] <=========== Parameter Passing & Variables                          |
|      |                                                                            |
|      +---> [ Activity 1: Lookup ] (Read Metadata/Watermark)                       |
|      |         |                                                                  |
|      +---> [ Activity 2: ForEach / IfCondition ]                                  |
|      |         |                                                                  |
|      +---> [ Activity 3: Copy / Databricks / Synapse Activity ]                   |
|                |                                      |                           |
|                v                                      v                           |
|        [ Input Dataset ]                      [ Output Dataset ]                  |
|                |                                      |                           |
|                v                                      v                           |
|      [ Source Linked Service ]              [ Sink Linked Service ]               |
|      (Connection string/Managed Identity)   (Connection string/Managed Identity)  |
+-----------------------------------------------------------------------------------+
                         |                              |
                         v                              v
           [ Azure Integration Runtime ]   [ Self-Hosted Integration Runtime ]
                         |                              |
                         v                              v
            Cloud Data (ADLS Gen2 / SQL)       On-Premises Data (Oracle/SAP/DB2)
```

* **Linked Service**: The compute or data store connection abstraction (analogous to a connection string), encapsulating authentication (Managed Identity, Service Principal, Key Vault Secret), endpoint URLs, and network routing via designated Integration Runtimes.
* **Dataset**: A named view of the data structure pointing to a specific Linked Service (e.g., a specific Parquet directory in ADLS Gen2, a SQL table, or an Azure Cosmos DB container). Datasets support dynamic parameterization.
* **Activity**: An individual execution step inside a pipeline. Activities are grouped into:
  * *Data Movement*: Copy Activity.
  * *Data Transformation*: Databricks Notebook/Python, Synapse Notebook, HDInsight, Mapping Data Flow.
  * *Control Flow*: Lookup, Get Metadata, ForEach, Until, If Condition, Switch, Web, WebHook.
* **Pipeline**: A logical grouping of activities executing a cohesive workflow or dependency graph.
* **Trigger**: The temporal or reactive driver initiating pipeline execution (`ScheduleTrigger`, `TumblingWindowTrigger`, `BlobEventsTrigger`, `CustomEventsTrigger`).

---

### 2. Compare Azure Integration Runtime, self-hosted Integration Runtime, and Azure-SSIS Integration Runtime.

| Feature / Metric | Azure Integration Runtime (AutoResolve / Managed VNet) | Self-Hosted Integration Runtime (SHIR) | Azure-SSIS Integration Runtime |
| :--- | :--- | :--- | :--- |
| **Hosting Model** | Fully managed, serverless multi-tenant or dedicated managed VNet | Customer-managed IaaS VM (Azure or On-Prem) or physical server | Dedicated pool of Azure VMs managed by ADF |
| **Network Access** | Public endpoints or private endpoints inside ADF Managed VNet | On-premises networks, private cloud VNets, direct ExpressRoute/VPN | Direct VNet injection to access on-prem databases |
| **Primary Workloads** | Cloud-to-cloud Copy, Mapping Data Flows, Web/External calls | On-prem to Cloud ingestion (SAP, Oracle, File shares, Teradata) | Lifting and shifting legacy SQL Server SSIS packages (`.dtsx`) |
| **High Availability** | Built-in by Azure across availability zones | Active-Active 4-node clustering; primary dispatch + worker nodes | Scale up/down node count via ADF UI or PowerShell |
| **Cost Driver** | Data Integration Units (DIUs) per hour / vCore hours (Data Flows) | Compute cost of host VMs; no additional software license | Hourly node charge based on VM size and count |

---

### 3. How would you design metadata-driven ingestion for hundreds of source tables?

#### Metadata Ingestion Architecture
```
+--------------------------+
|  Control DB (Azure SQL)  |
|  - IngestionControlTable |
|  - WatermarkTracking     |
+--------------------------+
             |
             v
 [ 1. ADF Lookup Activity ] ----> Queries active tables: WHERE IsActive = 1
             |
             v
 [ 2. ForEach Activity ] (BatchCount = 20-50)
             |
             +---> [ 3. Child Pipeline Execution ]
                         |
                         +---> Lookup Watermark Value
                         |
                         +---> Dynamic Copy Activity
                         |     - Source: Dynamic Query ($$SELECT * FROM @{item().Schema}.@{item().Table} WHERE ModifiedDate > '@{activity('GetWatermark').output.firstRow.WatermarkValue}'$$)
                         |     - Sink: ADLS Gen2 Raw Zone
                         |             path: bronze/@{item().SourceSystem}/@{item().TableName}/year=@{utcNow('yyyy')}/month=@{utcNow('MM')}/
                         |
                         +---> Update Control Table with new high watermark
```

#### Metadata Table Schema Pattern
```sql
CREATE TABLE dbo.IngestionControlTable (
    TableID INT IDENTITY(1,1) PRIMARY KEY,
    SourceSystem VARCHAR(50) NOT NULL,
    SourceSchema VARCHAR(50) NOT NULL,
    SourceTableName VARCHAR(100) NOT NULL,
    TargetContainer VARCHAR(50) DEFAULT 'bronze',
    TargetFolderPath VARCHAR(255) NOT NULL,
    WatermarkColumn VARCHAR(50) NULL,
    CurrentWatermarkValue DATETIME2(7) NULL,
    PartitionColumn VARCHAR(50) NULL,
    LoadType VARCHAR(20) CHECK (LoadType IN ('Full', 'Incremental_Watermark', 'Incremental_CDC')),
    ParallelCopies INT DEFAULT 4,
    IsActive BIT DEFAULT 1,
    LastRunStatus VARCHAR(20) NULL,
    LastRunTimestamp DATETIME2(7) NULL
);
```

---

### 4. How do you implement incremental loads using watermarks or change tracking?

#### A. High Watermark Pattern (Append / Updates with Timestamps)
1. Read `CurrentWatermark` from the metadata store.
2. Query the source for `MAX(ModifiedDate)` and stage it in a variable.
3. Fetch slice: `SELECT * FROM Orders WHERE ModifiedDate > '@{variables('CurrentWatermark')}' AND ModifiedDate <= '@{variables('NewWatermark')}'`.
4. Land files into Bronze (Delta or Parquet).
5. Post-validation: Update `CurrentWatermark = NewWatermark` inside the control database.

#### B. SQL Server / Azure SQL Change Tracking (Captures Inserts, Updates, Deletes)
```sql
-- Read current tracking version
SELECT CHANGE_TRACKING_CURRENT_VERSION();

-- Ingest changes only via CHANGETABLE
SELECT 
    ct.SYS_CHANGE_OPERATION,
    ct.SYS_CHANGE_VERSION,
    ct.CustomerID,
    c.CustomerName,
    c.Email,
    c.ModifiedDate
FROM CHANGETABLE(CHANGES dbo.Customers, @PreviousChangeTrackingVersion) AS ct
LEFT OUTER JOIN dbo.Customers AS c ON ct.CustomerID = c.CustomerID;
```
* **CDC Storage in Silver**: Process incoming operations (`I`, `U`, `D`) using Delta Lake `MERGE INTO`:
  * Operation `D`: Issue `DELETE` on match.
  * Operation `I`/`U`: Issue `UPDATE SET *` / `INSERT *`.

---

### 5. Compare tumbling-window, schedule, and event-based triggers.

```
TUMBLING WINDOW (Continuous, non-overlapping slices)
|----- Window 1 -----|----- Window 2 -----|----- Window 3 -----|
00:00 - 01:00        01:00 - 02:00        02:00 - 03:00
(Guaranteed execution order; built-in self-dependency & backfill capability)

SCHEDULE TRIGGER (Calendar-based periodic cron)
  * Point-in-time fire: Every day at 02:00 UTC.
  * No built-in window context, no self-dependency.

STORAGE EVENT TRIGGER (Reactive event-driven)
  * File created in blob storage ==> Azure Event Grid ==> Webhook to ADF.
  * Near real-time; asynchronous.
```

| Criteria | Tumbling Window Trigger | Schedule Trigger | Event-Based Trigger |
| :--- | :--- | :--- | :--- |
| **Window State** | State-aware (tracks past slices) | Stateless | Event payload driven |
| **Backfill Support** | Native (can backfill historical slices concurrently) | Manual parameter manipulation | N/A (requires synthetic events) |
| **Concurrency / Self-Dependency** | Supports `dependsOn` previous window completion | Concurrent runs can collide | Unbounded scale unless capped at pipeline level |
| **System Variables** | `@trigger().outputs.windowStartTime`, `@trigger().outputs.windowEndTime` | `@trigger().scheduledTime` | `@triggerBody().fileName`, `@triggerBody().folderPath` |

---

### 6. How do you implement pipeline dependencies, retries, failure handling, and alerting?

```
                     [ Activity A: Ingestion ]
                      /          |          \
           (Success) /           | (Fail)    \ (Completion)
                    v            v            v
        [ Activity B: Transform ]  [ Activity C: Alert ]  [ Activity D: Cleanup ]
                                    (Web -> Teams/Slack)
```

1. **Dependency Conditions**: ADF supports 4 dependency paths: `Succeeded` (green), `Failed` (red), `Skipped` (yellow), and `Completed` (blue).
2. **Failure Handling**:
   * Attach a **Web Activity** to the `Failed` condition of a critical step.
   * Send a JSON payload to an Azure Logic App or directly to a Microsoft Teams webhook containing:
     ```json
     {
       "PipelineName": "@{pipeline().Pipeline}",
       "RunId": "@{pipeline().RunId}",
       "ErrorActivity": "@{activity('CopySourceData').error.target}",
       "ErrorMessage": "@{activity('CopySourceData').error.message}",
       "DataFactory": "@{pipeline().DataFactory}"
     }
     ```
3. **Activity Retries**: Configure transient error retries directly on activities (e.g., Retry = 3, Retry Interval In Seconds = 60).
4. **Platform-Level Alerts**: Create **Azure Monitor Alert Rules** querying `ADFPipelineRunExhaustedMetric` or route diagnostic logs (`ADFPipelineRunStatus`) to Log Analytics.

---

### 7. How would you pass parameters and securely manage secrets across environments?

#### Parameter Precedence
`Global Parameters` $\rightarrow$ `Pipeline Parameters` $\rightarrow$ `Dataset Parameters` $\rightarrow$ `Linked Service Parameters`

#### Enterprise Secret Pattern: Managed Identity + Azure Key Vault
```
+----------------+      1. Authenticate via System-Assigned Managed Identity      +-----------------+
| Data Factory   | =============================================================> | Azure Key Vault |
+----------------+                                                                +-----------------+
        |                                                                                  |
        | 2. Fetch secret dynamically without hardcoded tokens                             |
        +----------------------------------------------------------------------------------+
```

```json
// Linked Service definition referencing Key Vault dynamically
{
    "name": "ls_azure_sql_dynamic",
    "type": "AzureSqlDatabase",
    "typeProperties": {
        "connectionString": "Data Source=@{linkedService().ServerName}.database.windows.net;Initial Catalog=@{linkedService().DbName};",
        "password": {
            "type": "AzureKeyVaultSecret",
            "store": {
                "referenceName": "ls_akv_shared",
                "type": "LinkedServiceReference"
            },
            "secretName": "sql-admin-password"
        }
    }
}
```
* **Security Best Practice**: Enable **Secure Input** and **Secure Output** checkmarks on activities handling credentials or secrets to prevent them from printing to ADF run logs.

---

### 8. How do you implement reusable pipelines instead of creating a separate pipeline for every table?

#### Pattern: Universal Copy Pipeline Engine
* Create a single parameterized ingestion pipeline: `pl_framework_universal_copy`.
* **Pipeline Parameters**:
  * `SourceSchema` (String)
  * `SourceTable` (String)
  * `SinkContainer` (String)
  * `SinkDirectory` (String)
  * `WatermarkCol` (String)
  * `LastWatermark` (String)
* **Dataset Parameterization**:
  * Pass pipeline parameters down into the Dataset connection properties:
    `@dataset().DirectoryPath` $\rightarrow$ `dataset().FolderPath`
* **Calling Orchestrator**: The master pipeline runs a single `Lookup` over the control catalog, then iterates through a `ForEach` activity that calls `Execute Pipeline` (referencing `pl_framework_universal_copy`) with dynamic parameters for each table.

---

### 9. How would you migrate an on-premises ETL solution to Azure Data Factory?

```
PHASE 1: Assessment & Inventory
  - Analyze source/target topologies, volume, frequency, and SSIS custom script tasks.
  - Map data sources to direct network connections (ExpressRoute / VPN + SHIR).

PHASE 2: Lift-and-Shift (Low Effort, Fast Migration)
  - Provision Azure-SSIS Integration Runtime.
  - Deploy SSIS Catalog (SSISDB) onto Azure SQL Database or Azure SQL Managed Instance.
  - Reconfigure SSIS connection managers to use cloud storage / cloud databases.

PHASE 3: Refactoring to Cloud-Native ELT (Target State)
  - Replace complex SSIS transformations with ELT:
    1. Ingestion: ADF Copy Activity (via SHIR) lands raw files in ADLS Gen2.
    2. Transformation: Azure Databricks (PySpark/Delta) or dbt on Snowflake/Synapse.
  - Decommission SSIS packages and Azure-SSIS IR compute.
```

---

### 10. How do you troubleshoot a pipeline that is intermittently slow or failing?

1. **Review Activity Run Details**: Click the glasses icon next to the Copy activity in the ADF monitoring portal. Check the breakdown:
   * *Duration Breakdown*: `Queue Duration` (SHIR busy or IR spinning up), `Pre-copy script`, `Transfer Time`.
   * *Throughput*: Check `Data read`, `Data written`, `Network bandwidth`.
2. **Diagnose Common Causes**:
   * **High Queue Time**: Insufficient DIUs or all SHIR concurrent worker slots are saturated.
   * **Slow Read Throughput**: Source system throttling, network bottleneck on SHIR host, missing indexes on watermark column.
   * **Throttling Errors (HTTP 429)**: ADLS Gen2 or target database hitting IOPS/throughput limits.
3. **Log Analytics (Kusto / KQL)**:
   ```kusto
   ADFActivityRun
   | where Status == "Failed" or DurationMs > 600000
   | project TimeGenerated, PipelineName, ActivityName, ErrorCode, ErrorMessage, DurationMs
   | order by TimeGenerated desc
   ```

---

### 11. Explain the Copy activity performance knobs: DIUs, parallel copy, staged copy, and partition options.

* **Data Integration Units (DIUs)**: A measure of CPU, memory, and network resource allocation for the Azure IR (ranging from 2 to 256). Increasing DIUs scales outbound and inbound network buffers for parallel file reading/writing.
* **Parallel Copies (`parallelCopies`)**: The maximum number of concurrent threads used inside a single Copy activity.
  * *For files*: Concurrent reading/writing of multiple independent files.
  * *For databases*: Must be combined with **Source Partitioning**.
* **Source Partition Options** (for SQL/Databases):
  * *Physical Partitions*: Reads existing database physical partitions concurrently.
  * *Dynamic Range*: Slices a column (e.g., `WHERE OrderID BETWEEN 1 AND 100000`) across concurrent threads using min/max values.
* **Staged Copy**: Uses intermediate Blob/ADLS Gen2 storage during a move (e.g., PolyBase or `COPY INTO` loading into Azure Synapse from an on-prem database).

---

### 12. When do you use Mapping Data Flows instead of Databricks notebooks?

| Evaluation Dimension | Mapping Data Flows (ADF Native) | Azure Databricks (PySpark) |
| :--- | :--- | :--- |
| **Skillset / Developer Profile** | Visual, low-code/no-code; SQL-oriented engineers | Software engineers, PySpark developers, data scientists |
| **Execution Engine** | Fully managed, auto-terminating Spark cluster under the hood | Dedicated or shared Databricks runtime clusters |
| **Cluster Startup Overhead** | 3–5 minutes cold start (mitigated by setting Quick Re-use TTL) | Instant on running all-purpose clusters; 2–4 mins on job clusters |
| **Complex Logic** | Relational transforms, joins, CDC, surrogate keys | Custom iterative algorithms, complex nested JSON, ML integration |
| **Cost Efficiency at Scale** | Charged per vCore-hour; can become expensive on multi-TB jobs | Cheaper for long-running, multi-terabyte production data pipelines |

---

### 13. How do Lookup, ForEach (sequential vs batch count), Until, If, and Switch activities work, and what are their limits?

* **Lookup**: Reads a configuration record or dataset.
  * *Hard Limit*: Returns a maximum of **5,000 rows** or **4 MB** payload size.
* **ForEach**: Iterates over an array.
  * *Limits*: Max 100,000 items in the input array.
  * *Concurrency*: Parallel by default (up to **50 concurrent batch executions**). Can be forced to sequential execution via the `isSequential: true` flag.
* **Until**: Executes inner activities repeatedly until a condition evaluates to true.
  * *Limit*: Maximum timeout is 7 days; requires an explicit loop termination condition to avoid runaway loops.
* **If Condition & Switch**: Route execution down branching paths based on boolean evaluation or string keys.
  * *Important Constraint*: ADF does not support nesting a `ForEach` directly inside another `ForEach`. To nest loops, invoke a child pipeline via the `Execute Pipeline` activity.

---

### 14. How do you set up self-hosted IR high availability and scale-out?

```
                       +-----------------------+
                       |  Azure Data Factory   |
                       +-----------------------+
                                   |
                Shared Auth Key Registration across nodes
                                   |
            +----------------------+----------------------+
            |                      |                      |
            v                      v                      v
    +---------------+      +---------------+      +---------------+
    |  SHIR Node 1  |      |  SHIR Node 2  |      |  SHIR Node 3  |
    |  (Dispatcher) | <==> |   (Worker)    | <==> |   (Worker)    |
    +---------------+      +---------------+      +---------------+
    (Up to 4 physical or virtual machines in an active-active cluster)
```

1. **Clustering**: Register up to **4 physical or virtual machines** to a single SHIR logical entity using the same shared authorization key.
2. **Roles & Dispatching**: Node 1 acts as the dispatcher, distributing task slices across all online nodes in an **Active-Active** configuration. If the dispatcher goes down, a remaining worker node takes over automatically.
3. **Scale-Out vs Scale-Up**:
   * *Scale-Up*: Increase CPU and RAM on existing host VMs to handle higher `Concurrent Jobs Limit` per node (up to 96 concurrent jobs per node).
   * *Scale-Out*: Add additional nodes to prevent network bottlenecks and improve high availability.

---

## SECTION B: ADLS Gen2 and Data Lake Design

### 15. Explain ADLS Gen2 hierarchical namespace and its benefits.

ADLS Gen2 combines Blob Storage capabilities with an enterprise file system via the **Hierarchical Namespace (HNS)**.

```
Standard Object Store (Flat Namespace):
  Blob: "container/finance/2026/03/ledger.parquet" (Key is a single flat string)
  Renaming "/finance" requires COPYING every single blob object underneath!

ADLS Gen2 (Hierarchical Namespace):
  Container
    └── [ Directory: finance ] (Real directory inode object)
          └── [ Directory: 2026 ]
                └── [ Directory: 03 ]
                      └── ledger.parquet
  Renaming "/finance" is an ATOMIC metadata pointer update!
```

* **Atomic Directory Operations**: Directory renames, moves, and deletes are single metadata pointer updates ($O(1)$) rather than full multi-file copies ($O(N)$).
* **POSIX-Compliant Access Control Lists (ACLs)**: Enforces fine-grained permissions at directory and file levels.
* **Storage Performance**: Improved read/write latency and directory traversal speeds for distributed query engines (Spark, Hive, Presto).

---

### 16. How do you design a folder and file naming convention for a multi-domain data lake?

#### Production Layout Standard
```
abfss://<container-layer>@<storage-account>.dfs.core.windows.net/
  └── <data-domain>/
        └── <source-system>/
              └── <entity-name>/
                    └── [partition-key-1]=[value]/
                          └── [partition-key-2]=[value]/
                                └── <data-files>
```

#### Example Directory Path
```
abfss://bronze@adlsenterprisefinprod.dfs.core.windows.net/
  └── supply_chain/
        └── sap_ecc/
              └── purchase_orders/
                    └── ingestion_year=2026/
                          └── ingestion_month=03/
                                └── part-00000-c000.snappy.parquet
```

#### Standardized File Naming Pattern
`<entity>_<source_timestamp>_<batch_id>_<hash>.<compression>.<format>`  
*(e.g., `orders_20260330T120000_b10928_a91fc.snappy.parquet`)*

---

### 17. Compare Parquet, Avro, JSON, CSV, and Delta formats for analytical workloads.

| File Format | Storage Type | Schema Evolution | Compression Ratio | Read / Scan Speed | Best Workload Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Parquet** | Columnar | Moderate | High (Snappy/Gzip) | Very Fast (Column pruning, dictionary encoding) | Analytical queries, OLAP, Silver/Gold data layers |
| **Delta Lake** | Columnar + ACID Log | High (`mergeSchema`) | High | Extremely Fast (Data skipping, Z-order, min/max) | Enterprise Lakehouse default across all layers |
| **Avro** | Row-based | Excellent | Moderate (Deflate/Snappy)| Fast for complete row reads | Real-time message streaming (Kafka, Event Hubs) |
| **JSON** | Text / Semi-structured | High | Low | Slow (Requires full parsing) | API payloads, web events, landing zone ingest |
| **CSV** | Text / Unstructured | Poor | Very Low | Very Slow (Full scans, type inference overhead)| Egress to third parties, legacy exports |

---

### 18. How do you choose partition columns for large datasets?

```
                                PARTITION SELECTION RULES
                                            |
              Does the column have high cardinality (> 10,000 distinct values)?
                                /                       \
                              YES                        NO
                              /                           \
              [ DO NOT PARTITION BY THIS ]         Is each partition directory
              (Avoids Small-File Problem)          guaranteed to be >= 500MB - 1GB?
                                                     /                  \
                                                   YES                   NO
                                                   /                      \
                                    [ EXCELLENT PARTITION KEY ]   [ DO NOT PARTITION ]
                                    (e.g., EventYear/Month)        (Rely on Z-Order / Clustering)
```

1. **Avoid Over-Partitioning**: Do not partition by high-cardinality values (e.g., `CustomerID`, `TransactionTimestamp`, `UUID`). This creates millions of tiny files and saturates engine metadata caches.
2. **Target File Sizing**: Aim for partitions that produce file sizes between **256 MB and 1 GB**.
3. **Pruning Alignment**: Choose columns frequently used in query `WHERE` clauses (e.g., `year=YYYY/month=MM` for time-series queries).

---

### 19. How do you handle small files, schema evolution, and late-arriving data?

#### Small Files Problem
* *Cause*: Streaming micro-batches or high partition counts writing small files (e.g., 20 KB each), which slows down cloud storage directory listings and increases I/O overhead.
* *Fix*: Run regular compaction jobs (e.g., Delta Lake `OPTIMIZE` or Spark file repartitioning):
  ```sql
  OPTIMIZE silver.orders COMPACT;
  ```

#### Schema Evolution
* Use Delta Lake schema evolution flags during writes:
  ```python
  df.write.format("delta").mode("append").option("mergeSchema", "true").save(silver_path)
  ```

#### Late-Arriving Data
* Process late-arriving records based on **Event Time** rather than Ingestion Time.
* In streaming, use **Watermarking** to accept delayed events within a defined latency window (e.g., 2 hours), and use Delta Lake `MERGE INTO` to update historical partitions.

---

### 20. Explain lifecycle management, retention, versioning, and storage redundancy.

* **Lifecycle Management Policies**: Automatically transition data to colder storage tiers or purge old files based on rule sets:
  ```json
  {
    "rules": [
      {
        "name": "ArchiveBronzeAfter90Days",
        "type": "Lifecycle",
        "definition": {
          "filters": { "prefixMatch": ["bronze/"] },
          "actions": {
            "baseBlob": {
              "tierToCool": { "daysAfterModificationGreaterThan": 30 },
              "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
              "delete": { "daysAfterModificationGreaterThan": 730 }
            }
          }
        }
      }
    ]
  }
  ```
* **Storage Redundancy**:
  * **LRS (Locally Redundant)**: 3 copies within a single datacenter ($99.999999999\%$ / 11 9's durability).
  * **ZRS (Zone-Redundant)**: Replicated across 3 availability zones in the primary region (protects against datacenter-level outages).
  * **GRS / GZRS (Geo-Redundant)**: Asynchronously replicates data to a paired region hundreds of miles away (protects against regional disasters).

---

### 21. How do you secure data using managed identities, RBAC, ACLs, and private endpoints?

```
                      +------------------------------------------+
                      |         CORPORATE PRIVATE VNET           |
                      |                                          |
                      |   [ ADF / Databricks / Azure VM ]        |
                      +------------------------------------------+
                                           |
                    Private Endpoint DNS: privatelink.dfs.core.windows.net
                                           |
                                           v
                              +--------------------------+
                              |    ADLS Gen2 Storage     |
                              |  (Public Access Blocked) |
                              +--------------------------+
                                           |
           +-------------------------------+-------------------------------+
           |                                                               |
           v                                                               v
[ 1. Azure RBAC (Coarse Control) ]                      [ 2. POSIX ACLs (Fine-grained Control) ]
Role: "Storage Blob Data Contributor"                   rwx permissions set per directory/file
Assigned to ADF System Managed Identity                 Inherited by subdirectories via Default ACLs
```

1. **Network Layer**: Disable public network access on the storage account. Route traffic over private VNets using **Private Endpoints**.
2. **Azure RBAC**: Assign coarse-grained built-in roles (`Storage Blob Data Reader`, `Storage Blob Data Contributor`) to Entra ID groups and Managed Identities.
3. **POSIX ACLs**: Applied directly on ADLS Gen2 directories/files for granular read/write/execute permissions.

---

### 22. How would you design raw, cleansed, curated, and serving layers?

```
+-----------------------------------------------------------------------------------------------+
|                                      MEDALLION DATA LAKE                                      |
|                                                                                               |
|  +--------------------+    +--------------------+    +--------------------+    +------------+ |
|  |     RAW (Bronze)   |    |  CLEANSED (Silver) |    |  CURATED (Gold)    |    |  SERVING   | |
|  +--------------------+    +--------------------+    +--------------------+    +------------+ |
|  | - Append-only      |    | - Cleaned & parsed |    | - Star Schema /    |    | - Synapse  | |
|  | - Native formats   | -> | - Validated types  | -> |   Data Marts       | -> |   Serverless| |
|  |   (JSON, CSV, Avro)|    | - Deduplicated     |    | - Aggregated KPIs  |    | - Power BI | |
|  | - Immutable history|    | - Delta format     |    | - Business logic   |    | - SQL Pool | |
|  +--------------------+    +--------------------+    +--------------------+    +------------+ |
+-----------------------------------------------------------------------------------------------+
```

* **Raw (Bronze)**: Direct ingest from sources. Stores unparsed payloads with metadata tracking (`_ingest_time`, `_source_file`). Immutable and append-only.
* **Cleansed (Silver)**: Standardizes column naming, parses JSON strings into typed structures, enforces data quality constraints, and merges CDC changes.
* **Curated (Gold)**: Conformed dimensional models (Facts and Dimensions) and business KPI aggregates optimized for reporting.
* **Serving**: High-speed caching layer (Azure Synapse SQL, Power BI Premium DirectLake, Cosmos DB) for downstream applications.

---

### 23. Explain storage access tiers (Hot, Cool, Cold, Archive) and their cost trade-offs.

```
+-----------+----------------+-----------------+-----------------------+---------------------+
| Tier      | Storage Cost   | Access/Read Cost| Retrieval Latency     | Minimum Storage Days|
+-----------+----------------+-----------------+-----------------------+---------------------+
| Hot       | Highest        | Lowest          | Immediate (ms)        | None                |
| Cool      | Low            | Moderate        | Immediate (ms)        | 30 Days             |
| Cold      | Very Low       | High            | Immediate (ms)        | 90 Days             |
| Archive   | Lowest (90% off| Highest         | Hours (High priority: | 180 Days            |
|           | vs Hot)        |                 | 1-3 hrs; Standard: 15)|                     |
+-----------+----------------+-----------------+-----------------------+---------------------+
```

* **Cost Optimization Tip**: Early deletion or re-tiering before the minimum duration window incurs a prorated early-deletion penalty fee. Do not move short-lived intermediate files to Archive or Cold tiers.

---

### 24. How do ACL inheritance (default ACLs) and the order of RBAC vs ACL evaluation work?

#### Evaluation Order
```
User requests access to a file
           |
           v
Does the user have an Azure RBAC role assignment
(e.g., Storage Blob Data Owner / Contributor)?
         /          \
       YES           NO
       /              \
[ ACCESS GRANTED ]     Evaluate POSIX ACLs on every directory from container root
(RBAC supercedes)      down to the target file.
                               |
               Does EVERY directory have 'Execute' (x)
               AND target file have required (r/w) ACL?
                               /          \
                             YES           NO
                             /              \
                     [ ACCESS GRANTED ]   [ 403 FORBIDDEN ]
```

* **Access ACLs**: Control access to a specific file or directory.
* **Default ACLs**: Templates configured on directories that child files and subdirectories automatically inherit when created.
* **Traversal Prerequisite**: A user must have **Execute (x)** permissions on every parent directory in the path to reach a target file.

---

## SECTION C: Azure Synapse, SQL, and Data Warehousing

### 25. Compare dedicated SQL pools, serverless SQL pools, Azure SQL Database, and Azure Databricks.

| Engine | Compute / Architecture | Scaling Mechanism | Query Language | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Synapse Dedicated SQL Pool** | MPP (60 fixed distributions) | Scale DWUs (DW100c - DW30000c) | T-SQL | Enterprise reporting, fixed OLAP marts |
| **Synapse Serverless SQL Pool** | Distributed, shared compute cluster | Auto-scaled by Microsoft per query | T-SQL | Ad-hoc data lake exploration, logical views over Parquet/Delta |
| **Azure SQL Database** | SMP (Single/Elastic Pool / Hyperscale) | vCore / DTU scaling | T-SQL | Operational OLTP, low-latency transactional serving |
| **Azure Databricks** | Distributed Spark (Decoupled VMs) | Autoscaling worker clusters | Python, SQL, Scala | Big data transformation, ML, complex ELT |

---

### 26. Explain hash distribution, round-robin distribution, and replicated tables in Synapse dedicated SQL pools.

Synapse Dedicated SQL Pools distribute data across **60 internal storage locations** using an MPP (Massively Parallel Processing) architecture.

```
HASH DISTRIBUTION                      ROUND-ROBIN                           REPLICATED
(Hash key mod 60)                     (Even round-robin split)              (Full copy on every node)

Dist 1: [ Cust 60, 120 ]              Dist 1: [ Row 1, 61  ]                Compute 1: [ Full Table ]
Dist 2: [ Cust 1,  61  ]              Dist 2: [ Row 2, 62  ]                Compute 2: [ Full Table ]
...                                   ...                                   Compute 3: [ Full Table ]
Dist 60:[ Cust 59, 119 ]              Dist 60:[ Row 60, 120]                Compute 4: [ Full Table ]
(Ideal for large Fact tables)         (Ideal for Staging tables)            (Ideal for small Dimensions <2GB)
```

1. **Hash Distributed**: Rows are allocated using a deterministic hash of a single distribution column. Best for large fact tables ($> 100\text{ million rows}$) joined frequently on that key.
2. **Round-Robin Distributed**: Distributes rows evenly across distributions without key hashing. Best for initial staging tables before running downstream transformations.
3. **Replicated**: Replicates a full copy of the table to each compute node. Eliminates data movement (shuffling) during joins with fact tables. Best for small-to-medium dimension tables ($< 2\text{ GB}$).

---

### 27. How do you optimize a slow distributed SQL query?

#### Optimization Checklist
1. **Eliminate Data Movement Operations**: Check `sys.dm_pdw_request_steps` for `ShuffleMoveOperation` or `BroadcastMoveOperation`. Align join and group-by keys with table distribution columns.
2. **Update Column Statistics**: Synapse query execution plans depend on up-to-date column statistics:
   ```sql
   CREATE STATISTICS stat_orders_cust ON dbo.FactOrders(CustomerID);
   UPDATE STATISTICS dbo.FactOrders;
   ```
3. **Check for Data Skew**: Verify distributions are balanced:
   ```sql
   SELECT * FROM dbo.vTableSizes WHERE tableName = 'FactOrders';
   ```
4. **Use Clustered Columnstore Indexes**: Ensure tables have healthy columnstore index rowgroups ($1\text{ million rows}$ per rowgroup). Run `ALTER INDEX ALL ON dbo.FactOrders REORGANIZE;` to resolve fragmented rowgroups.

---

### 28. Explain columnstore indexes, statistics, data skew, and data movement in Synapse.

* **Clustered Columnstore Index (CCI)**: The default physical layout in Synapse. Compresses columnar data into compressed segments of up to 1,048,576 rows. High-speed scans use segment elimination via dictionary min/max ranges.
* **Data Skew**: Occurs when hash-distributed data is distributed unevenly across the 60 distributions. If distribution 4 contains 50M rows while others contain 1M rows, query runtimes are bounded by distribution 4.
* **Data Movement Steps (DMS)**:
  * `BroadcastMoveStep`: Broadcasts an entire table to every compute node (good for small tables).
  * `ShuffleMoveStep`: Re-partitions both tables across the network on join keys (expensive).
  * `TrimMoveStep`: Moves rows to an individual node.

---

### 29. How do you implement incremental loading into a dimensional warehouse?

```
[ ADLS Gen2 Delta Cleaned ]
             |
             v
[ Staging Table (Round-Robin, Heap) ]  <=== Fast COPY INTO
             |
             v
[ ELT Merge Operation ]
             |
             +---> Dimension: SCD Type 1 or Type 2 Pattern
             |
             +---> Fact: Partition Switching or Incremental CTAS / MERGE
```

```sql
-- Step 1: Rapid Load into Staging
COPY INTO staging.Orders
FROM 'https://adls.dfs.core.windows.net/silver/orders/'
WITH (FILE_TYPE = 'PARQUET', CREDENTIAL = (IDENTITY = 'Managed Identity'));

-- Step 2: Atomic Upsert via Staging Swap
BEGIN TRANSACTION;

DELETE FROM dbo.FactOrders
WHERE OrderDateKey >= 20260301
  AND OrderID IN (SELECT OrderID FROM staging.Orders);

INSERT INTO dbo.FactOrders
SELECT * FROM staging.Orders;

COMMIT TRANSACTION;
```

---

### 30. Design a star schema for a sales analytics platform with multiple source systems.

```
       +-----------------------+              +-----------------------+
       |     Dim_Customer      |              |      Dim_Product      |
       +-----------------------+              +-----------------------+
       | PK: CustomerKey (SK)  |              | PK: ProductKey (SK)   |
       | SourceSystemID        |              | SourceSystemID        |
       | SourceCustomerID (BK) |              | SourceProductID (BK)  |
       | Name, Address, Tier   |              | Category, Brand, Cost |
       | EffectiveDate, EndDate|              +-----------------------+
       | IsCurrent             |                          ^
       +-----------------------+                          |
                   ^                                      |
                   |                                      |
                   +---------------+      +---------------+
                                   |      |
                        +----------------------------+
                        |      Fact_SalesOrder       |
                        +----------------------------+
                        | FK: CustomerKey (SK)       |
                        | FK: ProductKey (SK)        |
                        | FK: OrderDateKey (Date SK) |
                        | FK: StoreKey (SK)          |
                        | SourceSystemCode           |
                        | OrderNumber (DD)           |
                        | OrderQuantity              |
                        | UnitPrice                  |
                        | DiscountAmount             |
                        | TotalNetAmount             |
                        +----------------------------+
```

* **Surrogate Keys (SK)**: System-generated integer keys (`CustomerKey`) that insulate the warehouse from upstream source changes.
* **Business Keys (BK)**: Natural keys originating in source transactional systems.
* **Conformed Dimensions**: Standardized dimensions shared across facts (e.g., a shared `Dim_Date` and `Dim_Customer`).

---

### 31. How do you implement SCD Type 1 and Type 2?

#### SCD Type 1 (In-Place Overwrite - No History)
```sql
UPDATE target
SET target.CustomerAddress = source.CustomerAddress,
    target.Phone = source.Phone,
    target.LastUpdatedDate = GETDATE()
FROM dbo.Dim_Customer AS target
INNER JOIN staging.Customer AS source 
  ON target.SourceCustomerID = source.SourceCustomerID;
```

#### SCD Type 2 (Maintains Full Historical Versioning)
```sql
-- Step 1: Expire current records that have changed in source
UPDATE dbo.Dim_Customer
SET EndDate = source.ChangeTimestamp,
    IsCurrent = 0
FROM staging.Customer AS source
WHERE dbo.Dim_Customer.SourceCustomerID = source.SourceCustomerID
  AND dbo.Dim_Customer.IsCurrent = 1
  AND dbo.Dim_Customer.HashCheck != source.HashCheck;

-- Step 2: Insert new record versions
INSERT INTO dbo.Dim_Customer (
    SourceCustomerID, CustomerName, CustomerAddress, HashCheck, StartDate, EndDate, IsCurrent
)
SELECT 
    SourceCustomerID, CustomerName, CustomerAddress, HashCheck, ChangeTimestamp, '9999-12-31', 1
FROM staging.Customer
WHERE SourceCustomerID IN (
    SELECT SourceCustomerID FROM staging.Customer EXCEPT 
    SELECT SourceCustomerID FROM dbo.Dim_Customer WHERE IsCurrent = 1
);
```

---

### 32. What are the advantages and disadvantages of a normalized model versus a dimensional model?

```
NORMALIZED MODEL (3NF)                      DIMENSIONAL MODEL (Kimball Star)
- Pros: Eliminates data redundancy;         - Pros: Intuitive for business users;
  highly optimized for transactional writes   fewer joins; fast aggregation scans.
- Cons: Complex queries with 15+ joins;      - Cons: Redundant data storage;
  poor analytical scan performance.           higher ETL/ELT complexity to maintain.
```

* **Analytical Recommendation**: Use **Dimensional Modeling** for the enterprise serving layer. Columnar databases (Synapse, Parquet, Delta) compress repeated dimensional values efficiently, mitigating storage overhead while improving join performance.

---

### 33. How do you manage schema changes and backward compatibility in reporting tables?

1. **Non-Breaking Schema Expansions**: Adding columns with `NULL` defaults allows legacy queries to run unaffected.
2. **Database View Indirection Layer**: Power BI and downstream reports should query database **Views** rather than underlying physical tables:
   ```sql
   CREATE VIEW reporting.v_FactOrders AS 
   SELECT OrderKey, CustomerKey, OrderDateKey, TotalAmount FROM dbo.FactOrders;
   ```
3. **Deprecation Grace Periods**:
   * *Phase 1*: Add new column and backfill data.
   * *Phase 2*: Mark old column as deprecated in the data dictionary.
   * *Phase 3*: Update reporting consumers to the new column.
   * *Phase 4*: Drop the deprecated column during a scheduled maintenance window.

---

### 34. How would you troubleshoot a SQL workload that has high concurrency and poor response times?

1. **Check for Concurrency Gate Saturation**: Review queued queries waiting for concurrency slots:
   ```sql
   SELECT * FROM sys.dm_pdw_waits WHERE type = 'UserConcurrencyResourceType';
   ```
2. **Review Resource Class Assignments**: If users run queries in large resource classes (e.g., `xlargerc`), a single query can consume all available concurrency slots, forcing other queries to queue.
3. **Workload Isolation**: Transition from legacy resource classes to **Synapse Workload Management (WLM)** to set strict resource caps and reservations:
   * Isolate ETL runs into a dedicated workload group (`wgETL`) with max caps.
   * Reserve dedicated compute for executive dashboards (`wgExecutiveDashboards`).

---

### 35. Explain workload management in Synapse (workload groups, classifiers, resource classes).

```
Incoming T-SQL Query
          |
          v
[ Workload Classifier ] ===> Evaluates User / Role / Label
          |
          +---> Matches: "Executive_Group"
          |
          v
[ Workload Group: wgBIExecutive ]
  - MIN_PERCENTAGE_RESOURCE = 30  (Guaranteed 30% compute reservation)
  - CAP_PERCENTAGE_RESOURCE = 100
  - REQUEST_MIN_RESOURCE_GRANT_PERCENT = 5
```

```sql
-- Create an isolated workload group
CREATE WORKLOAD GROUP wgBIExecutive
WITH (
   MIN_PERCENTAGE_RESOURCE = 25,
   CAP_PERCENTAGE_RESOURCE = 50,
   REQUEST_MIN_RESOURCE_GRANT_PERCENT = 5
);

-- Map executive users to the group
CREATE WORKLOAD CLASSIFIER wcBIExecutive
WITH (
   WORKLOAD_GROUP = 'wgBIExecutive',
   MEMBERNAME = 'PowerBIExecutiveUser',
   IMPORTANCE = HIGH
);
```

---

### 36. Compare PolyBase, COPY INTO, and CETAS for loading and exporting data.

* **COPY INTO**: The recommended method for loading data from Azure storage into Synapse Dedicated SQL Pools. Supports managed identities, does not require external data source setup, and supports flexible file patterns.
* **PolyBase**: Legacy high-throughput ingestion mechanism. Requires configuring an `EXTERNAL DATA SOURCE`, `EXTERNAL FILE FORMAT`, and `EXTERNAL TABLE`.
* **CETAS (`CREATE EXTERNAL TABLE AS SELECT`)**: Used to export query results from Synapse (Serverless or Dedicated) directly into ADLS Gen2 Parquet files.

```sql
-- CETAS Example (Serverless SQL)
CREATE EXTERNAL TABLE curated.AggregatedSales
WITH (
    LOCATION = 'sales_summary/year=2026/',
    DATA_SOURCE = adls_gold_datasource,
    FILE_FORMAT = parquet_format
) AS 
SELECT CustomerKey, SUM(TotalNetAmount) as TotalSpend
FROM dbo.FactOrders GROUP BY CustomerKey;
```

---

### 37. Where does Microsoft Fabric (OneLake, Lakehouse, Warehouse) fit compared to Synapse?

```
+------------------------------------+------------------------------------+
|  AZURE SYNAPSE ANALYTICS (PaaS)    |      MICROSOFT FABRIC (SaaS)       |
+------------------------------------+------------------------------------+
| - Fragmented engines and storage   | - Unified SaaS Lakehouse Platform  |
| - Dedicated SQL Pools (Proprietary | - OneLake (Single enterprise lake) |
|   storage format)                  | - Universal format: Delta-Parquet  |
| - Manual cluster and capacity      | - Direct Lake Mode (Power BI reads |
|   management                       |   Delta without caching)           |
| - PAAS boundaries across services  | - Shared serverless capacity units |
+------------------------------------+------------------------------------+
```

* **OneLake ("OneDrive for Data")**: Eliminates data siloing by providing a unified storage layer across domains and workspaces.
* **Direct Lake Mode**: Power BI reads Delta Lake Parquet files directly from OneLake without data refreshes or duplicating data in VertiPaq memory.

---

### 38. How do you handle surrogate keys, unknown members, and late-arriving dimensions?

* **Surrogate Key Generation**:
  * Synapse Dedicated SQL: Use `IDENTITY(1,1)` columns.
  * Distributed Spark / Data Lake: Use `monotonically_increasing_id()` or `xxhash64()` over natural keys.
* **Unknown Members (`-1` Key)**: Pre-populate all dimension tables with a default `-1` row (`CustomerID = -1, Name = 'Unknown / Unassigned'`). When incoming facts do not match a dimension row, map the key to `-1` to avoid dropping fact records.
* **Late-Arriving Dimensions (Early-Arriving Facts)**:
  1. Insert an inferenced dummy record into the dimension table with `IsInferenced = 1` and natural key populated.
  2. Map the fact record to this placeholder record.
  3. When the full dimension record arrives later, update the placeholder in-place (`IsInferenced = 0`) via an SCD Type 1 merge.

---

## SECTION D: Spark and Data Processing

### 39. Explain the Spark execution model and how it applies to Azure-based data engineering.

```
                      +---------------------------------------+
                      |             DRIVER NODE               |
                      |  SparkSession -> Catalyst Optimizer   |
                      |  DAGScheduler -> TaskScheduler        |
                      +---------------------------------------+
                                          |
                        Cluster Manager (K8s / Synapse / DB)
                               /                     \
                              v                       v
               +-----------------------+     +-----------------------+
               |    EXECUTOR NODE 1    |     |    EXECUTOR NODE 2    |
               | [Task 1]     [Task 2] |     | [Task 3]     [Task 4] |
               | Unified Memory Buffer |     | Unified Memory Buffer |
               +-----------------------+     +-----------------------+
```

* **Driver**: Parses DataFrame code, constructs the execution DAG, optimizes query plans using Catalyst, and schedules tasks across worker nodes.
* **Executors**: Worker processes that read storage partitions from ADLS Gen2, run transformations in memory, and write output files.
* **Cloud Integration**: Compute and storage are decoupled. Spark nodes access ADLS Gen2 data via the high-throughput `abfss://` driver over cloud backbones.

---

### 40. How do you optimize Spark joins, shuffles, partitioning, and memory usage?

1. **Broadcast Hash Join (BHJ)**: Broadcast smaller lookup tables ($< 100\text{ MB}$) to all executors to eliminate network shuffle overhead:
   ```python
   from pyspark.sql.functions import broadcast
   df_joined = large_fact.join(broadcast(small_dim), "customer_id")
   ```
2. **Adaptive Query Execution (AQE)**: Enable AQE to handle partition coalescing, skew join splitting, and dynamic join conversions automatically:
   ```python
   spark.conf.set("spark.sql.adaptive.enabled", "true")
   spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
   ```
3. **Salting Skewed Keys**: Add an isolated pseudo-random integer key (`0` to `N-1`) to skewed values to spread data evenly across tasks before joining.
4. **Memory Allocation**: Set `spark.memory.fraction` (default 0.6) and allocate sufficient executor off-heap memory (`spark.memory.offHeap.enabled = true`) to minimize JVM garbage collection pauses.

---

### 41. How would you process large XML, JSON, or nested datasets efficiently?

1. **Avoid String Splitting**: Use Spark SQL built-in functions (`from_json`, `schema_of_json`, `get_json_object`) with explicit schemas:
   ```python
   from pyspark.sql.types import StructType, StructField, StringType, DoubleType
   from pyspark.sql.functions import from_json, col

   schema = StructType([
       StructField("OrderID", StringType()),
       StructField("Amount", DoubleType())
   ])

   df_parsed = df_raw.withColumn("payload", from_json(col("json_string"), schema)) \
                     .select("payload.*")
   ```
2. **Handle Large XML Payloads**: Use the `com.databricks.spark.xml` library, specify the recurring record tag (`rowTag`), and provide an explicit schema to avoid inferring schemas across multi-gigabyte files.
3. **Flatten Nested Structures**: Use `explode()` or `inline()` on nested arrays. Use projection pruning to extract only the required nested fields.

---

### 42. How do you implement CDC processing and idempotent upserts?

```python
from delta.tables import DeltaTable

def process_cdc_microbatch(microbatch_df, batch_id):
    # Deduplicate microbatch: keep latest record per key
    window_spec = Window.partitionBy("CustomerID").orderBy(col("ModifiedTimestamp").desc())
    deduped_batch = microbatch_df.withColumn("rn", row_number().over(window_spec)) \
                                 .filter("rn = 1") \
                                 .drop("rn")

    target_table = DeltaTable.forName(spark, "silver.Customers")

    (target_table.alias("tgt")
     .merge(deduped_batch.alias("src"), "tgt.CustomerID = src.CustomerID")
     .whenMatchedDelete(condition="src.OpType = 'D'")
     .whenMatchedUpdateAll(condition="src.OpType IN ('U', 'I') AND src.ModifiedTimestamp > tgt.ModifiedTimestamp")
     .whenNotMatchedInsertAll(condition="src.OpType IN ('U', 'I')")
     .execute())
```
* **Idempotency Guarantee**: If a pipeline fails mid-batch and retries, the deterministic `MERGE INTO` operation produces the same target table state without duplicates.

---

### 43. How do you handle duplicate records, invalid data, and rejected records?

#### Quarantine Design Pattern
```
[ Incoming Source Data ]
           |
           v
[ Schema Validation / Rule Engine ]
     /                           \
(Valid Rows)                (Invalid Rows: Null PKs, Corrupted JSON, Out-of-Range)
   /                               \
  v                                 v
[ Silver Cleaned ]          [ Quarantine Table / Reject Container ]
                            - Stored in: adls://quarantine/
                            - Metadata appended: _error_code, _rejection_timestamp
                            - Monitored via Data Quality Alerts
```

```python
# Pyspark Split Pattern
from pyspark.sql.functions import col, when

validated_df = input_df.withColumn(
    "is_rejected",
    when(col("CustomerID").isNull() | (col("Amount") < 0), True).otherwise(False)
)

# Write clean records
validated_df.filter("is_rejected = false").drop("is_rejected") \
    .write.format("delta").mode("append").save(silver_path)

# Write quarantine records
validated_df.filter("is_rejected = true") \
    .write.format("delta").mode("append").save(quarantine_path)
```

---

### 44. Compare batch processing, micro-batch streaming, and event-driven ingestion.

| Dimension | Batch Processing | Micro-Batch Streaming | Event-Driven Streaming |
| :--- | :--- | :--- | :--- |
| **Latency** | Hours to Days | Seconds to Minutes | Milliseconds |
| **Processing Paradigm** | Slices entire historical dataset at scheduled intervals | Spark Structured Streaming (discrete small RDD chunks) | Record-at-a-time (Apache Flink, Azure Functions) |
| **State Complexity** | None (Stateless) | Managed via StateStore (RocksDB / Memory) | Continuous state checkpointing |
| **Cost Profile** | Lower (spins up compute only during execution) | Higher (requires continuous compute availability) | Varies (pay-per-invocation for serverless event consumers) |
| **Best Used For** | Nightly warehouse loads, regulatory reporting | Change Data Capture (CDC), telemetry, event logs | Fraud detection, real-time alerts, IoT actions |

---

### 45. How do you build a reusable framework for data validation and reconciliation?

1. **Rule Configuration Store**: Store validation rules as JSON/YAML metadata:
   ```yaml
   table: silver.orders
   rules:
     - column: order_id
       rule: NOT_NULL
     - column: total_amount
       rule: GREATER_THAN_ZERO
     - column: order_date
       rule: VALID_DATE_RANGE
   ```
2. **Generic Validation Runner**: A PySpark validation module iterates through configured rules using column expressions:
   ```python
   def evaluate_rules(df, rules_cfg):
       rule_expressions = []
       for r in rules_cfg["rules"]:
           if r["rule"] == "NOT_NULL":
               rule_expressions.append(col(r["column"]).isNotNull())
           elif r["rule"] == "GREATER_THAN_ZERO":
               rule_expressions.append(col(r["column"]) > 0)
       
       # Combine rules using bitwise AND
       combined_filter = reduce(lambda a, b: a & b, rule_expressions)
       return df.filter(combined_filter), df.filter(~combined_filter)
   ```
3. **Reconciliation Logging**: Capture source row counts, valid counts, and error counts to a central `DataQualityAuditLog` table on each pipeline run.

---

### 46. How do you use Event Hubs / Kafka with Spark for near-real-time ingestion?

```python
# Spark Structured Streaming with Azure Event Hubs
connectionString = "Endpoint=sb://myeventhub.servicebus.windows.net/..."
ehConf = {
  'eventhubs.connectionString': sc._gateway.jvm.org.apache.spark.eventhubs.EventHubsUtils.encrypt(connectionString),
  'eventhubs.consumerGroup': '$Default',
  'eventhubs.startingPosition': '@earliest'
}

streaming_df = (spark.readStream
  .format("eventhubs")
  .options(**ehConf)
  .load())

# Parse binary body payload
parsed_df = streaming_df.select(
    streaming_df["enqueuedTime"].alias("enqueued_time"),
    from_json(streaming_df["body"].cast("string"), telemetry_schema).alias("data")
).select("enqueued_time", "data.*")

# Sink to Delta Lake
query = (parsed_df.writeStream
  .format("delta")
  .outputMode("append")
  .option("checkpointLocation", "abfss://checkpoints@adls.dfs.core.windows.net/telemetry/")
  .start("abfss://bronze@adls.dfs.core.windows.net/telemetry/"))
```

---

## SECTION E: Azure Security and DevOps

### 47. How do you configure managed identity authentication between Data Factory and ADLS Gen2?

```
Step 1: Enable ADF System-Assigned Managed Identity (SAMI)
               |
               v
Step 2: Assign Azure RBAC on Storage Account (ADLS Gen2):
        Role: "Storage Blob Data Contributor"
        Scope: /subscriptions/.../storageAccounts/adlsdataengineerinprod
               |
               v
Step 3: Create ADF ADLS Gen2 Linked Service:
        Authentication Type: "System-Assigned Managed Identity"
        Test Connection: Verified via Entra ID Token Handshake
```
* **Security Benefit**: Eliminates hardcoded storage account access keys and prevents access keys from appearing in source control.

---

### 48. How do you implement private connectivity for data services?

```
+-------------------------------------------------------------------------------+
|                       CUSTOMER MANAGED VNET                                   |
|                                                                               |
|  [ Self-Hosted IR ] ===> VNet Peering ===> [ Azure Synapse / Databricks ]     |
+-------------------------------------------------------------------------------+
                                     |
                                     | Managed Private Endpoint (over Microsoft Backbone)
                                     v
+-------------------------------------------------------------------------------+
|                         ADF MANAGED VNET                                      |
|                                                                               |
|  [ Azure IR ] ===> Private Endpoint ===> [ ADLS Gen2 Storage Private Link ]   |
|                                     ===> [ Azure Key Vault Private Link ]     |
|                                     ===> [ Azure SQL Private Link ]           |
+-------------------------------------------------------------------------------+
```

1. **ADF Managed Virtual Network**: Enable Managed VNet on the Azure Integration Runtime.
2. **Managed Private Endpoints**: Provision private connections from the Managed VNet to ADLS Gen2, Azure SQL, and Azure Key Vault.
3. **Approve Private Connections**: Approve pending endpoint requests in the target service's **Networking** blade.
4. **Disable Public Access**: Block public network access on all target data services.

---

### 49. How do you manage Azure Key Vault secrets across environments?

1. **Environment-Specific Vaults**: Provision dedicated vaults per environment (`akv-data-dev`, `akv-data-tst`, `akv-data-prd`).
2. **Standard Secret Names**: Maintain identical secret names across vaults (`sql-admin-password`, `sftp-private-key`).
3. **Parameterized Linked Services**: Configure the Key Vault Linked Service URL to use environment parameters:
   ```json
   "baseUrl": "https://@{linkedService().KeyVaultName}.vault.azure.net/"
   ```
4. **RBAC Over Access Policies**: Use **Azure Key Vault RBAC** and assign the `Key Vault Secrets User` role to ADF Managed Identities and DevOps service principals.

---

### 50. How would you implement CI/CD for Data Factory pipelines and linked services?

```
[ Feature Branch ] ---> Pull Request ---> [ Collaboration Branch: 'main' ]
                                                      |
                                        Automated Build / NPM Publish Package
                                                      |
                                                      v
                                        Generates ARM / Bicep Templates
                                                      |
                                                      v
                                    [ Azure DevOps / GitHub Actions ]
                                                      |
                         +----------------------------+----------------------------+
                         |                                                         |
                         v                                                         v
         [ Test Environment Deployment ]                           [ Production Deployment ]
         (Override parameters via ARM template:                    (Override parameters via ARM template:
          - Target Storage URLs                                     - Target Storage URLs
          - Key Vault Base URLs                                     - Key Vault Base URLs
          - Compute Cluster Sizes)                                  - Compute Cluster Sizes)
```

---

### 51. What is your strategy for promoting pipelines across environments while keeping configuration environment-specific?

* **Use ADF Template Parameterization**: Configure an `arm-template-parameters-definition.json` file in the root repository to dictate which linked service properties are exposed as ARM parameters.
* **Environment-Specific Parameter Overrides**: Use Azure DevOps pipeline variables or GitHub Actions environments to pass environment-specific parameters during deployment:
  ```yaml
  - task: AzureResourceManagerTemplateDeployment@3
    inputs:
      deploymentScope: 'Resource Group'
      action: 'Create Or Update Resource Group'
      resourceGroupName: $(TargetResourceGroup)
      location: 'East US'
      templateLocation: 'Linked Artifact'
      csmFile: '$(Pipeline.Workspace)/drop/ARMTemplateForFactory.json'
      csmParametersFile: '$(Pipeline.Workspace)/drop/ARMTemplateParametersForFactory.json'
      overrideParameters: '-factoryName "$(DataFactoryName)" -ls_adls_properties_typeProperties_url "$(StorageAccountUrl)" -ls_akv_properties_typeProperties_baseUrl "$(KeyVaultUrl)"'
  ```

---

### 52. How do you implement data lineage, audit logging, and role-based access?

1. **Data Lineage**: Connect Azure Data Factory, Synapse, and Databricks to **Microsoft Purview**. ADF pipelines automatically publish execution metadata and asset lineage down to the column level.
2. **Audit Logging**: Route diagnostic settings across all data services (ADF, Storage, Synapse) to a centralized **Azure Log Analytics Workspace**:
   * Track who read, wrote, or dropped data tables using `AzureDiagnostics` logs.
3. **Role-Based Access Control (RBAC)**:
   * *Data Engineers*: `Data Factory Contributor`, `Storage Blob Data Contributor` (Dev environment only).
   * *Automated Service Principals*: `Data Factory Contributor` (Prod).
   * *Business Analysts*: `Storage Blob Data Reader` on Gold/Curated layers only.

---

### 53. How would you monitor data freshness, pipeline SLAs, and data quality?

```
+------------------------------------------------------------------------------------+
|                         CONTINUOUS OBSERVABILITY ARCHITECTURE                      |
|                                                                                    |
|  [ Azure Monitor Diagnostic Logs ] ===> Log Analytics Workspace                   |
|                                               |                                    |
|  +--------------------------------------------+---------------------------------+  |
|  |                                            |                                 |  |
|  v                                            v                                 v  |
| [ SLA Breach Alert ]                  [ KQL Freshness Check ]         [ Data Quality   |
| Pipeline runtime > 2 hrs              SELECT MAX(IngestTime)          Metrics Dashboard|
| -> PagerDuty / Logic App              Alert if > 4 hours old          (Power BI)       |
+------------------------------------------------------------------------------------+
```

* **Data Freshness Checks**: Run scheduled health-check queries against target tables:
  ```sql
  SELECT DATEDIFF(minute, MAX(ModifiedTimestamp), GETUTCDATE()) AS FreshnessLagMinutes
  FROM silver.Orders;
  ```
* **SLA Alerts**: Configure Azure Monitor alerts on ADF pipelines when execution time exceeds the target SLA threshold.

---

### 54. Explain the ADF managed virtual network and managed private endpoints.

* **Managed VNet**: A virtual network provisioned and managed automatically by Microsoft for your Azure Integration Runtime, isolating compute resources from the multi-tenant public network.
* **Managed Private Endpoints**: Private network interfaces instantiated inside the ADF Managed VNet that connect securely to your Azure PaaS data stores via Private Link.
* **Benefits**:
  * Eliminates the need to maintain, patch, and manage Self-Hosted IR virtual machines for cloud-to-cloud private data transfers.
  * Ensures data remains on the Microsoft private network backbone without traversing the public internet.

---

### 55. What is the ADF Git workflow (collaboration branch, `adf_publish`, ARM template parameters) and the newer automated publish with npm?

#### Legacy Approach (`adf_publish`)
1. Developers work in feature branches and merge into the collaboration branch (`main`).
2. A developer clicks **Publish** in the ADF UI, which generates ARM templates and writes them to the `adf_publish` branch.
3. CI/CD pipelines deploy the templates from the `adf_publish` branch.
4. *Problem*: Requires manual UI action to publish, creating a bottleneck in automated CI/CD pipelines.

#### Modern Approach: Automated Build with NPM (`@microsoft/azure-data-factory-utilities`)
* Eliminates the manual UI publish step and the `adf_publish` branch.
* A CI pipeline validates JSON configurations and generates ARM templates automatically on pull request merges:
  ```bash
  npm run build export $(Build.Repository.LocalPath) /subscriptions/.../resourceGroups/.../providers/Microsoft.DataFactory/factories/myAdf $(Build.ArtifactStagingDirectory)/arm-template
  ```

---

### 56. How do you use Microsoft Purview for cataloging, classification, and lineage?

1. **Automated Scanning**: Configure scheduled Purview scans across ADLS Gen2, Synapse, SQL Server, and Databricks Metaspores.
2. **Data Classification**: Use built-in system classification rules (credit card numbers, national IDs, email addresses) and custom regex rules to tag sensitive data automatically.
3. **End-to-End Lineage Tracking**: ADF activities automatically push execution lineage to Purview, visualizing source-to-sink transformations:
   ```
   [ SQL Server: Customers ] ===> [ ADF Copy: RawIngest ] ===> [ ADLS Gen2: bronze/customers.parquet ]
                                                                             |
                                                                             v
   [ Power BI Report ] <=== [ Synapse View: DimCustomer ] <=== [ Databricks: silver_merge ]
   ```

---

## SECTION F: Scenario-Based Questions

### 57. Design an end-to-end pipeline that loads 100 source tables daily, performs incremental processing, and publishes a dimensional warehouse.

```
+---------------------------------------------------------------------------------------+
| 1. INGESTION (ADF Metadata-Driven Framework)                                          |
|    - Control Table -> Lookup -> ForEach (20 concurrent)                              |
|    - Copy Activity (SHIR / Azure IR) -> Staged incremental appends to ADLS Gen2 Bronze|
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
| 2. CLEANSE & MERGE (Azure Databricks / Spark ELT)                                     |
|    - Read Delta Bronze -> Validate data quality constraints                           |
|    - MERGE INTO Silver Delta Tables (Idempotent CDC resolution)                       |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
| 3. MODELING & SERVING (Synapse Dedicated SQL Pool / Fabric Warehouse)                 |
|    - Synapse COPY INTO / PolyBase staging tables                                      |
|    - Stored Procedure executes atomic ELT dimensional loading                         |
|    - Process SCD Type 1 & Type 2 Dim updates -> Load Fact tables                      |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
| 4. RECONCILIATION & NOTIFICATION                                                      |
|    - Audit Framework validates row counts and financial totals                        |
|    - Power BI Semantic Models refreshed via API webhook                               |
+---------------------------------------------------------------------------------------+
```

---

### 58. A source system cannot provide reliable timestamps. How would you implement incremental ingestion?

1. **Option A: Database Native Change Tracking / CDC**: Enable native Change Tracking on the source database (SQL Server, Oracle GoldenGate) to capture changes without relying on user-maintained timestamps.
2. **Option B: MD5 / SHA-2 Hash Comparison**:
   * Ingest current primary keys and non-primary key column values into an intermediate staging file.
   * Generate an `xxhash64` or `SHA-256` hash of concatenated row values.
   * Compare incoming hashes against existing target table hashes to identify new, modified, and deleted records.
3. **Option C: Staging Full Extract with In-Engine Difference Detection**:
   ```sql
   -- Identify changed and new records
   SELECT src.*, 'UPSERT' AS ActionCode
   FROM staging.Customers AS src
   LEFT JOIN silver.Customers AS tgt ON src.CustomerID = tgt.CustomerID
   WHERE tgt.CustomerID IS NULL OR src.HashValue != tgt.HashValue;
   ```

---

### 59. A pipeline fails after writing half of the target data. How would you restart it without duplicates or missing records?

1. **Idempotent Destination Writes**:
   * *File Sinks*: Write output files to a temporary directory (`_staging/run_id/`). Move files to the final destination directory using an atomic directory move operation only after the complete batch succeeds.
   * *Database Sinks*: Load into staging tables first, then run updates and inserts within an explicit transactional block (`BEGIN TRANSACTION ... COMMIT`).
2. **Deterministic Delta Lake Merges**:
   * Replace non-idempotent appends with `MERGE INTO` operations using unique business keys:
     ```sql
     MERGE INTO target USING source ON target.ID = source.ID ...
     ```
3. **Partition Overwrites**: If writing to a partitioned table, use dynamic partition overwrites so rerunning a failed batch cleanly overwrites matching partitions:
   ```python
   df.write.format("delta").mode("overwrite").option("replaceWhere", "OrderDate = '2026-03-30'").save(path)
   ```

---

### 60. A nightly data load exceeds its SLA by two hours. How would you identify the bottleneck?

```
                                  TRIAGE WORKFLOW
                                         |
     +-----------------------------------+-----------------------------------+
     |                                   |                                   |
[ ADF Orchestration Layer ]     [ Spark Transformation Layer ]      [ Data Warehouse Layer ]
Check:                          Check:                              Check:
- High Queue Duration           - Long stages in Spark UI           - DMVs: `sys.dm_pdw_waits`
- Low DIU allocations           - Executor memory spill             - Resource class / WLM queuing
- Single-threaded ForEach       - Key skew on wide join             - Lock contention / Blocking
- Small file proliferation      - Garbage Collection > 15%          - Fragmented columnstore indexes
```

1. **Check the ADF Run Breakdown**: Determine if the delay occurred during Ingestion (Copy Activity), Transformation (Databricks/Data Flow), or Warehouse Loading (Synapse/SQL).
2. **Spark UI Diagnostics**: If transformation was slow, look for:
   * **Task Skew**: A few long-running tasks handling disproportionately large data partitions.
   * **Spill**: Memory spill to disk during sorts or aggregations.
3. **Synapse Dedicated Pool Diagnostics**: If warehouse loading was slow, look for concurrency slot bottlenecks or resource contention:
   ```sql
   SELECT request_id, status, total_elapsed_time, command 
   FROM sys.dm_pdw_exec_requests WHERE status = 'Running';
   ```

---

### 61. How would you implement historical backfill while daily loads continue running?

```
========================= STORAGE / TABLE PARTITIONS =========================
Daily Incremental:   [ Today: 2026-03-30 ]  ====> Appends/Merges to Target
                                                       ^
Historical Backfill: [ 2024-01-01 to 2025-12-31 ] ====/ (Isolated Jobs / Dedicated Slots)
```

1. **Pipeline Decoupling**: Build a dedicated backfill pipeline (`pl_orders_backfill`) completely isolated from the daily ingestion pipeline (`pl_orders_daily`).
2. **Target Isolation**:
   * *Partition Slicing*: Run backfills using partition-bounded windows (e.g., month-by-month), targeting only historical partition directories.
   * *Concurrency Protection*: Avoid running concurrent merges against the same table partitions to prevent `ConcurrentModificationException` errors.
3. **Resource Isolation**: Run backfill jobs on separate, dedicated compute clusters during off-peak hours to avoid competing with daily SLA workloads.

---

### 62. How would you migrate a legacy SQL Server warehouse and SSIS environment to Azure?

```
PHASE 1: Foundation Setup
  - Deploy Landing Zone: Core VNet, ExpressRoute/VPN, Storage Accounts (ADLS Gen2).
  - Deploy Self-Hosted IR on an on-prem server or Azure VM.

PHASE 2: Database Migration
  - Migrate SQL Server schemas to Azure SQL / Synapse / Fabric using Azure Database Migration Service (DMS).
  - Run compatibility assessments using the Data Migration Assistant (DMA).

PHASE 3: SSIS Package Migration
  - Provision Azure-SSIS Integration Runtime.
  - Deploy SSIS project to Azure SSISDB; configure environments and credentials to access cloud targets.

PHASE 4: Modernize to ELT (Target State)
  - Replace operational SSIS packages with ADF metadata-driven ingestion pipelines.
  - Migrate stored procedure transformation logic to Spark (Databricks) or dbt on Synapse.
  - Decommission the on-prem SQL Server and Azure-SSIS compute.
```

---

### 63. Design a reconciliation framework that verifies counts, amounts, and business keys across source and target systems.

#### Automated Reconciliation Engine
```
[ Source Database ]                           [ Target Data Lake / Mart ]
         |                                                 |
SELECT COUNT(*), SUM(Amount),                      SELECT COUNT(*), SUM(Amount),
CHECKSUM_AGG(BINARY_CHECKSUM(Key))                 CHECKSUM_AGG(BINARY_CHECKSUM(Key))
         |                                                 |
         +------------------------+------------------------+
                                  |
                                  v
                [ Reconciliation Engine (Databricks / ADF) ]
                                  |
            Are totals within allowed tolerance threshold (0.00%)?
                               /      \
                             YES       NO
                             /          \
      [ Log Success & Promote ]        [ HALT PIPELINE ]
                                       - Raise High-Severity Alert
                                       - Write Discrepancies to Audit Table
```

#### Discrepancy Identification Query
```sql
-- Find specific mismatched records
SELECT src.OrderID, src.Amount AS SourceAmount, tgt.TotalNetAmount AS TargetAmount
FROM staging.Orders AS src
FULL OUTER JOIN dbo.FactOrders AS tgt ON src.OrderID = tgt.OrderID
WHERE src.OrderID IS NULL 
   OR tgt.OrderID IS NULL 
   OR ABS(src.Amount - tgt.TotalNetAmount) > 0.01;
```

---

### 64. Explain how you handled a production data quality incident that affected business reporting.

* **Incident Summary**: A morning financial dashboard reported incorrect total sales numbers, showing duplicate revenue figures for multiple business units.
* **Root Cause Investigation**:
  * An upstream transaction system failed and resumed processing, emitting two hours of duplicated event messages with identical business keys but updated timestamps.
  * A downstream pipeline using an append-only pattern inserted these duplicate records instead of running an idempotent upsert, corrupting aggregates in the Gold reporting layer.
* **Immediate Remediation**:
  1. Sent a status communication to stakeholders and paused downstream Power BI dataset refreshes.
  2. Identified the affected commit range in the Gold Delta table and used **Delta Time Travel** to restore the table to the last known good commit:
     ```sql
     RESTORE TABLE gold.sales_summary TO VERSION AS OF 104;
     ```
  3. Re-ran the failed processing batch through an updated pipeline using an idempotent `MERGE INTO` operation to resolve the duplicates.
* **Permanent Preventive Measures**:
  1. Replaced append-only logic with strict deduplication using `MERGE INTO` keyed on business identifiers.
  2. Added **Great Expectations / Delta Live Tables Expectations** to catch duplicate business keys prior to writing to Gold layers.
  3. Added an automated reconciliation step that verifies source and target row counts and revenue totals before refreshing reporting layers.

---

### 65. A source table had hard deletes that were not captured. How do you detect and handle them?

```
Source System Table                     Target Lakehouse (Silver Table)
Keys: [ 101, 102, 104 ]                 Keys: [ 101, 102, 103, 104 ]
                                                 ^
                                                 |
[ Full Key Extraction: 101, 102, 104 ]           |
              |                                  |
              v                                  |
[ Anti-Join against Target: Key 103 Missing! ] --+
              |
              v
[ Execute Soft Delete: UPDATE Target SET IsDeleted = 1 WHERE ID = 103 ]
```

1. **Lightweight Key Extraction**: Query the source for primary keys only:
   ```sql
   SELECT CustomerID FROM dbo.Customers;
   ```
2. **Compare Keys via Anti-Join**: Run an anti-join between the extracted source keys and the target table keys to identify missing records:
   ```python
   source_keys_df = spark.read.table("staged_source_keys")
   target_df = spark.read.table("silver.Customers").filter("IsDeleted = 0")

   deleted_keys_df = target_df.join(
       source_keys_df,
       target_df["CustomerID"] == source_keys_df["CustomerID"],
       how="left_anti"
   ).select(target_df["CustomerID"])
   ```
3. **Execute Soft Deletes**: Update the target table to flag missing records as deleted:
   ```python
   target_delta = DeltaTable.forName(spark, "silver.Customers")
   target_delta.alias("tgt").merge(
       deleted_keys_df.alias("del"),
       "tgt.CustomerID = del.CustomerID"
   ).whenMatchedUpdate(
       set={"IsDeleted": "lit(1)", "DeletedTimestamp": "current_timestamp()"}
   ).execute()
   ```

---

### 66. A source schema changed overnight (column added, renamed, or type changed). How should your pipeline react?

```
                     SCHEMA CHANGE DETECTED
                               |
     +-------------------------+-------------------------+
     |                         |                         |
[ Column Added ]          [ Column Renamed ]        [ Incompatible Type Change ]
- Non-breaking            - Breaking                - Breaking (e.g., string to int)
Action:                   Action:                   Action:
* Auto Loader / Delta      * Treat as ADD + DROP     * Route to Quarantine table
  appends new column         (New column added,      * Throw DataQualityAlert
* Backfill NULLs             old column becomes NULL)* Maintain pipeline uptime;
                             Update mapping views      flag for manual triage
```

1. **New Columns**: Use Delta Lake schema evolution (`mergeSchema = true`) or Auto Loader (`cloudFiles.schemaEvolutionMode = addNewColumns`) to append the new column automatically without breaking downstream pipelines.
2. **Renamed Columns**: A rename appears as a dropped column and an added column.
   * Maintain backward compatibility in reporting layers by creating a database **View** that aliases the new column back to the original name until downstream reports are updated.
3. **Data Type Changes**: If incoming data cannot be safely cast to the existing type, write the affected records to a **Quarantine Table** with a `SchemaMismatchException` tag. The pipeline continues processing valid rows while sending an automated notification to engineering.