# Azure Databricks Data Engineer (10+ Years Experience) — Master Technical Reference Manual

## SECTION A: Azure Databricks Platform Fundamentals

### 1. Explain the architecture of Azure Databricks and how it integrates with Azure services.

Azure Databricks employs a decoupled, bi-partite architecture split across a Microsoft/Databricks-managed Control Plane and a customer-owned Data Plane (Compute Plane), integrated deeply with Microsoft Azure's control and identity boundaries.

```
+---------------------------------------------------------------------------------------------------+
| CONTROL PLANE (Microsoft / Databricks Managed Subscription)                                        |
|  - Web UI, Workspace Management, Notebook Service, REPL State, Workflow Job Scheduler             |
|  - Unity Catalog Account Metastore Service (Metadata & Lineage Engine)                            |
+---------------------------------------------------------------------------------------------------+
       |                                                    ^
       | Secure Cluster Connectivity (SCC) Relay            | REST APIs, Unity Catalog Metastore RPC
       v (Port 443 Outbound Only - No Public IPs)           |
+---------------------------------------------------------------------------------------------------+
| COMPUTE / DATA PLANE (Customer Azure Subscription & VNet)                                         |
|                                                                                                   |
|  Customer VNet (VNet-Injected)                                                                    |
|  +-----------------------------------+   +------------------------------------+                   |
|  | Host Subnet (Worker VMs)          |   | Container Subnet (Worker VMs)      |                   |
|  | - Apache Spark Driver VM          |   | - Apache Spark Worker Pods/VMs     |                   |
|  | - Local SSDs / NVMe Cache         |   | - Photon Native Vectorized C++ Eng |                   |
|  +-----------------------------------+   +------------------------------------+                   |
|                   |                                       |                                       |
|                   +-------------------+-------------------+                                       |
|                                       | (Azure Private Endpoints / Microsoft Backbone)            |
+---------------------------------------+-----------------------------------------------------------+
                                        |
                                        v
+---------------------------------------------------------------------------------------------------+
| AZURE INTEGRATED SERVICES                                                                         |
|  - Storage: Azure Data Lake Storage (ADLS) Gen2 (Managed Identity / Private Link)                 |
|  - Identity: Microsoft Entra ID (OIDC / OAuth Tokens, Service Principals, SCIM User Sync)          |
|  - Secrets & Governance: Azure Key Vault (Backed Secret Scopes), Microsoft Purview                |
|  - Streaming & Ingestion: Azure Event Hubs (Kafka/AMQP), Azure Data Factory (ADF Linked Service)  |
|  - Observability: Azure Monitor, Log Analytics Workspaces (Diagnostic Settings)                    |
+---------------------------------------------------------------------------------------------------+
```

---

### 2. Explain the control plane, compute plane, workspace, clusters, jobs, and SQL warehouses.

* **Control Plane**: Managed infrastructure hosting the cluster manager, web application backend, Databricks Jobs orchestrator, and Unity Catalog metadata store. Encrypted at rest and in transit.
* **Compute (Data) Plane**: Customer-owned virtual network where computational engines (clusters, warehouses) run. Data never leaves the data plane to reside in the control plane.
* **Workspace**: The logical software-as-a-service (SaaS) boundary providing identity assignment, folder structure, UI, and computational association.
* **Clusters**: Distributed Spark runtimes consisting of a Driver VM and worker VM instances:
  * **All-Purpose Compute**: Interactive clusters utilized for collaborative development, exploratory analysis, and ad-hoc notebook execution.
  * **Job Compute**: Ephemeral, single-tenant clusters provisioned exclusively for the lifecycle of a Databricks Workflow task, terminating immediately on run completion.
* **Jobs**: The production workflow orchestration engine capable of running directed acyclic graphs (DAGs) of tasks (notebooks, Python wheels, SQL, dbt, JARs).
* **SQL Warehouses**: Optimized, auto-scaling compute pools running the Photon vectorized C++ engine, tailored specifically for low-latency SQL, business intelligence (BI), and high-concurrency tabular workloads.

---

### 3. Compare classic compute, serverless compute, job compute, and all-purpose compute.

| Dimension | All-Purpose Compute | Job Compute | Serverless Compute (Workflows / SQL) |
| :--- | :--- | :--- | :--- |
| **Compute Plane Location** | Customer VNet (Classic) | Customer VNet (Classic) | Databricks Serverless Compute Plane (Secure Azure Subscription) |
| **Startup Latency** | 3 – 7 minutes | 3 – 5 minutes (reduced via Pools) | **2 – 10 seconds** (Instant warm capacity) |
| **Cost Profile (DBU Multiplier)** | Highest rate | Discounted batch rate (~50% of all-purpose) | Workload-optimized unit pricing; zero idle cost |
| **Isolation Model** | Multi-user / Shared or Single User | Isolated to a single job execution | Container-isolated per task execution environment |
| **VNet Control** | Full customer VNet injection | Full customer VNet injection | Managed VNet; connects to storage via Network Connectivity Config (NCC) |
| **Primary Use Case** | Ad-hoc R&D, experimentation | Scheduled batch production pipelines | BI queries, ad-hoc dashboards, low-latency streaming pipelines |

---

### 4. How do you configure Azure Databricks to access ADLS Gen2 securely?

The enterprise standard for ADLS Gen2 integration enforces token-less, secret-less access mediated strictly through **Unity Catalog** and **Microsoft Entra ID Managed Identities**.

```
[ Databricks Cluster ] 
       | (Requests access to table)
       v
[ Unity Catalog Metastore ] 
       | (Validates SQL GRANTs, signs storage delegation token)
       v
[ Access Connector for Azure Databricks ] ===(Managed Identity)===> [ ADLS Gen2 Storage Account ]
                                                                     (Role: Storage Blob Data Contributor)
```

1. **Deploy an Azure Access Connector**: A native Azure resource (`Microsoft.Databricks/accessConnectors`) provisioned with a System-Assigned Managed Identity or User-Assigned Managed Identity.
2. **Assign Storage RBAC**: Grant the Managed Identity the **Storage Blob Data Contributor** role on the specific ADLS Gen2 storage accounts:
   ```bash
   az role assignment create \
     --assignee-object-id <access-connector-identity-principal-id> \
     --role "Storage Blob Data Contributor" \
     --scope "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.Storage/storageAccounts/<adls-account>"
   ```
3. **Register Storage Credential in Unity Catalog**:
   ```sql
   CREATE STORAGE CREDENTIAL access_connector_cred
   AZURE_MANAGED_IDENTITY (
     RESOURCE_ID = '/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.Databricks/accessConnectors/<connector-name>'
   )
   COMMENT 'Production ADLS Gen2 Storage Credential';
   ```
4. **Create External Location**:
   ```sql
   CREATE EXTERNAL LOCATION prod_silver_location
   URL 'abfss://silver@adlsgen2prod.dfs.core.windows.net/'
   WITH (STORAGE CREDENTIAL access_connector_cred)
   COMMENT 'External storage location pointing to Silver container';
   ```

---

### 5. Explain the difference between a storage credential, external location, and external table in Unity Catalog.

```
+-----------------------------------------------------------------------------------+
| STORAGE CREDENTIAL: Encapsulates authentication                                   |
| (Azure Managed Identity / Access Connector resource ID)                           |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| EXTERNAL LOCATION: Combines Storage Credential with an absolute Cloud URI         |
| (e.g., abfss://container@storage.dfs.core.windows.net/finance/)                   |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| EXTERNAL TABLE: Tabular registration of schema and data pointing to the path      |
| (e.g., CREATE TABLE finance.gold.invoices LOCATION 'abfss://.../finance/invoices')|
+-----------------------------------------------------------------------------------+
```

* **Storage Credential**: Represents the authentication handshake. Contains no URI. It represents *who* is connecting (Azure Managed Identity).
* **External Location**: Binds a Storage Credential to an authorized cloud storage path (*where* the credential is authorized to read/write). Administrators issue `GRANT READ, WRITE ON EXTERNAL LOCATION ... TO role`.
* **External Table**: The logical schema registered inside a catalog/schema whose underlying Parquet data files reside at an explicit cloud path defined within an External Location. Dropping an external table drops **only** the metadata in Unity Catalog; physical cloud files remain untouched.

---

### 6. How do you configure private connectivity between Azure Databricks and Azure storage?

To block all public internet access between the Data Plane VNet and ADLS Gen2:

```
[ Databricks Private Subnet ] 
       |
  (Private Endpoint NIC: 10.100.2.15)
       |
  [ Azure Private Link ]
       | (Microsoft Internal Backbone - Bypass Internet)
       v
[ ADLS Gen2: privatelink.dfs.core.windows.net (Public Access Disabled) ]
```

1. **Deploy Azure Private Endpoint**: Attach a private endpoint to the target ADLS Gen2 account for sub-resource `dfs`.
2. **Link to Private DNS Zone**: Map the private IP to the target resource using the private DNS zone `privatelink.dfs.core.windows.net`.
3. **VNet Ingestion**: Inject the Databricks workspace into a custom customer VNet (VNet Injection) possessing a route to the subnet hosting the Private Endpoint or peered to a centralized Network Hub.
4. **Storage Account Firewall**: Disable public network access on ADLS Gen2 (`Public network access: Disabled`), permitting traffic exclusively via Private Link connections.
5. **Azure Databricks Network Connectivity Config (NCC)**: If utilizing Serverless compute, configure an NCC in the Databricks Account Console to route Serverless compute requests across private endpoints to the storage account.

---

### 7. What are access connectors for Azure Databricks, and how do managed identities help?

The **Access Connector for Azure Databricks** (`Microsoft.Databricks/accessConnectors`) is a native first-party Azure Resource Manager (ARM) resource that proxies access to Azure data stores on behalf of the Databricks engine.
* **Elimination of Secret Management**: Completely eradicates hard-coded Service Principal Client Secrets, Storage Account Shared Access Signatures (SAS), and Account Keys from configuration scripts and Key Vault calls.
* **Elimination of Credential Pass-through**: Replaces the deprecated, vulnerable Azure Active Directory Credential Passthrough model with unified, token-based IAM delegation.
* **Fine-Grained Role Scoping**: Enables binding different managed identities (User-Assigned Managed Identities) to specific Unity Catalog Storage Credentials, allowing strict network-level isolation between environments (e.g., finance storage access connector vs. marketing storage access connector).

---

### 8. How do you manage cluster policies, runtime versions, libraries, and compute permissions?

#### Cluster Policies
Cluster Policies are JSON definitions that enforce cost guardrails, configuration locks, and tagging schemas across all compute creation.
```json
{
  "spark_version": {
    "type": "fixed",
    "value": "auto:latest-lts",
    "hidden": false
  },
  "autoscale.min_workers": {
    "type": "fixed",
    "value": 2
  },
  "autoscale.max_workers": {
    "type": "range",
    "maxValue": 16,
    "defaultValue": 8
  },
  "node_type_id": {
    "type": "allowlist",
    "values": ["Standard_E8ds_v5", "Standard_E16ds_v5"],
    "defaultValue": "Standard_E8ds_v5"
  },
  "custom_tags.CostCenter": {
    "type": "regex",
    "pattern": "^CC-[0-9]{4}$"
  }
}
```

#### Runtime Versions & Libraries
* **LTS Standardization**: Standardize all production workflows on Long Term Support (LTS) runtimes (e.g., Databricks Runtime 15.4 LTS) to guarantee a minimum 2-year support lifecycle and stability.
* **Library Management**: Isolate libraries by avoiding cluster-scoped or global init scripts. Enforce library installations via **Python Wheel packages** declared explicitly inside Databricks Asset Bundles (DABs) or task-level parameters:
  ```yaml
  libraries:
    - whl: ./dist/etl_engine-1.2.0-py3-none-any.whl
  ```

#### Compute Permissions
* Revoke `CAN_CREATE` clusters at the workspace level for standard users.
* Assign access only to predefined cluster policies (`CAN_USE` on "Restricted Policy").
* Compute creation is restricted to Platform Engineers and Service Principals driving CI/CD.

---

### 9. How would you isolate development, testing, and production workloads?

Enterprise isolation requires structural separation across identity, networking, workspace, and storage tiers:

```
+----------------------------------------------------------------------------------------------------+
| IDENTITY LAYER: Microsoft Entra ID (Centralized Groups: AAD_Engineers, AAD_ServicePrincipals)      |
+----------------------------------------------------------------------------------------------------+
                                                  |
+-------------------------------------------------+--------------------------------------------------+
| WORKSPACE ISOLATION (Dedicated VNets & Data Plane Subnets)                                         |
|                                                                                                    |
|  [ ws-dev-eastus ]                 [ ws-stage-eastus ]                 [ ws-prod-eastus ]          |
|  - Dev Cluster Policies            - Staging Job Pools                 - Production Serverless /   |
|  - Interactive Access              - Automated Integration Tests         Single-Node Job Compute   |
|                                                                        - Zero Interactive Access   |
+----------------------------------------------------------------------------------------------------+
                                                  |
+-------------------------------------------------+--------------------------------------------------+
| GOVERNANCE: Single Account-Level Unity Catalog Metastore                                           |
|                                                                                                    |
|  Catalog: dev_catalog              Catalog: stage_catalog              Catalog: prod_catalog        |
|  (Workspace Bindings: ws-dev)      (Workspace Bindings: ws-stage)     (Workspace Bindings: ws-prod)|
+----------------------------------------------------------------------------------------------------+
                                                  |
+-------------------------------------------------+--------------------------------------------------+
| STORAGE ISOLATION (Distinct ADLS Gen2 Accounts & Cryptographic Keys)                               |
|                                                                                                    |
|  Storage: adlsdevlake              Storage: adlsstagelake              Storage: adlsprodlake        |
+----------------------------------------------------------------------------------------------------+
```

* **Workspace-Catalog Bindings**: Explicitly bind `prod_catalog` exclusively to the `ws-prod-eastus` workspace. Developers in `ws-dev-eastus` cannot see, query, or bind execution engines to production catalogs.
* **Storage Account Segregation**: Separate subscriptions or isolated storage accounts guarantee that accidental elevated IAM rights in Dev cannot bridge network boundaries to access Production data files.

---

### 10. How do you troubleshoot a cluster startup failure or a workspace connectivity issue?

#### Cluster Startup Failure Triage
1. **Cloud Provider Resource Quotas**: Inspect the Driver/Worker launch event logs. If errors state `OperationNotAllowed` or `QuotaExceeded`, your Azure subscription has reached its regional vCPU limit for that specific VM family (e.g., `Standard EDSv5 Family Cores`).
2. **Subnet IP Exhaustion**: If clusters stall at *Acquiring compute*, inspect the Azure VNet subnets. Databricks requires 2 IPs per node across Host and Container subnets. Exhausted subnets prevent new VM NIC assignment.
3. **Init Script Failures**: If an init script exits with a non-zero code, the entire cluster aborts launch. Inspect `Init Script Logs` via cluster metrics to locate failing pip installs or network timeouts.
4. **Azure Policy Violations**: Ensure that subscription-level Azure Policies are not blocking tag specifications, public IP allocations, or unapproved VM SKUs.

#### Workspace Connectivity Triage
1. **Network Security Group (NSG) Rules**: Validate that custom VNet NSGs contain all mandatory Databricks platform ingress/egress rules (ports 443, 3306, 8443–8451 to the Databricks Control Plane tag).
2. **User-Defined Routes (UDR)**: If tunneling all egress via a Next-Hop Firewall/NVA (`0.0.0.0/0 -> 10.0.0.4`), verify that firewall rules allow outbound communication to Azure Databricks infrastructure IP addresses, Microsoft Entra ID endpoints, and cloud storage endpoints.

---

### 11. Explain compute access modes (standard/shared, dedicated/single user, no isolation) and their Unity Catalog implications.

| Access Mode | Unity Catalog Supported | Languages Allowed | User Access Model | Security Isolation Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Shared (Standard)** | **Yes** | SQL, Python | Multi-User | User code runs inside unprivileged containers; JVM-level virtualization restricts access to local file systems, native drivers, and system calls. |
| **Single User (Dedicated)**| **Yes** | SQL, Python, Scala, R | Exactly 1 assigned user or Service Principal | Full OS/JVM control allocated to that single user; supports workloads requiring customized JARs and low-level Spark modifications. |
| **No Isolation Shared** | **No** | SQL, Python, Scala, R | Multi-User | Legacy compute mode. Provides no security sandboxing. **Cannot be used with Unity Catalog-governed assets.** |

*Unity Catalog Implication*: For multi-user BI and transformation teams, **Shared** mode is mandatory to enforce SQL-level row/column masking. Single User mode is utilized for ML pipelines (Scala/R/custom CUDA environments) assigned explicitly to a designated Service Principal.

---

### 12. Why are DBFS mounts and storage account keys deprecated, and what replaces them?

#### Why They Are Deprecated
* **Security Blast Radius**: DBFS mounts (`dbfs:/mnt/`) store access keys or Service Principal secrets globally within the workspace. Once mounted, **any user** with workspace cluster access can read and write to the entire underlying cloud storage container, bypassing all granular table permissions.
* **Credential Exposure**: Storage Account Keys provide immutable root access, enabling complete data deletion, exfiltration, and administrative tampering without an audit trail.

#### What Replaces Them
* **Unity Catalog External Locations & Volumes**: Cloud storage paths are registered inside Unity Catalog and authorized via Azure Managed Identities.
* **Volume URIs**: Replaced by standard SQL paths:
  ```sql
  -- Access files without global DBFS exposure
  SELECT * FROM csv.`/Volumes/prod_catalog/raw_schema/landing_volume/orders.csv`;
  ```

---

### 13. How do instance pools reduce cluster start time and cost?

```
+-----------------------------------------------------------------------------------+
| AZURE DATABRICKS INSTANCE POOL                                                    |
|                                                                                   |
|  [ Idle Virtual Machines: Pre-provisioned, warmed OS, initialized runtimes ]      |
|  - VM 1 (Idle / Ready)    - VM 2 (Idle / Ready)    - VM 3 (Idle / Ready)          |
+-----------------------------------------------------------------------------------+
        |                                                   ^
        | Instant Attachment (15-40s)                       | Return on Termination
        v                                                   |
+-----------------------------------------------------------------------------------+
| ACTIVE EPHEMERAL JOB CLUSTER                                                      |
|  - Spark Driver VM        - Spark Worker VM 1     - Spark Worker VM 2             |
+-----------------------------------------------------------------------------------+
```

* **Pre-warmed Infrastructure**: Pools maintain a configurable buffer of idle, booted Azure VMs with pre-installed Databricks runtimes, reducing cluster provisioning latency from **5–7 minutes down to 30–60 seconds**.
* **Elimination of Cloud VM Churn**: Reallocating existing idle VMs minimizes Azure Resource Manager (ARM) API call volume, avoiding throttling during peak job schedules.
* **Cost Optimization Mechanics**:
  * Set `Min Idle = 0` during off-hours, scaling dynamically to a small buffer (`Min Idle = 2`) during critical production schedules.
  * Idle nodes in pools incur only the standard Azure VM infrastructure cost without incurring Databricks DBU charges until acquired by an active job.

---

## SECTION B: Advanced PySpark and Delta Lake

### 14. Explain Spark execution planning and the impact of wide transformations.

A PySpark query progresses through Catalyst optimization stages:
$$\text{Parsed Logical Plan} \longrightarrow \text{Analyzed Logical Plan} \longrightarrow \text{Optimized Logical Plan} \longrightarrow \text{Physical Plans} \longrightarrow \text{Tungsten CodeGen}$$

```
    NARROW DEPENDENCY (No Shuffle)             WIDE DEPENDENCY (Network Shuffle)
  df.filter() / df.select()                  df.groupBy() / df.join()

  Stage 1:                                   Stage 1:                Stage 2:
  +------------+     +------------+          +------------+          +------------+
  | Partition 1| ==> | Partition 1|          | Partition 1| ---\ /-> | Partition A|
  +------------+     +------------+          +------------+     X    +------------+
  | Partition 2| ==> | Partition 2|          | Partition 2| ---/ \-> | Partition B|
  +------------+     +------------+          +------------+          +------------+
  (Data processed in local thread memory)     (Data hashed, sorted, written to disk,
                                              and transferred across network sockets)
```

* **Narrow Dependency**: Each parent partition contributes to at most one child partition. Execution is pipelined inside a single CPU core's cache memory without moving data across network interfaces.
* **Wide Dependency**: Requires records across the cluster to be partitioned by key hashing across nodes. Wide dependencies introduce **Shuffle Exchange** barriers, forcing:
  1. Disk serialization and shuffle-write I/O.
  2. Network transport across physical rack switches.
  3. Deserialization, sorting, and shuffle-read stage boundaries, creating potential data skew bottlenecks.

---

### 15. How do you optimize a join between a 10 TB fact dataset and a small dimension dataset?

* **Broadcast Hash Join (BHJ)**: Replicate the small dimension table entirely onto every worker node's memory, completely eliminating the network shuffle of the 10 TB fact table.

```python
from pyspark.sql import functions as F

# Default auto-broadcast threshold is 10MB (10485760 bytes). 
# Bump threshold if dimension table fits safely in Executor Driver/Worker memory:
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 104857600) # 100MB

# Force Broadcast hint explicitly in PySpark
fact_df = spark.read.table("prod_catalog.gold.fact_sales") # 10 TB
dim_df = spark.read.table("prod_catalog.gold.dim_stores")  # 50 MB

optimized_join_df = fact_df.join(
    F.broadcast(dim_df),
    on="store_id",
    how="inner"
)
```

```
                 BROADCAST HASH JOIN
+---------------------------------------------------+
| Driver Node: Serializes Dim Table (50MB)          |
+---------------------------------------------------+
          |                     |
     (Broadcast)           (Broadcast)
          v                     v
+-------------------+ +-------------------+
| Executor 1        | | Executor 2        |
| Dim Hash Table    | | Dim Hash Table    |
|        ^          | |        ^          |
|        | (Local)  | |        | (Local)  |
| Fact Partition A  | | Fact Partition B  |
+-------------------+ +-------------------+
(Zero network shuffle of the 10 TB Fact Table)
```

---

### 16. How do you diagnose skewed partitions and executor memory issues?

```
Spark UI Stage Details: Task Distribution Metric Matrix
+---------+----------+----------+----------+----------+----------+--------------------+
| Metric  | Min      | 25th %   | Median   | 75th %   | Max      | Diagnosis          |
+---------+----------+----------+----------+----------+----------+--------------------+
| Duration| 1.2 sec  | 1.4 sec  | 1.8 sec  | 2.1 sec  | 54.2 min | CRITICAL DATA SKEW |
| Read Sz | 128 MB   | 130 MB   | 132 MB   | 135 MB   | 14.8 GB  | Task 412 is a      |
| Spill(D)| 0 B      | 0 B      | 0 B      | 0 B      | 22.4 GB  | Straggler/Spilling |
+---------+----------+----------+----------+----------+----------+--------------------+
```

#### Diagnosis Workflow
1. **Spark UI -> Stages Tab**: Expand Task Metrics. If the **Max** task processing time or data volume is orders of magnitude larger than the **Median/75th percentile**, data skew exists on the join or aggregation key.
2. **Spill (Memory) and Spill (Disk)**: If tasks run out of execution memory (`spark.memory.fraction`), they spill intermediate shuffle tables to local NVMe storage, drastically reducing processing throughput.
3. **Log Signatures**: Look for executor loss logs: `ExecutorLostFailure (exit code 137, Container killed by YARN/K8s for exceeding memory limits)`.

#### Remediation: Dynamic Key Salting
```python
from pyspark.sql import functions as F

SALT_BUCKETS = 8

# Add pseudo-random salt to large skewed fact dataset
fact_salted = fact_df.withColumn(
    "salt_key", 
    F.concat(F.col("skewed_join_id"), F.lit("_"), F.floor(F.rand() * SALT_BUCKETS))
)

# Replicate dimension table records across all possible salt combinations
dim_replicated = dim_df.withColumn("salt_array", F.array([F.lit(i) for i in range(SALT_BUCKETS)])) \
                       .withColumn("exploded_salt", F.explode("salt_array")) \
                       .withColumn("salt_key", F.concat(F.col("skewed_join_id"), F.lit("_"), F.col("exploded_salt"))) \
                       .drop("salt_array", "exploded_salt")

# Execute uniform distributed join without skew
balanced_join_df = fact_salted.join(dim_replicated, on="salt_key", how="inner").drop("salt_key")
```

---

### 17. Explain AQE, broadcast joins, predicate pushdown, and partition pruning.

* **Adaptive Query Execution (AQE)**: A runtime query optimization framework that examines physical runtime stage metrics after shuffle boundaries to dynamically adjust the remaining plan:
  * *Coalesce Partitions*: Combines tiny, fragmented post-shuffle partitions into standard ~128MB partitions.
  * *Dynamic Join Conversion*: Converts Sort-Merge Joins into Broadcast Hash Joins if runtime size falls below broadcast thresholds.
  * *Automatic Skew Join*: Splits large skewed tasks into sub-tasks automatically:
    ```sql
    SET spark.sql.adaptive.enabled = true;
    SET spark.sql.adaptive.skewJoin.enabled = true;
    ```
* **Predicate Pushdown**: Optimizes queries by pushing SQL `WHERE` clauses directly down to the file format storage reader (Parquet/Delta), reading only relevant column row groups and skipping entire blocks using embedded min/max file statistics.
* **Partition Pruning**: The query engine skips entire partition directories based on explicit partition key filters (e.g., `WHERE event_date = '2026-03-30'`), avoiding metadata scans of non-matching storage folders.

---

### 18. How do you optimize Delta tables with billions of records?

```
+-----------------------------------------------------------------------------------+
| LARGE DELTA TABLE LAYOUT STRATEGY (Billions of Rows)                              |
|                                                                                   |
|  Delta Table: prod_catalog.gold.fact_transactions                                 |
|  Layout Engine: LIQUID CLUSTERING (CLUSTER BY (account_id, transaction_timestamp))|
|  Target File Size: 256MB - 512MB (delta.targetFileSize)                           |
|  Deletion Vectors: ENABLED (delta.enableDeletionVectors = true)                   |
|  Optimization Strategy: Predictive Optimization (Managed Unity Catalog Service)   |
+-----------------------------------------------------------------------------------+
```

1. **Liquid Clustering**: Replace static directory partitioning with `CLUSTER BY`, avoiding small-file proliferation and data skew issues.
2. **Right-Size Data Files**: Increase target file sizes to 256MB–512MB for multi-terabyte tables to reduce metadata tracking overhead:
   ```sql
   ALTER TABLE prod_catalog.gold.fact_transactions 
   SET TBLPROPERTIES (
     'delta.targetFileSize' = '536870912',
     'delta.tuneFileSizesForRewrites' = 'true'
   );
   ```
3. **Enable Deletion Vectors**: Allows soft-deletes via inline bitmapped arrays, preventing complete Parquet file rewrites during updates and deletes.
4. **Predictive Optimization**: Leverage Unity Catalog's AI-managed background service to automate `OPTIMIZE` and `VACUUM` executions without configuring manual cron schedules.

---

### 19. Compare liquid clustering, partitioning, and Z-ordering. What factors determine your choice?

| Dimension | Directory Partitioning | Z-Ordering | Liquid Clustering (`CLUSTER BY`) |
| :--- | :--- | :--- | :--- |
| **Physical Layout** | Rigid, discrete directory structures (`/year=2026/`) | Multidimensional space-filling curves within files | Flexible, Hilbert-curve-like clustering inside uniform files |
| **Cardinality Limit** | Low cardinality only ($< 10{,}000$ unique paths) | High cardinality; maximum 3–4 columns | Low, medium, and high cardinality simultaneously |
| **Flexibility** | **Zero**: Modifying keys requires a full table rewrite | High: Can run `ZORDER BY` on arbitrary columns | **Highest**: Can change clustering keys dynamically via `ALTER TABLE` |
| **Small-File Risk** | Extremely high (over-partitioning leads to performance degradation) | Moderate (mitigated by explicit `OPTIMIZE`) | **None**: Automatically balances physical file sizes |

```
DECISION LOGIC FOR DELTA LAKE DATA LAYOUT:
                  Table Size > 100 GB?
                     /            \
                   NO             YES
                   /                \
        [ Do Not Partition ]     New Table Architecture?
        (Rely on stats)          /                    \
                               YES                    NO
                               /                        \
                  [ Liquid Clustering ]        Legacy Table with Multi-Column
                  (CLUSTER BY keys)            Filter Patterns?
                                               /             \
                                             YES              NO
                                             /                  \
                                     [ Z-ORDER BY ]     [ Partition on Low-Card Key ]
```

---

### 20. How do you optimize a MERGE INTO operation processing millions of CDC records daily?

```sql
-- High-Performance CDC Merge Pattern
MERGE INTO prod_catalog.silver.dim_customer AS target
USING (
  -- Deduplicate source batch to eliminate non-deterministic matches
  SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY cdc_timestamp DESC) as rn
    FROM staging_cdc_updates
  ) WHERE rn = 1
) AS source
ON target.customer_id = source.customer_id
-- Include partition/clustering column in ON condition to enable Data Skipping
AND target.registration_date >= '2024-01-01' 
WHEN MATCHED AND source.cdc_operation = 'D' THEN
  DELETE
WHEN MATCHED AND source.cdc_timestamp > target.last_updated THEN
  UPDATE SET 
    target.customer_name = source.customer_name,
    target.email = source.email,
    target.last_updated = source.cdc_timestamp
WHEN NOT MATCHED AND source.cdc_operation != 'D' THEN
  INSERT (customer_id, customer_name, email, registration_date, last_updated)
  VALUES (source.customer_id, source.customer_name, source.email, source.registration_date, source.cdc_timestamp);
```

#### Optimization Checkpoints
1. **Enable Deletion Vectors**: Dramatically speeds up row modifications and deletions by eliminating full-file copy-on-write cycles.
2. **Deterministic Source Deduplication**: Enforce windowed deduplication (`ROW_NUMBER()`) over source keys prior to the merge, preventing slow runtime fallback checks.
3. **Prune Partitions in the `ON` Condition**: Always provide partition or liquid clustering predicates inside the merge condition to skip non-matching target data files.

---

### 21. Explain Delta Lake transaction conflicts and how you resolve concurrent write failures.

Delta Lake enforces **Optimistic Concurrency Control (OCC)**. Transactions proceed assuming no conflicts exist; when writing, transactions attempt an atomic commit via the transaction log (`00000X.json`).

```
Transaction A (Append)  : [Reads Version 12] -------------(Writes Parquet)-------------> [Attempts Commit v13: SUCCESS]
Transaction B (Update)  : [Reads Version 12] --------(Writes Parquet)-------> [Attempts Commit v13: CONFLICT! Retries]
                                                                                          |
                                                             (Checks log: Did Tx A modify files Tx B touched?)
                                                              /                                       \
                                                            YES                                        NO
                                                            /                                           \
                                              [ Throw ConcurrentWriteException ]        [ Atomic Commit v14: SUCCESS ]
```

#### Conflict Resolutions
* **Enable Row-Level Concurrency**: Uses Deletion Vectors to isolate writes to distinct rows within the same physical Parquet files, resolving conflicts automatically.
* **Partition/Clustering Alignment**: Ensure concurrent jobs write to distinct physical partitions or clustering bands.
* **Exponential Backoff**: Configure automatic transaction retries for transient conflicts:
  ```python
  spark.conf.set("spark.databricks.delta.maxCommitAttempts", "10")
  ```

---

### 22. How do you implement SCD Type 2 while handling late-arriving changes and duplicate CDC events?

```
CDC STREAM: [Event: ID=101, Val='Old', Time=10:00]  ===> LANDS LATE AT 10:15
            [Event: ID=101, Val='New', Time=10:05]  ===> LANDS EARLY AT 10:06

SCD Type 2 Resolution requires re-evaluating the timeline:
Current Target State:
+-----+-------+------------+------------+------------+
| ID  | Value | StartTime  | EndTime    | IsCurrent  |
+-----+-------+------------+------------+------------+
| 101 | New   | 10:05      | 9999-12-31 | true       |
+-----+-------+------------+------------+------------+
Processed State after inserting late-arriving event (Time=10:00):
+-----+-------+------------+------------+------------+
| ID  | Value | StartTime  | EndTime    | IsCurrent  |
+-----+-------+------------+------------+------------+
| 101 | Old   | 10:00      | 10:05      | false      |  <-- Injected into timeline
| 101 | New   | 10:05      | 9999-12-31 | true       |
+-----+-------+------------+------------+------------+
```

#### PySpark Two-Stage MERGE Implementation
```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window
from delta.tables import DeltaTable

# 1. Deduplicate incoming batch and rank timeline
window_spec = Window.partitionBy("customer_id", "effective_timestamp").orderBy(F.col("ingest_timestamp").desc())
clean_cdc_df = incoming_batch_df.withColumn("rn", F.row_number().over(window_spec)).filter("rn = 1").drop("rn")

# 2. Stage 1: Close active current records whose timeline is superseded
target_delta = DeltaTable.forName(spark, "prod_catalog.silver.customer_scd2")

staged_updates = clean_cdc_df.alias("src").join(
    target_delta.toDF().alias("tgt"),
    on="customer_id"
).filter("tgt.is_current = true AND src.effective_timestamp > tgt.start_time") \
 .selectExpr("src.customer_id as merge_key", "src.*")

# 3. Stage 2: Union with raw incoming to insert both closed parent and new active record
staged_payload = staged_updates.unionByName(
    clean_cdc_df.selectExpr("NULL as merge_key", "*")
)

target_delta.alias("tgt").merge(
    staged_payload.alias("src"),
    "tgt.customer_id = src.merge_key AND tgt.is_current = true"
).whenMatchedUpdate(
    set={
        "is_current": "false",
        "end_time": "src.effective_timestamp"
    }
).whenNotMatchedInsert(
    values={
        "customer_id": "src.customer_id",
        "customer_state": "src.customer_state",
        "start_time": "src.effective_timestamp",
        "end_time": "to_timestamp('9999-12-31 23:59:59')",
        "is_current": "true"
    }
).execute()
```

---

### 23. How do you manage schema evolution without breaking downstream consumers?

* **`mergeSchema` Configuration**: Enable safe, backward-compatible additions (additive schema evolution) for batch and streaming pipelines:
  ```python
  df.write.format("delta").mode("append").option("mergeSchema", "true").saveAsTable("silver.telemetry")
  ```
* **Enforce Strict Typing via Schemas**: Never rely on automatic schema inference in production pipelines; enforce explicit StructTypes at the ingestion boundary.
* **Rescue Data Pattern**: Use Auto Loader's rescued data column (`_rescued_data`) to capture unexpected columns, schema mismatches, or malformed payloads without breaking downstream streaming jobs.
* **Semantic Decoupling**: Isolate physical schema changes from downstream consumers by exposing **Governance Views** over tables, preserving original column names and data types via virtual mapping.

---

### 24. Explain the role of OPTIMIZE, VACUUM, and Delta table history.

* **`OPTIMIZE`**: Compaction utility that merges collections of small Parquet files (~few megabytes) into standardized, large ~1GB files, reducing cloud storage metadata overhead.
* **`VACUUM`**: Storage reclamation tool that permanently purges unreferenced underlying physical cloud files marked as deleted in the transaction log past the retention period:
  ```sql
  -- Permanently purge historical files past 7 days
  VACUUM prod_catalog.silver.orders RETAIN 168 HOURS;
  ```
* **Delta Table History**: Append-only commit log tracking operations, metrics, user tokens, and timestamps, powering **Time Travel**:
  ```sql
  DESCRIBE HISTORY prod_catalog.silver.orders;
  SELECT * FROM prod_catalog.silver.orders VERSION AS OF 14;
  ```

---

### 25. How do you determine an appropriate file size and partition strategy for a large Delta table?

* **File Sizing**:
  * Default: **128 MB – 256 MB** for interactive analytical tables.
  * Multi-Terabyte/Petabyte: **512 MB – 1 GB** to balance high sequential read throughput against metadata overhead:
    ```sql
    ALTER TABLE prod_catalog.gold.large_table SET TBLPROPERTIES ('delta.targetFileSize' = '1073741824');
    ```
* **Partitioning Sizing Rules**:
  * Target a minimum of **1 GB of data per partition**.
  * Avoid partitioning tables under **100 GB**; use compaction and data skipping statistics instead.
  * Keep the total number of distinct partitions under **$10{,}000$** to avoid degrading the Catalyst optimizer during file listing.

---

### 26. Explain specific concurrency exceptions and row-level concurrency.

* **`ConcurrentAppendException`**: A concurrent write appended files to a partition while your transaction read from that same partition before committing.
* **`ConcurrentDeleteReadException`**: A concurrent transaction deleted a file that your ongoing transaction was reading.
* **`ConcurrentDeleteDeleteException`**: Two concurrent transactions attempted to delete the exact same physical data file.
* **Row-Level Concurrency (Databricks Runtime 14.0+)**: Eliminates file-level conflicts by tracking modifications at the individual **row ID level** via Deletion Vectors. If two transactions update different rows within the same physical Parquet file, both commits succeed concurrently.

---

### 27. How do deletion vectors and Photon improve MERGE performance?

```
TRADITIONAL MERGE (Copy-On-Write)
[ Parquet File A: 100MB ] ===(Update 1 Row)===> [ Rewrite 100MB to New File B ]
(High cloud write I/O, latency, and write amplification)

DELETION VECTORS + PHOTON (Row-Level Soft Mutation)
[ Parquet File A: 100MB ] (Kept Untouched) + [ Deletion Vector: Bitmask 16KB ]
(Instantly masks deleted/updated rows without rewriting physical data files)
```

* **Deletion Vectors**: Avoid costly copy-on-write file operations by generating lightweight binary masks that flag deleted rows. Modified files are fully rewritten and cleaned up asynchronously during subsequent scheduled `OPTIMIZE` runs.
* **Photon Engine**: A vectorized execution engine written from scratch in C++. It uses modern CPU SIMD registers to process data in batches, parallelizing row-level condition evaluations during heavy merges.

---

### 28. How do you use `APPLY CHANGES INTO` / AUTO CDC in Lakeflow Declarative Pipelines for SCD Type 1 and Type 2?

Databricks Lakeflow (formerly Delta Live Tables CDC) simplifies change data handling into a declarative SQL/Python syntax that automates out-of-order event management:

```sql
-- Create streaming target table
CREATE OR REFRESH STREAMING TABLE customer_silver;

-- Declaratively apply CDC mutations with out-of-order handling
APPLY CHANGES INTO live.customer_silver
FROM stream(live.customer_bronze_cdc)
KEYS (customer_id)
APPLY AS DELETE WHEN cdc_operation = 'DELETE'
SEQUENCE BY event_timestamp -- Resolves out-of-order arriving events automatically
COLUMNS * EXCEPT (cdc_operation, event_timestamp)
STORED AS SCD TYPE 2; -- Tracks historical changes automatically
```

---

## SECTION C: Azure Data Factory and Databricks Integration

### 29. How do you orchestrate Databricks notebooks from Azure Data Factory?

```
+-----------------------------------------------------------------------------------+
| AZURE DATA FACTORY PIPELINE                                                       |
|                                                                                   |
|  [ Web Activity ] (Fetch run metadata)                                            |
|        |                                                                          |
|        v (Success)                                                                |
|  [ Databricks Notebook Activity ]                                                 |
|     Linked Service: AzureDatabricks_MSI_LinkedService                             |
|     Compute: New Job Cluster (Standard_D8s_v5, Autoscaling 2-8 nodes)             |
|     Path: /Production/Core_Transformations/process_orders                         |
|     Base Parameters:                                                              |
|       - processing_date : @{pipeline().parameters.TriggerDate}                    |
|       - environment     : "PROD"                                                  |
+-----------------------------------------------------------------------------------+
```

* Authenticate securely using the **Azure Data Factory Managed Identity** assigned the `Contributor` or `Desktop Analytics User` role on the Azure Databricks workspace.
* Configure an **Azure Databricks Linked Service** pointing to the workspace URL, selecting **Job Cluster** compute to automatically provision ephemeral, cost-efficient nodes per run.

---

### 30. Compare Azure Data Factory orchestration with Databricks Workflows. When would you use each?

| Feature | Azure Data Factory (ADF) | Databricks Workflows |
| :--- | :--- | :--- |
| **Ecosystem Focus** | Enterprise-wide, cross-service orchestrator (Mainframes, Azure SQL, Synapse, SFTP, SAP) | Lakehouse-native compute DAG orchestrator (Spark, SQL, ML, Python, dbt) |
| **Compute Spin-Up** | 3–6 minutes when creating job clusters per activity | Near-instant (~10 sec) with Serverless / Warm Pools |
| **Control Flow** | Rich visual GUI control flow (Web, If, Switch, Until, ForEach) | Directed Acyclic Graph (DAG) with conditionals and task dependencies |
| **Cost** | Activity run charges + compute orchestration overhead | Free orchestration layer; you pay only for the underlying DBU compute consumed |
| **Git Integration** | Centralized repository; requires separate ARM deployment | Full native Git integration via Databricks Asset Bundles (DABs) |

**Architectural Recommendation**: Use **ADF** as the top-level orchestrator for enterprise data movement (e.g., pulling data from SAP or on-prem databases into raw ADLS Gen2). Hand off control to **Databricks Workflows** once data lands in the Lakehouse to orchestrate all Bronze $\rightarrow$ Silver $\rightarrow$ Gold processing.

---

### 31. How do you pass parameters between ADF pipelines, notebooks, and downstream jobs?

```
1. ADF Pipeline Parameter:  @{pipeline().parameters.TargetDate}
           |
           v (Passed via Notebook Base Parameters)
2. Databricks Notebook:
   dbutils.widgets.text("processing_date", "default_val")
   date_val = dbutils.widgets.get("processing_date")
           |
           v (Computation finishes, emits JSON exit value)
   dbutils.notebook.exit(json.dumps({"rows_written": 450000, "status": "SUCCESS"}))
           |
           v (Captured by ADF Output Parser)
3. Downstream ADF Activity:
   @{activity('RunNotebook').output.runOutput.rows_written}
```

---

### 32. How do you implement dependencies, retries, timeouts, and failure notifications?

* **Dependencies**: Connect activities in ADF using conditional dependency connectors (`Upon Success`, `Upon Failure`, `Upon Completion`).
* **Retries & Backoff**: Configure activities with retry limits (e.g., `Retry = 3`, `Retry interval = 30 seconds`).
* **Timeouts**: Set hard timeouts on notebook runs (e.g., `Timeout = 0.02:00:00` for 2 hours) to avoid runaways caused by cluster hangs.
* **Alerting**: Connect the `Upon Failure` branch of critical tasks to a **Web Activity** that posts structured JSON error alerts to a Microsoft Teams or Slack webhook.

---

### 33. How do you trigger Databricks processing when files arrive in ADLS Gen2?

* **Storage Event Triggers (ADF)**: Configure an ADF **BlobEventsTrigger** bound to your ADLS Gen2 storage container. The trigger fires an ingestion pipeline whenever an incoming file creates a `Microsoft.Storage.BlobCreated` event in Azure Event Grid.
* **Auto Loader File Arrival (Databricks Native)**: Run a continuous Structured Streaming job using Auto Loader (`cloudFiles`). Auto Loader monitors cloud events (Event Grid + Storage Queue) directly, automatically ingesting files into Bronze tables as they land.

---

### 34. How do you avoid running multiple instances of a pipeline for the same business date?

1. **Concurrency Limits**: Set the pipeline's **Concurrency** setting to `1` in ADF or Databricks Workflows to prevent concurrent runs.
2. **Metadata Control Tables**: Maintain an operational control record in Azure SQL:
   ```sql
   UPDATE PipelineControlTable
   SET ExecutionStatus = 'RUNNING'
   WHERE PipelineName = 'Orders_Ingest' 
     AND BusinessDate = '2026-03-30'
     AND ExecutionStatus != 'RUNNING';
   -- Check @@ROWCOUNT: If 0, an instance is already running; abort the job.
   ```
3. **Delta Dynamic Overwrites**: Use atomic partition overwrites (`replaceWhere`) based on the business date parameter, ensuring that duplicate runs safely overwrite the target partition rather than duplicating records.

---

### 35. How would you design a metadata-driven framework using ADF and Databricks?

```
+-----------------------------------------------------------------------------------+
| CONTROL DATABASE (Azure SQL)                                                      |
| Metadata tables define: Source System, Source Query, Target Path, Load Type, Watermark |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| ADF ORCHESTRATOR PIPELINE                                                         |
|  1. Lookup Activity: Read active configurations (IsActive = 1)                    |
|  2. ForEach Activity (BatchCount = 10): Call generic Databricks ingestion notebook|
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| GENERIC DATABRICKS WORKER NOTEBOOK (Reusable Engine)                              |
|  - Reads parameters dynamically (Source, Destination, Watermark, PrimaryKeys)      |
|  - Executes Spark read and merges data into target Delta Lake table                |
|  - Returns execution metrics (row counts, duration) and updates control database  |
+-----------------------------------------------------------------------------------+
```

---

### 36. How do you manage incremental ingestion across hundreds of source tables?

1. **Single Parameterized Framework Pipeline**: Avoid building individual pipelines per table. Use a single metadata-driven pipeline driven by an ingestion catalog.
2. **High Watermark Tracking**: Track high watermarks per table in an ingestion metadata store. Compute runs increment watermarks dynamically on completion:
   $$\text{Filter}: \text{source\_modified\_date} > \text{watermark}_{\text{previous}} \text{ AND } \text{source\_modified\_date} \le \text{watermark}_{\text{current}}$$
3. **Change Tracking & CDC**: For transactional source systems, query system change tracking tables (e.g., SQL Server `CHANGETABLE`) instead of running full table scans.

---

### 37. How do you recover from a failed downstream task without reprocessing every upstream dataset?

* **Databricks Workflows Task Repair**: Use the **Repair and Rerun** API to re-execute **only the failed task and its downstream dependencies**, preserving the state and outputs of completed upstream tasks.
* **Staged Table Persistence**: Ensure every pipeline stage writes its output to a permanent Delta table (Bronze, Silver). If the Gold transformation task fails, you can rerun it directly from the validated Silver table without having to re-ingest raw files into Bronze.

---

### 38. How would you implement a historical backfill alongside normal daily processing?

```
REGULAR PIPELINE: Runs on standard schedule, uses current-date parameters, outputs to production.
BACKFILL PIPELINE: Runs on dedicated compute pool, uses backfill date parameters, throttled to prevent resource contention.
```

1. **Decouple Daily Compute from Backfill Compute**: Run backfill jobs on isolated Job Clusters to prevent them from consuming the daily pipeline's resources.
2. **Dynamic Time-Window Chunking**: Use a tumbling window schedule or an ADF ForEach loop to split the backfill into smaller, manageable batches (e.g., monthly chunks) rather than attempting a multi-year query in a single run.
3. **Targeted Partition Overwrites**: Use `replaceWhere` to update specific historical partitions without modifying current operational partitions:
   ```python
   df.write.format("delta") \
     .mode("overwrite") \
     .option("replaceWhere", "order_date >= '2023-01-01' AND order_date <= '2023-01-31'") \
     .saveAsTable("silver.orders")
   ```

---

### 39. How does ADF authenticate to Databricks, and how do you return values with `dbutils.notebook.exit`?

* **Authentication**: Use the **Azure Data Factory Managed Identity (MSI)**. In Databricks, grant the ADF Managed Identity's application ID the `Contributor` role or add it as an authorized Service Principal via the SCIM API, eliminating the need for personal access tokens (PATs).
* **Return Values**: Pass structured JSON payloads back to ADF using `dbutils.notebook.exit()`:
  ```python
  import json
  output_metrics = {
      "records_read": 1250000,
      "records_written": 1248900,
      "status": "COMPLETED_WITH_WARNINGS"
  }
  dbutils.notebook.exit(json.dumps(output_metrics))
  ```

---

### 40. Compare the ADF Notebook activity with the ADF "Databricks Job" activity and calling the Jobs API.

* **ADF Notebook Activity**: Inlined execution. ADF manages the job lifecycle, spinning up a cluster, tracking run states, and capturing standard output. Best suited for simple, linear orchestration flows.
* **ADF Databricks Job Activity**: Triggers an existing Databricks Workflow job definition, offloading orchestration to the Databricks engine.
* **Databricks Jobs API (via ADF Web Activity)**: Offers full programmatic control, allowing you to dynamically generate complex DAG specifications, configure advanced override parameters, and customize notifications at runtime.

---

## SECTION D: Structured Streaming and CDC

### 41. Design a streaming architecture using Azure Event Hubs, Azure Databricks, and Delta Lake.

```
+-----------------------------------------------------------------------------------+
| PRODUCERS (IoT Edge, Microservices, App Logs)                                     |
+-----------------------------------------------------------------------------------+
                                  | (AMQP / Kafka Protocol)
                                  v
+-----------------------------------------------------------------------------------+
| AZURE EVENT HUBS (Namespace: eh-prod-eastus, 32 Partitions)                       |
+-----------------------------------------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------------------+
| AZURE DATABRICKS STREAMING ENGINE                                                 |
|                                                                                   |
|  [ Bronze Streaming Pipeline ]                                                    |
|  - spark.readStream via Kafka connector                                           |
|  - Append raw binary payloads to Bronze Delta Table (Raw Audit Ingestion)         |
|  - Checkpoint: abfss://checkpoints@adls/bronze_telemetry/                         |
|                                                                                   |
|  [ Silver Streaming Pipeline ]                                                    |
|  - Unpacks JSON, enforces StructType, evaluates watermarks                        |
|  - Stateful deduplication on (device_id, event_timestamp)                         |
|  - Checkpoint: abfss://checkpoints@adls/silver_telemetry/                         |
|                                                                                   |
|  [ Gold Aggregations ]                                                            |
|  - 10-minute tumbling window aggregations with a 1-hour watermark                  |
|  - Output mode: "append" or "update" directly to Gold reporting table             |
+-----------------------------------------------------------------------------------+
```

---

### 42. How do you handle late-arriving events, event-time windows, and watermarks?

```python
from pyspark.sql import functions as F

# Stream processing with watermarking and event-time windows
streaming_df = (
    spark.readStream.table("bronze.telemetry_raw")
    # Parse event payload and extract the true business event timestamp
    .withColumn("payload", F.from_json("raw_json", schema))
    .select("payload.*")
    # Define a 2-hour watermark threshold based on event_time
    .withWatermark("event_time", "2 hours")
    # Aggregate over a 15-minute tumbling event-time window
    .groupBy(
        F.window("event_time", "15 minutes"),
        F.col("device_type")
    )
    .agg(
        F.count("event_id").alias("total_events"),
        F.avg("temperature").alias("avg_temp")
    )
)
```
* **Event-Time Processing**: Windows are grouped by the data's internal `event_time`, ensuring accurate aggregations regardless of pipeline ingestion lag.
* **Watermarks**: A watermark sets a threshold ($\text{Watermark} = \max(\text{event\_time}) - \text{allowed\_delay}$) defining when to drop late-arriving records, allowing the engine to safely evict historical window states from memory.

---

### 43. Explain checkpoints and recovery after a job restart.

```
ADLS Gen2 Checkpoint Path: abfss://checkpoints@adls/stream_app_01/
  |-- offsets/    ===> Atomically records current source partition read offsets
  |-- commits/    ===> Records micro-batch IDs that successfully completed write
  |-- state/      ===> Serialized state store for stateful aggregations
  |-- metadata/   ===> Unique streaming query run ID validation
```

* **Recovery Flow**: On restart, the engine reads the latest micro-batch recorded in the `commits/` directory. If an offset was logged in `offsets/` but lacked a matching record in `commits/`, the engine re-processes that exact micro-batch, guaranteeing **end-to-end exactly-once delivery** when paired with an idempotent sink like Delta Lake.

---

### 44. How would you implement deduplication when source events have no guaranteed ordering?

```python
# Streaming Deduplication over Watermarked State
deduplicated_stream = (
    incoming_stream
    .withWatermark("event_timestamp", "24 hours")
    # dropDuplicates requires the watermark column when run inside structured streaming
    .dropDuplicates(["event_id", "event_timestamp"])
)
```
* **State Management**: The engine tracks unique `event_id` keys within the state store for the duration of the watermark window.
* **Watermark Boundary**: Once an event's timestamp falls behind the 24-hour watermark, its ID is automatically purged from the state store to prevent memory leaks.

---

### 45. How do you implement CDC from Azure SQL Database or another relational source into Delta tables?

```
Azure SQL Database  ===>  Azure Event Hubs / Kafka  ===>  Structured Streaming  ===>  Silver Delta Table
(CDC Enabled)             (Debezium JSON Payload)        (Micro-batch foreachBatch)   (ACID MERGE INTO)
```

```python
def merge_cdc_microbatch(microbatch_df, batch_id):
    # Window to find the most recent event for each key in this micro-batch
    window_spec = Window.partitionBy("customer_id").orderBy(F.col("cdc_lsn").desc())
    deduped_batch = microbatch_df.withColumn("rn", F.row_number().over(window_spec)).filter("rn = 1")
    
    target_table = DeltaTable.forName(spark, "silver.customers")
    
    target_table.alias("t").merge(
        deduped_batch.alias("s"),
        "t.customer_id = s.customer_id"
    ).whenMatchedDelete(
        condition="s.cdc_operation = 'D'"
    ).whenMatchedUpdateAll(
        condition="s.cdc_operation IN ('U', 'I') AND s.cdc_lsn > t.last_lsn"
    ).whenNotMatchedInsertAll(
        condition="s.cdc_operation != 'D'"
    ).execute()

# Run streaming pipeline using foreachBatch
(
    spark.readStream.table("bronze.cdc_raw")
    .writeStream
    .foreachBatch(merge_cdc_microbatch)
    .option("checkpointLocation", "abfss://checkpoints@adls/cdc_customers/")
    .start()
)
```

---

### 46. What are the limitations of claiming exactly-once processing across multiple independent systems?

* **End-to-End Fallacy**: "Exactly-once" processing is only guaranteed when the entire pipeline—from source to compute engine to sink—operates as a single transactional system.
* **Dual-Write Vulnerabilities**: Writing to two downstream systems within the same streaming micro-batch (e.g., writing to Delta Lake and sending an alert via a REST API) cannot guarantee exactly-once delivery across both systems without a two-phase commit protocol.
* **Idempotency Requirements**: Downstream sinks must be natively idempotent (like Delta Lake ACID transactions) to safely handle and deduplicate retried micro-batches.

---

### 47. How would you handle schema changes in a streaming source?

1. **Auto Loader Schema Evolution**:
   ```python
   spark.readStream.format("cloudFiles") \
     .option("cloudFiles.format", "json") \
     .option("cloudFiles.schemaLocation", "abfss://checkpoints@adls/schema_evolution/") \
     .option("cloudFiles.schemaEvolutionMode", "addNewColumns") \
     .load("abfss://landing@adls/source/")
   ```
2. **Schema Freezing with Rescued Data**: Use `_rescued_data` to capture schema-mismatched or unexpected payload columns into a dedicated JSON column, keeping the stream running without pipeline failures.
3. **Managed Stream Restarts**: When new columns are detected, configure pipelines to fail gracefully, update downstream table schemas using `mergeSchema`, and resume streaming from existing checkpoints.

---

### 48. How do you monitor streaming lag, throughput, state growth, and processing latency?

```python
class ProductionStreamingListener(StreamingQueryListener):
    def onQueryProgress(self, event):
        progress = event.progress
        batch_id = progress.batchId
        input_rate = progress.inputRowsPerSecond
        process_rate = progress.processedRowsPerSecond
        latency = progress.durationMs.get("triggerExecution", 0)
        state_rows = progress.stateOperators[0].numRowsTotal if progress.stateOperators else 0
        
        # Emit metrics to Azure Log Analytics
        send_to_log_analytics({
            "query_name": progress.name,
            "input_rate": input_rate,
            "process_rate": process_rate,
            "latency_ms": latency,
            "state_memory_rows": state_rows
        })

spark.streams.addListener(ProductionStreamingListener())
```

---

### 49. Compare the Event Hubs Kafka endpoint with the native Event Hubs connector.

* **Kafka Endpoint**: Connects using standard Apache Kafka client drivers directly to the Event Hubs broker on port 9093. Highly portable, actively maintained, and native to Spark Structured Streaming.
* **Native Event Hubs Connector**: Legacy Java library connecting over AMQP.
* **Parallelism**: Kafka topic partition counts directly govern Spark input parallelism; a topic with 32 partitions maps to 32 parallel Spark streaming tasks.

---

### 50. Compare Debezium, SQL Server CDC, and Lakeflow Connect for relational CDC ingestion.

| Dimension | SQL Server Native CDC | Debezium (Kafka Connect) | Lakeflow Connect (Databricks) |
| :--- | :--- | :--- | :--- |
| **Architecture** | Database-level change tables | Agent/Connector reading database WAL/binlog into Kafka topics | Managed, direct Databricks lakehouse-to-database gateway |
| **Infrastructure Overhead**| High database transaction log growth; requires custom export jobs | Requires deploying and maintaining a Kafka Connect cluster | **Zero infrastructure**: Fully managed serverless connector |
| **Latency** | Polled intervals (Batch/Micro-batch) | Real-time streaming (< 1 second) | Low-latency near-real-time streaming |
| **Integration** | Requires custom ADF pipelines and Delta merge routines | Requires custom Kafka consumers and JSON schema parsing | Direct point-and-click ingestion to Unity Catalog tables |

---

## SECTION E: Unity Catalog, Security, and Governance

### 51. Explain Unity Catalog and how it differs from legacy workspace-level access controls.

```
+-----------------------------------------------------------------------------------+
| UNITY CATALOG (Account Level Metastore: Cross-Workspace Governance)               |
|                                                                                   |
|  Identity: Microsoft Entra ID (Users, Groups, Service Principals synced once)      |
|  Hierarchy: Catalog  ===>  Schema  ===>  Table / View / Volume / Model / Function |
|  Access Control: ANSI SQL Standard (GRANT SELECT ON TABLE catalog.schema.table...) |
|  Lineage: Automatic, runtime column-level lineage tracked across queries and jobs |
+-----------------------------------------------------------------------------------+
                                         |
     +-----------------------------------+-----------------------------------+
     | Bound to Workspace 1              | Bound to Workspace 2              | Bound to Workspace 3
     v                                   v                                   v
+-----------------------+   +-----------------------+   +-----------------------+
| ws-dev-eastus         |   | ws-stage-eastus       |   | ws-prod-eastus        |
+-----------------------+   +-----------------------+   +-----------------------+
```

* **Legacy Workspace Access**: Managed isolated Hive metastores within individual workspaces. Permissions were non-portable and required maintaining separate access control lists per workspace.
* **Unity Catalog**: Manages access controls globally at the **Databricks Account Level**. Metastore registrations, access controls, audit logs, and data lineage are shared across workspaces.

---

### 52. How do you design catalogs and schemas across business domains and environments?

```
ENTERPRISE CATALOG TAXONOMY:  <environment>_<domain>.<data_tier>.<entity>

Examples:
- prod_finance.silver.gl_transactions
- prod_finance.gold.monthly_balance_sheet
- prod_supplychain.bronze.shipment_telemetry
- dev_finance.silver.gl_transactions  (Bound only to dev workspace)
```

1. **Environment Separation**: Maintain distinct catalogs per environment (`dev_`, `stage_`, `prod_`) to enforce physical data segregation.
2. **Domain Grouping**: Dedicate catalogs to business domains (`finance`, `marketing`, `supply_chain`), with ownership delegated to designated domain data stewards.
3. **Schema Medallion Tiers**: Organize schemas within catalogs into medallion layers: `bronze` (raw), `silver` (curated/cleansed), and `gold` (marts/serving).

---

### 53. Explain managed versus external tables and their storage implications.

* **Managed Tables**: Unity Catalog manages both the table metadata and the underlying cloud Parquet storage files.
  * Files are stored within the catalog or schema's designated storage root.
  * Running `DROP TABLE` **permanently deletes both the metadata and the underlying cloud storage files**.
* **External Tables**: Unity Catalog manages only the table metadata; the underlying data files reside at an explicit cloud storage path defined by an **External Location**.
  * Running `DROP TABLE` **drops only the metadata**; the physical data files remain untouched in cloud storage.

---

### 54. How do you implement row filters, column masks, and least-privilege access?

```sql
-- 1. Create a Column Mask Function (masks customer emails for unauthorized users)
CREATE OR REPLACE FUNCTION mask_email(email STRING)
RETURN IF(IS_ACCOUNT_GROUP_MEMBER('compliance_officers'), email, 'REDACTED@DOMAIN.COM');

-- Apply the Column Mask
ALTER TABLE prod_finance.silver.customers 
ALTER COLUMN email_address SET MASK mask_email;

-- 2. Create a Row Filter Function (restricts users to their assigned country)
CREATE OR REPLACE FUNCTION filter_country(country_code STRING)
RETURN IS_ACCOUNT_GROUP_MEMBER('global_executives') OR 
       (IS_ACCOUNT_GROUP_MEMBER('us_analysts') AND country_code = 'US');

-- Apply the Row Filter
ALTER TABLE prod_finance.silver.customers 
SET ROW FILTER filter_country ON (country_code);
```

---

### 55. How do you manage secrets, service principals, and managed identities securely?

* **Azure Key Vault Backed Secret Scopes**: Map Databricks secret scopes directly to Azure Key Vault, eliminating the need to store credentials directly in Databricks:
  ```bash
  databricks secrets create-scope my-akv-scope \
    --scope-backend-type AZURE_KEYVAULT \
    --resource-id "/subscriptions/.../vaults/my-prod-kv" \
    --dns-name "https://my-prod-kv.vault.azure.net/"
  ```
* **Production Service Principals**: Run production jobs under the identity of a **Microsoft Entra ID Service Principal**, never under personal developer user accounts.
* **Secrets Redaction**: The Databricks runtime automatically redacts secrets retrieved with `dbutils.secrets.get()` from standard output and notebook cell outputs.

---

### 56. How do you implement lineage, audit logs, and data discovery?

* **Automated Lineage**: Unity Catalog captures column-level and table-level lineage at runtime across all queries, notebooks, workflows, and dashboards without requiring manual instrumentation.
* **Audit Logs**: Route Databricks account audit logs to an Azure Log Analytics Workspace or storage account using Azure Diagnostic Settings.
* **Audit System Tables**: Query operational history directly using Databricks System Tables:
  ```sql
  SELECT event_time, user_identity.email, action_name, request_params.table_full_name
  FROM system.access.audit
  WHERE service_name = 'unityCatalog' AND action_name = 'getTable'
  ORDER BY event_time DESC;
  ```

---

### 57. How do you prevent unauthorized access to storage paths outside approved data assets?

1. **Disable Public Storage Access**: Block all public network access to storage accounts; enforce access exclusively through Private Endpoints.
2. **Deny Direct Storage Access Keys**: Prohibit shared access signature (SAS) tokens and storage account access keys.
3. **Enforce Compute Isolation**: Require clusters to use **Shared** or **Single User** compute access modes. These modes block access to local file systems, DBFS mounts, and raw cloud storage paths.
4. **Enforce Storage Governance in Unity Catalog**: Grant access to data exclusively via Unity Catalog tables and volumes:
   ```sql
   -- Users query through Unity Catalog rather than raw paths
   GRANT SELECT ON TABLE prod_catalog.silver.orders TO `data-analysts`;
   ```

---

### 58. How would you implement secure data sharing between business units?

* **Delta Sharing (Unity Catalog Native)**: Securely share data products across business units, external workspaces, or external clouds without copying data:
  ```sql
  -- Share a table securely with external consumers
  CREATE SHARE marketing_analytics_share;
  ALTER SHARE marketing_analytics_share ADD TABLE prod_catalog.gold.attribution_metrics;
  GRANT USAGE ON SHARE marketing_analytics_share TO RECIPIENT regional_business_unit;
  ```
* **Direct SQL Grants**: For teams sharing the same Unity Catalog metastore, grant access directly at the catalog or schema level:
  ```sql
  GRANT USAGE ON CATALOG prod_finance TO `marketing_analytics_team`;
  GRANT SELECT ON SCHEMA prod_finance.shared_marts TO `marketing_analytics_team`;
  ```

---

### 59. What are workspace-catalog bindings, and how do they enforce environment isolation?

Workspace-Catalog Bindings isolate catalogs to specific workspaces within a multi-workspace organization:

```sql
-- Bind production catalog exclusively to production workspaces
ALTER CATALOG prod_finance ENABLE BINDING;
ALTER CATALOG prod_finance ADD WORKSPACE (11223344556677); -- Production Workspace ID
```
* **Environment Isolation**: Even if a user has broad permissions, they cannot access `prod_finance` from a Development workspace if that workspace lacks an explicit catalog binding.

---

### 60. How do Unity Catalog volumes work for non-tabular files?

Unity Catalog **Volumes** provide governed endpoints for non-tabular unstructured or semi-structured data (e.g., CSVs, images, audio files, machine learning models, PDF documents):
```sql
-- Create an external volume backed by cloud storage
CREATE EXTERNAL VOLUME prod_catalog.raw_schema.raw_unstructured_volume
LOCATION 'abfss://unstructured@adlsprod.dfs.core.windows.net/'
COMMENT 'Volume for non-tabular ingestion';

-- Grant access using standard SQL syntax
GRANT READ VOLUME ON VOLUME prod_catalog.raw_schema.raw_unstructured_volume TO `data-engineers`;
```
* Access volumes using standard POSIX paths or cloud URIs:
  ```python
  with open("/Volumes/prod_catalog/raw_schema/raw_unstructured_volume/model_weights.bin", "rb") as f:
      weights = f.read()
  ```

---

## SECTION F: CI/CD, Monitoring, and Cost Optimization

### 61. How do you deploy notebooks, jobs, and pipelines using Databricks Asset Bundles?

Databricks Asset Bundles (DABs) provide an Infrastructure-as-Code (IaC) framework to define, test, and deploy Databricks assets:

```yaml
# databricks.yml
bundle:
  name: core-etl-pipelines

include:
  - resources/*.yml

targets:
  dev:
    mode: development
    default: true
    workspace:
      host: https://adb-dev.azuredatabricks.net

  prod:
    mode: production
    workspace:
      host: https://adb-prod.azuredatabricks.net
      root_path: /Shared/.bundles/${bundle.name}
    run_as:
      service_principal_name: 00000000-0000-0000-0000-000000000000
```

```yaml
# resources/jobs.yml
resources:
  jobs:
    orders_pipeline_job:
      name: orders_pipeline_job
      tasks:
        - task_key: run_transform
          job_cluster_key: etl_cluster
          python_wheel_task:
            package_name: etl_engine
            entry_point: run_orders
      job_clusters:
        - job_cluster_key: etl_cluster
          new_cluster:
            spark_version: 15.4.x-scala2.12
            node_type_id: Standard_E8ds_v5
            num_workers: 4
```

```bash
# Validate, build, and deploy the bundle via CLI
databricks bundle validate -t prod
databricks bundle deploy -t prod
```

---

### 62. How do you use Git integration and automated testing to promote code across environments?

```
Feature Branch (Local/Dev)
       | (Pull Request)
       v
Azure DevOps / GitHub Actions CI Pipeline
       |-- 1. Black/Flake8 (Code Linting)
       |-- 2. pytest (Local Unit Tests via Mock / Databricks Connect)
       |-- 3. databricks bundle validate
       v (Merge to Main)
Staging Deployment CD Pipeline
       |-- Deploy to Staging Workspace
       |-- Run Integration Tests against Staging Data
       v (Manual Release Gate / Approval)
Production Deployment CD Pipeline
       |-- databricks bundle deploy -t prod (Deploys as Production Service Principal)
```

---

### 63. How do you handle environment-specific configuration and secrets?

1. **Parameter Substitution in Bundles**: Use DABs configuration targets (`dev`, `stage`, `prod`) to set environment-specific variables:
   ```yaml
   targets:
     dev:
       variables:
         catalog: dev_catalog
     prod:
       variables:
         catalog: prod_catalog
   ```
2. **Key Vault Scopes per Environment**: Map identical secret scope names (`app-secrets`) across workspaces to different, environment-isolated Azure Key Vaults.
3. **Avoid Hardcoded Paths**: Reference tables and paths dynamically using environment parameters:
   ```python
   target_catalog = dbutils.widgets.get("catalog_name")
   spark.table(f"{target_catalog}.silver.transactions")
   ```

---

### 64. How do you monitor jobs using Azure Monitor, Log Analytics, and Databricks system tables?

* **Diagnostic Logs**: Stream cluster events, notebook outputs, and workflow statuses to an Azure Log Analytics Workspace.
* **Databricks System Tables**: Query the system catalog for centralized monitoring across jobs and billing:
  ```sql
  -- Identify failing production jobs in the past 24 hours
  SELECT 
    job_id,
    run_id,
    period_start_time,
    execution_duration,
    termination_details.type,
    termination_details.message
  FROM system.lakeflow.job_runs
  WHERE result_state = 'FAILED' 
    AND period_start_time >= current_timestamp() - INTERVAL 24 HOURS;
  ```

---

### 65. How do you optimize cluster sizing, autoscaling, job concurrency, and compute costs?

* **Use Job Clusters**: Run production workloads on ephemeral Job Clusters instead of All-Purpose clusters to cut compute costs by ~50%.
* **Optimize Sizing**: Avoid oversized clusters. Standardize on memory-optimized, storage-accelerated instances (e.g., `Standard_E8ds_v5`) with 4–8 cores per executor.
* **Autoscaling Configuration**: Set conservative autoscaling ranges (`min_workers = 2`, `max_workers = 8`) to avoid over-allocating nodes for small loads.
* **Auto-Termination for Dev**: Enforce a strict 15–20 minute auto-termination policy on all development clusters.

---

### 66. How do you manage library dependencies and prevent runtime incompatibilities?

* **Package as Python Wheels**: Avoid running dynamic `pip install` commands inside notebooks. Package business logic as versioned Python wheels (`.whl`) and deploy them as task-level dependencies.
* **Standardize Runtimes**: Standardize across all environments on Databricks LTS runtimes to ensure predictable library dependencies.
* **Container Services**: For complex workloads requiring custom system packages (e.g., custom CUDA or native C++ libraries), build and deploy custom Docker images through Azure Container Registry (ACR).

---

### 67. How do you design an alerting and incident-management framework for production pipelines?

```
+-----------------------------------------------------------------------------------+
| PIPELINE EXECUTION FAILURE                                                        |
+-----------------------------------------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------------------+
| EVENT DISPATCH (Databricks System Event / Webhook / Azure Monitor Alert)          |
+-----------------------------------------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------------------+
| AZURE LOGIC APP / AUTOMATION                                                      |
|  - Parse error payload: Job ID, Task Name, Error Stack Trace, Workspace Link      |
|  - Look up Runbook from metadata catalog                                          |
+-----------------------------------------------------------------------------------+
             |                                                   |
             v                                                   v
+-----------------------------+               +-----------------------------+
| PAGERDUTY / OPSGENIE        |               | MICROSOFT TEAMS / SLACK     |
| Triggers high-priority on-   |               | Posts incident report with  |
| call incident for Sev-1 SLAs|               | direct links to run logs    |
+-----------------------------+               +-----------------------------+
```

---

### 68. How do you write local unit tests with pytest and Databricks Connect, and run them in Azure DevOps / GitHub Actions?

```python
# test_transformations.py
import pytest
from databricks.connect import DatabricksSession
from pyspark.sql import functions as F

@pytest.fixture(scope="session")
def spark():
    # Connects to remote compute using Databricks Connect
    return DatabricksSession.builder.getOrCreate()

def test_calculate_sales_tax(spark):
    sample_data = [(100.0, "CA"), (200.0, "NY")]
    df = spark.createDataFrame(sample_data, ["amount", "state"])
    
    # Transformation logic under test
    transformed_df = df.withColumn("tax", F.col("amount") * 0.1)
    results = transformed_df.collect()
    
    assert results[0]["tax"] == 10.0
    assert results[1]["tax"] == 20.0
```

```yaml
# CI Pipeline Task: Run PyTest
- script: |
    pip install pytest databricks-connect
    pytest tests/unit/
  env:
    DATABRICKS_HOST: $(DATABRICKS_HOST)
    DATABRICKS_TOKEN: $(DATABRICKS_TOKEN)
    DATABRICKS_CLUSTER_ID: $(DATABRICKS_CLUSTER_ID)
  displayName: 'Run PyTest with Databricks Connect'
```

---

### 69. How do you attribute DBU cost to teams using tags and `system.billing.usage`?

1. **Enforce Cluster Tags**: Use Cluster Policies to require a `CostCenter` tag on all compute resources:
   ```json
   "custom_tags.CostCenter": {
     "type": "fixed",
     "value": "CC-Analytics-102"
   }
   ```
2. **Query Usage System Tables**:
   ```sql
   SELECT 
     usage_date,
     custom_tags['CostCenter'] AS cost_center,
     sku_name,
     SUM(usage_quantity) AS total_dbus,
     SUM(usage_quantity * 0.15) AS estimated_cost_usd
   FROM system.billing.usage
   WHERE usage_date >= current_date() - INTERVAL 30 DAYS
   GROUP BY 1, 2, 3
   ORDER BY 1 DESC, total_dbus DESC;
   ```

---

## SECTION G: Senior-Level Real-World Scenarios

### 70. Design an end-to-end architecture ingesting 3 TB of daily data from 50 source systems into a governed lakehouse.

```
+---------------------------------------------------------------------------------------------------+
| 50 SOURCE SYSTEMS: On-Premises Oracle/SAP, Cloud SaaS APIs, Streaming Kafka/Event Hubs             |
+---------------------------------------------------------------------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------------------------+
| INGESTION TIER (Azure Data Factory + Auto Loader)                                                 |
|  - ADF: Orchestrates bulk pulls from on-prem sources via Self-Hosted IR to ADLS Gen2 Landing       |
|  - Databricks Auto Loader: Ingests streaming files incrementally using cloud file notifications   |
+---------------------------------------------------------------------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------------------------+
| BRONZE LAYER (ADLS Gen2: abfss://bronze@lakehouse/)                                               |
|  - Table format: Delta Lake                                                                       |
|  - Mode: Append-only with schema evolution enabled; stores raw JSON/Parquet with metadata headers |
+---------------------------------------------------------------------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------------------------+
| SILVER LAYER (Lakeflow Declarative Pipelines / DLT)                                               |
|  - Enforces data quality rules via Expectations (e.g., `expect_or_drop("valid_id", "id IS NOT NULL")`)|
|  - Cleanses, deduplicates, and applies CDC mutations via MERGE INTO with Deletion Vectors         |
|  - Physical layout: Liquid Clustering (`CLUSTER BY (entity_id, event_date)`)                      |
+---------------------------------------------------------------------------------------------------+
                                         |
                                         v
+---------------------------------------------------------------------------------------------------+
| GOLD LAYER & ENTERPRISE SERVING                                                                   |
|  - Modeled as dimensional Star Schemas and domain-specific Data Marts                             |
|  - Serving: Serverless SQL Warehouses (Photon Engine) serving Power BI Direct Lake queries        |
|  - Governance: Unity Catalog enforces row filters, column masks, and access permissions           |
+---------------------------------------------------------------------------------------------------+
```

---

### 71. A daily MERGE job has increased from 30 minutes to three hours. Describe your diagnostic and optimization process.

```
                      DIAGNOSTIC WORKFLOW FOR SLOW MERGES
                                       |
    +----------------------------------+----------------------------------+
    |                                  |                                  |
[ Check Execution Plan ]       [ Check Target File Layout ]      [ Check Join & Shuffle ]
Look at Spark UI SQL tab:       Query table details:              Review Stage Metrics:
- Is it scanning the entire     - Are there thousands of small    - Check for data skew on
  target table?                   files?                            the MERGE key.
- Are partition filters         - Has the table grown without     - Check for disk/memory
  being pushed down?              compaction?                       spill during shuffles.
```

1. **Verify Partition Pruning**: Ensure the `ON` condition includes partition or clustering columns, preventing full table scans:
   ```sql
   -- Before: Full table scan
   ON target.id = source.id
   -- After: Prunes scans to relevant partitions
   ON target.id = source.id AND target.region = source.region AND target.event_date >= '2026-01-01'
   ```
2. **Enable Deletion Vectors**: Reduces write amplification by writing lightweight row deletion masks instead of rewriting entire 100MB+ Parquet files.
3. **Compact Small Files**: Run an explicit `OPTIMIZE` prior to the merge to consolidate small target files.
4. **Pre-Deduplicate Source Data**: Window and deduplicate source keys before merging to avoid triggering costly non-deterministic fallback checks during execution.

---

### 72. A pipeline was rerun after failure and produced duplicate business records. How would you fix the design?

#### Root Cause
The pipeline used non-idempotent appends (`df.write.mode("append")`), causing retried batches to duplicate records already written before the original run failed.

#### Remediation: Enforce Idempotent Pipeline Design
1. **Dynamic Partition Overwrites**:
   ```python
   (
       df.write.format("delta")
       .mode("overwrite")
       .option("replaceWhere", f"business_date = '{target_date}'")
       .saveAsTable("silver.financial_postings")
   )
   ```
2. **Switch to Upserts via `MERGE INTO`**:
   Use unique business transaction IDs within an atomic `MERGE INTO` query. Retries will update existing records in place rather than inserting duplicates.
3. **Transactional Streaming Writes**: In streaming pipelines, use Delta Lake's native checkpointing mechanism or `txnAppId`/`txnVersion` options to ensure idempotent commits across pipeline retries.

---

### 73. A new Unity Catalog migration breaks existing jobs. How would you plan and execute the transition?

```
                     UNITY CATALOG MIGRATION BLUEPRINT
                                     |
  [ Step 1: Deploy Dual-Catalog Compatibility Layer ]
  Create Unity Catalog objects pointing to existing legacy storage paths as External Tables.
                                     |
  [ Step 2: Establish Compatibility Views ]
  Map legacy 2-level names (default.table) to 3-level names (main.default.table) using views.
                                     |
  [ Step 3: Upgrade Compute Access Modes ]
  Transition clusters from No-Isolation to Single-User or Shared access modes.
                                     |
  [ Step 4: Phased Workload Cutover ]
  Update pipeline table paths to 3-level naming (catalog.schema.table), test, and deploy.
```

1. **Run the Unity Catalog Upgrade Tool**: Generate SYNC commands (`SYNC SCHEMA hive_metastore.my_schema TO my_catalog.my_schema`) to automatically mirror metadata without moving physical data files.
2. **Maintain Compatibility Views**: Provide views that map old two-part namespace queries (`sales_schema.orders`) to new three-part namespaces (`prod_catalog.sales_schema.orders`).
3. **Audit Workflows for Deprecated Commands**: Remove legacy workspace calls (`dbfs:/mnt/`, credentials passthrough) and replace them with Unity Catalog Volumes and Storage Credentials.

---

### 74. Design a reusable ingestion framework supporting full loads, incremental loads, CDC, schema drift, and automated reconciliation.

```python
class UniversalLakehouseIngestor:
    def __init__(self, spark: SparkSession, config: dict):
        self.spark = spark
        self.config = config

    def ingest(self):
        load_type = self.config["load_type"]
        
        # 1. Ingestion Phase with Schema Evolution
        raw_df = (
            self.spark.readStream.format("cloudFiles")
            .option("cloudFiles.format", self.config["format"])
            .option("cloudFiles.schemaLocation", self.config["schema_checkpoint"])
            .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
            .load(self.config["source_path"])
        )
        
        # 2. Routing Logic
        if load_type == "APPEND":
            query = raw_df.writeStream.toTable(self.config["target_table"])
        elif load_type == "CDC":
            query = raw_df.writeStream.foreachBatch(self._merge_cdc).start()
            
        return query

    def _merge_cdc(self, microbatch_df, batch_id):
        # 3. Automated Reconciliation Check inside Micro-batch
        input_count = microbatch_df.count()
        target = DeltaTable.forName(self.spark, self.config["target_table"])
        
        target.alias("t").merge(
            microbatch_df.alias("s"),
            f"t.{self.config['primary_key']} = s.{self.config['primary_key']}"
        ).whenMatchedUpdateAll().whenNotMatchedInsertAll().execute()
        
        # 4. Log Audit Telemetry
        self.log_audit(batch_id, input_count)
```

---

### 75. How would you implement disaster recovery and recovery testing for critical Databricks workloads?

```
PRIMARY AZURE REGION (East US)               SECONDARY DISASTER RECOVERY REGION (West US)
+------------------------------------+       +------------------------------------+
| Primary Workspace: ws-prod-east    |       | Standby Workspace: ws-prod-west    |
| Primary Storage:   adls-prod-east  |       | Standby Storage:   adls-prod-west  |
+------------------------------------+       +------------------------------------+
                  |                                             ^
                  |== Active Delta Deep Clone Replication =====|
                  |                                             |
                  +== GitHub Actions CI/CD Deploys Bundles =====+
```

1. **Data Plane Replication**: Use **Delta Deep Clone** on critical Gold tables to copy data asynchronously to a secondary storage account in the paired cloud region.
2. **Infrastructure as Code**: Manage all workspace configurations, cluster policies, and workflows as code using Terraform and Databricks Asset Bundles (DABs).
3. **Automated DR Failover Drills**:
   * Deploy identical workflows to the standby workspace via automated CI/CD pipelines.
   * Point the standby workspace to the cloned storage containers.
   * Run validation queries to ensure reporting outputs match before cutting over DNS endpoints.

---

### 76. Describe a major production performance issue you resolved and quantify the improvement.

* **Incident Context**: A critical month-end financial reconciliation pipeline processing 12 TB of transaction data experienced severe degradation, with runtimes increasing from **45 minutes to 7.5 hours** and repeatedly failing with executor OOM errors (`Exit Code 137`).
* **Root Cause Analysis**: Inspecting the Spark UI revealed severe data skew. The join key contained millions of unassigned records defaulted to `ID = -1`, funneling over 40% of the entire dataset onto a single executor core and triggering continuous memory and disk spills.
* **Remediation**:
  1. Filtered out placeholder records (`ID = -1`) and routed them to a dedicated unassigned processing path.
  2. Applied dynamic key salting across the remaining active keys.
  3. Replaced static directory partitioning with **Liquid Clustering (`CLUSTER BY transaction_date, account_id`)**.
  4. Enabled Deletion Vectors across the pipeline's tables.
* **Quantified Improvement**:
  * Pipeline runtime dropped from **7.5 hours to 34 minutes (a ~92% reduction in run duration)**.
  * Intermediate disk spill dropped from **850 GB to 0 GB**.
  * Total compute cost per run dropped by **68%** due to the elimination of retry cycles and node over-provisioning.

---

### 77. A job fails with "403 Forbidden" when reading ADLS Gen2 after a network change. How do you troubleshoot it?

```
                      403 FORBIDDEN TROUBLESHOOTING PATH
                                      |
    +---------------------------------+---------------------------------+
    |                                 |                                 |
[ Storage Firewall Check ]     [ Private Endpoint & DNS ]      [ Identity & Permissions ]
Check ADLS Gen2 Networking:     Test network path:              Check IAM & Unity Catalog:
- Was public access disabled?   - Does storage hostname         - Was Access Connector Managed
- Is the Databricks NAT           resolve to 10.x.x.x private     Identity role modified?
  gateway IP whitelisted?         IP or public endpoint?        - Does Storage Credential show
                                - Check NSG outbound drops.       valid status in Unity Catalog?
```

1. **Verify Storage Account Firewalls**: If public access was disabled, confirm that the Databricks VNet subnets are whitelisted via Virtual Network Service Endpoints, or route traffic through an approved Private Endpoint.
2. **Inspect Private DNS Resolution**: Run `nslookup <account>.dfs.core.windows.net` from a cluster worker node. If it returns a public IP instead of your internal VNet private IP (`10.x.x.x`), the Private DNS zone linking is misconfigured.
3. **Validate Unity Catalog Storage Credentials**: Verify that the Access Connector Managed Identity still holds the **Storage Blob Data Contributor** role on the storage account:
   ```sql
   DESCRIBE STORAGE CREDENTIAL access_connector_cred;
   ```

---

### 78. An Event Hubs stream has fallen several hours behind. How do you catch up without losing or duplicating data?

1. **Scale Out Cluster Workers**: Temporarily add workers to match the total number of partitions in the Event Hubs topic (e.g., scale up to 32 worker cores for a 32-partition topic), maximizing parallel read operations.
2. **Increase Read Batch Sizing**: Bump the maximum offsets read per micro-batch trigger:
   ```python
   spark.readStream.format("kafka") \
     .option("maxOffsetsPerTrigger", 500000) \
     .load()
   ```
3. **Switch State Storage to RocksDB**: If the streaming query uses stateful aggregations, switch to the RocksDB state store provider to prevent memory pressure and GC pauses during the throughput spike:
   ```sql
   SET spark.sql.streaming.stateStore.providerClass = 
     'org.apache.spark.sql.execution.streaming.state.RocksDBStateStoreProvider';
   ```
4. **Leverage Delta Lake Exactly-Once Guarantees**: Process the backlogged records through standard checkpoints. Delta Lake's ACID transactions will safely commit the catch-up data without generating duplicate rows.