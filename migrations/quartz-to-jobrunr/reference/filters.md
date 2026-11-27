# Listeners to filters

Quartz listeners become JobRunr filters. Verified with the Spring Boot 3 and 4 starters and the fluent
API (cases: `case-cron-scheduler.md`, `case-to-do-list.md`, `case-zeppelin.md`).

| Quartz | JobRunr | Notes |
|---|---|---|
| `JobListener.jobToBeExecuted` / `jobWasExecuted(ctx, exception)` | `JobServerFilter`: `onProcessing(job)`, `onProcessingSucceeded(job)`, `onProcessingFailed(job, e)`, `onFailedAfterRetries(job)` (all `default` methods, implement what you need) | parameters via `job.getJobDetails().getJobParameters()`, `job.getRecurringJobId()`, `job.getLabels()`. A logging listener is usually replaced by the dashboard; say so |
| `TriggerListener.triggerFired` / `triggerComplete` / `triggerMisfired` | `ApplyStateFilter.onStateApplied(job, oldState, newState)` (ENQUEUED to PROCESSING, PROCESSING to SUCCEEDED or FAILED, FAILED to SCHEDULED on retry) | `triggerMisfired` has no equivalent: nothing misfires in JobRunr |
| `TriggerListener.vetoJobExecution` | check the condition at the top of the job and return (the run shows as a quick SUCCEEDED), or `ElectStateFilter.onStateElection` to move the job to DELETED | say which. When a `JobListener` also recorded metrics or history, the filter must know the run was vetoed. **Not through job metadata**: `Job.succeeded()` calls `clearMetadata()` before `onProcessingSucceeded` runs (verified live: the key was gone, the metric was recorded as succeeded). Share a small in-process registry (`ConcurrentHashMap<UUID, Outcome>`) between the handler and the filter, keyed by `jobContext.getJobId()`, removed by the filter (handler and server filters run on the same node for one run, so this is cluster-safe); and write the reason with `jobContext.logger().info(...)`, which survives and shows on the job page (Zeppelin case) |
| `SchedulerListener` (`jobScheduled`, `jobDeleted`, `schedulerStarted`, `schedulerError`) | `JobClientFilter.onCreating/onCreated(AbstractJob)` fires for jobs **and** `RecurringJob`s; `deleteRecurringJob` runs no filter (log deletes where you call them); server lifecycle is in `/api/servers` | |

## Scoping a filter to one job (Quartz matchers)

Quartz listeners were often registered per job or group (`KeyMatcher.keyEquals(jobKey)`,
`GroupMatcher.jobGroupEquals("reports")`). Two ways in JobRunr:

- **`@Job(jobFilters = {MyFilter.class})` on the job method.** The filter runs for that job only.
  JobRunr creates it through its no-arg constructor, so this fits filters without dependencies (logging,
  a metric, a state election). A filter that needs a bean (a repository for a history table) cannot be
  wired this way in OSS; the error message points at Pro, where filter beans are discovered. Only one
  `ElectStateFilter` applies per job and the `RetryFilter` is one: an `ElectStateFilter` on `@Job`
  replaces the retry behaviour for that job, so test the retry path when you use one.
- **A global filter that checks the job it was handed**: `job.getLabels()` (the Quartz group became a
  label), `job.getRecurringJobId()`, or `JobUtils.getJobMethod(job.getJobDetails())` compared with a
  `Method` constant resolved once in a static initialiser (survives renames of the job name). This is
  the way when the filter is a bean. `job.getJobName()` also works but is fragile when names carry `%0`.

## Registering filters

- Fluent API: `JobRunr.configure().withJobFilter(filter...)`.
- **The Spring Boot starters do not collect `JobFilter` beans.** A filter registered as a plain
  `@Component` never runs (jobs SUCCEEDED, zero filter lines, no history row); the docs list bean
  discovery under Pro. Register server-side filters the way the JobRunr example
  [`example-order-fulfillment`](https://github.com/jobrunr/example-order-fulfillment) does: a
  `BeanPostProcessor` that adds them to the auto-configured `BackgroundJobServer`:

  ```java
  @Component
  public class JobRunrFilterRegistrar implements BeanPostProcessor {

      private final JobHistoryFilter jobHistoryFilter;

      public JobRunrFilterRegistrar(JobHistoryFilter jobHistoryFilter) {
          this.jobHistoryFilter = jobHistoryFilter;
      }

      @Override
      public Object postProcessBeforeInitialization(Object bean, String beanName) {
          if (bean instanceof BackgroundJobServer server) {
              server.setJobFilters(List.of(jobHistoryFilter));
          }
          return bean;
      }
  }
  ```

  `setJobFilters` **adds** to the server's filters (`JobDefaultFilters.addAll`), so the `RetryFilter`
  the starter configured from `jobrunr.jobs.default-number-of-retries` stays. This covers
  `JobServerFilter`, `ApplyStateFilter` and `ElectStateFilter`. Spring creates the post-processor and
  the filter it depends on early, so keep the filter's dependencies plain (a repository is fine; the
  "not eligible for getting processed by all BeanPostProcessors" INFO line is expected). Do not
  recreate the `BackgroundJobServer`, `JobScheduler` and `JobRequestScheduler` beans for this.
- `JobClientFilter` (`onCreating` / `onCreated`) runs on the scheduler side, where the starters pass no
  filters: scope it to the job with `@Job(jobFilters = ...)`; when it must be a bean, declare the
  `JobScheduler` / `JobRequestScheduler` bean yourself with the filter list (copy the constructor call
  from the starter's `JobRunrAutoConfiguration`).
- Quarkus and Micronaut: check the extension sources for how filters reach the server before assuming
  either way.
- Verify each hook once in the run log, not only in a unit test (phase 5, listener parity).

## Behaviour of filters

- For jobs invoked by reflection (`JobRequestHandler.run`, bean methods) `onProcessingFailed` receives
  the `InvocationTargetException` (message `null`) while the FAILED state stores the unwrapped cause:
  unwrap `getTargetException()` before logging or storing it.
- Filter exceptions are caught and logged (`Error evaluating JobFilter ...`) and do not fail the job,
  like Quartz listeners.
- JobRunr warns when a filter takes more than 10 ms ("a Job Filter should run under 10ms"): a filter
  that inserts a history row triggers it on most runs; accept it or write asynchronously, and say which.
- Filters run on every attempt: a history table gets one row per retry. Decide and write it down.

## History retention

JobRunr's own history lives in `jobrunr_jobs` and is **deleted**: succeeded jobs after 36 h
(`jobrunr.jobs.delete-succeeded-jobs-after`), then permanently 72 h later
(`jobrunr.jobs.permanently-delete-deleted-jobs-after`). A Quartz listener that fed a durable history
table must keep doing so from a `JobServerFilter`; if the team only needs the recent window, drop the
table and point them at the dashboard. Where the old listener was wrong (a failed run recorded as
`success`), fix it and list it under behaviour changes.
