# Tests: the ones that replace guessing, and rewriting the Quartz ones

## Tests that replace guessing

Where the docs do not state a behaviour the migration relies on, write a test in the project and keep
it: it re-proves the behaviour on every JobRunr upgrade. Read the sources when a test surprises you
(`mvn dependency:copy -Dartifact=org.jobrunr:jobrunr:<version>:jar:sources`):
`org/jobrunr/scheduling/cron/CronExpression.java`, `org/jobrunr/jobs/RecurringJob.java`
(`validateAndSetId`), `org/jobrunr/jobs/annotations/Recurring.java`,
`org/jobrunr/jobs/context/JobContext.java`, `org/jobrunr/scheduling/JobScheduler.java`.

- **Cron translation.** While Quartz is still on the test classpath, compute the next few fire times of
  every inventoried expression with `org.quartz.CronExpression.getNextValidTimeAfter` from a fixed
  instant and zone, and write them into a test as literals. The test asserts that
  `new org.jobrunr.scheduling.cron.CronExpression(translated).next(base, base, zone)` and the following
  runs give the same instants. It survives the removal of Quartz and catches the day-of-week numbering,
  `?`, the year field and `W`/`#`, which otherwise parse or fail without a hint. Assert the weekday,
  not only that parsing succeeded.
- **Recurring job ids.** Create a recurring job with every id your sanitiser can produce (the longest
  key, every special character in the source keys) on an `InMemoryStorageProvider`;
  `scheduleRecurrently` throws `IllegalArgumentException` on an invalid id.
- **Duplicate ids**, when the code relied on `checkExists` or `ObjectAlreadyExistsException`: create two
  jobs with the same deterministic id on an `InMemoryStorageProvider` and assert the second `create`
  returns the same `JobId` and the stored job is the first one (duplicates are skipped silently, there
  is nothing to catch).
- **Kotlin lambdas** (`stack-kotlin.md`): enqueue in the exact shape the code uses (captured loop
  variable, data class field, inherited method) against an `InMemoryStorageProvider` and read the job
  details back: class, method name and parameter values. An exception about the lambda or an empty
  parameter list means this Kotlin version is not analysed: use a `JobRequest`.
- **Serialisation round trip** of every argument class and `runStepOnce` result type (below).

## Rewriting the Quartz tests

- Unit tests that mocked `Scheduler` and captured `JobDetail` / `CronTrigger`: mock `JobScheduler` /
  `JobRequestScheduler` and capture the `JobRequest` or the id, cron and zone. A mocked `JobScheduler`
  cannot give you a lambda's arguments: for one-off jobs created from a controller or service use a
  **real** `JobScheduler` on an `InMemoryStorageProvider`
  (`storageProvider.setJobMapper(new JobMapper(new JacksonJsonMapper()))`; on Spring Boot 4 use
  `new Jackson3JsonMapper()` from `org.jobrunr.utils.mapper.jackson3`, the mapper the starter uses), then
  `storageProvider.getJobById(id)` and assert `ScheduledState.getScheduledAt()`,
  `getJobDetails().getJobParameterValues()`, `getJobName()`, `getLabels()`.
- Tests that called `execute(JobExecutionContext)` directly call the new method with the same
  assertions. A `@MockitoBean Scheduler` that only stopped jobs from running becomes
  `jobrunr.background-job-server.enabled=false` in that test's properties.
- Test fixtures: `org.jobrunr:jobrunr:<version>` with classifier `test-fixtures`, test scope
  (`JobRunrAssertions`, `JobTestBuilder`, `RecurringJobTestBuilder`, `MockThreadLocalJobContext`).
- Integration tests: in-memory store with a short poll, Spring `jobrunr.database.type=mem` +
  `jobrunr.background-job-server.poll-interval-in-seconds=1`; Quarkus see `stack-quarkus.md`. Inject
  `StorageProvider`, do not use the static `JobRunr` context.
- **Shared database across cached Spring contexts**: when several `@SpringBootTest` classes with
  different `@MockitoBean`s or properties share one Testcontainers database, Spring caches several
  contexts and each keeps its `BackgroundJobServer` polling the same tables: a job enqueued in test B is
  taken by test A's server and runs against A's mocks (the Quartz original showed the same stray runs).
  Either close contexts (`@DirtiesContext`), switch the server off in every context that does not test
  jobs, or give each context `mem` and keep **one** class on `sql` for the table creation. A value set
  in a shared `@DynamicPropertySource` beats `@TestPropertySource` on a subclass: route it through a
  placeholder (`registry.add("jobrunr.database.type") { "${test.jobrunr.database.type:mem}" }`).
  Even with `mem` per context, a job test that registers a fast cron keeps firing in the cached
  context after the test, against Mockito mocks that were reset (NPE plus retries in the surefire
  log, harmless to the result): delete that recurring job in `@AfterEach` or `@DirtiesContext`.
- Config file placement: `src/test/resources/config/application.yaml` is loaded **on top of** the main
  file; `src/test/resources/application.yaml` **replaces** it (if the project already has the latter,
  add the JobRunr block there). Disable the dashboard in tests, and search the tests for port 8000
  first (`@WireMockTest(httpPort = 8000)`, `server.port`).
- With the background server enabled in tests, fixtures that point at public URLs are called by real
  jobs: point them at the test stub.
- R2DBC apps on Testcontainers need a second JDBC container, see `stack-reactive.md`.
- **Asserting on the created job** (`testing` docs page): `import static org.jobrunr.JobRunrAssertions.assertThat;`
  then `assertThat(job).hasJobDetails(EmailService.class, "sendConfirmation", email)` on the job read
  back from the `StorageProvider`; `hasMetadata(key, value)` for metadata and step results. Disable
  the background server in these tests so the state you assert on is deterministic.
- **Serialisation round trip for every custom argument class** (and every `runStepOnce` result type,
  stored in the job metadata): a `JobParameterNotDeserializableException` otherwise shows up in
  production, not in the build.

  ```java
  var jobMapper = new JobMapper(new Jackson3JsonMapper());   // the mapper the app uses; JacksonJsonMapper on Spring Boot 3
  Job job = JobTestBuilder.aJob()
      .withJobDetails(JobDetailsTestBuilder.jobDetails()
          .withClassName(EmailService.class).withMethodName("sendWelcome")
          .withJobParameter(new User("jane@acme.com", "Jane")))
      .build();
  Job back = jobMapper.deserializeJob(jobMapper.serializeJob(job));
  assertThat(back).hasJobDetails(EmailService.class, "sendWelcome", new User("jane@acme.com", "Jane"));
  ```

  Keep the serialised JSON as a snapshot: a field added or renamed in the argument class then fails
  the test instead of the old nodes during a rolling deploy.
- **Jobs that take a `JobContext`**: never call methods on `JobContext.Null` in a test (NPE). Set a
  context up and pass it:

  ```java
  try (var ignored = new MockThreadLocalJobContext()) {
      MockThreadLocalJobContext.setUpJobContextForJob(JobTestBuilder.aJobInProgress().build());
      service.generateStatements(ThreadLocalJobContext.getJobContext());
  }
  ```

  `aJobInProgress()` can be given labels or a name when the method reads `getJobLabels()`; the
  try-with-resources clears the thread-local. `runStepOnce` works against that context.
- **`test-fixtures` is Java 17 bytecode** (class file version 61 in the 9.x releases checked). On a
  project that compiles with `--release 11` (Zeppelin) `testCompile` fails with `class file has wrong
  version 61.0, should be 55.0`. Fixture-free equivalents that compile on Java 8+:
  - a `Job` for a round-trip test: `Job job = new Job(new JobDetails(request), new EnqueuedState()); job.setJobName("x");`
    (the Gson `JobTypeAdapter` NPEs on a null `jobName`, and a `Job` without a state throws
    "A job should have at least one initial state" on serialisation);
  - a `JobContext` for a handler test: the constructor is `protected`, so
    `JobContext ctx = new JobContext(job) { };` (anonymous subclass) works from any package;
  - give the handler a `protected JobContext currentJobContext() { return ThreadLocalJobContext.getJobContext(); }`
    hook and override it in the test (`ThreadLocalJobContext.setJobContext` is package-private).
