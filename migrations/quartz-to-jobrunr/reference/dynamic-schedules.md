# Dynamic schedules: triggers created from data or managed by an API

Read this when triggers come from a table, config files or REST calls (create, edit, pause, resume,
delete, run now, list). Cases: `case-github-scheduled-reminder-app.md`, `case-cron-scheduler.md`,
`case-to-do-list.md`.

## What JobRunr does with recurring job ids (read `ProcessRecurringJobsTask` in the sources of your version)

- Recurring jobs are triggered by polling and each run is created **ahead of time** (up to one poll
  interval before its moment). The server remembers, per recurring id, the `scheduledAt` of the last
  run it created, and that memory is not cleared by `deleteRecurringJob` or by an update.
- **Recreating a deleted id** catches up every run missed since the remembered one, in one burst.
  **Never reuse a deleted id.**
- **Updating in place** (`scheduleRecurrently` with the same id) does not burst, but the run already
  scheduled under the **old** definition still executes at the old moment, and the new schedule only
  starts after it. A daily cron edited to every minute waits until tomorrow's run.
- **Deleting** a recurring job leaves its already-created next run behind; it runs once. That run is
  SCHEDULED, or already ENQUEUED when the delete lands inside the poll window. A PROCESSING run finishes.
- An **enqueued** run (your `enqueue`, the dashboard Trigger button, `POST /api/recurring-jobs/<id>/trigger`)
  has no `scheduledAt`, so JobRunr's overlap check ("Run will be skipped") and
  `getRecurringJobLatestScheduledInstant` do not see it: a cron run due while it is still processing is
  not skipped.
- `/api/recurring-jobs` lists them; `RecurringJob.getNextRun()` gives the next moment; the last run is
  the latest job with that `recurringJobId` (`/api/jobs?state=SUCCEEDED`).

## Id scheme that worked

`<key>-g<epochMillis>` or `<key>(<n>)`: sanitised key (allowed `[A-Za-z0-9-_(),.]`, under 128
characters, hash suffix when lossy) plus a generation. Look the existing job up by base
(`storageProvider.getRecurringJobs()` filtered on the prefix). A version column is not a safe
generation: not every code path bumps it.

| Operation | Do |
|---|---|
| create | new generation |
| edit the schedule or parameters | delete the recurring job **and its pending run** (SCHEDULED and ENQUEUED), create the next generation. The API keeps showing the user's name |
| pause | no OSS pause (Pro has it). Replace as for an edit with `paused` inside the `JobRequest` (durable with the job, no extra table); the handler returns early; paused runs show as quick SUCCEEDED. Or delete and recreate on resume. Quartz resume fired a missed tick once; JobRunr does not |
| resume | next generation (or clear the flag through an edit) |
| disable or delete | `deleteRecurringJob(id)` for every generation of the base **plus** its pending run (SCHEDULED and ENQUEUED) |
| run now | `enqueue(sameRequest)`; started by the next free worker (an idle server notices it on its next poll; Quartz started it at once) |

Pending run: `storageProvider.getJobList(state, Paging.AmountBasedList.ascOnUpdatedAt(1000))` for
`StateName.SCHEDULED` **and** `StateName.ENQUEUED`, filtered on `job.getRecurringJobId()`, then
`jobScheduler.delete(job.getId())`. A run that still slips through (enqueued in the same poll window as
your delete) runs once: delete it by hand in the dashboard or through `DELETE /api/jobs/<id>` rather
than guarding the handler with extra code.

On persistent storage recurring jobs survive restarts. A startup routine that re-registers the active
rows must reuse their existing ids (an upsert), not mint new generations, or every restart duplicates
them. A row deleted while the app was down leaves its recurring job behind: tell the user, do not build
a reconciler unless they ask for one.

## The code is the catalogue

JobRunr has no job without a schedule, and needs none: the job methods (or `JobRequest` types) in the
code are the catalogue. A Quartz design that stored durable `JobDetail`s without triggers and let an API
attach triggers later becomes an API that **creates jobs** for those methods: `enqueue` for run now,
`schedule(Instant, ...)` for once, `scheduleRecurrently(id, cron, zone, ...)` for cron, each naming the
job by method or `JobRequest` type. Listing is `storageProvider.getRecurringJobs()` plus the pending
jobs; deleting is `deleteRecurringJob` plus the pending run, or `delete(jobId)` for a one-off. A Quartz
type in an API response (`JobKey`, `TriggerKey`, `TriggerState`) becomes a record with the same JSON
when clients depend on it; keep class names that appear in the OpenAPI schema.

## A startup "run now" that should count as a run of the recurring job

`triggerJob` at startup, guarded against a pending run, works best as a **scheduled** run of the
recurring job rather than a plain enqueue, so the overlap check and the startup guard see it after a
restart:

```java
RecurringJob rj = storageProvider.getRecurringJobs().stream().filter(r -> r.getId().equals(id)).findFirst().orElseThrow();
Job run = new Job(rj.getJobDetails(), new ScheduledState(Instant.now(), rj));
run.setRecurringJobId(rj.getId()); run.setJobName(rj.getJobName());
run.setAmountOfRetries(rj.getAmountOfRetries()); run.setLabels(rj.getLabels());
storageProvider.save(run);
```

Only when `storageProvider.getRecurringJobLatestScheduledInstant(id, SCHEDULED, ENQUEUED, PROCESSING) == null`.
`storageProvider.save(run)` bypasses `JobClientFilter.onCreating/onCreated` and MDC (`AbstractJobScheduler.saveJob`
does both); if the project relies on client filters, call them yourself. Startup runs are saved before
the dashboard binds its port: a failed start leaves them SCHEDULED and the next good start executes them.

## User-supplied cron

Validate at the API with the rules the scheduler applies: translate (`cron.md`), parse with
`new CronExpression(translated)` (throws `InvalidCronExpressionException`, a `RuntimeException`, not an
`IllegalArgumentException`), reject `durationBetweenSchedules()` under 5 s (`validateRecurringJobInterval`
refuses it at `createRecurrently` on SQL and NoSQL; 1 s on `mem`). Quartz accepted every-second
schedules and `15W`; both are 400 now, say so in the notes.
