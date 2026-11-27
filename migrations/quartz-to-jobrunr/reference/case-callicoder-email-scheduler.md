# Case: callicoder/spring-boot-quartz-scheduler-email-scheduling (30 Oct 2026)

- Upstream: https://github.com/callicoder/spring-boot-quartz-scheduler-email-scheduling (master 57af273). Spring Boot
  2.5.5, Java 11 declared (built on JDK 17), Maven wrapper, `spring-boot-starter-quartz` with a JDBC JobStore on
  MySQL, one REST endpoint `/scheduleEmail` that builds a durable `EmailJob` (`QuartzJobBean`, JobDataMap email,
  subject, body) with a `startAt` trigger in a user supplied `ZoneId` and misfire FireNow; mail via `JavaMailSender`.

## Mapping

| Quartz | JobRunr |
|---|---|
| `spring-boot-starter-quartz` on Spring Boot 2 | no OSS starter: `org.jobrunr:jobrunr` 9.0.3 core, fluent API in `config/JobRunrConfig` with `@Value` guards, `SqlStorageProviderFactory.using(dataSource)` picked `MySqlStorageProvider` |
| `EmailJob extends QuartzJobBean`, JobDataMap | plain bean method `EmailJob.send(email, subject, body)`, `@Job(name = ..., labels = "email-jobs")` |
| `scheduler.scheduleJob(jobDetail, trigger.startAt(date))` | `jobScheduler.schedule(zonedDateTime.toInstant(), x -> x.send(...))`; the REST `jobId` is now the JobRunr `JobId`, `jobGroup` stays a constant |
| swallowed `MessagingException` | thrown; a deterministic build failure becomes `JobRunrException(msg, true, cause)` |
| `quartz_tables.sql` in the README | `scripts/drop_quartz_tables.sql` for after the rollout; README updated |

## What happened that the skill did not predict

1. One-off jobs run **early** as well as late: due 13:37:37 ran 13:37:36.35; due 13:37:22 ran +14.2 s (enqueued
   0.8 s early, then waited a worker poll). Quartz: +23 ms, +35 ms.
2. Pending one-off Quartz jobs have no path across: `QRTZ_JOB_DETAILS.JOB_DATA` is a serialised `JobDataMap`.
3. Without a starter a `@SpringBootTest` started a real server and dashboard on the shared database until the
   guards were added.
4. `mvn dependency:tree | grep -i quartz` matched the project's own artifactId `quartz-demo`; `rg "org\.quartz"`
   matched the enforcer exclusion.
5. Mailpit: needs a fake From username and auth/starttls off; a stopped container loses its inbox.
6. `shot.mjs` port 9333 collided with a parallel run.

## Verification numbers

Tests 1 to 6 green (JDK 17). Dependency tree: `org.quartz-scheduler` and `mchange` gone; the enforcer rejects
`spring-boot-starter-quartz` on a scratch pom ("Found Banned Dependency"). Five scheduled mails all inside
[due - 15 s, due + 15 s] on the 15 s default poll. App down across a fire time: sent on the first poll after start
(Quartz FireNow: 16 ms after start). SMTP down: FAILED, "Retry 1 of 10", SUCCEEDED, mail delivered. Restart with a
job 10 min ahead: 1 SCHEDULED, 4 SUCCEEDED before and after, no extra mail. Not verified: two nodes, running the
drop script, carrying pending Quartz jobs across.
