# Case: nantaaditya/cron-scheduler (30 Oct 2026)

- Upstream: https://github.com/nantaaditya/cron-scheduler (master afb5566). Spring Boot 3.5.10, Java 21, Maven wrapper,
  WebFlux + **R2DBC only** on PostgreSQL (`ddl.sql`), no JDBC `DataSource`. `spring-boot-starter-quartz` with an own
  `SchedulerFactoryBean` (`cron.quartz.*`: RAMJobStore, 20 threads), `AutowiringSpringBeanJobFactory`, a `JobListener`,
  `TriggerListener` and `SchedulerListener` (logging), dynamic cron jobs from `job_executor` rows created at startup and
  through REST (`QuartzUtil`: create, update = delete + create, remove, run-now in a second group). `WebClientJob`
  (`@DisallowConcurrentExecution`) publishes its `JobExecutionContext` to a Reactor sink and returns at once; the HTTP
  call, history rows and notification run later in `WebClientJobListener`. Trace ids travel in the JobDataMap. Users
  send Quartz cron through the API. Tests: Testcontainers Postgres (R2DBC) and WireMock.

## Mapping

| Quartz | JobRunr |
|---|---|
| `WebClientJob implements Job` + JobDataMap (5 keys) | `WebClientJobRequest` record (`JobRequest`) + `WebClientJob implements JobRequestHandler`, which calls the old pipeline (`WebClientJobProcessor.process`) and blocks; throws `WebClientJobException` on non-2xx, client error, time-out or missing history row |
| cron trigger per `job_executor` row, JobKey (id, `WebClientJobGroup`) | `createRecurrently(aRecurringJob().withId("<id>-g<millis>").withCron(QuartzCron.toValidJobRunr(cron)).withZoneId(systemDefault()).withLabels(group, recurringId).withAmountOfRetries(JOB_RETRIES))` |
| update = delete + create; toggle; delete | active: update in place with the existing id; inactive/deleted: `deleteRecurringJob`; re-enable: new generation |
| run-now in `InstantWebClientJobGroup` | `jobRequestScheduler.create(aJob()...withLabels("InstantWebClientJobGroup"))` |
| startup: `createJob` per active row | `synchronize`: upsert active rows, delete recurring jobs of gone/inactive rows, skip unschedulable cron |
| `JobListener`, `TriggerListener`, `SchedulerListener` | one `JobRunrLoggingFilter` (`JobServerFilter`, `ApplyStateFilter`, `JobClientFilter`) registered through own `JobScheduler`, `JobRequestScheduler` and `BackgroundJobServer` beans |
| RAMJobStore, R2DBC only | SQL storage on the same Postgres through a `HikariDataSource` declared in `JobRunrConfiguration` (`JDBC_DB_URL`, max 4); `JOBRUNR_DATABASE_TYPE=mem` for the old behaviour |
| `@CronMustValid` with Quartz's parser | translator + JobRunr parser + 5 s minimum |
| `QuartzUtilTest`, listener tests, stream test | `JobRunrUtilTest` (real scheduler, in-memory store), `WebClientJobTest` (blocking, failure, orphan guard with `MockThreadLocalJobContext`), `WebClientJobProcessorTest`, `JobRunrLoggingFilterTest`, `QuartzCronTest` |

## What happened that the skill did not predict

1. `spring-boot-starter-jdbc` + `spring.datasource.url` gave **no** `DataSource`: Spring Boot's
   `DataSourceAutoConfiguration` is `@ConditionalOnMissingBean(type = "io.r2dbc.spi.ConnectionFactory")`. Every
   `@SpringBootTest` failed with "required a bean of type 'org.jobrunr.storage.StorageProvider'". Fixed with an own
   `HikariDataSource` bean from `DataSourceProperties`.
2. Blocking was not enough: the pipeline turned every failure into a value (`onErrorReturn`, non-2xx stored as the
   result), so a 502 still "succeeded". Added a success flag and a throw after the history row; retries default 0
   (user-defined endpoints, possibly POST).
3. The `SchedulerListener` replacement (`JobClientFilter`) also needs own `JobScheduler`/`JobRequestScheduler` beans:
   the starter passes `emptyList()`. `deleteRecurringJob` runs no filter.
4. The "guard the handler" advice for ahead-of-time runs after a delete needed a recurring-id label:
   `JobContext` has no recurring job id, `ThreadLocalJobContext.getJobContext()` throws outside a worker.
5. Every JobRunr call in the WebFlux services is blocking JDBC: moved to `boundedElastic`.
6. An in-place update still runs the already scheduled run once with the old cron and parameters.
7. Run-now waits for the next poll (3.9 s); first run of a new job 4.66 s early; after a restart a steady +4.5 s.
8. The Testcontainers `r2dbc:tc:` URL cannot serve JDBC: a second `jdbc:tc:` container (and `testcontainers-jdbc`).
   WireMock in the tests listens on 8000, the dashboard's default port. A test fixture called public mockbin.io.
9. The OSS dashboard has basic authentication (`jobrunr.dashboard.username/password`), contrary to the skill.
10. The Postgres container was stopped from outside during the first baseline; the Quartz app kept "succeeding" its
    jobs with the database down. Run discarded and repeated.

## Verification numbers

Tests 87 to 103 green (JDK 21). Dependency tree: `quartz:2.5.2` and `spring-context-support` gone; the enforcer
rejects `spring-boot-starter-quartz` on a scratch pom. Same REST scenario on both jars against the stub: calls per job
jobA 14/14, jobDow6 9/8 (baseline 9 when the window runs to the last call), jobYear 3/3, jobDow15 0/0 (Quartz `1-5` on a Friday), jobSlow 15 (3 in flight, Quartz
`execute` 0 ms) versus 5 (1 in flight, processDuration 25.15 s, ticks skipped while processing). Start offsets: Quartz
+0.013 to +0.133 s; JobRunr -4.66 to +0.77 s. Invalid cron `0 0 25 * * ?` 400 both, `15W` accepted by Quartz, 400
after. JobRunr tables created on an empty schema (5 tables, migrations v000 to v014). 502 for 45 s: Quartz history
FINISH and job "succeeded"; JobRunr FAILED with `WebClientJobException`; with `JOB_RETRIES=2` "Retry 1 of 2",
"Retry 2 of 2", SUCCEEDED after recovery, a history row and filter lines per attempt. Toggle off/on and delete: no
catch-up burst, two ahead-of-time runs skipped by the guard. Restart on Postgres (48 s down): 3 recurring jobs, same
ids, the run scheduled before the stop ran once, missed ticks not caught up. `mem`: no JDBC connection, 3 recurring jobs
rebuilt from `job_executor`, history empty. Same-id recreate probe: 4 runs at once; new id: 1. Startup Quartz 1.98 to
2.16 s, JobRunr sql 2.19 to 2.42 s, mem 2.12 s. Not verified: two nodes, the GraalVM native profile, the Docker image,
behaviour with more than 100 job executors (OSS recurring job limit), the dashboard basic authentication in a run.
