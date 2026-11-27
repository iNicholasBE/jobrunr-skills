# Case: Apache Zeppelin (31 Oct 2026)

- Upstream: https://github.com/apache/zeppelin (master at 5a74f53, Apache 2.0, ASF project). Web notebook, 0.13.0-SNAPSHOT,
  Maven multi-module with `./mvnw` 3.9.9, **Java 11 pinned** (`java.version`, `AGENTS.md`: "use exactly that major"),
  no Spring: HK2 dependency injection (`bind(...).to(SchedulerService.class)` in `ZeppelinServer`), Jetty, Shiro,
  Gson (2.8.9) and Jackson (2.18) both on the classpath, Micrometer, checkstyle (Google style, 2 spaces, 100 columns).
- Quartz use: `zeppelin-server` only, 8 Java files. `QuartzSchedulerService` built a `StdSchedulerFactory` scheduler
  (`RAMJobStore`, default 10-thread pool, never shut down), one `JobDetail` + `CronTrigger` per note from the note's
  `config.cron` (user-typed Quartz expression, UI presets `0 0/1 * * * ?` ... `0 0 0 * * ?`, tests use `* * * * * ?` and
  the REST test `0 0 0 1 1 ? 2099`), `JobDataMap` carrying the `Notebook` singleton and the note id, `CronJob` calling
  `note.runAll(auth, blocking, isolated)` and swallowing exceptions into a result string, a `TriggerListener` vetoing
  runs while a paragraph is running or pending, a `JobListener` recording a Micrometer timer `cronjob{nodeid,name,result}`,
  `CronExpression.isValidExpression` in the REST API, `scheduler.deleteJob` on every refresh, `getJobKeys().size()`.

## Mapping

| Quartz | JobRunr |
|---|---|
| `StdSchedulerFactory` + `RAMJobStore` | `InMemoryStorageProvider`, `GsonJsonMapper`, `BackgroundJobServer` built directly (no `JobRunr.configure()` static state: tests create and stop many instances), 1 s poll, `DefaultBackgroundJobServerWorkerPolicy(10, PlatformThreads)`, `RetryFilter(0)`, optional `JobRunrDashboardWebServer` (`andAllowAnonymousDataUsage(false)`, basic auth from config) |
| `JobDetail`/`CronTrigger` per note, `JobDataMap(noteId, Notebook)` | `createRecurrently(aRecurringJob().withId("note-<id>-g<generation>").withLabels("note:<id>").withAmountOfRetries(0).withCron(translated).withZoneId(systemDefault()).withJobRequest(new CronNoteJobRequest(noteId, cron, years)))`; the `Notebook` is a constructor argument of the `JobRequestHandler`, resolved by a two-line `JobActivator` |
| `CronJob.execute` | `CronNoteJobRequestHandler.run`: guard (note gone, cron changed, year, running paragraph), `note.runAll`, rethrow |
| veto listener | first check in the handler; skipped runs end SUCCEEDED in 1 ms with a dashboard log line |
| metric listener | `CronNoteMetricsFilter` (`JobServerFilter`) with the same timer and log lines, outcome from a shared `CronRunOutcomes` map |
| `deleteJob` on refresh | delete every recurring job with the id prefix plus SCHEDULED and ENQUEUED runs |
| `CronExpression.isValidExpression` | `QuartzCron.isValid` (translate, JobRunr parser, interval >= 1 s) |
| no shutdown | `SchedulerService.shutdown()` from `ZeppelinServer.shutdown` and test `tearDown` |

## What happened that the skill did not predict

1. **Licence.** JobRunr OSS is LGPL v3 = ASF Category X. A migration can be built and reviewed on a fork but cannot be
   merged into an Apache project as is. Now a phase 0 check in SKILL.md.
2. **JDK pin.** `AGENTS.md` demands the exact major from `java.version` (11); only 17+ was installed. Zulu 11 from the
   Azul metadata API, no admin rights needed.
3. **`test-fixtures` jar is Java 17 bytecode** (class version 61): `testCompile` fails on `--release 11`. Dropped it;
   `tests.md` has the fixture-free pattern (`new Job(details, new EnqueuedState())` + `setJobName`, anonymous
   `JobContext` subclass, `protected currentJobContext()` hook in the handler).
4. **Job metadata is cleared on success before the filters run** (`Job.succeeded()` → `clearMetadata()`): the first
   design passed `cronResult=skipped` through `jobContext.saveMetadata`; the live run recorded the vetoed run as
   `succeeded`. Replaced by an in-process `ConcurrentHashMap<UUID, Outcome>` shared by handler and filter, plus
   `jobContext.logger().info("Skipped: ...")` which survives and shows on the job page. `filters.md` and `job-design.md`
   corrected.
5. **ASM convergence.** `maven-enforcer-plugin` `DependencyConvergence` failed on `org.ow2.asm:asm` 9.7 (Jetty) vs
   9.11.1 (JobRunr). Excluded from the JobRunr dependency: `JobRequest`s need no ASM.
6. **Gson `JobTypeAdapter` requires `jobName`** (NPE on `getAsString`) and a job needs an initial state before it can
   be serialised ("A job should have at least one initial state").
7. **Quartz year field.** The REST test uses `0 0 0 1 1 ? 2099`. JobRunr rejects a 7th field; the translator keeps the
   years as a `SortedSet<Integer>` in the request and the handler skips outside them.
8. **Every-second cron with a 1 s poll on the in-memory store works** (probe: 5 runs in 6 s, each about 1.2 s after its
   second). JobRunr's "one run at a time per recurring job" replaces the veto for overlapping runs: a note whose run
   takes 4 s on `* * * * * ?` now runs every 6 s instead of being vetoed four times.
9. **`BackgroundJobServer.stop()` right after `start()`** (short-lived test instances) logs
   `RejectedExecutionException ... ServerZooKeeper.startMasterTasks`: harmless, noisy, worth a JobRunr issue.
10. **Baseline needs interpreters.** `NotebookTest` starts real interpreter JVMs (`interpreter/zeppelin-interpreter-shaded`,
    `interpreter/md`, `interpreter/sh` built with `-pl zeppelin-interpreter-shaded,markdown,shell install`);
    `ZeppelinRestApiTest` also needs `interpreter/spark` and was not run before or after. An aborted test run leaves
    `conf_NotebookTest/shiro.ini` at the repo root and fails the next first test with `FileAlreadyExistsException`.
11. **Dead config elsewhere.** `log4j.logger.org.quartz=WARN` lines in five other modules' `log4j.properties`.
12. `MiniZeppelinServer` (REST tests) is an in-process full server: with `copyBinDir()` and `addInterpreter("md")` it
    is the live scenario, driven over the REST API and the JobRunr dashboard API on a configured port.

## Verification numbers

Full `zeppelin-server` suite on JDK 11: 1711 tests (2 F, 7 E, 20 S, 13:47 min) before, 1752 (same 2 F, 7 E, 20 S,
identical six environment-bound classes, 14:26 min) after. Cron classes: `NotebookTest` 42/42, `NotebookServiceTest`
13, `NotebookRepoSyncTest` 10, `AuthenticatedCronRestApiTest` 3, new tests 29 + 3 + 9. Dependency tree: `quartz:2.3.2`,
`c3p0:0.9.5.4`, `mchange-commons-java:0.2.15` gone, `jobrunr:9.0.3` in (ASM excluded). Enforcer ban proven (validate
fails with "banned via the exclude/include list"). RAT 0 unapproved. Checkstyle: no violation on a changed or new line.
Live scenario on `MiniZeppelinServer` + dashboard 8013: runs 0.35 s early to 0.62 s late on a 5 s cron with a stub
paragraph (4 in 21 s), 2 in 21 s with the real `md` interpreter (4.1 s per run, every other moment skipped because
the previous run is still processing at the poll one second before); vetoed run SUCCEEDED in 1.4 ms with the log line;
edit replaces the recurring job without a burst; delete leaves 0 recurring, 0 SCHEDULED, 0 ENQUEUED and no later runs.
Not verified: a restart of a long-running server, a failing paragraph over REST, `ZeppelinRestApiTest` (needs Spark).

Pushed to `iNicholasBE/zeppelin` branch `migrate-to-jobrunr` for review; no PR (LGPL).
