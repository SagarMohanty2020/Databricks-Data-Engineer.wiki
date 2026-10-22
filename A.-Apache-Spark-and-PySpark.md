# Apache Spark & PySpark: Comprehensive Technical Q&A Guide

---

## 1. Explain Spark architecture, including the driver, executors, jobs, stages, tasks, and DAG scheduler.

### Answer
Apache Spark operates on a master-worker distributed architecture managed by a Cluster Manager (e.g., YARN, Kubernetes, or Spark Standalone).

```
                      +---------------------------------------+
                      |             DRIVER PROGRAM            |
                      |  +---------------------------------+  |
                      |  | SparkContext / SparkSession     |  |
                      |  | DAGScheduler -> TaskScheduler   |  |
                      +--+----------------+----------------+--+
                                          |
                         Cluster Manager (YARN / K8s)
                                /                   \
                               v                     v
              +-----------------------+   +-----------------------+
              |     EXECUTOR NODE 1   |   |     EXECUTOR NODE 2   |
              |  +--------+ +-------+ |   |  +--------+ +-------+ |
              |  | Task 1 | |Task 2 | |   |  | Task 3 | |Task 4 | |
              |  +--------+ +-------+ |   |  +--------+ +-------+ |
              |  |   Executor Block   |   |  |   Executor Block   |
              |  |   Manager/Memory   |   |  |   Manager/Memory   |
              +-----------------------+   +-----------------------+
```

### Components
*   **Driver**: The master process running the `main()` method. It translates user queries into execution plans, hosts the `SparkSession`, coordinates the `DAGScheduler` and `TaskScheduler`, and tracks task states across executors.
*   **Cluster Manager**: Allocates compute resources (memory, cores) across physical worker nodes.
*   **Executors**: Worker processes that run assigned tasks concurrently over assigned partitions and retain cached data in memory/storage blocks.
*   **Hierarchical Execution Model**:
    *   **Application**: A complete user program submitted to the cluster.
    *   **Job**: Spawned whenever an **action** (e.g., `.count()`, `.write()`) is triggered.
    *   **Stage**: A subset of a Job split across **shuffle boundaries** (wide dependencies). If no shuffle occurs, an entire job can run in a single stage.
    *   **Task**: The smallest unit of execution. One task is scheduled per partition within a stage and sent to a worker thread inside an executor.
    *   **DAG Scheduler**: Converts high-level execution graphs of RDDs/DataFrames into stages based on shuffle boundaries, then submits `TaskSets` to the `TaskScheduler`.

---

## 2. What happens internally when you execute a Spark action on a DataFrame?

### Answer
Spark uses lazy evaluation. When an action is called, execution flows through the Catalyst Optimizer down to cluster task dispatch.

```
DataFrame Transformation Code (df.filter(...).groupBy(...))
                         |
                         v
              [ Catalyst Optimizer ]
    1. Unresolved Logical Plan (AST + Catalog check)
    2. Resolved Logical Plan
    3. Optimized Logical Plan (Pushdowns, Pruning)
    4. Selected Physical Plan (Hash vs Sort-Merge)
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
        Creates TaskSets and schedules tasks onto Executors
                         |
                         v
             [ Executor Execution ]
        Processes partitions -> Accumulates metrics -> Returns result/writes disk
```

### Example Walkthrough
```python
df = spark.read.parquet("s3://bucket/sales/")
filtered = df.filter(df["amount"] > 100)
aggregated = filtered.groupBy("customer_id").sum("amount")

# Action is called here:
aggregated.write.mode("overwrite").parquet("s3://bucket/output/")
```
1. `filter` and `groupBy` build an unresolved logical plan.
2. `write` triggers the action.
3. Catalyst resolves column types, pushes down the filter `amount > 100` into Parquet readers, selects a Hash/Sort Aggregate physical plan, and generates `TaskSets` through the DAG scheduler.

---

## 3. Explain narrow versus wide transformations with examples.

### Answer
*   **Narrow Transformation**: Each input partition contributes to **at most one** output partition. No shuffle over the network is required. Pipelinable within the same stage.
*   **Wide Transformation**: Input partitions contribute to **multiple** output partitions. Data must be repartitioned and exchanged across executors via a **network shuffle**.

```
    NARROW (e.g., map, filter)             WIDE (e.g., groupBy, join)

 Partition 1 ---> Partition 1           Partition 1 ---\ /---> Partition A
                                                        X
 Partition 2 ---> Partition 2           Partition 2 ---/ \---> Partition B
   (No Network Shuffle)                        (Network Shuffle Exchange)
```

### Examples
```python
# Narrow Transformations (Same Stage)
df_narrow = (
    df.filter(df["status"] == "COMPLETED")
      .select("order_id", "customer_id", "total")
      .withColumn("tax", df["total"] * 0.05)
)

# Wide Transformations (Introduces Shuffle / New Stage)
df_wide = df_narrow.groupBy("customer_id").agg({"total": "sum"})
df_repartitioned = df_narrow.repartition(100, "customer_id")
```

---

## 4. How do you identify and resolve data skew in a large Spark join?

### Answer
**Data skew** occurs when data is disproportionately distributed across keys, causing a small subset of partitions (stragglers) to process far more data than others.

```
Normal Partitions:  [ Task 1: 50MB ] [ Task 2: 48MB ] [ Task 3: 52MB ] (Finish in ~5s)
Skewed Partition:   [ Task 4: 2.8GB (Straggler, spills to disk, runs for 15 mins) ]
```

### Identification
*   **Spark UI**: Inspect the **Stages** tab. Look at the **Task Metrics Summary** table: if `Max` duration/shuffle read size is orders of magnitude larger than the `Median` or `75th percentile`, skew exists.
*   Executor out-of-memory errors on a specific task (`java.lang.OutOfMemoryError: Java heap space`).

### Resolutions
1.  **Adaptive Query Execution (AQE) Skew Join Handling**:
    ```python
    spark.conf.set("spark.sql.adaptive.enabled", "true")
    spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
    spark.conf.set("spark.sql.adaptive.skewJoin.skewedPartitionFactor", "5")
    spark.conf.set("spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes", "268435456") # 256MB
    ```
2.  **Salting Technique**: Append a random integer to the skewed join key on the large table and replicate rows across the corresponding keys on the lookup table.

```python
from pyspark.sql import functions as F

SALT_ROUNDS = 4

# Salt the skewed table
large_salted = large_df.withColumn("salt", F.concat(F.col("skewed_key"), F.lit("_"), F.floor(F.rand() * SALT_ROUNDS)))

# Explode the smaller table to match all salt keys
lookup_replicated = lookup_df.withColumn("salt_idx", F.explode(F.array([F.lit(i) for i in range(SALT_ROUNDS)]))) \
                             .withColumn("salt", F.concat(F.col("skewed_key"), F.lit("_"), F.col("salt_idx")))

# Join on the salted composite key
result = large_salted.join(lookup_replicated, on="salt", how="inner").drop("salt", "salt_idx")
```

---

## 5. Compare broadcast hash join, sort-merge join, and shuffle hash join. When would you use each?

| Feature | Broadcast Hash Join (BHJ) | Shuffle Hash Join (SHJ) | Sort-Merge Join (SMJ) |
| :--- | :--- | :--- | :--- |
| **Shuffle Needed?** | No | Yes | Yes |
| **Sort Needed?** | No | No | Yes |
| **Memory Footprint** | Driver/Executor needs memory for small table | Needs memory to build hash table per bucket | Low (Streams sorted records via memory buffers) |
| **Threshold / Trigger** | `spark.sql.autoBroadcastJoinThreshold` (default 10MB) | `spark.sql.join.preferSortMergeJoin = false` | Default for large tables |
| **Handling Skew** | Best choice if one table is small | Vulnerable to OOM on skewed keys | Handles skewed data without memory blowouts, but causes slow stragglers |

```
                       JOIN SELECTION FLOWCHART
                                  |
              Is one table small enough to broadcast?
                     /                         \
                   YES                          NO
                   /                             \
        [ Broadcast Hash Join ]          Is one side significantly
         (No network shuffle)             smaller than the other &
                                          can fit into executor memory?
                                           /                 \
                                         YES                  NO
                                         /                     \
                             [ Shuffle Hash Join ]     [ Sort-Merge Join ]
                                (Memory intensive)      (Disk/Sort stable)
```

### PySpark Usage
```python
# 1. Broadcast Hash Join explicitly
joined_bhj = large_df.join(F.broadcast(small_df), "user_id")

# 2. Sort-Merge Join (Default behavior for large datasets)
spark.conf.set("spark.sql.join.preferSortMergeJoin", "true")
joined_smj = large_df1.join(large_df2, "user_id")
```

---

## 6. What is the difference between repartition and coalesce? How do you choose the partition count?

### Comparison
*   `repartition(n)`: Performs a full network shuffle. Distributes data evenly across all $n$ partitions (round-robin or hash-partitioned). Can increase or decrease the partition count.
*   `coalesce(n)`: Avoids a full shuffle by collapsing existing adjacent partitions into fewer partitions. Can **only decrease** partition count. May cause uneven partition sizes if source partitions are unequal.

```
       COALESCE (P1 + P2 -> Out1)                REPARTITION (Full Shuffle)
 Part 1 \                                      Part 1 ---\ /---> Out 1
         +---> Out 1 (No Shuffle)                         X
 Part 2 /                                      Part 2 ---/ \---> Out 2
 Part 3 -----> Out 2
```

### How to Choose Partition Count
1.  **Rule of thumb**: Keep partition size between **100MB and 200MB** uncompressed in memory.
2.  **Concurrency alignment**: Total partitions should be a multiple of total available executor cores (e.g., $2 \times \text{cores}$ to $4 \times \text{cores}$) to prevent core starvation.
    $$\text{Target Partitions} = \frac{\text{Total Dataset Size (in MB)}}{128\text{ MB}}$$

---

## 7. How do caching and persistence work in Spark? When can caching make performance worse?

### Mechanics
*   `.cache()` calls `.persist(StorageLevel.MEMORY_AND_DISK)`.
*   Data is materialized and retained in the **Storage Memory Pool** upon the first action that processes it.
*   Available Storage Levels: `MEMORY_ONLY`, `MEMORY_ONLY_SER`, `MEMORY_AND_DISK`, `MEMORY_AND_DISK_SER`, `OFF_HEAP`.

### When Caching Harms Performance
1.  **Single-Use DataFrames**: Caching a DataFrame read only once wastes CPU cycles serializing data into memory and evicts active execution memory buffers.
2.  **Cache Eviction Thrashing**: If cached data exceeds available storage memory, Spark evicts blocks using LRU (Least Recently Used), triggering repeated recomputation and disk I/O.
3.  **Preventing Catalyst Optimizations**: Caching freezes the logical plan at the cached node, preventing Catalyst from pushing down filters or column pruning past the cache point.

```python
# Correct pattern: Cache only when reused across multiple downstream branches
cleaned_df = raw_df.filter("active = true").cache()

# Action 1
metric_a = cleaned_df.groupBy("region").count().collect()
# Action 2
metric_b = cleaned_df.groupBy("product_id").sum("sales").collect()

# Always unpersist when finished
cleaned_df.unpersist()
```

---

## 8. Explain lazy evaluation and how it affects query optimization.

### Concept
Transformations (e.g., `select`, `filter`, `join`) are not computed immediately. Instead, Spark registers them into an **Abstract Syntax Tree (AST)** / Directed Acyclic Graph (DAG). Computation is only triggered when an action (e.g., `count`, `collect`, `write`) is invoked.

### Benefits for Query Optimization
Without lazy evaluation, Spark would execute queries step-by-step imperatively, loading unnecessary columns and scanning filtered rows. 

With lazy evaluation, the **Catalyst Optimizer** evaluates the entire execution tree holistically:
1.  **Predicate Pushdown**: Applies filters directly at the storage engine level (Parquet/ORC/JDBC) before reading data into memory.
2.  **Projection Pruning**: Discards unused columns early in the scan pipeline.
3.  **Pipeline Fusion**: Collapses multiple map/filter operations into a single bytecode routine via Whole-Stage Code Generation.

```
Imperative (No Lazy Eval):
  Read 100 cols -> Filter 10M rows to 10k rows -> Select 2 cols

Lazy Evaluation (Optimized by Catalyst):
  Push filter & column selection to file scan -> Read only 2 cols and 10k rows
```

---

## 9. How do you investigate excessive shuffle, spill to disk, and executor out-of-memory errors?

```
                        INVESTIGATING PERFORMANCE DEGRADATION
                                         |
     +-----------------------------------+-----------------------------------+
     |                                   |                                   |
[ Shuffle Spill ]             [ OOM Errors (Executor) ]             [ Shuffle Bottlenecks ]
Look at Stage metrics:         Identify OOM phase:                   Inspect Task metrics:
- Spill (Memory)               - Heap Space:                         - Shuffle Read Size
- Spill (Disk)                   Skew, large batch, or UDF memory    - Shuffle Write Time
Fixes:                         - Container killed by YARN (Overhead):- Shuffle Fetch Wait
* Increase shuffle partitions    Off-heap buffer or non-JVM leak     Fixes:
* Increase spark.executor.memory Fixes:                              * Filter data earlier
* Reduce wide join keys        * Increase overhead ratio             * Use Broadcast Join
                               * Tune spark.memory.fraction          * Avoid high-cardinality groupBy
```

### Actionable Checkpoints
1.  **Spill (Memory) vs Spill (Disk)**:
    *   Occurs when executor execution memory cannot hold intermediate sort/shuffle tables, forcing Spark to spill to local disk.
    *   *Remedy*: Increase `spark.sql.shuffle.partitions` or increase per-executor memory (`spark.executor.memory`).
2.  **Executor OOM (`java.lang.OutOfMemoryError: Java heap space`)**:
    *   *Cause*: Data skew concentrating too much data into a single task, or oversized single rows.
    *   *Remedy*: Enable AQE skew handling, salt join keys, or decrease `spark.sql.files.maxPartitionBytes`.
3.  **Container Killed by YARN (`Exit code 137 / 143: Container killed by YARN for exceeding memory limits`)**:
    *   *Cause*: Non-JVM memory (PySpark Python worker process or native libraries) exceeded `spark.executor.memoryOverhead`.
    *   *Remedy*: Increase overhead:
        ```properties
        spark.executor.memoryOverhead=4096m
        spark.executor.memoryOverheadFactor=0.20
        ```

---

## 10. How do you optimize a PySpark job processing several terabytes of data?

### Strategy Checklist
1.  **File Format and Layout**:
    *   Store data in columnar formats (**Parquet** or **ORC**) with snappy/zstd compression.
    *   Partition datasets on disk using moderate-cardinality keys (e.g., `year/month/day`). Avoid over-partitioning into thousands of tiny subdirectories.
2.  **Eliminate Small Files**:
    *   Target output file sizes of **128MB to 512MB**.
    *   Merge small files using `.coalesce()` or `spark.sql.files.maxRecordsPerFile`.
3.  **Shuffle Optimization**:
    *   Set partition count to support data volume:
        ```python
        # e.g., 5TB data / 128MB per partition ≈ 40,000 partitions
        spark.conf.set("spark.sql.shuffle.partitions", "40000")
        ```
    *   Enable compression for shuffle files:
        ```properties
        spark.shuffle.compress=true
        spark.shuffle.spill.compress=true
        ```
4.  **Avoid PySpark Python Worker Overhead**:
    *   Avoid using vanilla Python UDFs. Rely exclusively on `pyspark.sql.functions` or Pandas UDFs (Arrow-accelerated).
5.  **Cluster Resource Allocation**:
    *   Avoid monolithic executors (e.g., 32 cores per executor cause excessive garbage collection pauses). 
    *   Recommended executor profile: **4 to 5 CPU cores** and **20GB to 30GB RAM** per executor.

---

## 11. What are Spark Adaptive Query Execution (AQE) and Dynamic Partition Pruning (DPP)?

### Adaptive Query Execution (AQE)
AQE re-optimizes physical query plans **at runtime** based on statistics gathered at the completion of intermediate shuffle stages.

```
Stage 1 Finished ---> Inspect Runtime Shuffle Statistics
                            |
           +----------------+----------------+
           |                                 |
Dynamically coalesce small       Dynamically switch SMJ       Dynamically split
shuffle partitions (< 64MB)       to Broadcast Hash Join       skewed partitions
```

*Configuration:*
```python
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
```

### Dynamic Partition Pruning (DPP)
Used in star-schema queries where a partitioned Fact table joins a small filtered Dimension table. DPP determines the relevant partition keys from the Dimension table at runtime and passes them directly to the Fact table scan, bypassing the read of unused partitions.

```
Dimension Table Filter (date.year = 2026)
         |
         v (Dynamic Subquery Broadcast)
Fact Table Scan: Reads ONLY partitions matching '2026' (Skips other years on disk)
```

---

## 12. How do Python UDFs compare with built-in Spark SQL functions and pandas UDFs?

```
1. Built-in Spark SQL Function:
   JVM Executor Memory ------> Runs native optimized Tungsten Bytecode (Fastest)

2. Pandas UDF (Arrow-based):
   JVM Memory ---[Apache Arrow Zero-Copy/Batch Serialization]---> Python Worker (Vectorized)

3. Vanilla Python UDF:
   JVM Memory ---[Row-by-Row Pickle Serializer]---> Socket ---> Python Worker (Slowest)
```

| Type | Execution Engine | Serialization Cost | Vectorization |
| :--- | :--- | :--- | :--- |
| **Built-in Functions** | JVM (Tungsten) | Zero (Runs directly inside JVM) | Yes (Whole-stage codegen) |
| **Pandas UDF (Vectorized)** | Python Worker (PyArrow) | Low (Batched columnar Arrow arrays) | Yes (Runs Pandas/NumPy SIMD) |
| **Vanilla Python UDF** | Python Worker | Extreme (Row-by-row pickle over sockets) | No |

### Implementation Example
```python
from pyspark.sql.functions import col, pandas_udf
import pandas as pd

# Slow Vanilla UDF: DO NOT USE ON TERABYTE SCALE
# @udf(returnType=DoubleType())

# Optimized Pandas Vectorized UDF
@pandas_udf("double")
def vectorized_discount(price: pd.Series, discount_rate: pd.Series) -> pd.Series:
    return price * (1.0 - discount_rate)

df.withColumn("discounted_price", vectorized_discount(col("price"), col("discount")))
```

---

## 13. Explain the Catalyst optimizer and the Tungsten execution engine.

### Catalyst Optimizer
Catalyst translates a declarative query into optimized executable Java bytecode across four distinct phases:

```
[ SQL Query / DataFrame ]
           |
           v
   1. Analysis -------------> Catalog (Resolves tables, attributes, data types)
           |
           v
   2. Logical Optimization -> Rule-based optimizations: Predicate pushdown,
           |                  Projection pruning, Boolean expression simplification
           v
   3. Physical Planning ----> Cost-Based Model (CBO) creates multiple physical plans;
           |                  selects lowest-cost option (e.g., Hash vs Sort-Merge)
           v
   4. Code Generation ------> Produces optimized Java bytecode for execution
```

### Tungsten Execution Engine
Tungsten manages CPU and memory efficiency at the lowest level:
1.  **Off-Heap Memory Management**: Bypasses JVM garbage collection by managing binary data structures directly in native memory buffers (`sun.misc.Unsafe`), eliminating Java object overhead.
2.  **Cache-Aware Computation**: Designs algorithms (e.g., RadixSort) and memory layouts that fit inside L1/L2/L3 CPU caches.
3.  **Whole-Stage Code Generation**: Collapses operations spanning entire physical plans into a single clean Java loop, eliminating virtual function calls and leveraging CPU registers.

---

## 14. How do you read the output of `df.explain("formatted")` and the Spark UI to find bottlenecks?

### Reading `df.explain("formatted")`
```python
df.filter(df["age"] > 21).join(dept_df, "dept_id").explain("formatted")
```
The output splits into:
*   **Physical Plan Operators**: Annotated with operator IDs (e.g., `(1) Scan parquet`, `(2) Filter`, `(3) Project`, `(4) Exchange`, `(5) SortMergeJoin`).
*   **Subsections**:
    *   `PushedFilters`: Indicates if filters reached storage engine level (e.g., `[GreaterThan(age, 21)]`).
    *   `ReadSchema`: Confirms column pruning is active.
    *   `Exchange`: Marks shuffle boundaries (`hashpartitioning(...)`).

### Diagnosing via Spark UI
```
Spark UI Tabs
 |
 +--> SQL / Dataframe Tab:
 |      - Look at the generated query graph.
 |      - Inspect scan rows vs output rows.
 |      - Check for fallback to inefficient physical operators.
 |
 +--> Stages Tab:
 |      - Check Duration and Task Timeline.
 |      - Inspect Shuffle Read / Write sizes.
 |      - Compare 75th percentile vs Max task duration to detect Skew.
 |
 +--> Executors Tab:
        - Check GC Time: If GC time > 10% of Task Time, tune heap/partitions.
        - Check Disk Spill / Memory Spill columns.
```

---

## 15. Explain Spark's unified memory management: execution vs storage memory, on-heap vs off-heap, and `spark.memory.fraction`.

### Memory Layout
Each Spark Executor JVM divides its heap into dedicated functional pools:

```
+----------------------------------------------------------------------------+
|                         TOTAL EXECUTOR MEMORY                              |
|                                                                            |
|  +--------------------+-------------------------------------------------+  |
|  | Reserved Memory    | Spark Memory Pool                               |  |
|  | (300 MB fixed)     | (JVM Heap - 300MB) * spark.memory.fraction      |  |
|  +--------------------+-----------------------+-------------------------+  |
|  | User Memory        | Execution Memory      | Storage Memory          |  |
|  | (Metadata, UDFs,   | (Shuffles, joins,     | (Cached RDD/DataFrames, |  |
|  | data structures)   | aggregations, sorts)  | broadcast variables)    |  |
|  | [1 - fraction]     |                       |                         |  |
|  |                    | <---- DYNAMIC EVICTION BOUNDARY ---->           |  |
|  +--------------------+-------------------------------------------------+  |
+----------------------------------------------------------------------------+
```

### Key Rules
*   **Unified Eviction Boundary**: Execution and Storage share a dynamic pool (`spark.memory.fraction`, default 0.6):
    *   If Storage needs space and Execution is not using it, Storage can borrow from Execution.
    *   If Execution needs space, it can **forcibly evict** borrowed Storage data to disk.
    *   Storage **cannot** evict active Execution memory.
*   **Off-Heap Memory** (`spark.memory.offHeap.enabled = true`):
    *   Allocated outside the JVM heap directly via Tungsten native calls.
    *   Eliminates Garbage Collection pauses; ideal for multi-gigabyte shuffle and sort buffers.

---

## 16. What is RocksDB state store, and which workloads benefit most from it?

### Concept
In Structured Streaming, stateful operations (`mapGroupsWithState`, streaming aggregations, stream-stream joins) require preserving intermediate state across micro-batches.

By default, Spark uses an **In-Memory HDFS-backed StateStore**, which holds all states as Java objects in executor JVM memory. This causes OOM errors and GC pauses as state sizes scale past hundreds of gigabytes.

**RocksDB StateStoreProvider** stores state keys and values inside an embedded native C++ key-value engine written directly to local disk/SSD, keeping only a cache in memory.

```
Default HDFS StateStore:
   All State Objects -> Executor JVM Heap -> Huge GC Pauses & OOMs

RocksDB StateStore:
   Hot State -> RocksDB Native Memory Cache
   Cold State -> Local SSD / NVMe (Spill resistant)
   Checkpoint -> Asynchronously committed to cloud storage (S3/GCS/HDFS)
```

### Best Use Cases
*   Long-running Structured Streaming jobs with **arbitrary stateful operations**.
*   Workloads tracking hundreds of millions of keys across wide watermarks (e.g., 7-day sessionization).
*   Workloads where predictable latency and GC stability are preferred over maximum micro-batch throughput.

```python
# Enable RocksDB State Store in PySpark
spark.conf.set(
    "spark.sql.streaming.stateStore.providerClass",
    "org.apache.spark.sql.execution.streaming.state.RocksDBStateStoreProvider"
)
```

---

## 17. How do `spark.sql.shuffle.partitions`, `maxPartitionBytes`, and dynamic allocation influence parallelism?

```
               INPUT STAGE (Reading Data)
               Governed by: spark.sql.files.maxPartitionBytes
               Split Size = Min(maxPartitionBytes, TotalBytes / Cores)
                                    |
                                    v
                     [ Dynamic Resource Allocation ]
        Requests executors from cluster as tasks queue up (minExecutors -> maxExecutors)
                                    |
                                    v
               SHUFFLE STAGE (Join, GroupBy)
               Governed by: spark.sql.shuffle.partitions (Static: default 200)
                            OR AQE runtime coalescing
```

### Tuning Roles
1.  **`spark.sql.files.maxPartitionBytes` (Default: 128MB)**:
    *   Controls the partition size when reading from file sources. Smaller values create more input partitions and higher initial parallelism; larger values prevent small-task overhead.
2.  **`spark.sql.shuffle.partitions` (Default: 200)**:
    *   Determines the partition count created for wide shuffle operations (`groupBy`, `join`). 
    *   200 is typically too high for small workloads (generating tiny files) and too low for multi-terabyte jobs (causing spill to disk and OOMs).
3.  **Dynamic Resource Allocation**:
    *   Dynamically requests or releases cluster executor instances based on pending task queue backlogs:
        ```properties
        spark.dynamicAllocation.enabled=true
        spark.dynamicAllocation.minExecutors=5
        spark.dynamicAllocation.maxExecutors=100
        spark.dynamicAllocation.executorIdleTimeout=60s
        ```

---

## 18. How do window functions behave at scale, and how do you avoid single-partition windows?

### Behavior at Scale
Spark window functions execute across logical windows defined by `Window.partitionBy(...)`.

```python
from pyspark.sql import Window
import pyspark.sql.functions as F

# Safe: Shuffles data across keys into distinct distributed partitions
good_window = Window.partitionBy("department_id").orderBy("salary")
df.withColumn("rank", F.rank().over(good_window))
```

### The Anti-Pattern: Single-Partition Window
Omitting the `partitionBy` clause forces Spark to transfer **the entire dataset across the network into a single executor partition**.

```python
# ANTI-PATTERN: DANGEROUS AT SCALE
bad_window = Window.orderBy("transaction_timestamp")
df.withColumn("global_seq", F.row_number().over(bad_window))
```

```
[ Executor 1 ] \
[ Executor 2 ] ---> ALL ROWS SHUFFLED TO ---> [ SINGLE EXECUTOR ] (OOM / Catastrophic Bottleneck)
[ Executor 3 ] /
```

### Solutions to Avoid Single-Partition Windows
1.  **Two-Phase Distributed Ranking (Salting/Bucketing)**:
    *   Partition data into $N$ buckets, calculate local ranks, compute offset prefixes, and merge.
2.  **Use `monotonically_increasing_id()`**:
    *   If you only need unique monotonic IDs (not strictly continuous row numbers), use `F.monotonically_increasing_id()`, which runs in parallel across all partitions without any data shuffling:
        ```python
        df_with_id = df.withColumn("unique_id", F.monotonically_increasing_id())
        ```