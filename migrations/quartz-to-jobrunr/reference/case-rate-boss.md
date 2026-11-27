# Case: valitydev/rate-boss (30 Oct 2026)

- Upstream: https://github.com/valitydev/rate-boss (master 4365c8c). Production exchange-rate service: Kotlin 2.1.21,
  Spring Boot 3.5.5 through `dev.vality:service-parent-pom` 3.1.7, Java 21, Maven (no wrapper), jOOQ codegen against a
  build-time `pg-embedded-plugin` Postgres plus Flyway, Kafka (Thrift events), ktlint. `spring-boot-starter-quartz`
  with a JDBC JobStore on PostgreSQL, `QRTZ_*` tables created by Flyway `V1`. Seven master `QuartzJobBean`s on cron
  (`rates.<src>Job.jobCron`, hourly), registered in `JobConfig.init()` with `addJob` + `checkExists(TriggerKey)` +
  `scheduleJob` + `triggerJob` at startup; each master schedules a one-shot child per currency (JobDataMap, FireNow,
  `priority = Int.MAX_VALUE`) and catches `ObjectAlreadyExistsException` as a duplicate guard. Children call external
  rate APIs (fixer, cbr, bi, nbkz, nbkr, nbuz, nbaz), save through jOOQ, fixer publishes to Kafka.

## Mapping

| Quartz | JobRunr |
|---|---|
| Master `QuartzJobBean` + `JobDetailImpl` + `CronTrigger` per source | `@Component` with `launchJob()`; `JobConfig` at `ApplicationReadyEvent`: `createRecurrently(aRecurringJob().withId(jobKey).withCron(QuartzCron.toJobRunr(cron)).withZoneId(systemDefault()).withAmountOfRetries(2).withJobLambda<XMaster> { it.launchJob() })` |
| Child `QuartzJobBean` + JobDataMap, `Class<out Job>` passed to `launchJob` | `@Component` with `grab(code: String, exponent: Int)`; each master subclass builds `aJob().withName(..).withLabels(job, CUR).withAmountOfRetries(2).withJobLambda<XChild> { it.grab(code, exp) }` (Kotlin lambdas, probed) |
| `ObjectAlreadyExistsException` guard | scan SCHEDULED/ENQUEUED/PROCESSING for a child with labels `job` + `CUR`, log the same warning, skip |
| `triggerJob(JobKey)` at startup | save `Job(recurring.jobDetails, ScheduledState(now, recurring))` with recurringJobId, name, retries, labels, only when `getRecurringJobLatestScheduledInstant(id, SCHEDULED, ENQUEUED, PROCESSING) == null` |
| `checkExists(TriggerKey)` | none; same id updates the schedule (Quartz ignored a changed cron on an existing DB) |
| empty `jobTriggerName` | `deleteRecurringJob(id)` |
| `threadCount 10`, `setWaitForJobsToCompleteOnShutdown(true)` | `worker-count: 10`, `interrupt-jobs-await-duration-on-stop: PT60S` |
| `QRTZ_*` from Flyway `V1` | left in place; `V6` drop on its own branch for the next release |
| 6 job tests on `Scheduler`, 4 tests with `@MockitoBean Scheduler` | `JobScheduler.enqueue<XMaster> { it.launchJob() }` / `deleteRecurringJob`; `jobrunr.background-job-server.enabled=false`; tests on `jobrunr.database.type=mem`, one `JobRunrPostgresStorageTest` on SQL |

## What happened that the skill did not predict

1. The duplicate-id probe in the skill is wrong for 9.0.3: a second `create` with the same id does not throw.
   `AbstractJobScheduler.saveJob` catches `ConcurrentJobModificationException` and returns the requested id; the
   caller cannot tell. And the id stays taken for 36 h after SUCCEEDED, so a fixed id per currency would have silenced
   an hourly child. The guard became an "unfinished child with these labels" check, and it fired in the live run while
   a cbr child waited for "Retry 2 of 2".
2. `JobBuilder.withDetails(...)` (used in two mapping rows and the probe) does not exist in 9.0.3; it is
   `withJobLambda(...)`. The probe did not compile as written.
3. Startup `triggerJob`: an enqueued run (dashboard trigger, `toEnqueuedJob()`, `jobScheduler.enqueue`) has no
   `scheduledAt`, so it is invisible to `getRecurringJobLatestScheduledInstant` and to JobRunr's own "Run will be
   skipped" logic. Saving it with `ScheduledState(now, recurringJob)` made it a proper run of the recurring job: the
   next cron run was skipped while it was pending, and after a restart the startup run was skipped because the run
   scheduled ahead was pending.
4. The baseline showed the Quartz guard matters: the startup `triggerJob` child for fixer was still waiting for Kafka
   metadata when the cron tick came 1 s later ("Task fixerJob still in progress").
5. Testcontainers + Spring context caching: cached contexts keep their background job servers running. On one shared
   database they would process each other's jobs with each other's mocks (the original Quartz suite already logged a
   `NullPointerException` from such a stray run). Tests moved to `mem` storage, one dedicated SQL test.
6. `@DynamicPropertySource` beats `@TestPropertySource`: a per-class override of a value set in the shared
   `@DynamicPropertySource` was ignored until it was routed through a placeholder (`${test.jobrunr.database.type:mem}`).
7. The OSS dashboard has basic auth (`jobrunr.dashboard.username/password`, verified 401/200); the skill says it has
   none, and the docs' dashboard page points to Pro for authentication.
8. Port 8021 (reserved for the dashboard) is held by macOS launchd (ftp-proxy) on 127.0.0.1; `lsof` as the user shows
   nothing, `netstat -anv` shows `launchd`. JobRunr's dashboard failed with `BindException` and took the app down
   (`Application run failed`) after the startup runs were already saved.
9. Build: `pg-embedded-plugin` on arm64 macOS works (zonky), but binds `${db.port}` (5432 by default, taken by another
   container here) and has no CLI skip property; and without `mvn clean` the deleted `QuartzConfig.class` stayed in
   `target/classes` and failed 21 Spring tests with `NoClassDefFoundError: SchedulerFactoryBean`.
10. Docker Desktop went down during the baseline (not caused by this run); containers had to be restarted.

## Verification numbers

Tests 51 to 68 green (0 failures, 10 skipped before and after: the API client tests that call the real endpoints;
JDK 21). Dependency tree: `quartz`, `spring-boot-starter-quartz`, `spring-context-support` gone; re-adding the starter
to a scratch pom fails `ban-quartz` ("banned via the exclude/include list"). Every-minute cron against the stub: all 7
sources fetched once per minute before and after (8 requests/min, bi makes 2); master start relative to the cron
moment -10.6 s to +14.6 s (Quartz: milliseconds). Restart (down 2.5 min): Quartz
one run per source at start (misfire + `triggerJob`, guard dropped 5 duplicates); JobRunr one run per source (the run
scheduled ahead, 134.6 s late), startup run skipped, no burst. Failure test (cbr 502): FAILED, "Retry 1 of 2", FAILED,
"Retry 2 of 2", stub restored, SUCCEEDED; retries went ENQUEUED 5 to 11 s after their back-off moment and started processing one poll (15 s) later; meanwhile the next master
logged "Task cbrJob still in progress". Lifecycle: nbaz switched off, recurring job deleted, the run scheduled ahead ran
once more; switched on, recreated, startup run once, next tick skipped, then one run per minute. Kafka: fixer events
published to the broker on 19092 (9 "Successfully send currency event" lines in each of the two main after-run logs). Not verified: two nodes, a real hourly tick, the
Docker image and Helm values, Kafka down, the real rate APIs, running `V6` through Flyway (only as SQL in a
rolled-back transaction).
