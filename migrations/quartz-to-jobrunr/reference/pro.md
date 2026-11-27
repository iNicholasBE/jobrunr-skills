# OSS or Pro: decide after the inventory, request the trial early

JobRunr Pro is a drop-in replacement for OSS (same packages, same API plus extra calls), paid, with a
free 30-day trial. The edition question is part of the plan check-in after the inventory (SKILL.md,
phase 1b) and it is asked **only when the inventory has verified rows from the table below**: Quartz
features the app really uses that have no OSS equivalent and map 1:1 onto Pro. A project without such
rows is migrated to OSS without the word Pro coming up. Never decide silently in either direction when
rows do exist: OSS stays a fine target, and the notes must then say what the team gives up.

## 1. Spot the Pro-fit rows in the inventory

Go through the inventory and mark every row that hits this table. Each row is a Quartz behaviour the
team relies on today; the OSS column is what the migration notes would otherwise have to call a
behaviour change.

| Quartz feature in the inventory | JobRunr OSS | JobRunr Pro | Why it matters, in one line for the user |
|---|---|---|---|
| `@DisallowConcurrentExecution` on **one-off** jobs keyed by data (one `JobDetail` per customer, printer, file) | none: idempotent job, or serialise on the data itself (row lock, unique constraint in the app's database) | **Mutexes**: `@Job(mutex = "printer")` or `withMutex(...)`, cluster-wide, the second job waits | Quartz guaranteed no overlap per key; without Pro that guarantee has to come from the app's own data model |
| Misfire instructions on recurring jobs (`withMisfireHandlingInstructionFireAndProceed`, `IgnoreMisfires`) | runs missed while every server was down are **not** caught up | **Recurring jobs skipped during downtime** are scheduled when a server comes back (`scheduleSkippedJobsDuringDowntime`) | a nightly report missed during a deploy is silently skipped on OSS |
| Trigger `priority` | none, FIFO per worker pool | **Priority queues** (`@Job(queue = ...)`, `withPriorityQueue`), plus **dynamic queues** for fair use per tenant | invoices before newsletters, one tenant cannot starve the others |
| Cron with `L`, `W`, `LW`, `#` (last business day, third Friday) | rejected by the parser; check the date inside the job | **Advanced cron expressions** (`0 0 LW * *` runs on the last business day) | the Finance demo's month-end statements use exactly this |
| `scheduleJob` inside `@Transactional` with the JDBC JobStore | job saved outside the transaction; enqueue after commit yourself | **Transaction plugin**: `JobScheduler` joins the Spring, Micronaut or Quarkus transaction | a rollback also removes the job, as it did under Quartz |
| Every-second or sub-poll-interval schedules, "run now" expected to start at once | picked up within one poll interval (15 s default, 5 s minimum) | **Real-time scheduling** and **instant job processing** | Quartz fired `triggerJob` immediately; OSS waits for the next poll |
| `addJob(detail, replace = true)` / `rescheduleJob` on a one-off keyed job (update the pending job's data or time) | a second `create` with the same id is skipped; delete and recreate | **`enqueueOrReplace` / `scheduleOrReplace`** with `JobId.fromIdentifier(key)` | "update the reminder when the customer edits the order" is one call |
| Listeners registered as beans, several of them | filters work but the Spring Boot starters do not collect `JobFilter` beans; a `BeanPostProcessor` registers them (`filters.md`) | any Spring, Micronaut or Quarkus bean implementing a filter is **discovered automatically** | no post-processor, no silent filter |
| `JobExecutionException(refireImmediately)`, custom per-job retry timing, "never retry this exception" | 10 retries with 3^n s back-off, `@Job(retries = n)`, `JobRunrException(msg, true)` | **Custom `RetryPolicy`** per job or per exception, `DoNotRetryPolicy`, fixed back-off lists | a 5 s, 5 s, 60 s retry schedule for a flaky API, no retry on validation errors |
| `pauseJob` / `resumeJob`, `pauseTrigger` | no pause: delete and recreate under a new id (`dynamic-schedules.md`) | **Pause and resume recurring jobs** from the dashboard and the API | operators pause a feed during an incident without a deploy |
| `InterruptableJob` plus a watchdog that kills hung jobs | `delete(jobId)` interrupts; nothing times a job out by itself | **Job timeouts** (`withProcessTimeOut(Duration)`) | the "stuck in PROCESSING for hours" job fails by itself |
| More than 100 recurring triggers | OSS limit of 100 recurring jobs | Pro raises it; **Enterprise** removes it (tested at 10,000 per minute) | a per-customer cron per row does not fit OSS |
| Jobs that must run on specific hosts (`org.quartz.scheduler.instanceName` per machine, OS-specific jobs) | one shared pool, every server takes every job | **Server tags** (`withServerTag`, `jobrunr.background-job-server.tags`) | Windows-only or credential-holding nodes keep their jobs |
| A master job fanning out to children and a "when all are done" step (`JobChainingJobListener`) | children are independent jobs; the "all done" step is yours | **Batches** and **job chaining** (`startBatch(...).continueWith(onSuccess, onFailure)`) | month-end: 10,000 statements, then one summary, then alert ops when any failed |
| Jobs that return a value polled by an API (`JobExecutionContext.setResult`) | your own table | **Job results**: return a value from the job method, read it by job id | the credit-score endpoint in the Finance demo |
| External API calls that Quartz throttled with a small thread pool | worker count is the only knob, per node | **Rate limiters** (concurrent or sliding window, cluster-wide) | the government API gets 3 concurrent calls across the whole cluster |
| JDBC store reconnecting after a database blip | OSS stops processing after repeated storage exceptions until a restart | **Database fault tolerance**: processing resumes when the database is back | no pod restart after every failover |
| Dashboard behind the app's own security, SSO, GDPR | basic auth on a separate port | **Pro dashboard**: embedded in the application server, OpenID SSO, GDPR toggle, job search by any field (Enterprise for SSO and embedding) | a Quartz app with no UI gets one its security team accepts |

A row counts only when it is **verified**: seen in the code (the annotation, the misfire instruction,
the `L`/`W` cron, the `@Transactional` around `scheduleJob`) or observed in the baseline (a run that
overlapped, a missed run the team cares about). A feature the app could use one day is not a row. If
none hit, the plan is OSS and Pro is not mentioned. If one or more hit, present them inside the plan
check-in as a short list: the Quartz behaviour, what OSS does instead, what Pro does, one line of why.
Then ask.

## 2. Ask the user (inside the plan check-in)

The edition choice is one question in the single plan message of phase 1b, next to the decisions
taken and the open options; it is never a separate round and never asked before the inventory is done.
`AskUserQuestion` when the harness has it (options "JobRunr OSS" and "JobRunr Pro", the list from
step 1 in the question text), otherwise chat. Do not start phase 2 for the affected rows before the
answer; everything else (baseline, build setup on the shared API) can go on. Make the trade-off plain:

- **OSS**: free, Maven Central, no credentials. The rows above become behaviour changes in the notes,
  each with the workaround from the SKILL.md mapping table.
- **Pro**: a paid subscription after a free 30-day trial, artifacts from a private repository, a
  license key. The rows above map 1:1 and the migration notes get shorter.

Mention that a mixed path works: migrate on the OSS API first (Pro is a superset) and add the Pro
calls when the key is in.

## 3. Pro chosen: offer the trial through the MCP, then keep working

Tell the user the trial can be requested right now from this session through the JobRunr MCP, so the
license key and the repository credentials arrive while the migration continues (the key usually
lands within an hour, sales follows up within one business day at most; the trial runs 30 days and
expires by itself, nothing to cancel). Then:

1. Ask for the **work email** and the **company name**. Never guess, infer or reuse them from
   git config, the codebase or the environment; both must come from the user in this conversation.
   Optionally ask for a one-sentence use case.
2. Call `mcp__claude_ai_JobRunr_MCP__request_jobrunr_pro_trial` (load it with `ToolSearch`
   `select:mcp__claude_ai_JobRunr_MCP__request_jobrunr_pro_trial`) with `email`, `company`,
   `interestedIn` set to the first Pro feature from step 1 (`mutexes`, `priority-queues`,
   `advanced-cron`, `recurring-jobs-downtime`, `transactions`, ...) and `useCase` = "migrating N Quartz
   jobs in <project> to JobRunr". Only after the user agreed to the trial in so many words; declining
   Pro, or asking what Pro costs, is not consent.
3. Say what was sent and that the key comes by mail. Continue phases 0 to 3 on the OSS artifact
   (`org.jobrunr:jobrunr-spring-boot-X-starter`): the API is shared, so every lambda, `JobRequest`,
   `@Recurring` and filter written now compiles unchanged against Pro.
4. When the mail is in, switch (section 4), add the Pro calls for the marked rows, and run phase 5
   once, on Pro.

If the key has not arrived when the shared work is done, finish and verify on OSS, list the Pro rows
as "pending Pro" in the notes, and leave the swap as the first follow-up commit. Never block the
migration on the mail.

## 4. Switching the build to Pro

Artifacts (same version line as the OSS release; the mail names the exact version):

| Stack | Pro artifact |
|---|---|
| Spring Boot 4 | `org.jobrunr:jobrunr-pro-spring-boot-4-starter` |
| Spring Boot 3 | `org.jobrunr:jobrunr-pro-spring-boot-3-starter` |
| Spring Boot 2 | `org.jobrunr:jobrunr-pro-spring-boot-2-starter` (Pro still supports Boot 2, OSS does not) |
| Quarkus | `org.jobrunr:quarkus-jobrunr-pro` |
| Micronaut | `org.jobrunr:jobrunr-pro-micronaut-feature` |
| No framework | `org.jobrunr:jobrunr-pro` |

- Repository `https://repo.jobrunr.io/private-releases` with the credentials from the mail. Maven:
  `<repository><id>JobRunrPro</id>` in the pom, the `<server>` with the credentials in
  `~/.m2/settings.xml`. Gradle: `maven { url ...; credentials { username = ...; password = ... } }`
  reading `gradle.properties` keys (the Finance demo uses `jobRunrRepoUser` / `jobRunrRepoPassword`
  with `JOBRUNR_REPO_USER` / `JOBRUNR_REPO_PASSWORD` env overrides). **Credentials never go into the
  repository**; CI needs them as secrets; the docs recommend a caching proxy (Nexus, Artifactory,
  Reposilite) for the supply chain, say so in the notes.
- License key: env `JOBRUNR_PRO_LICENSE`, property `jobrunr.license-key` (a string, an `https://` URL
  or a `file:` URI), or `jobrunr-pro.license` in `src/main/resources` **added to `.gitignore`**. The
  dashboard and the health actuator show the license and its expiry; the trial key stops the server
  after 30 days, which the notes must state next to the renewal owner.
- Update the dependency ban: the Quartz ban stays; the enforcer or Gradle rule must not also block
  `org.jobrunr:jobrunr` as a transitive of the Pro starter (it does not pull OSS, but check the tree).
- Then add the Pro calls for the marked rows and re-check them against the Pro docs pages
  (`documentation/pro/*`) through the MCP, the same way as every other API decision.

## 5. Verify on Pro

Phase 5 as written, plus: the dashboard shows the license (no "unlicensed" banner, health actuator
`JobRunr` component UP with the license details); each Pro row has its own check (two jobs with the
same mutex run one after the other; a missed recurring run is scheduled after a restart; a priority-queue
job overtakes a queue of low ones; an advanced cron shows the right next run; a rollback after
`enqueue` leaves no job). Write "verified on JobRunr Pro <version>" in the notes, and keep the OSS
artifact line in the case file if the first verification ran on OSS.
