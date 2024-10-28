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
