# Data Engineering & Databricks (Questions 1 – 71)

---

## SECTION A: Apache Spark and PySpark

### 1. Explain Spark architecture, including the driver, executors, jobs, stages, tasks, and DAG scheduler.

#### Technical Architecture

Apache Spark decouples the computation driver, execution workers, and cluster orchestration.

```
                      +---------------------------------------+
                      |             DRIVER NODE               |
                      |  +---------------------------------+  |
                      |  | SparkSession / SparkContext     |  |
                      |  | DAGScheduler -> TaskScheduler   |  |
                      +--+----------------+----------------+--+
                                          |
                         Cluster Manager (K8s / YARN)
                                /                   \
                               v                     v
              +-----------------------+   +-----------------------+
              |     EXECUTOR NODE 1   |   |     EXECUTOR NODE 2   |
              |  +--------+ +-------+ |   |  +--------+ +-------+ |
              |  | Task 1 | |Task 2 | |   |  | Task 3 | |Task 4 | |
              |  +--------+ +-------+ |   |  +--------+ +-------+ |
              |  |  BlockManager /    |   |  |  BlockManager /    |
              |  |  Unified Memory    |   |  |  Unified Memory    |
              +-----------------------+   +-----------------------+
```

* **Driver**: Runs the user application `main()` thread. It constructs the logical query plan, coordinates with the Cluster Manager to lease containers, compiles the plan into stages via the `DAGScheduler`, and delegates units of work (`TaskSets`) to the `TaskScheduler`.
* **Executors**: Distributed JVM worker processes responsible for executing assigned tasks concurrently across threads. They hold execution memory (for joins/sorts) and storage memory (for cached blocks).
* **Execution Hierarchy**:
  * **Application**: The complete cluster runtime instance initiated by submitting code.
  * **Job**: Instantiated whenever an *action* (e.g., `.count()`, `.write()`, `.collect()`) is evaluated.
  * **Stage**: A physical boundary within a Job separated by wide dependencies (shuffles). If no shuffle occurs, a Job consists of a single stage.
  * **Task**: The atomic unit of computation executed on a single thread. One task processes one DataFrame/RDD data partition.
  * **DAGScheduler**: Translates the logical transformation graph into a Directed Acyclic Graph of physical stages based on shuffle barriers.

---

### 2. What happens internally when you execute a Spark action on a DataFrame?

#### Internal Execution Flow

Spark defers execution until an action is triggered. Once triggered, the Catalyst Optimizer compiles the transformations down to cluster tasks.

```
DataFrame Transformation Code (df.filter(...).groupBy(...))
                         |
                         v
              [ Catalyst Optimizer ]
    1. Unresolved Logical Plan (AST + Catalog check)
    2. Resolved Logical Plan (Schema, column types verified)
    3. Optimized Logical Plan (Pushdowns, projection pruning)
    4. Selected Physical Plan (Cost-Based Optimizer selects Join/Sort)
                         |
                         v
        [ Code Generation via Tungsten ]
        (Whole-Stage CodeGen compiles Java bytecode)
                         |
                         v
              [ DAGScheduler ]
        Splits Physical Plan into Stages across Shuffles
                         |
                         v
              [ TaskScheduler ]
        Emits TaskSets to Worker Executors
                         |
                         v
             [ Worker Execution ]
        Partitions read -> Computed in memory -> Written to sink or driver
```

#### Code Walkthrough
```python
# 1-3. Transformations build Unresolved/Resolved/Optimized plans lazily
df = spark.read.parquet("s3://lake/orders/")
filtered = df.filter(df["amount"] > 100)
grouped = filtered.groupBy("customer_id").sum("amount")

# 4. Action triggers Catalyst physical generation, Tungsten codegen, and scheduling
grouped.write.mode("overwrite").parquet("s3://lake/curated_orders/")
```

---

### 3. Explain narrow versus wide transformations with examples.

#### Comparison

```
    NARROW (e.g., select, filter)              WIDE (e.g., groupBy, join)
  No data exchange across network           Data repartitioned across nodes
 
  Partition 1 ---> Partition 1           Partition 1 ---\ /---> Partition A
                                                         X
  Partition 2 ---> Partition 2           Partition 2 ---/ \---> Partition B
```

* **Narrow Dependency**: Each parent partition is consumed by at most one child partition. Execution can be pipelined within the same memory buffer on the same thread without network overhead.
* **Wide Dependency**: Multiple child partitions depend on data distributed across multiple parent partitions. Requires a full network exchange (**Shuffle**), creating a new stage boundary.

#### Code Example
```python
# Narrow transformations: Pipelined in Stage 1
df_narrow = (
    spark.read.table("bronze_events")
    .filter("event_type = 'CLICK'")
    .select("user_id", "session_id", "payload")
)

# Wide transformations: Forces network shuffle; starts Stage 2
df_wide = df_narrow.groupBy("user_id").count()
```

---

### 4. How do you identify and resolve data skew in a large Spark join?

#### Identification
* **Spark UI**: In the **Stages** tab, open the **Task Metrics Summary**. If the `Max` runtime or `Shuffle Read Size` is orders of magnitude greater than the `75th percentile` / `Median` (e.g., 50 tasks take 2 seconds, 1 task takes 40 minutes), data skew is present.
* **Executor OOM**: Repeated `java.lang.OutOfMemoryError: Java heap space` on specific worker tasks while other workers remain idle.

#### Resolutions
1. **Adaptive Query Execution (AQE) Skew Handling**:
   ```python
   spark.conf.set("spark.sql.adaptive.enabled", "true")
   spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
   spark.conf.set("spark.sql.adaptive.skewJoin.skewedPartitionFactor", "5")
   spark.conf.set("spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes", "268435456") # 256MB
   ```
2. **Salting the Skewed Key**: Add an isolated pseudo-random integer key to partition the skewed join key across multiple partitions.

```python
from pyspark.sql import functions as F

SALT_ROUNDS = 4

# Salt the skewed table
large_salted = large_df.withColumn("salt", F.concat(F.col("skew_id"), F.lit("_"), F.floor(F.rand() * SALT_ROUNDS)))

# Replicate the lookup keys to align with salted IDs
lookup_exploded = (
    lookup_df
    .withColumn("salt_idx", F.explode(F.array([F.lit(i) for i in range(SALT_ROUNDS)])))
    .withColumn("salt", F.concat(F.col("skew_id"), F.lit("_"), F.col("salt_idx")))
)

# Join on the uniform composite salted key
joined = large_salted.join(lookup_exploded, on="salt", how="inner").drop("salt", "salt_idx")
```

---

### 5. Compare broadcast hash join, sort-merge join, and shuffle hash join. When would you use each?

| Feature | Broadcast Hash Join (BHJ) | Shuffle Hash Join (SHJ) | Sort-Merge Join (SMJ) |
| :--- | :--- | :--- | :--- |
| **Shuffle** | None (Data copied to all executors) | Full network shuffle | Full network shuffle |
| **Sort Phase** | None | None | Requires sort on join keys |
| **Memory Pressure** | High on Driver & Executor memory | High on Executor execution memory | Low (Iterates streaming buffers) |
| **Best Scenario** | One table is small ($< 10-100\text{ MB}$) | One side is smaller than other & fits in memory | Both tables are massive and unsorted |

```
                       JOIN SELECTION LOGIC
                                 |
              Is one table small enough to broadcast?
                     /                         \
                   YES                          NO
                   /                             \
        [ Broadcast Hash Join ]          Can a partition of one table
         (No network shuffle)            fit into executor memory without OOM?
                                           /                 \
                                         YES                  NO
                                         /                     \
                             [ Shuffle Hash Join ]     [ Sort-Merge Join ]
                                (Memory intensive)       (Disk-spill safe)
```

---

### 6. What is the difference between repartition and coalesce? How do you choose the partition count?

* `repartition(n)`: Performs a full shuffle. Enforces an even distribution of records across all $n$ output partitions using round-robin or hash distribution. Used to increase or decrease partition counts.
* `coalesce(n)`: Avoids a full shuffle. Merges adjacent partitions on the same worker node. Can **only decrease** partition counts. May cause data skew if parent partitions are unbalanced.

```
       COALESCE (Merges adjacent partitions)       REPARTITION (Full Network Shuffle)
 Part 1 \                                             Part 1 ---\ /---> Out 1
         +---> Out 1 (No network shuffle)                        X
 Part 2 /                                             Part 2 ---/ \---> Out 2
 Part 3 -----> Out 2
```

#### Sizing Partitions
Target uncompressed partition sizes of **100 MB – 200 MB** in memory:
$$\text{Partitions} = \frac{\text{Dataset Size (MB)}}{128\text{ MB}}$$
Ensure the partition count is a multiple of total executor CPU cores (e.g., $2\times$ to $4\times$ cores) to prevent thread starvation.

---

### 7. How do caching and persistence work in Spark? When can caching make performance worse?

* `.cache()` invokes `.persist(StorageLevel.MEMORY_AND_DISK)`. It keeps the computed DataFrame partitions inside executor block storage after the first action.
* **When Caching Harms Performance**:
  1. **Single-Use DataFrames**: Persisting a DataFrame evaluated only once adds serialization, storage layout, and disk eviction overhead with zero read benefit.
  2. **Cache Eviction Churn**: Caching large DataFrames forces executor eviction of active execution memory, triggering disk thrashing.
  3. **Plan Severance**: A cached DataFrame establishes a materialized checkpoint boundary, preventing Catalyst from pushing down filters added downstream.

```python
# Best practice: Always unpersist when reuse is complete
df_clean = raw_df.filter("is_valid = true").cache()
res_a = df_clean.groupBy("country").count().collect()
res_b = df_clean.groupBy("category").sum("sales").collect()
df_clean.unpersist()
```

---

### 8. Explain lazy evaluation and how it affects query optimization.

Under lazy evaluation, transformations are not executed when defined. Instead, Spark constructs a directed logical plan (AST). Computation is deferred until an action is triggered.

#### Optimization Impact
Because Spark analyzes the entire operation graph at once, the **Catalyst Optimizer** can optimize across functional boundaries:
* **Predicate Pushdown**: Moves filters as close to the storage layer as possible (e.g., reading only matching Parquet row-groups).
* **Projection Pruning**: Drops unused columns from source files before deserialization.
* **Filter Reordering & Fusion**: Combines consecutive mapping and filtering expressions into a single compiled native bytecode loop via Tungsten.

---

### 9. How do you investigate excessive shuffle, spill to disk, and executor out-of-memory errors?

```
                     PERFORMANCE BOTTLENECK TRIAGE
                                   |
     +-----------------------------+-----------------------------+
     |                             |                             |
[ Spill (Memory / Disk) ]     [ Executor OOM ]              [ Network Bottlenecks ]
Stages Tab -> Task Metrics    - Exit Code 137: YARN memory  - Shuffle Read Fetch Wait
Fix:                           Fix:                          Fix:
* Increase shuffle partitions   * Increase memoryOverhead     * Use Broadcast Join
* Lower maxPartitionBytes       * Check Python worker memory  * Filter earlier
* Increase executor memory      * Handle key skew             * Rebalance partitions
```

* **Spill to Disk**: Indicates `Execution Memory` was insufficient to hold working sort/aggregate collections. Check the **Stages** tab for `Spill (Memory)` and `Spill (Disk)`. Resolve by increasing `spark.sql.shuffle.partitions` or bumping `spark.executor.memory`.
* **Exit code 137 (OOM Killed)**:
  * If JVM heap failed: Fix skew, eliminate cartesian joins, or lower `spark.sql.files.maxPartitionBytes`.
  * If Container memory exceeded overhead: Increase off-heap memory via `spark.executor.memoryOverhead` (PySpark Python worker memory leaks or native Arrow conversions).

---

### 10. How do you optimize a PySpark job processing several terabytes of data?

1. **Storage Optimization**: Read from Parquet/Delta formats using columnar compression (Snappy or Zstandard). Ensure data skipping keys are configured.
2. **Right-Sizing Partitions**: Adjust shuffle partitions dynamically or calculate based on data volume ($5\text{ TB} / 128\text{ MB} \approx 40{,}000$ partitions).
3. **Execution Tuning**:
   * Enable AQE: `spark.sql.adaptive.enabled = true`.
   * Enable shuffle compression: `spark.shuffle.compress = true` and `spark.shuffle.spill.compress = true`.
4. **Avoid Serialization Overhead**: Eliminate all Python-native `rdd.map()` and row-by-row UDFs. Rely strictly on Spark SQL expressions or vectorized Pandas UDFs (PyArrow).
5. **Executor Topology**: Use moderately sized executors to avoid prolonged JVM garbage collection pauses. Recommended: **4 to 5 cores** with **24 GB to 32 GB RAM** per executor.

---

### 11. What are Spark adaptive query execution (AQE) and dynamic partition pruning (DPP)?

#### Adaptive Query Execution (AQE)
AQE re-optimizes the physical plan at runtime using metrics collected at shuffle stage boundaries.
* **Coalescing Shuffle Partitions**: Merges adjacent small shuffle partitions to avoid hundreds of small tasks.
* **Converting Sort-Merge Join to Broadcast Join**: If runtime stats show a join side shrunk below the broadcast threshold, it swaps SMJ for BHJ on the fly.
* **Skew Join Optimization**: Automatically splits large skewed partitions into smaller sub-partitions.

```python
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
```

#### Dynamic Partition Pruning (DPP)
For star-schema joins between a partitioned fact table and a filtered dimension table, DPP computes matching partition keys from the dimension table at runtime. It broadcasts those keys to the fact table scan, skipping non-matching directory partitions entirely.

---

### 12. How do Python UDFs compare with built-in Spark SQL functions and pandas UDFs?

```
Built-in Spark SQL:
  JVM Memory ----------------> Tungsten Whole-Stage CodeGen (Native JVM Bytecode)

Pandas UDF (Vectorized):
  JVM Memory ---[Apache Arrow Record Batches]---> Python Worker (NumPy/Pandas SIMD)

Python UDF (Row-by-Row):
  JVM Memory ---[Pickle / Socket (Per Row)]------> Python Worker Process (Slowest)
```

* **Built-in Functions**: Run directly inside the JVM execution memory with zero serialization overhead and full Tungsten code generation.
* **Pandas UDFs (`@pandas_udf`)**: Vectorized operations powered by Apache Arrow. Transfers chunks of data into Python as Arrow batches, minimizing serialization overhead.
* **Standard Python UDFs**: Extremely slow. Every row is serialized via PyMongo/Pickle, passed over an inter-process socket to Python, computed, and serialized back to the JVM.

---

### 13. Explain the Catalyst optimizer and the Tungsten execution engine.

#### Catalyst Optimizer
Translates user code into execution plans across four stages:
1. **Analysis**: Resolves table and column names against the Catalog/Metastore.
2. **Logical Optimization**: Applies rule-based optimizations (e.g., constant folding, predicate pushdown, projection pruning).
3. **Physical Planning**: Generates candidate physical plans and uses a Cost-Based Optimizer (CBO) to choose the execution path.
4. **Code Generation**: Compiles the winning physical plan into native Java bytecode.

#### Tungsten Execution Engine
* **Off-Heap Memory Management**: Allocates binary objects using off-heap raw memory buffers (`sun.misc.Unsafe`), bypassing JVM garbage collection and object header memory overhead.
* **Cache-Aware Computation**: Organizes data in contiguous memory structures to optimize L1/L2/L3 CPU cache lines.
* **Whole-Stage Code Generation**: Collapses chains of operators into a single tight bytecode loop, storing intermediate variables inside CPU registers.

---

### 14. How do you read the output of `df.explain("formatted")` and the Spark UI to find bottlenecks?

#### Reading `df.explain("formatted")`
* Look at the **Physical Plan Operator Sequence**: Trace execution from bottom to top.
* Check **PushedFilters**: Ensure filters were pushed down to the storage scan (`PushedFilters: [IsNotNull(id), GreaterThan(date, 2026-01-01)]`).
* Check **Exchange Types**: Find `Exchange hashpartitioning(...)` markers denoting network shuffles.

#### Spark UI Bottleneck Triage
* **SQL/DataFrame Tab**: Click the query node. Check rows read vs output rows. A wide scan with no filtering suggests missed pushdowns.
* **Stages Tab**:
  * Check **Task Timeline**: Long dark-blue bars indicate shuffle read fetch delays (network congestion).
  * Check **Spill (Memory / Disk)**: Indicates memory exhaustion during aggregations or joins.
  * Check **Task Skew**: If the maximum task duration is much higher than the 75th percentile, the stage has data skew.

---

### 15. Explain Spark's unified memory management: execution vs storage memory, on-heap vs off-heap, and `spark.memory.fraction`.

```
+-------------------------------------------------------------------------------+
|                           TOTAL EXECUTOR MEMORY                               |
|                                                                               |
|  +---------------------+---------------------------------------------------+  |
|  | Reserved Memory     | Spark Unified Memory Pool                         |  |
|  | (300 MB fixed)      | (JVM Heap - 300MB) * spark.memory.fraction        |  |
|  +---------------------+-------------------------+-------------------------+  |
|  | User Memory         | Execution Memory        | Storage Memory          |  |
|  | (Data structures,   | (Shuffles, joins,       | (Cached RDD/DataFrames, |  |
|  | metadata, UDFs)     | sorts, aggregations)    | broadcast tables)       |  |
|  | [1 - fraction]      |                         |                         |  |
|  |                     | <----- DYNAMIC BORROWING / EVICTION ----->        |  |
|  +---------------------+---------------------------------------------------+  |
+-------------------------------------------------------------------------------+
```

* `spark.memory.fraction` (default 0.6): Fraction of JVM heap allocated to the shared execution/storage memory pool.
* `spark.memory.storageFraction` (default 0.5): Immune boundary of storage pool.
* **Eviction Semantics**:
  * Storage can borrow idle space from Execution.
  * Execution can borrow idle space from Storage.
  * If Execution requires space, it **evicts borrowed Storage blocks** to disk.
  * Storage **cannot** evict active Execution blocks.

---

### 16. What is RocksDB state store, and which workloads benefit most from it?

* **Default State Store**: Stores state objects on the executor JVM heap. As the state size grows past tens of gigabytes, JVM GC pauses degrade performance and cause OOM failures.
* **RocksDB State Store**: Replaces JVM heap state with an embedded, off-heap native C++ key-value engine written to local worker NVMe/SSD storage.
* **Best Workloads**: Long-running Spark Structured Streaming jobs with large state footprints (e.g., millions of unique keys tracked across multi-day watermarks, stream-to-stream joins, or complex sessionization).

```python
spark.conf.set(
    "spark.sql.streaming.stateStore.providerClass",
    "org.apache.spark.sql.execution.streaming.state.RocksDBStateStoreProvider"
)
```

---

### 17. How do `spark.sql.shuffle.partitions`, `maxPartitionBytes`, and dynamic allocation influence parallelism?

* `spark.sql.files.maxPartitionBytes` (default 128 MB): Governs **Input Parallelism**. Controls the max byte allocation packed into a single partition during file scans.
* `spark.sql.shuffle.partitions` (default 200): Governs **Shuffle Parallelism**. Sets the stage partition count across joins and aggregations.
* `spark.dynamicAllocation.enabled`: Governs **Cluster Scale Parallelism**. Dynamically adds or removes executors based on task backlog:
  ```properties
  spark.dynamicAllocation.enabled=true
  spark.dynamicAllocation.minExecutors=2
  spark.dynamicAllocation.maxExecutors=50
  spark.dynamicAllocation.executorIdleTimeout=60s
  ```

---

### 18. How do window functions behave at scale, and how do you avoid single-partition windows?

#### Behavior at Scale
When using `Window.partitionBy("key")`, Spark uses hash partitioning to place records with the same key onto the same executor partition, distributing data evenly across the cluster.

#### The Anti-Pattern: Single-Partition Window
Omitting the `partitionBy` clause forces Spark to transfer **all cluster data onto a single executor partition**, degrading performance and triggering an OOM:

```python
# ANTI-PATTERN: Forces 100% of data across the network to a single core
bad_window = Window.orderBy("event_time")
df.withColumn("row_num", F.row_number().over(bad_window))
```

#### Safe Alternatives
1. Use `monotonically_increasing_id()` to generate unique identifiers across tasks without an explicit global sort or shuffle:
   ```python
   df_safe = df.withColumn("row_id", F.monotonically_increasing_id())
   ```
2. Two-pass bucketing: Partition by a salted date or bucket hash, calculate partial ranks, and merge offsets.

---

## SECTION B: Delta Lake and Databricks

### 19. Explain the Delta Lake transaction log and how ACID transactions work.

Delta Lake provides ACID guarantees on cloud object storage using a write-ahead log located in the `_delta_log/` directory.

```
_delta_log/
  |-- 00000000000000000000.json  (Commit 0: Initial Append)
  |-- 00000000000000000001.json  (Commit 1: Update/Delete actions)
  |-- ...
  |-- 00000000000000000010.checkpoint.parquet  (State checkpoint at Commit 10)
```

* **Atomicity**: Changes are staged by writing Parquet data files to storage, followed by writing an atomic JSON commit record containing `add` or `remove` actions. If the commit fails, the data files are ignored.
* **Consistency**: Readers construct the current table state by reading the latest Checkpoint Parquet file plus any subsequent JSON commits.
* **Isolation**: Uses **Optimistic Concurrency Control (OCC)**.
* **Durability**: All commits are persisted to cloud storage.

---

### 20. What happens when multiple concurrent jobs write to the same Delta table?

Delta Lake handles concurrent writes using **Optimistic Concurrency Control (OCC)**:
1. **Record Read Version**: Writers read the latest table version (e.g., Version 5).
2. **Execute Locally**: The writer writes new Parquet data files to cloud storage.
3. **Attempt Commit**: The writer tries to write `00000000000000000006.json`.
4. **Conflict Resolution**:
   * If another writer committed Version 6 first, OCC checks whether the changes conflict (e.g., append vs append to different partitions).
   * **Mutually exclusive updates**: If both wrote to the same partition/files, a `ConcurrentModificationException` is raised, prompting the losing writer to retry.

```
Writer 1: Read v5 -> Writes Parquet -> Commits 006.json (SUCCESS)
Writer 2: Read v5 -> Writes Parquet -> Commit 006.json FAILS (OCC Conflict)
          |--> Reloads v6 -> Checks conflict -> Retries as Commit 007.json
```

---

### 21. Explain MERGE INTO and how you implement an efficient incremental upsert.

`MERGE INTO` reconciles updates and inserts from a source DataFrame into a target Delta table.

#### High-Performance Pattern
1. **Partition Pruning**: Include the target table's partition columns in the `ON` join predicate so Delta skips non-matching directory partitions.
2. **Deterministic Source Deduplication**: Deduplicate the source DataFrame before merging to avoid non-deterministic row matches.

```sql
MERGE INTO silver.customers AS target
USING (
  SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY updated_at DESC) as rn
    FROM bronze_customer_updates
  ) WHERE rn = 1
) AS source
ON target.region = source.region AND target.customer_id = source.customer_id
WHEN MATCHED AND source.updated_at > target.updated_at THEN
  UPDATE SET *
WHEN NOT MATCHED THEN
  INSERT *;
```

---

### 22. What is the difference between OPTIMIZE, VACUUM, and ANALYZE TABLE?

| Command | Purpose | Data Plane Action | Safety Guards |
| :--- | :--- | :--- | :--- |
| **`OPTIMIZE`** | Resolves small file fragmentation via compaction | Reads small files, merges them into 1 GB files, and writes new Parquet files | Does not delete old files; adds `remove` actions to transaction log |
| **`VACUUM`** | Removes obsolete Parquet files marked as `remove` | Permanently deletes underlying cloud storage blobs | Enforces retention threshold (Default: 7 days) |
| **`ANALYZE TABLE`** | Computes table and column statistics | Collects stats (cardinality, histograms) for the Catalyst CBO | Read-only; does not modify data files |

```sql
OPTIMIZE silver.orders ZORDER BY (order_date, customer_id);
VACUUM silver.orders RETAIN 168 HOURS; -- 7 days
ANALYZE TABLE silver.orders COMPUTE STATISTICS FOR ALL COLUMNS;
```

---

### 23. How do you handle small-file problems in Delta tables?

1. **Auto-Compaction & Optimized Writes**:
   ```sql
   ALTER TABLE silver.orders SET TBLPROPERTIES (
     'delta.autoOptimize.optimizeWrite' = 'true',
     'delta.autoOptimize.autoCompact' = 'true'
   );
   ```
2. **Scheduled Compaction**: Run regular batch compaction jobs:
   ```sql
   OPTIMIZE silver.orders;
   ```
3. **Control Output File Sizing**:
   ```python
   spark.conf.set("spark.databricks.delta.optimizeWrite.enabled", "true")
   spark.conf.set("spark.sql.files.maxRecordsPerFile", 5000000)
   ```

---

### 24. Explain schema enforcement versus schema evolution.

* **Schema Enforcement (Schema Validation)**: Safeguard that prevents writes with mismatched columns or incompatible data types. If a batch contains columns not defined in the target table schema, Delta throws an `AnalysisException`.
* **Schema Evolution**: Automatically modifies the target table schema to include new incoming columns during an append or merge.

```python
# Enabling schema evolution during append
(
    source_df.write
    .format("delta")
    .mode("append")
    .option("mergeSchema", "true")
    .saveAsTable("silver.telemetry")
)
```

---

### 25. How do time travel, version history, and restore work in Delta Lake?

Because Delta Lake uses an append-only transaction log and retains historical Parquet files (until removed by `VACUUM`), earlier table states can be queried or restored:

```sql
-- 1. View history of commits
DESCRIBE HISTORY silver.orders;

-- 2. Query historical snapshot by version or timestamp
SELECT * FROM silver.orders VERSION AS OF 14;
SELECT * FROM silver.orders TIMESTAMP AS OF '2026-03-01 00:00:00';

-- 3. Roll back table state after an error
RESTORE TABLE silver.orders TO VERSION AS OF 13;
```

---

### 26. How would you implement SCD Type 1 and Type 2 using Delta tables?

* **SCD Type 1 (In-Place Overwrite)**: Use standard `MERGE INTO` to overwrite existing records when keys match.
* **SCD Type 2 (History Tracking with `is_current`, `start_date`, `end_date`)**:

```python
# Stage 1: Identify updated rows needing expiration
updates_df = incoming_df.join(
    target_df.filter("is_current = true"),
    on="customer_id"
).filter("incoming.hash != target.hash")

# Stage 2: Merge new records and expire existing active records
merge_payload = (
    updates_df.selectExpr("NULL as mergeKey", "incoming.*")
    .union(incoming_df.selectExpr("customer_id as mergeKey", "*"))
)

target_delta.alias("tgt").merge(
    merge_payload.alias("src"),
    "tgt.customer_id = src.mergeKey AND tgt.is_current = true"
).whenMatchedUpdate(
    condition="src.hash != tgt.hash",
    set={"is_current": "false", "end_date": "src.effective_date"}
).whenNotMatchedInsert(
    values={
        "customer_id": "src.customer_id",
        "hash": "src.hash",
        "is_current": "true",
        "start_date": "src.effective_date",
        "end_date": "NULL"
    }
).execute()
```

---

### 27. What are Change Data Feed (CDF) and Change Data Capture (CDC), and how do they differ?

* **Change Data Capture (CDC)**: A design pattern that captures row-level mutations (inserts, updates, deletes) from an external database transaction log (e.g., Debezium streaming from MySQL binlog or Postgres WAL).
* **Change Data Feed (CDF)**: A Delta Lake feature that records table-level row changes—including metadata columns (`_change_type`: `insert`, `update_preimage`, `update_postimage`, `delete`)—allowing downstream consumers to process incremental changes.

```sql
-- Enable CDF on Delta Table
ALTER TABLE silver.customers SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

-- Query incremental table changes
SELECT * FROM table_changes('silver.customers', 2, 5);
```

---

### 28. How do you design partitioning and data layout for a Delta table containing billions of records?

1. **Avoid Over-Partitioning**: Do not partition columns with cardinalities $> 1{,}000$ (e.g., `user_id`, timestamps). Partitions with less than 1 GB of data degrade Catalyst file listing performance.
2. **Partition Candidate Selection**: Choose low-to-medium cardinality columns frequently used in query filters (e.g., `event_year`, `region`).
3. **Z-Ordering**: For unpartitioned high-cardinality query keys, apply Z-ordering within data files:
   ```sql
   OPTIMIZE gold.fact_transactions 
   WHERE transaction_year = 2026 
   ZORDER BY (customer_id, merchant_id);
   ```

---

### 29. What is liquid clustering, and when might you choose it over traditional partitioning?

#### Traditional Partitioning vs Liquid Clustering
* **Traditional Partitioning**: Places data into static physical directory trees on storage (e.g., `/year=2026/month=03/`). Changing partition keys requires a complete table rewrite, and low-cardinality keys lead to small-file issues.
* **Liquid Clustering (`CLUSTER BY`)**: Replaces physical directory structures with dynamic Hilbert-space clustering within Parquet files. Enables clustering key adjustments without table rewrites and prevents small-file fragmentation.

```sql
-- Create table with Liquid Clustering
CREATE TABLE silver.orders (
  order_id STRING,
  customer_id STRING,
  order_date DATE,
  amount DECIMAL(10,2)
)
CLUSTER BY (order_date, customer_id);

-- Run clustering compaction
OPTIMIZE silver.orders;
```

---

### 30. How do you troubleshoot a slow Delta Lake merge operation?

```
                      SLOW MERGE TRIAGE WORKFLOW
                                   |
           +-----------------------+-----------------------+
           |                                               |
[ Bottleneck: Full Table Scan ]                 [ Bottleneck: Data Rewrite ]
Issue: Missing partition pruning                 Issue: High file churn
Fixes:                                          Fixes:
* Add partition filter to `ON` clause            * Enable Deletion Vectors
* Check Z-order on merge condition keys         * Run OPTIMIZE before merge
* Ensure source DataFrame is deduplicated       * Right-size target file size (e.g., 256MB)
```

1. **Inspect Target Table Scans**: Run `EXPLAIN` to verify the merge condition pushes down partition filters to avoid scanning the entire target table.
2. **Enable Deletion Vectors**: Prevents rewrites of entire Parquet files when modifying a small number of rows.
3. **Deduplicate Source Data**: Ensure the source DataFrame doesn't contain duplicate join keys, which forces slow fallback conflict checks.

---

### 31. What are deletion vectors, and how do they change UPDATE/DELETE/MERGE performance?

* **Without Deletion Vectors (Copy-on-Write)**: Modifying or deleting a single row requires rewriting the entire Parquet data file (e.g., rewriting a 100 MB file just to delete one 20-byte record), causing high I/O churn.
* **With Deletion Vectors (Soft Delete)**: Writes a small, compact bitmap file indicating the row positions marked as deleted within the original file. The original file remains untouched.
* **Read-time reconciliation**: Readers read the Parquet file and apply the deletion vector mask on the fly. Files are fully rewritten later during `OPTIMIZE` runs.

```sql
ALTER TABLE silver.orders SET TBLPROPERTIES (
  'delta.enableDeletionVectors' = true
);
```

---

### 32. Explain Z-ordering and data skipping statistics (min/max per file). What are their limits?

Delta collects **min/max statistics** for the first 32 columns in each Parquet file by default. When a query filters on these columns, the engine compares the filter predicate against these min/max ranges, skipping non-matching files entirely.

#### Z-Ordering
Maps multi-dimensional search keys into a single-dimensional space-filling curve (Peano curve). This groups related column values into the same physical files, maximizing the effectiveness of min/max data skipping across multi-column filters.

```
       1D Partitioning (Order Date only)           2D Z-Ordering (Date & Customer)
 [ File 1: Date range A | Cust 0 - 1M ]        [ File 1: Date A | Cust 0-100 ]
 [ File 2: Date range B | Cust 0 - 1M ]        [ File 2: Date A | Cust 101-200 ]
  Query on Cust skips ZERO files!               Query on Cust skips 50% of files!
```

#### Limitations
* **Column Depth Limit**: Default stats collection only covers the first 32 columns.
* **Diminishing Returns**: Z-ordering on more than 3-4 columns dilutes skipping efficiency across dimensions.
* **Costly Compaction**: Z-ordering requires an intensive distributed sort during `OPTIMIZE`.

---

### 33. What is the difference between deep clone and shallow clone, and when do you use each?

```
SHALLOW CLONE:
Target Table Metadata ----> Points directly to Source Parquet Files (Instant, Zero storage cost)

DEEP CLONE:
Target Table Metadata ----> Points to COPIED Data Files (Full copy, Storage cost duplicated)
```

* **Shallow Clone**: Copies transaction log metadata only; references original data files in place. Fast and inexpensive. Used for testing code on production snapshots without duplicating data.
* **Deep Clone**: Copies both metadata and all physical Parquet files. Used for disaster recovery, cross-region migrations, and staging production pipelines.

```sql
CREATE TABLE test.orders_shallow SHALLOW CLONE prod.orders;
CREATE TABLE backup.orders_deep DEEP CLONE prod.orders;
```

---

### 34. Explain optimized writes, auto compaction, and predictive optimization.

1. **Optimized Writes**: Dynamically re-partitions data prior to writing, targeting 128 MB file sizes to avoid small-file proliferation during streaming or skewed joins.
2. **Auto Compaction**: Checks for small-file fragmentation immediately after a write commit finishes, running a lightweight synchronous compaction on the fly.
3. **Predictive Optimization (Unity Catalog Managed)**: A managed Databricks background service that monitors file layouts across tables and runs `OPTIMIZE` and `VACUUM` operations automatically without manual job scheduling.

---

### 35. How does Auto Loader work (directory listing vs file notification mode), and how does it handle schema inference and evolution?

Auto Loader (`cloudFiles`) ingests files incrementally from cloud storage as they arrive:
* **Directory Listing Mode**: Periodically lists storage directories to detect new files. Fast for small-to-medium buckets, but slow once directories contain hundreds of thousands of files.
* **File Notification Mode**: Uses cloud notification queues (AWS SQS/SNS, Azure Event Grid) to receive notifications when new files are written. Scales to tens of millions of files.

```python
(
    spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.useNotifications", "true")
    .option("cloudFiles.schemaLocation", "s3://lake/checkpoints/orders_schema/")
    .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
    .load("s3://landing/orders/")
    .writeStream
    .format("delta")
    .option("checkpointLocation", "s3://lake/checkpoints/orders_sink/")
    .table("bronze.orders")
)
```

* **Schema Inference & Evolution**: Auto Loader infers the schema on first run, saves it to a schema location, and automatically handles unexpected columns using an `_rescued_data` column or by updating the table schema with `addNewColumns`.

---

### 36. What are Delta table properties such as `delta.logRetentionDuration` and `delta.deletedFileRetentionDuration`, and how do they interact with VACUUM and time travel?

* `delta.logRetentionDuration` (default `interval 30 days`): Controls how long the transaction log retains commits before collapsing them into checkpoint checkpoints and purging older JSON log files.
* `delta.deletedFileRetentionDuration` (default `interval 7 days`): Determines the safety window before `VACUUM` deletes unreferenced Parquet files marked with `remove` actions.
* **Interactions**:
  * You cannot time-travel further back than the oldest transaction log commit or before files removed by `VACUUM`.
  * Running `VACUUM` with a retention window shorter than the log duration can cause time-travel queries on older commits to fail with missing file errors.

---

### 37. What is Delta Live Tables / Lakeflow Declarative Pipelines, and how do expectations enforce data quality?

Delta Live Tables (DLT) is a declarative pipeline framework that automates data flow orchestration, environment configuration, and data quality enforcement.

#### Expectations (Data Quality Rules)
* `EXPECT ... ON VIOLATION DROP ROW`: Drops non-compliant records while keeping the pipeline running.
* `EXPECT ... ON VIOLATION FAIL UPDATE`: Stops the pipeline immediately if a record fails validation.
* `EXPECT ...`: Records validation metrics to the event log without dropping rows.

```python
import dbt

@dlt.table(comment="Cleaned orders data with data quality rules")
@dlt.expect_or_drop("valid_order_id", "order_id IS NOT NULL")
@dlt.expect_or_fail("non_negative_amount", "amount >= 0")
def orders_silver():
    return (
        dlt.read_stream("orders_bronze")
        .select("order_id", "customer_id", "amount", "order_date")
    )
```

---

## SECTION C: Streaming and Incremental Processing

### 38. Explain Spark Structured Streaming and its execution model.

Structured Streaming is a stream-processing engine built on the Spark SQL engine. It models continuous data streams as an **unbounded, continuously appended table**.

```
Input Stream (Kafka)   ===>   [ Unbounded Input Table ]
                                          |
                              [ Continuous Query Engine ]
                                (Micro-batch interval)
                                          |
                                          v
                              [ Result / Output Table ]
                                          |
                                          v
                              Sink (Delta Lake / Console)
```

#### Execution Steps
1. The engine checks the source for new offsets or files based on a configured trigger.
2. Catalyst generates an incremental physical plan for the new data slice.
3. The query updates the checkpoint write-ahead log (WAL) and state store (RocksDB/JVM).
4. Results are committed to the downstream sink.

---

### 39. What is the difference between processing-time triggers and event-time processing?

* **Processing-Time**: The wall-clock time on the executor machine when the record is processed. Susceptible to clock drift, network delays, and out-of-order data delivery.
* **Event-Time**: The timestamp embedded within the data payload when the event was generated at the source. Guarantees deterministic aggregations and ordering regardless of upstream pipeline lag.

```python
# Event-time aggregation: Groups events by their generation timestamp
df.groupBy(F.window(df["event_timestamp"], "10 minutes", "5 minutes"), df["device_id"]).count()
```

---

### 40. Explain watermarks, late-arriving events, and state-store management.

A **Watermark** tracks event time progression and tells the engine how long to wait for late-arriving data before evicting historical window states from the state store.

$$\text{Watermark Threshold} = \max(\text{Observed Event Time}) - \text{Allowed Latency}$$

```
Events Processed:    12:00      12:10      12:20 (Max Event Time)
Watermark (10m delay):                       12:10 (Watermark Boundary)
                                              |
Past windows (< 12:10) EVICTED FROM STATE <---+---> Events (> 12:10) ACCEPTED INTO STATE
```

* **Late Events**: Records arriving with timestamps *after* the watermark are processed; records arriving *before* the watermark are dropped.
* **State Management**: Watermarks prevent state storage leaks by evicting completed aggregations once their time window falls behind the watermark boundary.

---

### 41. How do you implement deduplication in a streaming pipeline?

```python
# Streaming Deduplication on Business Keys + Watermark Window
streaming_df = (
    spark.readStream.format("delta").table("bronze_events")
    .withWatermark("event_timestamp", "2 hours")
    .dropDuplicates(["event_id", "event_timestamp"]) # Watermark column must be present
    .writeStream
    .format("delta")
    .option("checkpointLocation", "s3://lake/checkpoints/dedup/")
    .table("silver_events")
)
```
* **Under the Hood**: Uses the streaming state store to cache seen keys within the watermark window. If a duplicate arrives within that window, it is dropped. Once a key falls behind the watermark, it is evicted from the state store.

---

### 42. How do checkpoints work, and what happens if a checkpoint is lost or corrupted?

#### Checkpoint Structure
A checkpoint directory contains the metadata needed to recover a stream to an exact state:
```
checkpoint_dir/
  |-- offsets/    (Micro-batch offset ranges)
  |-- commits/    (Successfully completed batch IDs)
  |-- metadata/   (Engine query run ID)
  |-- state/      (Serialized state store partitions)
```

#### Loss or Corruption Scenarios
* **Lost Checkpoint**: The stream loses its track of offsets and state. Restarting requires re-processing the entire source (which can cause duplicates in non-idempotent sinks) or starting from the latest offset (which causes data loss).
* **Fixing Corruption**: Reverting to a known clean batch ID in the `offsets` and `commits` directories can recover operations, but typically requires reconciling or clearing down downstream state.

---

### 43. How would you design a streaming pipeline that consumes Kafka events and writes to Delta Lake?

```python
# Production Kafka-to-Delta Ingestion Pattern
kafka_stream = (
    spark.readStream.format("kafka")
    .option("kafka.bootstrap.servers", "broker1:9092,broker2:9092")
    .option("subscribe", "telemetry_events")
    .option("startingOffsets", "latest")
    .option("maxOffsetsPerTrigger", 100000) # Prevents cluster overload
    .option("failOnDataLoss", "false")
    .load()
)

parsed_stream = kafka_stream.select(
    F.col("key").cast("string").alias("message_key"),
    F.from_json(F.col("value").cast("string"), payload_schema).alias("data"),
    F.col("timestamp").alias("kafka_received_timestamp")
).select("message_key", "data.*", "kafka_received_timestamp")

query = (
    parsed_stream.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "s3://lake/checkpoints/kafka_telemetry/")
    .trigger(availableNow=True) # or processingTime="30 seconds"
    .toTable("bronze.kafka_telemetry")
)
```

---

### 44. How do you handle duplicate events and retries while maintaining correct results?

1. **Idempotent Sinks (Delta Lake)**: Delta ACID commits guard against duplicate appends during retries. If a micro-batch fails mid-run, Spark reruns the batch using the same batch ID, and Delta discards uncommitted data files from the failed attempt.
2. **Deterministic Upsert via `foreachBatch`**: Merge updates using a business key to ensure repeated runs produce identical table states:
   ```python
   def upsert_to_delta(microbatch_df, batch_id):
       microbatch_df.createOrReplaceTempView("updates")
       microbatch_df._jdf.sparkSession().sql("""
           MERGE INTO silver.records AS target
           USING updates AS source
           ON target.id = source.id
           WHEN MATCHED THEN UPDATE SET *
           WHEN NOT MATCHED THEN INSERT *
       """)

   df.writeStream.foreachBatch(upsert_to_delta).start()
   ```

---

### 45. Explain the difference between at-most-once, at-least-once, and exactly-once processing guarantees.

```
+--------------------+---------------------------------------------------------------+
| Guarantee          | Implementation Mechanics                                      |
+--------------------+---------------------------------------------------------------+
| **At-Most-Once**   | Offsets committed BEFORE data writes complete.                |
|                    | Failures cause data loss; duplicate processing never occurs.  |
+--------------------+---------------------------------------------------------------+
| **At-Least-Once**  | Offsets committed AFTER data writes complete.                 |
|                    | Failures cause duplicate processing; no data is lost.         |
+--------------------+---------------------------------------------------------------+
| **Exactly-Once**   | Replay source (Kafka) + Deterministic Engine (Spark Checkpoint)|
|                    | + Idempotent Sink (Delta Lake ACID log).                      |
|                    | Retries produce no duplicate data; guarantees correctness.    |
+--------------------+---------------------------------------------------------------+
```

---

### 46. When would you use foreachBatch instead of native streaming sinks?

Use `foreachBatch` when native streaming operators cannot handle your output logic:
1. **Multi-Sink Fan-Out**: Writing a single streaming micro-batch to multiple tables or destinations without recomputing the upstream DAG.
2. **ACID Merges (Upserts)**: Executing `MERGE INTO` operations against target Delta tables from streaming inputs.
3. **Third-Party Integrations**: Writing micro-batch payloads to external endpoints that lack native Spark connectors (e.g., REST endpoints, Redis caches, DynamoDB).

---

### 47. How would you handle a sudden increase in streaming input volume?

1. **Rate Limiting / Ingestion Throttling**: Use `maxOffsetsPerTrigger` (for Kafka) or `maxFilesPerTrigger` (for object storage) to cap micro-batch sizes.
2. **Scale Out Worker Nodes**: Enable cluster autoscaling to dynamically provision workers based on stage backlogs.
3. **Switch State Storage**: Switch from the default JVM heap store to the RocksDB state store to avoid GC pauses during large data spikes.
4. **Tune Resources**: Allocate more compute capacity to shuffle phases using `spark.sql.shuffle.partitions`.

---

### 48. Compare trigger options: default micro-batch, `processingTime`, `availableNow`, `once`, and continuous mode.

| Trigger Mode | Syntax | Behavior | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Default** | `.trigger()` (Unset) | Executes next batch as soon as current batch finishes | Low-latency stream processing |
| **Processing Time** | `.trigger(processingTime='1 minute')` | Runs micro-batches at fixed clock intervals | Predictable recurring workloads |
| **AvailableNow** | `.trigger(availableNow=True)` | Processes all pending data across multiple optimized micro-batches, then shuts down | Cost-efficient scheduled batch runs |
| **Once (Legacy)** | `.trigger(once=True)` | Processes pending data in a single batch, then stops (deprecated) | Replaced by `availableNow` |
| **Continuous** | `.trigger(continuous='1 second')` | Low-latency processing ($< 1\text{ ms}$) using continuous execution | Ultra-low latency requirements |

---

### 49. How do stream-stream joins and stream-static joins work, and what watermark rules apply?

#### Stream-Static Joins
* Joins a continuous stream against a static table read from storage.
* Stateless execution: No watermarking is required because incoming events do not need to wait for matching updates on the static table.

#### Stream-Stream Joins
* Both inputs are continuous streams. The engine buffers incoming records from both sides in its state store to handle matches that arrive at different times.
* **Watermark Rule**: Both streams **must** define a watermark and include an interval time constraint in the join predicate. Without these, the state store will grow indefinitely because the engine cannot know if older events might still match.

```python
# Stream-Stream Join with Watermarks and Time-Window Constraints
orders_wm = orders_stream.withWatermark("order_time", "1 hour")
payments_wm = payments_stream.withWatermark("payment_time", "2 hours")

joined_stream = orders_wm.join(
    payments_wm,
    F.expr("""
        orders_wm.order_id = payments_wm.order_id AND
        payments_wm.payment_time >= orders_wm.order_time AND
        payments_wm.payment_time <= orders_wm.order_time + interval 1 hour
    """),
    how="inner"
)
```

---

### 50. Compare the default state store with the RocksDB state store. When do you switch?

* **Default HDFS-backed Provider**: Keeps state objects in the executor's JVM heap and checkpoints them to storage. Serializing and deserializing large heaps creates garbage collection pauses and causes OOM failures on large states.
* **RocksDB State Store Provider**: Offloads state to off-heap memory backed by local SSDs/NVMe disks.
* **When to Switch**: Switch when your state size exceeds 10–20 GB per executor, when tracking millions of keys across multi-day watermarks, or when GC pauses cause processing times to miss SLAs.

---

### 51. Explain output modes: append, update, and complete.

* **Append Mode (Default)**: Emits only new rows added to the result table since the last batch. Required for windowed aggregations with watermarks (records are output only after the watermark passes).
* **Update Mode**: Emits only rows that were modified or added in the current micro-batch. If no state changed for a key, nothing is output.
* **Complete Mode**: Emits the entire result table every micro-batch. Primarily used for all-time aggregations without watermarks (e.g., counting global events).

---

### 52. How do you use `maxFilesPerTrigger` / `maxOffsetsPerTrigger` for rate limiting and backpressure?

* `maxOffsetsPerTrigger`: Caps the maximum number of records read from Kafka partitions in a single micro-batch.
* `maxFilesPerTrigger`: Caps the number of new files processed per micro-batch during file-based streaming.
* **Backpressure Management**: Prevents clusters from being overwhelmed by large data backlogs after pipeline outages. It splits large backlogs into balanced, manageable micro-batches, preventing OOM failures.

---

## SECTION D: Databricks Operations and Production Scenarios

### 53. A Spark job that normally takes 20 minutes now takes two hours. Walk through your investigation.

```
                      PERFORMANCE DEGRADATION TRIAGE
                                    |
     +------------------------------+------------------------------+
     |                              |                              |
[ Step 1: Input Metrics ]     [ Step 2: Spark UI Stages ]   [ Step 3: Cluster Health ]
Check data volume changes     Identify hanging stage:       Executors Tab:
- Has input data spiked?      - Task skew (Median vs Max)   - High GC time (> 10%)
- Have small files exploded?  - Spill to disk / memory      - Node spot evictions
                              - Shuffle fetch wait times    - Driver bottlenecks
```

1. **Check Input Volume**: Look at the input file count and data volume in the **Spark UI SQL Tab** to see if an upstream source unexpectedly scaled up.
2. **Review Stage Bottlenecks**: Open the **Stages** tab and sort by duration. Check the longest-running stage for:
   * **Task Skew**: If the maximum task duration is much longer than the 75th percentile, check for skewed keys.
   * **Spill**: High disk/memory spill indicates memory pressure during shuffles or joins.
3. **Inspect the Storage Layer**: Look for file fragmentation on Delta tables. If thousands of small files are being scanned, run `OPTIMIZE`.
4. **Review Cluster Health**: Check the **Executors** tab for high JVM garbage collection time or node evictions caused by cloud spot instances.

---

### 54. How do you monitor job failures, cluster utilization, and pipeline SLAs?

1. **Databricks System Tables**: Query `system.compute.clusters`, `system.lakeflow.jobs`, and `system.billing.usage` to monitor pipeline runtimes, costs, and failure patterns.
2. **Cluster Utilization**: Monitor Ganglia / Databricks Metrics (CPU, memory, network usage). Consistently low CPU utilization during stages suggests I/O bottlenecks or excessive partitions.
3. **SLA Monitoring and Alerts**: Configure Databricks Workflow notifications to send alerts to PagerDuty or Slack when runs fail or exceed target runtimes.

---

### 55. Compare job clusters, all-purpose compute, and serverless compute where available.

```
+--------------------+------------------------+-------------------+----------------------+
| Feature            | All-Purpose Compute    | Job Clusters      | Serverless Compute   |
+--------------------+------------------------+-------------------+----------------------+
| **Use Case**       | Ad-hoc, interactive   | Production tasks  | Production workflows |
|                    | development            | and ETL pipelines | & SQL warehouses     |
| **Cost (DBUs)**    | Highest                | Lower             | Optimized per workload|
| **Spin-up Time**   | Manual / 3-5 minutes   | 3-7 minutes       | Seconds (Warm pool)  |
| **Lifecycle**      | Remains running until  | Terminates on     | Managed automatically|
|                    | auto-terminated        | task completion   |                      |
+--------------------+------------------------+-------------------+----------------------+
```

---

### 56. How do you manage dependency libraries and environment consistency across development, testing, and production?

1. **Databricks Asset Bundles (DABs)**: Define environments, compute settings, and deployment tasks in code (`databricks.yml`) to ensure consistency across dev, staging, and prod.
2. **Custom Docker Containers**: Use custom container images deployed to registries (e.g., ECR, ACR) to freeze Python packages, OS libraries, and JVM configurations.
3. **Python Wheels and Virtual Environments**: Package pipeline logic into Python wheels with explicit `requirements.txt` dependencies, and install them as task-level libraries in Databricks Workflows.

---

### 57. How do you implement unit testing, integration testing, and data quality checks for PySpark?

```python
# Unit Testing with pytest and a Local Spark Session
import pytest
from pyspark.sql import SparkSession

@pytest.fixture(scope="session")
def spark():
    return (
        SparkSession.builder
        .master("local[2]")
        .appName("unit-tests")
        .getOrCreate()
    )

def test_calculate_discount(spark):
    input_df = spark.createDataFrame([(100.0, 0.1)], ["price", "discount"])
    result_df = apply_discount(input_df) # Business logic under test
    assert result_df.collect()[0]["discounted_price"] == 90.0
```
* **Integration Tests**: Run test pipelines on isolated test schemas or temporary storage locations using shallow-cloned tables.
* **Data Quality Checks**: Enforce data quality using DLT expectations or Great Expectations prior to writing to production layers.

---

### 58. How would you design retry, alerting, and recovery mechanisms for a pipeline with multiple dependent jobs?

```
Workflow Directed Acyclic Graph (DAG)
  [ Task 1: Ingestion ] 
           |
       (Success)
           v
  [ Task 2: Silver Curated ] --(On Failure)--> [ Webhook / Alert to Slack/PagerDuty ]
           |                                       |
       (Success)                               [ Run Recovery / Cleanup Job ]
           v
  [ Task 3: Gold Marts ]
```

1. **Task-Level Retries**: Configure automatic retries with exponential backoff on transient infrastructure failures.
2. **Conditional Task Execution**: Use `Run If` conditions (`ALL_SUCCESS`, `AT_LEAST_ONE_FAILED`) to route workflows to recovery tasks when upstream steps fail.
3. **Idempotent Recovery**: Design tasks to be re-runnable without side effects, allowing workflows to safely resume from failed stages.

---

### 59. How do you use Databricks system tables (billing, jobs, query history, lineage) for operations?

Databricks system tables provide access to workspace telemetry under the `system` catalog:
* **Cost & Billing Tracking**:
  ```sql
  SELECT usage_date, sku_name, SUM(usage_quantity) as total_dbus
  FROM system.billing.usage
  GROUP BY 1, 2 ORDER BY 3 DESC;
  ```
* **Audit and Compliance**: Query `system.access.audit` to track permission changes, credential updates, and notebook access.
* **Lineage Tracking**: Query `system.access.table_lineage` to trace table relationships, dependencies, and impact paths across pipelines.

---

### 60. How do you manage secrets in Databricks and keep them out of logs?

1. **Databricks Secret Scopes**: Store credentials in Azure Key Vault or AWS Secrets Manager backed scopes, or manage them via the Databricks CLI:
   ```bash
   databricks secrets create-scope my-scope
   databricks secrets put-secret my-scope api-token
   ```
2. **Retrieving Secrets in Code**:
   ```python
   api_key = dbutils.secrets.get(scope="my-scope", key="api-token")
   ```
3. **Preventing Secret Leaks in Logs**:
   * Databricks automatically redacts values retrieved with `dbutils.secrets.get()` from standard output and notebooks.
   * Avoid string interpolation or printing variables containing secrets in logging statements.

---

### 61. Compare Databricks Workflows task types (notebook, Python wheel, SQL, DLT, dbt, Run Job) and conditional/for-each tasks.

* **Notebook Task**: Quick to set up, but harder to unit test and version control.
* **Python Wheel Task**: Production standard. Packages code as modular, testable wheels with explicit dependencies.
* **SQL Task**: Executes queries and dashboard updates directly on serverless SQL Warehouses.
* **Delta Live Tables (DLT) Task**: Manages declarative data processing pipelines with automated recovery.
* **dbt Task**: Orchestrates existing dbt models natively within Databricks.
* **Control-Flow Tasks**:
  * **If/Else Condition**: Branches workflow execution based on runtime variables.
  * **For-Each Loop**: Runs tasks iteratively over a list of parameters (e.g., looping through regions or clients).

---

### 62. How do you deploy jobs with Databricks Asset Bundles and Git folders?

```
Repo Structure for Databricks Asset Bundles (DABs):
  |-- databricks.yml         (Bundle configuration & environment specs)
  |-- resources/
  |     |-- jobs.yml         (Declarative Workflows DAG definition)
  |-- src/
        |-- pipeline_code/   (Python package source files)
```

1. **Development via Git Folders**: Developers work in Git-backed branches in Databricks, syncing code with GitHub/GitLab.
2. **CI/CD Automation via DABs**:
   * CI checks validate formatting, dependencies, and run unit tests.
   * CD workflows deploy bundles to staging or production environments using the CLI:
   ```bash
   databricks bundle validate -t production
   databricks bundle deploy -t production
   ```

---

## SECTION E: Advanced Scenario-Based Questions

### 63. Design a pipeline that ingests 5 TB of daily data from multiple source systems, processes CDC, and publishes curated tables.

```
+--------------------+        +---------------------+        +--------------------+
|  SOURCE SYSTEMS    |        |    BRONZE LAYER     |        |    SILVER LAYER    |
| (Databases, APIs)  |        |  (Raw Ingestion)    |        | (Cleaned, CDC/SCD) |
|                    |        |                     |        |                    |
| Kafka / Kinesis    | ====>  | Auto Loader         | ====>  | MERGE INTO / CDF   |
| Cloud Storage      |        | (Append-Only Delta) |        | (Liquid Clustered) |
+--------------------+        +---------------------+        +--------------------+
                                                                        |
                                                                        v
                                                             +--------------------+
                                                             |     GOLD LAYER     |
                                                             |  (Aggregated Marts)|
                                                             |                    |
                                                             | Business Views &   |
                                                             | Metric Tables      |
                                                             +--------------------+
```

1. **Bronze Ingestion**: Ingest raw source files into append-only Delta tables using Auto Loader (`cloudFiles`) with notification-mode queues, capturing raw payloads with schema evolution enabled.
2. **Silver Processing (CDC Integration)**: Use Structured Streaming with `foreachBatch` to run `MERGE INTO` queries against target Silver tables, applying deletions and updates while enabling Change Data Feed (CDF).
3. **Gold Layer Publication**: Build aggregate views and business metrics off the Silver tables, using Liquid Clustering to optimize queries for downstream consumption.

---

### 64. A Delta table has 50,000 small files and queries are slow. What steps would you take?

1. **Immediate Compaction**: Consolidate small files into 1 GB files:
   ```sql
   OPTIMIZE silver.telemetry;
   ```
2. **Purge Historical Files**: Remove unreferenced small files marked as deleted:
   ```sql
   VACUUM silver.telemetry RETAIN 168 HOURS;
   ```
3. **Enable Automatic Prevention**:
   ```sql
   ALTER TABLE silver.telemetry SET TBLPROPERTIES (
     'delta.autoOptimize.optimizeWrite' = 'true',
     'delta.autoOptimize.autoCompact' = 'true'
   );
   ```

---

### 65. Your source system occasionally replays a week's worth of events. How do you prevent duplicate records and incorrect aggregates?

1. **Deduplication via Watermarking**: If replayed events arrive via streaming, use an event-time watermark with `dropDuplicates`:
   ```python
   stream.withWatermark("event_time", "7 days").dropDuplicates(["event_id", "event_time"])
   ```
2. **Idempotent Target Merges**: Merge data into target tables using unique business transaction keys, updating existing rows rather than appending duplicates.
3. **Partition Overwrites**: If incoming data arrives in daily batches, replace data using dynamic partition overwrites:
   ```python
   (
       replayed_df.write
       .format("delta")
       .mode("overwrite")
       .option("replaceWhere", "event_date >= '2026-03-01' AND event_date <= '2026-03-07'")
       .saveAsTable("silver.events")
   )
   ```

---

### 66. A pipeline must support both historical backfills and daily incremental processing. How would you design it?

1. **Shared Processing Logic**: Build transformation logic as parameterized functions that take a DataFrame as input, decoupling code from specific file sources.
2. **Dynamic Ingestion Routing**:
   * **Incremental Mode**: Read incoming data with Auto Loader or Structured Streaming via `.trigger(availableNow=True)`.
   * **Backfill Mode**: Read historical data via standard batch scans (`spark.read.parquet(...)`), process with higher shuffle parallelism, and commit using `MERGE INTO` or partition overwrites.

```python
def process_pipeline(input_df, is_backfill=False):
    transformed_df = input_df.filter("status = 'VALID'").groupBy("client_id").sum("amount")
    if is_backfill:
        # Increase shuffle parallelism for backfill volume
        spark.conf.set("spark.sql.shuffle.partitions", "2000")
    return transformed_df
```

---

### 67. How do you ensure data reconciliation between source and target when processing billions of records?

1. **Count and Hash Verifications**:
   Compare row counts and primary key checksums between source and target:
   ```sql
   SELECT COUNT(*), SUM(xxhash64(id, updated_at)) AS signature_hash
   FROM source_view;
   -- Compare with target result
   SELECT COUNT(*), SUM(xxhash64(id, updated_at)) AS signature_hash
   FROM target_table WHERE is_current = true;
   ```
2. **Two-Way Anti-Joins for Discrepancy Auditing**: Run parallel full outer joins or anti-joins on a periodic schedule to flag missing or mismatched keys.
3. **Automated Reconciliation Framework**: Run post-load reconciliation tasks that write validation results to an audit log table before promoting data to downstream consumers.

---

### 68. Describe a production incident you personally resolved, including root cause, remediation, and prevention.

* **Incident**: A critical daily SLA pipeline failed with an executor OOM error (`Container killed by YARN for exceeding memory limits`) during peak month-end processing.
* **Root Cause Investigation**: Reviewing the **Stages tab** revealed that a single task processed 14 GB of data while other tasks processed 80 MB (extreme data skew). An upstream update had started using a placeholder value (`id = -1`) for missing user IDs, funneling millions of rows onto a single executor core during a join.
* **Immediate Remediation**: Applied salting to the join key to distribute the skewed value across multiple partitions, allowing the job to finish within SLAs.
* **Long-Term Prevention**:
  1. Filtered or transformed invalid placeholder IDs before running joins.
  2. Enabled AQE skew-join handling (`spark.sql.adaptive.skewJoin.enabled = true`).
  3. Added upstream DLT expectations to catch and flag invalid placeholder IDs early.

---

### 69. A GDPR "right to be forgotten" request arrives for a customer present in Bronze, Silver, Gold, and old Delta versions. How do you delete the data completely?

```
                     GDPR DELETION WORKFLOW
                               |
   1. Delete matching customer rows from current tables
      (Bronze, Silver, Gold)
                               |
   2. Shorten table retention threshold
      SET TBLPROPERTIES ('delta.deletedFileRetentionDuration' = 'interval 0 hours')
                               |
   3. Run VACUUM to permanently purge historical files from cloud storage
      VACUUM table_name RETAIN 0 HOURS;
                               |
   4. Clear query cache / intermediate checkpoints
```

```sql
-- 1. Delete rows from the active table state
DELETE FROM silver.customers WHERE customer_id = 'USER_12345';

-- 2. Lower retention thresholds (requires disabling safety check for 0-hour retain)
SET spark.databricks.delta.vacuum.parallelDelete.enabled = true;
SET spark.databricks.delta.retentionDurationCheck.enabled = false;

-- 3. Run VACUUM to remove the unreferenced Parquet files containing deleted rows
VACUUM silver.customers RETAIN 0 HOURS;
```

---

### 70. Someone ran an accidental DELETE/overwrite on a production Delta table. How do you recover it and prevent it from happening again?

#### Recovery Steps
1. Identify the last known good commit version:
   ```sql
   DESCRIBE HISTORY production.customers;
   ```
2. Restore the table to the commit preceding the accidental operation:
   ```sql
   RESTORE TABLE production.customers TO VERSION AS OF 42;
   ```

#### Prevention Steps
* **Unity Catalog Permissions**: Restrict write, drop, and delete privileges on production tables to service principals and production pipelines.
* **Prevent Accidental Purges**: Maintain a safe `deletedFileRetentionDuration` (e.g., default 7 days) and prohibit manual zero-retention `VACUUM` runs.
* **Shallow Clones**: Require developers to test queries on shallow clones before running updates against production tables.

---

### 71. A streaming job's state keeps growing until it fails. How do you diagnose and fix it?

#### Diagnosis
* Check the **Streaming tab** in the Spark UI. If the **State Rows** metric increases linearly without leveling off, the state store is leaking records.

```
State Rows Count
  ^
  |                                        / (LEAK: Watermark missing or unaligned)
  |                                       /
  |--------------------------------------/   (HEALTHY: Levels off as older rows are evicted)
  +---------------------------------------------> Time
```

#### Root Causes & Fixes
1. **Missing or Loose Watermarks**:
   * *Cause*: Joins or aggregations are missing `.withWatermark()`, or the watermark delay is too large (e.g., 30 days).
   * *Fix*: Add an explicit watermark aligned with actual business latency (e.g., 2–4 hours).
2. **Missing Time Constraints in Stream-Stream Joins**:
   * *Cause*: Joins on streaming DataFrames without time-window bounds force the engine to retain all records indefinitely.
   * *Fix*: Include an explicit time boundary in the join predicate (e.g., `event_b.time BETWEEN event_a.time AND event_a.time + INTERVAL 1 HOUR`).
3. **State Store Implementation**: Switch from the default JVM heap store to the RocksDB state store to offload large states to disk and prevent OOM failures.