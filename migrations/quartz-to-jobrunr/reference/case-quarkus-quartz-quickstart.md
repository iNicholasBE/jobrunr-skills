# Case: quarkusio/quarkus-quickstarts, quartz-quickstart (30 Oct 2026)

- Upstream: https://github.com/quarkusio/quarkus-quickstarts (branch `development`, commit 81a58443e), Quarkus
  3.40.1.1, Java 17, Maven. `quarkus-quartz` with `store-type=jdbc-cmt`, `clustered=true` on PostgreSQL, Flyway
  migration `V2.0.0` creating the `QRTZ_*` tables and a `TASKS` table, one
  `@Scheduled(every = "10s", identity = "task-job")` method persisting a Panache entity, a REST resource, one
  `@QuarkusTest` on Dev Services Postgres.

## Mapping

| Quartz (via Quarkus) | JobRunr |
|---|---|
| `@Scheduled(every = "10s", identity = "task-job")` on a package-private method | `@Recurring(id = "task-job", interval = "PT10S")` + `@Job(name = "Create task")` on the now public method, bean class `@Unremovable`, `poll-interval-in-seconds=5` |
| `quarkus.quartz.store-type=jdbc-cmt`, `clustered=true` | `quarkus-jobrunr` picks up the Agroal `DataSource`; every node processes; no flag |
| `QRTZ_*` tables from Flyway `V2.0.0` | left in place; `V3.0.0` drops them in a later release |
| `quarkus.quartz.thread-count` default 10 | `worker-count` (JobRunr defaulted to 112 workers) |

## What happened that the skill did not predict

1. ArC removed `TaskBean` (nothing injected it); `quarkus-jobrunr` 9.0.3 only protects `JobRequestHandler`
   beans. Recurring job healthy in the dashboard, every run `UnsatisfiedResolutionException`, 10 retries, no new
   runs meanwhile. Fix: `@io.quarkus.arc.Unremovable`. Worth an issue on jobrunr/jobrunr
   (`JobRunrExtensionProcessor.unremovableBeans()` should also cover declaring classes of `@Recurring` methods).
2. `quarkus.jobrunr.background-job-server.poll-interval` (docs) is ignored silently; the key is
   `poll-interval-in-seconds` (`JobRunrRuntimeConfiguration.BackgroundJobServerConfiguration.pollIntervalInSeconds`).
3. `quarkus.jobrunr.database.type` is build-time (`JobRunrBuildTimeConfiguration`): fine in `%test`, useless as
   `-D` on a built jar.
4. The original was broken after a restart (sequence bug above); a fresh-database baseline hid it.
5. Runs start up to one poll interval early (enqueued ahead), not only late.
6. A second node re-registers the interval job and shifts its phase (one 8.3 s gap).
7. `mvn dependency:tree | grep -i quartz` matched the project name; the enforcer exclusion matched `org.quartz`.

## Verification numbers

Tests 1 to 2 green (JDK 17). Dependency tree: `quarkus-quartz`, `quartz:2.5.2`, `quarkus-scheduler*` gone; re-adding
`quarkus-quartz` fails the enforcer. Two nodes: 6 rows/min before (after the fix) and after, no duplicates, all 28
runs on one node. Restart (67 s down): 1 recurring job, no burst, the run scheduled before shutdown ran once.
Failure test (`TASKS` renamed for 40 s): "Retry 1, 2, 3 of 10" with the cause chain, retry 3 wrote exactly one row,
4 runs skipped meanwhile. Dev mode: Dev Services Postgres, dashboard survived a live reload. Not verified: native
image, the compose/nginx stack.
