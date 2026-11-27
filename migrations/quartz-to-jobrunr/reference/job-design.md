# Job design and production configuration

Read this before phase 3 on every project. It is the JobRunr best-practice material from the website
(`documentation/background-methods/best-practices`, `passing-arguments`, `deleting-jobs`,
`logging-progress`, `deployment`, `testing`, `guides/advanced/durable-executions`) plus the patterns
used in the JobRunr Finance demo (https://github.com/jobrunr/storyline-demo, `demo-solution`, JobRunr Pro 9 on Spring Boot 4),
reduced to what a Quartz migration has to decide. Everything below was checked against the OSS sources in
October 2026; Pro-only calls are marked. Re-check a call against the version you use when in doubt.

## Arguments: ids, not entities

- A job is a serialised method call. Arguments are JSON in `jobrunr_jobs.jobasjson`; they are
  deserialised days later by whatever code version picks the job up. Pass the **id** and load the row
  inside the job (`sendWelcomeEmail(long userId)`), not the entity. Three reasons the docs give:
  storage size, stale data (the row may have changed or vanished), and rolling deploys (a changed
  argument class breaks every pending job; the default Jackson mapper rejects unknown properties, so
  an old node fails on a payload a new node wrote).
- The exception, used in the Finance demo: data that **does not exist yet** anywhere else
  (`createNewCreditCard(CreditCard card)` persists the card inside the job). Then the argument is a
  plain JSON-serialisable DTO (a record, or a class with a no-arg constructor that may be private),
  nothing with a Hibernate proxy, a lazy collection or an `Instant` the mapper cannot handle.
- A Quartz `JobDataMap` that carried whole objects (`put("order", order)`, serialised with the JDBC
  store's `useProperties=false`) is the usual place this bites: list each key with its type in the
  inventory and decide id or DTO per key.
- Add a serialisation round-trip test for every custom argument class and every `runStepOnce` result
  type (`tests.md`), ideally a snapshot test on the JSON.

## Lambdas: one small method call

- JobRunr analyses the lambda with ASM at enqueue time: **one** method call, on a `public` method,
  arguments evaluated **before** the lambda (`var dto = convert(x); enqueue(() -> svc.run(dto))`),
  never a bean passed as a lambda argument (`enqueue(x -> doWork(x))` fails, `x -> x.doWork()` works).
  Small lambdas with simple arguments let JobRunr cache the job details, which is what makes
  enqueueing from a web request fast.
- `@Job(name = "... %0")` puts the first argument in the dashboard; `%X{key}` reads the SLF4J MDC.
- SLF4J **MDC is captured** when the job is created (`MDCMapper.saveMDCContextToJob`) and restored
  while it runs, so correlation ids survive. Nothing else does: Spring `SecurityContext`, tenant
  `ThreadLocal`s, Micrometer observations have to become arguments.
- Need `JobContext` (steps, dashboard log, progress bar, labels, retry count)? Add a `JobContext`
  parameter and pass `JobContext.Null` at the call site; JobRunr injects the real one. In a
  `JobRequestHandler` call `jobContext()` instead. Never call methods on `JobContext.Null` in tests
  (NPE): use `MockThreadLocalJobContext`.

## Re-entrant jobs: every deploy re-runs something

- Quartz re-ran a job only on a misfire or an explicit `refireImmediately`. JobRunr re-runs on every
  thrown exception (10 retries by default) **and on every deploy**: on shutdown it waits
  `interrupt-jobs-await-duration-on-stop` (10 s default), interrupts the rest, and another node picks
  those jobs up and runs them **from the start**. Put that in the behaviour changes.
- So every job body must survive being run twice: a `sent` flag checked before the mail, an
  idempotency key on the payment call, `INSERT ... ON CONFLICT`. Where a job does several things that
  must not repeat, make it a **durable job** with `jobContext.runStepOnce("step-id", () -> ...)`:
  - Step ids are the identity: stable across deployments, unique inside the job. Renaming one makes
    it a new step; reusing one marks the second step done before it ran.
  - A step that returns a value is stored and **replayed** on the retry; branch on replayed results,
    never on fresh `Instant.now()` or a random draw outside a step (wrap non-deterministic decisions
    in their own step). Code outside steps runs on every attempt: keep it side-effect free.
  - OSS saves the step markers on its normal save cadence; a thrown exception saves them at once. A
    hard kill in the window after a step finished can re-run that one step, so the work inside a step
    still needs its idempotency key. Pro saves after every step.
  - Expression lambda `() -> svc.call()` picks the supplier overload and stores the return value;
    use a block `() -> { svc.call(); }` for steps with nothing to keep.
  - Log inside the step (`jobContext.logger().info(...)`), so a skipped step shows no line and the
    resume is visible in the dashboard history.
- Never swallow: `catch (Exception e) { log }` makes a failed job SUCCEEDED. Log and rethrow, or do
  not catch. A deterministic failure that must not retry throws `JobRunrException(message, true)`; the
  Finance demo gives it a name, `class NonRetryableException extends JobRunrException { super(msg, true); }`,
  and throws it where the row is gone or the server lacks a required capability. Per-exception retry
  policies (`PerJobRetryPolicy`, `DoNotRetryPolicy`) are Pro.
- **`InterruptedException`**: deleting a PROCESSING job and the shutdown wait both interrupt the worker
  thread. Declare `throws InterruptedException` and let it propagate, or re-interrupt
  (`Thread.currentThread().interrupt()`) before throwing. A Quartz job that caught it and continued, or
  a loop with no blocking call, is **uninterruptible** under JobRunr: delete does nothing until it
  ends, and shutdown waits the full grace period. Check `Thread.currentThread().isInterrupted()` in
  long loops.

## Transactions: scheduling is no longer inside yours

Spring Boot's Quartz auto-configuration gave the JDBC `JobStore` the application's
`PlatformTransactionManager` (`SchedulerFactoryBean.setTransactionManager`, `LocalDataSourceJobStore`),
so `scheduler.scheduleJob(...)` inside a `@Transactional` method committed and rolled back **with** the
business rows. JobRunr OSS saves the job on its own connection the moment you call `enqueue`:

- a rollback after `enqueue` leaves a job that runs against rows that never existed (retries until
  exhausted, then FAILED);
- a worker can pick the job up **before** the surrounding transaction commits (the row is not
  visible yet: "not found" on the first attempt, success on the retry).

Fix at the seam, not in the job: enqueue after commit with
`TransactionSynchronizationManager.registerSynchronization(... afterCommit ...)` or publish a domain
event and enqueue from a `@TransactionalEventListener(phase = AFTER_COMMIT)`. The Finance demo's shape
(service publishes `CreditCardRegisteredEvent`, a listener calls `jobScheduler.create(...)`) keeps
every JobRunr call in listeners, so the domain code has no scheduler dependency and the commit
ordering lives in one place. JobRunr Pro joins the framework transaction automatically; say so in the
notes if the team wants that back. `RAMJobStore` apps had no transactional scheduling either: no change
to report there. Check which `DataSource` bean JobRunr received (a `TransactionAwareDataSourceProxy`
changes the picture) before writing the sentence.

## Cancel, dedupe, bulk

- **Cancel later** (Quartz `deleteJob` on a one-off): keep the `JobId` from `schedule(...)` in your
  own table, or give the job a deterministic id with `aJob().withId(UUID.nameUUIDFromBytes(key.getBytes(UTF_8)))`
  and `jobScheduler.delete(thatUuid, "reason")`. The Finance demo's `JobId.fromIdentifier(...)` +
  `enqueueOrReplace(...)` and its label lookup `storageProvider.getJob(aJobSearchRequest().withLabel(...))`
  are **Pro**; OSS has `getJobList(StateName, AmountRequest)` and filters labels in memory.
- **Dedupe** across nodes (JMS, Kafka, webhooks received on every node): the message id as the job
  id, second `create` is skipped silently (SKILL.md mapping table, `tests.md`).
- **Bulk** (a master job that used to `scheduleJob` per item): `jobScheduler.enqueue(stream, item -> svc.handle(item.id()))`
  or `jobScheduler.create(Stream<JobBuilder>)` when each child needs labels or retries. One round trip
  per batch instead of one insert per child; the Finance demo does this for the monthly statements.

## Visibility inside a job

- `jobContext.logger().info(...)` or wrap the class logger once:
  `new JobRunrDashboardLogger(LoggerFactory.getLogger(X.class))` (still logs to SLF4J, info and above
  also land on the job's dashboard page). Keep it to what a reader of that job needs; debug is dropped.
- `jobContext.saveMetadata(key, value)` is for **retries of the same job**, not for readers after the
  run: `Job.succeeded()` and `Job.delete()` clear every user key before the server filters run and
  before the SUCCEEDED job is saved; only dashboard log lines, progress bars and step results survive.
- `jobContext.progressBar(total).setProgress(n)` for long loops. A Quartz job that wrote progress rows
  to its own status table usually becomes this plus the dashboard; if the table feeds a UI, keep it.
- `@Job(labels = ...)` / `withLabels(...)` (at most 3 of 45 chars) are the dashboard filter; the
  Finance demo labels payments with `customer: <email>` and `cardType:<type>`. Quartz groups and the
  listener matchers map onto labels (`filters.md`).

## Production configuration (what the Quartz config did not make you think about)

Map the Quartz settings the project set **deliberately** to their JobRunr counterparts and write them
down in the notes. Leave the rest at the JobRunr defaults unless the workload says otherwise.

| Setting | Why | Quartz counterpart |
|---|---|---|
| `jobrunr.background-job-server.worker-count` | default: the number of available processors multiplied by 8, doubled on virtual threads. Set it when the Quartz `threadCount` was deliberate, when the **connection pool** is smaller than that (every worker holds a connection while its job hits the DB), or when downstream services need throttling | `threadPool.threadCount` (default 10) |
| `jobrunr.background-job-server.thread-type` | leave the default (virtual threads on JDK 21+, platform threads below). `PlatformThreads` only when the workload says so: CPU-bound jobs, long `synchronized` sections (pinning before JDK 24) or native calls | `threadPool.class` |
| `jobrunr.background-job-server.poll-interval-in-seconds` | lower is **not** more throughput (workers drain the queue), only lower pickup latency and more DB load from every node; must stay below the shortest recurring interval | `idleWaitTime` |
| `jobrunr.background-job-server.interrupt-jobs-await-duration-on-stop` | the shutdown wait; set it to the longest job and make the orchestrator's `terminationGracePeriodSeconds` at least as long, or the setting does nothing | `setWaitForJobsToCompleteOnShutdown(true)` |
| `jobrunr.background-job-server.name` | the name in the dashboard's Servers list and `/api/servers`; pod or deployment name | `org.quartz.scheduler.instanceName` / `instanceId` |
| `jobrunr.jobs.delete-succeeded-jobs-after=36h`, `jobrunr.jobs.permanently-delete-deleted-jobs-after=72h` | retention; shorten for high volume or `jobrunr_jobs` outgrows housekeeping, lengthen when the team used `QRTZ_FIRED_TRIGGERS` or a history table as an audit trail (`filters.md`) | none (Quartz kept no history) |
| `jobrunr.jobs.default-number-of-retries`, `retry-back-off-time-seed` | cluster default; per job `@Job(retries = n)` | none (Quartz never retried) |
| `jobrunr.background-job-server.enabled` / `jobrunr.job-scheduler.enabled` / `jobrunr.dashboard.enabled` **per deployment** | web nodes that only create jobs: server off; worker deployment: server on; dashboard on **one** instance, behind auth or internal only. With zero servers nothing is scheduled: keep one | `spring.quartz.auto-startup=false`, `setAutoStartup(false)`, `scheduler.standby()` on web nodes |
| `jobrunr.jobs.metrics.enabled=true` on one instance only | job-count metrics are cluster-wide queries; server metrics (`background-job-server.metrics.enabled`) are per node, on by default | JMX `org.quartz.scheduler.jmx.export` |
| Storage points at the **primary** | a read replica or Aurora reader endpoint returns stale rows and two nodes run the same job | same rule, rarely written down |
| Same clock on every node, explicit `zoneId` on wall-clock crons | nodes with drifting clocks kill each other's servers; a container's default zone is whatever the image gives | Quartz used `TimeZone.getDefault()` too |

Behaviour to add to the notes from this page: a database outage makes JobRunr OSS **stop processing**
after repeated `StorageProvider` exceptions and it does not restart by itself (health goes down, the
pod restart or a manual restart brings it back; Pro restarts on its own), where Quartz's JDBC store
reconnected on the next tick. And after the migration a job method is a **persisted contract**:
renaming, moving or changing the signature of a job method fails every pending job pointing at it
(FAILED, not retried); keep the old method one release when jobs can be in flight across a deploy.
Only one `BackgroundJobServer` per JVM: an app with several `SchedulerFactoryBean`s gets one server
and tells the jobs apart with labels.
