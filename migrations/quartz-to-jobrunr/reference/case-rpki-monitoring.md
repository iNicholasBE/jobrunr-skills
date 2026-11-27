# Case: RIPE-NCC/rpki-monitoring (30 Oct 2026)

- Upstream: https://github.com/RIPE-NCC/rpki-monitoring (main, BSD licence). Production monitoring app: Spring Boot
  4.1.2, Gradle 9.8.2 Kotlin DSL, Java 25 toolchain with `--enable-preview` and `-Werror`, Lombok, 76 Java files,
  22 test files. `spring-boot-starter-quartz` with `RAMJobStore`, no database at all. Three `QuartzJobBean`s
  (`RrdpObjectsAboutToExpireCollectorJob`, `RsyncObjectsAboutToExpireCollectorJob`, `CoreRepositorySyncJob`), each
  `@Component` declaring its own `JobDetail` and `Trigger` beans: `SimpleTrigger`, `startAt(now + 30 s / 1 min /
  initial delay)`, `repeatForever`, intervals bound from config as Spring Boot `Duration` (`1M`, `5M`, `1m`).

## Mapping

| Quartz | JobRunr |
|---|---|
| `JobDetail` + `Trigger` beans per job, `startAt(now + d)`, interval from config | `config/JobSchedules` registers `createRecurrently(aRecurringJob().withId(..).withInterval(duration))` at `ApplicationReadyEvent` from the bound `Duration`s, plus a one-off `scheduleIn(d)` startup run guarded by `getRecurringJobLatestScheduledInstant(id, SCHEDULED, ENQUEUED, PROCESSING) == null` |
| `QuartzJobBean.executeInternal` | public `execute()` on the same singleton bean, `@Job(name, retries = 2)` |
| `RAMJobStore` | `jobrunr.database.type=mem` (parity; the app has no database) |
| `@ConditionalOnProperty` core job | recurring job deleted when the bean is absent |
| `CoreRepositorySyncJobTest` with a mocked `JobExecutionContext` | calls `execute()`; new `JobSchedulesTest` checks `2M`/`7m`/`90s` become `PT2M`/`PT7M`/`PT1M30S` |

## What happened that the skill did not predict

1. `@Recurring(interval = "${rrdp.interval}")` threw `ScheduleException`: `Interval` parses ISO-8601 only, the
   config holds Spring Boot durations.
2. No way to offset an interval job (`startAt(now + 30 s)`): one-off plus recurring, phase shifts from T+d+i to T+i.
3. With Postgres, the ahead-of-time run from before a restart and the new startup run executed concurrently on the
   singleton: `IllegalStateException: stream has already been operated upon` in existing code. Guard added.
4. Default 10 retries with 3^n back-off keep a failing poller silent for 24.6 h; retries set to 2.
5. Default worker pool 224 (virtual threads, 16 per CPU) versus Quartz 10.
6. Runs started up to 14 s early (first run of a 30 s delay after 16 s); retries ran 21 to 27 s after their moment.
7. Quartz built a new job instance per run, JobRunr reuses the bean (Micrometer timers registered in constructors).
8. `grep -i quartz` matched the working-directory path in Gradle's "Problems report" line.
9. The sources jar is not multi-release: the Jackson 3 detection lives in `META-INF/versions/17/` of the binary jar.

## Verification numbers

Tests 86 to 88 green (Java 25). Dependency tree: `quartz:2.5.2` and `spring-context-support` gone. Fire times
against the stubs: RRDP +16 s then every 60 s about 1.2 s late (Quartz +30 s then exact), rsync +46 s then every
5 min, core +16 s, +46 s, then every 60 s. Failure test (core stub 502): "Retry 1 of 2" failed, retry 2 succeeded
after restore, the run due meanwhile skipped. Restart on `mem`: 3 recurring jobs re-registered, history gone.
Restart on Postgres: no duplicates, history kept, each missed run ran once 16 s after start. Core disabled then
re-enabled: recurring job deleted then recreated, no burst. Not verified: `integrationTest` (needs network), the
Docker image against real RIPE endpoints, why `jobrunr_jobs_by_state{ALL_TIME_SUCCEEDED}` stayed 0.
