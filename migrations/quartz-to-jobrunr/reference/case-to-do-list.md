# Case: Stifl3r/to-do-list (30 Oct 2026)

- Upstream: https://github.com/Stifl3r/to-do-list (main 772bd16). Learning project: Spring Boot 4.0.6, Gradle 9.5.1
  Groovy DSL wrapper (wrapper jar not committed), Java 25 toolchain, Lombok, JPA on PostgreSQL schema `to_do_list`
  (`data.sql`), AWS Secrets Manager starter, jsreport client. `spring-boot-starter-quartz` on the default `RAMJobStore`.
  Two durable `QuartzJobBean`s without triggers (`TestJob` Fibonacci, `OverdueTasksJob` POSTing to a hardcoded
  `http://localhost:8081/batch/overdueTasksTrigger`), a REST API that creates fireNow / once-off / cron triggers from
  user input (Quartz cron), edits, pauses, resumes and deletes triggers, deletes jobs, lists metadata, and a
  `JobListener` writing every run into the app's `qrtz_job_history` table.

## Mapping

| Quartz | JobRunr |
|---|---|
| durable jobs added at startup without triggers, API id = job group | `ScheduledJobCatalog` component (id, random name per start, description, bean, retries 2); `CatalogJob.execute()` on the same beans |
| fireNow (`startAt(now + 500 ms)`) / onceOff (`startAt(dateTime as UTC)`) | `jobRequestScheduler.create(aJob()...)` enqueue / `aJob().withId(uuid).scheduleAt(instant)`, `ScheduledJobRequest` + `ScheduledJobRequestHandler` |
| cron trigger from user Quartz cron, JVM zone | `createRecurrently(aRecurringJob().withId("<uuid>(1)").withCron(QuartzCron.toJobRunr(expr)).withZoneId(systemDefault()))`, original expression kept in the request |
| `rescheduleJob`, `pauseTrigger`, `resumeTrigger` | delete `<uuid>(n)` and its pending SCHEDULED run, create `<uuid>(n+1)`; pause = `paused` flag in the request, runs skip the work. Validation found a gap: a run already ENQUEUED (up to one poll ahead) survives and executes once (deleted at :16, fired at :20); the delete must cover ENQUEUED too |
| `unscheduleJob` / `deleteJob` | `deleteRecurringJob` + delete pending run / one-off `delete(jobId)`; catalogue entry removed until restart |
| `getMetaData`, job keys, triggers of a job | `StorageProvider.getJobStats/getBackgroundJobServers/getRecurringJobs/getJobList`, `BackgroundJobServer.getServerStatus()` |
| `JobListener` -> `qrtz_job_history` | `JobHistoryFilter` (`JobServerFilter`) on a custom `BackgroundJobServer` bean in `config/JobRunrConfig` |
| `RAMJobStore`, 10 threads | `jobrunr.database.type=mem`, `worker-count: 10`, `poll-interval-in-seconds: 5`, dashboard 8000 |
| `QuartzSchedulerServiceTest` with a mocked `Scheduler` | 17 tests on a real `JobRequestScheduler` + `InMemoryStorageProvider` (`Jackson3JsonMapper`); new `QuartzCronTest` (14) |

## What happened that the skill did not predict

1. The Spring Boot 4 starter does not collect `JobFilter` beans either (skill predicted it for 9.0.3): filter as a plain
   bean, job SUCCEEDED, no history row; with the custom `BackgroundJobServer` bean every run wrote its row.
2. `onProcessingFailed` received `InvocationTargetException` (message null) for the `JobRequestHandler` job; the first
   failure rows read `failed: InvocationTargetException: null` until the filter unwrapped it.
3. JobRunr warned "slow performance of 38 to 50 ms (a Job Filter should run under 10ms)" for the history insert; with the
   database down the filter error was logged ("Error evaluating JobFilter") and ignored, as Quartz did.
4. In-place recurring updates keep the old ahead-of-time run and delay the new schedule (`recurringJobRuns`, read in the
   source); edit/pause/resume were built on new generation ids plus deleting the pending run. Verified: edit at
   17:56:55, the 17:57:00 run never happened, first new run 17:57:34.5, no burst.
5. The OSS dashboard has basic auth (`jobrunr.dashboard.username/password`): 401 without, 200 with.
6. Gradle `exclude group: 'org.quartz-scheduler'` did not fail with `spring-boot-starter-quartz` re-added (jar dropped
   silently); replaced by a `resolutionStrategy.eachDependency` throw, which fails `compileJava` for both artifacts.
7. `spring-context-support` remains, but because of `spring-boot-starter-mail`, not the JobRunr starter (the agent misread
   the tree; corrected by validation).
8. The agent claimed `@Transactional` on `TestJob` never applied under Quartz because `execute` is final. Validation
   refuted it: Spring 6+ advises the protected `executeInternal` on the CGLIB proxy and the baseline stack trace shows
   `TransactionInterceptor` under Quartz. No behaviour change here.
9. The Quartz listener wrote `success` for failed runs; `/jobKeys` always returned `[]`; editing a cron in Quartz fired an
   immediate extra run and resuming fired a missed tick at once.
10. Repo quirks: gradle wrapper jar missing, AWS Secrets Manager starter kills the context without
    `spring.cloud.aws.secretsmanager.enabled=false`, tests need the database (`application-local.yaml` is ignored),
    `@Lob String result` is stored as a Postgres large object (column holds the OID).
11. Docker stopped `r3-todolist-pg` once during the baseline (17:42:28, not by this run); Quartz logged "Unable to notify
    JobListener(s)" and lost those history rows.

## Verification numbers

Tests 85 to 109 green (Java 25, `./gradlew clean build`). Runtime classpath: no `org.quartz-scheduler`, no
`spring-boot-(starter-)quartz`; boot jar has no Quartz jar; the build fails on `org.quartz-scheduler:quartz:2.5.2` and
on `spring-boot-starter-quartz` in a scratch copy. `rg org\.quartz` over java/yaml: nothing. Same scenario against the
same stub (UTC): fireNow ran 0.06 to 3.1 s after the call (Quartz 0.5 s); once-off 1.65 s early (Quartz +19 ms); cron
`0/20 * * ? * MON-FRI *` and `10 * * ? * 2-6` translated to `0/20 * * * * MON-FRI` and `10 * * * * 1-5`, 11 runs 4.30 to
4.61 s late (Quartz under 10 ms); validation codes identical. Failure (stub 502 twice): "Retry 1 of 2", "Retry 2 of 2",
SUCCEEDED, history rows failed/failed/success (Quartz: one row "success", no retry). Permanent 502: FAILED after 2
retries, 3 rows. Pause: run skipped, no stub call; resume: next tick normal. Restart on `mem`: catalogue back, 0 recurring
jobs, history kept (31 rows), like Quartz. Restart on Postgres (harness only): 6 tables created in `public`, cron and
once-off survived, the missed run ran once, no duplicates. Dashboard screenshots: recurring jobs, succeeded, retry
detail, failed after retries. Not verified: the in-place-update delay (source only, the code avoids it), two nodes (the
app is single node), the jsreport and AWS paths, the k8 branch, a production deploy with persistent storage.
