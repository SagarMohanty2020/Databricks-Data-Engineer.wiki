# Enterprise Data Engineering & Architecture Interview Compendium
### Senior / Staff / Principal Data Engineer & Architect (10+ Years Experience)
*Focus Areas: Apache Airflow, Apache Kafka, Apache Iceberg, Apache Spark, Lakehouse Design, Distributed Systems, Production Troubleshooting*

---

## Part 1: Apache Airflow – Workflow Orchestration and Scheduling (55 Questions)

### A. Architecture and Fundamentals

#### 1. Explain Apache Airflow architecture and its major components.
Airflow is an orchestration engine consisting of five decoupled core components:
*   **Webserver (Flask + Gunicorn):** Stateless UI for workflow inspection, triggering runs, viewing logs, and RBAC control. Queries the metadata DB directly.
*   **Scheduler:** Multi-threaded Daemon that evaluates DAG definitions, polls DAG runs, parses intervals, identifies runnable task instances, and offloads them to the executor.
*   **DAG File Processor:** Separate process (isolated since Airflow 2.0/2.3) that executes Python code in DAG files to populate the `SerializedDagModel` and `DagModel` tables.
*   **Executor:** The execution mechanism plug-in (Celery, Kubernetes, Local) running inside the Scheduler process to coordinate task dispatches.
*   **Worker:** The actual compute environment executing the `TaskInstance` (Celery worker node, ephemeral K8s Pod).
*   **Metadata Database:** RDBMS (PostgreSQL/MySQL) storing all state: DAGs, TaskInstances, Variables, Connections, XComs, and locks.

#### 2. What is the difference between Scheduler, Executor, Worker, DAG Processor, and Metadata Database?
*   **Scheduler:** Logic engine determining *what* needs to run and *when* by continuously evaluating the dependency DAG graph.
*   **DAG Processor:** Sandboxed engine turning static Python files into serialized JSON DB representations.
*   **Executor:** Interface translation layer deciding *how and where* tasks run (e.g., Kubernetes API vs. Celery queue).
*   **Worker:** Physical process/pod executing the task workload.
*   **Metadata DB:** Single source of persistent state across all stateless orchestration daemons.

#### 3. Explain how Airflow schedules and executes a DAG internally.
1. `DagFileProcessorManager` scans the DAG directory, parses `.py` files, and updates `dag` and `serialized_dag` tables.
2. Scheduler checks for DAGs where `logical_date` + `schedule_interval` $\le \text{current\_time}$.
3. Scheduler creates a `DagRun` in the `queued` state, transitioning it to `running`.
4. Scheduler iterates tasks with upstream dependencies satisfied, creating `TaskInstance` (TI) records in `scheduled` state.
5. Critical loop: Scheduler transitions TI from `scheduled` to `queued` and invokes `executor.queue_command()`.
6. Executor dispatches commands to workers (e.g., enqueuing to Redis/RabbitMQ or spawning a K8s pod).
7. Worker executes `airflow tasks run ...`, updating the metadata database state to `running`, and finally `success` or `failed`.
8. Scheduler senses terminal TI state via heartbeat/DB updates and triggers downstream tasks.

#### 4. What happens internally when a DAG is triggered manually?
1. An API/UI request writes a new record into `dag_run` with `run_type='manual'`, assigning `execution_date`/`logical_date` as the current UTC timestamp, `data_interval_start=data_interval_end=run_time`.
2. The manual DAG Run bypasses the scheduler’s time-interval waiting logic and is instantly marked `queued`.
3. The scheduler picks up this manual run, marks it `running`, evaluates root tasks with zero upstreams, marks their `TaskInstance` states as `scheduled`, and dispatches them immediately.

#### 5. Explain the DAG lifecycle and TaskInstance lifecycle.
*   **DAG Run Lifecycle:** `None` $\rightarrow$ `queued` $\rightarrow$ `running` $\rightarrow$ `success` / `failed`.
*   **TaskInstance Lifecycle:** `none` $\rightarrow$ `scheduled` $\rightarrow$ `queued` $\rightarrow$ `running` $\rightarrow$ `success` / `failed` (or `up_for_retry` $\rightarrow$ `deferred` $\rightarrow$ `skipped` $\rightarrow$ `up_for_reschedule`).

#### 6. What is the difference between DAG Run, Task Instance, and Task Definition?
*   **Task Definition:** The Python code defining an Operator/Sensor (e.g., `extract = PythonOperator(...)`).
*   **DAG Run:** An instantiated execution of an entire DAG for a specific point in time or manual trigger.
*   **Task Instance:** The intersection of a specific Task Definition and a specific DAG Run (holds runtime state, logs, retry count, start/end timestamps).

#### 7. How does Airflow handle task dependencies?
Dependencies are modeled as a Directed Acyclic Graph using bitshift operators (`>>`, `<<`) or helper methods (`set_upstream()`, `set_downstream()`). Airflow stores dependencies as graph edges. The scheduler continuously queries the metadata database for a task’s upstream parent states. When all upstream tasks satisfy the defined `trigger_rule` (default: `all_success`), the dependent task transitions from `none` to `scheduled`.

#### 8. Explain the difference between execution_date, logical_date, and data_interval.
*   **`execution_date`:** Legacy Airflow term (deprecated in $\ge$ 2.2). It represented the *start* of the data period the DAG covers, not when the DAG actually executed.
*   **`logical_date`:** The modern semantic equivalent to legacy `execution_date`, denoting the logical timestamp identifier of the DAG Run.
*   **`data_interval_start` & `data_interval_end`:** Explicit datetime bounds defining the temporal data window processed by this run. A daily DAG scheduled for today at midnight runs at `data_interval_end` (tomorrow midnight) covering `[data_interval_start, data_interval_end)`.

#### 9. How does Airflow handle backfilling?
Airflow evaluates missing DAG Runs within a historical time range `[start_date, end_date]` via CLI (`airflow dags backfill`) or UI. It bypasses standard rate limits unless restricted by `max_active_runs`. The scheduler creates historical `DagRun` entries sequentially or concurrently, honoring dependency graphs and data interval parameters for each run.

#### 10. What is the difference between catchup and backfill?
*   **`catchup=True`:** Automatic scheduler behavior upon DAG unpausing. If the DAG's `start_date` is in the past, the scheduler creates and executes all missed runs from `start_date` to current time.
*   **Backfill:** An explicit, manual operational command to process or re-process historical runs across an arbitrary window, regardless of whether `catchup` is set to `False`.

#### 11. Explain different types of Airflow executors.
*   **SequentialExecutor:** Single-process, single-task execution using SQLite. Debug only.
*   **LocalExecutor:** Spawns local worker processes using OS-level multiprocessing against an enterprise RDBMS. Bound to a single host.
*   **CeleryExecutor:** Distributed architecture where tasks are pushed to message brokers (RabbitMQ/Redis) and executed across an elastic fleet of persistent Celery workers.
*   **KubernetesExecutor:** Cloud-native architecture that calls the K8s API directly to spin up a dedicated, isolated pod per task instance, terminating the pod upon task completion.
*   **CeleryKubernetesExecutor:** Hybrid executor running predictable, lightweight tasks on fixed Celery workers and heavy, bursty, or custom-dependency tasks on Kubernetes.

#### 12. Compare LocalExecutor, CeleryExecutor, and KubernetesExecutor.
*   **LocalExecutor:** Lowest overhead, zero network latency; no horizontal scalability, single point of failure (node capacity bounds).
*   **CeleryExecutor:** Low task startup latency ($\sim 100\text{ms}$), high throughput; requires maintaining worker fleets, lacks environment isolation per task, vulnerable to dependency drift across workers.
*   **KubernetesExecutor:** Infinite horizontal elasticity, strict resource/dependency isolation per task; suffers pod startup latency overhead ($10\text{s}-60\text{s}$).

#### 13. How does Airflow maintain DAG parsing performance?
*   Run the **DAG Processor as a dedicated process** separated from the scheduler (`--standalone-dag-processor`).
*   Tune `scheduler.dag_dir_list_interval` and `scheduler.min_file_process_interval`.
*   Avoid top-level non-orchestration code: no database connections, no cloud API calls, and no expensive library imports (e.g., `import pandas`) in global scope.
*   Use `.airflowignore` files to skip parsing test, CI/CD, or documentation files.

#### 14. What happens if the Airflow scheduler crashes?
Airflow 2.x supports active-active multi-scheduler High Availability. If one scheduler crashes, remaining schedulers continue heartbeating against the metadata DB and pick up queued runs. With a single scheduler crash, running tasks continue executing on Celery workers or K8s pods. However, no new tasks are evaluated, queued, or advanced to downstream stages until the scheduler recovers. Orphaned tasks are detected via `scheduler_zombie_task_threshold` upon scheduler restart.

---

### B. Advanced DAG Design and Development

#### 15. What are dynamic DAGs, and when would you use them?
Dynamic DAGs are DAGs programmatically generated at runtime by parsing a static config (JSON/YAML), reading metadata tables, or looping over a list. They are used for scalable data ingestion (e.g., standardizing ingestion for 300 database tables where only connection strings, schema names, and primary keys differ).

#### 16. How do you create DAGs dynamically based on configuration?
Two enterprise design patterns:
1.  **Single-file generator:** A Python script loops over external configuration files (e.g., YAML files in a directory) and registers instances to the global namespace:
    ```python
    for config in configs:
        dag_id = f"ingest_{config['name']}"
        globals()[dag_id] = create_dag(config)
    ```
2.  **Factory pattern (Code generation):** A pre-commit or CI/CD script generates concrete `.py` files from a Jinja2 template and config catalog. This eliminates runtime parsing overhead in the Airflow DAG processor.

#### 17. What is the difference between TaskFlow API and traditional PythonOperator?
*   **Traditional `PythonOperator`:** Requires manual initialization of operator instances, explicit passing of context via `**kwargs`, manual extraction and loading of XComs via `ti.xcom_pull()` and `ti.xcom_push()`.
*   **TaskFlow API (`@task` decorator):** Implicitly abstracts XCom handling through standard Python functional inputs and returns, preserves typing, auto-computes task dependencies via parameter passing, and simplifies code readability.

#### 18. Explain XCom and its limitations.
XCom (Cross-Communication) is a key-value messaging system for task instances, backed by the `xcom` table in the metadata DB.
*   **Limitations:** By default, it stores serialized objects (JSON/pickled blobs) directly in the metadata database (Postgres/MySQL limit: usually a few megabytes). Large payloads cause metadata DB bloat, connection saturation, and severe scheduler degradation.

#### 19. How would you handle large datasets between Airflow tasks?
Never pass dataframes or raw blobs through default DB-backed XCom. Use:
1.  **Custom XCom Backends:** Configure Airflow to intercept XCom pushes, write the actual data payload to object storage (S3/GCS/Azure Blob) using formats like Parquet, and store only the storage URI pointer (`s3://bucket/key.parquet`) in the Airflow metadata DB.
2.  **External Lakehouse/Storage Hand-off:** Task A writes to a staging table/Iceberg branch and passes the commit snapshot ID, table partition, or file URI to Task B via standard XCom.

#### 20. What are TaskGroups, and how are they different from SubDAGs?
*   **SubDAGs:** Separate DAG entities scheduled independently, requiring dedicated worker execution slots, causing deadlocks, scheduler thrashing, and monitoring isolation.
*   **TaskGroups:** Purely UI/logical grouping constructs contained entirely within the parent DAG. They share the same execution context, scheduling loop, and run constraints without performance penalties.

#### 21. Why are SubDAGs discouraged?
SubDAGs create separate `DagRun` entities, consume an entire execution slot on workers while waiting for internal tasks to finish (causing execution deadlocks under limited concurrency), obscure monitoring, and degrade DAG parsing performance. They were officially deprecated and replaced by `TaskGroups`.

#### 22. Explain dynamic task mapping.
Introduced in Airflow 2.3 (BIP-3 based on MapReduce semantics), it allows a task to spawn variable instances at runtime based on the output of an upstream task.
*   `expand()`: Maps dynamic collections (e.g., a list of S3 file paths emitted by an upstream task) to parallel task instances.
*   `partial()`: Passes constant parameters across all dynamically mapped task instances.

#### 23. How do you implement conditional branching in Airflow?
Using the `BranchPythonOperator` or `@task.branch` decorator. The callable returns the `task_id` (or list of `task_ids`) of the downstream task to follow. All other non-selected downstream paths are assigned the `skipped` state. Downstream aggregation points must configure `trigger_rule=TriggerRule.NONE_FAILED_MIN_ONE_SUCCESS` to proceed.

#### 24. Explain BranchPythonOperator and ShortCircuitOperator.
*   **`BranchPythonOperator`:** Evaluates runtime conditions to choose between multiple execution branches ($A$ vs $B$).
*   **`ShortCircuitOperator`:** Evaluates a binary condition (`True`/`False`). If `True`, pipeline execution continues normally; if `False`, all downstream tasks are automatically marked `skipped`, halting that pipeline path immediately.

#### 25. How do you implement reusable DAG templates?
*   **Object-Oriented DAG Factory:** Build an internal Python library with base DAG factory classes wrapping business logic, default failure alerting callbacks, retry policies, and SLAs.
*   **Declarative Models:** Define YAML/JSON schemas enforced by Pydantic models. A single template script reads the validated schema and produces the DAG instance.

#### 26. How do you manage dependencies between multiple DAGs?
1.  **`ExternalTaskSensor` / `ExternalTaskMarker`:** Upstream DAG execution is monitored by a sensor in the downstream DAG.
2.  **`TriggerDagRunOperator`:** Upstream DAG explicitly triggers downstream runs via direct execution calls.
3.  **Dataset-driven scheduling (Airflow 2.4+):** Data-aware scheduling where DAG A writes to `Dataset("s3://bucket/data")`, and DAG B is scheduled using `schedule=[Dataset("s3://bucket/data")]`.

#### 27. What are ExternalTaskSensor and TriggerDagRunOperator?
*   **`ExternalTaskSensor`:** Polling operator that pauses downstream execution until a specific task or DAG run completes for a matching logical execution time.
*   **`TriggerDagRunOperator`:** Fire-and-forget or synchronous task that creates a new `DagRun` for another DAG via the internal Airflow scheduler queue.

#### 28. How do you implement cross-DAG communication?
*   **Shared Object Store + Datasets:** Producer DAG updates an external store and updates a `Dataset`; consumer DAG auto-triggers and reads the store.
*   **Metadata DB XCom Sharing:** Using `ExternalTaskSensor` with `failed_states` and querying external task XCom via custom macros or metadata hooks.
*   **REST API / Message Bus:** Pushing events to a Kafka topic or invoking Airflow's stable REST API to pass execution parameters directly into `conf`.

#### 29. How do you handle task dependencies across multiple pipelines?
Use **Airflow Datasets** for decoupled event-based dependency orchestration. When tasks in different pipelines produce datasets, downstreams react automatically. For strict timing synchronization across legacy pipelines, use `ExternalTaskSensor` in `reschedule` mode to free up worker slots during waits.

---

### C. Reliability and Production Operations

#### 30. How do you implement retries and exponential backoff?
Configure execution parameters on the base operator or default arguments:
```python
default_args = {
    'retries': 5,
    'retry_delay': timedelta(seconds=30),
    'retry_exponential_backoff': True,
    'max_retry_delay': timedelta(minutes=30),
}
```
This applies exponential backoff: $\text{delay} = \text{retry\_delay} \times 2^{(\text{attempt} - 1)}$.

#### 31. What happens when a task fails after completing its actual business operation?
An edge-case failure occurs (e.g., worker loses metadata DB connectivity while writing task success state, or network drops during intermediate state push). Airflow considers the task `failed` and triggers a retry. If the downstream business operation is not idempotent, duplicate data inserts or side effects occur.

#### 32. How do you ensure idempotency in Airflow tasks?
*   **Atomic Lakehouse Operations:** Use partition replacement or dynamic partition overwrites (e.g., `INSERT OVERWRITE` in Iceberg or delta writes).
*   **Staging Directories:** Write outputs to a temporary directory tagged with `{{ run_id }}` and atomically rename it to the target directory upon task success.
*   **Upserts/Merges:** Execute merge statements keyed on stable business keys instead of appending blind rows.

#### 33. How do you handle duplicate task execution?
*   Enable database-level deduplication using unique constraint hashes or primary key constraints.
*   Enforce Airflow concurrency constraints (`max_active_runs=1`, `max_active_tis_per_dag=1`).
*   Utilize distributed locking (e.g., Redis locks with TTL) keyed by `${DAG_ID}-${TASK_ID}-${LOGICAL_DATE}`.

#### 34. What happens if a worker crashes during task execution?
1. The heartbeat between the worker and metadata DB ceases.
2. The scheduler’s zombie detection loop identifies that the TaskInstance is in `running` state, but the worker process host is non-responsive or the Celery/K8s pod is dead.
3. Airflow logs a `Zombie discovered` error, increments the retry counter, marks the task `up_for_retry` (or `failed` if retries exhausted), and cleans up resources.

#### 35. How do you identify scheduler bottlenecks?
Monitor these key metrics via StatsD/Prometheus:
*   `scheduler.heartbeat_latency`: High value indicates DB lock delays or scheduler thread starvation.
*   `dag_processing.total_parse_time`: Prolonged parsing bottlenecks loop iteration.
*   `scheduler.tasks.starving`: Measures tasks ready to execute but starved of executor slots.
*   `scheduler.critical_section_duration`: Saturated metadata DB locks.

#### 36. How do you troubleshoot tasks stuck in queued state?
1. Check **pool saturation**: Is the task assigned to a custom pool with exhausted slots?
2. Check **concurrency limits**: Have `core.parallelism`, `dag.max_active_tasks`, or `max_active_tis_per_dag` been reached?
3. Check **worker/queue availability**: For Celery, verify workers are subscribed to the task's specific queue (`celery inspect active`). For K8s, inspect cluster resource quotas (e.g., OOMKilled, CPU saturation preventing pod creation).

#### 37. What causes zombie and orphaned tasks?
*   **Zombies:** Workers running out of memory (OOMKilled by Linux OS/K8s) or network timeouts cutting off heartbeat emissions to the metadata database.
*   **Orphaned Tasks:** Scheduler crashes midway while a task is in `queued` state, leaving the metadata DB in an unmanaged, dangling state upon reboot.

#### 38. How do you monitor DAG failures and SLA breaches?
*   **SLA Configuration:** Configure the `sla` parameter on operators and define `sla_miss_callback` functions on the DAG.
*   **Failure Callbacks:** Implement `on_failure_callback` at the DAG or task level to emit alerts with diagnostic context (DAG ID, task, logical date, log URL).
*   **Observability:** Stream Airflow metrics to Prometheus/Datadog and build alert rules on `dagrun.failure` spikes.

#### 39. How do you implement alerting using Slack, email, or PagerDuty?
Implement standard, reusable callback utilities using provider libraries (e.g., `SlackWebhookOperator`, PagerDuty Events API):
```python
def pdr_failure_alert(context):
    pagerduty_token = Variable.get("PAGERDUTY_KEY")
    task_id = context['task_instance'].task_id
    # Call PagerDuty Events API with traceback and deep link to task logs

default_args = {'on_failure_callback': pdr_failure_alert}
```

#### 40. How do you handle long-running tasks?
*   **Avoid standard Sensors in `poke` mode:** Switch sensors to `mode='reschedule'` to free up worker slots between checks.
*   **Deferrable Operators (Triggers):** Utilize async triggers (`Triggerer` component) yielding execution to an event loop until an external async condition resolves, consuming almost zero worker resources.
*   Offload actual work to external execution platforms (Spark, Databricks, EMR, Snowflake) and use Airflow purely for orchestrating execution and listening for completion.

#### 41. How do you prevent database connection exhaustion?
*   Install connection poolers such as **PgBouncer** between Airflow components and the PostgreSQL metadata DB.
*   Set explicit connection limits in `airflow.cfg`: `sql_alchemy_pool_size`, `sql_alchemy_max_overflow`.
*   Ensure custom operator code manages its own hook connections within context managers (`with hook.get_conn() as conn:`) so connections close immediately after use.

#### 42. How do you optimize Airflow metadata database performance?
*   Implement regular automated pruning of old metadata runs via `airflow db clean`.
*   Maintain database indexes on `task_instance`, `dag_run`, and `log` tables.
*   Run dedicated PgBouncer connection pooling.
*   Offload DAG parsing to dedicated DAG Processors to insulate the scheduler's write queries from parse-read locks.

#### 43. How do you handle DAG code deployment without interrupting running workflows?
*   Use stateless shared storage or Git-sync sidecars in Kubernetes pods.
*   Ensure backward compatibility: Never delete or rename active tasks mid-flight. Deploy new versions under a new DAG ID or wait for current runs to drain.
*   Deploy immutable Docker containers containing both runtime engine dependencies and code artifacts for isolated environments.

#### 44. How do you implement disaster recovery for Airflow?
*   **Database:** Enable cross-region multi-AZ continuous WAL archiving and snapshotting for PostgreSQL RDS.
*   **Storage:** Replicate DAG source repositories and custom XCom/Log object stores via cross-region replication (CRR).
*   **Infrastructure as Code:** Maintain fully automated Terraform/Helm manifests allowing complete cluster re-creation in a secondary region within an RTO $\le 15$ minutes.

---

### D. Advanced Airflow Scenarios

#### 45. You have 1,000 DAGs scheduled every five minutes. The scheduler is overloaded. How would you troubleshoot and optimize it?
1. **Decouple DAG Parsing:** Stand up standalone DAG processor processes across multiple replicas.
2. **Increase Parsing Intervals:** Increase `min_file_process_interval` from default 30s to 120s; set `dag_dir_list_interval` to 300s.
3. **Scale Schedulers:** Scale horizontally to 3–4 schedulers with multi-scheduler HA.
4. **Tune Scheduler Loop:** Increase `scheduler_idle_sleep_time` and increase `max_tis_per_query`.
5. **Audit Codebase:** Profile parsing using `airflow dags report` to identify top-level network or DB calls in DAG code and refactor them.

#### 46. A DAG has 100 tasks, but only 10 execute concurrently. What configurations would you investigate?
1.  **DAG-level limit:** Check `max_active_tasks` in the DAG definition.
2.  **Global Airflow limits:** Check `core.max_active_tasks_per_dag` and `core.parallelism` in `airflow.cfg`.
3.  **Pool limits:** Verify if tasks are routed to a pool whose capacity is capped at 10.
4.  **Worker capacity:** If using Celery, check worker concurrency (`celery.worker_concurrency`). If Kubernetes, inspect namespace resource quotas.

#### 47. A task succeeds in Kubernetes but Airflow marks it as failed. What could be the reason?
*   **Pod Eviction / OOM:** The application container exited with 0, but the sidecar or node was evicted by the K8s control plane right before completion.
*   **Timeouts:** Scheduler timed out waiting for the pod state change via K8s API (`pod_pending_timeout` reached).
*   **Monitoring Loss:** K8s API network disconnect caused the Airflow scheduler watcher thread to drop, marking the task a Zombie and triggering task failure despite the pod continuing to execute successfully.

#### 48. A DAG is executing twice for the same logical date. How would you investigate?
1. Inspect metadata DB: Run SQL query on `dag_run` for identical `dag_id` and `logical_date` to check `run_type` (e.g., one scheduled vs one manual/API).
2. Look for duplicate active schedulers connected across disparate databases, or scheduler clock drift.
3. Check for overlapping static DAG definitions running in different files with identical `dag_id` definitions.

#### 49. A downstream task starts before an upstream business process has completed. How would you prevent this?
*   The upstream task was only orchestrating an asynchronous external job (e.g., firing a Spark job via REST API or calling an async database stored procedure) and immediately exited with status 0.
*   **Solution:** Convert the task operator to a synchronous pattern, utilize proper Sensor checks with `reschedule` mode, or use Deferrable Operators that poll the external system until the downstream job completes.

#### 50. How would you design a pipeline that processes late-arriving data?
*   Implement partition-aware execution using **Airflow Datasets** combined with micro-backfill tasks.
*   Set up a reconciliation DAG running at low frequency ($T+1$ day or week) scanning for delta updates across late timestamps and executing targeted partition overwrite operations.
*   Use Iceberg merge statements inside the task so processing late records merges cleanly into target tables without manual backfills.

#### 51. How would you rerun failed tasks without reprocessing successful tasks?
Airflow inherently supports task-level state tracking.
*   Clear the failed task instance directly via the Airflow UI or CLI (`airflow tasks clear -t <task_id> --downstream <dag_id>`).
*   This resets only the failed task and its immediate downstreams to `none`, leaving all successful upstream task artifacts and snapshots untouched.

#### 52. How would you design a parameterized ingestion framework for 200 source systems?
1.  Store metadata configurations (source, sink, schema, schedule, watermark column) inside a centralized Metadata DB or Git repository as JSON/YAML.
2.  Build an Airflow DAG generation factory (or dynamic task mapping pipeline) that ingests the metadata and programmatically generates ingestion DAGs.
3.  Standardize tasks into three reusable primitives: `ExtractToLakeStorage`, `DataQualityCheck`, and `MergeIntoIceberg`.

#### 53. How would you implement incremental processing and recovery?
*   Maintain incremental state (watermarks, High-Water Mark timestamps, or Iceberg Snapshot IDs) in external metadata tables or Airflow Variables.
*   At task execution, read the lower-bound watermark, fetch new records up to execution interval end, and write them idempotently.
*   Upon task failure, rollback the watermark or rely on transactional writes to ensure replayability without duplicate records.

#### 54. How would you achieve high availability for Airflow?
*   **Schedulers:** Deploy multiple ($N \ge 2$) Airflow schedulers in active-active mode backed by central RDBMS row-level locking.
*   **Webservers:** Deploy multiple webserver replicas behind an Application Load Balancer.
*   **Database:** Run multi-AZ Amazon RDS/Cloud SQL PostgreSQL with automated failover.
*   **Workers:** Distribute Celery workers across multiple availability zones, or run on a multi-AZ Kubernetes cluster with pod autoscaling.

#### 55. How would you coordinate multiple DAGs that depend on different upstream data availability schedules?
Use **Airflow Datasets** (data-aware scheduling).
```python
# Upstream DAGs declare outputs
task1 = PythonOperator(outlets=[Dataset("s3://warehouse/sales")], ...)
task2 = PythonOperator(outlets=[Dataset("s3://warehouse/inventory")], ...)

# Downstream DAG triggers only when BOTH datasets update
with DAG(schedule=[Dataset("s3://warehouse/sales"), Dataset("s3://warehouse/inventory")], ...):
    ...
```

---

## Part 2: Apache Kafka – Real-Time Data Streaming and Event-Driven Architecture (55 Questions)

### A. Kafka Architecture and Internals

#### 1. Explain Apache Kafka architecture.
Kafka is a horizontally scalable, distributed, partitioned, append-only commit log system.
*   **Brokers:** Cluster nodes handling message storage, partition serving, and replication.
*   **Topics & Partitions:** Topics represent logical channels. Partitions are the physical parallel units of concurrency and ordered storage.
*   **Producers & Consumers:** Producers write records to the tails of partition logs; consumers pull records sequentially using offset pointers grouped within Consumer Groups.
*   **Metadata Controller (KRaft):** Raft-based consensus mechanism managing cluster topology, partition leadership, and state replication.

#### 2. What are Kafka brokers, topics, partitions, and replicas?
*   **Broker:** A single Kafka server daemon hosting partition replicas and serving network I/O.
*   **Topic:** A logical categorization/stream name to which records are published.
*   **Partition:** An ordered, immutable commit log sequence continuous file slice on disk. The horizontal scaling unit of Kafka.
*   **Replica:** A node-level redundant copy of a partition log ensuring fault tolerance.

#### 3. Explain the role of ZooKeeper in older Kafka versions.
ZooKeeper maintained cluster metadata, broker registration/liveness, topic configuration lists, partition state transitions, leader election for partitions, and dynamic quota configurations.

#### 4. What is KRaft mode, and how does it replace ZooKeeper?
KRaft (Kafka Raft Metadata Mode, KIP-500) replaces ZooKeeper with an integrated, event-driven Raft consensus quorum inside Kafka. Metadata is stored as a single internal, replicated log topic (`@metadata`). One of the controller nodes acts as the active Raft leader, propagating metadata updates instantly to other brokers without external state-sync polling bottlenecks.

#### 5. Explain Kafka controller and controller quorum.
The **Controller** is the broker responsible for managing state changes: partition creations, broker joins/exits, and leader/ISR reassignments. Under KRaft, multiple controllers form a **Controller Quorum** electing an active metadata leader using the Raft protocol, eliminating partition leader election latencies during failovers.

#### 6. What is the difference between leader and follower replicas?
*   **Leader Replica:** Handles all read and write traffic from clients (producers and standard consumers) for a given partition, coordinating continuous replication to followers.
*   **Follower Replica:** Acts as a passive consumer, pulling data from the leader to keep its local append-only log identical. Followers never serve client traffic unless configured for rack-aware consumer reads.

#### 7. Explain ISR (In-Sync Replicas).
ISR is the subset of partition replicas actively catching up with the leader log within the window defined by `replica.lag.time.max.ms`. If a follower fails to fetch messages within this threshold, it is dropped from the ISR pool until caught up.

#### 8. What happens when a Kafka broker goes down?
1. Controller detects broker heartbeat expiration.
2. For all partition leaders hosted on the failed broker, the controller elects new leaders from their respective ISR pools.
3. Cluster metadata updates are broadcast to all live brokers and connected clients.
4. Partitions missing a replica fall into an under-replicated state until the broker recovers or partition reassignment rebalances replicas.

#### 9. How does Kafka achieve fault tolerance?
Through partition log replication across independent failure domains (brokers, racks). With a Replication Factor of $N$, the system can withstand up to $N - 1$ broker crashes without data loss, provided writes satisfy `min.insync.replicas` and `acks=all`.

#### 10. Explain partition reassignment.
The administrative process of moving partition replicas from one set of brokers to another (e.g., when commissioning new nodes or decommissioning old hardware) using `kafka-reassign-partitions.sh`. Kafka throttles replication bandwidth via `leader.replication.throttled.rate` to avoid exhausting network I/O.

#### 11. What is the purpose of replication factor?
Replication factor specifies the total number of identical copies of a partition log maintained across distinct brokers. It provides data durability, high availability, and operational resilience against hardware degradation.

#### 12. How does Kafka maintain message ordering?
Kafka guarantees strict message ordering **only within a single partition**, never across multiple partitions of a topic. Producers route records with the same partition key to the same partition log, where they are assigned monotonic incremental offsets.

#### 13. What is the difference between Kafka retention and log compaction?
*   **Log Retention:** Time- or size-based pruning (`log.retention.hours`, `log.retention.bytes`). Segments older or larger than thresholds are deleted.
*   **Log Compaction:** Retains the absolute **latest record value** for each primary key within a partition log. Older records with matching keys are discarded during cleaner passes, ideal for changelog/CDC state restoration.

#### 14. Explain segment files and log indexes.
Partitions are split into physical segment files on disk (`.log`). Each segment has two accompanying index files:
*   **Offset Index (`.index`):** Memory-mapped sparse index mapping logical offsets to physical byte positions in the `.log` file.
*   **Time Index (`.timeindex`):** Maps message timestamps to offsets.

#### 15. How does Kafka achieve high throughput?
1.  **Sequential I/O:** Appends writes to the end of partition files, maximizing disk write performance.
2.  **Zero-Copy Transfer:** Uses the Linux `sendfile()` system call to transfer data directly from OS page cache to network sockets, bypassing JVM memory allocations.
3.  **OS Page Cache Reliance:** Avoids heavy JVM heap overhead by letting the Linux kernel manage page caching.
4.  **End-to-End Batching & Compression:** Batches messages across the producer, broker, and consumer pipeline.

---

### B. Producer Concepts

#### 16. Explain Kafka producer architecture.
The producer comprises two main layers:
*   **Application Thread:** Passes records through `Serializers`, `Interceptors`, and the `Partitioner`, pushing them into an in-memory `RecordAccumulator`.
*   **Sender Thread:** Background I/O thread that groups batches from the `RecordAccumulator` into socket payloads and dispatches them across the network to target broker partition leaders.

#### 17. What is the difference between synchronous and asynchronous publishing?
*   **Synchronous:** The producer thread calls `send(record).get()`, blocking execution until the broker returns an explicit `RecordMetadata` acknowledgment. Reduces throughput drastically.
*   **Asynchronous:** The producer thread calls `send(record, callback)`, buffering the write into the accumulator and returning control immediately. The background sender thread handles responses and invokes the callback asynchronously.

#### 18. Explain producer acknowledgments: acks=0, acks=1, and acks=all.
*   **`acks=0`:** Producer fires records over TCP and never waits for broker acknowledgment. Lowest latency, highest risk of data loss.
*   **`acks=1`:** Producer waits for confirmation from the **leader replica only**. Data is lost if the leader crashes before replicating to followers.
*   **`acks=all` (or `-1`):** Producer waits until the leader and all current members of the **ISR** commit the record. Guarantees zero data loss when paired with `min.insync.replicas >= 2`.

#### 19. What is an idempotent producer?
An idempotent producer guarantees that network retries do not result in duplicate messages written to the partition log.
*   Enabled by `enable.idempotence=true`.
*   The broker tracks a unique Producer ID (`PID`) and monotonically increasing Sequence Numbers per partition. Duplicate sequence numbers sent by the producer are discarded server-side.

#### 20. How does Kafka prevent duplicate messages?
At the producer layer, via **Idempotent Producers**: The broker deduplicates records matching an already-persisted `(PID, SequenceNumber)`. At an end-to-end multi-partition layer, via the **Kafka Transaction API** using a Two-Phase Commit protocol.

#### 21. Explain producer retries and their implications.
When network drops or leader re-elections occur, the producer transparently retries sending unacknowledged batches.
*   *Implication:* If `max.in.flight.requests.per.connection > 1` and `enable.idempotence=false`, retried batches may land out-of-order if batch 2 succeeds before retried batch 1 commits.

#### 22. What is the purpose of batch.size?
`batch.size` measures the maximum memory buffer allocation (in bytes, default 16KB) reserved for accumulating records bound for the same partition. Larger batch sizes increase throughput and compression efficiency at the cost of memory.

#### 23. Explain linger.ms.
`linger.ms` introduces an artificial delay in the producer application thread, allowing the `RecordAccumulator` to coalesce additional incoming records into a single network batch before dispatching. Setting `linger.ms=10-50` significantly boosts throughput with negligible latency impact.

#### 24. What is compression in Kafka, and which compression algorithms are supported?
Compression compresses batches of messages on the producer prior to network transport; records remain compressed on brokers and are decompressed only by consumers.
*   Supported: **Gzip, Snappy, LZ4, Zstandard (zstd)**.
*   *Recommendation:* `zstd` provides the best balance of compression ratio and CPU throughput.

#### 25. How do you handle producer failures?
1. Set `retries=Integer.MAX_VALUE` with `delivery.timeout.ms` covering extended broker failovers.
2. In async callbacks, catch non-retriable exceptions (e.g., `RecordTooLargeException`, `SerializationException`) and route failing payloads to a local fallback disk storage or Dead Letter Queue.

#### 26. How do you guarantee message ordering?
Set `acks=all`, `enable.idempotence=true`, and `max.in.flight.requests.per.connection <= 5`. Route all related domain events to the **same partition** by supplying an identical non-null partition key.

#### 27. What is the role of partition keys?
Partition keys determine target partition placement via hashing algorithms:
$$\text{partition} = \text{murmur2}(\text{key}) \pmod{\text{numPartitions}}$$
Ensures all events sharing the same key are written to the exact same partition in strict temporal order.

#### 28. What happens if all messages have the same partition key?
All records route to a single partition, creating a **hot partition**. The single broker holding that partition leader experiences severe CPU, memory, and disk bottlenecks, while all other partitions and consumers in the cluster sit idle.

#### 29. How would you optimize Kafka producer throughput?
*   Set `linger.ms=20` and increase `batch.size=65536` (64KB) or `131072` (128KB).
*   Enable `compression.type=lz4` or `zstd`.
*   Increase `buffer.memory` to prevent producer thread blocking.
*   Ensure `acks=all` with `max.in.flight.requests.per.connection=5` to maximize network pipeline saturation.

#### 30. How do you implement transactional producers?
```java
producer.initTransactions();
try {
    producer.beginTransaction();
    producer.send(recordA);
    producer.send(recordB);
    producer.commitTransaction();
} catch (ProducerFencedException | OutOfOrderSequenceException e) {
    producer.close();
} catch (KafkaException e) {
    producer.abortTransaction();
}
```
Requires setting a persistent `transactional.id`. Coordinates atomicity across multiple partitions via the Transaction Coordinator broker.

---

### C. Consumer and Consumer Groups

#### 31. Explain Kafka consumer architecture.
Consumers read records using a pull model. A consumer maintains long-poll connections via background heartbeat threads, fetching batches of records into local pre-fetch buffers. Consumers coordinate dynamically within a consumer group to share topic partition assignments.

#### 32. What is a consumer group?
A consumer group is a collection of cooperating consumers sharing a common `group.id`. Partitions of subscribed topics are divided exclusively among the group's active consumer members, enabling horizontal read scaling.

#### 33. How are partitions assigned to consumers?
By a **Group Coordinator** broker and a dynamically elected **Group Leader** consumer using configurable assignment strategies:
*   **RangeAssignor:** Assigns consecutive partition segments on a per-topic basis (can cause skew).
*   **RoundRobinAssignor:** Interleaves all partitions from all topics evenly across consumers.
*   **StickyAssignor / CooperativeStickyAssignor:** Balances partitions evenly while minimizing partition reassignments during rebalance events.

#### 34. What happens when the number of consumers exceeds partitions?
Excess consumers sit idle in standby mode without any assigned partitions, consuming zero message streams but remaining ready to assume partition ownership should active members crash.

#### 35. Explain consumer rebalancing.
Rebalancing is the process where the group coordinator reallocates partition ownership across group members when:
*   A consumer joins or gracefully leaves the group.
*   A consumer crashes or fails to send heartbeats within `session.timeout.ms`.
*   A consumer takes longer than `max.poll.interval.ms` to process a fetched batch.
*   New partitions are added to subscribed topics.

#### 36. What are cooperative and eager rebalancing?
*   **Eager Rebalancing:** All consumers revoke partition assignments, stop consumption globally, and re-join the group, causing a cluster-wide "stop-the-world" processing freeze.
*   **Cooperative Rebalancing (Incremental):** Consumers retain ownership of unaffected partitions, revoking and reassigning only the specific partitions that must move between nodes. Processing continues uninterrupted on untouched partitions.

#### 37. What is the difference between auto commit and manual offset commit?
*   **Auto Commit (`enable.auto.commit=true`):** Offsets are committed automatically at fixed intervals (`auto.commit.interval.ms`) in background poll calls. Highly susceptible to data loss (offset committed before processing finishes) or duplicate processing.
*   **Manual Commit (`enable.auto.commit=false`):** Application explicitly issues `commitSync()` or `commitAsync()` only after the business logic has successfully processed the records.

#### 38. Explain enable.auto.commit.
Configuration parameter indicating whether the consumer's offset will be periodically committed in the background. Should always be set to `false` in production systems requiring strict delivery guarantees.

#### 39. What happens if a consumer crashes before committing offsets?
The consumer processes records locally, but the broker's `__consumer_offsets` topic remains un-updated. Upon consumer death, a rebalance assigns the partition to another consumer, which reads from the last committed offset, reprocessing the uncommitted messages (at-least-once delivery semantics).

#### 40. What is the difference between at-most-once, at-least-once, and exactly-once processing?
*   **At-most-once:** Offsets committed *before* processing data. Records may be lost on crash, but never duplicated.
*   **At-least-once:** Offsets committed *after* successful processing. No data lost, but records may be re-processed upon failure.
*   **Exactly-once (EOS):** End-to-end transactional guarantee ensuring state and output writes reflect each input message exactly once, achieved using Kafka Transactions and idempotent sinks.

#### 41. How do you handle duplicate messages?
*   Design downstream operations to be **idempotent** (e.g., database upserts via `INSERT ON CONFLICT UPDATE` or deduplicating storage writes keyed by message GUID).
*   Maintain a fast distributed cache (Redis) holding processed message IDs with TTLs, skipping incoming IDs already present in cache.

#### 42. How do you handle poison messages?
A poison message is a malformed record that consistently crashes consumer business logic. Catch deserialization and operational exceptions in a `try-catch` block, wrap the raw byte payload along with error headers, publish it to a **Dead Letter Queue (DLQ)** topic, and manually commit the offset to unblock the consumer pipeline.

#### 43. What is a Dead Letter Queue (DLQ)?
A dedicated Kafka topic where unprocessable, corrupt, or schema-violating messages are routed for secondary offline inspection, alerting, manual remediation, or automated reprocessing, isolating them from the main processing path.

#### 44. How do you handle out-of-order events?
*   Enforce partition-level order by utilizing identical routing partition keys at the producer.
*   In stream processing engines (Spark/Flink), handle temporal disorder using **Watermarking** and stateful event-time windowing to buffer and re-order records up to an allowed lateness threshold.

#### 45. How do you optimize consumer lag?
*   Scale the number of consumers in the group up to the partition count of the topic.
*   Scale topic partitions horizontally if consumer threads are CPU bound.
*   Increase processing throughput via in-process worker pool multi-threading (worker queue pattern).
*   Tune consumer fetch sizes: increase `fetch.min.bytes`, tune `max.poll.records`.

---

### D. Kafka Performance and Monitoring

#### 46. What causes Kafka consumer lag?
1. Consumer application thread blocked by slow external dependencies (DB locks, downstream REST latency).
2. Unbalanced partition keys causing skew on a single consumer node.
3. Insufficient consumer instances relative to partition volume.
4. Frequent consumer group rebalances caused by long processing times exceeding `max.poll.interval.ms`.

#### 47. How do you troubleshoot increasing consumer lag?
1. Inspect Prometheus/Grafana `kafka_consumergroup_lag` metrics across individual partitions to check for partition skew.
2. Monitor consumer thread CPU, memory, and GC pause times.
3. Check external sink write latencies to confirm if downstream saturation is delaying offset commits.
4. Scale consumer instances or increase `max.poll.records` to process larger batches faster.

#### 48. What is the impact of increasing partitions?
*   *Pros:* Enhances horizontal consumer concurrency and potential read/write throughput.
*   *Cons:* Increases open OS file descriptors, elevates end-to-end replication latency, extends controller failover recovery times, and permanently changes hashing distributions for subsequent keyed records.

#### 49. How do you determine the optimal number of partitions?
Calculate using target throughput:
$$\text{Num Partitions} = \max\left(\frac{\text{Target Throughput}}{\text{Producer Throughput } (P)}, \frac{\text{Target Throughput}}{\text{Consumer Throughput } (C)}\right)$$
For example, if desired pipeline throughput is $1\text{ GB/sec}$, single producer speed is $100\text{ MB/sec}$, and consumer speed is $20\text{ MB/sec}$, allocate at least $\frac{1000}{20} = 50$ partitions.

#### 50. How do you monitor broker health?
Track core JMX broker metrics:
*   `UnderReplicatedPartitions` (Must be strictly 0).
*   `OfflinePartitionsCount` (Must be strictly 0).
*   `ActiveControllerCount` (Must be exactly 1 per cluster).
*   `IsrShrinksPerSec` and `IsrExpandsPerSec`.
*   Disk I/O `%util`, Network byte-in/byte-out rates, JVM Garbage Collection pause duration.

#### 51. Explain under-replicated partitions.
A partition is under-replicated when its active replica count is strictly less than the configured `ReplicationFactor`. This indicates that one or more follower replicas have dropped out of the In-Sync Replicas (ISR) pool due to network disconnects, hardware crashes, or replication lag.

#### 52. What are offline partitions?
Partitions where **no active broker in the cluster can serve as leader** (e.g., all replicas in the ISR are offline, and unclean leader election is disabled). The partition becomes completely unreadable and unwritable to clients.

#### 53. How do you monitor disk utilization?
Monitor OS filesystem metrics (`df`, disk `iostat`) and broker storage logs:
*   Set alerts at 75% and 85% storage capacity.
*   Track segment deletion and log cleaner health metrics (`max-clean-time-secs`).
*   Enable tiered storage (KIP-405) to offload sealed segments directly to Amazon S3/GCS.

#### 54. How do you optimize Kafka throughput and latency?
*   **Brokers:** Put log directories on NVMe SSD drives; increase network and I/O threads (`num.network.threads`, `num.io.threads`).
*   **Producers:** Enable LZ4 compression; increase batch parameters (`batch.size=64KB`, `linger.ms=20`).
*   **Consumers:** Increase `fetch.min.bytes` and optimize socket buffer sizes (`receive.buffer.bytes`).

#### 55. What is the impact of large messages on Kafka performance?
Messages larger than 1MB degrade the broker’s shared page cache, saturate JVM memory buffers, trigger frequent GC sweeps, lower network batching efficiency, and trigger producer timeouts.
*   *Solution:* Use the **Claim-Check Pattern**: Persist the raw payload to object storage (S3) and publish an envelope message to Kafka containing the S3 URI metadata pointer.

---

### E. Advanced Kafka Scenarios

#### 56. A producer publishes duplicate events. How would you prevent duplicates?
1. Enable `enable.idempotence=true` on the producer.
2. Ensure retries are configured without resetting client instances.
3. If publishing across multiple partitions atomically, wrap outputs inside an active Kafka transaction block using an established `transactional.id`.

#### 57. Consumer processing takes 10 minutes, and Kafka repeatedly triggers rebalances. How would you solve this?
The processing loop exceeds `max.poll.interval.ms` (default 5 minutes), causing the broker coordinator to declare the consumer dead and rebalance the group.
*   **Fix 1:** Increase `max.poll.interval.ms` to safely exceed the worst-case processing duration (e.g., 15 minutes).
*   **Fix 2:** Reduce `max.poll.records` to a smaller batch size that can be completely processed well within the timeout.
*   **Fix 3:** Decouple message polling from execution: The poll thread buffers records into an internal Java blocking queue, while an application worker thread pool processes them, preserving regular consumer poll heartbeats.

#### 58. One partition has significantly higher traffic than others. How would you resolve partition skew?
1. **Salt Keys:** Append a random suffix/salt to the hot key:
   $$\text{Key}_{\text{new}} = \text{Key} + \text{"\_"} + \text{Random}(1, N)$$
   Distributes the hot key across $N$ partitions.
2. **Custom Partitioner:** Implement a partitioner that detects skewed keys and routes them across multiple dedicated fallback partitions.

#### 59. A consumer crashes after writing data to a database but before committing the offset. How would you prevent duplicate database writes?
Make the database write operation **idempotent**:
*   Use deterministic unique constraints based on natural business keys or message metadata `(topic_partition_offset)`.
*   Execute database writes via upserts (`INSERT ... ON CONFLICT DO UPDATE`).
*   Store offsets inside the target transactional database in the same transaction as the data write, eliminating Kafka-side offset tracking entirely.

#### 60. How would you implement exactly-once processing across Kafka and an external database?
Use the **Transactional Outbox / Idempotent Consumer Pattern**:
1. Open a local database transaction.
2. Insert business payload into destination tables.
3. Insert Kafka message identifier `(topic, partition, offset)` into a deduplication tracking table.
4. Commit database transaction. If processing crashes before offset commit, incoming replays detect the existing tracking record and discard the write.

#### 61. How would you migrate a Kafka topic from 12 to 48 partitions?
*   *Caveat:* Key hashing distribution changes entirely, breaking strict key ordering across historic and future messages.
*   **Procedure:**
    1. Spin up a new target topic with 48 partitions.
    2. Deploy a Kafka Streams or MirrorMaker2 replication bridge to mirror real-time data to the new topic.
    3. Update consumer applications to point to the new topic.
    4. Switch producer applications to write directly to the 48-partition topic, then decommission the legacy topic.

#### 62. How would you handle schema evolution without breaking existing consumers?
Deploy a centralized **Schema Registry** enforcing **Backward Compatibility**:
*   Producers register schemas (Avro/Protobuf/JSON Schema) with the registry before sending records.
*   Consumers fetch schemas by ID cached in memory.
*   Producers add fields with explicit default values and avoid deleting required fields, allowing older consumers to read new payloads safely.

#### 63. How would you implement event replay for the last 30 days?
1. Create a new Consumer Group with a distinct `group.id`.
2. Use `KafkaConsumer.offsetsForTimes()` passing an epoch timestamp corresponding to $T - 30\text{ days}$.
3. Seek consumer offsets using `consumer.seek(partition, calculatedOffset)`.
4. Run consumption logic until current log head is reached.

#### 64. How would you design a real-time fraud detection pipeline?
*   Ingest credit card swipe events through an edge API cluster directly into Kafka, partitioned by `account_id`.
*   Process streams with Apache Flink / Spark Structured Streaming, joining events against a customer feature store cached in Redis.
*   Use tumbling/sliding event-time windows to detect anomalies (e.g., multiple transactions across different continents within 10 minutes).
*   Publish fraud alerts to an output Kafka topic consuming down to blocking services, maintaining end-to-end latency $< 200\text{ms}$.

#### 65. How would you design Kafka for millions of events per second?
*   **Partitioning:** Distribute load across 200–500 partitions across a minimum 12-15 broker cluster.
*   **Hardware:** Use NVMe drives in RAID 10 configuration with 100GbE network interfaces.
*   **Producer:** Tune `linger.ms=50`, `batch.size=128KB`, `compression.type=lz4`.
*   **Broker Tuning:** Scale `num.network.threads` and `num.io.threads`, configure XFS filesystem, disable OS swap, maximize page cache allocations.

#### 66. How do you implement multi-region Kafka replication?
Use active-passive or active-active replication with **Confluent Cluster Linking** or **MirrorMaker 2.0**:
*   MirrorMaker 2 tracks partition offsets and emits offset-sync mapping metadata to downstream clusters.
*   Producers write to their local regional cluster; consumers read locally. Cross-region WAN links mirror traffic asynchronously, preventing cross-region latency in producer write paths.

#### 67. How would you implement disaster recovery for Kafka?
*   Deploy an Active-Passive disaster recovery architecture using MirrorMaker 2 to replicate topics and consumer offset state to the secondary region.
*   Set up automated DNS routing failover.
*   During a failover event, translate consumer group offsets using the `__consumer_offsets` mapping topics produced by MM2 and point consumers to the standby cluster.

#### 68. How do you handle a broker running out of disk space?
1. Temporarily reduce retention periods on large topics:
   `kafka-configs.sh --alter --entity-type topics --entity-name <topic> --add-config retention.ms=3600000`
2. Increase physical storage volume dynamically via cloud block storage (EBS volume expansion).
3. Execute emergency partition reassignment to move large replicas off the saturated broker to hosts with free capacity.

#### 69. What happens when a consumer cannot keep up with incoming messages?
Consumer lag grows unbounded. If consumer lag extends past the topic’s configured `log.retention.hours` or `log.retention.bytes`, unread messages are pruned by the broker, resulting in permanent data loss for that consumer group.

#### 70. How would you implement secure Kafka communication using SSL/SASL and ACLs?
1.  **Transport Encryption:** Enable SSL/TLS encryption for all inter-broker and client-to-broker traffic.
2.  **Authentication:** Configure SASL/SCRAM or mTLS (Mutual TLS with X.509 certificates) to validate client identities.
3.  **Authorization:** Enforce granular Access Control Lists (ACLs) using Kafka's built-in Authorizer:
    `kafka-acls.sh --add --allow-principal User:AppA --operation Read --topic sales_events --group group_sales`

---

## Part 3: Apache Iceberg – Open Table Format, Lakehouse Architecture, and Data Management (60 Questions)

### A. Architecture and Fundamentals

#### 1. What is Apache Iceberg?
Apache Iceberg is a high-performance open table format for massive analytic datasets. It provides table-level ACID guarantees, schema evolution, hidden partitioning, snapshot isolation, time travel, and engine-agnostic performance optimizations across object storage engines (Spark, Trino, Flink, Presto).

#### 2. Why was Iceberg introduced when Hive tables already existed?
Hive tables rely on directory layouts on object storage to represent partitions, causing severe architectural limitations:
*   Directory listing operations (`LIST`) on S3 are $O(N)$ and slow down queries on large datasets.
*   No atomic commits: File mutations across partitions can leave tables in corrupted, partially written states.
*   No concurrency guarantees: Concurrent writes lead to lost updates or corrupted states.
*   Partitioning schemes are rigid and tightly coupled to physical folder names.

#### 3. Explain Iceberg architecture.
Iceberg decouples logical table structure from physical file paths using a three-tier tree-based metadata hierarchy:
1.  **Iceberg Catalog:** Tracks the pointer to the latest Table Metadata JSON file.
2.  **Metadata Layer:** Comprises Table Metadata JSON files, Manifest Lists, and Manifest Files.
3.  **Data Layer:** Physical data files (Parquet, ORC, Avro) and Delete files (Position/Equality).

#### 4. What are metadata files, manifest lists, and manifest files?
*   **Table Metadata JSON:** Contains table schema, partition specs, snapshot logs, and the pointer to the current snapshot’s manifest list.
*   **Manifest List:** Snapshot-specific file tracking all manifest files that compose that snapshot, along with manifest-level partition boundaries and summary stats.
*   **Manifest File:** Tracks an array of individual data files, partition values, row counts, and column-level lower/upper metrics.

#### 5. Explain the Iceberg metadata hierarchy.
```
Catalog Pointer 
      │
      ▼
Table Metadata JSON (v1.metadata.json, v2.metadata.json)
      │
      ▼ (Current Snapshot ID)
Manifest List (snap-123-manifest-list.avro)
      ├── Manifest File A (manifest-A.avro) ──> Data Files (file1.parquet, file2.parquet)
      └── Manifest File B (manifest-B.avro) ──> Data Files (file3.parquet, file4.parquet)
```

#### 6. What is the role of the metadata JSON file?
It maintains the authoritative, stateful snapshot history of the table: current schema, previous schemas, partition specifications, sort orders, snapshot identities, and audit trails of historical operations.

#### 7. What is the difference between data files and delete files?
*   **Data Files:** Contain active rows in Parquet/ORC format.
*   **Delete Files:** Store indicators of rows to skip during queries without rewriting base data files. Position Delete files identify rows by `(file_path, row_position)`; Equality Delete files identify rows matching specific key attributes.

#### 8. Explain Iceberg snapshots.
A snapshot represents the complete, immutable state of an Iceberg table at a specific point in time. Each write, append, delete, or merge operation commits a new atomic snapshot that points to an explicit manifest list.

#### 9. What is the difference between snapshot ID and sequence number?
*   **Snapshot ID:** A unique 64-bit integer identifying an individual commit/snapshot.
*   **Sequence Number:** A monotonically increasing integer assigned to each snapshot indicating its commit order. Manifest and data files inherit the sequence number of the snapshot in which they were created, enabling Iceberg to determine which delete files apply to which data files.

#### 10. What are manifest files and manifest lists?
*   **Manifest List:** Root inventory for a single snapshot; lists manifest files along with partition summaries for early pruning.
*   **Manifest File:** Contains row-level statistics, file paths, status (`ADDED`, `EXISTING`, `DELETED`), and column-level min/max bounds for individual Parquet data files.

#### 11. Explain Iceberg partitioning.
Partitioning in Iceberg maps row values directly to partition values using deterministic transforms without embedding physical partition directory structures into query predicates.

#### 12. How is Iceberg different from Hive partitioning?
Hive relies on explicit, physical filesystem directory paths (e.g., `/year=2024/month=05/day=12/`). Queries must filter explicitly on partition column names. Iceberg uses metadata mappings, allowing queries to filter directly on timestamp columns without referencing the underlying partition transform.

#### 13. What is hidden partitioning?
Hidden partitioning abstracts physical partitioning logic away from queries. If an Iceberg table is partitioned by `days(event_time)`, a query filtering on `event_time >= '2026-01-01'` automatically prunes partitions without requiring users to write manual partition-column predicates like `day = '2026-01-01'`.

#### 14. Explain partition evolution.
The ability to update a table's partitioning scheme (e.g., changing from `months(ts)` to `days(ts)`) via a simple metadata update without rewriting historical data. Old data remains indexed under the old layout, while new writes use the new specification. Iceberg handles both layouts transparently in a single query.

#### 15. What is schema evolution?
Schema mutations (adding, dropping, renaming, reordering, or widening types) occur purely as metadata operations without rewriting data files:
*   Columns are tracked using immutable **unique column IDs**, not names.
*   Renaming a column alters only the string mapping in the metadata JSON file, leaving raw Parquet files intact.

---

### B. Advanced Iceberg Features

#### 16. Explain ACID transactions in Iceberg.
Iceberg guarantees full ACID semantics:
*   **Atomicity:** Commits succeed or fail completely via atomic catalog swaps.
*   **Consistency:** Readers always see a complete, valid snapshot.
*   **Isolation:** Snapshot isolation prevents readers and writers from blocking each other.
*   **Durability:** Data is written to durable object storage before the metadata commit completes.

#### 17. How does Iceberg support atomic commits?
Iceberg commits rely on atomic operations in the underlying catalog:
*   In RDBMS/Hive Metastore: An ACID transaction swaps the table metadata pointer.
*   In AWS Glue / REST Catalog: A Compare-And-Swap (CAS) update operation checks if the current metadata file pointer matches the expected version before pointing it to the newly generated metadata file.

#### 18. What happens when two Spark jobs update the same Iceberg table simultaneously?
Both jobs stage files independently and attempt to commit using **Optimistic Concurrency Control (OCC)**:
1. Job A successfully executes the catalog CAS swap.
2. Job B's CAS swap fails because the base table version changed.
3. Job B inspects the changes committed by Job A. If the files written by Job A do not conflict with the partitions or rows touched by Job B, Job B re-bases its commit against the new snapshot and retries the commit automatically. If a data conflict exists, Job B throws a `CommitFailedException`.

#### 19. Explain optimistic concurrency control.
Writers assume no conflicts will occur, performing writes, data transformations, and manifest updates in memory and object storage without acquiring table-level locks. If a collision is detected at commit time, the failing writer retries or aborts based on conflict-detection validation rules.

#### 20. What is snapshot isolation?
Readers are isolated from concurrent writes. When a reader opens an Iceberg table, it binds to a specific `snapshot_id`. Concurrent commits generate new snapshot IDs, but the reader continues scanning the manifest tree of its pinned snapshot, ensuring stable reads.

#### 21. Explain time travel queries.
Iceberg enables querying historical table states by specifying a `snapshot-id` or timestamp:
```sql
SELECT * FROM prod.sales FOR SYSTEM_VERSION AS OF 8472910384720194;
SELECT * FROM prod.sales FOR SYSTEM_TIME AS OF '2026-01-01 00:00:00';
```
The query engine reads the metadata JSON file, identifies the snapshot active at that point in time, and scans that snapshot's manifest list.

#### 22. How do you perform rollback in Iceberg?
Using SQL or engine APIs to point the current table pointer to an earlier snapshot:
```sql
CALL catalog.system.rollback_to_snapshot('prod.sales', 8472910384720194);
```
This is an atomic metadata-only operation that restores the table state in seconds.

#### 23. What is the difference between rollback and snapshot expiration?
*   **Rollback:** Switches the active table pointer to a prior snapshot, keeping all historical data intact.
*   **Snapshot Expiration:** Administrative maintenance pruning old snapshots older than a retention threshold, deleting unreferenced manifest and underlying Parquet files from disk storage.

#### 24. Explain metadata cleanup.
The process of removing obsolete metadata JSON files, manifest lists, and manifests. Managed automatically by table properties:
*   `write.metadata.delete-after-commit.enabled=true`
*   `write.metadata.previous-versions-max=10`
Ensures metadata storage stays compact.

#### 25. What are orphan files?
Orphan files are physical data or delete files lingering in object storage that are not referenced by any valid snapshot in the table metadata (e.g., from failed tasks, aborted commits, or crashed executors).

#### 26. How do you remove orphan files safely?
Run the `remove_orphan_files` Spark procedure:
```sql
CALL catalog.system.remove_orphan_files(table => 'prod.sales', older_than => TIMESTAMP '2026-01-01 00:00:00');
```
*Always configure `older_than` to a safe buffer (e.g., 24-48 hours) to avoid deleting data files from active concurrent writes.*

#### 27. What is compaction in Iceberg?
Compaction merges numerous small files into optimal large files (typically 512MB-1GB). Iceberg compacts data via the `rewrite_data_files` procedure, which preserves snapshot isolation and commits the compacted files in a single atomic operation.

#### 28. Explain the difference between rewrite_data_files and rewrite_manifests.
*   **`rewrite_data_files`:** Compacts physical underlying data files (Parquet) to fix small file issues and sort/cluster data.
*   **`rewrite_manifests`:** Optimizes the metadata layer by combining small manifest files into larger manifests sorted by partition, speeding up query-planning phases.

#### 29. What is the role of delete files?
Delete files track removed or updated rows without rewriting the original base data files, supporting low-latency updates and deletions for row-level mutations.

#### 30. Explain position deletes versus equality deletes.
*   **Position Deletes:** Explicitly record the exact target file path and row offset of the deleted row (`file_path, pos`). Faster at read time because engines skip to the exact file offset.
*   **Equality Deletes:** Store a key-value condition (e.g., `id = 502`). Fast at write time (ideal for streaming ingestion), but introduces significant read-time overhead because engines must evaluate the condition against all scanned data files.

---

### C. Performance Optimization

#### 31. How does Iceberg perform partition pruning?
During query planning, the engine reads the snapshot's Manifest List, which contains min/max partition bounds for each manifest. Manifests outside the query's partition filter are pruned immediately without reading individual file metadata.

#### 32. Explain file-level statistics and predicate pushdown.
Manifest files track column-level metrics for every data file: `lower_bounds`, `upper_bounds`, `null_value_counts`, and `nan_value_counts`. If a query filters on `age > 30` and a data file's upper bound for `age` is 25, the engine skips that file entirely without reading its Parquet footers.

#### 33. How do you optimize small files in Iceberg?
1. Schedule recurring compaction jobs via Spark:
   ```sql
   CALL catalog.system.rewrite_data_files(
     table => 'prod.events',
     strategy => 'binpack',
     options => map('max-file-size-bytes', '536870912', 'target-file-size-bytes', '536870912')
   );
   ```
2. Enable auto-compaction features on engines that support them, and configure appropriate target commit sizes.

#### 34. What is the recommended file size for Iceberg data files?
Typically **256 MB to 512 MB** on object storage (S3/ADLS/GCS). Strikes the optimal balance between query scan parallelism, compression ratio, and avoiding small-file metadata proliferation.

#### 35. How does sorting or clustering improve query performance?
Sorting or Z-Ordering / Hierarchical clustering (Hilbert curves) groups similar column values into the same data files. This tightens column min/max bounds in manifest files, maximizing the number of files skipped during predicate evaluation.

#### 36. Explain partition transforms: identity, bucket, truncate, year, month, day, and hour.
*   **`identity`:** Uses the raw source value directly as the partition.
*   **`year`, `month`, `day`, `hour`:** Extracts temporal intervals from timestamp/date columns without creating separate string columns.
*   **`bucket(N, col)`:** Applies a deterministic 32-bit hash function modulo $N$ to distribute high-cardinality keys evenly across $N$ buckets.
*   **`truncate(L, col)`:** Truncates string values to $L$ characters or integers to fixed increments.

#### 37. How do you optimize Iceberg tables for high-volume streaming ingestion?
*   Use **Position Deletes** instead of Equality Deletes for update operations where possible.
*   Set `write.target-file-size-bytes=268435456` (256MB).
*   Increase commit intervals (e.g., 60-120s) to batch writes into larger files.
*   Run continuous background compaction pipelines in an isolated Spark cluster to merge streaming output files.

#### 38. How do you manage metadata growth?
*   Configure aggressive snapshot expiration:
    ```sql
    CALL catalog.system.expire_snapshots(table => 'prod.events', older_than => now() - interval 7 days);
    ```
*   Set `write.metadata.delete-after-commit.enabled=true`.
*   Run `rewrite_manifests` weekly to consolidate metadata manifests.

#### 39. How do you identify expensive metadata operations?
Profile query planning time via query execution plans (`EXPLAIN ANALYZE` in Trino/Spark). If planning duration exceeds several seconds, the manifest layer is fragmented, indicating too many un-compacted manifests or snapshots.

#### 40. How would you optimize queries on multi-terabyte Iceberg tables?
1. Enable Z-Ordering or Sort Orders on high-frequency filter keys (`rewrite_data_files` with `sort` strategy).
2. Ensure Manifest Lists are optimized by running `rewrite_manifests`.
3. Drop unneeded column statistics tracking via `write.metadata.metrics.column.<col>` on high-cardinality columns (e.g., long unique URLs) to keep metadata manifests lean.

---

### D. Iceberg Integration and Operations

#### 41. How does Iceberg integrate with Apache Spark?
Spark integrates via the DataSourceV2 API:
*   Supports Spark SQL batch read/writes, row-level updates/deletes/merges, and Structured Streaming.
*   Extensions provide maintenance procedures: `org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions`.

#### 42. How does Iceberg integrate with Flink?
Flink integrates through custom Source and Sink connectors:
*   Stream Sink writes records to data files and commits Iceberg snapshots aligned with Flink checkpoint intervals.
*   Supports streaming changelog ingestion via Equality and Position Deletes.

#### 43. How does Iceberg integrate with Trino?
Trino connects to the Iceberg Catalog natively, bypassing external computation engines. Trino executes query planning directly by reading manifest layers from object storage, leveraging predicate pushdown and min/max stats to achieve low-latency interactive SQL.

#### 44. What is the Iceberg catalog?
The central metadata store maintaining the current reference pointer to each table's latest metadata JSON file. It coordinates all atomic commits and ensures isolation across concurrent operations.

#### 45. Compare Hive Catalog, Hadoop Catalog, REST Catalog, and AWS Glue Catalog.
*   **Hive Metastore Catalog:** Uses HMS tables; updates table pointer using HMS transactions. Bound to Hive metastore availability.
*   **Hadoop Catalog:** Stores table pointers in a `version-hint.text` file on a filesystem. *Not recommended for object storage* (lacks atomic file renames).
*   **AWS Glue Catalog:** Serverless; uses Glue's native optimistic locking API (`UpdateTable`). Standard for AWS deployments.
*   **REST Catalog:** Decoupled client-server architecture serving metadata via an open HTTP OpenAPI specification. Highly scalable and the emerging industry standard.

#### 46. How does Iceberg work with object storage such as S3, ADLS, and GCS?
Because Iceberg tracks files explicitly via manifest paths, it eliminates all directory listings (`LIST` calls). It writes files using deterministic paths or hash-prefixed object names to avoid storage bucket prefix throttling (e.g., AWS S3 prefix request limits).

#### 47. How do you manage concurrent writes from multiple engines?
Rely on the centralized **Catalog** (e.g., REST Catalog or Glue). Both engines perform writes optimistically and attempt an atomic commit via the catalog's Compare-And-Swap mechanism, ensuring serializable or snapshot isolation across engines.

#### 48. How do you implement incremental reads using snapshots?
Engines read the delta between two snapshot IDs:
```sql
SELECT * FROM prod.sales 
WHERE start_snapshot_id = 10029384729102 
  AND end_snapshot_id = 10029384729850;
```
Iceberg inspects the manifest files associated with snapshots committed between those markers and returns only the newly appended or modified data files.

#### 49. How do you implement CDC using Iceberg?
Use **Merge-on-Read (MoR)**:
*   Incoming CDC events (Inserts, Updates, Deletes) are written by Spark or Flink as append files alongside Equality or Position Delete files.
*   Periodically run compaction jobs to reconcile delete files into new baseline Parquet files, keeping query performance fast.

#### 50. How do you manage schema compatibility across multiple processing engines?
Centralize schema governance via the Iceberg table format itself. Because schema evolution in Iceberg relies on unique internal integer column IDs rather than column names or ordinals, all engines reading from the shared catalog interpret renamed, added, or reordered columns consistently.

---

### E. Advanced Iceberg Scenarios

#### 51. An Iceberg table contains millions of small files. How would you optimize it?
1. Execute bin-pack data file compaction:
   ```sql
   CALL catalog.system.rewrite_data_files(
     table => 'prod.events',
     strategy => 'binpack',
     options => map('target-file-size-bytes', '536870912')
   );
   ```
2. Rewrite the manifest files to consolidate the metadata layer:
   ```sql
   CALL catalog.system.rewrite_manifests(table => 'prod.events');
   ```
3. Expire historical snapshots that reference the old small files to trigger physical deletion.

#### 52. A query scans the entire table despite partitioning. What would you investigate?
*   Check query filter predicates: Did the query wrap the partition column in an expression that bypasses partition pruning?
*   Verify partition transforms in the table metadata: Confirm the column's transform matches the query predicate.
*   Inspect table manifest statistics: Verify that manifests contain valid column metric bounds (`lower_bounds`, `upper_bounds`) and that metric generation wasn't disabled by table properties.

#### 53. Two streaming jobs are writing to the same Iceberg table. How would you handle commit conflicts?
*   Configure the commit retry policy: Increase `commit.retry.num-retries` (e.g., 10-20) and `commit.retry.min-wait-ms`.
*   Isolate write partitions: Ensure each streaming job writes to mutually exclusive partition keys.
*   Switch write modes: Use append-only writes, or consolidate both incoming streams into a single streaming job before writing.

#### 54. An Iceberg table has grown to thousands of snapshots. How would you manage it?
Schedule an automated maintenance DAG to run snapshot expiration:
```sql
CALL catalog.system.expire_snapshots(
  table => 'prod.events',
  older_than => now() - interval 3 days,
  retain_last => 50
);
```
This prunes old snapshots from the metadata tree and marks unreferenced files for removal.

#### 55. How would you implement GDPR deletion requirements in Iceberg?
1. Execute row-level deletes:
   ```sql
   DELETE FROM prod.users WHERE user_id = 'target_uuid';
   ```
2. Run data file compaction to physically purge the deleted records from underlying Parquet files:
   ```sql
   CALL catalog.system.rewrite_data_files('prod.users');
   ```
3. Immediately expire all older snapshots and clean orphan files to remove historical snapshots that still contain the deleted data.

#### 56. How would you recover an accidentally deleted Iceberg table?
*   If the table was dropped without purging data (`PURGE` not set): The underlying data and metadata files remain in object storage.
*   Find the most recent `v<version>.metadata.json` file in storage.
*   Register the table back into the catalog:
    ```sql
    CALL catalog.system.register_table('prod.users', 's3://bucket/metadata/v142.metadata.json');
    ```

#### 57. How would you implement incremental ingestion from Kafka into Iceberg?
Use **Spark Structured Streaming**:
```python
df = spark.readStream.format("kafka").options(...).load()

df.writeStream \
  .format("iceberg") \
  .outputMode("append") \
  .trigger(processingTime='60 seconds') \
  .option("checkpointLocation", "s3://bucket/checkpoints/") \
  .toTable("catalog.prod.kafka_stream")
```
Each streaming micro-batch commits an atomic snapshot to the Iceberg table.

#### 58. How would you design a CDC pipeline using Kafka, Spark, and Iceberg?
1.  **Debezium** captures row changes from the source database, publishing events with before/after state to Kafka.
2.  **Spark Structured Streaming** reads the Kafka CDC topic.
3.  Apply changes to Iceberg using the `MERGE INTO` statement inside a `foreachBatch` sink:
    ```sql
    MERGE INTO prod.customer target
    USING microBatchView source
    ON target.id = source.id
    WHEN MATCHED AND source.op = 'D' THEN DELETE
    WHEN MATCHED THEN UPDATE SET *
    WHEN NOT MATCHED AND source.op != 'D' THEN INSERT *;
    ```

#### 59. How would you handle schema changes from upstream Kafka producers?
*   Enforce schema registry validation upstream (Avro/Protobuf).
*   In the Spark streaming ingestion job, enable Iceberg's dynamic schema evolution:
    `.option("mergeSchema", "true")`
*   Iceberg automatically evolves table schemas when new nullable columns appear in incoming DataFrames without halting the streaming pipeline.

#### 60. How would you optimize Iceberg for both streaming ingestion and analytical queries?
Use a **hybrid ingestion and compaction design**:
*   Ingest via Spark/Flink using **Merge-on-Read (MoR)** with short commit intervals for low data latency.
*   Deploy an asynchronous compaction service (scheduled via Airflow) that regularly compacts small files and reconciles delete files into optimized Parquet files.
*   Queries hit analytical read models that bypass delete-file overhead while streaming continues uninterrupted.

---

## Part 4: End-to-End Architecture – Integrating Airflow, Kafka, Iceberg, and Spark (30 Questions)

### A. Architecture and System Design

#### 1. Design an end-to-end real-time data lakehouse using Kafka, Spark, and Iceberg.
```
Operational DBs ──> Debezium CDC ──> Kafka Topics (Bronze Stream)
                                            │
                                            ▼
                           Spark Structured Streaming
                                            │
                                            ▼
                         Iceberg Bronze Table (Append-Only)
                                            │
                                   Spark MERGE (MoR)
                                            ▼
                         Iceberg Silver Table (Clean / Validated)
                                            │
                                            ▼
Airflow Orchestrator ────> Spark Batch Aggregations
                                            │
                                            ▼
                          Iceberg Gold Tables (Optimized Datamarts)
                                            │
                                  Trino / Starburst
                                            ▼
                                  BI & ML Consumers
```

#### 2. How would you integrate Airflow with Kafka for workflow orchestration?
Use an event-driven architecture:
*   Configure an Airflow **Kafka Sensor** or a custom async Deferrable Operator listening for completion marker events on control topics.
*   Alternatively, an external microservice triggers Airflow DAGs via the Airflow REST API upon specific Kafka event patterns, passing the event payload into the DAG's configuration.

#### 3. Design a pipeline that ingests 100 million events per day from multiple sources.
*   **Edge:** Ingest records via API Gateway into an Amazon MSK (Kafka) cluster sized with 30 partitions per topic.
*   **Ingestion Engine:** Spark Structured Streaming consuming Kafka micro-batches triggered every 60 seconds.
*   **Storage Tier:** Write directly into partitioned Iceberg tables on object storage using snappy/zstd-compressed Parquet.
*   **Orchestration:** Airflow triggers hourly Silver layer compaction and daily Gold layer aggregation pipelines.

#### 4. How would you ingest Kafka data into Iceberg using Spark Structured Streaming?
```python
query = spark.readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "broker:9092") \
    .option("subscribe", "raw_events") \
    .option("startingOffsets", "latest") \
    .load() \
    .selectExpr("CAST(value AS STRING) as json_str") \
    .select(from_json("json_str", schema).alias("data")) \
    .select("data.*") \
    .writeStream \
    .format("iceberg") \
    .outputMode("append") \
    .trigger(Trigger.ProcessingTime("1 minute")) \
    .option("checkpointLocation", "s3://lake/checkpoints/events") \
    .toTable("lakehouse.bronze.events")
```

#### 5. How would you implement Bronze, Silver, and Gold layers using Iceberg?
*   **Bronze:** Raw, append-only immutable stream directly from Kafka, partitioned coarsely (e.g., `days(arrival_ts)`).
*   **Silver:** Enriched, cleansed, deduplicated tables with primary keys, updated via `MERGE INTO` operations, with schema constraints enforced.
*   **Gold:** Business-level aggregations and dimensional models (Star/Snowflake schema), sorted and clustered (Z-Order) for fast query access.

#### 6. How would you implement CDC from an operational database using Debezium, Kafka, and Iceberg?
1. Deploy **Debezium** connectors on Kafka Connect to stream RDBMS transaction log changes (WAL/Binlog).
2. Kafka receives envelope messages containing operation metadata (`before`, `after`, `op`).
3. Spark Structured Streaming consumes events and merges changes into an Iceberg table using `MERGE INTO`:
   * `op = 'd'` executes a deletion.
   * `op = 'c'` or `'u'` executes an upsert.

#### 7. How would you handle late-arriving events?
*   In Spark Streaming, define an event-time watermark:
    `.withWatermark("eventTime", "2 hours")`
*   Iceberg tables partitioned using **hidden partitioning** (`days(eventTime)`) route late-arriving events to their correct historical partitions automatically without needing manual directory rebalancing.

#### 8. How would you implement deduplication in a streaming pipeline?
*   **Within a stream window:** Use Spark streaming's stateful deduplication:
    `.dropDuplicates(["messageId", "eventTime"])`
*   **Across the storage layer:** Write micro-batches using `MERGE INTO` Iceberg tables:
    ```sql
    WHEN MATCHED AND target.event_timestamp < source.event_timestamp 
      THEN UPDATE SET *
    WHEN NOT MATCHED 
      THEN INSERT *
    ```

#### 9. How would you guarantee data quality across streaming and batch pipelines?
*   Integrate data quality validation frameworks like **Great Expectations** or **Soda** into pipelines.
*   In streaming pipelines, validate records against schemas and quarantine non-compliant records to a Dead Letter table.
*   In batch pipelines, use Airflow tasks to run post-load validation assertions. If checks fail, roll back the Iceberg snapshot before releasing data to Gold-layer consumers.

#### 10. How would you recover a pipeline after Kafka or Spark downtime?
1. Fix underlying cluster infrastructure issues.
2. Spark Structured Streaming automatically recovers using its checkpoint directory, which tracks the last successfully committed Kafka offsets and ongoing Iceberg transaction states.
3. Restart the streaming job. Spark resumes reading from the uncommitted offsets, ensuring zero data loss and idempotent writes to Iceberg.

#### 11. How would you coordinate batch compaction jobs through Airflow?
Create an Airflow DAG running off-peak that invokes Spark compaction procedures:
```python
compact_task = SparkSubmitOperator(
    task_id="compact_iceberg_tables",
    application="/opt/jobs/iceberg_compaction.py",
    conf={
        "spark.sql.extensions": "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions"
    },
    ...
)
```
The script runs `rewrite_data_files` and `rewrite_manifests` across targeted tables.

#### 12. How would you avoid Airflow triggering overlapping Iceberg maintenance jobs?
*   Configure DAG execution constraints: `max_active_runs=1`.
*   Assign tasks to a dedicated Airflow execution pool with a concurrency limit of 1: `pool='iceberg_maintenance_pool'`.
*   Alternatively, use an external distributed lock (e.g., Redis or DynamoDB lock) inside the compaction script.

#### 13. How would you implement incremental processing using Iceberg snapshots?
Airflow passes the previous and current snapshot IDs into a Spark job:
```python
df_incremental = spark.read \
    .format("iceberg") \
    .option("start-snapshot-id", last_processed_snapshot_id) \
    .option("end-snapshot-id", current_snapshot_id) \
    .load("catalog.silver.events")
```
Transforms run only over the incremental delta, and the latest `current_snapshot_id` is persisted for subsequent runs.

#### 14. How would you handle schema evolution from Kafka through to Iceberg?
1. The Kafka producer registers updated schemas with the Schema Registry.
2. Spark Structured Streaming deserializes events with schema evolution enabled.
3. Configure the Iceberg table with `spark.sql.iceberg.check-nullability=false` and set `.option("mergeSchema", "true")`.
4. Iceberg evolves the target table schema automatically as new nullable columns are encountered.

#### 15. How would you implement replay and backfill for historical Kafka events?
*   If data remains within Kafka's retention window, spin up an isolated backfill consumer group and seek offsets back to the desired historical timestamp using `offsetsForTimes`.
*   If Kafka has already aged out the data, backfill from the immutable Iceberg **Bronze Layer** using Spark batch jobs to re-compute historical metrics.

---

### B. Integrated Real-World Scenarios

#### 16. Kafka ingestion is running successfully, but Iceberg snapshots are not getting committed. How would you troubleshoot?
1. Check the Spark driver and executor logs: Are micro-batches hanging on a slow write phase?
2. Inspect the catalog: Is the catalog (Glue/REST/HMS) timing out or failing during the commit phase?
3. Check Spark checkpoints: Investigate if the checkpoint storage filesystem has lock contention or write permission errors.
4. Verify resource availability: Ensure executors have enough memory to complete the write phase without entering Garbage Collection loops.

#### 17. Airflow triggers a Spark job, but the Spark job fails halfway through. How would you implement recovery?
Because Iceberg operations are atomic, a failed Spark job leaves no partial writes—the current snapshot pointer remains on the last successful state.
*   Configure the Airflow task with retries (`retries=2`).
*   On retry, the Spark job re-runs the computation clean. Ensure the job uses deterministic writes (`MERGE INTO` or dynamic partition overwrite) so the operation is fully idempotent.

#### 18. Kafka consumer lag is increasing while Iceberg writes are successful. What would you investigate?
1. Incoming traffic spike: The producer write rate is exceeding Spark's single-batch processing capacity.
2. Micro-batch duration drift: If micro-batch execution times exceed the trigger interval, consumer lag builds up.
3. Solution: Scale Spark executor cores, increase `maxOffsetsPerTrigger` to process larger batches, or increase Kafka topic partitions and allocate more Spark reader tasks.

#### 19. Iceberg query performance suddenly degrades after several weeks of streaming ingestion. What could be the reason?
Small file proliferation and un-compacted delete files:
*   High-frequency streaming commits generate thousands of small Parquet files and equality/position delete files.
*   Query engines must read and join these delete files on every query scan.
*   **Fix:** Run `rewrite_data_files` to compact small files and merge delete files into new baseline data files, and run `expire_snapshots` to clean up older metadata.

#### 20. How would you ensure that a batch backfill does not conflict with real-time ingestion?
*   Perform backfills on an isolated **Iceberg Branch** (WAP - Write-Audit-Publish pattern):
    ```sql
    ALTER TABLE prod.sales CREATE BRANCH backfill_2025;
    -- Target batch writes explicitly to the branch
    ```
*   Run audit checks against the branch.
*   Fast-forward or merge the branch back into the main branch, relying on Iceberg's conflict resolution to merge changes without blocking active streaming writes.

#### 21. How would you design a platform supporting 100+ source systems?
*   **Metadata-driven Architecture:** Store connection configs, ingestion schedules, schemas, and routing destinations in a centralized metadata database.
*   **Dynamic Pipelines:** Airflow reads configuration files to dynamically build and run standardized ingestion pipelines.
*   **Ingestion Engine:** Standardized Kafka Connect and Spark templates that parse data driven by the centralized metadata catalog.

#### 22. How would you manage schema changes without breaking downstream dashboards?
*   Apply the **Tolerance Reader Pattern**: Never drop or rename columns directly in Gold-layer tables.
*   Mark columns deprecated, add new columns alongside them, and use logical SQL Views over the Gold Iceberg tables to provide stable schemas to dashboards while underlying tables evolve.

#### 23. How would you implement end-to-end observability?
*   **Metrics:** Collect JMX metrics from Kafka and Spark, and StatsD metrics from Airflow, aggregating them in Prometheus and Grafana.
*   **Distributed Tracing:** Propagate a correlation ID (`x-correlation-id`) through Kafka record headers and Spark processing stages.
*   **Data Lineage:** Implement **OpenLineage** integration across Airflow and Spark, visualizing lineage graphs through tools like Marquez or Atlan.

#### 24. How would you build a metadata-driven ingestion framework?
1. Store ingestion specifications in a configuration repository:
   ```json
   {"source_table": "orders", "pk": "order_id", "frequency": "hourly", "watermark_col": "updated_at"}
   ```
2. Build an Airflow DAG factory that parses configurations and generates ingestion DAGs dynamically.
3. DAGs invoke parameterized Spark jobs that read source deltas, apply schema transformations, and merge into target Iceberg tables.

#### 25. How would you design a cost-efficient data lakehouse for petabyte-scale data?
*   Use cold storage tiering: Transition unreferenced data and expired snapshots to lower-cost object storage tiers (e.g., S3 Glacier Instant Retrieval).
*   Use Spot/Preemptible cloud compute instances for stateless Spark workers, backed by checkpoint storage.
*   Use aggressive partition pruning and Z-Ordering on Iceberg tables to minimize the volume of data scanned by query engines like Trino, reducing scan costs.

#### 26. How would you ensure consistent processing across batch and streaming workloads?
Unify batch and streaming around the **same storage format (Iceberg)** and execution engine (Spark). Both workloads execute against the same table definitions and use identical business logic libraries, with streaming handling low-latency ingestion and batch handling heavy analytical transformations.

#### 27. How would you coordinate Spark jobs running through Airflow with continuous Kafka ingestion?
*   Streaming ingestion writes to the **Bronze** layer continuously.
*   Batch transformation DAGs scheduled via Airflow query Bronze and merge into **Silver** at set time intervals.
*   Airflow queries snapshot ranges (`start-snapshot-id` to `end-snapshot-id`) so batch jobs process well-defined increments without interfering with the continuous streaming writer.

#### 28. How would you implement data lineage across Kafka topics, Spark transformations, and Iceberg tables?
*   Use the **OpenLineage** standard.
*   Configure the Spark OpenLineage agent (`spark.extraListeners=io.openlineage.spark.agent.OpenLineageSparkListener`).
*   The agent captures runtime execution plans, mapping inputs (Kafka topics) to outputs (Iceberg snapshot IDs) and sending metadata events to a lineage backend.

#### 29. How would you design a multi-tenant lakehouse platform?
*   **Storage Isolation:** Isolate tenant data into separate S3 prefixes or accounts, governed by IAM policies.
*   **Catalog Isolation:** Use a REST Catalog that maps namespaces to tenant roles.
*   **Compute Isolation:** Run dedicated Spark/Trino clusters per tenant, or enforce fine-grained compute resource quotas using Kubernetes namespaces.

#### 30. How would you implement security, governance, and access control across the entire data platform?
*   **Data at Rest / in Transit:** Enforce TLS encryption in transit and KMS customer-managed keys (CMK) at rest.
*   **Access Control:** Use **Apache Ranger** or lakehouse governance platforms to enforce column-level security and row-level filtering over Iceberg tables.
*   **Audit Logging:** Enable cloud storage audit logging (AWS CloudTrail) and query-engine access logging for compliance tracking.

---

## Part 5: Production Troubleshooting, Performance Optimization, and System Design (45 Questions)

### A. Production Troubleshooting

#### 1. How would you troubleshoot a production data pipeline that has suddenly stopped processing?
1. **Identify the failure point:** Check Airflow task states to determine if the pipeline failed during scheduling, ingest, compute, or write.
2. **Review logs:** Inspect Airflow task logs, Spark driver stdout/stderr, and Kafka consumer lag metrics.
3. **Check external dependencies:** Verify database connectivity, API availability, and authentication token/secret validity.
4. **Check resources:** Inspect compute resource usage (K8s pod evictions, Spark OOMs, cloud storage throttling).
5. **Mitigate and recover:** Clear failed Airflow tasks to re-trigger, or restart failing streaming checkpoints after addressing root causes.

#### 2. How would you identify whether a pipeline bottleneck is caused by Airflow, Kafka, Spark, or Iceberg?
*   **Airflow:** Check if TaskInstances spend prolonged time in `queued` or `scheduled` state before worker pickup.
*   **Kafka:** Check if consumer lag is high while Spark executor CPU utilization remains low (indicating slow broker fetch speeds or skewed partitions).
*   **Spark:** Inspect the Spark UI: Check for prolonged stage execution, skewed tasks, high Garbage Collection pause times, or high shuffle read/write overhead.
*   **Iceberg:** Check if the Spark driver is stuck during the table commit phase, or if query planning takes excessively long (indicating metadata file fragmentation).

#### 3. How would you investigate intermittent pipeline failures?
*   Check for resource limits: Look for memory spikes causing intermittent kernel OOMKills (`dmesg -T` or K8s pod status `OOMKilled`).
*   Network stability: Check for transient DNS resolution drops or network timeouts when connecting to databases or storage.
*   Concurrency collisions: Inspect Iceberg commit logs for concurrent write conflicts (`CommitFailedException`).

#### 4. How would you troubleshoot data loss in an end-to-end streaming pipeline?
1. Inspect producer configurations: Was `acks=all` set? Were unrecoverable errors dropped in callbacks?
2. Inspect consumer metrics: Was `enable.auto.commit` enabled, potentially advancing offsets before data finished processing?
3. Check retention windows: Did consumer lag exceed topic retention limits, causing unread messages to be deleted?
4. Audit Iceberg table history: Query snapshot logs using Iceberg's time travel features to identify if an accidental delete or partition overwrite dropped records.

#### 5. How would you identify and resolve duplicate records across distributed processing systems?
*   **Identification:** Run group-by queries over natural business keys with counts greater than one:
    ```sql
    SELECT business_id, COUNT(*) FROM prod.orders GROUP BY business_id HAVING COUNT(*) > 1;
    ```
*   **Resolution:** Trace the pipeline to confirm if failures caused non-idempotent task retries. Enforce deduplication via upserts (`MERGE INTO`), use idempotent producers in Kafka, and apply watermarked deduplication in Spark.

#### 6. How would you investigate missing or delayed data in downstream Iceberg tables?
1. Trace upstream watermarks: Check timestamps of records entering Kafka vs. timestamps committed to Iceberg.
2. Check for partition filter mismatches: Verify whether late-arriving records were routed to older historical partitions.
3. Inspect delete files: Confirm whether active Position or Equality delete files are filtering out expected records during read operations.

#### 7. How would you troubleshoot a sudden increase in end-to-end data latency?
*   Check each pipeline stage's latency: Break down duration across Producer $\rightarrow$ Kafka $\rightarrow$ Spark $\rightarrow$ Iceberg $\rightarrow$ Downstream tables.
*   Inspect Kafka consumer lag: Identify if lag is spiking due to an influx of incoming records.
*   Inspect Spark stages: Check if long shuffle stages or data skew are delaying micro-batch commits.

#### 8. How would you perform root-cause analysis for recurring production failures?
1. Collect data: Collate failure timelines, system metrics, and relevant logs.
2. Build a timeline: Correlate error log timestamps with infrastructure events, deployment schedules, and traffic spikes.
3. Apply the "5 Whys" methodology to drill down from immediate symptoms to underlying systemic causes.
4. Implement preventive measures: Add automated alerting, adjust resource quotas, implement retries, and document findings in an incident post-mortem.

#### 9. How would you recover a pipeline after prolonged infrastructure downtime?
1. Prevent downstream system overload: Temporarily throttle processing rates or pause non-critical consumers.
2. Scale compute resources: Increase Spark executor counts and Kafka broker resources to process the accumulated backlog faster.
3. Process in chunks: If using batch, execute historical runs sequentially rather than triggering all backfill runs at once.
4. Verify data integrity: Run automated reconciliation checks before unpausing downstream consumption.

#### 10. How would you implement automated recovery and retry mechanisms?
*   Configure exponential backoff and jitter on all network-bound tasks and API calls.
*   Use Dead Letter Queues (DLQs) to isolate poison messages without halting processing pipelines.
*   Implement self-healing tasks in Airflow using `on_retry_callback` hooks to clean up intermediate staging artifacts before restarting.

---

### B. Performance Optimization

#### 11. How would you optimize Airflow scheduler performance for thousands of DAGs?
*   Decouple DAG parsing by running standalone `dag-processor` instances.
*   Increase parsing intervals: Set `min_file_process_interval = 60` and `dag_dir_list_interval = 300`.
*   Scale Airflow schedulers horizontally (active-active mode).
*   Use PgBouncer for database connection pooling to prevent metadata DB connection limits from throttling scheduler queries.

#### 12. How would you optimize Kafka throughput and reduce consumer lag?
*   **Producers:** Enable LZ4 compression, increase `batch.size` to 64KB, and set `linger.ms=20`.
*   **Kafka Cluster:** Scale topic partitions to allow higher consumer parallelism.
*   **Consumers:** Increase `max.poll.records`, optimize downstream processing using multi-threaded execution pools, and avoid long blocking calls in consumer loops.

#### 13. How would you optimize Spark Structured Streaming for high-volume ingestion?
*   Set an appropriate trigger interval (e.g., `Trigger.ProcessingTime("30 seconds")` or `"1 minute"`) to allow efficient batching.
*   Tune micro-batch limits using `maxOffsetsPerTrigger` to protect executors from memory spikes during traffic surges.
*   Use RocksDB for streaming state store management instead of the default JVM heap state store to avoid Garbage Collection pauses.

#### 14. How would you optimize Iceberg read and write performance?
*   **Writes:** Configure target file sizes to 256MB-512MB, write with Snappy or ZSTD compression, and prefer Position Deletes over Equality Deletes.
*   **Reads:** Periodically compact small files using `rewrite_data_files`, optimize manifests with `rewrite_manifests`, and sort or Z-Order data along high-cardinality filter columns.

#### 15. How would you identify and resolve data skew in distributed Spark processing?
*   **Identification:** In the Spark UI, inspect task execution durations within a stage. If a few tasks run significantly longer than others and process much larger data volumes, data skew is present.
*   **Resolution:**
    *   Enable Spark Adaptive Query Execution (AQE): `spark.sql.adaptive.skewJoin.enabled=true`.
    *   Salt skewed join keys with random integers to distribute keys across multiple partitions.
    *   Use broadcast joins (`broadcast(small_df)`) if one side of the join is small enough to fit in executor memory.

#### 16. How would you optimize small-file generation across the lakehouse?
*   In Spark batch jobs, replace blind dynamic inserts with explicit partition sorting or use `repartitionByRange` before writing.
*   Tune Iceberg table properties:
    `write.target-file-size-bytes = 536870912` (512MB).
*   Schedule recurring Airflow maintenance DAGs to run `rewrite_data_files` bin-packing procedures across lakehouse tables.

#### 17. How would you optimize partitioning strategies for large-scale analytical queries?
*   Avoid over-partitioning: Keep individual partitions sized between a few gigabytes and tens of gigabytes; avoid partitioning down to granularities that generate files smaller than 128MB.
*   Use Iceberg hidden partitioning (e.g., `days(event_time)`) instead of string columns.
*   Combine coarse partitioning with Iceberg Z-Ordering/Sorting over low-cardinality filter columns.

#### 18. How would you tune Spark executor memory, cores, and parallelism?
Use the **5-Core Rule** to optimize HDFS/object-storage I/O throughput:
*   Assign 5 cores per executor: `--executor-cores 5`.
*   Calculate executor memory: Divide total node memory by the number of executors per node, leaving a 10% allocation for OS overhead and setting `spark.executor.memoryOverhead` to 10-15%.
*   Set default parallelism to $2 \times \text{total executor cores}$.

#### 19. How would you reduce end-to-end processing latency?
*   Reduce streaming trigger intervals and eliminate multi-hop intermediate disk-staging steps.
*   Use fast network-serialization libraries (Kryo serializer in Spark).
*   Enable streaming push-based ingestion into Iceberg using Merge-on-Read, relying on background asynchronous compaction to optimize files offline.

#### 20. How would you optimize infrastructure cost without compromising reliability?
*   Run stateless Spark workers and batch jobs on Cloud Spot/Preemptible VMs, keeping the Spark Driver on an On-Demand instance.
*   Configure storage lifecycle policies to transition raw Bronze data and historical Iceberg snapshots to colder object storage tiers.
*   Autoscale compute clusters based on workload demand, scaling down to zero during idle periods.

---

### C. Scalability and System Design

#### 21. How would you design a distributed data platform supporting thousands of pipelines?
*   **Decoupled Architecture:** Build a layered platform separating Orchestration (Airflow), Ingestion (Kafka), Storage (Iceberg on S3), Compute (Spark/Trino on EKS), and Governance.
*   **Configuration-Driven Ingestion:** Ingestion pipelines are defined via declarative YAML/JSON configuration files, not bespoke code.
*   **CI/CD Automation:** Standardize testing, deployment, and schema validation through automated deployment pipelines.

#### 22. How would you design a platform that supports millions of Kafka events per second?
*   **Cluster Sizing:** Deploy a Kafka cluster across multiple availability zones with 500+ partitions distributed across high-performance NVMe storage nodes.
*   **Producers:** Enable LZ4 compression, set `linger.ms=50`, and configure large record batches.
*   **Consumers:** Run autoscaling Spark Structured Streaming jobs on Kubernetes, scaling worker pods based on consumer lag metrics.

#### 23. How would you design a petabyte-scale data lakehouse using Iceberg?
*   **Storage Tier:** Store data in cloud object storage using Iceberg's metadata format.
*   **Metadata Management:** Use the Iceberg REST Catalog or AWS Glue Catalog backed by aggressive snapshot expiration and weekly manifest compaction.
*   **Compute Tier:** Decouple read and write compute: Run dedicated Spark clusters for ingestion and Trino clusters for ad-hoc analytical queries.

#### 24. How would you design a highly available and fault-tolerant data platform?
*   Eliminate Single Points of Failure (SPOFs) across all components:
    *   Deploy multi-scheduler Airflow setups backed by multi-AZ PostgreSQL RDS.
    *   Deploy Kafka with a minimum replication factor of 3 and `min.insync.replicas=2`.
    *   Store data on durable object storage with 99.999999999% durability.
*   Automate failure recovery through cluster orchestrators (Kubernetes pod restarts, node auto-recovery).

#### 25. How would you implement multi-region disaster recovery?
*   **Active-Passive DR:**
    *   Replicate Kafka data asynchronously using MirrorMaker 2.
    *   Enable Cross-Region Replication (CRR) on cloud storage buckets containing Iceberg data.
    *   Deploy infrastructure using Terraform scripts, enabling rapid spinning up of secondary-region compute engines with Recovery Time Objective (RTO) $< 1$ hour.

#### 26. How would you design a platform supporting both real-time analytics and batch processing?
Implement a **Kappa Architecture** unified around Apache Iceberg:
*   Real-time events stream into Kafka and are written to Iceberg via Spark/Flink in near-real time (MoR).
*   Batch transformation pipelines run on the same Iceberg tables using snapshot isolation.
*   Analytical engines (Trino) query the unified Iceberg tables, accessing both fresh streaming data and historical records through a single SQL interface.

#### 27. How would you design a metadata-driven ingestion framework for hundreds of source systems?
1. Store source connection strings, extraction schedules, schema definitions, and validation checks in a metadata database.
2. Build an Airflow ingestion factory that reads configurations and deploys parameterized pipeline DAGs.
3. Standardize execution logic inside reusable Docker images running Spark, ensuring new sources require only configuration entries rather than custom code.

#### 28. How would you implement end-to-end monitoring, logging, alerting, and data observability?
*   **Metrics:** Collect system and pipeline metrics using Prometheus and Grafana.
*   **Logging:** Centralize logs using Fluentbit, Elasticsearch, and Kibana (ELK stack).
*   **Observability:** Implement OpenLineage to track dataset dependencies, and use Great Expectations to monitor data quality trends and schema drift.
*   **Alerting:** Route critical pipeline failures and SLA breaches to PagerDuty, and non-critical warnings to Slack.

#### 29. How would you design data governance, encryption, access control, and auditing?
*   **Encryption:** Enforce TLS 1.3 for data in transit and KMS customer-managed keys for data at rest.
*   **Access Control:** Use role-based access control (RBAC) via Apache Ranger to enforce column masking and row-level filtering.
*   **Auditing:** Route access logs to a secure, write-once audit log bucket for compliance tracking.

#### 30. How would you design a zero-downtime migration from an existing data platform to Kafka and Iceberg?
1. **Dual Ingestion:** Ingest data into both legacy and new platforms concurrently (e.g., using a Kafka consumer that fans out to both).
2. **Historical Backfill:** Backfill historical data into Iceberg tables in the background.
3. **Reconciliation:** Run automated data parity checks to validate that queries produce identical results across both platforms.
4. **Cutover:** Point downstream dashboards and analytical queries to Iceberg tables, then decommission the legacy platform.

---

### D. Architecture Decisions and Technical Leadership

#### 31. How do you decide between batch processing and stream processing?
*   **Stream Processing:** Required when business decision latency must be $< 1$ minute (e.g., fraud detection, real-time alerting), when data arrives continuously, and when downstream consumers can handle continuous updates.
*   **Batch Processing:** Best suited for high-throughput, compute-heavy transformations (e.g., complex multi-table joins, ML feature extraction, financial reconciliation) where latency tolerances range from 15 minutes to 24 hours and cost efficiency is paramount.

#### 32. When would you choose Kafka over traditional message queues?
Choose **Kafka** when you need:
*   High-throughput, horizontal scalability across distributed partitions.
*   Message replayability and retention over extended periods.
*   Multiple independent consumer groups reading the same stream at different paces.
Choose **traditional message queues (RabbitMQ/SQS)** when you need fine-grained, message-level routing, complex task queuing, or selective message acknowledgments.

#### 33. Why would you choose Iceberg over Delta Lake or Apache Hudi?
*   **Engine Independence:** Iceberg offers first-class support across Spark, Trino, Flink, and Presto without vendor bias.
*   **Clean Specification:** Decouples logical table design from physical storage layouts, enabling features like hidden partitioning and partition evolution.
*   **Community Momentum:** Wide cross-industry adoption backed by the Apache Software Foundation, avoiding single-vendor governance lock-in.

#### 34. How do you establish data engineering coding standards?
*   Standardize on modular design patterns, clean code principles, and unified project templates.
*   Enforce code quality with pre-commit hooks: linting (`black`, `flake8`, `sqlfluff`), type annotations (`mypy`), and unit test coverage thresholds.
*   Mandate automated CI/CD validation before code merges to production branches.

#### 35. How do you conduct architecture reviews?
Use an **Architecture Decision Record (ADR)** process:
*   Evaluate proposed systems against defined operational requirements, cost projections, scalability limits, failure modes, and security standards.
*   Gather stakeholders (Data Engineers, Platform Engineers, Security, Product) to review trade-offs, identify architectural bottlenecks, and approve design proposals.

#### 36. How do you mentor junior and mid-level engineers?
*   Run structured code and design reviews focusing on explaining architectural trade-offs ("why"), not just syntax.
*   Pair on complex production incidents and root-cause analyses.
*   Establish clear technical growth tracks and encourage engineers to lead projects with architectural guidance.

#### 37. How do you handle production incidents and root-cause analysis?
*   **Incident Response:** Form an incident response team, establish a command channel, focus on immediate mitigation (e.g., failing over, rolling back deployments), and keep stakeholders informed.
*   **Post-Mortem:** Conduct blameless post-mortem reviews to construct incident timelines, identify root causes, and track action items to prevent recurrence.

#### 38. How do you establish SLAs and SLOs for data pipelines?
*   **SLO (Service Level Objective):** Internal targets (e.g., "Pipeline commits data within 15 minutes of interval close 99.5% of the time").
*   **SLA (Service Level Agreement):** External commitments with defined consequences for breaches (e.g., "Gold analytics data available by 6:00 AM UTC").
*   Align SLAs with actual business requirements, avoiding over-engineering for real-time latency when hourly availability suffices.

#### 39. How do you estimate infrastructure costs for a large-scale data platform?
Calculate bottom-up costs across four dimensions:
1.  **Storage:** Projected data growth $\times$ retention period $\times$ replication factors $\times$ cloud storage pricing tiers.
2.  **Compute:** Total cores and RAM needed for ingestion, batch jobs, and ad-hoc queries $\times$ hourly VM runtime costs.
3.  **Network:** Cross-AZ and cross-region egress data volume rates.
4.  **Operational Overhead:** Managed service licenses (e.g., Confluent Cloud, Databricks) and monitoring tools.

#### 40. How do you handle disagreements over architectural decisions?
*   Base discussions on objective evaluation criteria: performance benchmarks, operational costs, team skill sets, and alignment with business requirements.
*   Build quick **Proof of Concepts (PoCs)** to evaluate competing technical options against agreed-upon performance metrics.
*   Foster a culture of "disagree and commit" once a clear decision has been reached.

#### 41. How do you plan zero-downtime migrations?
Use the **Strangler Fig Pattern**:
1. Build the new platform alongside the existing one.
2. Ingest and process data in parallel across both systems.
3. Validate data parity between outputs.
4. Gradually shift consumer queries and downstream pipelines to the new platform in controlled phases.
5. Decommission the legacy platform once all workloads run cleanly on the new system.

#### 42. How do you ensure data governance and security?
*   Automate data classification at ingestion to identify PII/sensitive data.
*   Enforce fine-grained access policies using tools like Apache Ranger to control column-level access and apply data masking.
*   Maintain audit logging across all data access and modifications to satisfy regulatory compliance standards (GDPR, HIPAA, SOC 2).

#### 43. How do you prioritize technical debt?
Maintain a technical debt backlog alongside feature roadmaps. Quantify tech debt in business terms: operational risk, incident frequency, developer velocity impact, and infrastructure cost. Allocate a consistent portion (e.g., 20%) of each sprint to address high-priority technical debt.

#### 44. How do you measure data platform reliability?
Track key platform health metrics:
*   **Pipeline Success Rate:** Percentage of scheduled pipelines that complete successfully within their SLA window.
*   **Data Freshness / Latency:** Time elapsed between event occurrence and query availability.
*   **Mean Time to Detect (MTTD) & Mean Time to Recover (MTTR):** Speed of identifying and resolving production failures.
*   **Data Parity & Quality:** Frequency and volume of schema violations, missing values, or corrupted records detected by data validation checks.

#### 45. Describe a major production incident you resolved and the architectural improvements you implemented afterward.
*   **Incident:** A production streaming pipeline crashed due to a sudden 10x traffic spike from an upstream service. This caused Kafka consumer lag to mount, resulting in Spark executors running out of memory (OOMKilled) as micro-batches swelled, which triggered repeated rebalance loops.
*   **Immediate Mitigation:** Scaled Spark streaming resources, increased Kafka consumer group timeouts (`max.poll.interval.ms`), and configured `maxOffsetsPerTrigger` to cap the number of records Spark pulled per micro-batch, stabilizing consumption rates.
*   **Architectural Improvements:**
    1. Implemented **rate-limiting and backpressure controls** on streaming ingestion jobs to prevent runaway batch sizes during traffic spikes.
    2. Converted the ingestion layer to use **Iceberg Merge-on-Read** with position deletes, isolating streaming writes from batch compaction workloads.
    3. Added predictive alerting on consumer lag trends in Datadog to notify the engineering team before lag causes SLA breaches.