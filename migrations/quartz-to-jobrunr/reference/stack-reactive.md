# Reactive stacks: WebFlux, R2DBC, jobs that hand off and return

Verified on Spring Boot 3.5.10, WebFlux + R2DBC, in October 2026 (case: `case-cron-scheduler.md`).

## Storage when the app has no JDBC `DataSource`

JobRunr's SQL storage needs `javax.sql.DataSource`, and **Spring Boot will not create one next to
R2DBC**: `DataSourceAutoConfiguration` is `@ConditionalOnMissingBean(type = "io.r2dbc.spi.ConnectionFactory")`.
`spring-boot-starter-jdbc` plus `spring.datasource.url` alone end in
`required a bean of type 'org.jobrunr.storage.StorageProvider' that could not be found`.

Add `spring-boot-starter-jdbc`, the JDBC driver of the same database (`org.postgresql:postgresql` next
to `r2dbc-postgresql`), a separate JDBC URL property (the R2DBC URL cannot be reused) and declare the
pool yourself:

```java
@Configuration
@EnableConfigurationProperties(DataSourceProperties.class)
class JobRunrStorageConfiguration {
  @Bean
  @ConfigurationProperties("spring.datasource.hikari")
  @ConditionalOnProperty(prefix = "jobrunr.database", name = "type", havingValue = "sql", matchIfMissing = true)
  HikariDataSource jobRunrDataSource(DataSourceProperties properties) {
    return properties.initializeDataSourceBuilder().type(HikariDataSource.class).build();
  }
}
```

A small pool (`maximum-pool-size: 4`) is plenty for JobRunr's own traffic. With
`jobrunr.database.type=mem` the bean is skipped and no JDBC connection is opened. **Side effect to put
in the notes**: the `DataSource` switches on Spring Boot's JDBC auto-configuration: `JdbcTemplate`,
`JdbcClient`, Hikari metrics and a `DataSourceHealthIndicator`, so `/actuator/health` goes DOWN when
JobRunr's pool cannot connect. No second transaction manager (the JDBC one backs off to R2DBC's). Default to SQL when the app already has a database (failed runs, retries
and durations survive deploys), keep `mem` selectable.

Tests on Testcontainers: the `r2dbc:tc:` URL cannot be shared; `spring.datasource.url:
jdbc:tc:postgresql:<tag>:///<db>` starts a second container and needs
`org.testcontainers:testcontainers-jdbc` (test scope).

## Scheduling calls are blocking JDBC calls

Every `JobScheduler`, `JobRequestScheduler` and `StorageProvider` call does JDBC on the calling thread.
Quartz's `RAMJobStore` never blocked, so the calls sat in `doOnNext` of WebFlux / R2DBC pipelines. Wrap
them: `Mono.fromRunnable(() -> ...).subscribeOn(Schedulers.boundedElastic())` and chain with
`flatMap(t -> createJob(x).thenReturn(t))` instead of `doOnNext`, so errors (an invalid cron) still reach
the caller.

## Job bodies that hand off and return

JobRunr marks the job SUCCEEDED when the method returns. A Quartz `execute` that published to a sink,
subscribed a `Mono` or returned a future "succeeded" at once while the work ran elsewhere: in the
baseline, a slow endpoint on a short cron had several calls in flight for one `@DisallowConcurrentExecution` job. The
JobRunr job method must run the work to completion (`block(Duration)` with a timeout from the chain's
own time-outs plus a margin, `join()` on futures): the dashboard then shows the real process duration,
one call in flight, and ticks skipped while it runs.

Blocking is not enough when the chain converts errors into values (`onErrorReturn`, `onErrorResume`,
a non-2xx body stored as a result): carry a success flag out of the chain and throw after the side
effects you want on every attempt (history row, notification). Default the retries to 0 when the job
calls a user-defined endpoint (Quartz never re-called it) and make it a property. A side call with its
own delivery guarantees (Kafka producer retries, an outbox) can stay asynchronous; say so in the notes.

Check the duration: expand the "Job Processing Succeeded" entry on the job page (latency and process
duration) or read `processDuration` (seconds) from `/api/jobs?state=SUCCEEDED`. A `block()` timeout
surfaces as `IllegalStateException`, not as your pipeline's own exception; say so in the notes.
