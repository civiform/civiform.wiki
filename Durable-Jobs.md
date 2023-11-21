# Durable Jobs

All existing durable jobs can be found in [`durablejobs/jobs`](https://github.com/civiform/civiform/tree/main/server/app/durablejobs/jobs)

## Testing a Durable Job during development

Durable jobs are scheduled when the server starts. To test a durable job in the course of development, use the following steps to schedule it to run immediately on server start:

1. In `RecurringJobExecutionTimeResolvers` Add "Immediately" as a `RecurringJobExecutionTimeResolver`:
```
public static final class Immediately implements RecurringJobExecutionTimeResolver {
    @Override
    public Instant resolveExecutionTime(Clock clock) {
      return LocalDateTime.now(clock)
          .toInstant(ZoneId.systemDefault().getRules().getOffset(Instant.now()));
    }
  }
```
Note: you will need to import `java.time.LocalDateTime`

2. In `DurableJobModule.java`, pass in `new RecurringJobExecutionTimeResolvers.Immediately()` as the `RecurringJobExecutionTimeResolver` when registering your job.
3. Run `bin/run-dev` and your job should run within 30 seconds of server start.