# Without a starter: Spring Boot 2, Spring Boot 1, plain Spring, no framework

Spring Boot 2 has **no OSS starter** in JobRunr 9.x (`jobrunr-spring-boot-2-starter` stopped at
8.0.0-beta.2; the docs call it unsupported; Pro still ships one). Do not upgrade Spring Boot inside the
migration; offer it as a separate PR. The 9.x core jar is compiled for Java 8 (class file 52).
Verified on Spring Boot 2.5.5 (case: `case-callicoder-email-scheduler.md`).

One `@Configuration` with the fluent API (`configuration/fluent` docs page):

```java
@Bean(destroyMethod = "shutdown")
public JobScheduler jobScheduler(DataSource dataSource, ApplicationContext ctx,
                                 @Value("${jobrunr.background-job-server.enabled:true}") boolean serverEnabled,
                                 @Value("${jobrunr.background-job-server.worker-count:8}") int workerCount,
                                 @Value("${jobrunr.jobs.default-number-of-retries:10}") int retries,
                                 @Value("${jobrunr.dashboard.enabled:true}") boolean dashboardEnabled,
                                 @Value("${jobrunr.dashboard.port:8000}") int dashboardPort) {
    return JobRunr.configure()
            .useJsonMapper(new JacksonJsonMapper())
            .useStorageProvider(SqlStorageProviderFactory.using(dataSource))
            .useJobActivator(ctx::getBean)
            .withJobFilter(new RetryFilter(retries))          // add your own filters here too
            .useBackgroundJobServerIf(serverEnabled,
                    usingStandardBackgroundJobServerConfiguration().andWorkerCount(workerCount))
            .useDashboardIf(dashboardEnabled, dashboardPort)
            .initialize()
            .getJobScheduler();
}
```

- Without a starter there are **no** `jobrunr.*` properties: the `@Value` bindings are the replacement
  (`threadPool.threadCount` becomes the worker count, `default-number-of-retries` becomes `RetryFilter`).
  Basic auth for the dashboard: `usingStandardDashboardConfiguration().andBasicAuthentication(user, pass)`.
- Switch server and dashboard off in `@SpringBootTest(properties = ...)`, otherwise every test JVM
  processes real jobs from the shared database and binds the dashboard port. Do not put that in
  `src/test/resources/application.properties`, it shadows the main file.
- `shutdown()` on the `JobScheduler` stops server, dashboard and storage cleanly.
- `JobActivator` is a functional interface, so `ctx::getBean` fits. Nothing scans `@Recurring` without
  a starter: register recurring jobs with `scheduleRecurrently` from `ApplicationReadyEvent`.
- Spring Boot 2's dependency management downgrades slf4j-api to 1.7.x and Jackson to 2.12.x; both
  work with JobRunr 9.x.
- Spring Boot 1.x needs JDK 8: if there is none, say so and stop the baseline at "builds".
- No framework at all (Dropwizard, Jakarta, CLI): same fluent block with `JobRunr.configure()`, a
  Jackson or Gson mapper, and your own activator.
