## Context

CiviForm admins can add categories to programs from a pre-determined list of available categories. This is done when the admin is editing program details.  A category will only appear on the applicant home page in the list of program filters if an admin has tagged at least one program with that category.   

<img width="1375" alt="Screenshot 2025-06-13 at 3 44 45 PM" src="https://github.com/user-attachments/assets/96792f5f-3b64-4d63-8bc8-ad589b6c7bef" />

For example, when an admin selects "Healthcare" and "Education", these appear, along with categories from other programs, on the applicant home page as filter options:

<img width="867" alt="Screenshot 2025-06-13 at 3 42 34 PM" src="https://github.com/user-attachments/assets/d69867d3-b5c6-455c-83d6-e526cd63d273" />

In the future, we plan to make these admin configurable, but for now, we have a separate [categories](https://github.com/civiform/civiform/wiki/Database#publiccategories) table with the various categories we have pre-translated.

## Adding a new category

Adding a new category will happen in two parts, ~1 week apart (depending on translation timeline).

### Step 1: Submit new category for Translation
1. Add the new category to the [categories section](https://github.com/civiform/civiform/blob/57b22157e4be52ea29ffe170e45d3101210e95ad/server/conf/i18n/messages#L975-L977) of the messages file. This will ensure the category gets sent out for translation.
2. Wait for translations to come back (~1 week), patch PR and update tests (Example [PR](https://github.com/civiform/civiform/pull/11265/files))
     * You can check the status by following [transifex-integration[bot]](https://github.com/civiform/civiform/commits?author=transifex-integration%5Bbot%5D)'s commits
     * Tests, like those in [DatabaseSeedTaskTest](https://github.com/civiform/civiform/blob/ec557668409192f2afd751b711ca7e7c4eaf5ea3/server/test/services/seeding/DatabaseSeedTaskTest.java#L76), will fail if the translations are not complete. 
     * There should be an INFO message on server startup noting that the category is not being seeded since it is missing translations.
### Step 2: Ensure new category is added after translations are added
1. Ensure the [AddCategoryAndTranslationsJob DurableJob](https://github.com/civiform/civiform/blob/772516429249e0aaef21e08929626c8be24e020c/server/app/modules/DurableJobModule.java#L187) is enabled, which will ensure any existing servers will add the new category on startup (runs [this job](https://github.com/civiform/civiform/blob/main/server/app/durablejobs/jobs/AddCategoryAndTranslationsJob.java#L24))
2. Ensure the INFO message does not show for the category on server start and that the category is available in the UI.

Once the above steps are complete, the categories should be ready to use by the governments.