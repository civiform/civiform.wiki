## Table of contents

- [Types of i18n in CiviForm](#types-of-i18n-in-civiform)
- [Admin-generated strings](#admin-generated-strings)
- [Application strings](#application-strings)
  - [Adding new strings](#adding-new-strings)
  - [Changing existing strings](#changing-existing-strings)
  - [Removing localized strings](#removing-localized-strings)
  - [Using localized strings](#using-localized-strings)
  - [Translating strings](#translating-strings)
  - [Adding a new CiviForm supported language](#adding-a-new-civiform-supported-language)

## Types of i18n in CiviForm

CiviForm has two different types of strings, which have independent internationalization processes:

1. Admin-generated strings (e.g. program names, question text) - translations are managed by admins via the CiviForm UI
2. Application strings (e.g. buttons, page titles) - these are compiled into CiviForm itself and translations are managed in [Transifex](https://app.transifex.com/civiform/)

## Admin-generated strings

Admins are responsible for translating all content that they create. They configure translations in the CiviForm UI and they are saved in the CiviForm database. The [CiviForm documentation](https://docs.civiform.us/user-manual/civiform-admin-guide/manage-translations-for-programs-and-questions) provides detailed instructions.

## Application strings

Application strings include button text, page titles, and validation messages compiled into CiviForm. Note that only public-facing CiviForm surfaces are localized - admin surfaces are only presented in English.

CiviForm uses [Play framework i18n support](https://www.playframework.com/documentation/2.8.x/JavaI18N) to manage localization in code, and [Transifex](https://app.transifex.com/civiform/) to interface with translators.

### Adding new strings

To add a localized string:

1. Add the English string to [`messages`](https://github.com/civiform/civiform/blob/main/server/conf/i18n/messages). Include a comment above each line with extra context for the translators ([example](https://github.com/civiform/civiform/blob/ee16d08c04ab0e8b0c5bbaf9432718d5be4b164c/server/conf/i18n/messages#L34)).
2. Add the key from the messages file to [MessageKey.java](https://github.com/civiform/civiform/blob/main/server/app/services/MessageKey.java)
3. After merging your change, go to the [Transifex project](https://app.transifex.com/civiform/). Your source string should appear on the dashboard within a few minutes after merging your change. 
4. Find your string and click "Edit Context" to open the [edit popup](https://github.com/user-attachments/assets/4fd49214-8adb-4a87-b736-24fad4e47d7c). Add the context string under "String Instructions". The context string should be the same text you added as a comment above the string in the `messages` file.
5. If your string is not yet ready to be translated, type "locked" under "Tags" and hit enter to apply the locked tag.

Notes:

* Do not touch the other `messages.xx` files, such as `messages.tl`. Transifex will update these files automatically when translations are available. In the meantime, all languages will fall back to English strings.
* Single quotes/apostrophes in strings [must be escaped](https://www.playframework.com/documentation/2.8.x/JavaI18N#Notes-on-apostrophes) with a second single quote. For example, to produce `can't`, write `can''t` in the messages file.

### Transifex update reminder slack message
There is a github workflow that will notify you in the slack channel [#translations-notifs](https://civiform.slack.com/archives/C0ADUSNLBQ8) if you merge a PR that includes a change to the messages file. If you'd like to be included in these notifications, join the channel and make a PR to add your Github username and Slack member id to the [mapping in the workflow](https://github.com/civiform/civiform/blob/main/.github/workflows/translations_context_remider.yaml#L23). You can find your Slack member id in your profile here:

<img width="370" height="641" alt="Screenshot 2026-02-10 at 12 13 44 PM" src="https://github.com/user-attachments/assets/7e920c70-f8d8-4e57-a153-f8595692d793" />

Once that is added, make sure to join the slack channel [#translations-notifs](https://civiform.slack.com/archives/C0ADUSNLBQ8). Notifications will be posted in that channel.

### Changing existing strings

You should not change an existing string, because Transifex will overwrite the existing translations with the new English version. Instead:

1. Follow the instructions above for adding a new string, appending `.v2` to the name (`_V2` for the MessageKey name).
2. Wait for translations to be completed.
3. Update all usages from the old MessageKey to the new one, then follow the instructions below to remove the old string. You may also want to rename the new MessageKey to the old MessageKey to avoid unnecessary diffs.

### Changing existing keys

You should not change an existing key, because Transifex will overwrite the existing translations with the English version.

### Removing localized strings

To remove a localized string
1. Remove all usages.
2. Remove the string from `MessageKey.java` and the base `messages` file.
3. After merging your PR, wait for Transifex to generate a new PR that deletes the string from all the language files. Carefully review this PR before merging as it might contain changes other than the ones you made (eg. updating language files with recently added english strings or translations that recently came through). Make sure all changes are okay before merging.

### Using localized strings

You can use a localized string by calling `messages.at(MessageKey.YOUR_KEY_NAME.getKeyName())`.

You should not release un-translated content to users. You have two options to avoid this:

1. Submit your changes to `messages` and `MessageKey.java` in a pull request, then wait to submit any pull requests that use those strings until the translations are completed.
2. Guard all usages of the strings behind a [feature flag](Feature-Flags), and don't enable the flag until translations are completed.

### Translating strings

CiviForm's [Transifex project](https://app.transifex.com/civiform/) monitors the `messages` file for new strings and reflects changes in its UI. When a new string is added:

1. Transifex generates a pull request on the CiviForm source code to copy the default English string into all the other language files.  We don't actually want this (the localization framework already defaults to English when a translation is not available, and it's a big reason you can't edit an existing string) but we haven't found a way to disable it.
1. Exygy periodically sends source strings for translations. If your translations are urgent, ping an Exygy engineer to let them know.
1. Once translations come back, Transifex [automatically opens a pull request](https://github.com/civiform/civiform/issues?q=is%3Apr%20author%3Aapp%2Ftransifex-integration) and assigns it to civiform/developers to update CiviForm source code with the new translations. Once this pull request is merged, translation is complete.

Related notes:
* To get access to Transifex, ask an Exygy engineer to add you to the project as a Project Maintainer.
* You can [watch the project in Transifex](https://help.transifex.com/en/articles/6304539-notifications#h_eace884dbe) to get notified when there are new untranslated strings.
* If Transifex is not opening pull requests as expected, you can debug by initiating a manual sync on the [GitHub integration](https://github.apps.transifex.com/projects/o:civiform:p:civiform/civiform/civiform) page (navigate to Settings > Integrations > GitHub > Manage). You will need to connect your GitHub account the first time you access this page. Set the threshold percentage to 1% for a manual sync.

### Adding a new CiviForm supported language

To add support for a new language:

1. Look up the language code for the new language. We use Java's [Locale](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Locale.html) class, which uses the IANA Language Subtag Registry. You can search the [list of valid language subtags](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) to find the correct one (hint: look for "Type: language").
2. Add the language tag to list in [application.conf](https://github.com/civiform/civiform/blob/main/server/conf/application.conf) (under `play.i18n`). **IMPORTANT** - the first language code is considered the default for the application, so do not insert at the beginning. Instead, we keep the list ordered alphabetically by the English name of the language (ex: "Chinese" comes before "Korean", even though the language code for Chinese is "zh-TW").
3. Add a new messages file under [/conf/i18n](https://github.com/civiform/civiform/tree/main/server/conf/i18n) (see [messages.en-US](https://github.com/civiform/civiform/blob/main/server/conf/i18n/messages.en-US) for an example). Note that the file extension must match the language tag exactly. The file can be empty to start with. Merge it.
4. Add the language to the [Transifex project](https://app.transifex.com/civiform/). Wait for it to sync the default, English "translations" and approve the pull request that Transifex generates.

Need help? See [Play's i18n documentation](https://www.playframework.com/documentation/2.8.x/JavaI18N) for more guidance.