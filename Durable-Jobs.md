## General

All existing durable jobs can be found in [`durablejobs/jobs`](https://github.com/civiform/civiform/tree/main/server/app/durablejobs/jobs)

Durable jobs should generally be used for jobs that need to be recurring, although they can also be used for one time data updates that are too complex for evolutions (eg. updates to complex jsonb objects like `block_definitions` on the `programs` table). For simpler one time data updates, consider using an [evolution](https://github.com/civiform/civiform/wiki/Database#writing-database-evolutions).  If you need to use a one-time job, it will need to be a startup job.  There is no ability to create a job that only runs once after startup.
The RUN_ONCE and RUN_ON_EACH_STARTUP types are only processed as the application starts.

## Adding a new Durable Job

See https://github.com/civiform/civiform/pull/5956 as an example for how to create a new Durable Job. This PR shows all the different files that need to be modified/added for the job to work correctly.  See https://github.com/civiform/civiform/pull/12329 and https://github.com/civiform/civiform/pull/12365 for an example of how to create a one-time startup job.

### Naming new jobs

> [!IMPORTANT]
> When adding a new job to the [DurableJobName](https://github.com/civiform/civiform/blob/main/server/app/durablejobs/DurableJobName.java) enum make sure to suffix the name with an ISO 8601 calendar date (`YYYYMMDD`). This is done in order to prevent a new job from using the same name as a job that may have been removed. Just use the date when adding the new enum. It does not need to correspond to a release or merge date; it just needs to add a uniqueness factor.
>
> #### Examples:
>
> `NEW_JOB_NAME` Don't do this :no_entry: <br />
> `NEW_JOB_NAME_20241201` Do this :heavy_check_mark: 

 
### Job scheduling

We recommend scheduling jobs so that they won't run at the same time as other Durable Jobs. To do this, add a new `static final class` to [`RecurringJobExecutionTimeResolvers`](https://github.com/civiform/civiform/blob/256e6eccdd41ee48c2c4b5703a90d6753ac746f4/server/app/durablejobs/RecurringJobExecutionTimeResolvers.java#L4) that's different from other classes there. You can use those existing classes as examples for how to create a schedule that works for your job.

When creating your new Durable Job and adding it to `DurableJobModule`, use the new class you've defined in `RecurringJobExecutionTimeResolvers` for the time resolver.

### Tips

- To build in rollback in the event of an error, make your job transactional.  
- For easier troubleshooting, include logging.  
- For better performance, consider batching.  

See the one-time job example above for all of these. 

## Startup Jobs

Recurring background jobs are **preferred** in nearly all cases. However, sometimes a specific change needs to be done during the startup phase of the application. One example is if a jsonb column needs to have properties renamed or replaced with a new type, but is also too complex to change in an evolution. Changes like this can't easily be done as a background job because the java data model may be incompatible at startup with the stored data.

Startup Jobs will only be run on a single node/task if a deployment has multiple. If a Startup job requires that no nodes/tasks are running when it executes, then each deployment needs to be worked with directly to manage this before the job is released.  This is not protected against or provided for by the Durable Jobs system.   

> [!CAUTION]
> Great care should be taken with Startup Jobs. 
> - Ensure they are well tested and as fault tolerant as possible.
> - Try to only operate on records that need changing.
> - Be very mindful of the run time with a large amount of data. This will block the application from starting.

### Startup Job Types

- RUN_ONCE: Runs a job once, at application startup, prior to the site being accessible to users.
- RUN_ON_EACH_STARTUP: Runs a job once, each time the application is started, prior to the site being accessible to users.


## Removing a Durable Job

It is safe to remove all code related to running and scheduling a job. Make sure to remove the call to register the job from [`DurableJobModule`](https://github.com/civiform/civiform/blob/main/server/app/modules/DurableJobModule.java) and to remove the entry in the [`DurableJobName`](https://github.com/civiform/civiform/blob/main/server/app/durablejobs/DurableJobName.java) enum. When the job runner finds a job in the db that does not have a corresponding job in the registry, it will delete the job from the db and no new jobs will be scheduled.

## Testing a Durable Job during development

You can trigger runs of your durable job via the dev UI at `/dev/seed`. Select your job from the drop down and click "Run job".

<img width="575" alt="image" src="https://github.com/user-attachments/assets/6666ddbe-5c28-48f0-a2f3-aef5d60befc7" />

