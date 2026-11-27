# Kotlin projects

JobRunr supports **Kotlin 2.2 or higher** (the docs: the last two Kotlin versions). A project on an
older Kotlin upgrades first, as its own step the user agrees to. Verified on Spring Boot 3 (case:
`case-rate-boss.md`).

- The core analyses Kotlin lambdas without the support module (`KotlinJobDetailsFinder`, Kotlin
  metadata 1.4 and newer): `jobScheduler.enqueue<MyService> { it.grab(code, exponent) }` worked with
  values captured from a loop variable and a data class, inside an overridden method of an abstract
  base class, and through `aJob().withJobLambda<MyService> { ... }`.
- **Prove it once on the project's Kotlin version** with the Kotlin lambda test in `tests.md`,
  in the shape the code will really use (captured values, not literals), and let a
  `BackgroundJobServer` execute the jobs on SQL storage. If the analyser rejects a lambda, use a
  `data class` `JobRequest` + `JobRequestHandler` and check the request round-trips through JobRunr's
  Jackson mapper (`jackson-module-kotlin` on the classpath; `storageProvider.getJobById` after `enqueue`).
- Add `org.jobrunr:jobrunr-kotlin-support` **only** when job parameters need kotlinx-serialization or
  you use Koin. The versioned `jobrunr-kotlin-X.Y-support` artifacts stopped at 8.4.2.
- `QuartzJobBean` subclasses in Kotlin that reach services through
  `context.scheduler.context["applicationContext"]` become ordinary `@Component` beans with constructor
  injection; the `getApplicationContext()` extension and `SchedulerContext` key disappear.
- Builds: `mvn clean verify`. A deleted `QuartzConfig.kt` leaves `target/classes/.../QuartzConfig.class`
  behind and a build without `clean` fails Spring context loading with
  `NoClassDefFoundError: org/springframework/scheduling/quartz/SchedulerFactoryBean`.
