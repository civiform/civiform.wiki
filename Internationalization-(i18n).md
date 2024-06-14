## Table of contents

- [Types of i18n in CiviForm](#types-of-i18n-in-civiform)
- [Admin-generated strings](#admin-generated-strings)
- [Application strings](#application-strings)
  - [Adding new strings](#adding-new-strings)
  - [Changing existing strings](#changing-existing-strings)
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

Notes:

* Do not touch the other `messages.xx` files, such as `messages.tl`. Transifex will update these files automatically when translations are available. In the meantime, all languages will fall back to English strings.
* Single quotes/apostrophes in strings [must be escaped](https://www.playframework.com/documentation/2.8.x/JavaI18N#Notes-on-apostrophes) with a second single quote. For example, to produce `can't`, write `can''t` in the messages file.

### Changing existing strings

The current process does not handle updates to existing strings. Instead of changing a string in the `messages` file, add a new string with `v2` (or `v3`, etc.) appended to the end of the name. Then follow the workflow above for new strings.

### Using localized strings

You can use a localized string by calling `messages.at(MessageKey.YOUR_KEY_NAME.getKeyName())`.

You should not release un-translated content to users. You have two options to avoid this:

1. Submit your changes to `messages` and `MessageKey.java` in a pull request, then wait to submit any pull requests that use those strings until the translations are completed.
2. Guard all usages of the strings behind a [feature flag](Feature-Flags), and don't enable the flag until translations are completed.

### Translating strings

CiviForm's [Transifex project](https://app.transifex.com/civiform/) monitors the `messages` file for new strings. When a new string is added, it will show up in the Transifex UI and a translation can be entered for each supported language. You can [watch the project in Transifex](https://help.transifex.com/en/articles/6304539-notifications#h_eace884dbe) to get notified when there are new untranslated strings.

Note: If you don't have access to Transifex, ask an Organization Administrator (Nick Burgan is one) to add you to the project with a [role that makes sense for you](https://help.transifex.com/en/articles/6223416-understanding-user-roles).

Anybody with a Translator role or higher can add translations in Transifex. Once translations are submitted, mark them as "Reviewed" (we do not currently have extra review steps). Once they are marked as reviewed, Transifex will automatically open a pull request to update CiviForm source code with the translations.

If Transifex is not opening pull requests as expected, you can debug by initiating a manual sync on the [GitHub integration](https://github.apps.transifex.com/projects/o:civiform:p:civiform/civiform/civiform) page (navigate to Settings > Integrations > GitHub > Manage). You will need to connect your GitHub account the first time you access this page. Set the threshold percentage to 1% for a manual sync.

When Transifex opens a pull request, it will assign to civiform/developers for a round-robin reviewer. Once this pull request is submitted, translation is complete.

### Adding a new CiviForm supported language

To add support for a new language:

1. Look up the language code for the new language. We use Java's [Locale](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Locale.html) class, which uses the IANA Language Subtag Registry. You can search the [list of valid language subtags](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) to find the correct one (hint: look for "Type: language").
2. Add the language tag to list in [application.conf](https://github.com/civiform/civiform/blob/main/server/conf/application.conf) (under `play.i18n`). **IMPORTANT** - the first language code is considered the default for the application, so do not insert at the beginning. Instead, we keep the list ordered alphabetically by the English name of the language (ex: "Chinese" comes before "Korean", even though the language code for Chinese is "zh-TW").
3. Add a new messages file under [/conf/i18n](https://github.com/civiform/civiform/tree/main/server/conf/i18n) (see [messages.en-US](https://github.com/civiform/civiform/blob/main/server/conf/i18n/messages.en-US) for an example). Note that the file extension must match the language tag exactly. The file can be empty to start with. Merge it.
4. Add the language to the [Transifex project](https://app.transifex.com/civiform/). Wait for it to sync the default, English "translations" and approve the pull request that Transifex generates.

Need help? See [Play's i18n documentation](https://www.playframework.com/documentation/2.8.x/JavaI18N) for more guidance.