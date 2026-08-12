# Table of Contents

- [Managing Translations](#managing-translations)
- [Build and test Docker image from patch in private repo](#build-and-test-docker-image-from-patch-in-private-repo)
- [Create AWS dev account](#create-aws-dev-account)
- [Add user to AWS account](#add-user-to-aws-account)
- [Setting up roles and resources needed for AWS Resource Check](#setting-up-roles-and-resources-needed-for-aws-resource-check)
- [Setting up role for civiform-staging-deploy automatic deployment](#setting-up-role-for-civiform-staging-deploy-automatic-deployment)
- [Add user to CloudFlare](#add-user-to-cloudflare)
- [Setting up new demo site](#setting-up-new-demo-site)
- [Redirect one domain to another](#redirect-one-domain-to-another)
- [Add Auth0 to demo site](#add-auth0-to-demo-site)
- [Adding CloudFlare authentication to a dev site](#adding-cloudflare-authentication-to-a-dev-site)
- [Add WAF to AWS instance](#add-waf-to-aws-instance)

Deprecated
- [Add new community contributor](#add-new-community-contributor)
- [Prevent new-contributor auto-replies from Github](#prevent-new-contributor-auto-replies-from-github)

## Managing Translations

### Check if strings are ready to be sent for translations
For translations provided by e2f, there is a minimum order price which varies per language (gengo does not have a minimum price so we don't need to worry about that). We generally only want to send strings for translations once this minimum is met. An exception to this is if there are strings that need to be translated more urgently. In that situation, we do not need to check if the minimum has been met and we can go ahead and [submit the strings for translations](#submit-the-strings-for-translations).

To check if the minimum is met:
1. Navigate to Orders in [Transifex](https://app.transifex.com/civiform/orders/) and click "Order translations"
2. Select "e2f" and click "Next"
3. Select anything for Tone and Category and click "Next" (we are not actually ordering the translations so this doesn't matter).
4. Select "All" under Resources and click "Next"
5. Click the "Amharic" checkbox to see if the minimum ($40) is met. We use Amharic as the benchmark because it is tied for the highest minimum with Somali and it's at the top of the list so it's easy to click on.
6. If the minimum has _not_ been met you will see a green $40 next to a crossed out price. Example:
<img width="490" height="140" alt="image" src="https://github.com/user-attachments/assets/3c3d0c6a-7ec0-498d-9d09-fd73919140e0" />

7. If the minimum has not been met, you're done! Exit out of the window.
8. If the minimum has been met, follow the steps below to [submit the strings for translations](#submit-the-strings-for-translations)

### Submit the strings for translations
Send strings for translations whenever the minimum price is met for e2f. Follow the steps above to check if [the minimum price has been met](#check-if-strings-are-ready-to-be-sent-for-translations). It is okay to send strings for translations sooner if the translations are more urgent.
1. Navigate to Orders in [Transifex](https://app.transifex.com/civiform/orders/) and click "Order translations"
2. Select "e2f" and click "Next"
3. Select "Friendly" for Tone and "General" for Category. In the open text box paste:
> Context strings are provided within the "String Instructions". 

> If using an apostrophe (') for a translation, two should be used ('') to ensure it displays correctly in the application.

> CiviForm (https://civiform.us) is an open source web application supported by Exygy and Google.org that makes it easier for people to apply for benefits programs with their state and local governments. Users are either applicants or administrators. These translations are for UI text in the CiviForm web app. A sandbox CiviForm deployment is available at  https://staging-aws.civiform.dev for anyone wishing to see the UI.
5. Click "Next"
6. Select "All" under Resources and click "Next"
7. For languages, select Amharhic(am), Somali (so), and Spanish (United States) (es_US). All other languages will be translated using gengo. Click "Next".
8. Review the details and click "Order".
9. From the orders screen, click "Order translations" again.
10. This time choose "gengo" and click "Next".
11. Choose "Standard quality", "Friendly" for Tone, and "Online content" for Content category. In the open text box paste:

> Context strings are provided within the "String Instructions". 

> If using an apostrophe (') for a translation, two should be used ('') to ensure it displays correctly in the application.

> CiviForm (https://civiform.us) is an open source web application supported by Exygy and Google.org that makes it easier for people to apply for benefits programs with their state and local governments. Users are either applicants or administrators. These translations are for UI text in the CiviForm web app. A sandbox CiviForm deployment is available at  https://staging-aws.civiform.dev for anyone wishing to see the UI.

11. Click "Next".
12. Click "All" under Resources and click "Next"
13. Select all of the languages except for German. 
14. Review the details and click "Order". 

### Manage the translations process

The translations process for our two vendors (gengo and e2f) is slightly different. 

When you submit an order to e2f, you will be placed on an email chain with the project manager who will update you about the status of the project. e2f translations generally take a couple of days to come through, but when they come in they are already marked as "Reviewed" in the system and PRs to `civiform` are generated automatically.

Gengo translations come in automatically and no communication is necessary. Some gengo translations come in fast (a matter of hours) while others take longer. You will need to click "Reviewed" on all of these translations in Transifex to generate a PR to `civiform` with these updates. You can bulk update translations with the "Reviewed" status by navigating to the Editor and clicking the ["Select All" checkbox](https://github.com/user-attachments/assets/80f0e9c2-b846-428d-a229-c6c42c2c3a03) at the top then [marking them as reviewed](https://github.com/user-attachments/assets/6fdce7ef-4a85-48f3-a20f-2324a2057521). You will need to do this for each language.

Since you submitted the strings for translations, if the translators comment on any of the strings, you will get an email notification. Translators may comment asking for context or more information they need in order to properly translate the string. If you get a comment, respond to them in Transifex.

### Merging new translations

You will need to approve and merge the [PR(s) generated by Transifex](https://github.com/civiform/civiform/issues?q=state%3Aopen%20author%3Aapp%2Ftransifex-integration). The PR will be generated when english strings are merged into the CiviForm codebase and Transifex will update this PR with their translations. Best practice is to wait until all translations come in before approving and merging the PR. That avoids cluttering up our git history and makes it easy to revert all language files at once if we need to. If translations for a single language are taking a lot longer to come in than those for other languages (like a week or two), you can decide to merge the PR early. Use your best judgement.

Sometimes tests will fail if the translator added in a special character we don't allow. You can look at the GH failure log or run the `conf.MessagesTest` test to track down the culprits by looking for "contains prohibited character".  Once you find the problem, fix it in a new commit against the PR.

## Build and test Docker image from patch in private repo
Use the steps below to build a Docker image from a patch pushed to our civiform-private repository. This is useful when we have a security issue that we would like to privately release to governments before including it in a public release.

### Build Docker image
1. Run `docker image prune --all`, `docker volume prune --all`, `docker container prune --all`, `docker buildx prune --all` to make sure you have a fully clean slate for building the image.
2. Pull down `civiform-private` and check out the branch with the change.
3. Find the short sha of the latest public release, you will use this to tag the Docker image.
4. Run the following command (based on the [bin/build-prod](https://github.com/civiform/civiform/blob/main/bin/build-prod) script but removing the step to tag it as "latest"). Be sure to insert the short sha you found in step 3 into the image tag: `image_tag="SNAPSHOT-<SHORT-SHA>-fix"`
```
HOST_CPU_ARCH=$(docker info --format='{{.Architecture}}') DOCKER_BUILDKIT=1 docker buildx build --platform linux/amd64 --file prod.Dockerfile --tag "civiform/civiform" --tag "civiform/civiform:SNAPSHOT-0b186e9-fix" --cache-from "civiform/civiform" --build-arg BUILDKIT_INLINE_CACHE=1 --build-arg git_commit_sha="0b186e90883020463093eeb30f546e2b9747726c" --build-arg image_tag="SNAPSHOT-<SHORT-SHA>-fix" --build-arg SBT_VERSION="1.12.8" "."
```
5. Run the same as above but with `buildx build --load`
```
HOST_CPU_ARCH=$(docker info --format='{{.Architecture}}') DOCKER_BUILDKIT=1 docker buildx build --load linux/amd64 --file prod.Dockerfile --tag "civiform/civiform" --tag "civiform/civiform:SNAPSHOT-0b186e9-fix" --cache-from "civiform/civiform" --build-arg BUILDKIT_INLINE_CACHE=1 --build-arg git_commit_sha="0b186e90883020463093eeb30f546e2b9747726c" --build-arg image_tag="SNAPSHOT-<SHORT-SHA>-fix" --build-arg SBT_VERSION="1.12.8" "."
```
6. Run `docker login --username civiformexygy --password <DOCKER_HUB_ACCESS_TOKEN found in the 1Password CiviForm vault>`
7. Run the build command again but with `buildx build --push`
```
HOST_CPU_ARCH=$(docker info --format='{{.Architecture}}') DOCKER_BUILDKIT=1 docker buildx build --push linux/amd64 --file prod.Dockerfile --tag "civiform/civiform" --tag "civiform/civiform:SNAPSHOT-0b186e9-fix" --cache-from "civiform/civiform" --build-arg BUILDKIT_INLINE_CACHE=1 --build-arg git_commit_sha="0b186e90883020463093eeb30f546e2b9747726c" --build-arg image_tag="SNAPSHOT-<SHORT-SHA>-fix" --build-arg SBT_VERSION="1.12.8" "."
```
8. Verify the image shows up in Docker Hub under civiform/civiform tags.

### Deploy Docker image to AWS Staging instance to test

1. On a branch, update [aws_staging_civiform_config.sh](https://github.com/civiform/civiform-staging-deploy/blob/817e03394500bc147d230d9dd0c92071c07d886f/aws_staging_civiform_config.sh#L39) to set CIVIFORM_VERSION to the snapshot tag from Docker and CIVIFORM_CLOUD_DEPLOYMENT_VERSION to the latest release version ([example commit](https://github.com/civiform/civiform-staging-deploy/commit/14f129241e474018f75381d9ebfad85baeac78fd)).
2. On the same branch, update [aws_deploy.yml](https://github.com/civiform/civiform-staging-deploy/blob/817e03394500bc147d230d9dd0c92071c07d886f/.github/workflows/aws_deploy.yaml#L63) to check out your branch (otherwise actions/checkout just checks out the default main branch) and remove the call to bin/resolve-latest-snapshot-tag because we aren't deploying latest ([example commit](https://github.com/civiform/civiform-staging-deploy/commit/3838c83244c8942092367eb97363146bc7f41240)).
3. Run the deploy action with probers enabled, selecting your branch to run the action from.
 
## Create AWS dev account
1. Log in to the root AWS account and navigate to the [AWS Organizations page](https://us-east-1.console.aws.amazon.com/organizations/v2/home/accounts).

2. Click the 'Add an AWS account' button.
<details>
  <summary>Screenshots</summary>

![Add AWS account from AWS Organizations page](https://github.com/civiform/civiform/assets/195162/670be88c-4c80-4577-a5ef-8fa62872d0fa)

</details>

3. Input the new account details and click "Create AWS account" 
    - AWS account name: input the dev account name (for example `jdoe-dev`) 
    - Email address of the account's owner: input the users email address 
    - IAM role name: leave the default of 'OrganizationAccountAccessRole'.
<details>
  <summary>Screenshots</summary>

![Add AWS account details](https://github.com/civiform/civiform/assets/195162/8276d1de-4740-4f1e-9e35-20c43adb98ce)

</details>

4. Account creation will take a minute or two. Once it is created, you will see it listed on the [AWS Organizations page](https://us-east-1.console.aws.amazon.com/organizations/v2/home/root).

5. Move the newly created dev account so that it is nested inside the `civiform-dev` folder via the following steps:  
    * Select the checkbox for the new account. 
    * Click the "Actions" dropdown. 
    * Select "Move" under the "AWS account" section in the dropdown. 
    * On the following screen, select the `civiform-dev` folder and then click the "Move AWS account" button.
<details>
  <summary>Screenshots</summary>

![Move newly created AWS account - part 1](https://github.com/civiform/civiform/assets/195162/4117cfce-47bb-437f-b002-5993e40a5350)
![Move newly created AWS account - part 2](https://github.com/civiform/civiform/assets/195162/ed949360-cf94-446b-90a3-287ea32b6deb)

</details>

## Add user to AWS account
Part 1: Add the User
1. Login to our AWS root account (ping an Exygy engineer if you need the account ID)
2. Navigate to IAM Identity Center -> Users and click on "Add user"
3. Fill out the form to add a new user and click "Next"
  * Under "Username" put their email  
  * Select “Send an email to this user with password setup instructions.”
  * Ignore optional sections 
4. Select the "Power Users" group to add them to and click "Next"
   * Note: If they are an Exygy engineer, also select the "System Admins" group
5. Click "Add user"

<details>
  <summary>Screenshots</summary>
  <img width="1532" height="151" alt="image" src="https://github.com/user-attachments/assets/dbaa5b41-faec-4eab-aabf-03ebba296901" />
  <img width="901" height="833" alt="image" src="https://github.com/user-attachments/assets/a58f2818-0dc8-4a96-ad6e-8088c3452382" />
  <img width="902" height="509" alt="image" src="https://github.com/user-attachments/assets/41aeeae9-3a2e-4e47-97fa-d887c8408614" />
  <img width="899" height="792" alt="image" src="https://github.com/user-attachments/assets/4639643d-01b5-4b4c-bd1e-a79fda1e6789" />
</details>

Part 2: Re-assign Role for it to take effect

Note: You only need to do this step to force the permissions to refresh if the user needs immediate access. Otherwise, permissions will refresh the next time the instance deploys (nightly for AWS Staging, weekly for other demo sites).
1. Navigate to IAM Identity Center -> Multi-account permissions: AWS accounts
2. Select the accounts they need access to and click “Assign users or groups”
3. Select “Power Users” and click “Next”
4. Select “PowerUserAccess” and click “Next”
   * Note: AWS doesn’t allow you to attach specific permission sets to specific groups, so we have to set both manually every time. Be careful that you are assigning the correct permission set for the correct user group so you don’t accidentally mix and match.
5. Check that everything looks correct and click “Submit”
6. If everything was set up correctly you should see a success message
7. If they are an Exygy employee, go through this process again selecting “System Admins” for the group and “SystemAdministrator” for the permission set.

<details>
  <summary>Screenshots</summary>
<img width="1849" height="889" alt="image" src="https://github.com/user-attachments/assets/3b42a3d4-ae85-46ea-ba4f-d12a4e1ba01f" />
<img width="1846" height="900" alt="image" src="https://github.com/user-attachments/assets/a59a9c84-133c-4de3-afba-73910ff6c84e" />
<img width="1848" height="886" alt="image" src="https://github.com/user-attachments/assets/a45c6641-f38c-49bf-ad31-986fb3f29e22" />
<img width="1827" height="756" alt="image" src="https://github.com/user-attachments/assets/10fb8f20-457f-4cb7-b2c0-67b840fac5e4" />
<img width="1869" height="288" alt="image" src="https://github.com/user-attachments/assets/8596aa59-eaf5-43b7-86be-620c8201de3a" />
</details>

## Setting up roles and resources needed for [AWS Resource Check](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_resource_check.yaml)

1. Log in to the given account you want to be able to check.
2. IAM -> Identity providers
  * Add provider
  * Choose `OpenID Connect`.  For provider URL, enter `https://token.actions.githubusercontent.com`. For Audience, enter `sts.amazonaws.com`.
  * Click `Add provider`
3. IAM -> Policies
  * `Create policy`
  * Select `RDS` for the service.
  * Under `Actions allowed`, expand `List` and choose `DescribeDBInstances`.
  * Under `Resources`, select `All`.
  * Click `Next`
  * Under `Policy name` enter `civiform-resource-check-action`
  * click `Create policy`
4. IAM -> Roles
  * `Create role`
  * Choose `Web identity` and then pick the `token.actions.githubusercontent.com` identity provider with `sts.amazonaws.com` for the audience. Enter `civiform` for the GitHub organization.
  * Click `Next`
  * Choose the `civiform-resource-check-action` permission. Click `Next`.
  * Enter `civiform-resource-check-action` for the role name. Click `Create role`.

Note: Before running the job, make sure to add environment secrets in Github for ACCOUNT_ID (the AWS account ID) and SLACK_USER_ID for the account you are adding.

## Setting up role for civiform-staging-deploy automatic deployment
Same as above, but skip step 3 and in step 4, select `AdministratorAccess` for the policy and `civiform-staging-deploy-action` as the role name. The environment secret `ROLE_ARN` in `civiform-staging-deploy` will be the ARN for this particular role you create.

## Add user to CloudFlare

1. Log into your [CloudFlare](https://dash.cloudflare.com) account, and click the "Dev-services@exygy.com's Account" button.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/3c0cd3d8-b83f-4564-a8ac-94752d4e8ccc)

</details>
2. Go to Manage Account -> Members.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/7ee7fdae-9c5f-491c-b864-669e513136dd)

</details>
3. Click "Invite Members to join Dev-services@exygy.com's account" 
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/d17c0617-6b10-45bb-9782-e267877cfd35)

</details>
4. Enter the email address. For scope, choose Include - A specific domain - civiform.dev. Choose "Domain DNS" and "Domain Administrator Read Only" options.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/d0898c55-60ba-43f6-ac78-7678863aa133)

</details>

### How to accept an invite

After the above steps are performed, an email will be sent to the user. If they do not currently have an account, they can create one with the "Sign Up" link after following the link in the email.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/a807707e-e573-4e56-a11d-c31998071e4b)

</details>

After creating the account, they may need to click the invite link in the email again. Once they do and are logged in with their new account, they'll see a prompt to accept the invite.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/3de8150b-a8aa-4f61-bfd7-e1bbba99ace3)

</details>

## Setting up new demo site
1. Create new account in [AWS Organizations](https://us-east-1.console.aws.amazon.com/organizations/v2/home?region=us-east-1). Set the email address to `civiform-instances+<instance-name>@googlegroups.com`.
2. Once the account is created, move it into the `civiform-dev` folder in the organization.
3. Switch to the OrganizationAccountAccessRole for the new account.
  * To make this easier, you can create a bookmark that contains the following for the URL field. Replace `accountId` and `displayName` appropriately.
    ```
      javascript:(function(){   var accountId = '149536465499';   var displayName = 'allegheny-demo';   var currentUrl = encodeURIComponent(window.location.href);   var switchAccountUrl = 'https://signin.aws.amazon.com/switchrole?account=' + encodeURIComponent(accountId) + '&roleName=OrganizationAccountAccessRole&displayName=' + encodeURIComponent(displayName) + '&redirect_uri=' + currentUrl;   window.location.href = switchAccountUrl; })();
    ```
4. [Request a new certificate](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/list). FQDN should be the full URL for the new site.  Leave the rest as default.
5. In [Cloudflare](https://dash.cloudflare.com/68220b9d8cff1abfc09573211e46d21d/civiform.dev/dns/records), add a new CNAME record with the name and value given for the certificate in the last step.  After adding, ensure the AWS certificate page shows Status = Issued rather than Pending. Note the certificate ARN.
6. Copy the most recently created config file in https://github.com/civiform/civiform-staging-deploy for the new account. Modify the following values appropriately:
  * Comment at the top noting what the instance is, owner, purpose.
  * `ACCOUNT_ID`
  * `SENDER_EMAIL_ADDRESS`
  * `STAGING_PROGRAM_ADMIN_NOTIFICATION_MAILING_LIST`
  * `STAGING_TI_NOTIFICATION_MAILING_LIST`
  * `STAGING_APPLICANT_NOTIFICATION_MAILING_LIST`
  * `BASE_URL`
  * `STAGING_HOSTNAME`
  * `APP_PREFIX`
  * `SSL_CERTIFICATE_ARN`
8. Modify your AWS CLI to use the new account.
  * The way Nick has it set up is to contain the sensitive credentials in `~/.aws/credentials`, and each profile in `~/.aws/config`.
    
    _`~/.aws/credentials`_
    ```
    [exygy-root]
    aws_access_key_id = <ask Nick to help with this>
    aws_secret_access_key = <ask Nick to help with this>
    ```
    
    _`~/.aws/config`_
    ```
    [profile nickb-dev]
    region = us-east-1
    role_arn = arn:aws:iam::<account ID>:role/OrganizationAccountAccessRole
    source_profile = exygy-root

    [profile demo]
    region = us-east-1
    role_arn = arn:aws:iam::<account ID>:role/OrganizationAccountAccessRole
    source_profile = exygy-root
    ```

    Then, set the `AWS_PROFILE` environment variable to choose which profile the AWS CLI should use.
7. From your clone of `civiform-staging-deploy` run `bin/setup-instance` and get the initial deploy complete. When asked for secrets, you can put `none` for ADFS and ESRI secrets.  For OIDC, use the client ID and secret in the [`CiviForm demo site`](https://manage.auth0.com/dashboard/us/civiform-staging/applications) Auth0 application for both admin and applicant.
8. Add the DNS record for the https://<demo name>.civiform.dev pointing to the load balancer given at the end of the deployment.
9. Do the [Add Auth0 to demo site](#add-auth0-to-demo-site) instructions found below.
10. Within the new demo instance, turn on feature flags (bias towards turning flags on, but don't turn on incomplete things) and set other variables as desired. In particular:
  * `SHOW_NOT_PRODUCTION_BANNER_ENABLED` = `true`
  * `STAGING_DISABLE_DEMO_MODE_LOGINS` = `false`
  * `WHITELABEL_CIVIC_ENTITY_FULL_NAME`
  * `WHITELABEL_CIVIC_ENTITY_SHORT_NAME`
11. Seed programs and questions, and publish them.
12. Do the steps at [Setting up role for civiform-staging-deploy automatic deployment](#setting-up-role-for-civiform-staging-deploy-automatic-deployment)
13. Modify the [`aws_deploy_all_demos.yaml`](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_deploy_all_demos.yaml) action to include the new demo site. Make sure to also change the `environment` in the job to a new name.
14. In the [civiform-staging-deploy environments](https://github.com/civiform/civiform-staging-deploy/settings/environments), create a new environment.
15. Create a `CONFIG_FILE` environment variable that is the name of the new config file.
16. Create a `DEMO_NAME` environment variable that describes the site. This is only used for Slack notifications.
17. Create a `ROLE_ARN` environment secret, set to the ARN for the `civiform-staging-deploy-action` role.
18. Open a PR to civiform-staging-deploy with the new changes.

## Redirect one domain to another
Below as an example, we will redirect `miami-demo.civiform.dev` to `civiform-demo.civiform.dev`. The "redirected site" is `miami-demo` and the "target site" is `civiform-demo`.

_**It seems this part actutally isn't necessary. When CloudFlare redirects the request, it seems the load balancer sees the request as civiform-demo.civiform.dev already, so no need to mess with the certificate. I'm leaving it here just in case we need to do this in the future.**_

First, you will need to regenerate the certificate used for the target site (in this case `civiform-demo.civiform.dev`) to include the redirected site as a valid domain for the certificate. 
1. Go to AWS Certificate Manager for the target site's account.
2. Create a new certificate (see https://github.com/civiform/civiform/wiki/Deploy-System), adding the both the target and redirected sites (along with any others existing in the current certificate).
3. Add the CNAME/Value for the domain validation for the certificate as described in the previous link. Each domain needs to have a separate entry. Wait for each domain to be validated.
3. Redeploy the target site with the updated certificate set in the config for `SSL_CERTIFICATE_ARN`.

_**This part we have to do.**_

Next, we will set up the redirect in CloudFlare.
1. Log in to CloudFlare -> Dev-services@exygy.com's account
2. Click `civiform.dev`
3. On the left nav, go to `Rules -> Redirect Rules`
4. Create a new rule.
  * Custom filter expression
  * `Hostname` `equals` `miami-demo.civiform.dev`
  * URL redirect type `Dynamic`, expression `concat("https://civiform-demo.civiform.dev", http.request.uri.path)`, Status code `301`. Ensure `Preserve query string` is checked.
  * Order doesn't matter (where the rule fires after)
5. On the left nav, go to `Rules -> Redirect Rules`
6. Find and edit the entry for the one you want to change, or create a new one if it doesn't exist yet.
  * `Name` should be the pre-redirected name (`miami-demo`)
  * `Target` should be the load balancer address of the site you are redirecting to (`civiform-demo-civiform-lb-1366112934.us-east-1.elb.amazonaws.com`)
  * Select `Proxy status` so the redirect rule can take place.

## Add Auth0 to demo site
All of our demo sites (except staging currently) are hooked up to the same Auth0 application. To add a new site:
1. Log into Auth0 and edit the `CiviForm demo site` application.
2. In `Allowed Callback URLs`, add `https://<sitename>.civiform.dev/callback/OidcClient` and `https://<sitename>.civiform.dev/callback/OidcAdmin`.  This is assuming you've set `APPLICANT_OIDC_PROVIDER_NAME` to `OidcClient` and `ADMIN_OIDC_PROVIDER_NAME` to `OidcAdmin`.
3. Add `https://<sitename>.civiform.dev` to `Allowed Logout URLs`, `Allowed Web Origins`, and `Allowed Origins (CORS)`.
4. Click `Save Changes`.
5. Redeploy the application if you made these changes after deployment.

## Adding CloudFlare authentication to a dev site
1. For the domain (civiform.dev), go to `SSL/TLS` -> `Overview` and click `Configure`.  Ensure the mode is set to `Full (Strict)` rather than the default `Flexible`.  When it's `Flexible` and you have a CNAME proxied through CloudFlare, it will try to connect to the server via HTTP instead of HTTPS, which will cause an infinite redirect. If it's set to anything else, choose `Custom SSL/TLS` and choose `Full (Strict)`.
2. In DNS settings, make sure the CNAME for the site has `Proxied` enabled (orange).
3. In the top level dev-services@exygy.com account, go to `Zero Trust`.
4. Go to `Access` -> `Applications`.
5. Click `civiform demo sites` and click `Configure`.
6. Click `Add public hostname` and add the subdomain you want to protect, with `civiform.dev` as the domain.
7. Click `Save application`.

After a minute or two, you should get a login prompt when you try to access the site.  Log in with your `@exygy.com` or `@google.com` email address.

How does this work? Under `Access -> Policies` you'll find a policy called `civiform demo site`. In here, you'll see the policy is `Emails ending in` with the two domains. You can also add specific Gmail addresses in here if you need to. Back in `Access -> Applications`, you can see the policy is applied in the `Policies` tab. In the `Login methods` tab, you can see we've got a `Google` method.

In `Settings` -> `Authentication, you can see the `Google` login method. If you edit this, you'll see the App ID and a hidden secret.

In the Exygy GCP org, there is a project called `civiform-demo-idp`.  If you go to https://console.cloud.google.com/apis/credentials?project=civiform-demo-idp&supportedpurview=project which is `APIs & Services` -> `Credentials`, you'll see the OAuth 2.0 client ID.

## Add WAF to AWS instance
A Web Application Firewall can cut down on the malicious traffic reaching our demo/staging instances. This should be used carefully, though, as it can cause problems during probers.

1. While logged in under the AWS account you want to set up the WAF for, go to https://us-east-1.console.aws.amazon.com/wafv2/homev2/start?region=us-east-1.
2. Click `Create web ACL`.
3. Give it any name. Leave `Regional resources` selected. Click `Add AWS Resources`, choose `Application Load Balancer`, then choose the LB for your instance and click `Add`.
4. Click `Next`.
5. Click `Add Rules` -> `Add managed rule groups`.
6. Expand `AWS managed rule groups`, scroll down to `Free rule groups`, and turn them all on except for `Admin protection` (don't really need this). We maybe don't need some of the others (e.g. Windows, PHP), but since we get malicious traffic probing for those things, this keeps that noise down.
7. Click `Edit` under `Core rule set`, then change the `SizeRestrictions_BODY` to `Override to Allow`. This is needed in order not to block program exports.
8. Click `Save rule` and then `Proceed`.
9. Scroll back down to the `Windows operating system` rule set and `Edit` it. Change `WindowsShellCommands_BODY` to `Override to Allow`. For some reason, exporting the default seeded minimal program triggers this rule.
10. Click `Save rule` and then `Proceed`.
11. Click `Add rules`.
12. Ignore the warning that says `Total WCUs exceed 1500 and are subject to additional costs.`. It does cost a little, but not much.
13. Click `Next` 3 times, leaving all the other defaults, then `Create web ACL`.

### Customization to WAF Rules

On some sites the WAF may intermittently block calls that we want to allow. AWS is currently changing UI so just providing a high level overview of the change. The following rules built-in rules were modified:

- RuleSet `AWS-AWSManagedRulesSQLiRuleSet` edited to have rule `SQLi_BODY` action become `Override to Count` to allow for this traffic.

### Disabling WAF

If you ever need to disable the WAF, go to the `AWS WAF` -> `Web ACLs` -> your ACL. Go to the `Associated AWS Resources` tab, choose the load balancer, and click `Disassociate`. You can then re-enable it similarly.

# Deprecated
The sections below are no longer actively in use, but we are keeping the documentation around in case we bring these processes back in the future.

## Add new community contributor
In GitHub, go to the "civiform/civiform" project -> Settings -> Collaborators and teams -> Add people.  Give them the Triage role.  That'll send the person an invite.  Once they accept the invite, you can assign them to issues. 

If you run into an issue where there are no more seats to add, ping Rocky or another Exygy engineer to see if we can clear up a seat or need to add more.

## Prevent new-contributor auto-replies from Github
We have a [script](https://github.com/civiform/civiform/blob/main/.github/workflows/contributor_response.yml) that runs when a new contributor comments on a issue that comments on the same issue and directs them to our "How to get started" guide. This will respond to anyone who has never merged a commit, has not already commented on this issue, and is not on our "Ignore List". New full-time contributors should be added to the "Ignore List" to prevent these auto-replies. To add them to the Ignore List:
1. Go to the "Settings" tab in the `civiform` repo.
2. In the lefthand sidebar, expand the "Secrets and variables" drop down under the "Security" section
3. Click on "Actions"
4. On the actions page, click on the "Variables" tab
5. Click the "edit" icon next on the `CONTRIBUTOR_COMMENT_AUTO_REPLY_IGNORE_LIST` variable
6. Add the new contributor's Github username to the list. Names should be separated by commas with no spaces in between.