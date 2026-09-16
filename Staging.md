## Overview

Our AWS staging instance is available at https://staging-aws.civiform.dev

Configuration and deployment of our staging instance is managed by the [`civiform_staging_deploy` repository](https://github.com/civiform/civiform-staging-deploy) which is forked from the [`civiform_deploy` repository](https://github.com/civiform/civiform-deploy). Our AWS instance specifically is configured in the [`aws_staging_civiform_config.sh` file](https://github.com/civiform/civiform-staging-deploy/blob/main/aws_staging_civiform_config.sh). This repo also contains configuration for various demo instances.

Staging is re-deployed with the latest code on the main branch of the [`civiform` repository](https://github.com/civiform/civiform) daily at 6pm PDT (1am UTC). Deploys are managed by [this github workflow](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_deploy.yaml). You can see details of previous deploy runs, including deploy logs, by clicking into a specific deploy in Github Actions [here](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy.yaml). Results of deploys and links to specific runs are also posted in the #ci channel in Slack.

## Other staging instances
We have two additional staging/test instances whose database don't get wiped out every night by our prober tests. `civiform-demo.civiform.dev` is primarily used as a test bed by the Product team and `civiform-eng.civiform.dev` is used by the engineering team to test various things. Additionally, we have a number of demo instances set up for each civic entity.

## The QA instance

The QA instance at https://qa.civiform.dev is used to validate release
candidates (see [Releasing](Releasing)). It sits behind Cloudflare Access, so
you will need to authenticate to view it. It is configured in
[`qa_civiform_config.sh`](https://github.com/civiform/civiform-staging-deploy/blob/main/qa_civiform_config.sh)
and deployed by the
[AWS QA Deploy workflow](https://github.com/civiform/civiform-staging-deploy/actions/workflows/qa_deploy.yaml),
which posts start and finish notifications to the #eng-ci channel in Slack.

QA is automatically re-deployed with the latest snapshot once a week, Monday
night at ~11pm Pacific (6am UTC Tuesday). The config sets
`CIVIFORM_VERSION="latest"`, so a plain re-run of the workflow also deploys the
latest snapshot.

### How to deploy a specific version to QA

The workflow has no version input. To deploy a specific release or snapshot,
run it from a branch that pins the version:

1. In `civiform-staging-deploy`, create a branch that edits
   `qa_civiform_config.sh`:
   - Set `CIVIFORM_VERSION` to the release tag (e.g. `v3.35.0`) or snapshot tag
     (e.g. `SNAPSHOT-72c3626-1789487652`) you want.
   - If you pinned a snapshot tag, also set
     `CIVIFORM_CLOUD_DEPLOYMENT_VERSION="latest"` (or a release tag). The
     default reuses `CIVIFORM_VERSION` as a git ref in `cloud-deploy-infra`,
     which only tags releases, so a snapshot tag fails with
     `error: pathspec 'SNAPSHOT-...' did not match any file(s) known to git`.
2. Go to [AWS QA Deploy](https://github.com/civiform/civiform-staging-deploy/actions/workflows/qa_deploy.yaml),
   click "Run workflow", and select your branch. No AWS trust policy change is
   needed, unlike branch deploys to staging (see below).
3. Delete the branch once you no longer need it. The next weekly auto-deploy
   resets QA to the latest snapshot, so a pinned version does not survive past
   Monday night; re-run the workflow from your branch if you need it again.

## How to trigger a staging deploy

It's possible to trigger a manual run from the main branch or another working branch in `civiform-staging-deploy`. This is extremely helpful when debugging failed staging deploys, or when testing out changes to the `civiform-staging-deploy` repository.

### To trigger a manual staging deploy from the main branch:

1. Go to [`AWS Staging Deploy`](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy.yaml) under "Actions" and click the "Run workflow" dropdown.
2. Select or unselect the "Runs probers when checked" box depending on if you would like prober tests to run (we recommend unselecting this box when debugging deploys to save time).
3. Click the green "Run workflow" button.
4. It may take a minute for the new job to show up on the screen. Try refreshing your browser window if you don't see it.
<details>
  <summary>Screenshots</summary>
  
  ![Trigger manual deploy](https://github.com/civiform/civiform/assets/195162/2f07f6d9-30be-4fb4-b7ea-d416cf9f84c2)

</details>

### To trigger a manual deploy from a branch other than main:

1. Log in to AWS. (If you are a Google employee, log in [here](https://civiform-staging.signin.aws.amazon.com/console). If you don't have a login, ask an Exygy employee to create one for you and add you to the `staging-admins` user group.)
1. Update the ["Trust Policy"](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/roles/details/civiform-staging-deploy-action?section=trust_relationships) in the `civiform-staging` AWS account to point to your branch.
1. Go to [`AWS Staging Deploy`](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy.yaml) under "Actions" and click the "Run workflow" dropdown.
1. Select your branch from the dropdown.
1. Select or unselect the "Runs probers when checked" box depending on if you would like prober tests to run (we recommend unselecting this box when debugging deploys to save time).
1. Click the green "Run workflow" button.
1. Once you are done testing deployments from your branch, reset the Trust Policy in AWS back to "main".

<details>
  <summary>Screenshots</summary>
  
  ![Trust policy](https://github.com/civiform/civiform/assets/195162/fa61f329-170a-46d4-bef7-c6bc0644e7d1)

  ![Edit trust policy](https://github.com/civiform/civiform/assets/195162/4c17f26c-c921-4b88-a3b4-ebe4f294b4c5)

  ![Select deploy branch](https://github.com/civiform/civiform/assets/195162/7c742254-67b3-4d91-9e55-a67b897f08ab)

</details>

## How to deploy from your local host

Clone the `civiform-staging-deploy` repo and run `bin/deploy-instance`.  This will provide you with an interactive chooser to determine which instance you'd like to deploy.  There is a similar script called `bin/setup-instance` if you need to set it up from scratch.  You'll be able to deploy any of the instances that have a config file in the repo.  You will need to set up your `~/.aws/credentials` file to point to the right account for the instance you are trying to deploy to. Contact an Exygy engineer if this is something you need to do, as you will need some secrets in this file.

## Setting up the ability to deploy via GitHub action
If you're adding a new demo site, add the config file to the list [here](https://github.com/civiform/civiform-staging-deploy/blob/1e93b10e70ab097460c86997ad79f99b7b2c2cae/.github/workflows/aws_deploy_demo.yaml#L12-L19) and [here](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_deploy_all_demos.yaml).

In the AWS console, log in to the staging/demo account, and then go to [IAM -> Identity Providers](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/identity_providers).
1. Click "Add provider".
2. Choose "OpenID Connect", enter https://token.actions.githubusercontent.com for the Provider URL and sts.amazonaws.com for the Audience.
3. Click "Get thumbprint".
4. Click "Add provider".
5. Click on the token.actions.githubusercontent.com provider.
6. Click "Assign role", leave "Create a new role" selected, and click "Next".
7. Leave "Web identity" selected, choose sts.amazonaws.com for the Audience. Enter "civiform" for the GitHub organization, and "civiform-staging-deploy" for the repository. Click "Next".
8. Choose "AdministratorAccess". Click "Next".
9. Enter a descriptive role name, like "civiform-demo-staging-deploy". Click "Create role".
10. Click on the new role to see its details. Copy the ARN shown for this role.

In the civiform-staging-deploy repo, go to Settings -> Secrets and variables -> Actions.  Add a new repository secret, named what you used when you updated the actions, like AWS_ROLE_ARN_DEMO, and use the value from step 10 above.

## How to check AWS logs (staging)

For Exygy employees, make sure your AWS account is set up with the *OrganizationAccountAccessRole*.  See [prerequisites document](Deploy-System-Prerequisites-and-Developer-Setup).

For all others, ask an Exygy employee to [create a user](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/users/create) for you in the `civiform-staging` AWS account and add you to the [staging-admins user group](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/groups/details/staging-admins?section=users) (screenshot instructions below). 

<details>
  <summary>Screenshots</summary>
  
  ![Add user](https://github.com/civiform/civiform/assets/195162/85c71442-ebcf-4aca-9bbf-af96cbaf5819)
  ![Add user to user group](https://github.com/civiform/civiform/assets/195162/a498d10d-00fc-4461-a8b2-17815145f1c1)
  ![Create user](https://github.com/civiform/civiform/assets/195162/dac264f3-c98e-40d6-b9b5-786d645fa3fa)

</details>

After securing a user account and logging in, follow this [link](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters/exygy-civiform/services/exygy-civiform-service/logs?region=us-east-1) or manually navigate with the steps below.

1. From the AWS Organizations Dashboard, enter ECS into the Search bar at the top of the page.
2. Click on “Elastic Container Service” from the list of results.
3. Click on “Clusters” in the left menu.
4. If the “exygy-civiform” cluster doesn’t appear in the list, select “N. Virginia” from the region dropdown menu at the top right.
5. Click on the “exygy-civiform” cluster.
6. Click on “exygy-civiform-service”.
7. Select the “Logs” tab.
8. Search for the desired logs by using the filter.
9. If you want more detailed logs, including stack traces, click on “View in CloudWatch”.
