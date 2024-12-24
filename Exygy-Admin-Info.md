## [Add user to CloudFlare](https://github.com/civiform/civiform/wiki/Deploy-System#for-exygy-engineers-how-to-add-a-new-user)
## Setting up roles/resources needed for [AWS Resource Check](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_resource_check.yaml)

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

## Setting up role for civiform-staging-deploy automatic deployment
Same as above, but skip step 3 and in step 4, select `AdministratorAccess` for the policy and `civiform-staging-deploy-action` as the role name. The environment secret `ROLE_ARN` in `civiform-staging-deploy` will be the ARN for this particular role you create.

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
