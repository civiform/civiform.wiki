> [!NOTE]
> There is some work to be able to do this through the CiviForm Admin Page. We also have a command to [dump](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/aws/bin/dumpdb.py) and [restore](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/aws/bin/restoredb.py) the whole database. If you want to dump and restore only program and question data programmatically, let us know and we can update those scripts to do so.

We support on-demand deployment of the pgadmin web UI to temporarily access the CiviForm database, which is described [here](https://docs.civiform.us/it-manual/sre-playbook/production-database-access#running-the-access-script).

The pgadmin UI can be difficult to use in isolation, so we have enabled "execute" access on the pgadmin task, so the task could be accessed through the command line.

This is particularly helpful for seeding (or restoring) data into the database, as well as exporting (or dumping) data out of the database.

We can use these features for copying program and question data from an existing CiviForm instance to a clean staging or demo environment.

The following steps assume you have a deployed instance of CiviForm.

The [AWS migration](https://github.com/civiform/civiform/issues/7119) has some examples of the commands described below.

## Steps to export data

These are the steps to export data out of an existing CiviForm instance. The "dump" file that gets created in this step can be used for seeding another CiviForm instance in the steps below.

1. Follow the [steps](https://docs.civiform.us/it-manual/sre-playbook/production-database-access#access-the-database-for-emergency-repair) to access the database through pgadmin
2. In the pgadmin UI (URLs provided in terminal as result of step 1), right click on the postgres database and click backup:

   ![pgadmin_db_options](https://github.com/civiform/civiform/assets/86739416/b65a269d-cce8-45fa-ac70-00605d1237c3)
3. Click backup and go to the processes tab and click on the file icon. Make a note of the host, username, and file location shown to use for step 8


   ![pgadmin_upload](https://github.com/civiform/civiform/assets/86739416/59e4a3f5-34e1-4943-900d-29fcf73e8879)
4. Run the following command to get the task ID (or can be found in the AWS console):
   `aws ecs list-tasks --cluster {APP_NAME_PREFIX}-civiform --service-name {APP_NAME_PREFIX}-cf-pgadmin --region {REGION}`
5. Run the following command using the task ID from step 4:
   `aws ecs execute-command --cluster {APP_NAME_PREFIX}-civiform --task {TASK_ID} --container {APP_NAME_PREFIX}-cf-pgadmin --region {REGION} --interactive --command "/bin/sh"`
6. In exec mode (provided in step 5), run (with the host and username values from step 3):
   `/usr/local/pgsql-12/pg_dump --host "{HOST_PREFIX}.rds.amazonaws.com" --port "5432" --username "{DBADMIN_USERNAME}" --dbname "postgres" --no-privileges --no-owner -Fc -d postgres  -t programs -t questions -t versions -t versions_programs -t versions_questions > program_data_backup.dump`
7. Then, you can either:
    * Run the command in step 6 but store the file in pgadmin, so change the last part to `> /var/lib/pgadmin/storage/{USERNAME}/program_data.dump` and then go into pgadmin and download the file locally
    * Use this command to copy the data to your computer (with the correct cluster, task and container):
   `aws ecs execute-command --cluster {APP_NAME_PREFIX}-civiform --task {TASK_ID} --container {APP_NAME_PREFIX}-cf-pgadmin --region {REGION} --interactive --command "cp /program_data_backup.dump {FILE_LOCATION_FOR_SAVING}/program_data_backup.dump"`
Note: for this step, you may need to [install the Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) if you don't yet have it.

## Steps to seed data

These are the steps to seed data into a clean CiviForm instance. These steps assume you have a dump file provided or from the prior steps and this should only be done if you are okay removing all current program, question and applicant data.

1. Follow the [steps](https://docs.civiform.us/it-manual/sre-playbook/production-database-access#access-the-database-for-emergency-repair) to access the database through pgadmin
2. In the pgadmin UI (URLs provided in terminal as result of step 1), right click on the postgres database and click restore:

   ![pgadmin_db_options](https://github.com/civiform/civiform/assets/86739416/b65a269d-cce8-45fa-ac70-00605d1237c3)
3. Click the folder next to file name and in the top right, click upload and select the provided dump file from the computer file system

    ![pgadmin_upload](https://github.com/civiform/civiform/assets/86739416/6df5d483-169f-458f-8436-16fab59efde9)
4. Click restore and go to the processes tab and click on the file icon. Make a note of the host, username, and file location shown to use for step 8

    ![restore_info](https://github.com/civiform/civiform/assets/86739416/3759e358-e110-485d-927b-9b1a5491f840)
5. In the query tool of pgadmin, paste the following and execute it (NOTE: this should only be done if you are okay with wiping the database):
    ```
   -- NOTE: this clears the full database, so don't do this if you want to retain any data
   TRUNCATE TABLE files CASCADE;
   TRUNCATE TABLE applications CASCADE;
   TRUNCATE TABLE applicants CASCADE;
   TRUNCATE TABLE accounts CASCADE;
   TRUNCATE TABLE programs CASCADE;
   TRUNCATE TABLE questions;
   TRUNCATE TABLE versions CASCADE;
   TRUNCATE TABLE versions_programs CASCADE;
   TRUNCATE TABLE versions_questions CASCADE;
   TRUNCATE TABLE questions CASCADE;
   ```
6. Run the following command to get the task ID (or can be found in the AWS console): 
 `aws ecs list-tasks --cluster {APP_NAME_PREFIX}-civiform --service-name {APP_NAME_PREFIX}-cf-pgadmin --region {REGION}`
7. Run the following command using the task ID from step 6: 
 `aws ecs execute-command --cluster {APP_NAME_PREFIX}-civiform --task {TASK_ID} --container {APP_NAME_PREFIX}-cf-pgadmin --region {REGION} --interactive --command "/bin/sh"`
8. In exec mode (provided in step 7), run (with the host and username values from step 3): 
   `/usr/local/pgsql-12/pg_restore --host "{HOST_PREFIX}.rds.amazonaws.com" --port "5432" --username "{DBADMIN_USERNAME}" --dbname "postgres" --clean --no-privileges --no-owner -v -d postgres --region {REGION} --verbose "{FILE_LOCATION/}program_data.dump"`
9. Type in password provided in step 1 when prompted 
10. AWS instance will have the expected program and question data

