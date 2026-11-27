# Case: bbaga/github-scheduled-reminder-app (29 Oct 2026)

- Upstream: https://github.com/bbaga/github-scheduled-reminder-app (MIT), Spring Boot 3.5, Java 21, Maven.

## Jobs and how they were mapped

| Quartz | JobRunr |
|---|---|
| `GitHubInstallationScan`, SimpleTrigger interval in ms, fires at startup | `scheduleRecurrently(id, Duration.ofMillis(..), lambda)` at `ApplicationReadyEvent` + one `enqueue` at startup; `runStepOnce` per installation |
| `GitHubInstallationRepositoryScan`, durable JobDetail per installation, JobDataMap `installationId`, `@DisallowConcurrentExecution` | `enqueue(scan -> scan.scan(installationId))`, `ReentrantLock` per installation (single node app) |
| `ScheduledNotification`, CronTrigger per user config, Quartz cron + `TimeZone` | `JobRequest` record + `JobRequestHandler`, `QuartzCron` translator, `TimeZone.getTimeZone(id).toZoneId()`, ids `notification-<key>(<generation>)` |
| `ScheduledStateDump`, every hour | `@Recurring(id = "state-dump", interval = "PT1H")` |
| `SlackChannelMessageDelete`, every minute | `@Recurring(id = "slack-channel-message-delete", interval = "PT1M")` |

## What happened that the skill did not predict

1. The original was broken at HEAD (Dependabot jjwt bump, `NoSuchMethodError`), invisible to tests because the only
   context test had no `@Test`.
2. User-facing Quartz cron in config files of other repositories: translation was mandatory, day-of-week numbering
   shift is silent.
3. `ZoneId.of("EST")` fails; Quartz's docs example used it.
4. Recurring job id charset: notification keys contained `/`.
5. Dead Quartz code: `GroupMatcher.triggerGroupEquals("notifications")` never matched (triggers were in DEFAULT).
6. Deleting and recreating a recurring job with the same id: six runs at once (catch-up from the server's in-memory
   last run). Fixed with a generation suffix in the id.
7. A run scheduled ahead of time still started once after its recurring job was deleted; handler guard made it a no-op.
8. `runStepOnce` with an expression lambda returning `JobId` binds to the supplier overload.

## Verification numbers

Tests 74 to 97 green. `mvn dependency:tree | grep -i quartz` empty (before: `org.quartz-scheduler:quartz:2.5.0`).
Seven-minute run on Postgres: every baseline job fired; cron jobs 0 to 15 s after their moment (poll interval).
Restart: 5 recurring jobs, no duplicates. Outage: failed, "Retry 1 of 10", succeeded.
