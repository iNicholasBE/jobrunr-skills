# Quarkus: `quarkus-quartz` to `quarkus-jobrunr`

Read this when the project has `quarkus-quartz` or `quarkus-scheduler` on the classpath. Verified on
Quarkus 3.40 with `quarkus-jobrunr` in October 2026 (case: `case-quarkus-quartz-quickstart.md`).

## Inventory

With `quarkus-quartz` on the classpath every `io.quarkus.scheduler.Scheduled` method runs on Quartz;
`org.quartz` never appears in the code. Inventory the annotation attributes (`cron`, `every`, `delayed`,
`identity`, `concurrentExecution`, `skipExecutionIf`, `timeZone`), programmatic use of
`io.quarkus.scheduler.Scheduler` / `io.quarkus.quartz.QuartzScheduler`, and the config
(`quarkus.quartz.store-type`, `quarkus.quartz.clustered`, `quarkus.quartz.thread-count`,
`quarkus.scheduler.cron-type`, Flyway or Liquibase migrations creating `QRTZ_*`). `cron-type` defaults
to `quartz`, so the expressions need the translation in `cron.md`.

```bash
rg -n "quarkus-quartz|quarkus-scheduler|quarkus\.quartz|quarkus\.scheduler|io\.quarkus\.scheduler|io\.quarkus\.quartz|@Scheduled"
```

Quarkus `@Scheduled` backed by the **simple** scheduler (no `quarkus-quartz`) is not Quartz: leave it.

## Mapping

| Quartz via Quarkus | JobRunr |
|---|---|
| `@Scheduled(every = "10s", identity = "x")` | `@Recurring(id = "x", interval = "PT10S")` on the same bean method. The method must be `public` (invoked by reflection), take no parameters or one `JobContext`; interceptors like `@Transactional` still apply. `delayed` has no equivalent. For an interval at or below 15 s set `poll-interval-in-seconds` to at most half the interval, otherwise runs burst |
| `@Scheduled(cron = ..., timeZone = ...)` | `@Recurring(id, cron, zoneId)` after translating the Quartz-type expression. `concurrentExecution = SKIP` is the OSS default for recurring jobs; `PROCEED` has no equivalent |
| `quarkus.quartz.thread-count` (default 10) | `quarkus.jobrunr.background-job-server.worker-count`; the JobRunr default is the number of available processors multiplied by 8 (doubled on virtual threads), far above 10; keep the Quartz value only when it was deliberate |
| `store-type=jdbc-*`, `clustered=true` | the extension picks up the Agroal `DataSource` (also Dev Services in dev mode and tests); every node processes; no flag |

**Annotate the bean class with `@io.quarkus.arc.Unremovable` when nothing injects it.** ArC removes
unused beans and `quarkus-jobrunr` (checked in October 2026) only protects `JobRequestHandler` beans: the recurring job
registers and looks healthy in the dashboard while every run fails with
`UnsatisfiedResolutionException`, 10 retries, no new runs meanwhile. (Issue for jobrunr/jobrunr:
`JobRunrExtensionProcessor.unremovableBeans()` should cover declaring classes of `@Recurring` methods.)

## Configuration

- `quarkus.jobrunr.background-job-server.enabled=true`, `quarkus.jobrunr.dashboard.enabled=true`,
  `quarkus.jobrunr.dashboard.port`, `quarkus.jobrunr.database.skip-create`,
  `quarkus.jobrunr.dashboard.username` / `password` for basic auth.
- `quarkus.jobrunr.database.type` is a **build-time** property (`JobRunrBuildTimeConfiguration`): it
  works in `%test.` or a `QuarkusTestProfile` (Quarkus re-augments), not as `-D` on a built jar.
- Poll interval: the key is `quarkus.jobrunr.background-job-server.poll-interval-in-seconds`. The docs
  and the `testing` page say `poll-interval`, which Quarkus ignores **silently**; check
  `pollIntervalInSeconds` in `/api/servers`.
- Tests: `%test.quarkus.jobrunr.dashboard.enabled=false` (otherwise every `@QuarkusTest` binds port
  8000), `%test.quarkus.jobrunr.background-job-server.poll-interval-in-seconds=1`. Keep the SQL storage
  when the tests already run on Dev Services so table creation is under test.
- Dev mode: pass `-Dquarkus.jobrunr.dashboard.port=<free port>`; the dashboard survives a live reload.

## Removal and verification

- Remove `quarkus-quartz`; `quarkus.quartz.*` keys; ban `io.quarkus:quarkus-quartz` and
  `org.quartz-scheduler` with the enforcer.
- `mvn dependency:tree | grep -iE "org\.quartz-scheduler|quarkus-quartz|quarkus-scheduler|quartz:jar"`
  must be empty (a plain `grep -i quartz` also hits a project named `quartz-quickstart`).
- Flyway-created `QRTZ_*` tables: never edit the migration; add a drop migration in a later release on
  its own branch.
