# Quartz cron to JobRunr cron

Verified against `org.jobrunr.scheduling.cron.CronExpression` in JobRunr 9.0.3 OSS (October 2026).
The translation test in `tests.md` re-proves every row on the version you use.

| Quartz | JobRunr OSS | Action |
|---|---|---|
| 6 or 7 fields: `sec min hour dom month dow [year]` | 5 fields (`min hour dom month dow`) or 6 (seconds first) | keep the seconds field, drop the year field |
| `?` in day-of-month or day-of-week | **rejected**: `invalid day field: "?"` | replace with `*` |
| Year field (7th) | **rejected**: "should have 6 fields ... or 5 fields" | drop it when `*`; a concrete year has no equivalent: end the recurring job yourself |
| Day-of-week numbers `1-7` = `SUN-SAT` | `0-6` = `SUN-SAT`, `7` rejected | **subtract 1 from every number** in the dow field (single values, ranges, lists, step start). This one is silent: Quartz `2-6` (Mon to Fri) parses fine in JobRunr and means Tue to Sat |
| Day-of-week names `MON-FRI`, `SUN` | same, case-insensitive | keep |
| Month names `JAN-DEC`, numbers `1-12` | same | keep |
| `0/15`, `*/15`, lists, ranges | same | keep |
| `L` in day-of-month (last day) | parsed by the OSS parser in the versions checked; the docs list `L` under JobRunr Pro "Advanced CRON expressions" | verify on your version with the test, do not promise it |
| `6L` in day-of-week (last Friday, Quartz numbering) | parsed as `nL` with JobRunr numbering | translate the number too: Quartz `6L` becomes `5L` |
| `W`, `LW`, `L-3` in day-of-month | **rejected** (`invalid day field: "15w"`) | JobRunr Pro advanced cron supports `W`; in OSS check the date inside the job |
| `#` in day-of-week (`6#3`) | **rejected** | JobRunr Pro advanced cron supports `#`; in OSS check inside the job |
| Both dom and dow restricted | Quartz forbids it (one must be `?`); JobRunr uses OR like Unix cron | only matters for hand-written expressions |
| Every second (`* * * * * ?`) | recurring jobs need at least 5 s, and should be longer than the poll interval (15 s default) | flag as a behaviour change |

Time zones: Quartz uses `java.util.TimeZone.getTimeZone(id)`, which accepts three-letter ids like
`EST` and silently falls back to GMT for unknown ids. `ZoneId.of("EST")` throws
`Unknown time-zone ID`. Use `TimeZone.getTimeZone(id).toZoneId()` to keep Quartz behaviour, or
`ZoneId.of(id, ZoneId.SHORT_IDS)` and decide what an unknown id should do.

## Translate in place

Translate every literal expression where it lives (Java constants, `@Scheduled`-style attributes,
`application.yml`, `quartz.properties`) and list the before and after per job in the notes, including
the silent day-of-week shift. The translation test in `tests.md` pins the next fire times.

## Expressions that arrive at runtime

Expressions read from database rows, API input or another repository's config cannot be translated
once. Ask the user which they want:

- **translate at the boundary** with a translator class in the project (below), so the people who
  write the expressions keep Quartz syntax;
- **migrate the stored data** once and validate new input as JobRunr cron;
- **change the input format** to JobRunr cron, with the API documentation.

The translator, when the user chooses it (unit test it with the table above):

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public final class QuartzCron {

    private static final Pattern DAY_OF_WEEK_NUMBER = Pattern.compile("(?<![/#\\d])([1-7])(?!\\d)");

    private QuartzCron() {
    }

    public static String toJobRunr(String quartzExpression) {
        String[] fields = quartzExpression.trim().split("\\s+");
        if (fields.length < 6 || fields.length > 7) {
            throw new IllegalArgumentException("Expected a Quartz cron expression with 6 or 7 fields: " + quartzExpression);
        }
        if (fields.length == 7 && !fields[6].equals("*") && !fields[6].equals("?")) {
            throw new IllegalArgumentException("The Quartz year field is not supported: " + quartzExpression);
        }

        String dayOfMonth = fields[3].equals("?") ? "*" : fields[3];
        String dayOfWeek = fields[5].equals("?") ? "*" : shiftDayOfWeekNumbers(fields[5]);

        if (dayOfMonth.toUpperCase().contains("W") || dayOfWeek.contains("#")) {
            throw new IllegalArgumentException("'W' and '#' are not supported: " + quartzExpression);
        }

        return String.join(" ", fields[0], fields[1], fields[2], dayOfMonth, fields[4], dayOfWeek);
    }

    private static String shiftDayOfWeekNumbers(String field) {
        Matcher matcher = DAY_OF_WEEK_NUMBER.matcher(field);
        StringBuilder result = new StringBuilder();
        while (matcher.find()) {
            matcher.appendReplacement(result, String.valueOf(Integer.parseInt(matcher.group(1)) - 1));
        }
        matcher.appendTail(result);
        return result.toString();
    }
}
```

The look-behind keeps step sizes (`1/2`: only the `1` shifts) and `#n` occurrence numbers intact;
`6L` becomes `5L`. For user-supplied expressions validate at the API with JobRunr's own parser after
translating: `new CronExpression(translated)` throws `InvalidCronExpressionException` (a
`RuntimeException`, not an `IllegalArgumentException`), and `durationBetweenSchedules()` under 5 s is
refused by the storage at `createRecurrently` (`validateRecurringJobInterval`), so reject it up front.
Details in `dynamic-schedules.md`.
