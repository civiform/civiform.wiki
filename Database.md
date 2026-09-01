
- [Database Tables](#database-tables)
  - [public.accounts](#publicaccounts)
  - [public.api_keys](#publicapi_keys)
  - [public.applicants](#publicapplicants)
  - [public.application_events](#publicapplication_events)
  - [public.application_statuses](#publicapplication_statuses)
  - [public.applications](#publicapplications)
  - [public.civiform_setttings](#publicciviform_setttings)
  - [public.files](#publicfiles)
  - [public.geo_json_data](#publicgeo_json_data)
  - [public.persisted_durable_jobs](#publicpersisted_durable_jobs)
  - [public.play_evolutions and public.play_evolutions_lock](#publicplay_evolutions-and-publicplay_evolutions_lock)
  - [public.programs](#publicprograms)
  - [public.questions](#publicquestions)
  - [public.ti_organizations](#publicti_organizations)
  - [public.versions](#publicversions)
  - [public.versions_programs](#publicversions_programs)
  - [public.versions_questions](#publicversions_questions)
  - [public.categories](#publiccategories)
  - [public.programs_categories](#publicprograms_categories)
- [Writing database evolutions](#writing-database-evolutions)
- [Durable jobs for data updates](#durable-jobs-for-data-updates)
- [SQL Cookbook](#sql-cookbook)
  - [Question revision lifecycle stages](#question-revision-lifecycle-stages)
  - [Program revision lifecycle stages](#program-revision-lifecycle-stages)
  - [Full text for question translation](#full-text-for-question-translation)
  - [Full text for program translation](#full-text-for-program-translation)
- [Editing a previously deployed Evolution](#editing-a-previously-deployed-evolution)
- [Database GUI](#database-gui)



# Database Tables

```mermaid
erDiagram
    ACCOUNTS }|--o{ APPLICANTS : ""
    ACCOUNTS ||--o{ TI_ORGANIZATIONS : ""
    ACCOUNTS
    APPLICANTS ||--|{ APPLICATIONS : ""
    PROGRAMS ||--o{ APPLICATIONS : ""
    APPLICATION_STATUSES ||--|{ PROGRAMS : ""
    VERSIONS_PROGRAMS ||--|{ VERSIONS : ""
    VERSIONS_PROGRAMS ||--|{ PROGRAMS : ""
    VERSIONS_QUESTIONS ||--|{ VERSIONS : ""
    VERSIONS_QUESTIONS ||--|{ QUESTIONS : ""
    PROGRAMS_CATEGORIES ||--|{ CATEGORIES : ""
    PROGRAMS_CATEGORIES ||--|{ PROGRAMS : ""
```
See [this link](https://www.databasestar.com/entity-relationship-diagram/) for information on what Entity Relationship Diagrams mean.

See [PostgreSQL documentation](https://www.postgresql.org/docs/16/datatype.html#DATATYPE-TABLE) for information about column data types. `varchar` is `character varying`, `timestamp` is `timestamp without time zone`.

## public.accounts
[AccountModel](https://github.com/civiform/civiform/blob/main/server/app/models/AccountModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| email\_address         | varchar.  |          | UNIQUE      | Account email address, either from the login provider or from TI client creation |
| member\_of\_group\_id  | bigint    |          | FOREIGN KEY | To ti\_organizations, indicates account is a Trusted Intermediary |
| managed\_by\_group\_id | bigint    |          | FOREIGN KEY | To ti\_organizations, indicates account is a client of a Trusted Intermediary |
| admin\_of              | varchar   |          |             | Specified programs the account is an administrator of ("Program Admin") |
| global\_admin          | boolean   |          |             | Global system administrator ("CiviForm Admin")      |
| authority\_id          | varchar   |          | UNIQUE      | ID that uniquely identifies the user of the Account, from login provider |
| id\_tokens             | jsonb     |          |             | A map of session ids to digitally-signed tokens that convey a profile in an authentication response. |
| ti\_note               | varchar   |          |             | A note about a client added by a Trusted Intermediary |
| last\_activity\_time   | timestamp |          |             | Tracts the last time the account was active.  This includes create/update/submit an application, update statuses  or notes  on an application and add ti notes on account. |

<details><summary>Indexes</summary>

* `accounts_pkey` PRIMARY KEY, btree (id)
* `idx_admin_of` gin (admin_of)

</details>

## public.api_keys
[ApiKeyModel](https://github.com/civiform/civiform/blob/main/server/app/models/ApiKeyModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| name                   | varchar   | not null |             | Human readable name of the ApiKey.                  |
| create_time            | timestamp | not null |             | Timestamp of when the the ApiKey was created.       |
| update_time            | timestamp | not null |             | Timestamp of when the the ApiKey was last modified. |
| created_by             | varchar   | not null |             | The authorityId of the account that created the ApiKey. |
| retired_time           | timestamp |          |             | The time when the ApiKey was retired or empty if it is not retired. |
| retired_by             | varchar   |          |             | The authority ID of the account that retired the ApiKey or empty if it is not retired. |
| key_id                 | varchar   | not null | UNIQUE      | Identifier for the ApiKey. Paired with the password, comprises the credentials for using the ApiKey. |
| salted_key_secret      | varchar   | not null | UNIQUE      | Salted key secret (a.k.a. password) of the ApiKey. Created by signing the password with the API secret using the SHA-HMAC-256 algorithm. |
| subnet                 | varchar   | not null |             | An allowlist of IPv4 addresses that are permitted to authenticate with this ApiKey. Specified using CIDR notation: https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing. This attribute is a CSV, with multiple CIDR blocks separated by commas. |
| expiration             | timestamp | not null |             | Timestamp of when the ApiKey is no longer valid.   |
| call_count             | bigint    | not null |             | The number of requests that have been attempted using this API key. |
| last_call_ip_address   | varchar   |          |             | The client IPv4 address of the last request to successfully auth with the ApiKey. Empty if the ApiKey has never been used. |
| grants                 | jsonb     | not null |             | Permissions granted to this ApiKey by the admin.   |

<details><summary>Indexes</summary>

* `api_keys_pkey` PRIMARY KEY, btree (id)
* `api_key_ids` UNIQUE, btree (key_id)

</details>

## public.applicants
[ApplicantModel](https://github.com/civiform/civiform/blob/main/server/app/models/ApplicantModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| preferred\_locale      | varchar   |          |             | Applicant selected default locale |
| object                 | jsonb     | not null |             | Map of questions to applicant answers. Used to hydrate the ApplicantData object. |
| account\_id            | bigint    |          | FOREIGN KEY | To accounts. There is a 1:1 mapping of accounts to applicants. |
| when\_created          | timestamp |          |             | Date applicant record was created |
| first_name             | varchar   |          |             | Applicant first name. Set when an applicant answers a name question marked as "Primary Applicant Info" or when a TI enters a client's name. |
| middle_name            | varchar   |          |             | Applicant middle name. Set when an applicant answers a name question marked as "Primary Applicant Info" or when a TI enters a client's name.|
| last_name              | varchar   |          |             | Applicant last name. Set when an applicant answers a name question marked as "Primary Applicant Info" or when a TI enters a client's name. |
| email_address          | varchar   |          |             | Applicant email address. Set when an applicant answers an email question marked as "Primary Applicant Info" or when a TI enters a client's email. |
| country_code           | varchar   |          |             | Country code for applicant phone number. Set when an applicant answers a phone question marked as "Primary Applicant Info" or when a TI enters a client's phone number. |
| phone_number           | varchar   |          |             | Applicant phone number. Set when an applicant answers a phone question marked as "Primary Applicant Info" or when a TI enters a client's phone number. |
| date_of_birth          | date      |          |             | Applicant date of birth. Set when an applicant answers a date question marked as "Primary Applicant Info" or when a TI enters a client's date of birth. |

<details><summary>Indexes</summary>

* `applicants_pkey` PRIMARY KEY, btree (id)
* `index_date_of_birth` btree (date_of_birth)
* `index_email_address` gin_trgm_ops (email_address)
* `index_first_name` gin_trgm_ops (first_name)
* `index_middle_name` gin_trgm_ops (middle_name)
* `index_last_name` gin_trgm_ops (last_name)
* `index_phone_number` gin_trgm_ops (phone_number)
* `index_country_code` gin (country_code)

</details>
<details><summary>Sample JSON of the <code>object</code> column</summary>

For more information view the [backend data model page](../system-design/backend-data-model.md)

```json
{
  "applicant": {
    "Address_mailing": {
      "street": "1600 Amphitheatre Pkwy",
      "address line 2": "",
      "city": "Mountain View",
      "state": "CA",
      "zip": "11111"
    },
    "Vehicles_in_household": [
      {
        "entity name": "Daily commuter",
        "license_plate_number": {
          "text": "ABA1056"
        }
      },
      {
        "entity name": "Pickup truck",
        "license_plate_number": {
          "text": "VCS5234"
        }
      }
    ]
  }
}
```

</details>

## public.application_events
[ApplicationEventModel](https://github.com/civiform/civiform/blob/main/server/app/models/ApplicationEventModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| application\_id        | bigint    |          | FOREIGN KEY | To applications. The application the event applies to. |
| creator\_id            | bigint    |          | FOREIGN KEY | To accounts. The account that generated the event.  |
| event\_type            | varchar   | not null |             | While this is a varchar, it ends up being either a 0 or 1 based on [this enum](https://github.com/civiform/civiform/blob/14d4399f1be2ce3b40cb8bb6f0f66cf3faf90610/server/app/services/application/ApplicationEventDetails.java#L68-L73), which is also captured in the details. |
| details                | jsonb     | not null |             | Details about the event.                            |
| create\_time           | timestamp | not null |             |The time the event was created.                      |

This table operates on database triggers for processing application status changes. See [this evolution](https://github.com/civiform/civiform/blob/main/server/conf/evolutions/default/44.sql) for details on how the triggers work.

<details><summary>Indexes</summary>

* `application_events_pkey` PRIMARY KEY, btree (id)
* `index_application_events_by_application` btree (application_id)
* `index_application_events_by_creator` btree (creator_id)

</details>

<details>
<summary>Details JSON blob</summary>

```json
{
  "event_type": "STATUS_CHANGE",
  "status_event": {
    "email_sent": true,
    "status_text": "text of the status"
  }
}
```

```json
{
  "event_type": "NOTE_CHANGE",
  "note_event": {
    "note": "this is a note about the application"
  }
}
```

</details>

## public.application_statuses
[ApplicationStatusesModel](https://github.com/civiform/civiform/blob/main/server/app/models/ApplicationStatusesModel.java)

| Column                             | Type      | Nullable | Properties  | Description                                         |
| ---------------------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                                 | bigint    | not null | PRIMARY KEY |                                                     |
| program\_name                      | varchar   | not null |             | The program name that these statuses apply to. Should be identical to the "name" column for an entry in the programs table. |
| status_definitions                 | jsonb     | not null |             | Statuses defined for the program to be applied to applications. Note that this column is being migrated from the application\_statuses table in order to decouple statuses from program revisions. |
| status_definitions_lifecycle_stage | varchar   | not null |             | Whether the statuses defined in this row for the given program are the currently "active" set of statuses, or "obsolete". |      
| create\_time                       | timestamp |          |             | Date when this version of the statuses was created  |

<details><summary>Indexes</summary>

* `application_statuses_pkey` PRIMARY KEY, btree (id)

</details>

<details>

<summary>Sample JSON of the <code>status_definitions</code> column</summary>

```json
{
  "statuses": [
    {
      "status": "Pending",
      "defaultStatus": true,
      "status_localized": {
        "isRequired": true,
        "translations": {
          "en_US": "Pending",
          "es_US": "Pendiente"
        }
      },
      "email_body_localized": {
        "isRequired": true,
        "translations": {
          "en_US": "This application is pending",
          "es_US": "Esta solicitud está pendiente"
        }
      }
    }
  ]
}
```

</details>

## public.applications
[ApplicationModel](https://github.com/civiform/civiform/blob/main/server/app/models/ApplicationModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| applicant\_id          | bigint    |          | FOREIGN KEY | To applicants table                                 |
| program\_id            | bigint    |          | FOREIGN KEY | To programs table                                   |
| object                 | jsonb     | not null |             | A copy of the object from the applicants table for the applicant at the time of application submission, containing answers to all questions the applicant has answered. |
| lifecycle\_stage       | varchar   |          |             | Status of the application (draft or active)         |
| submit\_time           | timestamp |          |             | Date application record was submitted               |
| submitter\_email       | varchar   |          |             | Email of the TI who submitted the application. This is null if the applicant submitted themselves. |
| create\_time           | timestamp |          |             | Date application record was created                 |
| preferred\_locale      | varchar   |          |             | Applicant selected default locale                   |
| latest\_status         | varchar   |          |             | The status currently applied to the application. This column is updated by database triggers from the application\_events table. |
| latest\_note           | varchar   |          |             | The note currently added to the application. This column is updated using database update statements at the ApplicationEventRepository. |
| status\_last\_modified\_time           | timestamp |          |             | The time when the status was last updated or set. This column is updated using database update statements at the ApplicationEventRepository. |
| submission\_duration   | interval  |          |             | Calculated as (submit\_time - create\_time). See [this](https://github.com/civiform/civiform/blob/14d4399f1be2ce3b40cb8bb6f0f66cf3faf90610/server/conf/evolutions/default/50.sql#L5) |
| is\_admin              | boolean   |          |             | Indicates if the application belongs to an admin, used as part of the program preview features. See [this](https://github.com/civiform/civiform/pull/5135) for more details. |
| original_applicant_id  | bigint    |          |             | After an account merge, indicates the original applicant ID that submitted the applications.
<details><summary>Indexes</summary>

* `applications_pkey` PRIMARY KEY, btree (id)
* `index_applications_by_submit_time` btree (submit_time)
* `index_applications_by_submit_time_and_id` btree (submit_time DESC, id DESC)

</details>
<details>

<summary>Sample JSON of the <code>object</code> column</summary>

For more information view the [backend data model page](../system-design/backend-data-model.md)

```json
{
  "applicant": {
    "Address_mailing": {
      "street": "1600 Amphitheatre Pkwy",
      "address line 2": "",
      "city": "Mountain View",
      "state": "CA",
      "zip": "11111"
    },
    "Vehicles_in_household": [
      {
        "entity name": "Daily commuter",
        "license_plate_number": {
          "text": "ABA1056"
        }
      },
      {
        "entity name": "Pickup truck",
        "license_plate_number": {
          "text": "VCS5234"
        }
      }
    ]
  }
}
```

</details>

## public.civiform_setttings
[SettingsGroupModel](https://github.com/civiform/civiform/blob/main/server/app/models/SettingsGroupModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| settings               | jsonb     | not null |             | JSON blob with ADMIN\_WRITEABLE settings            |
| create\_time           | timestamp | not null |             | The date this version of the settings was created   |
| created\_by            | varchar   | not null |             | What created the settings. Currently always "system", or "test" for unit tests. |

<details><summary>Indexes</summary>

* `civiform_settings_pkey` PRIMARY KEY, btree (id)
* `civiform_settings_create_time` UNIQUE, btree (create_time) 

</details>

<details><summary>Triggers</summary>

* Sends a notification on the `settings_update` channel any time the table is written to (including `DELETE` and `TRUNCATE` statements)

</details>

## public.files
[StoredFileModel](https://github.com/civiform/civiform/blob/main/server/app/models/StoredFileModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| name                   | varchar   |          |             | [Name of the file](https://github.com/civiform/civiform/blob/main/server/app/services/cloud/ApplicantFileNameFormatter.java) as stored in the file bucket. The name contains info about the applicant which is used as an acl. |
| original_file_name     | varchar   |          |             | Used primarily for Azure since files are stored as UUIDs. See [this](https://github.com/civiform/civiform/commit/e08dfcc97d9b0f630a21e8bdcced840426702f22) |
| acls                   | jsonb     |          |             | Set which admins for a particular program, and applicants have access to this file. See [this](https://github.com/civiform/civiform/blob/main/server/app/auth/StoredFileAcls.java) |

<details><summary>Indexes</summary>

* `files_pkey` PRIMARY KEY, btree (id)
* `index_file_names` UNIQUE, btree (name)
* `index_file_name_prefix_pattern` UNIQUE, btree (name varchar_pattern_ops)

</details>

## public.geo_json_data
[GeoJsonDataModel](https://github.com/civiform/civiform/blob/main/server/app/models/GeoJsonDataModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| endpoint               | varchar   |          |             | URL to the external dataset API (e.g. Mapbox API endpoint) |
| geo_json               | jsonb     |          |             | GeoJSON FeatureCollection containing features array and possibleKeys for location data mapping |
| create_time            | timestamp |          |             | Date the GeoJSON data was first created/uploaded |
| confirm_time           | timestamp |          |             | Date the GeoJSON data was last confirmed/updated |

<details><summary>Sample JSON of the <code>geo_json</code> column</summary>

```
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": "seattle-central-library",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.3321, 47.6062]
      },
      "properties": {
        "name": "Seattle Central Library",
        "address": "1000 4th Ave, Seattle, WA 98104",
        "type": "library",
        "hours": "Mon-Thu: 10am-8pm, Fri-Sat: 10am-6pm, Sun: 12pm-6pm",
        "phone": "(206) 386-4636",
        "website": "https://spl.org",
        "requiresDirectEnrollment": "false"
      }
    },
    {
      "type": "Feature",
      "id": "international-district-community-center",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.3233, 47.5979]
      },
      "properties": {
        "name": "International District Community Center",
        "address": "719 8th Ave S, Seattle, WA 98104",
        "type": "community_center",
        "hours": "Mon-Fri: 8am-6pm",
        "phone": "(206) 233-0042",
        "website": "https://idcommunity.org",
        "requiresDirectEnrollment": "false"
      }
    },
    {
      "type": "Feature",
      "id": "capitol-hill-health-center",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.3207, 47.6205]
      },
      "properties": {
        "name": "Capitol Hill Health Center",
        "address": "1200 12th Ave S, Seattle, WA 98144",
        "type": "health_center",
        "hours": "Mon-Fri: 7am-7pm, Sat: 8am-4pm",
        "phone": "(206) 296-4600",
        "website": "https://kingcounty.gov/depts/health",
        "requiresDirectEnrollment": "false"
      }
    },
    {
      "type": "Feature",
      "id": "ballard-community-center",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.3817, 47.6677]
      },
      "properties": {
        "name": "Ballard Community Center",
        "address": "6020 28th Ave NW, Seattle, WA 98107",
        "type": "community_center",
        "hours": "Mon-Fri: 9am-9pm, Sat-Sun: 10am-6pm",
        "phone": "(206) 684-4093",
        "website": "https://seattle.gov/parks",
        "requiresDirectEnrollment": "false"
      }
    },
    {
      "type": "Feature",
      "id": "university-branch-library",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.315, 47.6606]
      },
      "properties": {
        "name": "University Branch Library",
        "address": "5009 Roosevelt Way NE, Seattle, WA 98105",
        "type": "library",
        "hours": "Tue-Wed: 10am-8pm, Thu-Fri: 12pm-6pm, Sat: 10am-6pm",
        "phone": "(206) 684-4063",
        "website": "https://spl.org/locations/university-branch",
        "requiresDirectEnrollment": "true"
      }
    },
    {
      "type": "Feature",
      "id": "rainier-beach-pool",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.2619, 47.5223]
      },
      "properties": {
        "name": "Rainier Beach Pool",
        "address": "8825 Rainier Ave S, Seattle, WA 98118",
        "type": "recreation_center",
        "hours": "Mon-Fri: 6am-9pm, Sat-Sun: 8am-6pm",
        "phone": "(206) 386-1944",
        "website": "https://seattle.gov/parks/aquatics",
        "requiresDirectEnrollment": "false"
      }
    },
    {
      "type": "Feature",
      "id": "magnolia-community-center",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.3985, 47.6417]
      },
      "properties": {
        "name": "Magnolia Community Center",
        "address": "2550 34th Ave W, Seattle, WA 98199",
        "type": "community_center",
        "hours": "Mon-Fri: 9am-9pm, Sat: 9am-5pm",
        "phone": "(206) 386-4235",
        "website": "https://seattle.gov/parks",
        "requiresDirectEnrollment": "true"
      }
    }
  ]
}
```
</details>

## public.persisted_durable_jobs
[PersistedDurableJobModel](https://github.com/civiform/civiform/blob/main/server/app/models/PersistedDurableJobModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| job_name               | varchar   | not null | Name of the job as defined [here](https://github.com/civiform/civiform/blob/fbca62c159a187ecc16468e7bc58d557d41607ac/server/app/durablejobs/DurableJobName.java#L11) |
| execution_time         | timestamp | not null |             | The next scheduled time for the job to run.         |
| success_time           | timestamp |          |             | The time when the job run succeeded.                |
| create_time            | timestamp | not null |             | When this scheduled job entry was created.          |
| remaining_attempts     | smallint  | not null |             | How many more times we will try rerunning a failed job before giving up. |
| error_message          | varchar   |          |             | Error message that was logged when the job failed.  |

<details><summary>Indexes</summary>

* `persisted_durable_jobs_pkey` PRIMARY KEY, btree (id)
* `index_persisted_durable_jobs_by_execution_time` btree (execution_time)
* `index_persisted_durable_jobs_by_success_time` btree (success_time)

</details>

## public.play_evolutions and public.play_evolutions_lock

Internal tables used by the Play Framework for applying and recording database evolutions. Should not be modified by application code.

## public.programs
[ProgramModel](https://github.com/civiform/civiform/blob/main/server/app/models/ProgramModel.java)

| Column                                 | Type      | Nullable | Properties  | Description                                         |
| -------------------------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                                     | bigint    | not null | PRIMARY KEY |                                                     |
| name                                   | varchar   |          |             | Name of the program, unique per program, but not in the database. Different versions of the same program are linked by their immutable name. |
| description                            | varchar   |          |             | Private note about the program viewable only to admins.                          |
| block\_definitions                     | jsonb     | not null |             | Screens are defined here along with linking questions to screens |
| slug                                   | varchar   |          |             | Used when creating a permalink to the new application of a program. A URL-safe version of the name. |
| localized\_name                        | jsonb     |          |             | Translated versions of the program name             |
| localized\_description                 | jsonb     |          |             | Translated versions of the program description      |
| external\_link                         | varchar   |          |             | URL to a resource outside of the application        |
| display\_mode                          | varchar   | not null |             | Determines the visibility of the program to different users. See the [DisplayMode enum](https://github.com/civiform/civiform/blob/main/server/app/models/DisplayMode.java) |
| create\_time                           | timestamp |          |             | Date this program revision was created              |
| last\_modified\_time                   | timestamp |          |             | Last time this program was modified (when in draft state) |
| program\_type                          | varchar   |          |             | Denotes if it is a standard program or a common intake form. See [ProgramType](https://github.com/civiform/civiform/blob/main/server/app/services/program/ProgramType.java) |
| eligibility\_is\_gating                | boolean   |          |             | If true, eligibility conditions should gate application submission for this program. If false, ineligible applications will still be allowed to be submitted. |
| localized\_confirmation\_message       | jsonb     |          |             | Used to display a custom message on the application confirmation screen after an applicant submits an application |
| acls                                   | jsonb     |          |             | In the Program Details screen, when the program visibility is set to "Visible to selected trusted intermediaries only", this contains the list of IDs of the TI organizations allowed to view this program. |
| localized\_summary\_image\_description | jsonb     |          |             | A localized description of the summary image used for the program, used as alt text on the image. |
| summary\_image\_file\_key              | varchar   |          |             | A key used to fetch the program's summary image from cloud storage |
| localized\_short\_description          | jsonb     | not null |             | Translated versions of a short program description (< 100 characters) |
| application\_steps                     | jsonb     | not null |             | Overall steps an applicant should be aware of when applying to a program |
| bridge\_definitions                    | jsonb     | not null |             | Program specific API Bridge settings  |
| login\_only                            | boolean   | not null |             | If true, this program is avaliable only to logged in applicants. If false, it will be available to both guest and logged in applicants. |
| uses\_scoring                          | boolean   | not null |             | If true, the program applies answer-option scores to submitted applications.  |

<details><summary>Indexes</summary>

* `programs_pkey` PRIMARY KEY, btree (id)

</details>

<details>

<summary>Sample JSON of the <code>block_definitions</code> column</summary>

```json
[
  {
    "id": 1,
    "name": "Screen 1",
    "repeaterId": null,
    "description": "Screen 1 Description",
    "hidePredicate": null,
    "optionalPredicate": null,
    "questionDefinitions": [
      {
        "id": 1,
        "optional": false,
        "addressCorrectionEnabled": false
      },
      {
        "id": 2,
        "optional": false,
        "addressCorrectionEnabled": false
      }
    ]
  },
  {
    "id": 2,
    "name": "Screen 2",
    "repeaterId": null,
    "description": "Screen 2 Description",
    "hidePredicate": null,
    "optionalPredicate": null,
    "questionDefinitions": [
      {
        "id": 3,
        "optional": false
      }
    ]
  },
  {
    "id": 3,
    "name": "Screen 3",
    "repeaterId": null,
    "description": "Screen 3 Description",
    "hidePredicate": {
      "action": "SHOW_BLOCK",
      "rootNode": {
        "node": {
          "type": "leaf",
          "value": {
            "type": "LIST_OF_STRINGS",
            "value": "[\"0\"]"
          },
          "scalar": "SELECTION",
          "operator": "IN",
          "questionId": 4
        }
      }
    },
    "optionalPredicate": null,
    "questionDefinitions": [
      {
        "id": 5,
        "optional": false
      }
    ]
  },
  {
    "id": 4,
    "name": "Screen 4",
    "repeaterId": 3,
    "description": "Screen 4 Description",
    "hidePredicate": null,
    "optionalPredicate": null,
    "questionDefinitions": [
      {
        "id": 6,
        "optional": false
      },
      {
        "id": 7,
        "optional": false
      }
    ]
  }
]
```

</details>

<details>

<summary>Sample JSON of the <code>localized_name</code>, <code>localized_description</code>, <code>localized_confirmation_message</code>, and <code>localized_summary_image_description</code> columns</summary>

```json
{
  "isRequired": true,
  "translations": {
    "en_US": "English Text",
    "es_US": "Spanish Text"
  }
}
```

</details>

<details>

<summary>Sample JSON of the <code>acls</code> column</summary>

```json
{
  "tiProgramViewAcls": [1,2]
}
```

</details>

## public.questions
[QuestionModel](https://github.com/civiform/civiform/blob/main/server/app/models/QuestionModel.java)

| Column                       | Type      | Nullable | Properties  | Description                                         |
| ---------------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                           | bigint    | not null | PRIMARY KEY |                                                     |
| name                         | varchar   |          |             | Immutable name of the question                      |
| description                  | varchar   |          |             | Description of the question                         |
| question\_type               | varchar   |          |             | Type of question. Corresponds to the [QuestionType enum](https://github.com/civiform/civiform/blob/main/server/app/services/question/types/QuestionType.java) |
| validation\_predicates       | jsonb     |          |             | Configuration for question validation requirements  |
| enumerator\_id               | bigint    |          |             | The question id of an ENUMERATOR question\_type. It signifies that this questions is part of the enumerator and repeats for each entry. |
| question\_options            | jsonb     |          |             | The list of valid options for questions that have pre-defined answers (e.g. CHECKBOX, DROPDOWN) |
| question\_text               | jsonb     |          |             | Text of the question presented to the applicant in their preferred language |
| question\_help\_text         | jsonb     |          |             | Help text of the question presented to the applicant in their preferred language |
| enumerator\_entity\_type     | jsonb     |          |             | Text of the thing we are enumerating presented to the applicant in their preferred language |
| question\_tags               | varchar\[] |          |             | An array of [QuestionTags](https://github.com/civiform/civiform/blob/main/server/app/models/QuestionTag.java), denoting things such as whether the question answer should be marked as demographic information, or if the question is a Primary Applicant Info question. |
| create\_time                 | timestamp |          |             | Date this revision of the question was created 
| concurrency_token            | UUID.     | not null | DEFAULT gen_random_uuid() | A unique concurrency_token that should be changed with every revision of a draft, to prevent concurrent updates.
| display_mode                 | varchar(32) | not null |           | Denotes the display mode of the question (e.g. visible or hidden)
| question_settings                 | jsonb |     |           | Additional configuration settings specific to the question type
| image_file_key                 | varchar |  |           | Public S3 file location for image in question
| localized_image_description                 | jsonb |     |           | Alt-text to support image in question 

For information on versioning questions and programs see the [data versioning model page.](../system-design/data-versioning-model.md)

<details><summary>Indexes</summary>

* `questions_pkey` PRIMARY KEY, btree (id)
* `idx_question_tags` gin (question_tags)
* `questions_by_name` btree (name)

</details>

<details><summary>Sample JSON of the <code>question_settings</code> column</summary>

```
[
  {
    "settingKey": "name",
    "settingValue": null,
    "settingTypeString": "LOCATION_NAME_GEO_JSON_KEY",
    "localizedSettingText": null,
    "localizedSettingDisplayName": null
  },
  {
    "settingKey": "address",
    "settingValue": null,
    "settingTypeString": "LOCATION_ADDRESS_GEO_JSON_KEY",
    "localizedSettingText": null,
    "localizedSettingDisplayName": null
  },
  {
    "settingKey": "url",
    "settingValue": null,
    "settingTypeString": "LOCATION_DETAILS_URL_GEO_JSON_KEY",
    "localizedSettingText": null,
    "localizedSettingDisplayName": null
  }
]
</details>


<details>

<summary>Sample JSON of the <code>validation_predicates</code> column</summary>

**Question Type: `ADDRESS`**

```json
{
    "type": "address",
    "disallowPoBox": false
}
```

**Question Type: `CHECKBOX`, `DROPDOWN`, & `RADIO_BUTTON`**

```json
{
    "type": "multioption",
    "maxChoicesAllowed": 2,
    "minChoicesRequired": 1
}
```

**Question Type: `ID` & `TEXT`**

```json
{
    "type": "text",
    "maxLength": 9,
    "minLength": 5
}
```

**Question Type: `NUMBER`**

```json
{
    "type": "number",
    "max": 200,
    "min": 1
}
```

</details>

<details>

<summary>Sample JSON of the <code>question_options</code> column</summary>

```json
[
  {
    "id": 0,
    "displayOrder": 0,
    "localizedOptionText": {
      "isRequired": true,
      "translations": {
        "en_US": "English text",
        "es_US": "Spanish text"
      }
    }
  }
]
```

</details>

<details>

<summary>Sample JSON of the <code>question_text</code>, <code>question_help_text</code>, and <code>enumerator_entity_type</code> columns</summary>

```json
{
  "isRequired": true,
  "translations": {
    "en_US": "English text",
    "es_US": "Spanish text"
  }
}
```

</details>

## public.ti\_organizations
[TrustedIntermediaryGroupModel](https://github.com/civiform/civiform/blob/main/server/app/models/TrustedIntermediaryGroupModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| name                   | varchar   | not null |             | Name of the organization                            |
| description            | varchar   |          |             | Description of the organization                     |

<details><summary>Indexes</summary>

* `ti_organizations_pkey` PRIMARY KEY, btree (id)

</details>

## public.versions
[VersionModel](https://github.com/civiform/civiform/blob/main/server/app/models/VersionModel.java)

| Column                      | Type      | Nullable | Properties  | Description                                         |
| --------------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                          | bigint    | not null | PRIMARY KEY |                                                     |
| lifecycle\_stage            | varchar   | not null |             | Defines which versions are active, draft, or obsolete. Corresponds to the [LifecycleStage enum](https://github.com/civiform/civiform/blob/main/server/app/models/LifecycleStage.java) |
| submit\_time                | timestamp |          |             | Date when last saved                                |
| tombstoned\_question\_names | varchar\[]|          |             | When a question is marked as "archived" in a draft, it shows up in this                                                  |
| tombstoned\_program\_names  | varchar\[]|          |             | In the future, if we support archiving programs, this will be used. Currently unused. |

For information on versioning `questions` and `programs` see the [data versioning model page](../system-design/data-versioning-model.md).

<details><summary>Indexes</summary>

* `versions_pkey` PRIMARY KEY, btree (id)

</details>

## public.versions\_programs

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| programs\_id           | bigint    | not null |             | !!! No actual foreign key reference in db. Foreign key to `programs` table |
| versions\_id           | bigint    | not null |             | !!! No actual foreign key reference in db. Foreign key to `versions` table |

<details><summary>Indexes</summary>

* `versions_programs_pkey` PRIMARY KEY, btree (id)

</details>

## public.versions\_questions

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| questions\_id          | bigint    | not null |             | !!! No actual foreign key reference in db. Foreign key to `questions` table |
| versions\_id           | bigint    | not null |             | !!! No actual foreign key reference in db. Foreign key to `versions` table  |

<details><summary>Indexes</summary>

* `versions_questions_pkey` PRIMARY KEY, btree (id)

</details>

## public.categories
[CategoryModel](https://github.com/civiform/civiform/blob/main/server/app/models/CategoryModel.java)

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| id                     | bigint    | not null | PRIMARY KEY |                                                     |
| localized_name         | jsonb     | not null |             | Translations of the category name                   |
| create_time            | timestamp | not null |             | Timestamp of when the the category was created.     |
| last_modified_time     | timestamp |          |             | Timestamp of when the the category was last modified. |
| lifecycle_stage        | varchar   | not null |             | Defines which categories are active or obsolete.    |

<details><summary>Indexes</summary>

* `categories_pkey` PRIMARY KEY, btree (id)

</details>
<details>

<summary>Sample JSON of the <code>localized_name</code> column</summary>

```json
{
  "isRequired": true,
  "translations": {
    "am": "ኢኮኖሚያዊ",
    "ko": "경제",
    "lo": "ເສດຖະກິດ",
    "so": "Dhaqaale",
    "tl": "Pang-ekonomiya",
    "vi": "Kinh tế",
    "en_US": "Economic",
    "es_US": "Economía",
    "zh_TW": "經濟"
  }
}
```

</details>

## public.programs_categories

| Column                 | Type      | Nullable | Properties  | Description                                         |
| ---------------------- | --------- | -------- | ----------- | --------------------------------------------------- |
| programs_id            | bigint    | not null |             | !!! No actual foreign key reference in db. Foreign key to the programs table.                  |
| categories_id          | bigint    | not null |             | !!! No actual foreign key reference in db. Foreign key to the categories table.                |

<details><summary>Indexes</summary>

* `programs_categories_pkey` PRIMARY KEY, btree (programs_id, categories_id)

</details>


# Writing database evolutions

Be very careful when writing a new database evolution! Once it goes out in a release, if it needs fixes, it's pretty hard to untangle. Evolutions should generally be considered immutable, and should only be changed in the most dire of circumstances, such as it being likely to break new deployments in the future. We should avoid one-way destructive evolutions, and always have a way of reversing the destructive actions in the downs.

Evolutions should really just be for changing the structure of the database and not the data itself. When updating data, a Durable Job is preferred. 

Ensure creation/removal of resources is guarded by `IF NOT EXISTS` and `IF EXISTS`. This allows manual fixes to happen without preventing the evolution from being applied.

When possible, do not go back and change a previously released evolution. Try to create a new evolution that fixes the problem. If this is not possible, an existing evolution can be changed, but be aware that the `Downs` section will be run before the new version of the evolution `Ups` is applied. If this involves destructively removing data, make sure this isn't going to remove critical user data. Also, most production environments will not allow destructive downs by default, and will require turning on the `DATABASE_APPLY_DESTRUCTIVE_CHANGES` flag temporarily in order to apply the new revision of the evolution.

# Durable jobs for data updates

Durable jobs allow updates to data to occur either on startup or as a recurring background job, but we expect data migrations to be done through a [startup job](https://github.com/civiform/civiform/blob/926681daa09a8854b59d846883a260fd990c1cdc/server/app/durablejobs/StartupJobScheduler.java#L36). For any data changes via durable jobs, we should thoroughly test the change and include a rollback plan (which would likely involve adding a rollback job to the PR - see example [here](https://github.com/civiform/civiform/pull/8390)). We also shouldn't do a migration and delete data in one go to avoid data loss. 

# SQL Cookbook

These can be executed locally through `bin/dev-psql`

## Question revision lifecycle stages

Shows question revisions and their lifecycle. The `distinct` usages will hide all other obsolete revisions of which there can be many.

```
SELECT distinct questions.id AS  question_id, questions.name, versions.lifecycle_stage
FROM questions
LEFT JOIN versions_questions ON (questions.id = versions_questions.questions_id)
LEFT JOIN versions ON versions.id = versions_questions.versions_id 
ORDER BY questions.name, questions.id desc;
```

Sample output:

```
question_id |        name         | lifecycle_stage 
-------------+---------------------+-----------------
           2 | Income Verification | draft
           1 | Income Verification | active
           1 | Income Verification | obsolete
           5 | test enum           | draft
           3 | test enum           | active
           3 | test enum           | obsolete
```

## Program revision lifecycle stages

Similar to above but excludes obsolete as there can be many over time.

```
SELECT DISTINCT programs.id, programs.name, programs.create_time, versions.lifecycle_stage
FROM programs
LEFT JOIN versions_programs ON (programs.id = versions_programs.programs_id)
LEFT JOIN versions on versions.id = versions_programs.versions_id
WHERE lifecycle_stage != 'obsolete'
ORDER BY name, id desc;
```

Sample output:

```
 id |     name     |       create_time       | lifecycle_stage 
----+--------------+-------------------------+-----------------
  7 | test program | 2022-04-26 14:25:27.125 | active
  8 | v37 program  | 2022-04-26 14:38:35.596 | draft
  6 | v37 program  | 2022-04-25 15:18:19.592 | active
```

## Full text for question translation

```
SELECT
 q.name,
 q.description,
 q.question_type,
 q.question_text->'translations'->>'en_US' AS question_text,
 q.question_help_text->'translations'->>'en_US' AS question_help_text,
 q.enumerator_entity_type->'translations'->>'en_US' AS enumerator_entity_type,
 (
    SELECT STRING_AGG(qo->'localizedOptionText'->'translations'->>'en_US', '; ')
    FROM jsonb_array_elements(q.question_options) qo
 ) AS question_options,
 q.last_modified_time
FROM versions v
LEFT JOIN versions_questions vq ON v.id = vq.versions_id
LEFT JOIN questions q ON vq.questions_id = q.id
WHERE v.lifecycle_stage = 'active';
```

This includes some fields that give information about the question, like the name, description and type, and the other fields are the english text for translation. Repeated fields will be in one cell and separated by a semi-colon. Note: this outputs all the text, so it shouldn't be used to find only text that hasn't been translated. 

## Full text for program translation

```
SELECT
 p.name,
 p.description,
 p.display_mode,
 p.last_modified_time,
  (
    SELECT STRING_AGG(qo->'localizedName'->'translations'->>'en_US', '; ')
    FROM jsonb_array_elements(p.block_definitions) qo
 ) AS block_names,
  (
    SELECT STRING_AGG(qo->'localizedDescription'->'translations'->>'en_US', '; ')
    FROM jsonb_array_elements(p.block_definitions) qo
 ) AS block_descriptions,
 p.localized_name->'translations'->>'en_US' AS localized_name,
 p.localized_description->'translations'->>'en_US' AS localized_description,
 p.localized_summary_image_description->'translations'->>'en_US' AS localized_summary_image_description
FROM versions v
LEFT JOIN versions_programs vp ON v.id = vp.versions_id
LEFT JOIN programs p ON vp.programs_id = p.id
WHERE v.lifecycle_stage = 'active';
```
This includes some fields that give information about the program, like the name, description, display mode and last modified time, and the other fields are the english text for translation. Repeated fields will be in one cell and separated by a semi-colon. Note: this outputs all the text, so it shouldn't be used to find only text that hasn't been translated. 

# Editing a previously deployed Evolution
Go to the cluster page.

![](https://imgur.com/LRZRkrJ.jpg)

Go to the service page.

![](https://imgur.com/iqPxg6q.jpg)

Click the Task Definition.

![](https://imgur.com/HeIxj8A.jpg)

Click container definition.

![](https://imgur.com/pz8pgiH.jpg)

Under environment variabels...

![](https://imgur.com/3SZFNwv.jpg)

Add this (`DATABASE_APPLY_DESTRUCTIVE_CHANGES`: `true):
![](https://imgur.com/P8H1KxR.jpg)

Back to the cluster page, click update service:
![](https://imgur.com/VBu6UgA.jpg)

And configure like so, selecting your new task definition and ticking "force new deployment":
![](https://imgur.com/oGCMenV.jpg)

# Database GUI

We use [pgAdmin](https://www.pgadmin.org/) as a tool to visualize the database and view database logs.  
When working locally, run `bin/dev-pgadmin` and then go to "http://localhost:8012/browser/".  The dev DB password is "example". 

If you get an error when running `bin/dev-pgadmin` that `/tmp/servers.json: Is a directory`, run `sudo rmdir /tmp/servers.json`

Note: if you're changing any program or question data through pgadmin or psql, you'll have to clear the cache in [DevTools](https://staging-aws.civiform.dev/dev/seed) to see the change reflected.
