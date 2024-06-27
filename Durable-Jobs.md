# Durable Jobs

All existing durable jobs can be found in [`durablejobs/jobs`](https://github.com/civiform/civiform/tree/main/server/app/durablejobs/jobs)

Durable jobs should generally be used for jobs that need to be recurring, although they can also be used for one time data updates that are too complex for evolutions (eg. updates to complex jsonb objects like `block_definitions` on the `programs` table). For simpler one time data updates, consider using an [evolution](https://github.com/civiform/civiform/wiki/Database#writing-database-evolutions).

## Adding a new Durable Job

See https://github.com/civiform/civiform/pull/5956 as an example for how to create a new Durable Job. This PR shows all the different files that need to be modified/added for the job to work correctly.

### Job scheduling

We recommend scheduling jobs so that they won't run at the same time as other Durable Jobs. To do this, add a new `static final class` to [`RecurringJobExecutionTimeResolvers`](https://github.com/civiform/civiform/blob/256e6eccdd41ee48c2c4b5703a90d6753ac746f4/server/app/durablejobs/RecurringJobExecutionTimeResolvers.java#L4) that's different from other classes there. You can use those existing classes as examples for how to create a schedule that works for your job.

When creating your new Durable Job and adding it to `DurableJobModule`, use the new class you've defined in `RecurringJobExecutionTimeResolvers` for the time resolver.

## Removing a Durable Job

When removing a durable job, you must leave the job name listed in the `DurableJobName` enum to prevent an `IllegalArgumentException` being thrown. Move the job name below the line that says "Jobs below this line are deprecated" in `DurableJobName`. It is otherwise safe to remove all code related to running and scheduling the job. Make sure to remove the call to register the job from `DurableJobModule`. When the job runner finds a job in the db that does not have a corresponding job in the registry, it will delete the job from the db and no new jobs will be scheduled.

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