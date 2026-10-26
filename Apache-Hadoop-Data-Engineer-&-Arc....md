# Apache Hadoop Data Engineer & Architect (10+ Years Experience) — Master Technical Q&A Guide

## 1. Hadoop Architecture & Core Concepts

### Explain the end-to-end architecture of Apache Hadoop.
Apache Hadoop is a distributed compute and storage ecosystem designed to process petabytes of unstructured and structured data on commodity hardware.

```
+---------------------------------------------------------------------------------------------------+
| APPLICATION / PROCESSING LAYER                                                                    |
|  [ Apache Spark ]      [ MapReduce ]      [ Apache Hive / Tez ]      [ Apache Flink ]            |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
| YARN RESOURCE MANAGEMENT LAYER                                                                    |
|  - Active ResourceManager (Scheduler, ApplicationsManager) <---> ZooKeeper Failover               |
|  - NodeManagers (Per-node daemons: Container execution, cgroups, NM heartbeats)                   |
|  - ApplicationMaster (Per-application coordinator: Container negotiation, fault recovery)        |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
| HDFS DISTRIBUTED STORAGE LAYER                                                                    |
|  - Active NameNode (RAM metadata, RPC, edits write) <====> Standby NameNode (Checkpointing)      |
|  - JournalNode Quorum (QJM: EditLog consensus)      <====> ZooKeeper / ZKFC (Automated HA failover) |
|  - DataNodes (Block placement, local disk writes, checksums, block reports)                       |
+---------------------------------------------------------------------------------------------------+
```

---

### What are the responsibilities of the NameNode, DataNode, ResourceManager, and NodeManager?
* **NameNode (NN)**: Master node for HDFS. Maintains directory trees and mapping of file blocks to DataNodes in-memory (RAM). Appends mutation logs to `EditLog`. Exposes RPC interfaces for client namespace queries.
* **DataNode (DN)**: Worker node for storage. Stores raw 128 MB/256 MB block files (`blk_<id>`) and checksum metadata files (`blk_<id>.meta`) on local disks. Sends heartbeats (every 3s) and periodic Block Reports (every 6 hours) to the NameNode.
* **ResourceManager (RM)**: Master daemon of YARN. Contains the **ResourceScheduler** (Capacity or Fair Scheduler for allocation of CPU and memory) and the **ApplicationsManager** (manages application lifecycles, retrying AM failures).
* **NodeManager (NM)**: Worker daemon of YARN. Manages local compute containers, monitors per-process resource limits (RSS memory and vcores via Linux `cgroups`), reports node health, and operates auxiliary services (e.g., ShuffleHandler).

---

### Explain the difference between Hadoop 1.x, Hadoop 2.x, and Hadoop 3.x.

| Architectural Dimension | Hadoop 1.x | Hadoop 2.x | Hadoop 3.x |
| :--- | :--- | :--- | :--- |
| **Compute Orchestration** | Classic MapReduce (JobTracker & TaskTracker) | YARN (ResourceManager & NodeManagers) | YARN with container resizing, GPU support, opportunistic containers |
| **Compute Diversity** | MapReduce only | Multi-engine: MapReduce, Spark, Tez, Flink | Docker containers inside YARN, Spark, Native Flink |
| **HDFS Availability** | Single NameNode (Single Point of Failure) | Active/Standby NameNode with QJM | Multiple Standby NameNodes ($2+$ standbys supported) |
| **HDFS Storage Efficiency**| 3x Replication factor ($200\%$ storage overhead) | 3x Replication factor ($200\%$ overhead) | **Erasure Coding (RS 6-3, RS 10-4)**: Reduces overhead to $50\%$ |
| **Default Block Size** | 64 MB | 128 MB | 128 MB or 256 MB |
| **JDK Support** | Java 6 / 7 | Java 7 / 8 | Java 8 / 11 |

---

### What happens internally when a client reads a file from HDFS?

```
Client App                   NameNode                       DataNode (Closest)
    |                           |                                   |
    |-- 1. getBlockLocations() ->|                                   |
    |<- 2. LocatedBlocks -------| (Sorted by rack-distance topology)|
    |                                                               |
    |-- 3. FSDataInputStream.read() ------------------------------->|
    |                                   (Streaming via TCP/50010)   |
    |<- 4. Checksum verify (512 bytes) -----------------------------|
    |                                                               |
    |-- 5. Next Block read (Failover to Replica 2 if socket drops) ->|
```

1. Client opens file via `FileSystem.open()`, initializing `DFSClient` and `DFSInputStream`.
2. Client sends an RPC `getBlockLocations(path, offset, length)` to the Active NameNode.
3. NameNode checks client Kerberos ticket, verifies Ranger POSIX permissions, and returns `LocatedBlocks` (Block IDs along with DataNode list sorted by network topology/rack distance).
4. `DFSInputStream` connects directly to the nearest DataNode hosting the first block over TCP port `50010`.
5. Data is streamed in 64 KB chunks along with 512-byte verification checksums. If a DataNode throws a connection drop or checksum error, the client transparently fails over to replica 2 and reports the bad block to the NameNode.
6. Once the block boundary is crossed, the stream closes the socket and opens a stream to the DataNode hosting the next block.

---

### Explain the HDFS write pipeline and packet acknowledgment mechanism.

```
Client                  DataNode A (Local Rack)       DataNode B (Same Rack)       DataNode C (Remote Rack)
  |                              |                             |                             |
  |-- 1. Create File RPC ------->| (NameNode reserves lease)   |                             |
  |-- 2. Pipeline Setup -------->|------ 2. Pipeline --------->|------ 2. Pipeline --------->|
  |<- 3. Pipeline Ack Ready -----|<----- 3. Pipeline Ack ------|<----- 3. Pipeline Ack -----|
  |                              |                             |                             |
  |-- 4. Send Packet (64 KB) --->|-- 4. Forward Packet ------->|-- 4. Forward Packet ------->|
  |                              | (Writes to local disk OS)   | (Writes to local disk OS)   | (Flushes to disk)
  |                              |                             |                             |
  |<- 5. Packet Ack (AckQueue) --|<----- 5. Packet Ack --------|<----- 5. Packet Ack --------|
```

1. Client calls `DistributedFileSystem.create()`. NameNode verifies permissions, allocates a namespace entry, and locks a client lease.
2. Client requests an empty block allocation: NameNode returns a pipeline target of 3 DataNodes based on the Rack Awareness policy.
3. Client streams data into an internal buffer split into 64 KB **Packets** (each composed of 512-byte chunks + checksums). Packets enter `dataQueue`.
4. Packets are streamed to DataNode A, which buffers the packet, flushes it downstream to DataNode B, which flushes to DataNode C.
5. Packets shift from `dataQueue` to `ackQueue`. Once DataNode C acknowledges the packet, DataNode B acknowledges, and DataNode A returns the final ACK back to the client. The packet is then safely discarded from `ackQueue`.
6. Client calls `.close()`. NameNode waits for minimum block commit conditions (`dfs.namenode.replication.min=1`) before finalizing the file.

---

### What is rack awareness, and how does Hadoop use it for data placement?
Rack Awareness maps DataNode IP addresses to physical rack locations using a script or Java class (`net.topology.script.file.name`).
* **Topology Distance Calculation**:
  * Distance between processes on the same node = 0.
  * Distance between nodes on the same rack = 2.
  * Distance between nodes on different racks in the same data center = 4.
* **Default 3x Block Placement Policy**:
  * **Replica 1**: Written to the local node running the client; if the client is external to the cluster, a DataNode on a random rack with available capacity is chosen.
  * **Replica 2**: Placed on a different rack than Replica 1 (protects against total rack failure: TOR switch or power cut).
  * **Replica 3**: Placed on the same rack as Replica 2, but on a different physical DataNode (minimizes inter-rack core-switch bandwidth saturation for cross-node replication).

---

### How does Hadoop achieve fault tolerance and high availability?
* **Storage Fault Tolerance**: Continuous heartbeats (DataNode to NameNode). If missing for 10 minutes (`heartbeat.recheck.interval`), the node is marked dead. The NameNode inspects affected blocks and schedules background replication to bring remaining copies back up to the target replication factor.
* **Compute Fault Tolerance**: If a node fails, NodeManager heartbeats cease. The ResourceManager reschedules tasks on alternate nodes. If an `ApplicationMaster` crashes, YARN restarts it in a new container (up to `yarn.resourcemanager.am.max-attempts`).
* **Service High Availability**: Active/Standby NameNodes synchronized via Quorum Journal Manager (QJM) and automated by ZooKeeper Failover Controllers (ZKFC) ensure seamless zero-downtime storage master failover.

---

### Explain Active and Standby NameNodes.
* **Active NameNode**: Serves all client RPC read/write requests. Writes mutation records synchronously to a majority of JournalNodes.
* **Standby NameNode**: Read-only mirror. Continuously tails edit logs from the JournalNodes and applies them to its local in-memory namespace to maintain parity. It acts as the checkpoint engine: reads `fsimage`, merges incoming tail edits, writes a fresh `fsimage.ckpt`, and uploads it back to the Active NameNode.

---

### What is the role of JournalNodes and ZooKeeper in NameNode high availability?

```
+-------------------------------------------------------------+
| ZooKeeper Ensemble (3 or 5 Nodes)                           |
|  - Ephemeral Lock: `/hadoop-ha/<nameservice>/ActiveBreadCrumb|
+-------------------------------------------------------------+
               ^                               ^
      Watches  |                      Watches  |
   +-----------+-------+               +-------+-----------+
   |   ZKFC Daemon     |               |   ZKFC Daemon     |
   | (Local to NN 1)   |               | (Local to NN 2)   |
   +-------------------+               +-------------------+
             | Health Check RPC                  | Health Check RPC
             v                                   v
   +-------------------+               +-------------------+
   |  Active NameNode  |               |  Standby NameNode |
   +-------------------+               +-------------------+
             |                                   ^
             | Write Edits (Quorum >= 2)         | Tail Edits
             v                                   |
   +-------------------------------------------------------+
   | JournalNode 1   |   JournalNode 2   |  JournalNode 3  |
   +-------------------------------------------------------+
```

* **JournalNodes (QJM)**: A lightweight daemon running on an odd quorum of nodes (typically 3 or 5). For every edit logged by the Active NameNode, a majority ($Q = \lfloor N/2 \rfloor + 1$) must acknowledge the write before returning success. This eliminates split-brain metadata divergence.
* **ZooKeeper**: Maintains an ephemeral lock node in ZK (`ActiveStandbyElector`). The first NameNode whose ZKFC creates this znode becomes Active.
* **ZKFC (ZooKeeper Failover Controller)**: Runs alongside each NameNode:
  1. Periodically pings its local NameNode via health-check RPCs.
  2. If the Active NameNode fails health checks, ZKFC drops its ZooKeeper session, releasing the ephemeral znode lock.
  3. The Standby NameNode's ZKFC detects the loss via ZooKeeper watch, triggers fencing on the old Active (via SSH or RPC), and transitions its local NameNode to Active.

---

### How does HDFS handle DataNode failure?
1. **Heartbeat Expiration**: DataNodes transmit heartbeats every 3 seconds. If no heartbeat arrives for $2 \times \text{heartbeat.recheck.interval} + 10 \times \text{dfs.heartbeat.interval}$ (defaulting to $\approx 10.5$ minutes), the NameNode declares the DataNode dead.
2. **Namespace Scan**: The NameNode scans the dead node's block list against the in-memory metadata index.
3. **Replication Queueing**: Blocks whose replication counts dip below target ($3$) enter the `UnderReplicatedBlocks` priority queue.
4. **Peer Reconstruction**: NameNode schedules background replication tasks across healthy DataNodes: DataNode B reads its local replica and writes a new copy over the network to DataNode D. DataNode status never impacts existing clients reading from surviving nodes.

---

### What is the difference between federation and high availability in HDFS?
* **High Availability (HA)**: Provides **resilience and uptime** for a *single* namespace. Uses Active/Standby NameNodes with shared JournalNodes. Limits total cluster objects to whatever fits into the Active NameNode's RAM.
* **HDFS Federation**: Provides **horizontal scalability** by partitioning the namespace across *multiple independent NameNodes* (e.g., `nn1` serves `/user`, `nn2` serves `/analytics`).
  * All NameNodes share a common pool of DataNodes (**Block Pool**).
  * DataNode block reports are segmented per Block Pool ID (`BP-xxxx`).
  * Addressed at the client level via ViewFS (`viewfs://`) or Router-Based Federation (RBF).

---

### Explain block replication versus erasure coding.

| Metric | 3x Block Replication | Erasure Coding (e.g., Reed-Solomon RS-6-3) |
| :--- | :--- | :--- |
| **Storage Overhead** | **$200\%$** (1 GB data requires 3 GB disk) | **$50\%$** (6 data blocks + 3 parity blocks = $1.5\times$) |
| **Network Cost** | Normal TCP copy during ingest | Intensive network parity calculation and distribution |
| **Recovery Cost** | Low: Simple block copy from surviving peer | High: Must read 6 remaining blocks and recalculate via CPU |
| **I/O Profile** | Optimized for small, sequential, or random streaming | Optimized for cold/warm large analytical files ($>1\text{ GB}$) |
| **HDFS Support** | Hadoop 1.x, 2.x, 3.x | Hadoop 3.x+ only |

---

### What are small files in Hadoop, and why are they problematic?
* **Definition**: Any file significantly smaller than the HDFS block size (e.g., $<128\text{ MB}$, often kilobytes).
* **NameNode RAM Exhaustion**: Every inode, directory, and block consumes $\approx 150$ bytes of JVM heap memory on the NameNode. 100 million 1 KB files consume the same NameNode RAM ($\approx 30\text{ GB}$) as 100 million 128 MB blocks ($12.8\text{ PB}$ of real data), exhausting NameNode memory before storage is full.
* **YARN Container Explosion**: MapReduce and older Spark configurations spawn one mapper task per HDFS split/block. Millions of small files create millions of short-lived JVM tasks, spending more time in JVM startup and YARN scheduling than processing data.

---

### How would you design a Hadoop cluster for petabyte-scale data?
1. **NameNode Sizing**: Dedicated dual-socket enterprise nodes with $512\text{ GB}$ to $1\text{ TB}$ ECC RAM, Optane NVMe for edit logs, and isolated redundant 25 GbE network interfaces.
2. **HDFS Storage Layout**:
   * Storage: Density-optimized storage workers with JBOD arrays (e.g., $24 \times 16\text{ TB}$ SATA drives per chassis).
   * Tiering: Implement HDFS Heterogeneous Storage Policies (`DISK`, `SSD`, `ARCHIVE`). Use Reed-Solomon Erasure Coding (RS 6-3 or RS 10-4) for historical datasets older than 30 days.
3. **Namespace Scaling**: Implement **Router-Based Federation (RBF)** to shard namespaces cleanly without requiring clients to manage hardcoded ViewFS mount tables.
4. **YARN Scheduling**: Configure Capacity Scheduler with hierarchical queues, preemption enabled, node labels separating memory-intensive Spark workloads from I/O-intensive ingestion jobs, and Linux `cgroups` CPU/memory limits.

---

### What are the major limitations of Hadoop, and how would you address them?
1. **Single Namespace In-Memory Bottleneck**: NameNode RAM limits total cluster objects.
   * *Mitigation*: Router-Based Federation, ViewFS, larger JVM GC architectures (G1GC/ZGC), archiving small files via HAR or SequenceFiles.
2. **High Latency / Batch Orientation**: Not built for sub-second, interactive ACID transactions.
   * *Mitigation*: Modern open table formats (Apache Iceberg / Delta Lake) sitting on object storage, or serving via Apache HBase / ClickHouse.
3. **POSIX Incompatibility & Storage Coupling**: Classic Hadoop tightly couples compute with on-node storage.
   * *Mitigation*: Modernize by decoupling compute (stateless Kubernetes/YARN Spark engines) from object storage layers (Ceph, MinIO, or cloud object stores like S3/ADLS Gen2).

---

## 2. HDFS — Advanced Interview Questions

### Explain HDFS block placement and replication policies.
HDFS implements rack awareness via an external resolution mechanism. The standard policy places 3 replicas as follows:
$$\text{Topology: } D(N_1, N_2) = \text{node distance}$$
* **Replica 1**: Written locally on the node executing the write request.
* **Replica 2**: Placed on a remote rack chosen at random.
* **Replica 3**: Placed on a different node within the *same* remote rack as Replica 2.
* **Subsequent Replicas ($N > 3$)**: Distributed randomly across the cluster while ensuring no single rack hosts more than $\lceil \text{replicas} / \text{racks} \rceil$ copies.

---

### How do you troubleshoot a NameNode running out of heap memory?
1. **Heap Dump & Allocation Inspection**: Run `jmap -histo:live <pid>` or analyze a core dump with Eclipse Memory Analyzer (MAT). Look for top object retainers: `INodeFile`, `BlockInfoContiguous`, and `DirectoryWithQuotaFeature`.
2. **Identify Namespace Offenders**: Execute an offline fsimage parse using the HDFS Offline Image Viewer (OIV):
   ```bash
   hdfs oiv -i fsimage_0000000000012345678 -o fsimage.csv -p Delimited
   ```
   Query the resulting CSV via DuckDB/Spark to locate users or directories producing millions of tiny files.
3. **Immediate Remediation**:
   * Scale NameNode JVM max heap (`-Xms`, `-Xmx`) in `hadoop-env.sh`.
   * Enable Garbage-First Garbage Collector (G1GC):
     ```bash
     -XX:+UseG1GC -XX:InitiatingHeapOccupancyPercent=45 -XX:G1ReservePercent=15 -XX:MaxGCPauseMillis=200
     ```
   * Enforce namespace directory quotas (`hdfs dfsadmin -setQuota <max_files> <path>`).

---

### What happens when a DataNode becomes unavailable during a write operation?
1. **Pipeline Freezing**: The client pipeline pauses immediately; remaining unacknowledged packets are retained in the client's `ackQueue`.
2. **Pipeline Reconfiguration**:
   * The client contacts the NameNode to update the block metadata.
   * The failed DataNode is removed from the active pipeline.
   * The remaining healthy DataNodes are assigned a new generation timestamp for the block (`GenerationStamp`), invalidating any partially written fragments on the failed node.
3. **Write Resumption**:
   * The pipeline resumes streaming over the surviving DataNodes (e.g., across 2 nodes instead of 3).
4. **Post-Commit Asynchronous Replication**:
   * When the client invokes `.close()`, the NameNode marks the block as under-replicated ($2/3$) and triggers a background replication task to re-establish the target replication factor on an alternate node.

---

### Explain safe mode and the conditions under which the NameNode exits it.
Safe Mode is an HDFS state where the NameNode is read-only. It does not replicate or delete blocks.
* **Startup Sequence**:
  1. NameNode loads `fsimage` into RAM and replays unapplied `EditLog` records.
  2. DataNodes check in, sending **Block Reports** that list their locally stored blocks.
* **Exit Thresholds**:
  * **Block Threshold**: $\frac{\text{Reported Blocks}}{\text{Total Blocks}} \ge \text{dfs.namenode.safemode.threshold-pct}$ (default: $0.999$, or $99.9\%$).
  * **Minimum Replicas**: Each reported block must meet `dfs.namenode.replication.min` (default: $1$).
  * **DataNode Quorum**: Active DataNodes must reach `dfs.namenode.safemode.min.datanodes` (default: $0$ or $1$).
  * **Grace Period**: Once thresholds are satisfied, the NameNode waits `dfs.namenode.safemode.extension` (default: 30 seconds) before opening writes to clients.

---

### What are FsImage and EditLogs?
* **FsImage**: A point-in-time serialized snapshot of the entire HDFS directory tree, file inodes, ownership, permissions, and block-list mappings. It does **not** persist physical DataNode block locations; block locations are reconstructed dynamically via DataNode block reports at startup.
* **EditLog**: An append-only binary transaction log recording every state change (e.g., file creation, directory renaming, replication changes) committed to the namespace since the last `fsimage` checkpoint.

---

### How do checkpointing and Secondary NameNode work?
The **Secondary NameNode** is not an active failover replica; it is an offline checkpoint coordinator:

```
Active NameNode                                Secondary NameNode
     |                                                 |
     |-- 1. Roll EditLog (starts new editlog_X) ------>|
     |-- 2. Download latest FsImage + EditLogs ------->|
     |                                                 | (Loads FsImage into RAM,
     |                                                 |  applies uncommitted edits,
     |                                                 |  creates new FsImage.ckpt)
     |                                                 |
     |<- 3. Upload fresh merged FsImage.ckpt ----------|
     |                                                 |
     | (Swaps FsImage, purges historical EditLogs)     |
```

*Trigger Conditions*: Checked every `dfs.namenode.checkpoint.period` (default 3600 seconds) or when edits reach `dfs.namenode.checkpoint.txns` (default 1,000,000 transactions).

---

### Why is the Secondary NameNode not a hot standby?
The Secondary NameNode does not participate in active client operations, does not maintain real-time DataNode heartbeats, and does not have an active block map. Its internal state is stale by up to an hour of unmerged edits. Promoting it requires manual intervention, manual editlog stitching, and re-registering DataNode block reports, which entails downtime.

---

### How would you recover from NameNode metadata corruption?
1. **Primary Failover**: If operating HA, initiate failover to the healthy Standby:
   ```bash
   hdfs haadmin -transitionToActive --forcemanual nn2
   ```
2. **Restore from Last Safe Checkpoint**: If both NameNodes are corrupted, locate the latest checkpointed `fsimage` on the JournalNodes or Standby backup directories:
   ```bash
   hdfs namenode -importCheckpoint
   ```
3. **Salvage Orphaned Data**: As a last resort, run NameNode metadata salvage mode:
   ```bash
   hdfs namenode -recover
   ```
4. **Clean Residual Inconsistencies**: Once booted, evaluate the filesystem integrity and clear corrupt blocks:
   ```bash
   hdfs fsck / -delete
   ```

---

### What is HDFS balancer, and when would you run it?
* **Purpose**: Redistributes blocks across DataNodes so that disk utilization differences between nodes fall within a designated threshold.
* **Execution Strategy**:
  ```bash
  # Balance cluster within a 5% disk utilization variance, throttled to 50MB/s per DataNode
  hdfs dfsadmin -setBalancerBandwidth 52428800
  hdfs balancer -threshold 5
  ```
* **Production Timing**: Run during low-traffic maintenance windows. Unthrottled balancing can saturate intra-rack TOR switches and degrade running ETL jobs.

---

### How do you diagnose under-replicated and over-replicated blocks?
```bash
# 1. Systemwide Health Check
hdfs fsck / -list-corrupt-file-blocks

# 2. Extract block replication states
hdfs fsck / | grep -E "Under-replicated|Over-replicated|Mis-replicated"
```
* **Under-Replicated**: DataNode failures, sudden volume unmounts, or nodes undergoing decommissioning. The NameNode automatically schedules background re-replication.
* **Over-Replicated**: Occurs when a dead DataNode recovers and rejoins the cluster, or when an administrator decreases the replication factor. The NameNode drops duplicate blocks and issues asynchronous delete commands via DataNode heartbeats.

---

### What is speculative execution, and can it affect HDFS operations?
* **Mechanism**: If a task (Map or Reduce) runs significantly slower than the median task duration in a stage due to slow hardware or disk degradation, YARN launches an identical duplicate "speculative" task on a different node. Whichever task finishes first commits its output; the slower task is killed.
* **HDFS Impact**: Multiple writers racing to emit output can cause transient storage spikes and commit collisions. Compute frameworks (MapReduce/Spark) resolve this via `FileOutputCommitter` (Task side-effect directories commit atomically via metadata rename). It should be **disabled** for non-idempotent sinks, streaming appends, and direct database outputs.

---

### How do you manage millions of small files in HDFS?
1. **Compaction Utilities**: Run regular MapReduce/Spark merge jobs to rewrite historical small files into 128 MB or 256 MB Snappy-compressed Parquet/ORC tables.
2. **Hadoop Archives (HAR)**: Bundle small files into logical virtual filesystems, reducing NameNode metadata footprint down to a single master file entry:
   ```bash
   hadoop archive -archiveName data.har -p /raw/2026/01 /user/archive/
   ```
3. **Format Migration**: Ingest via containerized formats such as SequenceFiles, Avro data files, or modern table formats (Apache Iceberg / Delta Lake) that handle compaction and write grouping natively.

---

### Explain HDFS snapshots and their limitations.
* **Mechanism**: Point-in-time metadata snapshots of a sub-directory tree. HDFS snapshots are zero-copy: they freeze the block list and record path mutations via copy-on-write.
* **Creation**:
  ```bash
  hdfs dfsadmin -allowSnapshot /data/warehouse
  hdfs dfs -createSnapshot /data/warehouse snap_20260330
  ```
* **Limitations**:
  * Snapshots are local to the cluster—they do not replace cross-cluster backups or protect against physical disk failure.
  * Snapshots preserve deleted blocks on disk, preventing storage reclamation until the snapshot itself is dropped.

---

### How does erasure coding reduce storage overhead compared with replication?
Traditional replication relies on triple copies ($3\times$), resulting in a $200\%$ storage overhead.
**Reed-Solomon Erasure Coding** divides data into $k$ data blocks and calculates $m$ parity blocks:
$$\text{Storage Overhead} = \frac{m}{k} \times 100\%$$
* In **RS(6, 3)**: 6 data blocks generate 3 parity blocks. Storage overhead drops from $200\%$ to $\frac{3}{6} = 50\%$.
* In **RS(10, 4)**: 10 data blocks generate 4 parity blocks. Storage overhead drops to $40\%$.
* Tolerates the loss of any $m$ simultaneous DataNode failures without data loss.

---

### How would you migrate a large HDFS dataset to another cluster with minimal downtime?

```
Source Cluster (Production)                       Target Cluster (New Infrastructure)
      |                                                        |
      |-- 1. Baseline `distcp` snapshot replication ---------->| (Bulk historical sync)
      |                                                        |
      |-- 2. Incremental `distcp -update -diff` -------------->| (Syncs intermediate changes)
      |                                                        |
      |-- 3. Freeze Source Namespace (read-only mode)          |
      |-- 4. Final Diff Sync --------------------------------->| (Pushes delta in minutes)
      |                                                        |
      |-- 5. Redirect Application DNS / Hive Metastore Pointers |
```

```bash
# Optimized Distributed Copy with dynamic bandwidth throttling
hadoop distcp \
  -Dmapreduce.job.reduces=0 \
  -Dmapreduce.map.memory.mb=4096 \
  -bandwidth 150 \
  -update \
  -diff snap_v1 snap_v2 \
  -delete \
  hdfs://nn-source:8020/data/warehouse \
  hdfs://nn-target:8020/data/warehouse
```

---

## 3. YARN & Resource Management

### Explain YARN architecture and its major components.

```
+-------------------------------------------------------------------------------+
| ACTIVE YARN RESOURCEMANAGER                                                   |
|  +-------------------------------------------------------------------------+  |
|  | ApplicationsManager: Validates submissions, restarts failed AMs         |  |
|  +-------------------------------------------------------------------------+  |
|  | ResourceScheduler (Capacity / Fair): Granular multi-queue token alloc   |  |
|  +-------------------------------------------------------------------------+  |
+-------------------------------------------------------------------------------+
           |                                                 |
  Heartbeat/Container Status               Heartbeat/Container Status
           v                                                 v
+-----------------------------+                   +-----------------------------+
| NODEMANAGER HOST 1          |                   | NODEMANAGER HOST 2          |
|  +-----------------------+  |                   |  +-----------------------+  |
|  | Container 1: AM Pod   |  |                   |  | Container 3: Spark    |  |
|  | (Spark ApplicationMaster)                    |  | Executor Task Node    |  |
|  +-----------------------+  |                   |  +-----------------------+  |
|  | Container 2: Worker   |  |                   |  | Local Node Cgroups    |  |
|  +-----------------------+  |                   |  +-----------------------+  |
+-----------------------------+                   +-----------------------------+
```

* **ResourceManager (RM)**: Global cluster coordinator. Manages resource distribution across all applications via its scheduler.
* **NodeManager (NM)**: Per-host agent. Monitors resource consumption (vcores, RAM), configures container environments, and reports status to the RM.
* **ApplicationMaster (AM)**: Per-application coordinator (e.g., Spark Driver, MR ApplicationMaster). Negotiates resource containers with the RM and coordinates task execution with NodeManagers.
* **Container**: Physical slice of resources (memory, vcores) provisioned on a NodeManager where tasks execute.

---

### What is the difference between ResourceManager and ApplicationMaster?
* **ResourceManager**: Multi-tenant, cluster-wide authority. Tracks global available capacity, enforces queue quotas, handles preemption, and allocates raw compute capacity.
* **ApplicationMaster**: Ephemeral, application-specific process. Operates *inside* a YARN container. Requests containers from the RM, assigns work to those containers, monitors progress, and handles task retries.

---

### Explain Capacity Scheduler versus Fair Scheduler.
* **Capacity Scheduler**: Designed for enterprise multi-tenancy. Resources are allocated to hierarchical, budget-bounded queues. Each queue is guaranteed a fixed slice of the cluster (`capacity`), with optional burst limits (`maximum-capacity`). Unused capacity can be temporarily shared with other queues.
* **Fair Scheduler**: Balances resources dynamically so all active jobs receive an equal share of compute over time. When a single job runs, it consumes the whole cluster; as new jobs arrive, resources are divided equally.

---

### What are YARN containers, and how are resources allocated?
A **Container** is an isolated allocation of physical resources (memory and CPU vcores) granted to an application by the ResourceManager scheduler.
* **Allocation Handshake**:
  1. The ApplicationMaster submits a `ResourceRequest` containing task count, priority, capability (e.g., 4 GB RAM, 2 vcores), and preferred node/rack locations.
  2. The RM scheduler returns a `ContainerToken` authorizing allocation on an eligible NodeManager.
  3. The AM sends a `ContainerLaunchContext` (environment variables, security tokens, jar dependencies) to the NodeManager to launch the container process.

---

### How do you troubleshoot an application stuck in the ACCEPTED state?
1. **Check Queue Saturation**: Verify the target queue's configured maximum capacity has not been reached:
   ```bash
   yarn queue -status <queue_name>
   ```
2. **Check AM Resource Limits**: The queue may have exhausted its ApplicationMaster resource allocation cap (`yarn.scheduler.capacity.<queue-path>.maximum-am-resource-percent`, default $10\%–20\%$). If reached, no new AMs can launch.
3. **Check User Limits**: Verify the submitting user has not exceeded their concurrent allocation ceiling (`user-limit-factor`).
4. **Inspect Cluster Resources**: Check whether the cluster is out of memory or vcores. Verify the ResourceManager log (`yarn-yarn-resourcemanager-<host>.log`) for queue scheduling blocks.

---

### What happens when an ApplicationMaster fails?
1. The NodeManager hosting the AM detects process exit or heartbeat failure and notifies the ResourceManager.
2. The RM's `ApplicationsManager` allocates a new container on a healthy NodeManager and launches a new AM instance.
3. The new AM reads its checkpoint state and task progress to avoid repeating completed work.
4. If an AM exceeds its restart threshold (`yarn.resourcemanager.am.max-attempts`, default 2), the entire application is marked as `FAILED`.

---

### Explain container memory limits, physical memory, and virtual memory.
* **Physical Memory (RSS)**: Actual RAM used by the container process tree, enforced via Linux `cgroups` or polling. If physical memory exceeds `yarn.nodemanager.resource.memory-mb`, the NodeManager kills the container.
* **Virtual Memory (VMS)**: Total address space mapped by the process. Monitored via the virtual-to-physical memory ratio:
  $$\text{Virtual Memory Limit} = \text{Physical Memory Allocated} \times \text{yarn.nodemanager.vmem-pmem-ratio}$$
  (Default ratio: $2.1$). When memory-mapped files exceed this limit, the container is killed with a virtual memory error.

---

### How would you investigate frequent container kills due to memory limits?
Look for YARN exit code diagnostics:
```
Exit code 137: Container killed on request. Exit code is 137
Container [pid=1234,containerID=...] is running 2147483648B beyond the 'PHYSICAL' memory limit. Current usage: 4.2 GB of 4 GB physical memory used.
```
1. **Identify the Process**: Check whether the killed container was a Map task, Reduce task, or Spark Executor.
2. **Root Cause Analysis**:
   * *JVM Off-Heap Leak*: In Spark/PySpark, Arrow memory buffers, Py4J socket communication, or off-heap allocations (`spark.memory.offHeap.size`) exceeded the overhead envelope.
   * *Under-allocated JVM Overhead*:
     $$\text{Total Memory} = \text{Executor Heap} + \max(384\text{ MB}, 0.10 \times \text{Executor Heap})$$
     Bump `spark.executor.memoryOverhead` to $15\%–20\%$.
   * *GC Trashing / Data Skew*: If high-cardinality aggregation groups overflow heap buffers, optimize task partitions or increase container size.

---

### What is queue capacity, maximum capacity, and user limit?
* **Queue Capacity**: The guaranteed percentage of cluster resources allocated to a queue. The scheduler ensures these resources are available under normal conditions.
* **Maximum Capacity**: The maximum percentage of resources a queue can burst to when other queues are idle (`elastic capacity`).
* **User Limit Factor**: Defines the multiple of a queue's configured capacity a single user can consume. Setting `user-limit-factor=1` caps a user at $100\%$ of queue capacity; setting `user-limit-factor=2` allows a single user to consume twice the base capacity if the queue bursts into free cluster capacity.

---

### How do you isolate workloads for ETL, streaming, and ad hoc analytics?

```
                                 [ ROOT QUEUE (100%) ]
                                           |
         +---------------------------------+---------------------------------+
         | (60% Guaranteed)                | (25% Guaranteed)                | (15% Guaranteed)
         v                                 v                                 v
   [ ETL Queue ]                  [ Analytics Queue ]               [ Streaming Queue ]
   - Preemption: Disabled         - Preemption: Enabled             - Max AM Limit: 50%
   - Max Capacity: 90%            - Max Capacity: 50%               - Node Labels: Dedicated
   - Weight: High Priority        - Low Priority                    - Zero Interruption Tolerated
```

1. **Queue Hierarchy**: Separate workloads into dedicated queues under the Capacity Scheduler.
2. **Preemption**: Allow the production ETL queue to reclaim capacity lent to ad hoc users when scheduled batch windows begin.
3. **YARN Node Labels**: Partition physical cluster hardware using node labels:
   * Label `GPU` or `SSD`: Assigned exclusively to Spark ML or high-priority streaming queues.
   * Label `CORE`: Shared across bulk batch and ad hoc query queues.

---

### What is preemption in YARN?
Preemption allows higher-priority queues to reclaim their guaranteed capacity when lower-priority queues have expanded into idle cluster resources.
* **Mechanism**: The scheduler detects a starved queue running below its minimum capacity. It identifies containers in bursting queues that have run longer than a configured grace period (`yarn.resourcemanager.monitor.capacity.preemption.monitoring_interval`) and issues a graceful kill request (`SIGTERM`), followed by a hard terminate (`SIGKILL`) if the container does not exit.

---

### How do you tune YARN for a multi-tenant cluster?
1. **CPU/Memory Isolation via Cgroups**: Enable `LinuxContainerExecutor` with cgroups to enforce strict CPU limits and prevent runaway threads from starving other containers:
   ```xml
   <property>
     <name>yarn.nodemanager.container-executor.class</name>
     <value>org.apache.hadoop.yarn.server.nodemanager.LinuxContainerExecutor</value>
   </property>
   ```
2. **Disable Virtual Memory Checks**: If virtual memory allocations on modern Linux systems trigger false-positive container kills, disable virtual memory enforcement:
   ```xml
   <property>
     <name>yarn.nodemanager.vmem-check-enabled</name>
     <value>false</value>
   </property>
   ```
3. **Configure Workload Queues**: Establish explicit user limits, preemption rules, and maximum application-master limits per queue to prevent any single team from starving the cluster.

---

### How would you investigate poor cluster utilization despite a large number of worker nodes?
1. **Resource Allocation Mismatch**: Check if node capacities have asymmetric constraints (e.g., nodes configured with large amounts of memory but few vcores, or vice versa). If jobs request 4 vcores and 8 GB RAM, a node with plenty of memory but no free vcores will sit underutilized.
2. **Coarse Sizing Bottlenecks**: Applications may be requesting oversized containers that leave large fractions of nodes idle (e.g., 30 GB container allocations on 48 GB nodes leave 18 GB stranded).
3. **Application Bottlenecks**: Trace upstream data flows. Low utilization often points to pipeline serialization bottlenecks—such as single-threaded mappers or poorly partitioned datasets—where the cluster waits on I/O or upstream ingest pipelines.

---

### What causes long application startup times in YARN?
1. **Resource Localization Delays**: Large dependencies (e.g., custom Python environments, large fat JARs) distributed via YARN DistributedCache must be downloaded, uncompressed, and cached on worker nodes before the container starts.
2. **ApplicationMaster Queue Wait**: If the submitting queue has reached its `maximum-am-resource-percent` limit, the AM container must wait until older jobs finish before it can launch.
3. **ZooKeeper / HDFS NameNode Latency**: Slow token generation, Kerberos ticket exchanges, or NameNode RPC queue saturation under high load will delay container launches across the cluster.

---

### How would you plan cluster capacity for increasing workloads?
$$\text{Memory Required (TB)} = \frac{\text{Daily Ingestion (TB)} \times \text{Growth Factor} \times \text{Memory-to-Data Ratio (e.g., 1.5)}}{\text{Target Cluster Utilization (e.g., 0.8)}}$$
* **Compute Capacity Planning**: Benchmark CPU core consumption per terabyte processed across major batch and streaming workloads. Use historical metrics from YARN timeline logs to model compute-to-storage ratios.
* **Storage Sizing**:
  $$\text{Raw Disk} = \frac{\text{Ingested Data} \times (1 + \text{Annual Growth}) \times \text{Replication Factor (3)}}{1 - \text{HDFS Reserved Capacity (0.25)}}$$
* Add $15\%–20\%$ buffer capacity to accommodate cluster balancing, OS overhead, and node maintenance windows.

---

## 4. MapReduce & Distributed Processing

### Explain the complete MapReduce execution lifecycle.

```
InputSplit (128 MB) ---> RecordReader ---> Map() ---> Combiner (In-memory aggregation)
                                                        |
                                                        v
                                                   Partitioner (Hash by Key % Reducers)
                                                        |
                                                        v
                                                  Circular Memory Buffer (100MB)
                                                  (Sort by Key, Spilled to Disk)
                                                        |
                                                        v (HTTP Shuffle)
                                            Reducer Sort / Merge Phase
                                                        |
                                                        v
                                                    Reduce() ---> OutputFormat ---> HDFS
```

1. **Input Splitting**: The framework computes logical `InputSplits` corresponding to file block boundaries.
2. **Map Phase**: A `RecordReader` parses split byte streams into individual key-value pairs passed to `map(K1, V1, Context)`.
3. **Partition & In-Memory Buffer**: Map outputs are buffered in a circular in-memory array (`mapreduce.task.io.sort.mb`, default 100 MB). Keys are partitioned across target reducers and sorted in memory.
4. **Spill & Merge**: When the buffer reaches its threshold (`mapreduce.map.sort.spill.percent`, default $80\%$), it spills sorted runs to local disk. At the end of the map task, these spill files are merged into a single sorted, partitioned file.
5. **Shuffle & Sort Phase**: Reducers fetch their assigned partitions from each mapper node over HTTP, merge-sorting the streams into sorted key-value groupings.
6. **Reduce Phase**: The framework calls `reduce(K2, Iterable<V2>, Context)` for each unique key.
7. **Output Emission**: `OutputFormat` formats records and writes them out to HDFS using a `RecordWriter`.

---

### What are InputFormat, RecordReader, Mapper, Partitioner, Reducer, and OutputFormat?
* **InputFormat**: Defines how input files are split into logical chunks (`InputSplit`) and provides a `RecordReader` implementation.
* **RecordReader**: Translates raw byte streams from an `InputSplit` into discrete key-value records for the mapper (e.g., `LineRecordReader` emits line-offset and text).
* **Mapper**: Processes each input pair $(K_1, V_1)$ and emits zero or more intermediate pairs $(K_2, V_2)$.
* **Partitioner**: Routes intermediate $(K_2, V_2)$ pairs to their designated reducer partition, typically using hash partitioning:
  $$\text{Partition ID} = (\text{key.hashCode()} \ \& \ \text{Integer.MAX\_VALUE}) \pmod{\text{numPartitions}}$$
* **Reducer**: Processes intermediate collections of values grouped by key and emits final output pairs $(K_3, V_3)$.
* **OutputFormat**: Validates the destination path and provides a `RecordWriter` to write final records to HDFS.

---

### Explain the shuffle and sort phase.
The **Shuffle and Sort Phase** is the data exchange boundary transferring intermediate mapper outputs to reducers.
1. **Shuffle (Transfer)**: Reducer tasks pull their partitioned slices from each completed mapper over HTTP. Data lands in the reducer's memory buffer (`mapreduce.reduce.shuffle.input.buffer.percent`).
2. **Sort (Merge)**: As the reducer's memory buffers fill, background threads merge-sort runs onto local disk. Once all mapper outputs are retrieved, a final multi-way merge sort generates a single stream of grouped key-value pairs.

---

### What is a combiner, and when is it safe to use one?
A **Combiner** is an optional mini-reducer that runs locally on mapper nodes to aggregate intermediate pairs before the shuffle phase.
* **Safety Rules**: Operations must be **commutative and associative**:
  $$f(a, b) = f(b, a) \quad \text{and} \quad f(a, f(b, c)) = f(f(a, b), c)$$
  * *Safe*: `SUM`, `MIN`, `MAX`, `COUNT`.
  * *Unsafe*: `AVERAGE`. (To compute average safely, emit intermediate sums and counts separately: `(sum, count)`).

---

### What is the difference between a partitioner and a comparator?
* **Partitioner**: Determines **which reducer node** receives a given key-value pair during the shuffle phase. It does not sort data.
* **Grouping Comparator**: Controls **which keys are grouped together** for a single invocation of the `reduce()` method, enabling secondary sorting.
* **Sort Comparator**: Determines the **ordering** of keys within a partition prior to the reduce call.

---

### Explain map-side join versus reduce-side join.

| Dimension | Map-Side Join | Reduce-Side Join |
| :--- | :--- | :--- |
| **Shuffle Phase** | None (No network shuffle required) | Full network shuffle across join keys |
| **Data Requirements** | One table must fit in memory, or both tables must be pre-sorted and bucketed identically | Operates on arbitrary, unsorted, unpartitioned datasets |
| **Memory Pressure** | High on mapper memory (holds lookup table) | High on reducer shuffle buffers |
| **Performance** | Extremely fast (Runs within local map tasks) | Slower; vulnerable to network bottlenecks and data skew |

---

### What causes data skew in MapReduce?
Data skew occurs when intermediate keys are unevenly distributed across the key space (e.g., $90\%$ of records share a single null, default, or popular key like `country = 'US'`). The partitioner routes all records for that key to a single reducer, forcing that task to process far more data than its peers.

---

### How do you optimize a job with too many reducers?
* **Problem**: Too many reducers create many small files on HDFS, introduce high network connection overhead during the shuffle phase, and increase YARN scheduling latency.
* **Optimization**:
  * Set reducer count explicitly based on expected output volume:
    $$\text{Reducers} = \max\left(1, \frac{\text{Total Input Volume (MB)}}{128\text{ MB}}\right)$$
  * Adjust the automatic reducer calculation property:
    ```xml
    <property>
      <name>mapreduce.job.reduces</name>
      <value>50</value>
    </property>
    ```

---

### What is speculative execution, and when can it be harmful?
* Speculative execution launches redundant duplicate tasks for stragglers, taking the output of whichever finishes first.
* **When Harmful**:
  * Non-idempotent sinks (e.g., tasks directly inserting into relational databases or third-party APIs).
  * High cluster load: When a cluster is running at $100\%$ capacity, launching redundant speculative tasks wastes CPU and memory, worsening overall cluster congestion.

---

### How do you identify whether a job is CPU-bound, memory-bound, or I/O-bound?
* **CPU-Bound**: Tasks show high user CPU utilization in `top`, low disk I/O wait times, and high runtime spent in compression, complex string parsing, or cryptography routines.
* **Memory-Bound**: Tasks spend excessive time in JVM Garbage Collection ($>15\%$ of task runtime). Look for high GC pauses in task logs or frequent `OutOfMemoryError` failures.
* **I/O-Bound**: High `%iowait` in `iostat`, low CPU utilization, and tasks spending most of their time waiting on network shuffle transfers (`Shuffle Fetch Wait`) or disk write flushes.

---

### How do you optimize a MapReduce job that processes terabytes of data?
1. **Enable Intermediate Map Output Compression**:
   ```xml
   <property>
     <name>mapreduce.map.output.compress</name>
     <value>true</value>
   </property>
   <property>
     <name>mapreduce.map.output.compress.codec</name>
     <value>org.apache.hadoop.io.compress.SnappyCodec</value>
   </property>
   ```
2. **Tune Spill Thresholds**: Expand map-side sort buffers to avoid disk spills:
   ```xml
   <property>
     <name>mapreduce.task.io.sort.mb</name>
     <value>512</value>
   </property>
   <property>
     <name>mapreduce.task.io.sort.factor</name>
     <value>64</value>
   </property>
   ```
3. **Use Combiners**: Implement combiners where possible to aggregate intermediate data on mapper nodes before shuffling over the network.

---

### What is the role of compression in MapReduce?
Compression reduces disk storage requirements and lowers network transfer volume during the shuffle phase.
* **Intermediate (Shuffle) Compression**: Use fast, lightweight codecs like **Snappy** or **LZ4** to minimize CPU overhead while compressing shuffle data.
* **Final Output Compression**: Use **Gzip** or **Bzip2** for cold data where compression density matters, or **Snappy-compressed Parquet/ORC** for analytical querying.
* **Splittability**: Standard formats like Gzip cannot be split across multiple mappers unless compressed within container formats like SequenceFiles, ORC, or Parquet. Bzip2 is natively splittable.

---

### How do you handle failed tasks and retries?
* **Automated Task Retries**: YARN automatically retries failed tasks up to a configured threshold:
  ```xml
  <property>
    <name>mapreduce.map.maxattempts</name>
    <value>4</value>
  </property>
  ```
* **Blacklisting Failing Nodes**: If a task fails repeatedly on a specific worker node due to a bad local disk or memory hardware issue, YARN blacklists that node for the application and schedules retries elsewhere.

---

### Why might adding more nodes fail to improve job performance?
1. **Data Skew / Stragglers**: If $90\%$ of intermediate keys route to a single reducer, that single-threaded task remains the bottleneck regardless of total cluster size.
2. **Shuffle Network Saturation**: When thousands of mappers and reducers shuffle data simultaneously, the core network switches become saturated, making network throughput the limiting factor.
3. **Small Input Splits**: If the dataset consists of millions of small files, time is dominated by YARN container launches and metadata lookups rather than parallel processing.

---

### Explain how you would debug a job with one extremely slow reducer.
1. Open the **Hadoop JobHistory UI / Spark UI**. Locate the long-running task ID and inspect **Bytes Read**, **Shuffle Read Size**, and **Record Counts**.
2. If the slow task processed orders of magnitude more records than its peers, the job has **data skew**:
   * Inspect the join/grouping keys for high concentrations of null, default, or empty values.
   * Add **salting** to the skewed key: append a random integer prefix (`key_0`, `key_1`, ..., `key_N`) to spread the records across multiple reducers, then run a secondary aggregation to merge partial results.

---

## 5. Apache Hive — Senior-Level Questions

### Explain Hive architecture and the query execution lifecycle.

```
[ Client: Beeline / JDBC ]
           |
           v
[ HiveServer2 (HS2) ] ===> [ Hive Metastore (HMS) ] (Fetches table schemas, partitions, types)
           |
     1. Parse (ANTLR Parser: AST Generation)
     2. Semantic Analysis (Resolve column identifiers)
     3. Logical Optimization (Filter pushdown, partition pruning)
     4. Physical Planning (Cost-Based Optimizer via Apache Calcite)
           |
           v
[ Execution Engine: Tez / Spark / MR ] ===> Submits DAG to YARN Cluster
```

---

### What is the difference between managed and external tables?
* **Managed Tables (`INTERNAL_TABLE`)**: Hive owns both the metadata in the metastore and the physical data files in HDFS (`/user/hive/warehouse/table_name`). Dropping the table drops **both the metadata and the underlying HDFS files**.
* **External Tables (`EXTERNAL_TABLE`)**: Hive manages the metadata, but points to a user-specified HDFS location (`LOCATION '/data/raw/'`). Dropping the table removes **only the metastore schema metadata**; the physical data files on HDFS remain untouched.

---

### Explain partitioning versus bucketing.
* **Partitioning**: Divides table data into separate physical directories on HDFS based on a column's value (e.g., `/warehouse/orders/dt=2026-03-30/`).
  * *Best for*: Low-to-medium cardinality keys ($<1{,}000$ unique values, e.g., dates, regions).
* **Bucketing (Clustering)**: Deconstructs data within a directory into a fixed number of physical files by hashing a designated column:
  $$\text{Bucket ID} = \text{hash}(col) \pmod{\text{num\_buckets}}$$
  * *Best for*: High-cardinality keys (e.g., `user_id`, `account_number`). Optimizes join performance by enabling **Bucket-Map Joins** and **Sorted-Merge-Bucket (SMB) Joins**.

---

### How does Hive optimize joins?
1. **Map-Side Join (Broadcast Join)**: If one table is small enough to fit into memory (`hive.auto.convert.join=true`, threshold `hive.mapjoin.smalltable.filesize=25MB`), Hive broadcasts the small table to all mappers as an in-memory hash table, eliminating the network shuffle.
2. **Bucket-Map Join**: If both tables are bucketed on the join key, Hive joins corresponding buckets in memory without a global shuffle.
3. **Sorted-Merge-Bucket (SMB) Join**: If tables are bucketed and pre-sorted on the join keys, Hive streams records directly from disk and merges them in memory without buffering entire datasets.

---

### Compare MapReduce, Tez, and Spark execution engines for Hive workloads.
* **MapReduce**: Writes all intermediate stage outputs to physical HDFS disks, introducing high I/O latency across multi-stage joins.
* **Apache Tez**: Models complex SQL operations as a single Directed Acyclic Graph (DAG). Pipelined intermediate stages transfer data in-memory or over local disk buffers rather than writing to HDFS, making it significantly faster than MapReduce.
* **Apache Spark**: Modern in-memory execution engine using whole-stage code generation and native vectorized reading. Ideal for complex analytics and machine learning pipelines.

---

### What is the difference between ORC, Parquet, Avro, and TextFile formats?

| Format | Storage Paradigm | Best Use Case | Splittable | Schema Evolution |
| :--- | :--- | :--- | :--- | :--- |
| **ORC** | Columnar (Stripes, Indexes, Bitmaps) | Optimized for Hive & Tez analytical querying | Yes | Good (Add/drop columns) |
| **Parquet** | Columnar (Row Groups, Page Indexes) | Cross-engine standard (Spark, Hive, Impala, Presto) | Yes | Good (Nested schemas) |
| **Avro** | Row-Oriented (Binary JSON schema header) | Ingestion layers, Kafka events, CDC replication | Yes (via sync markers) | Excellent (Handles changes via schema registry) |
| **TextFile** | Unstructured Row | Ad-hoc extracts, human inspection | Only if uncompressed or splittable | Poor |

---

### Explain predicate pushdown and partition pruning.
* **Partition Pruning**: Hive inspects query `WHERE` clauses to identify partition keys, skipping entire directories on HDFS that fall outside the filter criteria.
* **Predicate Pushdown (PPD)**: Pushes filter expressions down to the storage format reader (ORC/Parquet). The reader evaluates column min/max statistics stored in file footers and skips non-matching stripes or row groups without reading raw data into memory.

---

### What are Hive statistics, and how do they influence the cost-based optimizer?
Hive collects statistics at the table, partition, and column level:
```sql
ANALYZE TABLE orders COMPUTE STATISTICS FOR COLUMNS customer_id, order_value;
```
* **Cost-Based Optimizer (Calcite CBO)**: Uses column cardinality, null counts, average length, and data size metrics to optimize execution plans:
  * Selects join order (places smaller tables as broadcast targets).
  * Chooses join algorithms (MapJoin vs Sort-Merge vs Bucket-Merge).
  * Reorders filter predicates to discard non-matching rows as early as possible.

---

### What are the differences between static and dynamic partition inserts?
* **Static Partition Insert**: The target partition value is hardcoded in the query. Hive writes all records directly into that single partition directory without inspecting individual row values:
  ```sql
  INSERT INTO orders_partitioned PARTITION (dt='2026-03-30')
  SELECT id, amount FROM orders_staging;
  ```
* **Dynamic Partition Insert**: Hive determines the destination partition for each row dynamically based on the final column value in the `SELECT` list. Requires enabling dynamic partitioning:
  ```sql
  SET hive.exec.dynamic.partition = true;
  SET hive.exec.dynamic.partition.mode = nonstrict;
  INSERT INTO orders_partitioned PARTITION (dt)
  SELECT id, amount, dt FROM orders_staging;
  ```

---

### How do you optimize a Hive query that scans several terabytes?
1. Use columnar formats (**ORC** or **Parquet**) with Snappy or Zlib compression.
2. Ensure partition pruning is active by filtering on partition keys.
3. Enable Vectorized Query Execution to process batches of 1,024 rows in CPU registers:
   ```sql
   SET hive.vectorized.execution.enabled = true;
   SET hive.vectorized.execution.reduce.enabled = true;
   ```
4. Optimize join execution by switching to Tez and enabling CBO:
   ```sql
   SET hive.cbo.enable = true;
   SET hive.execution.engine = tez;
   ```

---

### What is a small-table or map-side join?
A map-side join reads a small table entirely into memory on each mapper node, building a fast lookup hashtable. As mappers stream partitions of the large table, they join against the in-memory hashtable directly. This avoids a network shuffle and sort phase, drastically reducing query latency.

---

### How do you handle data skew in Hive joins and aggregations?
1. **Enable Skew Join Handling**:
   ```sql
   SET hive.optimize.skewjoin = true;
   SET hive.skewjoin.key = 100000;
   ```
   Hive detects keys exceeding the threshold and splits them into separate map-side join sub-tasks.
2. **Two-Stage Aggregation**:
   ```sql
   SET hive.groupby.skewindata = true;
   ```
   Splits aggregations into two consecutive MapReduce stages: the first stage routes data randomly to compute partial aggregates; the second stage merges partial aggregates into final results.

---

### Explain ACID transactions and transactional tables in Hive.
* Supported via Delta files managed by Hive ACID components:
  * Base files store initial data loads.
  * `delta_xxxx_xxxx` directories capture incremental inserts.
  * `delete_delta_xxxx` directories capture row-level deletions via ACID row IDs (`originalTransactionID`, `bucketID`, `rowID`).
* **Compaction**:
  * *Minor Compaction*: Merges small delta files into larger delta files.
  * *Major Compaction*: Rewrites base and delta files into a clean single base file.

---

### How do you manage schema evolution in Hive?
* **Columnar Storage Formats**: Formats like Parquet and ORC support schema evolution natively (adding nullable columns, dropping columns, reordering columns).
* **External Table Mechanics**: Adding a column to an external table updates only the metastore metadata:
  ```sql
  ALTER TABLE orders ADD COLUMNS (discount_pct DOUBLE);
  ```
* *Caution*: Modifying existing historical partitions often requires cascading changes:
  ```sql
  ALTER TABLE orders ADD COLUMNS (discount_pct DOUBLE) CASCADE;
  ```

---

### What are the differences between Hive Metastore and HiveServer2?
* **Hive Metastore (HMS)**: Central metadata service. Manages table schemas, column types, partition locations, and storage formats backed by an RDBMS (e.g., PostgreSQL, MySQL).
* **HiveServer2 (HS2)**: Multi-tenant execution server. Exposes JDBC/ODBC and Thrift interfaces for client connections (e.g., Beeline, Tableau, Hue). It authenticates clients, compiles SQL queries, coordinates with the metastore, and submits execution graphs to YARN/Tez.

---

### How do you troubleshoot a query that suddenly becomes slower?
1. **Check for Data Skew**: Inspect the Tez DAG or Spark UI. Look for long-tail tasks processing significantly higher record counts than their peers.
2. **Check for Partition Explosion / Pruning Failures**: Verify that partition filters were applied and not bypassed due to type conversions (e.g., comparing an integer column to a string literal).
3. **Inspect File Layout**: Check the underlying directories for thousands of small files. Small files degrade scan performance by multiplying filesystem metadata calls.
4. **Refresh Outdated Statistics**: Run `ANALYZE TABLE` to ensure the Cost-Based Optimizer has current cardinality metrics to select proper join strategies.

---

### What causes partition explosion, and how do you prevent it?
* **Root Cause**: Partitioning on high-cardinality keys (e.g., `timestamp`, `user_id`, `order_id`). A dynamic insert query can create hundreds of thousands of tiny directories on HDFS, overwhelming the NameNode's RAM.
* **Prevention**:
  * Limit dynamic partition creation in queries:
    ```sql
    SET hive.exec.max.dynamic.partitions.pernode = 500;
    SET hive.exec.max.dynamic.partitions = 2000;
    ```
  * Enforce bucketing instead of partitioning for high-cardinality keys.

---

### How do you handle late-arriving data in partitioned Hive tables?
1. **Dynamic Partition Routing**: Re-run dynamic partition insert queries. Hive routes late-arriving records directly to their corresponding historical partition directories:
   ```sql
   INSERT INTO TABLE sales_fact PARTITION (sale_date)
   SELECT order_id, amount, sale_date FROM raw_staged_events;
   ```
2. **ACID Merge Operations**: Use transactional merge operations to update existing historical records in place based on business keys:
   ```sql
   MERGE INTO sales_fact AS target
   USING raw_staged_events AS source
   ON target.order_id = source.order_id AND target.sale_date = source.sale_date
   WHEN MATCHED THEN UPDATE SET amount = source.amount
   WHEN NOT MATCHED THEN INSERT VALUES (source.order_id, source.amount, source.sale_date);
   ```

---

### Explain window functions and their performance implications.
* Window functions (`ROW_NUMBER()`, `RANK()`, `SUM() OVER(...)`) calculate metrics over partitions of rows without collapsing rows.
* **Performance Considerations**:
  * An empty `OVER()` clause forces **the entire dataset onto a single reducer core**, causing an extreme performance bottleneck.
  * Always define an explicit partitioning key (`PARTITION BY customer_id ORDER BY event_time`) to distribute window calculations across the cluster.

---

### How would you design a Hive data warehouse for billions of records per day?
1. **Storage Layout**: Partition data by date (`dt=YYYY-MM-DD`). Inside each partition, bucket by high-cardinality lookup keys (`customer_id`) into power-of-two bucket counts.
2. **File Formats**: Standardize on **ORC** or **Parquet** with Snappy compression, setting target stripe/file sizes to 256 MB.
3. **Compaction & Ingestion Pipeline**: Ingest data into an append-only Bronze partition layer. Run hourly or daily compaction pipelines using Tez to consolidate delta files into clean, clustered Gold fact tables.

---

## 6. Apache Spark & Big Data Processing

### Explain Spark architecture: Driver, Executors, Cluster Manager, Jobs, Stages, and Tasks.

```
+-------------------------------------------------------------------------------+
| DRIVER PROGRAM                                                                |
|  - SparkContext / SparkSession                                                |
|  - DAGScheduler (Splits DAG into Stages across Shuffle boundaries)            |
|  - TaskScheduler (Launches TaskSets via Cluster Manager)                      |
+-------------------------------------------------------------------------------+
                                      |
                      Cluster Manager (YARN / K8s / Standalone)
                                     / \
                                    v   v
+-------------------------------+           +-------------------------------+
| EXECUTOR NODE 1               |           | EXECUTOR NODE 2               |
|  - Task 1 (Core 1)            |           |  - Task 3 (Core 1)            |
|  - Task 2 (Core 2)            |           |  - Task 4 (Core 2)            |
|  - Unified Memory (Exec/Store)|           |  - Unified Memory (Exec/Store)|
+-------------------------------+           +-------------------------------+
```

* **Driver**: Master process running the user application `main()` thread. Constructs the execution graph, coordinates with the cluster manager, schedules tasks, and collects run metrics.
* **Executors**: Distributed JVM worker processes that run assigned tasks concurrently across threads and cache data in memory.
* **Job**: Triggered whenever an *action* (e.g., `.count()`, `.collect()`, `.save()`) is evaluated.
* **Stage**: A physical boundary within a job separated by wide dependencies (shuffles).
* **Task**: The atomic unit of computation executed on a single thread. One task processes one DataFrame/RDD data partition.

---

### Compare Apache Spark and Hadoop MapReduce.

| Characteristic | Apache Spark | Hadoop MapReduce |
| :--- | :--- | :--- |
| **Intermediate Storage** | In-memory pipelined buffers; spills to disk only under pressure | Strictly writes intermediate shuffle states to local disk |
| **Execution Model** | Thread-based execution inside long-lived JVM worker containers | Process-based execution (spawns separate JVMs for each task) |
| **Performance** | $10\times$ to $100\times$ faster for iterative, graph, and ML algorithms | High latency due to frequent disk and replication I/O |
| **API Diversity** | SQL, DataFrames, Datasets, Streaming, GraphX, MLlib | Low-level Map and Reduce functional primitives |

---

### Explain narrow versus wide transformations.
* **Narrow Transformation**: Each input partition contributes to **at most one** output partition. Execution is pipelined in memory within the same stage without a network shuffle (e.g., `map()`, `filter()`, `flatMap()`).
* **Wide Transformation**: Input partitions contribute to **multiple** output partitions. Data must be repartitioned and exchanged across nodes via a **network shuffle**, defining a new stage boundary (e.g., `groupByKey()`, `reduceByKey()`, `join()`, `distinct()`).

---

### What causes a shuffle, and how can you minimize it?
* **Causes**: Wide transformations requiring data repartitioning by key across nodes (`groupBy`, `repartition`, `join`, `distinct`).
* **Minimization Strategies**:
  1. Use **Broadcast Hash Joins** for joins involving a small lookup table ($<100\text{ MB}$).
  2. Filter data as early as possible in the DAG to minimize rows transferred.
  3. Pre-partition or bucket source datasets on the join key using modern table formats.

---

### Explain lazy evaluation and DAG execution.
Spark does not evaluate transformations immediately. Instead, it constructs a directed logical plan (AST). Computation is only triggered when an action is called.
* **Optimization Benefit**: The **Catalyst Optimizer** analyzes the entire transformation graph before execution, enabling optimizations like predicate pushdown, column pruning, and pipeline fusion (collapsing multiple narrow operations into a single compiled loop).

---

### Compare RDD, DataFrame, and Dataset APIs.
* **RDD (Resilient Distributed Dataset)**: Low-level API. Type-safe, object-oriented, but lacks query optimization; incurs high JVM object serialization overhead.
* **DataFrame**: Distributed collection of rows structured under named columns. Untyped in compile time, but optimized by the Catalyst Optimizer and Tungsten execution engine.
* **Dataset**: Strongly-typed object-oriented API (Scala/Java) that combines the type safety of RDDs with the Catalyst optimizer and Tungsten off-heap encoders.

---

### What are Catalyst Optimizer and Tungsten?
* **Catalyst Optimizer**: Translates user DataFrame queries into optimized Java bytecode across four phases: Analysis (catalog resolution), Logical Optimization (filter pushdowns, projection pruning), Physical Planning (join strategy selection), and Code Generation.
* **Tungsten**: Execution engine focused on hardware efficiency:
  * Manages memory off-heap (`sun.misc.Unsafe`) in compact binary formats, bypassing JVM garbage collection.
  * Generates optimized bytecode that keeps intermediate variables inside CPU registers (**Whole-Stage CodeGen**).

---

### How do you troubleshoot Spark executor out-of-memory errors?
1. **`java.lang.OutOfMemoryError: Java heap space`**:
   * *Cause*: Data skew concentrating too much data into a single task, or oversized partition sizes.
   * *Fix*: Increase `spark.executor.memory`, increase partition count (`spark.sql.shuffle.partitions`), or salt skewed join keys.
2. **`Container killed by YARN for exceeding memory limits`**:
   * *Cause*: Off-heap memory, PySpark Python worker processes, or Arrow memory buffers exceeded the overhead envelope.
   * *Fix*: Bump `spark.executor.memoryOverhead` to $15\%–25\%$ of executor memory.

---

### What causes data skew in Spark, and how do you fix it?
* **Cause**: An uneven distribution of records across keys causes a handful of tasks ("stragglers") to process vastly more data than the rest.
* **Fixes**:
  1. **Enable AQE Skew Join**:
     ```python
     spark.conf.set("spark.sql.adaptive.enabled", "true")
     spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
     ```
  2. **Key Salting**: Append a random integer suffix (`key_0`, `key_1`, ..., `key_N`) to distribute skewed keys across multiple partitions, join on the salted key, and aggregate the partial results.

---

### Explain broadcast joins, sort-merge joins, and shuffle hash joins.
* **Broadcast Hash Join (BHJ)**: Broadcasts the smaller table to all executors; eliminates the network shuffle. Used when one table is smaller than `spark.sql.autoBroadcastJoinThreshold` (default 10 MB).
* **Shuffle Hash Join (SHJ)**: Shuffles both tables on the join key, builds an in-memory hash table for each partition of the smaller table, and joins against it. Used when one table is smaller than the other, but too large to broadcast.
* **Sort-Merge Join (SMJ)**: Shuffles both tables on the join key, sorts each partition by key, and merges them by iterating matching ranges. Default choice for joining large tables; spill-resistant.

---

### What is Adaptive Query Execution (AQE)?
AQE re-optimizes physical query plans **at runtime** using statistics gathered at intermediate shuffle stage boundaries:
* **Coalescing Shuffle Partitions**: Merges adjacent tiny shuffle partitions to avoid small-task overhead.
* **Dynamic Join Conversion**: Swaps a Sort-Merge Join for a Broadcast Join if runtime metrics show a table shrunk below the broadcast threshold.
* **Dynamic Skew Join Optimization**: Automatically splits oversized skewed partitions into smaller sub-partitions.

---

### How do you tune `spark.sql.shuffle.partitions`?
* The static default of 200 is too high for small workloads and too low for multi-terabyte jobs.
* **Rule of Thumb**: Target uncompressed shuffle partition sizes between **100 MB and 200 MB** in memory:
  $$\text{Partitions} = \frac{\text{Shuffle Stage Input Volume (MB)}}{128\text{ MB}}$$
* In modern Spark ($3.x+$), enable AQE to let Spark coalesce shuffle partitions dynamically:
  ```python
  spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
  ```

---

### What is the difference between `repartition()` and `coalesce()`?
* **`repartition(n)`**: Performs a full network shuffle to distribute records evenly across $n$ output partitions. Can increase or decrease partition counts.
* **`coalesce(n)`**: Merges adjacent existing partitions on the same worker node without a full network shuffle. Can **only decrease** partition counts. May lead to data skew if parent partitions are uneven.

---

### How do caching and persistence levels affect performance?
* `.cache()` stores data at the default storage level (`MEMORY_AND_DISK` for DataFrames; `MEMORY_ONLY` for RDDs).
* `.persist(StorageLevel)` allows explicit storage level selection:
  * `MEMORY_ONLY_SER`: Stores serialized objects in RAM, reducing memory footprint and GC pressure.
  * `MEMORY_AND_DISK`: Spills overflow partitions to local disk instead of recomputing them.
* *Anti-Pattern*: Caching DataFrames used only once adds serialization overhead and evicts active execution buffers with zero performance benefit.

---

### How do you identify and resolve excessive garbage collection?
* **Identification**: In the Spark UI **Executors** tab, check the **GC Time** column. If task GC time exceeds $10\%$ of total task runtime, GC tuning is needed.
* **Resolution**:
  1. Switch to the G1GC garbage collector:
     ```properties
     spark.executor.extraJavaOptions=-XX:+UseG1GC -XX:InitiatingHeapOccupancyPercent=35 -XX:G1ReservePercent=15
     ```
  2. Increase executor memory to provide more working headroom.
  3. Use serialized storage levels (`MEMORY_ONLY_SER`) or DataFrames instead of RDDs to reduce the number of JVM heap objects.

---

### Explain checkpointing in Spark.
* **Mechanism**: Truncates the logical execution plan (DAG) and writes data partitions durably to HDFS or cloud object storage.
* **Types**:
  * *Reliable Checkpointing*: Writes DataFrame/RDD records to storage, clearing the lineage graph. Essential for long-running iterative algorithms (e.g., GraphX, ALS) to avoid stack overflow errors during plan resolution.
  * *Streaming Checkpointing*: Persists write-ahead logs and consumer offsets for Structured Streaming jobs, enabling stateful recovery and exactly-once processing guarantees.

---

### How do you optimize Spark jobs processing hundreds of terabytes?
1. Enable **Adaptive Query Execution (AQE)** and **Dynamic Partition Pruning (DPP)**.
2. Standardize on **Parquet** or **ORC** with Snappy compression, keeping partition sizes between 128 MB and 256 MB.
3. Optimize executor sizing: avoid massive individual nodes to keep GC pauses low. Target **4–5 vcores and 24–32 GB RAM** per executor.
4. Eliminate Python UDFs; use native Spark SQL functions or Arrow-accelerated vectorized Pandas UDFs.

---

### How do you troubleshoot a Spark job with long-running tasks?
1. Open the Spark UI **Stages** tab and review the **Task Metrics Summary**.
2. Compare the `Max` task duration against the `75th percentile` and `Median`:
   * If max duration is vastly larger, identify whether the root cause is **data skew** (skewed keys) or **uneven input file sizes**.
   * Check the **Host** column: if slow tasks are concentrated on a specific worker node, inspect that machine for hardware degradation or disk I/O bottlenecks.

---

### What are the causes of excessive small output files?
* Writing a DataFrame with a high partition count (e.g., 2,000 shuffle partitions) across a high-cardinality directory partition scheme (`partitionBy("date", "country")`). Each executor task writes its own small file for each partition it touches.
* **Fix**: Use `.coalesce()` or `.repartition()` on the partition keys before writing, or set `spark.sql.files.maxRecordsPerFile` to cap file output sizes.

---

### How do you build reliable, restartable Spark ETL pipelines?
1. **Idempotency**: Use deterministic overwrite modes or Delta Lake `MERGE INTO` operations rather than raw appends.
2. **Atomic Directory Commits**: Use reliable committers (e.g., `FileOutputCommitter` algorithm version 2, or transactional formats like Delta/Iceberg) to avoid leaving partial data on failed runs.
3. **External State Tracking**: Persist job metadata, watermark values, and processed file lists in an operational metadata database.

---

## 7. Kafka & Real-Time Data Engineering

### Explain Kafka architecture, brokers, topics, partitions, and consumer groups.

```
[ PRODUCERS ] ===(Writes to Partition Key Hash)===>
                                                   
+-------------------------------------------------------------------------------+
| KAFKA CLUSTER (Brokers Managed by KRaft or ZooKeeper)                         |
|                                                                               |
| TOPIC: "financial_transactions"                                               |
|  +-------------------------------------------------------------------------+  |
|  | Partition 0: [ Leader: Broker 1 ] <--- In-Sync Replicas: [ B2, B3 ]      |  |
|  | Partition 1: [ Leader: Broker 2 ] <--- In-Sync Replicas: [ B1, B3 ]      |  |
|  | Partition 2: [ Leader: Broker 3 ] <--- In-Sync Replicas: [ B1, B2 ]      |  |
|  +-------------------------------------------------------------------------+  |
+-------------------------------------------------------------------------------+
                                                   |
                        +--------------------------+--------------------------+
                        |                                                     |
                        v                                                     v
[ CONSUMER GROUP A (ETL Stream) ]                   [ CONSUMER GROUP B (Real-time Fraud) ]
  - Consumer 1: Consumes Partitions 0, 1              - Consumer 1: Consumes Partition 0
  - Consumer 2: Consumes Partition 2                  - Consumer 2: Consumes Partition 1
                                                      - Consumer 3: Consumes Partition 2
```

---

### What is the difference between at-most-once, at-least-once, and exactly-once processing?
* **At-Most-Once**: Offsets are committed immediately upon message retrieval, before data processing completes. If a consumer crashes during processing, unwritten records are lost.
* **At-Least-Once**: Offsets are committed only after data is successfully processed and written to the sink. Failures cause re-delivery and duplicate processing.
* **Exactly-Once Processing (EOS)**: Uses idempotent producers (`enable.idempotence=true`), Kafka's two-phase commit transaction coordinator, and idempotent sinks to ensure records are processed once and only once across failures.

---

### How does Kafka guarantee ordering?
* Kafka guarantees strict message ordering **within a single partition**, but **not across partitions** within a topic.
* **Implementation**: Producers assign a deterministic partition key (e.g., `account_id`). All events for that key route to the same partition, where they are appended to an immutable, monotonically increasing commit log.

---

### How do you choose the number of partitions for a topic?
$$\text{Partitions} = \max\left(\frac{\text{Target Throughput}}{\text{Producer Throughput per Node}}, \frac{\text{Target Throughput}}{\text{Consumer Throughput per Node}}\right)$$
* Set partition counts to accommodate target consumer parallelism (e.g., 20 partitions support up to 20 concurrent consumer instances in a consumer group).

---

### How do you handle consumer lag?
1. **Scale Consumer Instances**: Add consumer instances to the consumer group up to the total partition count of the topic.
2. **Increase Consumer Processing Throughput**: Use worker thread pools inside consumer applications to decouple message consumption from downstream I/O processing.
3. **Tune Consumer Fetch Sizes**: Adjust `fetch.min.bytes` and `max.poll.records` to process messages in larger, more efficient batches.

---

### What happens when a Kafka consumer fails?
The consumer group coordinator detects the missing heartbeat (`session.timeout.ms`). It triggers a **Consumer Group Rebalance**, revoking partitions assigned to the failed consumer and reassigning them to surviving consumers in the group.

---

### Explain offset management and offset commits.
* Offsets represent a consumer's read position within a partition, recorded in the internal `__consumer_offsets` topic.
* **Sync vs Async Commits**:
  * `commitSync()` blocks until the broker acknowledges the commit; safe, but introduces latency.
  * `commitAsync()` commits offsets asynchronously without blocking; faster, but requires error handling to avoid out-of-order offset commits.

---

### How do you integrate Kafka with Hadoop, Hive, and Spark Structured Streaming?
* **Ingestion to Storage**: Use **Spark Structured Streaming** to consume events from Kafka and write them directly to Delta Lake or HDFS in micro-batches:
  ```python
  spark.readStream.format("kafka") \
       .option("kafka.bootstrap.servers", "broker1:9092") \
       .option("subscribe", "transactions") \
       .load() \
       .writeStream.format("delta") \
       .option("checkpointLocation", "hdfs:///checkpoints/txns") \
       .table("bronze_transactions")
  ```

---

### How do you handle duplicate and out-of-order events?
* **Out-of-Order Handling**: Define **Watermarks** in streaming engines to process events based on event-time timestamps rather than processing time:
  ```python
  df.withWatermark("eventTime", "2 hours") \
    .groupBy(window("eventTime", "10 minutes"), "accountId").count()
  ```
* **Deduplication**: Use deterministic transaction IDs with `.dropDuplicates(["transactionId", "eventTime"])` within the watermark window.

---

### What are schema registries and schema evolution?
* **Schema Registry**: A centralized service storing Avro/JSON schemas used by producers and consumers.
* **Compatibility Modes**:
  * *Backward*: Newer consumers can read records written by older producers (adding optional fields).
  * *Forward*: Older consumers can read records written by newer producers (deleting optional fields).
  * *Full*: Supports both backward and forward compatibility.

---

### How do you design a replayable streaming pipeline?
1. Set long message retention periods on Kafka topics (e.g., 7–14 days).
2. Store checkpoints and raw landed events in append-only Bronze Delta tables.
3. To replay: reset consumer group offsets back to a specific timestamp or offset:
   ```bash
   kafka-consumer-groups --bootstrap-server broker:9092 --group analytics-group \
     --reset-offsets --to-datetime 2026-03-25T00:00:00.000 --topic transactions --execute
   ```

---

### How do you handle late-arriving events and event-time processing?
* Track event arrival times using **Watermarks**. Events arriving with timestamps older than the watermark boundary are safely dropped or routed to a dead-letter quarantine table for manual reconciliation.

---

### What is the difference between event time and processing time?
* **Event Time**: The timestamp embedded within the record when the event originally occurred at the source device.
* **Processing Time**: The local clock time on the worker node when the stream processing engine receives and processes the record.

---

### How do you achieve reliable delivery from Kafka into a data lake?
Use an **Idempotent Storage Sink Pattern**:
1. Stream from Kafka using an exactly-once framework (Spark Structured Streaming).
2. Direct writes to transactional storage formats (**Delta Lake** or **Apache Iceberg**) that use write-ahead logs to commit micro-batches atomically alongside checkpoint offset updates.

---

### Design a real-time pipeline processing one million events per second.

```
[ 1,000,000 Events/sec Influx ]
                |
                v
[ Edge Ingestion Load Balancers ]
                |
                v
[ Apache Kafka Cluster ]
  - 100 Partitions across 15 Brokers
  - Compression: Snappy; `acks=1` or `acks=all`
  - Retention: 72 hours
                |
                v
[ Apache Spark Structured Streaming (Running on YARN / K8s) ]
  - 20 Multi-core Worker Nodes
  - Trigger Interval: 5-second Micro-batches
  - Vectorized JSON Parsing via Apache Arrow
                |
                v
[ Delta Lake / Apache Iceberg on HDFS ]
  - Bronze Tier: Append-only raw partition logs
  - Liquid Clustering enabled (`CLUSTER BY (event_date, event_type)`)
```

---

## 8. Data Lake, Data Warehouse & File Formats

### Explain the differences between a data lake, data warehouse, and lakehouse.
* **Data Lake**: Raw, highly scalable storage repository holding structured, semi-structured, and unstructured data at low cost. Lacks built-in ACID guarantees and fine-grained indexing.
* **Data Warehouse**: Curated, highly indexed relational database optimized for fast SQL queries and business intelligence. Expensive to scale; restricted to structured data.
* **Lakehouse**: Modern hybrid architecture. Combines the low-cost, scalable storage of a data lake with the ACID transactions, schema enforcement, and query performance of a data warehouse (e.g., Delta Lake, Apache Iceberg).

---

### How would you design a raw, cleansed, curated, and serving-layer architecture?
```
Raw (Bronze)       ===> Cleansed (Silver)     ===> Curated (Gold)       ===> Serving Marts
- Append-only           - Standardized types       - Dimensional models      - Low-latency cache
- Unmodified source     - Quarantined bad data     - Star schemas            - BI Dashboards
- Schema-on-read        - Deduplicated records     - Domain aggregates       - ML Models
```

---

### Compare Parquet and ORC for analytical workloads.
* Both are columnar, splittable formats with dictionary encoding, run-length encoding, and min/max statistics for data skipping.
* **ORC**: Deeply integrated with Apache Hive and Tez; features lightweight stripe indexes and bit-packing optimizations.
* **Parquet**: Broader cross-platform ecosystem support (Spark, Impala, Presto, Snowflake, BigQuery); optimized for deeply nested schemas.

---

### What are compression codecs such as Snappy, Gzip, and Zstandard?
* **Snappy**: Low CPU overhead, fast compression and decompression; ideal for intermediate shuffle states and active analytical tables.
* **Gzip**: High compression ratio, but CPU-intensive and non-splittable in raw format; ideal for cold, long-term archival storage.
* **Zstandard (Zstd)**: Modern codec offering flexible compression ratios comparable to Gzip with speeds comparable to Snappy.

---

### How do you choose partition columns for a data lake?
* Choose columns that are frequently used in query filters and have **low-to-moderate cardinality** ($<1{,}000$ unique values, e.g., `year`, `month`, `region`).
* *Avoid*: High-cardinality columns like `customer_id` or timestamp values, which cause partition explosion and small-file sprawl.

---

### What are the trade-offs of partitioning by date, customer, or region?
* **By Date**: Natural alignment for ETL pipelines and data retention policies; even distribution across daily intervals.
* **By Customer**: High risk of extreme data skew and partition explosion; only suitable for multi-tenant systems with few large customers.
* **By Region**: Low cardinality, but prone to data skew (e.g., larger operational regions produce vastly more data than smaller ones).

---

### How do you handle schema drift from upstream systems?
1. Enable schema evolution in the ingestion framework (`mergeSchema=true` in Spark).
2. Use an unparsed rescue column (`_rescued_data`) to capture unexpected fields without failing ingestion pipelines.
3. Validate schemas against an enterprise schema registry to flag breaking changes (e.g., column data type conversions).

---

### How do you implement incremental loads and change data capture (CDC)?
1. **CDC Ingestion**: Extract change logs (inserts, updates, deletes) from source database WALs using tools like Debezium or Oracle GoldenGate.
2. **Reconciliation**: Ingest change logs into a Silver Delta/Iceberg table and apply changes using `MERGE INTO`:
   ```sql
   MERGE INTO target_table AS t
   USING cdc_updates AS s
   ON t.id = s.id
   WHEN MATCHED AND s.op = 'D' THEN DELETE
   WHEN MATCHED THEN UPDATE SET t.val = s.val, t.updated_at = s.ts
   WHEN NOT MATCHED THEN INSERT (id, val, updated_at) VALUES (s.id, s.val, s.ts);
   ```

---

### What is the difference between full refresh and incremental processing?
* **Full Refresh**: Truncates and rebuilds the target table from scratch on every run. Computationally expensive ($O(N)$ growth), but easy to implement and maintain.
* **Incremental Processing**: Identifies and processes only new or modified rows since the last high-watermark run ($O(\Delta)$). Requires robust state tracking, deduplication, and update logic.

---

### How do you handle deletes and updates in an append-oriented data lake?
1. Use modern ACID table formats (**Delta Lake**, **Apache Iceberg**) that manage copy-on-write or merge-on-read operations natively.
2. In raw HDFS environments, write incremental delta partitions and periodically run batch compaction jobs to merge changes into current base files.

---

### How would you implement data retention and archival policies?
1. **HDFS Storage Tiering**: Define lifecycle policies to move older partitions from `HOT` (SSD/SAS) to `COLD` or `ARCHIVE` tiers backed by high-density disks.
2. **Automated Partition Purging**: Run scheduled maintenance workflows that drop partitions past the agreed retention window (e.g., older than 7 years):
   ```sql
   ALTER TABLE telemetry_events DROP IF EXISTS PARTITION (year < 2019);
   ```

---

### How do you ensure idempotency in ETL pipelines?
* Use deterministic overwrite patterns targeting explicit partition bounds:
  ```python
  df.write.mode("overwrite") \
    .option("replaceWhere", "event_date = '2026-03-30'") \
    .saveAsTable("sales_fact")
  ```
* Ensure upstream sources and downstream writes use transactional state tracking to avoid writing duplicate records on retry.

---

### What strategies help manage small files in a data lake?
* **Compaction Workflows**: Run scheduled compaction jobs to rewrite small files into 128 MB or 256 MB blocks.
* **Auto-Compaction During Ingestion**: Enable auto-compaction and optimized writes in table formats:
  ```sql
  ALTER TABLE transactions SET TBLPROPERTIES (
    'delta.autoOptimize.optimizeWrite' = 'true',
    'delta.autoOptimize.autoCompact' = 'true'
  );
  ```

---

### How do you design historical backfills without disrupting daily ingestion?
1. **Isolated Compute Capacity**: Run backfill pipelines on a dedicated YARN queue to prevent resource starvation on daily production pipelines.
2. **Explicit Partition Overwrites**: Target historical partitions explicitly without modifying current partitions.
3. **Decouple Downstream Triggers**: Pause downstream summary aggregations until the entire backfill window has completed and been validated.

---

### How do you validate data quality across multiple processing layers?
* **Declarative Quality Rules**: Define data expectations using frameworks like Great Expectations or Delta Live Tables:
  ```python
  @dlt.expect_or_drop("valid_amount", "amount >= 0")
  @dlt.expect_or_fail("valid_key", "account_id IS NOT NULL")
  ```
* **Automated Reconciliation**: Run automated post-load audits comparing row counts and hash checksums between source and target layers.

---

## 9. Data Modeling & SQL

### Explain star schema versus snowflake schema.
* **Star Schema**: Centered fact table connected directly to denormalized dimension tables. Contains redundant data in dimensions, but requires fewer joins, resulting in faster query performance.
* **Snowflake Schema**: Normalized dimension tables split into hierarchical sub-tables (e.g., `Product` $\rightarrow$ `Subcategory` $\rightarrow$ `Category`). Reduces data redundancy, but introduces multi-table joins that can degrade analytical query performance.

---

### What are slowly changing dimensions (SCD Types 1, 2, and 3)?
* **SCD Type 1 (In-Place Overwrite)**: Overwrites the old attribute value with the new value. Retains no historical tracking.
* **SCD Type 2 (History Row Tracking)**: Appends a new record with updated values, maintaining history using metadata columns: `start_date`, `end_date`, and `is_current_flag`.
* **SCD Type 3 (Previous Column Tracking)**: Adds a new column to store the immediately preceding value (e.g., `current_address`, `previous_address`). Tracks limited history.

---

### How would you design fact and dimension tables for a large enterprise warehouse?
* **Fact Tables**: Design around grain declarations (e.g., one row per individual sales line item). Store foreign surrogate keys linking to dimension tables alongside additive numeric metrics (`quantity`, `net_amount`).
* **Dimension Tables**: Contain descriptive context (`customer_profile`, `product_catalog`). Use surrogate keys as primary keys to insulate the warehouse from source system natural key changes.

---

### Explain surrogate keys versus natural keys.
* **Natural Key**: Business key assigned by source systems (e.g., Social Security Number, National ID, SKU code). Prone to format changes, reassignments, or system migrations.
* **Surrogate Key**: An internally generated, sequential integer or stable hash (`xxhash64`) managed entirely by the data warehouse. Decouples the warehouse schema from operational source systems.

---

### How do you handle duplicate records and deduplication at scale?
* Use window functions over business keys and event timestamps to select the most recently updated record:
  ```sql
  WITH ranked_records AS (
    SELECT *, ROW_NUMBER() OVER(PARTITION BY order_id ORDER BY last_modified_time DESC) as rn
    FROM bronze_orders
  )
  SELECT * EXCEPT(rn) FROM ranked_records WHERE rn = 1;
  ```

---

### Write SQL to identify duplicate records using window functions.
```sql
SELECT * FROM (
  SELECT 
    user_id, email, updated_at,
    COUNT(*) OVER(PARTITION BY email) as occurrences,
    ROW_NUMBER() OVER(PARTITION BY email ORDER BY updated_at DESC) as rank_order
  FROM users
) t
WHERE occurrences > 1;
```

---

### Find the second-highest salary without using LIMIT.
```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```
*Alternative (using Dense Rank)*:
```sql
WITH ranked_salaries AS (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
)
SELECT salary FROM ranked_salaries WHERE rnk = 2;
```

---

### Find the latest record per customer from a history table.
```sql
WITH customer_history AS (
  SELECT 
    customer_id, transaction_id, amount, transaction_timestamp,
    ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY transaction_timestamp DESC) as rn
  FROM customer_transactions
)
SELECT customer_id, transaction_id, amount, transaction_timestamp
FROM customer_history
WHERE rn = 1;
```

---

### Explain ROW_NUMBER(), RANK(), and DENSE_RANK().

| Value (Score) | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` | Explanation |
| :--- | :--- | :--- | :--- | :--- |
| **100** | 1 | 1 | 1 | Unique rank per record |
| **100** | 2 | 1 | 1 | Ties share the same rank |
| **90** | 3 | 3 | 2 | `RANK()` skips positions; `DENSE_RANK()` does not |
| **80** | 4 | 4 | 3 | Next distinct rank assigned |

---

### How do you optimize a query involving multiple large-table joins?
1. Filter and project data as early as possible using Common Table Expressions (CTEs) before joining.
2. Ensure join keys are partitioned and bucketed identically across tables.
3. Broadcast smaller dimension tables using join hints:
   ```sql
   SELECT /*+ BROADCAST(dim_stores) */ *
   FROM fact_sales f JOIN dim_stores d ON f.store_id = d.store_id;
   ```

---

### Explain anti joins, semi joins, and their use cases.
* **Left Semi Join**: Returns rows from the left table that have matching keys in the right table, without duplicating rows or loading right-table columns into memory.
  * *Use Case*: Correlated existence checks (`WHERE EXISTS (...)`).
* **Left Anti Join**: Returns rows from the left table that have **no** matching keys in the right table.
  * *Use Case*: Identifying missing records, dropped customers, or unmatched transactions.

---

### How do you implement SCD Type 2 using Spark SQL or Hive SQL?
```sql
MERGE INTO silver.dim_customer AS target
USING (
  -- Source updates unioned with dummy records to close out historical rows
  SELECT customer_id, name, address, current_date() as effective_date, true as is_current
  FROM staging_customer_updates
) AS source
ON target.customer_id = source.customer_id AND target.is_current = true
WHEN MATCHED AND target.address <> source.address THEN
  UPDATE SET target.is_current = false, target.end_date = source.effective_date
WHEN NOT MATCHED THEN
  INSERT (customer_id, name, address, start_date, end_date, is_current)
  VALUES (source.customer_id, source.name, source.address, source.effective_date, NULL, true);
```

---

### How do you reconcile source and target datasets containing billions of rows?
1. Compare aggregate row counts and grouped checksums:
   ```sql
   SELECT COUNT(*), SUM(xxhash64(id, amount, status)) AS row_hash_sum
   FROM target_table WHERE partition_date = '2026-03-30';
   ```
2. Run two-way anti-joins on business keys to flag missing or unmatched records between source and target tables.

---

### How do you process late-arriving dimensions?
* **Inferred Member Pattern**: Insert a placeholder dimension record using the foreign key present in the fact record, populating descriptive attributes with `'Unknown'` and flagging the row as inferred.
* When the dimension details arrive later, update the placeholder record in place or write a new SCD Type 2 entry without re-processing historical fact records.

---

### How would you design a reusable metadata-driven ETL framework?
* Maintain a central control database storing ingestion parameters: `source_uri`, `target_table`, `watermark_column`, `load_type`, and `active_flag`.
* Pipeline engines read configuration parameters dynamically, construct extraction queries, run schema validations, and update high-watermark timestamps upon successful commits.

---

## 10. Hadoop Security & Governance

### Explain Kerberos authentication in Hadoop.

```
Client App                   Kerberos KDC (AS / TGS)                 Hadoop Service (NN / RM)
    |                                   |                                        |
    |-- 1. AS-REQ (Principal + Keytab)->|                                        |
    |<- 2. AS-REP (Ticket Granting Tkt)-|                                        |
    |                                   |                                        |
    |-- 3. TGS-REQ (TGT + Service Name) |                                        |
    |<- 4. TGS-REP (Service Ticket) ----|                                        |
    |                                                                            |
    |-- 5. Mutual Authenticate (Sends Service Ticket) -------------------------->|
    |<- 6. Connection Established (Delegation Token Granted) -------------------|
```

---

### What is the role of NameNode delegation tokens?
* After authenticating with Kerberos via the KDC, the client requests a lightweight **Delegation Token** from the NameNode.
* The client passes this token to YARN containers and distributed executors. Worker tasks authenticate against the NameNode using the delegation token, avoiding thousands of simultaneous Kerberos KDC authentication requests during large distributed jobs.

---

### Explain Apache Ranger versus Apache Sentry.
* **Apache Sentry**: Early authorization framework for Hadoop; limited to Hive and Impala SQL access rules. (Now largely deprecated).
* **Apache Ranger**: Enterprise-standard governance framework. Provides centralized, fine-grained access control policies across all Hadoop ecosystem components (HDFS, Hive, YARN, Kafka, HBase, Knox), supporting tag-based masking, row filtering, and audit logging.

---

### How do you implement row-level and column-level access control?
* Using **Apache Ranger**:
  * **Column Masking**: Configure policies to replace sensitive fields (e.g., SSNs, credit cards) with hashes, nulls, or partial masks (`XXXX-1234`) based on the user's LDAP group membership.
  * **Row Filtering**: Define filter predicates (e.g., `sales_region = 'EMEA'`) in Ranger table policies, restricting query results to rows authorized for that user.

---

### How do you secure data in transit and at rest?
* **Data at Rest**:
  * Use **HDFS Transparent Encryption Zones (KTS/KMS)**. Data is encrypted using AES-256 before writing to disk and decrypted upon read.
* **Data in Transit**:
  * Enable TLS/SSL on web interfaces (NameNode UI, YARN UI).
  * Configure SASL for RPC communication and encrypt DataNode data transfers:
    ```xml
    <property>
      <name>dfs.encrypt.data.transfer</name>
      <value>true</value>
    </property>
    ```

---

### Explain HDFS encryption zones.
An **Encryption Zone** is an HDFS directory where every file is encrypted upon write and decrypted upon read.
* **KMS/KTS Handshake**: The NameNode contacts the Hadoop Key Management Server (KMS) to fetch an Encrypted Data Encryption Key (EDEK). The client decrypts the EDEK using the zone key and encrypts data blocks locally before streaming them to DataNodes. DataNodes store encrypted blocks directly on disk.

---

### What is Hadoop proxy-user impersonation?
Allows trusted superuser services (e.g., HiveServer2, Hue, Oozie) to authenticate using their own service keytab and execute queries on behalf of the connected end user:
```xml
<property>
  <name>hadoop.proxyuser.hive.hosts</name>
  <value>*</value>
</property>
<property>
  <name>hadoop.proxyuser.hive.groups</name>
  <value>analytics_users</value>
</property>
```

---

### How do you manage service principals and keytabs?
1. Provision unique Kerberos service principals per service daemon (e.g., `nn/host@REALM`, `dn/host@REALM`).
2. Export keytab files securely to host-local directories with restricted file permissions (`chmod 400`, owned by the service user).
3. Automate keytab distribution, rotation, and secret management using configuration management tools like Ansible, Puppet, or HashiCorp Vault.

---

### How do you troubleshoot Kerberos authentication failures?
1. Enable Java Kerberos security debugging:
   ```bash
   export HADOOP_OPTS="-Dsun.security.krb5.debug=true"
   ```
2. Verify ticket cache and keytab validity:
   ```bash
   klist -e -k /etc/security/keytabs/hdfs.headless.keytab
   kinit -kt /etc/security/keytabs/hdfs.headless.keytab hdfs-cluster@REALM
   ```
3. Check for clock drift across nodes: Kerberos tokens fail if NTP clock skews exceed 5 minutes (`Clock skew too great (37)`).

---

### How do you audit access to sensitive datasets?
* Enable **Apache Ranger Auditing** to stream access logs directly to **Apache Solr** or an **Elasticsearch** cluster.
* Audit events capture user identity, accessed resource paths, client IP, action type (`READ`/`WRITE`), permission status (`GRANTED`/`DENIED`), and the specific policy rule evaluated.

---

### How would you implement PII masking and data classification?
1. Integrate **Apache Atlas** with **Apache Ranger**:
   * Tag sensitive columns in Atlas with classifications like `PII` or `CONFIDENTIAL`.
2. Configure **Tag-Based Policies in Ranger**:
   * Create an authorization rule applying dynamic masking or redaction to any column carrying the `PII` tag, applying consistent access rules across Hive, Spark, and Trino.

---

### How do you enforce least-privilege access across a multi-tenant data platform?
1. Disable public POSIX permissions (`chmod 700`) across all HDFS directories.
2. Manage all permissions centrally in Apache Ranger using LDAP/Active Directory group memberships.
3. Configure resource quotas on YARN queues to prevent any single tenant from monopolizing cluster compute.

---

## 11. Production Support & Performance Troubleshooting

### A daily ETL job that usually takes 30 minutes now takes four hours. How would you investigate?
1. **Check Input Data Volumes**: Review ingestion metrics to determine if incoming data spiked abnormally.
2. **Review Resource Contention**: Open the YARN UI to check if the job's queue was throttled or starved by concurrent high-priority jobs.
3. **Inspect the Execution Graph**: Identify the specific hanging stage and look for:
   * **Data Skew**: A few tasks processing significantly higher byte counts.
   * **Spill**: High disk and memory spill during shuffle operations.
4. **Inspect Node Health**: Check if specific worker nodes suffered hardware degradation, dead disks, or high garbage collection pauses.

---

### A Spark job fails with executor OOM after processing 70% of the data. What steps would you take?
1. Check the YARN error log to determine whether the failure was a JVM heap exhaustion (`Java heap space`) or container overhead kill (`Exit code 137`).
2. If **Heap Exhaustion**: Increase `spark.sql.shuffle.partitions` to reduce per-partition data sizes, or increase `spark.executor.memory`.
3. If **Container Overhead Kill**: Increase `spark.executor.memoryOverhead` to give off-heap buffers and native libraries more headroom.
4. Check for data skew on wide transformations and apply salting to hot keys.

---

### HDFS utilization reaches 95%. How do you prevent an outage?
1. **Immediate Emergency Triage**:
   * Purge expired files from HDFS Trash directories (`/user/*/.Trash`).
   * Clean transient temporary directories (`/tmp`, `/app-logs`).
2. **Remove Orphaned Snapshots**: Drop historical snapshots retaining deleted blocks.
3. **Reduce Replication on Non-Critical Data**: Temporarily reduce the replication factor on staging tables from 3 to 2:
   ```bash
   hdfs dfs -setrep -R 2 /data/staging/
   ```
4. **Balance Storage**: Run the HDFS Balancer to redistribute blocks from full DataNodes to less-utilized nodes.

---

### A Hive query runs successfully in development but fails in production. How do you debug it?
1. **Compare Datasets**: Development environments usually run on small datasets; verify if production data volumes are triggering memory limits.
2. **Check Configuration Profiles**: Compare Hive and Tez memory settings between environments (`hive.tez.container.size`, `hive.auto.convert.join.noconditionaltask.size`).
3. **Verify Ranger Policies**: Check whether the user is hitting fine-grained permission denials, row filters, or missing column privileges in production.

---

### A YARN queue has pending jobs despite apparently available cluster resources. What do you check?
1. **Max AM Resource Limit**: Check if the queue's ApplicationMaster resource allocation cap has been reached (`maximum-am-resource-percent`).
2. **User Limits**: Verify whether the submitting user has reached their individual concurrency limit (`user-limit-factor`).
3. **Resource Fragmentation**: Check if remaining cluster resources are fragmented into slices too small to satisfy the application's minimum container request (e.g., free memory is distributed across nodes in 1 GB chunks, but the job requests 4 GB containers).

---

### A single reducer runs for 90 minutes while all others finish in five minutes. How do you resolve the issue?
* **Root Cause**: Severe data skew routing a massive volume of records with the same key to a single reducer.
* **Resolution**:
  1. Inspect the key distribution to identify the skewed value (often nulls, empty strings, or defaults).
  2. Filter or handle null keys separately before running the join or aggregation.
  3. Apply **key salting** to append random prefixes to the skewed key, distributing records across multiple reducers, and run a secondary merge step.

---

### A NameNode is experiencing frequent long garbage-collection pauses. How do you investigate?
1. Check JVM heap utilization using `jstat -gcutil <pid> 1000`.
2. Inspect the filesystem namespace size (`hdfs dfsadmin -report`). If total objects exceed 300–500 million, the NameNode heap is under pressure.
3. Switch the NameNode garbage collector to **G1GC** and adjust pause targets:
   ```bash
   -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -XX:InitiatingHeapOccupancyPercent=45
   ```
4. Use the Offline Image Viewer (OIV) to identify directories containing millions of small files and run consolidation jobs.

---

### Kafka consumer lag increases continuously during peak traffic. How do you identify the bottleneck?
1. **Check Consumer Thread State**: Use thread dumps (`jstack`) to verify if consumer threads are blocked on downstream database calls or slow disk I/O.
2. **Check Sink Latency**: Measure write latency on the downstream storage sink (HDFS, database).
3. **Evaluate Partition Concurrency**: If the consumer group has fewer active instances than the topic's partition count, spin up additional consumer instances to parallelize ingestion.

---

### A pipeline processes the same business data twice after a restart. How would you make it idempotent?
1. **Atomic Partition Overwrites**: Use overwrite modes targeting explicit partition directories instead of raw appends.
2. **Transactional Table Formats**: Use Delta Lake or Apache Iceberg with deterministic `MERGE INTO` operations matching on business keys.
3. **Transactional Commit Logs**: Rely on consumer offset checkpoints saved atomically alongside target data commits.

---

### A source schema changes unexpectedly and breaks downstream jobs. How would you design resilience?
* Use an **Unparsed Rescue Column** (`_rescued_data`) to capture unexpected or malformed fields without failing ingestion.
* Implement **Schema Evolution**: Configure ingestion pipelines to add newly detected columns dynamically (`mergeSchema=true`).
* Use an **Enterprise Schema Registry** on streaming inputs to catch and flag breaking changes before they reach storage.

---

### A cluster upgrade causes a performance regression. How would you isolate the cause?
1. **Compare Configurations**: Diff cluster configuration files (`hdfs-site.xml`, `yarn-site.xml`, `spark-defaults.conf`) against baseline backups.
2. **Inspect Engine Query Plans**: Compare physical execution plans generated before and after the upgrade to check for join strategy regressions.
3. **Evaluate Resource Allocation**: Check if new default settings altered memory limits, thread pools, or cgroup CPU quotas.

---

### How do you establish SLAs, alerts, dashboards, and incident escalation for critical pipelines?
1. **Define Measurable SLOs**: Set explicit data freshness and completion targets (e.g., "Gold Sales table must refresh within 60 minutes of UTC midnight").
2. **Automated Monitoring**: Use platform tools (Prometheus, Grafana) and pipeline event listeners to track runtimes against thresholds.
3. **Tiered Alert Routing**: Route early warnings (70% SLA threshold) to internal team channels; route hard SLA breaches directly to on-call engineers via PagerDuty.

---

## 12. Architecture & System Design Scenarios

### Scenario 1: Enterprise Data Lake (50 TB Daily Influx)
```
+---------------------------------------------------------------------------------------------------+
| 50 TB/DAY INGESTION TIER                                                                          |
|  - Batch Ingestion: Optimized `distcp` and Kafka Connect connectors                               |
|  - Real-time Streams: Apache Kafka (120 Partitions, Snappy compression)                           |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
| STORAGE ARCHITECTURE (HDFS 3.x with Heterogeneous Tiering)                                        |
|  - Storage Redundancy: RS-6-3 Erasure Coding on data older than 14 days (50% overhead vs 200%)     |
|  - Tiering Policy: HOT (NVMe/SSD) for current day; WARM (JBOD HDD) for 90 days; COLD for Archive  |
|  - Layout: Partition by date (`dt=YYYY-MM-DD`); cluster by domain key (`CLUSTER BY account_id`)   |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
| GOVERNANCE, SECURITY & METASTORE                                                                 |
|  - Authentication: Active Directory integration via Kerberos + Apache Knox Gateway                |
|  - Authorization: Apache Ranger tag-based policies synchronized with Apache Atlas metadata        |
|  - Processing Framework: Spark Structured Streaming & Delta Lake ACID transactions                |
+---------------------------------------------------------------------------------------------------+
```

---

### Scenario 2: Real-Time Fraud Detection (Sub-Second Latency)
```
[ Point of Sale Transactions ] ===> [ Apache Kafka (Partitioned by Account Hash) ]
                                                   |
                                                   v
                         [ Apache Spark Streaming / Apache Flink Engine ]
                         - In-Memory State: RocksDB State Store
                         - Watermarking: 15-minute allowed event-time lag
                         - Feature Store Enrichment: In-memory lookup cache
                                                   |
                         +-------------------------+-------------------------+
                         | (Match Fraud Criteria)                            | (Legitimate Event)
                         v                                                   v
          [ Kafka Fraud Alert Topic ]                       [ HDFS Long-Term Audit Lake ]
          - Latency SLA: < 2 seconds                        - Delta Lake Bronze Archive
```

---

### Scenario 3: Migrating a 2 PB Legacy Hadoop Cluster to a Modern Lakehouse
1. **Workload & Metadata Inventory**: Map all active Hive tables, daily scheduled batch jobs, and user access patterns.
2. **Baseline Data Migration**: Replicate historical data in bulk using optimized `distcp` with bandwidth caps to avoid saturating production switches.
3. **Incremental Sync**: Run incremental `distcp` synchronization runs targeting updated partitions.
4. **Dual-Run Validation**: Execute daily production jobs in parallel across both environments, validating row counts, metrics, and checksums.
5. **Cutover**: Point BI dashboards and user queries to the new platform and decommission the legacy cluster.

---

### Scenario 4: Performance Optimization for a 500-Job ETL Platform
1. **Identify the Critical Path**: Map workflow dependencies to identify the sequence of dependent jobs that determines total end-to-end pipeline runtime.
2. **Mitigate Data Skew**: Address skewed joins by salting hot keys and converting viable Sort-Merge Joins to Broadcast Joins.
3. **Reclaim Stranded Capacity**: Standardize container memory sizes, enforce preemption on ad-hoc queues, and use AQE to coalesce small shuffle partitions automatically.

---

### Scenario 5: Metadata-Driven ETL Framework
* Build an operational database storing table configurations, extraction SQL, incremental watermark columns, and schema rules.
* Standardized, parameter-driven Spark ingestion pipelines read configurations dynamically, validate incoming rows against schema rules, log audit metrics, and handle checkpointing without requiring custom pipeline code per table.

---

### Scenario 6: Disaster Recovery for a Business-Critical Hadoop Environment
* **RPO & RTO Targets**: $\text{RPO} \le 1\text{ hour}$, $\text{RTO} \le 4\text{ hours}$.
* **Active-Passive Architecture**: Replicate Gold and Silver datasets asynchronously to a secondary cluster using continuous replication tools or scheduled incremental `distcp` jobs.
* **Metastore Sync**: Mirror Hive Metastore and Apache Ranger policies to the secondary site. In the event of a primary site failure, redirect application DNS records to the standby cluster.

---

## 13. Leadership & Architecture Decision-Making

### How do you choose between Hadoop MapReduce, Spark, and Flink?
* **MapReduce**: Legacy batch processing. Use only for maintenance of existing legacy systems or simple batch transformations where compute efficiency is not a priority.
* **Apache Spark**: Modern enterprise standard for batch ETL, large-scale data transformations, graph processing, and micro-batch streaming.
* **Apache Flink**: Best choice for true event-driven, low-latency streaming applications ($<50\text{ ms}$) requiring complex event processing and fine-grained state management.

---

### When would you recommend a data warehouse instead of a Hadoop data lake?
* Recommend a **Data Warehouse** when workloads consist strictly of structured relational data, require low-latency interactive SQL queries for large numbers of concurrent BI users, and can justify higher storage costs.
* Recommend a **Data Lake / Lakehouse** when the organization processes diverse data types (unstructured, semi-structured, audio, logs), requires machine learning and streaming support, and needs cost-effective scalability for petabyte-scale data.

---

### How do you estimate infrastructure cost for a new data platform?
1. Calculate **Storage Requirements**: Factor in raw ingestion volumes, replication overhead, indexing margins, and annual data growth.
2. Calculate **Compute Requirements**: Model peak workload concurrency, batch ETL completion windows, and memory-to-core ratios.
3. Factor in **Software & Licensing**: Include support contracts (e.g., Cloudera, Databricks), cloud data egress charges, and operational staffing costs.

---

### How do you conduct architecture reviews and evaluate technical risks?
* Use **Architecture Decision Records (ADRs)** to document context, evaluated alternatives, and agreed trade-offs.
* Evaluate designs against core architecture pillars: **Scalability**, **Reliability**, **Security & Compliance**, **Operational Maintainability**, and **Cost Efficiency**.
* Identify potential failure modes early using proof-of-concept benchmarks on representative production data volumes.

---

### How do you manage disagreements between application teams and data engineering teams?
* Anchor discussions around measurable business requirements, SLAs, and data contracts rather than personal tool preferences.
* Run data-driven proof-of-concept tests comparing conflicting approaches against objective criteria (runtime, cost, complexity, maintainability).

---

### Describe a major production incident you resolved and the preventive measures you implemented.
* **Incident**: Production NameNode became unresponsive during month-end batch processing, causing cluster-wide task failures.
* **Root Cause**: An upstream ingestion script failed and wrote millions of 1 KB files into HDFS, exhausting NameNode heap space and triggering prolonged garbage collection pauses.
* **Remediation**: Force-failed the NameNode over to the Standby node, applied an emergency heap increase, and quarantined the offending directory.
* **Prevention**: Enforced HDFS directory file count quotas, deployed small-file compaction jobs, and added alerting for rapid metadata growth.

---

### How do you mentor junior engineers and establish coding standards?
* Establish standardized, production-ready project templates covering logging, testing, and deployment configurations.
* Run structured peer code reviews focused on architectural principles and knowledge sharing rather than stylistic nitpicks.
* Pair junior engineers with senior staff on production troubleshooting and architecture design tasks.

---

### How do you define platform SLAs, SLOs, and operational KPIs?
* **SLA (Service Level Agreement)**: The contractual commitment made to business stakeholders (e.g., "Critical financial reports will be updated by 6:00 AM daily").
* **SLO (Service Level Objective)**: The internal target the engineering team works toward (e.g., "Pipeline completes within 45 minutes of midnight $99.5\%$ of the time").
* **Operational KPIs**: Metrics used to track platform health: cluster utilization, queue wait times, task retry frequencies, and storage growth rates.

---

### How do you prioritize technical debt against new feature delivery?
* Quantify the business cost of technical debt: measure developer time lost to workarounds, infrastructure costs from inefficient code, and SLA breach risks.
* Allocate a fixed percentage of each sprint (e.g., $15\%–20\%$) to technical debt reduction and platform maintenance, grouping debt reduction work alongside related business feature releases.

---

### How would you justify a migration from an on-premises Hadoop cluster to a cloud-based lakehouse?
* **Total Cost of Ownership (TCO)**: Replace fixed on-premises hardware and hardware refresh cycles with elastic cloud compute that scales down during off-peak hours.
* **Operational Agility**: Shift engineering time from low-level cluster administration and disk replacements to delivering analytics and business logic.
* **Modern Capabilities**: Gain native access to serverless compute, managed AI/ML frameworks, and decoupled storage-compute architectures.

---

### How do you ensure architectural decisions support scalability, maintainability, security, and cost efficiency?
* **Decouple Storage and Compute**: Allows storage and compute to scale independently based on demand.
* **Enforce Data Governance from Day One**: Use centralized identity management, fine-grained access control, and automated data classification.
* **Standardize Frameworks and Tooling**: Limit the number of supported pipeline frameworks to reduce operational complexity and make codebases easier to maintain across teams.

---

### Describe an architecture decision you made that did not work as expected. What did you change?
* **Context**: Implemented an aggressive HDFS dynamic partitioning strategy across a high-cardinality customer dimension to optimize read performance for a specific dashboard.
* **Failure Mode**: The pipeline created tens of thousands of tiny files and directories daily, exhausting NameNode memory and slowing down unrelated jobs across the cluster.
* **Correction**: Refactored the storage layout to partition by date only, using bucketing on the customer key within each partition. Consolidated historical partitions using scheduled compaction jobs to restore NameNode health.