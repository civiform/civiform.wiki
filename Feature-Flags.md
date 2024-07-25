Feature flags allow CiviForm admins to enable and disable a feature or behavior dynamically at runtime. They are built on top of the [configuration variable](https://github.com/civiform/civiform/wiki/Server-configuration-variables) system and add features such as:

* Cleaner, less error-prone code.
* Manual overrides in non-prod environments.
* Ability to write browser tests.

Currently we only have boolean flags, but others could be added as necessary.

The generated
[`SettingsManifest`](https://sourcegraph.com/github.com/civiform/civiform/-/blob/server/app/services/settings/SettingsManifest.java)
class provides readable accessors for environment variables. When a `Request`
object is provided it allows for manual overrides.

## Uses

Feature flags can be used to control features that will always be configuration-controlled, such as if Global Admins are also Program Admins. The code, tests, and configuration will always be present in CiviForm.

Feature flags can also be used as launch gating controls for features that can't be done in a single PR, or features that require additional testing before being enabled by default.  This allows you to safely do incremental development while your code is being shipped weekly in releases, and then to "launch" it when the code is complete and validated.

## Releasing a Feature Behind a Feature Flag

The following process should be used to implement a feature flag, release it in a build, and then remove it once the feature has been used in production.

1. Create a Github issue using the Feature Flag template that covers the creation and deletion of the feature flag that will guard your feature. Ensure it is tied to the appropriate epic so that the issue must be completed before the epic is considered complete.
2. Create the feature flag in code (see "Adding a new flag" below) and update the issue to mention that the feature flag now exists.  For the PR that adds the flag, ensure the release notes section describes what this flag is for.
3. Write your feature and guard it with the flag.
4. When the next release is created, ensure information about the release flag is in the email sent for the release.
5. Once the feature is fully implemented, enable the flag in AWS staging, add it to the [tracking sheet](https://docs.google.com/spreadsheets/d/149xPiY0WMLAE5be51pvznyytfGVRTzu4QqrBs427DaA/edit#gid=0) then send a message to Shreya Chatterjee to coordinate communication of the new feature and flag to ask CEs to enable it in their staging.
6. Optional (depending on the complexity of your feature): Organize a bug bash (coordinate with Shreya Chatterjee) where team members try to break your feature.
7. After a couple weeks, coordinate with Shreya Chatterjee to communicate with CEs that we are going to turn the flag on by default for production instances.  Ensure CEs have all had a chance to test out this feature and provide feedback.
8. Change the setting type of the feature flag to `ADMIN_READABLE` and set the default value of the flag to `true` to make it default enabled in production (e.g. [changing this to true](https://sourcegraph.com/github.com/civiform/civiform/-/blob/server/conf/helper/feature-flags.conf?L27)). It must be changed to `ADMIN_READABLE` because `ADMIN_WRITEABLE` values are not read from the configuration file after they are first created.  In the PR, include release notes, which mention that the specific feature flag's default value was changed and what feature it enables. Update the feature flag Github issue to note when the default was changed. Assign the issue to yourself or someone who will be around in the future.

    When you change the flag to `ADMIN_READABLE`, you will also need to make some additional changes (see [this PR](https://github.com/civiform/civiform/pull/6836) as an example):
    * Update the `SettingsManifest#getYourFeatureFlag` method to not take in a `Request` object. This is done automatically when you run `bin/fmt` after changing it to `ADMIN_READABLE` in `env-var-docs.json`. You will then need to fix up all the call sites to not take the request, which may involve removing passing the request down into functions in which it was used for this purpose.
    * In browser tests, the flag will now always be enabled and cannot be disabled because it's no longer changeable from the admin settings page. Remove any `enableFeatureFlag(page, 'your_feature_flag')` and `disableFeatureFlag(page, 'your_feature_flag')` calls and remove any browser tests that were testing cases when the flag is off.

> [!IMPORTANT]
> Changing the default value of the flag to `true` launches it for all civic entities unless they explicitly disable it in their config. Ensure every civic entity has already enabled it in production before defaulting it to `true`.

9. Ensure that the feature is enabled in an actual production build, because each deployment can choose to enable or disable the flags of their choosing (often the easiest deployment to use will be in Seattle) and note the date when it was enabled in the Github issue.
10. Leave the flag in the codebase for at least another month after it went live in production (e.g. Seattle).
11. Remove the flag, remove the guards in the code looking for the flag, note in the PR release notes that the flag is being removed, then close the Github issue. Ensure the email sent for the next release includes a note about the removal of the feature flag.

### Flag naming conventions

* All flags should end in `_ENABLED`, such as `MAGIC_SHOE_ENABLED`.
* If a flag is removing a feature, it should be named following the pattern `REMOVE_FEATURE_ENABLED`. Don't use `DISABLED` in the flag name as this results in confusing double-negatives when using generated getter methods or setting the flag status in the settings UI.
* If the flag is for a feature under development and not ready for civic entities to enable, put `(NOT FOR PRODUCTION USE)` in the flag description.

### Adding a new flag

1. Pick a name for your flag using the [naming conventions](#flag-naming-conventions) listed above.
1. Add the flag to the `"Feature Flags"` section of [server/conf/env-var-docs.json](https://sourcegraph.com/github.com/civiform/civiform/-/blob/server/conf/env-var-docs.json). Ensure it is ADMIN_WRITEABLE.
1. Run `bin/fmt` to regenerated `SettingsManifest.java`
1. Add new FeatureFlag env vars to [server/conf/helper/feature-flags.conf](https://github.com/civiform/civiform/blob/main/server/conf/helper/feature-flags.conf).
1. Inject `SettingsManifest` where you want to consume the flag
1. Call the generated method on `SettingsManifest` that matches the name of your flag. For example, a flag named `MAGIC_SHOE_ENABLED` will have generated getter methods named `getMagicShoeEnabled`. Unless infeasible, use the version of the method that takes a `play.mvc.Http.Request` argument so that the flag can be overridden in non-prod environments.
1. For  browser tests that rely on your feature being enabled (or disabled), use [`enableFeatureFlag`](https://github.com/civiform/civiform/blob/da99ae7f4335566974ab923dfcdf92afff81e995/browser-test/src/support/index.ts#L474) (or [`disableFeatureFlag`](https://github.com/civiform/civiform/blob/da99ae7f4335566974ab923dfcdf92afff81e995/browser-test/src/support/index.ts#L470)) to enable or disable your feature. This ensures the browser tests will still pass when the staging prober tests run. If you can't use `enableFeatureFlag` for some reason, add the feature flag to our [AWS Staging config](https://github.com/civiform/civiform-staging-deploy/blob/150009d20aad95d607db67413a9589d42d7f8dfc/aws_staging_civiform_config.sh#L215) to prevent the staging prober tests from failing.

If the feature flag guards/will guard functionality that is not ready for public use, prefix the description with `(NOT FOR PRODUCTION USE)` or similar. See [GH issue #6087](https://github.com/civiform/civiform/issues/6087) for more discussion.

When cleaning up a feature flag, please ensure to remove all references in the above-mentioned files.  

## Manual overrides

Overrides are meant for evaluation and development purposes and not production usage.

They and are done through the browser and apply to the current user session only.

### Enable

To enable the ability to override all the following must be true:

1. Enable `feature_flag_overrides_enabled` in the environment configuration.
2. Use a dev or staging server.
3. Are a Global or Program admin.

### Access

Boolean flags can be enabled or disabled via url and persist for the browser
session.

* `/dev/feature/feature_flag_name/enable`
* `/dev/feature/feature_flag_name/disable`

For example: `/dev/feature/application_status_tracking_enabled/enable` enables
the status tracking feature for the current user.

The current state of Overrides can be viewed at `/dev/feature`

## Testing

### Junit

There are two ways to test Feature Flag conditioned code.

#### Change the Config value

Create an instance of `SettingsManifest` and pass it a `Config` object with
the hocon name (i.e. lower `snake_case`) of the feature flag set to "true".

Note this will require manually injecting all its other dependencies via
instanceOf().

#### Request config

Use the override functionality of FeatureFlags and set the session data of your
fake requests.

`Helpers.fakeRequest().session("APPLICATION_STATUS_TRACKING_ENABLED", "false")`

### Browser

Browser tests use the url override mechanism, which means the feature
implementation must also use the http `Request` for any paths that you test.

This can be done by using the `enableFeatureFlag(page, flagName)` method in
[`index.ts`](https://sourcegraph.com/github.com/civiform/civiform/-/blob/browser-test/src/support/index.ts?L396:20&subtree=true)
in your tests.

## Probers

Browser tests are overloaded in their usage and are also used as deployment
"probers" in various environments including CiviForm ran Staging servers as well
Civic Entity ones, this means the default state of feature flags and flagged
code in browser tests can not be assumed and must be explicitly set and managed.

For instance CiviForm staging might enable the feature while Seattle Staging
does not. When you add the flagged java code you may then get different results
in the existing tests until you also update them.

## Best Practices

1. Always guard DB write code, even if a path can't be reached unless upstream guarded code was enabled.
2. Consider what will happen if your flag is enabled for some time then disabled. Should data views still be accessible? etc.
3. Always test code with your feature off and on, or other variations.  Our dev environments make it easy to only see the bleeding-edge of features, but real users will be seeing the stable released version of your code.
4. Name your feature flag so it's clear what is being enabled and it's easy to understand at the callsite. A name like `my_feature_enabled`, which results in a callsite like `if(settingsManifest.getMyFeatureEnabled(request)) {...}`, is simple to reason about. In contrast, a name like `if(settingsManifest.getMyFeature(request)) {...}` is less clear about what's going to be different in the `if` block. Additionally, avoid using `disabled` in feature flag names, as this results in double-negatives that can be difficult to reason about.
