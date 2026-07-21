Feature flags control a feature or behavior dynamically at runtime. They are ADMIN_WRITEABLE or ADMIN_READABLE configuration variables that are built on top of the [configuration variable](https://github.com/civiform/civiform/wiki/Server-configuration-variables) system and add:

* The ability for admins to override at runtime
* The ability to set the flag in unit tests
* The ability to set the flag in browser tests (only ADMIN_WRITEABLE)

Currently only boolean flags are supported.

## Use cases

Feature flags should be used for:

* Features that can't be completed in a single pull request
* Features that need additional testing before being rolled out to production across all civic entities
* Features that will be indefinitely config-controlled (for example `ALLOW_CIVIFORM_ADMIN_ACCESS_PROGRAMS` determines whether CiviForm admins are also program admins).

Caveats: Feature flags are optional if you are creating a feature on a new page that is not accessible via the current UI. Engineers may also use their best judgement about if a feature flag should not be required in a given situation, but the TDD author and reviewer should come to a consensus in this case.

## Creating a feature flag

1. Create a Github issue using the [Feature Flag template](https://github.com/civiform/civiform/issues/new?template=feature_flag.md) to track the lifecycle of your flag.
2. Add the flag to the `"Experimental"` section of [env-var-docs.json](https://github.com/civiform/civiform/blob/main/server/conf/env-var-docs.json).
   * The name should end in `_ENABLED`, e.g. `MY_FEATURE_ENABLED`. If your flag is removing a feature, it should be named following the pattern `REMOVE_FEATURE_ENABLED`. Don't use `DISABLED` in the flag name as this can cause confusion with the various override mechanisms.
   * Set `mode` to `ADMIN_WRITEABLE` or `ADMIN_READABLE` depending on whether you want admins to be able to change the value on the admin settings page within CiviForm. `ADMIN_WRITEABLE` is more commonly used.
   * Set `description` to a short explanation of the feature. If the feature is not ready for production use, prefix the description with `(NOT FOR PRODUCTION USE)`.
   * Set `type` to `bool`.
3. Run `bin/generate-settings-manifest` or `bin/fmt` to regenerate `SettingsManifest.java`, which will create a `getMyFeatureEnabled` method.
4. Add your feature flag at the bottom of [feature-flags.conf](https://github.com/civiform/civiform/blob/main/server/conf/helper/feature-flags.conf):

   ```conf
   # My feature
   my_feature_enabled = false
   my_feature_enabled = ${?MY_FEATURE_ENABLED}
   ```

5. Submit a pull request with the above changes, and include release notes that explain the purpose of the feature flag. Link the pull request to the lifecycle tracking GitHub issue. The feature flag should be created in an individual PR, separate from any implementation.

## Using a feature flag in code

Wherever you want to use the flag to control your code:

1. Inject `SettingsManifest`.
2. Pass down the `play.mvc.Http.Request` from the originating Controller.
3. Call `SettingsManifest.getMyFeatureEnabled(request)` to get the boolean flag state.

## Overriding a feature flag

Initially, the feature flag will take the `false` value you set in `feature-flags.conf` above across all environments. You'll want to enable the feature flag to test your new feature as you implement it.

### Settings page

In any CiviForm environment, you can set an ADMIN_WRITEABLE feature flag from the settings page within the CiviForm admin site. Click on the gear icon in the top right to go to `/admin/settings` (e.g. <http://localhost:9000/admin/settings> when running locally) and find your feature flag to toggle its value.

### Overrides API

In non-prod environments (`CIVIFORM_MODE` set to `dev` or `staging`), you can visit one of these URLs (relative to the CiviForm instance domain) to set a feature flag:

* `/dev/feature/feature_flag_name/enable`
* `/dev/feature/feature_flag_name/disable`

### Unit tests

When writing unit tests, you should cover cases with the flag both on and off. The mechanism to set the flag depends on the code under test:

* If your code under test uses `SettingsManifest`, mock it and the return value for your flag:

  ```java
  SettingsManifest settingsManifest = Mockito.mock(SettingsManifest.class);
  when(settingsManifest.getMyFeatureEnabled()).thenReturn(true);
  ```

* If your code under test uses a `Request`, add the flag and its value as a CiviForm setting:

  ```java
  Request request = fakeRequestBuilder().addCiviFormSetting("MY_FEATURE_ENABLED", "true").build();
  ```

### Browser tests

To set the state of an ADMIN_WRITEABLE flag in a browser test, call one of two utility functions in [support/index.ts](https://github.com/civiform/civiform/blob/main/browser-test/src/support/index.ts):

* `disableFeatureFlag(page, flagName)`
* `enableFeatureFlag(page, flagName)`

These functions call the override API described above to set the feature flag state in the CiviForm instance.

When writing browser tests, copy an existing test, keeping the same setup, screenshots, etc. Put that copy behind the feature flag and include the new functionality. Once we remove the flag, we can replace the old test with the new.

### Environments

The feature flag can be overridden at the config level for specific environments.

* In `application.dev.conf` for local/dev environments (e.g. `bin/run-dev`)
* In `application.dev-browser-tests.conf` for browser tests (prefer to override per test)
* In `application.test.conf` for unit tests (prefer to override per test)
* In `aws_staging_civiform_config.sh` and similar scripts within [civiform-staging-deploy](https://github.com/civiform/civiform-staging-deploy/tree/main) for CiviForm staging and demo environments that have `export ALLOW_ADMIN_WRITEABLE=true` set, which allows feature flags to be overridden.

## Releasing your feature

Releasing your feature takes 3 distinct steps with a month waiting period in between each: releasing your feature for testing, deprecating your feature flag, and removing your feature flag.

Keep the feature flag [tracking sheet](https://docs.google.com/spreadsheets/d/1QYGrfpZvthu58HFutbE_-9kz-JVtp4AuCkCI3dsTbvs/edit?pli=1&gid=1720642859#gid=1720642859) and the feature flag's lifecycle tracking GitHub issue updated with every step of releasing your feature.

### Releasing your feature for testing

1. Coordinate with Shreya Chatterjee to organize a bug bash.
- Former bug bashes and templates for creating a bug bash can be found in our [google drive](https://drive.google.com/drive/folders/10hjzyLL36fXinp72lHkcLjXaie36F3uu?usp=drive_link)
- Fix any P0 bugs discovered during the bug bash.
2. Enable the feature flag in [dev](https://github.com/civiform/civiform/blob/main/server/conf/application.dev.conf), our [AWS Staging instance](https://github.com/civiform/civiform-staging-deploy/blob/main/aws_staging_civiform_config.sh), our [CiviForm eng testing instance](https://github.com/civiform/civiform-staging-deploy/blob/main/civiform_eng_civiform_config.sh) so that prober tests will pass, and our [CiviForm QA instance](https://github.com/civiform/civiform-staging-deploy/blob/main/qa_civiform_config.sh) for QA testing. (Note: browser tests inherit settings from `application.dev.conf` so there is no need to also enable the feature flag in `application.dev-browser-tests.conf`. You will likely need to add explicit calls to disable the feature flag to legacy tests.)
4. If the flag was in the "Experimental" section of `env-var-docs.json`, move it up into the "Feature Flags" section and remove the "NOT FOR PRODUCTION USE" warning.
5. Coordinate with Shreya Chatterjee to demo the feature in Product Design Committee and announce that the feature is ready for testing in.
- Communicate the rollback plan for this feature - if a government enables the feature flag and uses the feature, then disables the feature flag, what will be the consequences? Call these out in PDC while demo-ing.
6. After two releases (apx one month) in the development environments and available for testing with governments, confirm that governments have it enabled in both testing and production environments, then move on to deprecating your feature flag.

### Deprecating your feature flag

1. Confirm with Shreya Chatterjee that governments are ready for the flag to be turned on by default.
2. In `env-var-docs.json`, change the `mode` for the feature flag from `ADMIN_WRITEABLE` to `ADMIN_READABLE` if needed. This removes the ability to change the value on the admin settings page within CiviForm. 
3. Run the `bin/fmt` command to remove the `RequestHeader` parameter from `SettingsManifest#getYourFeatureFlag` method (via `bin/generate-settings-manifest`) and remove the `RequestHeader` parameter from all the usages of the `SettingsManifest#getYourFeatureFlag` method. 
4. In browser tests, remove any calls to `enableFeatureFlag` or `disableFeatureFlag`, because the flag can no longer be overridden. Remove any browser tests that were only testing the disabled case.
5. Change the default value of the flag to true in `feature-flags.conf`. This launches the feature for all governments unless they have explicitly disabled it in their environment config. At this point, you can remove the code that enables the feature flag in individual development environments (step 2 of `Releasing your feature for testing`).
6. Submit a pull request with the above changes, and include in the Release Notes that this feature is now enabled by default and the effects. Link the pull request to the feature flag's lifecycle tracking GitHub issue.
7. Remove any references to the flag from the [civiform-staging-deploy](github.com/civiform/civiform-staging-deploy) repo. 
8. Update the [tracking sheet](https://docs.google.com/spreadsheets/d/1QYGrfpZvthu58HFutbE_-9kz-JVtp4AuCkCI3dsTbvs/edit?pli=1&gid=1720642859#gid=1720642859).
9. After two releases (apx one month) with the feature enabled by default, you can move on to removing the feature flag.

### Removing your feature flag

1. Confirm with Shreya Chatterjee that governments are ready for the flag to be removed.
2. Remove all usages of the `SettingsManifest` feature flag getter from the codebase.
3. Remove any now-unused `SettingsManifest` objects/parameters to fix unused warnings that will cause compilation to fail.
4. Remove the feature flag from `env-var-docs.json`.
5. Remove the feature flag from `feature-flags.conf`.
6. Run `bin/generate-settings-manifest` or `bin/fmt` to regenerate `SettingsManifest`, which will remove the feature flag getter.
7. Do a code search across all CiviForm repositories for the feature flag, with and without underscores (e.g. [org:civiform -path:/server-environment-variables/ my_feature_enabled OR myfeatureenabled](https://github.com/search?q=org%3Aciviform+-path%3A%2Fserver-environment-variables%2F+my_feature_enabled+OR+myfeatureenabled&type=code), to make sure you have cleaned up all mentions.
8. Submit a pull request with the above changes, and include release notes that explain that the feature flag is being removed. Link the pull request to the feature flag's lifecycle tracking GitHub issue, and close it out when the pull request is submitted.
9. Update the [tracking sheet](https://docs.google.com/spreadsheets/d/1QYGrfpZvthu58HFutbE_-9kz-JVtp4AuCkCI3dsTbvs/edit?pli=1&gid=1720642859#gid=1720642859).

## Probers

Browser tests are also used as deployment probers in various environments including staging and civic entities. This means that browser tests should not assume a default state as each environment may be configured differently.

## Best Practices

1. Always guard DB write code, even if a path can't be reached unless upstream guarded code was enabled.
2. Consider what will happen if your flag is enabled for some time then disabled. Should data views still be accessible? etc.
3. Always test code with your feature both off and on. Our dev environments make it easy to only see the bleeding edge of features, but real users see the stable released version of your code.
4. Name your feature flag so it's clear what is being enabled and it's easy to understand at the callsite. A name like `my_feature_enabled`, which results in a callsite like `if(settingsManifest.getMyFeatureEnabled(request)) {...}`, is simple to reason about. In contrast, a name like `if(settingsManifest.getMyFeature(request)) {...}` is less clear about what's going to be different in the `if` block. Additionally, avoid using `disabled` in feature flag names, as this results in double-negatives that can be difficult to reason about.
