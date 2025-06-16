## Context

CiviForm admins can add categories to programs from a pre-determined list of available categories. This is done when the admin is editing program details.  A category will only appear on the applicant home page in the list of program filters if an admin has tagged at least one program with that category.   

<img width="1375" alt="Screenshot 2025-06-13 at 3 44 45 PM" src="https://github.com/user-attachments/assets/96792f5f-3b64-4d63-8bc8-ad589b6c7bef" />

For example, when an admin selects "Healthcare" and "Education", these appear, along with categories from other programs, on the applicant home page as filter options:

<img width="867" alt="Screenshot 2025-06-13 at 3 42 34 PM" src="https://github.com/user-attachments/assets/d69867d3-b5c6-455c-83d6-e526cd63d273" />

In the future, we plan to make these admin configurable, but for now, we have a separate [categories](https://github.com/civiform/civiform/wiki/Database#publiccategories) table with the various categories we have pre-translated.

## Adding a new category

In order to add a new category:
1. Add the new category to the [categories section](https://github.com/civiform/civiform/blob/57b22157e4be52ea29ffe170e45d3101210e95ad/server/conf/i18n/messages#L975-L977) of the messages file. This will ensure the category gets sent out for translation.
2. Add a new "case" in the [CategoryTranslationFileParser](https://github.com/civiform/civiform/blob/57b22157e4be52ea29ffe170e45d3101210e95ad/server/app/controllers/dev/seeding/CategoryTranslationFileParser.java#L125) for the key you added in step 1. This ensures the category gets picked up by the category seeder.
3. Ensure the [AddCategoryAndTranslationsJob DurableJob](https://github.com/civiform/civiform/blob/772516429249e0aaef21e08929626c8be24e020c/server/app/modules/DurableJobModule.java#L187) is enabled, which will ensure any existing servers will add the new category on startup (runs [this job](https://github.com/civiform/civiform/blob/main/server/app/durablejobs/jobs/AddCategoryAndTranslationsJob.java#L24))
4. Once all translations are complete, the category is ready for use by governments and we can optionally choose to disable the startup job.