---
name: quartz-to-jobrunr
description: Migrate a Java or Kotlin codebase from Quartz Scheduler (plain Quartz, spring-boot-starter-quartz, SchedulerFactoryBean, QuartzJobBean, quarkus-quartz) to JobRunr (OSS, or JobRunr Pro when Quartz features such as misfire catch-up, mutexes, priorities or advanced cron map better onto Pro), end to end. Inventories every Quartz job, trigger, cron expression, misfire rule, listener and JobStore setting, then sends one plan check-in (decisions taken, open options, and the OSS-or-Pro question only when the inventory shows verified Quartz features that need Pro, with the free trial offered through the JobRunr MCP), maps each one to the JobRunr API after checking the current JobRunr docs through the JobRunr MCP, rewrites the code, removes Quartz completely and proves the result (build, tests, every job fires on schedule, dashboard, no Quartz on the classpath). Use when the user says "migrate this from Quartz to JobRunr", "replace Quartz with JobRunr", "get rid of Quartz", "port these Quartz jobs", or asks what a Quartz feature maps to in JobRunr.
---

# Quartz to JobRunr

Phases, in this order: **baseline, inventory, plan check-in, map, rewrite, remove, verify**. The
migration notes you write along the way (phase 2) are the deliverable that tells the team what changed
in behaviour, not only in code.

This skill gives you two things: the Quartz-to-JobRunr **mapping**, and the places where JobRunr
**behaves differently** from what a Quartz team expects. Everything about the project itself (how it
builds, which JDK, how to run its database and dependencies locally, how its tests are organised) you
find out in the project, and you involve the user when the project does not tell you. Do not write
code for a situation you can handle by hand once, and never assume the app runs on one node.

Verified on eight projects (case files in `reference/case-*.md`; the last round ran against JobRunr
9.0.3 in October 2026, so re-check anything version-specific against the release you use). Read the
case file closest to your project and the reference pages your stack needs:

| Your project has | Read |
|---|---|
| Quarkus (`quarkus-quartz`, `@Scheduled`) | `reference/stack-quarkus.md` |
| Spring Boot 2, Spring Boot 1, plain Spring, no framework | `reference/stack-no-starter.md` |
| Kotlin | `reference/stack-kotlin.md` |
| WebFlux, R2DBC, jobs that hand off to a sink, future or `Mono` | `reference/stack-reactive.md` |
| Triggers from a table, config files or a REST API (create, edit, pause, delete, run now) | `reference/dynamic-schedules.md` |
| `JobListener`, `TriggerListener`, `SchedulerListener`, a history table written by a listener | `reference/filters.md` |
| Tests that mock or use the `Scheduler`; anything about JobRunr you are not sure of | `reference/tests.md` (how to rewrite tests, and the tests that replace guessing) |
| **Every project, after the inventory** | `reference/pro.md`: which Quartz features port better to JobRunr Pro, how to ask the user, how to request the free trial through the MCP, how to switch the build |
| **Every project, before phase 3** | `reference/job-design.md`: argument, lambda, re-entrancy, interrupt and transaction rules, and the production settings |
| Any cron expression | `reference/cron.md` |

## Ground rules

- **Versions are looked up, never hardcoded.** The current release comes from
  `https://api.jobrunr.io/api/version/jobrunr/latest` (OSS) or
  `https://api.jobrunr.io/api/version/jobrunr-pro/latest` (Pro); both answer `{"latestVersion":"..."}`.
- **Look up every API decision in the current docs** through the JobRunr docs MCP (`https://mcp.jobrunr.io/mcp`, no credentials needed): load it with
  `ToolSearch` query `select:mcp__claude_ai_JobRunr_MCP__search_jobrunr_docs,mcp__claude_ai_JobRunr_MCP__fetch_jobrunr_doc,mcp__claude_ai_JobRunr_MCP__list_jobrunr_doc_sections`.
  When the MCP strips a code block, read the same page in the website repo
  (https://github.com/jobrunr/website, `content/english/documentation/`, skip files with `draft: true`) or the sources jar
  (`mvn dependency:copy -Dartifact=org.jobrunr:jobrunr:<version>:jar:sources`).
  `request_jobrunr_pro_trial` is called **only** after the user chose Pro and agreed to the trial in this
  conversation, with an email and company they typed themselves (`reference/pro.md`).
- **Where the docs do not say, prove it with a test in the project**, not with a guess: cron
  translation, recurring job ids, duplicate ids, Kotlin lambdas, argument serialisation
  (`reference/tests.md`, "Tests that replace guessing").
- **Branching is the user's call.** Propose a branch (`migrate-to-jobrunr`) in the plan check-in and
  accept the answer, including "stay on this branch". Never push unless asked.
- **Multi-node by default.** Advice that only holds on one node (an in-process lock, a static flag,
  a local file) is wrong: the team can deploy a second instance any day.
- **Spring `@Scheduled` and Quarkus `@Scheduled` on the simple scheduler are not Quartz.** Leave them
  alone unless the user asks. Quarkus `@Scheduled` **is** Quartz when `quarkus-quartz` is on the classpath.
- The integration artifact per stack (group `org.jobrunr`):

  | Stack | Artifact | Notes |
  |---|---|---|
  | Spring Boot 4.x | `jobrunr-spring-boot-4-starter` | Jackson 3 (`tools.jackson`) is detected automatically |
  | Spring Boot 3.x | `jobrunr-spring-boot-3-starter` | |
  | Spring Boot 2.x, 1.x, plain Spring, no framework | `jobrunr` + fluent API | no OSS starter; `reference/stack-no-starter.md`. Do not upgrade the framework inside the migration |
  | Quarkus 3 | `quarkus-jobrunr` | **not** `jobrunr-quarkus-extension` (dead); `reference/stack-quarkus.md` |
  | Micronaut 5 | `jobrunr-micronaut-feature` | untested by this skill |
  | Kotlin 2.2 or higher, any stack | the stack artifact; `jobrunr-kotlin-support` only for kotlinx-serialization or Koin | `reference/stack-kotlin.md` |

## Phase 0: baseline the original

A migration without a baseline cannot be verified, and old projects are often already broken. These
are general instructions; how to carry them out you work out in the project, with the user when needed.

1. **Licence.** JobRunr OSS is LGPL v3, Quartz is Apache 2.0. An Apache Software Foundation project
   cannot take an LGPL dependency (Category X), and corporate licence policies often say the same. When
   the project has a licence policy or a bundled licence list, say so in the first message and in the
   notes, and update the list.
2. **Build and run the tests** with the JDK the project declares, not a newer one. Record the test
   count and any failures.
3. **Start the app and watch every job fire at least once.** Provide what the app needs locally
   (database, mail, HTTP dependencies as stubs) without changing the repository: env vars, a harness
   script, containers. Keep the stubs, the same scenario runs again in phase 5. Where a job calls a
   dependency, also watch one failing call: Quartz logs and waits for the next tick, JobRunr retries,
   and that decides the retry policy per job in phase 2.
4. **Write it down:** job, trigger type, schedule, parameters, observed timestamps, duration.
5. If HEAD does not build or run, tell the user what is broken and agree on the smallest fix before
   changing anything. The fix gets its own commit with a message that says why.

## Phase 1: inventory

Search the whole codebase, main and test:

```bash
rg -n "org\.quartz|QuartzJobBean|SchedulerFactoryBean|JobDetailFactoryBean|(Cron|Simple)TriggerFactoryBean|MethodInvokingJobDetailFactoryBean" --type java --type kotlin
rg -n "spring\.quartz|org\.quartz\." -g '*.properties' -g '*.yml' -g '*.yaml'
rg -n "quartz" -g 'pom.xml' -g '*.gradle*' -g '*.sql' -g '*.xml'
rg -n "QRTZ_|qrtz_" -i            # JDBC JobStore tables, Flyway/Liquibase migrations, own history tables
rg -n "quarkus-quartz|quarkus-scheduler|io\.quarkus\.scheduler|@Scheduled"   # Quarkus: org.quartz never appears
```

One row per job. Capture what decides the mapping:

| Capture | Because |
|---|---|
| Job class and how it is created (`newJob`, `JobDetailFactoryBean`, `addJob` + `triggerJob`, `scheduleJob`, `storeDurably`) | bean method or `JobRequestHandler`; one-off, delayed or recurring |
| Trigger: `SimpleScheduleBuilder` (interval, repeat count), `CronScheduleBuilder` (expression, zone), `startAt`, `startNow`, `endAt`, `DailyTimeIntervalTrigger`, `CalendarIntervalTrigger` | schedule mapping; first-run timing changes |
| Every cron expression: literal, from a property, **or supplied at runtime** (config files, DB rows, API input) | Quartz cron is not JobRunr cron, `reference/cron.md` |
| `JobDataMap` keys and types, `@Autowired` setters on a `QuartzJobBean`, anything the scheduling code smuggles in (tenant, trace id) | typed parameters, ids rather than entities; only the SLF4J MDC propagates by itself |
| `JobKey` / `TriggerKey` names and groups, lookups by key, REST responses exposing them | recurring job ids, labels |
| Jobs that schedule other jobs; `checkExists` / `ObjectAlreadyExistsException` as a duplicate guard | master enqueues children; deterministic ids |
| `execute` returning before the work is done (`subscribe()`, un-joined futures, a sink) | JobRunr marks SUCCEEDED when the method returns, `reference/stack-reactive.md` |
| `@DisallowConcurrentExecution`, `@PersistJobDataAfterExecution`, misfire instructions, trigger `priority`, calendars | partly covered in OSS, some are Pro-fit rows (`reference/pro.md`) |
| Spring annotations on the job class (`@Transactional`, `@Async`, `@Retryable`) | read the baseline stack trace before declaring whether one applied under Quartz |
| Listeners (`JobListener`, `TriggerListener`, `SchedulerListener`) and the history tables they write | `reference/filters.md` |
| Scheduler introspection (`getTriggerKeys`, `getMetaData`, `getTriggersOfJob`, `GroupMatcher`) | rewrite against `StorageProvider` or the dashboard API |
| Exception handling: swallowed exceptions, `refireImmediately`, side effects **before** the swallow (Kafka publish, mail, POST) | JobRunr retries only what is thrown; a retry repeats earlier side effects |
| `scheduleJob` / `triggerJob` inside `@Transactional` with the JDBC store | JobRunr OSS saves the job at once on its own connection, `reference/job-design.md` |
| Swallowed `InterruptedException`, loops without a blocking call | uninterruptible under JobRunr |
| Store and cluster config (`job-store-type`, `isClustered`, `threadCount`, `instanceId`, `setWaitForJobsToCompleteOnShutdown`), `auto-startup` per deployment, several schedulers | storage provider, worker count, shutdown wait, per-deployment `enabled` flags, one server per JVM |
| Database access style (JDBC `DataSource`, R2DBC only, Mongo, none) | SQL storage needs a JDBC `DataSource` |
| Per-run state in fields of the job class | Quartz built a new instance per run, JobRunr calls the singleton bean |
| Intervals bound from config as Spring Boot `Duration` (`5m`, `1M`) | not valid in `@Recurring(interval = "${x}")`, see mapping |
| Tests touching Quartz; dead Quartz code (matchers that never match, endpoints returning `[]`) | `reference/tests.md`; delete or fix, say which |

## Phase 1b: the plan check-in (one message, then migrate)

Inspect first, ask once. After the baseline and the inventory, send the user **one** message and wait
for the answer before phase 2:

1. **Decisions taken**, in plain rows: storage (SQL on the app's database, or `mem` for a `RAMJobStore`
   app without a database), lambda or `JobRequest` per job, retries per job, cron translations with
   any silent day-of-week shift, first-run timing, ids, dashboard port and auth, what gets deleted.
   State them as decisions, not questions.
2. **Open options**, only where two readings lead to different code and the codebase does not settle
   it: a branch or the current one, a startup run for an interval job, keep or drop a history table,
   how cron expressions that arrive at runtime are handled (`reference/cron.md`), drop the `QRTZ_*`
   tables now or in a later release, dashboard internal or basic auth. Recommendation first.
3. **The Pro option, only when the inventory has verified Pro-fit rows** (`reference/pro.md`): the
   Quartz behaviour, what OSS does instead and what Pro does, one line each, then ask OSS or Pro.
   **No verified rows: do not mention Pro at all.**

Use `AskUserQuestion` when the harness has it, otherwise ask in chat. If the user picks Pro: offer the
free trial through the MCP, keep migrating on the OSS artifact (Pro is a superset), switch the build
when the key arrives, verify once on Pro (`reference/pro.md`).

## Phase 2: map (decide, then write the migration notes)

Verify each row against the docs before using it (`background-methods/*`, `configuration/<stack>`,
`storage/*`). This is the OSS mapping; every "Pro has" points at a row in `reference/pro.md`.

| Quartz | JobRunr OSS | Notes |
|---|---|---|
| `Job` / `QuartzJobBean` class | a public method on a bean, or `JobRequestHandler<T>` | see "Lambda or JobRequest" |
| `JobDataMap` | typed method parameters, or fields on a `JobRequest` | ids, not entities |
| `triggerJob(key, data)` / `startNow()` one-shot | `jobScheduler.enqueue(...)` / `jobRequestScheduler.enqueue(...)` | saved at once and started by the next free worker; an idle server notices it on its next poll. Quartz started it on the spot |
| `startAt(date)` one-shot | `jobScheduler.schedule(Instant, ...)` | |
| `cronSchedule(expr).inTimeZone(tz)` | `scheduleRecurrently(id, cron, zoneId, ...)` or `@Recurring(id, cron, zoneId)` | translate (`reference/cron.md`); zone via `TimeZone.getTimeZone(id).toZoneId()` |
| `withIntervalIn*(n).repeatForever()` | `scheduleRecurrently(id, Duration, ...)` or `@Recurring(interval = "PT1H")` | Quartz fired the first run at `startNow()`; JobRunr runs first **after one interval**, and the phase shifts on every restart (cron jobs do not). Startup run: see below |
| `startAt(now + d)` + interval `i` | no offset in OSS: a one-off `aJob().scheduleIn(d)` plus the recurring job | runs become T+d, T+i, T+2i; write the phase change down |
| Interval from a `Duration` property | ISO-8601 (`PT5M`) works in `@Recurring(interval = "${x}")`; Spring Boot style (`5m`) throws at startup: register programmatically from the bound `Duration` at `ApplicationReadyEvent`, or SpEL `#{@props.interval}` | do not change the config format |
| Static jobs declared in config classes | `@Recurring` on the bean method (Spring Boot starters, Quarkus, Micronaut) | supports `${...}` and `"-"` to disable. Removing an `@Recurring` method removes its recurring job at the next startup; a programmatically registered one stays until `deleteRecurringJob` |
| `JobKey` used to update a trigger | a stable recurring job id | ids allow only `[A-Za-z0-9-_(),.]` and under 128 characters: sanitise |
| `deleteJob` / `unscheduleJob` / `rescheduleJob` / `pauseJob` / `resumeJob` on recurring jobs | `deleteRecurringJob(id)` **plus** its pending run (SCHEDULED or ENQUEUED, created up to one poll ahead; a PROCESSING run finishes); edit, pause, resume = delete and recreate under a new generation id | never recreate a deleted id (catch-up burst); an in-place update keeps the old pending run; no OSS pause (Pro has it). `reference/dynamic-schedules.md` |
| `checkExists` / `ObjectAlreadyExistsException` as a one-off duplicate guard | a deterministic id `aJob().withId(UUID.nameUUIDFromBytes(key.getBytes(UTF_8)))`; a second `create` with an id that still exists is **skipped silently** (same `JobId` returned, INFO log), nothing to catch | the id stays taken until the row is deleted (SUCCEEDED + 36 h): fits keys that never repeat in that window. For "skip while the previous one is unfinished", look for SCHEDULED, ENQUEUED or PROCESSING jobs carrying the same label instead. `JobId.fromIdentifier` and `enqueueOrReplace` are Pro |
| A master job scheduling child jobs per item | the master is a recurring job with `JobScheduler` injected; `enqueue` per child with labels and retries whose summed back-off stays below the master's interval; save in bulk with `jobScheduler.create(Stream<JobBuilder>)` | children are independent jobs; enqueueing from inside a job is fine |
| `triggerJob(key)` "run now" on a recurring job | `enqueue(sameLambda)`, dashboard "Trigger", `POST /api/recurring-jobs/<id>/trigger` | an enqueued run has no `scheduledAt`, so JobRunr's overlap check does not see it |
| `getNextFireTime()` / `getPreviousFireTime()`, `getMetaData()`, `getJobKeys` for a UI | `storageProvider.getRecurringJobs()` (`RecurringJob.getNextRun()`), the latest job with that `recurringJobId`, `/api/servers`, `storageProvider.getJobStats()` | |
| `deleteJob` on a pending one-off | keep the `JobId` from `schedule(...)` or use a deterministic id, then `jobScheduler.delete(id, reason)` | search by label is Pro; OSS filters `getJobList(state, AmountRequest)` in memory |
| `InterruptableJob` / `scheduler.interrupt(key)` | `jobScheduler.delete(jobId)` while processing interrupts the worker thread | the job must let `InterruptedException` through |
| `@DisallowConcurrentExecution` on a **recurring** job | OSS default: a new run is skipped while the previous one is scheduled, enqueued or processing | only if the job body blocks until the work is done |
| `@DisallowConcurrentExecution` on **one-off** jobs keyed by data | no OSS equivalent: make the job idempotent, or serialise on the data itself (a row lock or unique constraint in the app's database). Pro has mutexes | state it in the notes |
| `@PersistJobDataAfterExecution` | none: your database; within the retries of one job, `JobContext` metadata or `runStepOnce` | |
| Misfire instructions on **recurring** jobs | none in OSS (Pro catches up) | say which jobs care |
| One-off `startAt` + `withMisfireHandlingInstructionFireNow` | JobRunr default: an overdue SCHEDULED job runs on the first poll after startup | equivalent |
| `JobKey` / `TriggerKey` **group** | `@Job(labels = "<group>")` or `withLabels` | at most 3 labels of 45 characters |
| Deterministic failure that must not retry | `throw new JobRunrException(message, true, cause)` (`doNotRetry`) | per-exception retry policies are Pro |
| `JobExecutionException`, swallowed exceptions | throw. Default 10 retries with 3^n s back-off (about 24.6 h in total); `@Job(retries = n)`; `jobrunr.jobs.default-number-of-retries` | retries need **idempotent** jobs: keep the swallow or split with `runStepOnce` when a retry would repeat a side effect. A recurring job whose run is retrying creates **no new runs**, so pollers get `@Job(retries = 0..2)` |
| Multi-step jobs with side effects | **durable jobs**: `jobContext.runStepOnce("step", () -> { ... })` | block lambda for steps without a result (the expression form stores the return value) |
| Listeners | `JobServerFilter`, `ApplyStateFilter`, `ElectStateFilter`, `JobClientFilter`; registered with a `BeanPostProcessor` on the `BackgroundJobServer`, or scoped to one job with `@Job(jobFilters = ...)` | `reference/filters.md` |
| `Calendar` exclusions | check inside the job and return early | |
| JDBC JobStore, clustering | a `StorageProvider`; the starters use the existing `DataSource`; every node processes; no cluster flag | tables land in the connection's **default schema** (`jobrunr.database.table-prefix` can carry a schema) |
| `RAMJobStore` | `jobrunr.database.type=mem` for parity, or the app's database to gain persistence | app without a database: `mem`, adding one is the team's call; app with a database: default to SQL (failed runs and retries survive deploys), keep `mem` selectable |
| `threadPool.threadCount` (Quartz default 10) | `jobrunr.background-job-server.worker-count` | default: the number of available processors multiplied by 8, doubled on virtual threads. Set it only when the Quartz value was deliberate or the connection pool is smaller |
| `setWaitForJobsToCompleteOnShutdown(true)` | `jobrunr.background-job-server.interrupt-jobs-await-duration-on-stop` (default `PT10S`) | raise it for long jobs |
| `instanceName` / `instanceId` | `jobrunr.background-job-server.name` (the dashboard's Servers list, `/api/servers`) | optional |
| `auto-startup=false`, `standby()` on web nodes | `jobrunr.background-job-server.enabled=false` on that deployment (`jobrunr.job-scheduler.enabled` stays true) | with zero servers nothing runs: keep one |
| `scheduleJob` inside `@Transactional` with the JDBC store | enqueue after commit (`@TransactionalEventListener(phase = AFTER_COMMIT)` or `TransactionSynchronizationManager`); Pro joins the transaction | `reference/job-design.md` |
| No Quartz UI | `jobrunr.dashboard.enabled=true` (port 8000, `jobrunr.dashboard.port`) | see the limits below |

**Timing and limits to put in the notes when they apply.** Recurring jobs are polled
(`poll-interval-in-seconds`, default 15, minimum 5 on SQL and NoSQL): a run is created up to one poll
interval ahead and starts within one poll interval of its moment, early or late. Schedules must be
longer than the poll interval and never shorter than 5 s; "not before time X" is checked inside the
job. Retries add up to two poll intervals to their back-off. OSS supports up to 100 recurring jobs.
JobRunr Pro has real-time scheduling. The OSS dashboard is **unauthenticated by default** and shows
every job parameter in full; it supports HTTP basic auth (`jobrunr.dashboard.username` / `password`,
`quarkus.jobrunr.dashboard.username` / `password`, fluent `andBasicAuthentication`), clear text in
config and over plain HTTP: keep the port internal, set credentials, or disable it, and say which.

### Startup run of an interval job

Quartz fired at `startNow()`; JobRunr first runs after one interval. If the app relies on a run at
startup, create one at `ApplicationReadyEvent` **only when no run is pending**
(`storageProvider.getRecurringJobLatestScheduledInstant(id, SCHEDULED, ENQUEUED, PROCESSING) == null`),
otherwise the run left from before a restart and the startup run execute concurrently on the same
singleton. Save it as a scheduled run of the recurring job, not a plain enqueue, so the overlap check
sees it (snippet in `reference/dynamic-schedules.md`).

### Lambda or JobRequest

Both are first-class. Choose per job and write the choice down:

- **Lambda on a bean method** (`jobScheduler.<MyService>enqueue(x -> x.process(id))`, `@Recurring`)
  when the Quartz job is a thin wrapper reading a few keys and calling a service. One method call per
  lambda, public method, no injected beans as arguments.
- **`JobRequest` + `JobRequestHandler`** when jobs are created dynamically from data, when several
  parameters form a command, when code passes job types around (`Class<? extends Job>`), or when tests
  should assert on the payload. A small JSON-serialisable DTO (a record) and a handler bean.

Both get `@Job(name = ..., retries = ...)`. `%0` in the name uses `toString()` of the first argument.
Arguments, lambda shape, re-entrancy, interrupts, transactions and bulk enqueueing: `reference/job-design.md`.

### Migration notes

Create `MIGRATION-NOTES.md` (or the PR description) with: the edition chosen and why (the Pro-fit rows
and the user's answer; trial requested or not), the inventory table, the mapping per job, every
behaviour change (first-run timing, poll delay, retries, runs repeated after a deploy because shutdown
interrupts and another node restarts the job, misfires, concurrency, cron translation, ids, scheduling
no longer inside the caller's transaction, processing stopping on a database outage until a restart,
job methods and argument classes as a persisted contract across deploys, dashboard exposure and auth,
history retention, annotations that start working), everything with no 1:1 equivalent and what you did
instead, Quartz tests you rewrote, dead code you removed or fixed, the rollout (drop migration, pending
Quartz jobs). Plain statements, no hedging.

## Phase 3: rewrite

1. Branch as agreed in the check-in.
2. Add the integration artifact at the version from the API, and storage. Spring Boot:
   `jobrunr.background-job-server.enabled=true`, `jobrunr.dashboard.enabled=true`, a `DataSource` or an
   explicit `StorageProvider` bean. The dashboard opens a new port: check which ports the Dockerfile,
   Helm chart or README publish, decide auth or internal-only, say so. Quarkus, no starter, no JDBC
   `DataSource`: the stack pages. Two build gotchas: plain `org.jobrunr:jobrunr` brings `org.ow2.asm:asm`,
   which fails `maven-enforcer-plugin` `DependencyConvergence` next to another ASM (exclude it with a
   comment when the project only uses `JobRequest`s, ASM only analyses lambdas; otherwise manage one
   version); the `test-fixtures` jar is Java 17 bytecode (`reference/tests.md` for Java 8 and 11 projects).
3. Configuration: map the Quartz settings the project set **deliberately** (thread count, shutdown
   wait, instance name, auto-startup per deployment, time zone) to their JobRunr counterparts
   (`reference/job-design.md`). Leave everything else at the JobRunr defaults, including the thread
   type, unless the workload says otherwise. List what you set in the notes.
4. Rewrite each job per the mapping. Keep business logic untouched; change only the scheduling seam.
   `JobDataMap` reads become parameters (ids, not entities; `JobContext.Null` at the call site when the
   method takes a `JobContext`). Exceptions propagate (log and rethrow if you must log), except where a
   retry would repeat a side effect that ran before the swallow; `InterruptedException` propagates too.
   Add `@Job(name = ...)`. Job bodies run the work to completion before returning. Where Quartz
   scheduling ran inside the caller's transaction, enqueue after commit.
5. Cron: translate every literal expression in code and config **in place** (`reference/cron.md`),
   with a test that asserts the next fire times. Expressions that arrive at runtime (DB rows, API input,
   other repos' config) are the user's call: translate at the boundary, migrate the stored data, or
   change the input format to JobRunr cron. Ask, do not drop a translator in unasked.
6. Recurring job ids from keys: a sanitiser, and a generation suffix for anything that can be deleted
   and recreated (`reference/dynamic-schedules.md`). Unit test it.
7. Replace `SchedulerException` in signatures with the project's own exception or unchecked ones; do
   not leave a fake `throws`.
8. Listeners become filters (`reference/filters.md`).
9. Rewrite tests (`reference/tests.md`).
10. In reactive code, every JobRunr call is a blocking JDBC call (`reference/stack-reactive.md`).

## Phase 4: remove Quartz

- Dependencies: `spring-boot-starter-quartz`, `org.quartz-scheduler:*`, `quartz-jobs`,
  `quarkus-quartz`, c3p0. `spring-context-support` only when Quartz was the sole reason it is there:
  mail, JCache and FreeMarker pull it in legitimately, so read its parent line in the dependency tree first.
- Config: `spring.quartz.*`, `quartz.properties`, `org.quartz.*` keys, `quarkus.quartz.*`,
  `SchedulerFactoryBean`, `JobFactory` / `AutowiringSpringBeanJobFactory`, `*FactoryBean` beans,
  `JobDetail` and `Trigger` `@Bean` methods.
- Database: a migration that drops `QRTZ_*` **after** the JobRunr version is live and the old jobs
  have been recreated, never in the same deploy if you need a rollback. If Flyway or Liquibase created
  the tables, never edit that migration (checksum): add a new one, ship it in a later release, dry-run
  it inside a rolled-back transaction. Without Flyway or Liquibase: `scripts/drop_quartz_tables.sql`.
- **Pending one-off Quartz jobs are not migrated by the code change.** `QRTZ_JOB_DETAILS.JOB_DATA` is a
  serialised `JobDataMap`. Either let the old version drain or write a one-off exporter that reads
  `scheduler.getJobDetail(key).getJobDataMap()` and re-schedules through the new API. Rollout section.
- Setup docs that tell users to run the Quartz SQL by hand.
- Imports: `rg -n "org\.quartz"` must return nothing.
- Ban it in the build. Maven: `maven-enforcer-plugin` `bannedDependencies` with
  `<exclude>org.quartz-scheduler</exclude>` and `<exclude>org.springframework.boot:spring-boot-starter-quartz</exclude>`.
  Gradle: an `exclude group:` only drops the jar **silently** and keeps `spring-boot-starter-quartz`
  resolving; fail resolution instead:

  ```groovy
  configurations.configureEach {
      resolutionStrategy.eachDependency { details ->
          if (details.requested.group == 'org.quartz-scheduler' || details.requested.name in ['spring-boot-starter-quartz', 'spring-boot-quartz']) {
              throw new GradleException("Quartz was replaced by JobRunr: ${details.requested}")
          }
      }
  }
  ```

  (Kotlin DSL: same block with `listOf(...)`.) With a committed Gradle lockfile run
  `./gradlew dependencies --write-locks`.

## Phase 5: verify (all of it, with evidence)

Automated tests where a test can carry the proof; the live scenario for the rest.

1. **Build green with `clean`** (deleted Quartz classes left in `target/classes` fail context loading
   with `NoClassDefFoundError`) and **tests green**: counts against the baseline, the tests you rewrote
   and why. Every custom argument class and `runStepOnce` result type has a serialisation round-trip
   test; every translated cron expression has a next-fire-time test (`reference/tests.md`).
2. **Quartz gone**: `mvn dependency:tree | grep -iE "org\.quartz-scheduler|quarkus-quartz|quarkus-scheduler|quartz:jar"`
   or `./gradlew dependencies --configuration runtimeClasspath | grep -E "org\.quartz-scheduler|spring-boot-(starter-)?quartz"`
   returns nothing (a plain `grep -i quartz` also hits project names and paths);
   `rg -n "org\.quartz|io\.quarkus\.quartz|io\.quarkus\.scheduler" --type java --type kotlin -g '*.properties' -g '*.yml' -g '*.yaml'`
   returns nothing. Prove the ban once: add the Quartz dependency to a scratch copy of the build file;
   Maven `validate` must fail, Gradle `compileJava` must fail (the `dependencies` task exits 0 even when it prints FAILED).
3. **App starts** with a real storage provider, JobRunr creates its tables (check the schema), server
   and dashboard start. If you chose `mem`, verify with `mem` (restart: schedules re-registered, history
   gone) and show the persistent option once from the harness; do not add a database to the app for it.
4. **Every baseline job fires** with the right schedule and parameters: rerun the phase 0 scenario
   against the same stubs, compare timestamps and requests, check the timing differences you predicted.
5. **Dashboard**: Recurring Jobs lists every job with cron or interval and zone; Succeeded shows runs; a
   failing job shows its exception and retry. REST API for assertions: `/api/recurring-jobs`,
   `/api/jobs?state=SUCCEEDED` (`{items, total}`), `/api/jobs/<id>` (`jobHistory[].state`, `scheduledAt`,
   `reason` such as "Retry 1 of 10", `exceptionType`, `processDuration`). Screenshots with
   `reference/shot.mjs` (Node 22+; plain `chrome --headless --screenshot` hangs on the dashboard).
6. **Restart**: stop and start; recurring jobs still there, nothing duplicated; a run that fell due
   during downtime runs once after startup (the log then says "Run will be skipped as job is taking
   longer", which is misleading: it is the pending run). One-off jobs: due during downtime runs on the
   first poll, due later stays SCHEDULED.
7. **Dynamic schedules** (skip and say so when there are none): remove one from the source of truth,
   check its recurring job and pending run are gone; add it back, check one run on its next moment and
   no burst; edit one, check the new schedule applies from the next run.
8. **Failure**: the stub fails; the job shows the exception and "Retry 1 of N" (N = your retries);
   restore; the retry succeeds. A retry goes ENQUEUED up to one poll after its back-off moment and
   PROCESSING one poll after that: quote the start of processing in the notes. Also delete one PROCESSING
   job from the dashboard while a long job runs: it must end in DELETED within seconds, otherwise the
   body swallows the interrupt.
9. **Listener parity** (when there were listeners): one succeeded and one failed run produce the same
   side effect the listener did, and on the retry too. A registered but silent filter is the usual failure.
10. **Job duration**: expand the "Job Processing Succeeded" entry on the job page or read
    `processDuration` from `/api/jobs?state=SUCCEEDED`; milliseconds where the work takes seconds means
    the body returned early.

If a check fails because this skill missed something, fix the skill (this file or `reference/`) in
the same session and add a line to the case file.

## Case files

One per migrated project, in `reference/`: what was mapped, what the skill did not predict, the
verification numbers and what was not verified. Read the closest one first.

- `case-github-scheduled-reminder-app.md`: Spring Boot 3.5, user supplied Quartz cron in other repos' config, dynamic recurring jobs, id burst (29 Oct 2026).
- `case-quarkus-quartz-quickstart.md`: Quarkus 3.40, clustered JDBC store, Flyway, `@Unremovable` (30 Oct 2026).
- `case-callicoder-email-scheduler.md`: Spring Boot 2.5 without a starter, MySQL, one-off mail jobs from REST (30 Oct 2026).
- `case-rpki-monitoring.md`: Spring Boot 4.1, Gradle Kotlin DSL, Java 25, intervals from config, `RAMJobStore`, no database (30 Oct 2026).
- `case-rate-boss.md`: Kotlin 2.1, Spring Boot 3, Flyway-owned `QRTZ_*`, master jobs enqueueing children, Kafka, Testcontainers (30 Oct 2026).
- `case-to-do-list.md`: Spring Boot 4.0, Java 25, Gradle Groovy, listener writing a history table, REST-managed triggers on durable jobs (30 Oct 2026).
- `case-cron-scheduler.md`: Spring Boot 3.5 WebFlux, R2DBC only, three listener types, DB-driven dynamic jobs, fire-and-forget job body (30 Oct 2026).
- `case-zeppelin.md`: Apache Zeppelin (ASF, LGPL problem), no framework (HK2 + Jetty), Java 11 pin, plain `StdSchedulerFactory` with `RAMJobStore`, user-supplied Quartz cron per note including the year field, veto listener, Micrometer listener, in-process test server as the live scenario (31 Oct 2026).
