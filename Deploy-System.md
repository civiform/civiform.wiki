# Table of Contents
- [Technical Overview](#technical-overview)  
- [Prerequisites and developer setup](#prerequisites-and-developer-setup)  
  - [AWS](#aws)
  - [Azure](#azure)
- [Ongoing Development](#ongoing-development)  
- [Troubleshooting](#troubleshooting)  
- [Docker Deploys (On pause)](#docker-deploys-on-pause)  
- [Azure Deploys (On pause)](#azure-deploys-on-pause)


# Technical Overview

## Main technologies

Our deployment code is written using a combination of python and bash scripts. We use [Terraform](https://developer.hashicorp.com/terraform?ajs_aid=898c5f2a-e6b8-4392-905f-38550d114fdb&product_intent=terraform), an infrastructure as code tool, to define the infrastructure that a deployment requires. Deployment involves pulling an image from [DockerHub](https://hub.docker.com/r/civiform/civiform) and deploying it to a cloud provider. We currently only fully support [AWS](https://aws.amazon.com/) as a cloud provider. [Azure](https://azure.microsoft.com/en-us) deployments are on pause.

## Code locations

There are three repositories that you will need to be familiar with to work in our deployment system:
1. [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra) - Contains the majority of our deployment logic including Terraform configuration and python scripts.
2. [civiform-deploy](https://github.com/civiform/civiform-deploy) - Contains the config files and bash scripts that civic entities use to configure and deploy an instance. This repository is forked by the civic entity and is the only repository that a civic entity should be working with.
3. [civiform](https://github.com/civiform/civiform) - Contains the server code.

It’s important to note that changes in one repository are not automatically visible in the others. More detailed instructions for how to work across these three repositories are contained in [Setup Repositories](#setup-repositories).

> [!NOTE]
> Definitions for deployment variables are described in `variables.tf` files in `cloud-deploy-infra`. For example, deployment vars for AWS deploys are defined in [aws/templates/aws_oidc/variables.tf](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/aws/templates/aws_oidc/variables.tf). See [Adding new deployment-specific variables](#adding-new-deployment-specific-variables) for instructions on how to add deployment vars.

## Civic Entity Experience

We recommend having a solid understanding of the desired deployment experience for civic entities when working on the deployment system. As mentioned above, civic entities should only ever need the [civiform-deploy](https://github.com/civiform/civiform-deploy) repository. In order to trigger an initial deployment after forking the repository,, civic entities will need to:
1. Provide various configuration values in the `civiform_config.sh` file (see an example config for aws staging [here](https://github.com/civiform/civiform-staging-deploy/blob/main/aws_staging_civiform_config.sh))
2. Run [`bin/setup`](https://github.com/civiform/civiform-deploy/blob/main/bin/setup) to start the deployment. (Subsequent deployments are triggered by running [`bin/deploy`](https://github.com/civiform/civiform-deploy/blob/main/bin/deploy).)

The `bin/setup` script extracts the provided configuration, declares the required infrastructure using Terraform, and brings up the infrastructure and server on the cloud provider.

We recommend also having a look at the [initial deployment instructions](https://docs.civiform.us/it-manual/sre-playbook/initial-deployment) in the it-manual which contains instructions for the operations teams who are in charge of deploying a system for a civic entity. 

# Prerequisites and developer setup

This section contains instructions for the setup you should go through before you start development work on the deploy system.
It is intended as a step by step guide and you are encouraged to improve the documentation if any step is not straight forward in its current state.

Note: These steps are AWS specific as there are not any current production deployments using another cloud provider. Azure deployments are currently paused and Azure instructions here may not work. Please update the documentation accordingly as this changes.

## Quickstart Guide

1. Ensure you have all [required tooling](#install-required-tooling) installed.
2. [Create](#get-aws-user-and-account) and [configure](#configure-new-aws-account) an AWS account for your deployment.
3. Ensure you can connect to your AWS account via the [command line](#setup-aws-cli).
4. Fork [civiform-deploy](https://github.com/civiform/civiform-deploy), copy the `civiform_config.example.sh` file and rename it `civiform_config.sh`, and add [required values](#civiform-deploy) to `civiform_config.sh`.
5. Clone or set up a codespace for [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra) and setup your local forked copy of `civiform-deploy` to [track your changes](#cloud-deploy-infra) to `cloud-deploy-infra`.
6. Run `bin/setup` from the root of `civiform-deploy`.
7. To teardown/cleanup your instance, setup and run [AWS Nuke](#setup-aws-nuke).

## Install Required Tooling

- [Terraform CLI](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)
- [python3](https://www.python.org/downloads/) -- Deployment scripts are mostly written in python
- [pip](https://pip.pypa.io/en/stable/installation/) -- Package installer for python (note: pip is usually installed with python)
- [yapf](https://github.com/google/yapf#installation) -- Python formatter
- For AWS:
  - [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  - [aws-nuke](https://github.com/rebuy-de/aws-nuke) -- Used to cleanup/destroy AWS resources at the end of your work session
- For Azure:
  - [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)

## Get access to CloudFlare for DNS

We currently use [CloudFlare](https://dash.cloudflare.com) to manage DNS for our civiform.dev account where our staging and test instances live. Ask an Exygy engineer to invite you to the "dev-services@exygy.com" account in CloudFlare to gain access.

### How to manage DNS settings

1. When you [log in](https://dash.cloudflare.com), you will see two different accounts, the dev-services@exygy.com account, and a personal account that is automatically generated. Choose the dev-services@exygy.com account.
2. Go to Websites, then choose the civiform.dev domain.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/ab5a5545-e131-467d-ada0-933ca16d08a5)

</details>
3. Go to DNS -> Records.
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/144dfe2d-8ce5-4774-bb90-32e679b98ce9)

</details>
4. Follow instructions in other sections for adding CNAME entries as appropriate.

## AWS

### Get AWS User and Account

In AWS, a "user" and "account" are two different things.  
- Account: A container for AWS resources, and represents the top-level entity that owns and manages resources like EC2 instances, S3 buckets, and RDS databases. An AWS account is associated with a single identity, typically an email address, which serves at the root user of the account.
- User: An entity created within an AWS account under the Identity and Access Management (IAM) services. Users represent individual people or applications that need access to AWS resources. Users are identified by their unique user names within the AWS account (or within the IAM Identity Center in the root account, which is what we use).

To access the Exygy CiviForm instances, ask an Exygy engineer in the #eng-general channel to make you a user, and optionally, a development account to deploy your own test CiviForm instance into.

If you get a development account, please also add your account to be tracked through the resource checker, so you can be alerted if you accidentally forget not to tear down resources. The steps to do that will be:
* Create an [environment variable](https://github.com/civiform/civiform-staging-deploy/settings/environments) for the dev account that was created. Within that environment add the following environment secrets:
  * ACCOUNT_ID - set to the AWS account ID, which can be found below the account name in [AWS](https://d-9067ac8222.awsapps.com/start/#/)
  * SLACK_USER_ID - this ID can be found in slack by clicking on the user's full profile (by clicking on their name), navigating to the three dot menu, and clicking "Copy Member ID"
* Add the new account to the resource check [inputs](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_multiple_account_resource_check.yaml#L9) and [jobs](https://github.com/civiform/civiform-staging-deploy/blob/main/.github/workflows/aws_multiple_account_resource_check.yaml#L45) sections

### Configure new AWS Account

1. Navigate to your newly created dev account's [IAM page](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/home).

2. Click the "Create" button under "Account Alias" on the righthand sidebar.
<details>
  <summary>Screenshots</summary>

![Create Alias button](https://github.com/civiform/civiform/assets/195162/c7cb4f72-b1d6-4683-8f54-ba478ac0d70c)

</details>

3. Under "Preferred alias" input the name for your newly created dev account (eg. `jdoe-dev`) and click "Save changes". You will use this alias later when running `aws-nuke` to clear resources. AWS aliases must contain only lowercase letters, digits and hyphens and must be globally unique (if you get an error that the alias already exists, try another string).

<details>
  <summary>Screenshots</summary>

![Create Alias screen](https://github.com/civiform/civiform/assets/195162/6f4b37f7-5a47-4195-a64c-38798b45873c)

</details>

4. Navigate to the [Request certificate page](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/request). Keep the default "Request a public certificate" option selected and click the "Next" button.

<details>
  <summary>Screenshots</summary>

![Request public certificate page](https://github.com/civiform/civiform/assets/195162/a21678a4-2671-4663-9986-eee27b1f8eee)

</details>

5. Input the certificate details and click "Request": - Fully qualified domain name: Input `<your-dev-account-name>.civiform.dev` (eg. `jdoe-dev.civiform.dev`) - Validation method: Leave the default selection "DNS validation - recommended" selected. - Key algorithm: Leave the default selection "RSA 2048" selected.
<details>
  <summary>Screenshots</summary>

![Enter certificate details page](https://github.com/civiform/civiform/assets/195162/a2c9dcc6-bf5b-4e11-85b6-be832b30f01c)

</details>

6. You should be redirected to the [Certificates page](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/list) and there should be a banner at the top of the page that says "Successfully requested certificate with ID ...". Click "View certificate". This will take you to the certificate details page.
<details>
  <summary>Screenshots</summary>

![View certificate banner](https://github.com/civiform/civiform/assets/195162/afae9820-bf0e-43c6-9d67-84272a835cb9)

</details>

7. In the "Domains" section of the certificate details page, there should be a single row with `CNAME` listed under the "Type" column. The values in the "CNAME name" and "CNAME value" columns are used to validate that we control the domain (`civiform.dev`) requested by the certificate. Copy both the "CNAME name" and "CNAME value" column values somewhere for yourself temporarily, you will need them in the following steps.
<details>
  <summary>Screenshots</summary>

![Certificate details page](https://github.com/civiform/civiform/assets/195162/e281f53b-2f8f-4738-bdf8-42d683c668a5)

</details>

8. In a new tab, open the [civiform.dev DNS configuration page](https://dash.cloudflare.com/68220b9d8cff1abfc09573211e46d21d/civiform.dev/dns/records).
<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/e5d63da9-2b1e-4977-b4cf-b6df1cbde763)

</details>

9. Click "Add record".

10. Input the following details and click "Save":
    * Type: Select "CNAME"
    * Name: Input the value of the "CNAME name" column you copied in step 7 above.
    * Target: Input the value of the "CNAME value" column you copied in step 7 above.
    * Proxy status: Unchecked (DNS only)
    * TTL: Leave the default value "Auto"

<details>
  <summary>Screenshots</summary>

![image](https://github.com/civiform/civiform/assets/122842472/143f0a5e-b168-4bfd-9e4f-71ed88de82c3)

</details>

11. Navigate to the [Certificates page](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/list) in AWS. It will take a minute or two for AWS to see and validate the new CNAME record. Once the validation has succeeded, the "Status" column of the "Certificates" list should have a green checkmark and say "Issued".
<details>
  <summary>Screenshots</summary>

![Certificate successfully issued](https://github.com/civiform/civiform/assets/195162/bd4af2e6-aaf5-4d0c-9555-c51bc1547001)

</details>

### Setup AWS CLI

Using codespaces or running locally are the easiest ways to set up an environment to run deployment commands. Cloudshell can also be used (see docs [here](https://docs.civiform.us/it-manual/sre-playbook/initial-deployment/terraform-deploy-system#aws-notes-on-using-cloudshell-for-deployment)), but requires re-installing terraform and java each time the cloudshell is opened. If you plan to deploy more frequently, codespaces or running locally is recommended.

#### Using codespaces

1.  Open a codespace in the [staging deploy repository](https://github.com/civiform/civiform-staging-deploy)
2.  Run `aws configure sso`
    * Name your session, i.e. aws-deploy
    * Enter the start URL as https://d-9067ac8222.awsapps.com/start/
    * Enter the region as us-east-1
    * Press enter for the registration scopes prompt
    <details>
      <summary>Screenshots</summary>
      <img width="815" alt="aws configure sso" src="https://github.com/civiform/civiform/assets/86739416/fe55fd96-d3cf-43d9-b0be-933bbecf7d97">
    </details>
3.  Select the account you'd like to use
    <details>
      <summary>Screenshots</summary>
      <img width="619" alt="account selection" src="https://github.com/civiform/civiform/assets/86739416/be32a832-26b9-4e64-b611-0a4140b240eb">
    </details>
4.  Select the region and no need to select an output format (can just press enter), then name the profile
5.  Run `export AWS_PROFILE=`, with the value being whatever you named it in step 4
6.  You can now run any deploy commands under that AWS account

Note: if you'd like to change any of the settings or add profiles, you can run the `aws configure sso` command again or you can access the config file by running `sudo nano /home/vscode/.aws/config`

More aws cli commands can be found [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html).

#### Locally

1.  Create the credentials file

	- Run `mkdir -p ~/.aws; touch ~/.aws/credentials` in your terminal to create a config file for `aws-cli`.
	- Open the newly created credentials file and paste in the following template:

  	    ```ini
  	    [default]
  	    role_arn =
  	    source_profile = <name-of-parent-account>

  	    [<name-of-parent-account>]
  	    aws_access_key_id =
  	    aws_secret_access_key =
  	    ```

	- `<name-of-parent-account>` can be whatever you want to call it. We recommend naming it after your dev account's parent account eg. `civiform-dev` or `exygy-root`.

2.  Get the value for `role_arn` 
    - In your newly created dev account, go to [IAM->Roles->OrganizationAccountAccessRole](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/roles/details/OrganizationAccountAccessRole?section=permissions). 
    - Copy the ARN in the "Summary" section and paste this into the `aws-cli` config file you just created as the value for `role_arn`.
<details>
  <summary>Screenshots</summary>

![Copy ARN value](https://github.com/civiform/civiform/assets/195162/d50f5e94-e4cb-4c8f-8c72-cfa10b9b9fa2)

</details>

3. Get the value for `aws_access_key_id` and `aws_secret_access_key` 
    - Switch back to the AWS root account by clicking "Switch Back" from the dropdown menu in the upper right hand corner. 
    - Click on your user in the [Users page](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/users). 
    - Go to the "Security credentials" tab on your user details page. 
    - Scroll down to the "Access keys" section and click "Create access key" - Select "Command Line Interface (CLI)" from the options of "Access key best practices & alternatives", check the "I understand..." checkbox and click "Next" 
    - Add a description tag if you want to (not required) and click "Create access key" 
    - Copy the "Access key" and the "Secret access key" into your `aws-cli` config file as the values for `aws_access_key_id` and `aws_secret_access_key` respectively.
<details>
  <summary>Screenshots</summary>

![Security credentials screen](https://github.com/civiform/civiform/assets/195162/2d72b704-b4f7-42b3-9000-e9de36ef83c7)
![Create access key button](https://github.com/civiform/civiform/assets/195162/90f699d4-06db-4797-b12b-d6566013b70e)
![Select CLI from Access key best practices & alternatives](https://github.com/civiform/civiform/assets/195162/e12838ee-2033-4c0d-90dd-b7afca002eda)
![Set optional description tag](https://github.com/civiform/civiform/assets/195162/10d2ec9c-d955-402b-bfbf-0b548715c419)
![Copy access keys](https://github.com/civiform/civiform/assets/195162/3723f432-65df-43d0-ae9b-730eaac1c02b)

</details>

### Test AWS Authentication From Your Local Machine

1. Test that your local machine can authenticate to the root user account

   - Run `aws sts get-caller-identity --profile <name-of-parent-account>` in your terminal. Where `<name-of-parent-account>` is the name you specified in your `aws-cli` config file.
   - The output should look something like:
        ```json
        {
            "UserId": "...",
            "Account": "<root-account-number>",
            "Arn": "arn:aws:iam::<root-account-number>:user/<your-user-name>"
        }
        ```

2. Test that your dev account can authenticate with root user credentials on your local machine
   - Run `aws sts get-caller-identity` without passing in the `--profile` flag. This will use the `default` profile set in your `aws-cli` config file which, if set correctly, should use the access credentials from the root account but with your dev user role.
   - The output should look something like:
        ```json
        {
            "UserId": "...:botocore-session-...",
            "Account": "<your-new-dev-account-number>",
            "Arn": "arn:aws:sts::<your-new-dev-account-number>:assumed-role/OrganizationAccountAccessRole/botocore-session-..."
        }
        ```

### Setup AWS Nuke

> [!CAUTION]
> AWS Nuke is a destructive command. Improper use may cause data loss.

[AWS Nuke](https://github.com/ekristen/aws-nuke) is a package that makes it easy to remove all resources from an AWS account. You will want to run this at the end of each working session (at least at the end of each day so we don't leave resources running overnight) and anytime you need to cleanup your AWS account to test new changes. It is destructive, so it's very important to set up your config file correctly to only clear out resources from your dev account. Note that the original aws-nuke is now deprecated, and we use the fork by ekristen that is being actively maintained. Check out the [docs](https://ekristen.github.io/aws-nuke/) for more information about the inner workings of `aws-nuke`.

#### Codespaces

The [civiform-staging-deploy](https://github.com/civiform/civiform-staging-deploy/) codespace should have aws-nuke pre-installed, but if you're using a different codespace, you can check if aws-nuke is installed by running either install AWS nuke by running `/aws-nuke -h` or `aws-nuke -h`. If AWS nuke isn't installed, you can run the following commands to install it:

- wget -O aws-nuke-v3.17.3-linux-amd64.tar.gz https://github.com/ekristen/aws-nuke/releases/download/v3.17.3/aws-nuke-v3.17.3-linux-amd64.tar.gz
- tar -xzf aws-nuke-v3.17.3-linux-amd64.tar.gz
- sudo mv aws-nuke /aws-nuke
- sudo chmod u+x /aws-nuke
- run `aws-nuke -h` or `/aws-nuke -h` to validate correct install

There is a [nuke.yaml](https://github.com/civiform/civiform-staging-deploy/blob/main/nuke.yaml) file in the civiform-staging-deploy repository already, so all you need to do to nuke your dev resources is add your account number from AWS [within the file](https://github.com/civiform/civiform-staging-deploy/blob/main/nuke.yaml#L65).

To test your configuration setup, you can run `/aws-nuke nuke -c nuke.yaml` or `aws-nuke nuke -c nuke.yaml` to list all nukeable resources. You need to add the flag `--no-dry-run` to actually delete resources. When you want to clean your account, run `aws-nuke nuke -c nuke.yaml --no-dry-run`. You will be asked for confirmation twice and need to enter the account alias you chose when you created the account (eg. `jdoe-dev`). You may see error messages and `failed` messages as the script runs. These are generally safe to ignore as the error messages are related to `aws-nuke` attempting to delete resources for services we don't have set up, though you may consider updating the your (and the e2e) nuke.yaml file to filter out these resources to make the output cleaner. `failed` messages mean the script was unable to delete the resource, but it automatically retries until all specified resources are successfully deleted or retries too many times.

#### Locally

1. Download the correct binary for your machine's architecture/OS from the [aws-nuke repo](https://github.com/ekristen/aws-nuke/releases). Or on Mac run `brew install ekristen/tap/aws-nuke@3` (go [here](https://brew.sh/) to install Homebrew if you don't already have it).
2. If you downloaded the binary, unpack the tarball and move the `aws-nuke` binary somewhere in your shell's path.
3. Run `aws-nuke -h` to make sure it is installed correctly.
4. In the root directory of your local `civiform-deploy` repo, create a `nuke.yaml` file. Make sure to name the file `nuke.yaml` so it is ignored by `.gitignore`.
5. Add regions, blocklist, and accounts to the file. See the [nuke.yaml we use for e2e testing](https://github.com/civiform/cloud-deploy-infra/blob/main/e2e-test/nuke.yaml) for an example config setup (you will not need the lines that have something with `e2e` in them). Be sure to include the AWS root account number in the blocklist, along with any other subaccounts you want to protect (eg. the CiviForm Staging account if you are working out of Exygy's AWS account). If in doubt, ask NickB or another coworker for their `nuke.yaml` setup. Take care to update the ACMCertificate value to the correct domain for your cert or the script will delete it every time (not the end of the world, but definitely annoying), as well as the IAM options (except IAMOpenIDConnectProvider) in order to maintain proper SSO access to your account. 

6. To test your configuration setup, you can run `aws-nuke nuke -config nuke.yaml` to list all nukeable resources. You need to add the flag `--no-dry-run` to actually delete resources.
7. When you want to clean your account, run `aws-nuke nuke -c nuke.yaml --no-dry-run`. You will be asked for confirmation twice and need to enter the account alias you chose when you created the account (eg. `jdoe-dev`). You may see error messages and `failed` messages as the script runs. These are generally safe to ignore as the error messages are related to `aws-nuke` attempting to delete resources for services we don't have set up, though you may consider updating the your (and the e2e) nuke.yaml file to filter out these resources to make the output cleaner. `failed` messages mean the script was unable to delete the resource, but it automatically retries until all specified resources are successfully deleted or retries too many times.

Note: most civic entities don't use aws-nuke, so if there is part of the deployment workflow that fails and is only fixable by running aws-nuke, that part of the workflow should be updated

### Setup Repositories for AWS deploy

#### [civiform-deploy](https://github.com/civiform/civiform-deploy)

1. Fork [civiform-deploy](https://github.com/civiform/civiform-deploy) (name it something unique like `<your_first_name>-civiform-deploy`) and clone your forked copy to your local machine (if you aren't using codspaces).
2. `cd` into the repo and run `cp civiform_config.example.sh civiform_config.sh` in your terminal to copy the example config file into the config file you will be editing.
3. Set the following values in the newly created `civiform_config.sh` file:
   - `CIVIFORM_APPLICANT_AUTH_PROTOCOL="oidc"`
   - `SENDER_EMAIL_ADDRESS="<your_email_address>"`
   - `STAGING_PROGRAM_ADMIN_NOTIFICATION_MAILING_LIST="<your_email_address>"`
   - `STAGING_TI_NOTIFICATION_MAILING_LIST="<your_email_address>"`
   - `STAGING_APPLICANT_NOTIFICATION_MAILING_LIST="<your_email_address>"`
   - `BASE_URL="https://<your_dev_account_name>.civiform.dev"` (Note: This should be the same as the domain you set up when you [configured](https://github.com/civiform/civiform/wiki/Deploy-System#configure-new-aws-account) the AWS account.)
   - `STAGING_HOSTNAME="<your_dev_account_name>.civiform.dev"`
   - `APP_PREFIX="<your_dev_account_name>"` (Note: App prefix allows you to have more than one deployment in the same account. It can be set to whatever you want.)
   - `SSL_CERTIFICATE_ARN="<arn_of_the_SSL_cert>"` (Find the ARN by clicking into the Certificate ID on the [Certificates page](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/list) in AWS.)

#### [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra)

1. Create a codespace for [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra) or clone the repository onto your local machine.
2. Set your local copy of `civiform-deploy` to track your your changes in `cloud-deploy-infra`. There are two options for how to do this:
   - Track changes via a Github branch
       - Push your changes to a branch of `cloud-deploy-infra` on Github.
       - Update references to `main` in [checkout.sh](https://github.com/civiform/civiform-deploy/blob/main/bin/lib/checkout.sh) to point to your branch.
   - Track changes locally
       - Add and commit all changes to the main branch locally.
       - Set the `CLOUD_DEPLOY_INFRA_REMOTE` environment variable to override the location of the `cloud-deploy-infra` repo to your local clone by running `CLOUD_DEPLOY_INFRA_REMOTE=/path/to/cloud-deploy-infra bin/deploy` or `export CLOUD_DEPLOY_INFRA_REMOTE=/path/to/cloud-deploy-infra` if you would like for it to always apply.

### Try running `bin/setup` for AWS deploy

Before you run bin/setup, you can ensure that all the [correct dependencies](#install-required-tooling) are installed by running bin/doctor.

Note: You will need to run this script as the first step for any working session to create and launch your deployment instance.

1. From within your local fork of `civiform-deploy`, run `bin/setup` to kick off the setup script (or `bin/setup --config=<config file>` if you want to specify a different config file. At a very high level this script does the following things:
   - Creates a `checkout` folder in your local copy of `civiform-deploy` and pulls in the code from `cloud-deploy-infra` that contains all of the actual implementation for deployment.
   - Runs the scripts pulled in from `cloud-deploy-infra` to deploy the instance.
   - Creates an S3 bucket in Amazon in which to store resources.
   - Creates all of the resources specified in the Terraform config files in `cloud-deploy-infra`. (Note: this step is the same as running the `bin/deploy` script.) Terraform will prompt you to type "yes" several times to confirm creation of resources.
   - Automatically retries resource creation once because of a [known bug with Terraform and AWS](https://github.com/hashicorp/terraform-provider-aws/issues/19583)
   - Prompts you to create several secrets like for login integration credentials. These strings don't matter unless you are testing applicant authentication. They can also be changed later via the AWS console.
   - Starts the server.
   - Checks for service health.
   - If everything is successful, the script will print out `Server is available on url:....` and give you a url to add to your domain registrar.
2. Navigate to the url output by the script. You will receive an `SSL_ERROR_BAD_CERT_DOMAIN` error because the certificate is only valid for the domain you defined when you created it, but if you click "Advanced" on the error page it should give you an option to proceed anyway. Proceed through the warning and you should see your live site!!
3. Create a new record (or edit your existing record if you've done this before) in the [domain registrar](https://dash.cloudflare.com/68220b9d8cff1abfc09573211e46d21d/civiform.dev/dns/records) that points your dev url (eg. `jdoe-dev.civiform.dev`) to the server URL. Enter the following values into the new record and click "Save":

   - Host name: The domain name you set when requesting your certificate (step 5 in [Configure new AWS Account](#configure-new-aws-account) above)
   - Type: CNAME
   - TTL: 3600
   - Data: URL copied from script output (will look something like `jdoe-dev-civiform-lb-<some_numbers>.us-east-1.elb.amazonaws.com`)

   It can take up to 20 minutes for the DNS to propagate, so don't worry if you don't see it load right away.

Note: The admin interface will **only** work when using the `<your-dev-account-name>.civiform.dev` URL and will **not** work when using the `<your-dev-account-name>-civiform-lb-<some_numbers>.us-east-1.elb.amazonaws.com` URL. This is because the `FakeAdminClient` that we create for dev sites [only allows certain hosts](https://github.com/civiform/civiform/blob/46ab582a4c84b4ed43f53cb4636bd45f05cd3606/server/app/auth/FakeAdminClient.java#L52-L55) to have fake admins. The [allowed hosts include the official staging hostname](https://github.com/civiform/civiform/blob/46ab582a4c84b4ed43f53cb4636bd45f05cd3606/server/app/auth/FakeAdminClient.java#L34) but not the auto-generated URL from AWS. Be sure to update the domain registrar each time you deploy with the new `amazonaws.com` URL.

## Azure
### Setup

Note: Sometimes the deploy will fail unexpectedly and it’s not clear why. In these cases, re-running the script often resolves it.

1. Setup your [config.sh](https://github.com/civiform/civiform-deploy/blob/main/civiform_config.example.sh) file
    * You will get an error with CIVIFORM_MODE set to “prod” and CIVIFORM_VERSION set to “latest”. Fix this by setting CIVIFORM_MODE to “staging” or changing the CIVIFORM_VERSION to an explicit version number (eg. v3.0.0).
    * CIVIFORM_CLOUD_PROVIDER=”azure”
    * TERRAFORM_TEMPLATE_DIR="cloud/azure/templates/azure_saml_ses"
    * CIVIFORM_APPLICANT_AUTH_PROTOCOL="oidc"
    * BASE_URL="<your base url>" (eg. https://jdoe.civiform.dev)
    * STAGING_HOSTNAME=”<your base url without the protocol>” (eg. jdoe.civiform.dev)
    * AZURE_LOCATION must be eastus2 or you will get a subscription error. This is because our azure subscription is set up in that location, but if deploying in a different subscription, set this to the location for that subscription.
    * AZURE_LOG_STORAGE_ACCOUNT_NAME: This can be anything you want as long as it’s only letters and numbers. See config file for example.
    * AZURE_SUBSCRIPTION="4ef4ae1b-c966-4ac4-9b7c-a837ea410821"
    * AZURE_RESOURCE_GROUP: This can be anything you want but should be easy to find and remember.
Resources in Azure are organized into “resource” groups which makes it pretty easy to spin up and tear down individual deployments. Give your resource group an identifying name (eg. jane_doe). 
    * SAML_KEYSTORE_ACCOUNT_NAME: This can be anything you want as long as it’s only letters and numbers and between 3-24 characters long. See config file for example.
    * KEY_VAULT_NAME: This can be anything you want as long as it’s only letters and numbers, but it must be globally unique. See config file for example.
    * APPLICATION_NAME: This can be anything you want as long as it’s only letters and numbers and between 3-24 characters long. See config file for example.
    * CUSTOM_HOSTNAME: This should be the same as the value you set for BASE_URL without the protocol>” (eg. jdoe.civiform.dev)
2. Run az login in your command line to trigger the Azure login (install Azure cli tools if you need to using the guide [here](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-macos?view=azure-cli-latest))
    * Use [civiform-dev@exygy.com](mailto:civiform-dev@exygy.com) to log in (ping an Exygy employee if you need the credentials)
    * If prompted to confirm the email address with a verification code, send an email to [civiform-dev@exygy.com](mailto:civiform-dev@exygy.com) and look for the email to come in in the [civiform-dev Google group](https://groups.google.com/a/exygy.com/g/civiform-dev).
    * If you are getting subscription errors when logging in, run az logout in your terminal and login to Azure in your browser first. Then re-run az login in your terminal.
    * If prompted, select the default azure subscription - Azure subscription 1 (4ef4ae1b-c966-4ac4-9b7c-a837ea410821)
3. Run bin/setup (with --config=__file_name__ if the config file is named something other than civiform_config.sh)
4. Let the deploy run and enter “yes” when prompted
5. When prompted to generate the saml keystore file, follow the steps below:
    * You can leave the questions blank (eg. “What is your first and last name?”). Hit “enter” to get through them.
    * `Is CN=Unknown, OU=Unknown, O=Unknown, L=Unknown, ST=Unknown, C=Unknown correct?` type “yes”
6. You do not need to copy the certificate that is printed to the terminal. Press any key to continue
7. Let the deploy run and enter “yes” when prompted
8. If this is your first time setting up, the deploy will fail with “Error: creating/updating Custom Hostname Binding” because you need to add the DNS records in CloudFlare. Follow the steps below to resolve this error. (Note: For subsequent setups, you don’t need to add the TXT record — just need to update the DNS record with the correct app name for the CNAME record)
    * Grab the Custom Domain Verification id in Settings -> Custom Domains under the app service that was created (it will be named something like “yourappname-adjective-noun”).
    * Create a new DNS entry in [CloudFlare](https://dash.cloudflare.com/login):
        * Type: TXT record
        * Name: asuid.{CUSTOM_HOSTNAME} (Eg. asuid.jdoedev)
        * Content: the Custom Domain Verification Id you copied from Azure
<img width="1075" height="216" alt="image" src="https://github.com/user-attachments/assets/62ec8229-5616-404d-bb98-2ac6a7ed0bb8" />

    * Create a CNAME entry with CUSTOM_HOSTNAME as the key and the app service name {randomly-generated-app-name}.[azurewebsites.net](http://azurewebsites.net/) as the value. 

<img width="1257" height="156" alt="image" src="https://github.com/user-attachments/assets/17d0d6ec-01c6-4e98-8308-18ab719fb653" />

9. Run bin/setup again
10. Follow the instructions in the terminal to set the adfs client id, adfs discovery uri, and adfs secret value
    * Alternatively, you can skip auth setup for now and enter whatever you want for these values (eg. the string “test”), then go back later and update the correct values
11. Let the deploy run and enter “yes” when prompted
12. The deploy will spit out your app_service_default_hostname
    * app_service_default_hostname = "https://<jdoe-random-words>.[azurewebsites.net](http://azurewebsites.net/)"
13. Go to this URL to see your site! Your custom hostname (eg. jdoe.civiform.dev) should also work.

### Deploy

1. If you are not already logged in to Azure, run az login in your command line
2. Run `bin/deploy` and let the deploy run. Enter “yes” when prompted

### Tear Down
1. In Azure, click “Home” and then “Resource Groups” and click into your resource group
2. From your resource group click into the backup vault
3. In the side bar, under “Manage” click into the backup instance and delete it
    * Under “name” put “storage-backup-instance”
    * For “Reason” select “Other” 
    * Under “Comments” you can type whatever you want
4. In the side bar, under “Manage” click into the backup policy and delete it
5. Navigate back to your resource group
6. Delete everything in the resource group (this will take a little while)
7. Delete the resource group

# Ongoing Development

This section contains information for deploy system developers, which goes beyond the initial one-off setup. You should have worked through the [Prerequisites & dev setup](#prerequisites-and-developer-setup) already and know the difference between the repositories (`civiform-deploy`, `cloud-deploy-infra` and `civiform`) from the overview section.


## Viewing local server changes in your deployment

In some cases you will want to see changes you made to your local server in your local deployment, such as testing that a configuration value that is supposed to change the UI is effective. The deployment scripts download the `civiform` image from DockerHub. Because the image will be run on AWS, it needs to be publically pullable and you can not use your local version directly. Instead, you have to build an image locally, publish it on DockerHub, then tell the deployment to use that image.

### Build and push your image to DockerHub

There are two options for building and pushing your image to DockerHub:
1. **Build the image on GitHub**.
   1. Push a branch with your changes up to GitHub.
   1. Run [the `build-push-image-from-branch` GitHub Action](https://github.com/civiform/civiform/actions/workflows/build-push-image-from-branch.yml), specifying your branch in the "The name of the branch to build from" field.
   1. This action will push the new image to [the shared `civiform` DockerHub account](https://hub.docker.com/r/civiform/civiform/tags). The image name should be in the form `"DEV-${SHORT_SHA}-${DEV_BRANCH_NAME/\//-}"`, e.g. `"DEV-3e3716f-fix-bug-123"`. Find the image name and copy it for the next step.
2. **Build the image locally**.
   1. Build the Docker image locally using a build script.
   2. Push it to your personal DockerHub account. Expand the section below for instructions on how to do that.

<details>
  <summary>Using your personal DockerHub account</summary>

#### Creating a DockerHub account

If you don't have a DockerHub account yet, you can register [here](https://hub.docker.com/).

- Navigate to your DockerHub account at `https://hub.docker.com/u/<your_dockerhub_name>`,
- Click on "Repositories" at the top
- Click on "Create Repository"
- Follow the steps. In the following steps, we'll assume that you've named your repository `civiform` so that it will be available at `<your_dockerhub_name>/civiform`

#### Building your docker image locally

In your `civiform` repository you can override the docker tag namespace and build the prod image like this:

``` bash
NAMESPACE=<your_dockerhub_name> bin/build-prod
```

#### Pushing images to dockerhub

##### Create an access token

- Log into hub.docker.com
- Click on your name in the upper right-hand corner, then Account Settings
- Click on the security tab
- Click New Access Token, the value from this is the token you will use to push images

##### Build and push the image

Set these environment variables `DOCKER_HUB_USERNAME` and `DOCKER_HUB_ACCESS_TOKEN`

- `DOCKER_HUB_USERNAME` is your account username and may be different from your NAMESPACE
- `DOCKER_HUB_ACCESS_TOKEN` is an access token for your account

Either set them permanently in your shell or pass them in before calling the script like this:

``` bash
DOCKER_HUB_USERNAME=<your_dockerhub_username> \
DOCKER_HUB_ACCESS_TOKEN=<your_dockerhub_access_token> \
NAMESPACE=<your_dockerhub_name> \
PUSH_IMAGE=true \
bin/build-prod`
```
</details>

### Point your deployment at your docker image

- Set `CIVIFORM_VERSION` to the dev image name you just built (without `civiform:`) and run `bin/deploy`.

## Adding new deployment-specific variables

Sometimes, we'll need to add new variables for use in the deployment system.  Some examples of this are https://github.com/civiform/cloud-deploy-infra/pull/259/files and https://github.com/civiform/cloud-deploy-infra/pull/206/files.  These variables are not passed through to the CiviForm server, but are used for managing cloud resources via Terraform.  To add one:

1. Add the variable to [variable_definitions.json](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/aws/templates/aws_oidc/variable_definitions.json) in cloud/aws/templates/aws_oidc.  Set at least these fields:
    - required - Denotes if a value must be defined
    - secret - Set it to false. I think this was perhaps intended to denote if a value was a secret to be stored in the secrets manager, but we aren't using it that way right now.  See https://github.com/civiform/cloud-deploy-infra/pull/242/files for adding a secret.
    - tfvar - Set to true if it's a variable to be set in variables.tf used for the deployment system
    - type - The type of variable (e.g. string, bool, enum, integer etc.)
    - You may also provide a regex to validate the value against.
2. Add the variable to [variables.tf](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/aws/templates/aws_oidc/variables.tf), with a description. Add a default if it isn't a required variable.
3. Use the variable where appropriate in terraform manifests.

Note: there are ways of adding validation for variable values. See [here](https://github.com/civiform/cloud-deploy-infra/pull/277) for an example.

## Spinning up a VM to test deployments

You might need to spin up a VM to test deployments in a specific environment when debugging deployment issues, for example to mimic the environment of a Civic Entity that is running into issues with the deployment system. Follow the instructions below for spinning up a VM in AWS.

1. Sign in to AWS and switch to your dev account (this will make it easier to tear down using [AWS Nuke](https://github.com/civiform/civiform/wiki/Deploy-System-Prerequisites-and-Developer-Setup#setup-aws-nuke)). If you don't already have a dev account, follow the instructions [here](https://github.com/civiform/civiform/wiki/Deploy-System-Prerequisites-and-Developer-Setup#create-aws-account) to create a dev account and log in to it.

2. Under "Services" click "EC2"
<details>
<summary>Screenshots</summary>
<img width="900" alt="image" src="https://github.com/civiform/civiform/assets/24319951/1d5fd841-6450-4a7a-a18b-13cabef05d1b">
</details>

3. Click "Launch Instance"
<details>
<summary>Screenshots</summary>
<img width="594" alt="image" src="https://github.com/civiform/civiform/assets/24319951/342119ce-540d-404b-a8b1-9d223581f613">
</details>

4. Fill out the details for your VM instance:
    - Name - Can be anything
    - Application and OS Images (Amazon Machine Image) - Select "Ubuntu"
    - Instance Type - Set to "t2.medium".
    - Key pair - Click "Create new key pair" and name it whatever you want. Leave the default options selected (RSA and .pem) and click "Create key pair". This will automatically download it to your local machine.
<details>
<summary>Screenshots</summary>
<img width="619" alt="image" src="https://github.com/civiform/civiform/assets/24319951/c80f1c8b-c87d-42cc-b55b-7659d2bb3a1f">
</details>

5. Click "Launch instance". This will result in an error that prompts you to create a VPC and a subnet which is easier to do from here.
<details>
<summary>Screenshots</summary>
<img width="492" alt="image" src="https://github.com/civiform/civiform/assets/24319951/06bea421-9ad4-4173-876c-4553928ed025">

<img width="789" alt="image" src="https://github.com/civiform/civiform/assets/24319951/ab388d71-03a9-4a00-a43d-4d3a558c50b0">
</details>

6. In the error message, click the link to "create a new default VPC". This will open up a new tab where you will click "Create default VPC".
<details>
<summary>Screenshots</summary>
<img width="871" alt="image" src="https://github.com/civiform/civiform/assets/24319951/7cb7d208-d312-4ae5-8b61-b273a1fa9bb0">
</details>

7. After the VPC is created, return to your original tab and click the refresh arrow to the right of the VPC dropdown. That will automatically select the VPC you just created.

<details>
<summary>Screenshots</summary>
<img width="789" alt="image" src="https://github.com/civiform/civiform/assets/24319951/ab388d71-03a9-4a00-a43d-4d3a558c50b0">
</details>

8. Click the refresh arrow next to Subnet which will automatically set it to "No preference".

9. Under "Source type", you can set it to only accept traffic from your IP address. Leave the other selections as they are.
<details>
<summary>Screenshots</summary>
<img width="791" alt="image" src="https://github.com/civiform/civiform/assets/24319951/161405e4-9273-4b8f-b510-bae24abae007">
</details>

10. Click "Launch instance" again. This will create your EC2 instance.
<details>
<summary>Screenshots</summary>
<img width="492" alt="image" src="https://github.com/civiform/civiform/assets/24319951/06bea421-9ad4-4173-876c-4553928ed025">
</details>

11. On the "success" page, click "Connect to instance". Follow the instructions on the resulting page to connect to your instance. Running the "Example" command should work!
<details>
<summary>Screenshots</summary>
<img width="1334" alt="image" src="https://github.com/civiform/civiform/assets/24319951/c924db45-96f4-4078-9a9b-648f3e3b2e62">
<img width="833" alt="image" src="https://github.com/civiform/civiform/assets/24319951/af7ff494-e8d7-4652-83af-90235d89d0cb">
</details>

12. Once you've got your vm running in your terminal, follow [these instructions](https://docs.docker.com/engine/install/ubuntu/) to install Docker. Run all commands from your vm.

13. Clone the CiviForm repo onto your vm (`git clone https://github.com/civiform/civiform.git`) and checkout the branch your changes are on.

14. Follow the remaining instructions below for creating a DockerHub account, building the prod image (on your VM), and pushing it to your DockerHub account. Prepend all commands with `sudo` when running them on your vm (eg. `sudo docker login`, `sudo bin/build-prod`). Once the prod image is pushed to DockerHub, you can tear down your VM with aws-nuke and do the remaining steps locally (pointing your deployment at your Docker image and deploying).

</details>

## Optimizing your flow

### Running individual Python files

While you make changes to the deploy system, you may want to test your changes without having to run the whole deployment script.
This can optimize your workflow in some cases, but may not always be necessary (e.g. if the deploy scripts run your code very early).
The recommended way to try to run individual bits of our python code is to run the file via its tests. The second option is to run it directly.

In both cases you have to ensure that the file you are running is visible to Python.
The error you will get when Python can't find the files is usually something along the lines of `ModuleNotFoundError: No module named <someModule>`.
In this case, you have to add the current folder and its sub-folders to the existing `PYTHONPATH` by running the following from the command line:

`export PYTHONPATH=./cloud:$PYTHONPATH`

#### Running python code via tests:

This has a few advantages. You are not adding any code in the source and therefore don't have to remove it before running the whole deploy system. The code you write to run the file can often very easily serve as additional test coverage! Existing tests also often already contain code that executes the relevant lines (less work for you understanding and writing the code).

- If the file does not have tests yet, add a test file. Tests for other files can serve as an example. Our python tests are usually located in the same folder as the source code.
- Check if there is a test case that executes your code. The easiest way is to add a `print()` statement and see if gets printed. If no test case for the relevant lines exists, you can add a new one.
- Call the test with `python3 path/to/your/testfile`

Once you are done with your testing and experimenting, consider turning your temporary test into a real one to increase coverage (Woohoo! Extra tests with little extra effort!)

#### Running python code directly from the file

There are a couple of disadvantages to this approach. You have to remember to remove the code you are adding before running the full deploy script. You also have to write all the calls that run relevant bits yourself whereas tests often already do that for you.

- In the source code, create the objects and call the methods that you would like to be executed. In the example below, run the `load_config` method and the `tf_config_vars` method of the class `ConfigLoader` and print out the result. Add the following code to the end of the file that you will run afterwards.

```
 	config_loader = ConfigLoader()
 	validation_errors = config_loader.load_config("/Users/jhummel/Civiform/civiform-deploy/civiform_config.sh")
 	print(validation_errors)
 	tf_config_vars = config_loader.get_terraform_variables()
 	print(tf_config_vars)
```

- Run the code by calling `python3 path/to/your/file`

### Running more Terraform commands

If you need to run a Terraform command that's not exported in a script:

1. Run the `run.py` script to create tfvars from your config (otherwise you will need to populate them all by hand)
2. Use `chdir` to run commands directly

For example:

```
terraform -chdir=cloud/aws/templates/aws_oidc plan
```

# Troubleshooting

## Initial deployment with `bin/setup`
- If you get a certificate error like:

   ```
	Could not download https://raw.githubusercontent.com/civiform/civiform/1ce77bcb78a3161a9788004b4db255ca23eb07cb/server/conf/env-var-docs.json: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1000)>
	```

	Then it's likely that Python has not been fully set up on your machine. Try running `which python` (or `which python3`) to see if Python is installed. If it is installed, also try navigating to `/Applications/Python 3.x` and double-clicking on the `Install Certificates.command` file to run it (see [this SO post](https://stackoverflow.com/questions/68275857/urllib-error-urlerror-urlopen-error-ssl-certificate-verify-failed-certifica)).

- If you get an error message about "Amazon 3 already exists", this is likely because you have run the script before (possibly unsuccessfully) and some resources were created. Run `aws-nuke --config nuke.yaml --no-dry-run` to clear out all resources and try again.

- If you get error code 252 after setting the secret strings:

   ```
   subprocess.CalledProcessError: Command '['aws', '--region=us-east-1', '--output=json', 'secretsmanager', 'update-secret', '--secret-id={your-instance}-civiform_applicant_oidc_client_secret', '--secret-string=fake', 'oidc-client-secret']' returned non-zero exit status 252.
   ```
   
   Then you likely included some invalid characters in the secret strings that you set ([error 252 is a syntax error](https://awscli.amazonaws.com/v2/documentation/api/latest/topic/return-codes.html#:~:text=252%20%E2%80%93%20Command%20syntax%20was%20invalid,prevented%20the%20command%20from%20running)). Try sticking to alphabetic characters only when setting secrets.

- Sometimes the service health check will fail even though the service started up correctly. The service health check repeats every 30 seconds up to 60 times. This number is arbitrary (it is set [here](https://github.com/civiform/cloud-deploy-infra/blob/91ce382eef8f87804d72d8d1c0a74706b3b86aa5/cloud/aws/templates/aws_oidc/bin/aws_cli.py#L76) and sometimes the script will not receive the response it's expecting in the alloted time, even though the service has started up correctly. You can follow along with the service events by going to the Service URL that is output by the script directly before it starts checking for Service Health. If you see `Cluster not found.` errors, make sure you are logged into your newly created dev account in AWS and not the root account. Scroll down to events and, if you see an event like "service `<your_dev_service>` has reached a steady state", that means the deployment was successful. If the service health check times out, the script won't output the url you need to add to the domain registrar. You can find this url in AWS by navigating to `EC2 > Load balancers > <your_dev_lb>` and copying the DNS name under "Details" on that screen.
<details>
  <summary>Screenshots</summary>
 
![Copy DNS name](https://github.com/civiform/civiform/assets/195162/d69c2786-2da5-43a0-bbe4-df2d34c20923)

</details>

- The service health checks might also fail because something is wrong with the service. It could be a problem with the values set in `civiform_config.sh` or some other issue. To debug, go to the AWS Service URL output before the health checks, and click into the "Logs" tab to see the tasks that have run. From there, you can click into individual tasks and inspect the logs for those tasks.

## I can't see my changes in the deployment

Possible reasons when you are running the setup script from the `civiform-deploy` repository and your changes are in the `cloud-deploy-infra` repository:

- Your changes are not copied into your `civiform-deploy` repository from the correct branch in `cloud-deploy-infra`. Solution: check the steps in the [prerequisites](#setup-repositories) for working across git repositories.
- The changes in your `cloud-deploy-infra` repository are not committed in git. Solution: commit and run the scripts again.

Possible reasons for not seeing your Server changes in your deployment

- You are not using your custom image. Solution: follow the instructions for [Viewing local server changes in your deployment](#viewing-local-server-changes-in-your-deployment).

## Error acquiring the state lock

```
│ Error: Error acquiring the state lock
│
│ Error message: ConditionalCheckFailedException: The conditional request
│ failed
│ Lock Info:
│   ID:    	XXXXXXX
```

This could happen if you cancel a deployment manually either on local or in the github action.

To unlock, run:

```shell
 terraform -chdir=cloud/aws/templates/aws_oidc init
 terraform -chdir=cloud/aws/templates/aws_oidc force-unlock LOCK_ID

```

# Docker Deploys (On pause)

Work was started awhile ago to allow for deployments to use a Docker image of `cloud-deploy-infra` instead of pulling the code into the `checkout` directory of `civiform-deploy`. This work has not been completed and it's not fully functional yet, but here are the steps to run this flow as it stands currently.

Build a new docker image [civiform/civiform-cloud-deployment](https://hub.docker.com/r/civiform/civiform-cloud-deployment) on every commit to `cloud-deploy-infra` repo and use it to run commands.

A [Github action](https://github.com/civiform/cloud-deploy-infra/blob/main/.github/workflows/build_push_image.yaml) calls the [build script](https://github.com/civiform/cloud-deploy-infra/blob/main/bin/build-cloud-deployment) that uses [Dockerfile](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/cloud.Dockerfile).

In the image:

- All dependencies that we need, including versions of CLIs used, and python packages.
- Copy of cloud/ directory with the scripts to run.

In civiform-deploy:

1. When env variable `USE_DOCKER=true` it will call [run-from-docker](https://github.com/civiform/civiform-deploy/blob/main/bin/lib/run_from_docker) script.
2. We're passing env variables used to Authentication with cloud provider to the image.
3. `CIVIFORM_CLOUD_DEPLOYMENT_VERSION` is used as a tag to get image from Dockerhub.
4. Inside the image call [run.py](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/shared/bin/run.py).

# Azure Deploys (On pause)

Note: Azure deployments are currently paused and the information contained here may be out of date.

## Configuring Github Actions

Current actions need the following secrets:
 * ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }} Can be found in https://portal.azure.com/ under Subscriptions.
 * ARM_TENANT_ID: ${{ secrets.AZURE_SERVICE_PRINCIPAL_TENANT }} Can be found in https://portal.azure.com/ -> App registrations -> civiform-staging-deploy. Field: _Directory (tenant) ID_
 * ARM_CLIENT_ID: ${{ secrets.AZURE_SERVICE_PRINCIPAL_ID }} Can be found in https://portal.azure.com/ -> App registrations -> civiform-staging-deploy. Field: _Application (client) ID_
 * ARM_CLIENT_SECRET: ${{ secrets.AZURE_SERVICE_PRINCIPAL_PASSWORD }} Can be found in https://portal.azure.com/ -> App registrations -> civiform-staging-deploy -> Certificates and secrets -> New client secret.  

## Setup Login Radius For Local Development

Go to [Login Radius Dashboard](https://dashboard.loginradius.com/) and click the
existing civiform-staging app. Click into the Integration tab, and add a new
CiviForm integration. Choose the outbound SSO Saml.

From there add an app with "Sp initiated login" and pick a name (this gets put
into the config as `LOGIN_RADIUS_SAML_APP_NAME`).

To generate the private key for the form, run the following commands. Paste the
entire output into the dashboard under "Id Provider Certificate Key". This
creates a file in your current directory with your own private key, so make sure
you are not accidentally adding and pushing this to the GitHub repo.

```
openssl genrsa -out private.key 2048
cat private.key
```

For generating the cert, run the following commands. Paste the output into the
dashboard "Id Provider Certificate".

```
openssl req -new -x509 -key private.key -out certificate.cert -days 365 -subj /CN=civiform-staging.hub.loginradius.com
cat certificate.cert
```

"Service Provider Certificate" will be generated later while running setup.
Since this is a required field, you can use the following placeholder for now,
and update it later with the string generated during setup:

```
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
```

For the rest of the fields, you need to copy the details from a previous working
setup in login radius, so look back at the staging one to fill yours out.

## Troubleshooting

### Azure secret expired

#### Error

GitHub deploy action fails with the following message:

The provided client secret keys for app '***' are expired. Visit the Azure portal to create new keys for your app: https://aka.ms/NewClientSecret, or consider using certificate credentials for added security: https://aka.ms/certCreds.

#### Resolution

Create a new secret by logging into azure and going to: app registrations -> gh-actions-staging-deploy -> Certificates & secrets. On the secrets page, create a new secret and copy the value. Go to the [GitHub staging deploy secrets](https://github.com/civiform/civiform-staging-deploy/settings/secrets/actions) and update the `AZURE_SERVICE_PRINCIPAL_PASSWORD` with the value that was copied.

### Azure "SkuNotAvailable" Error

#### Error

`The requested size for resource is currently not available in location 'eastus'`

#### Resolution

Make sure you've upgraded Azure to a paid subscription. If you cannot create any
VMs (including in the Azure portal - no sizes are avalible, with error
NotAvailableForSubscription), you'll need to file a support request. Follow
[this help article](https://docs.microsoft.com/en-us/troubleshoot/azure/general/region-access-request-process)
to request access.

### Terraform already exists Error

#### Error

`A resource with the ID "/subscriptions/....." already exists`

#### Resolution

You may have already deployed to this project. Delete the resources in the azure
portal and try again.

### AWS CreateAccessKey limit

#### Error

`An error occurred (LimitExceeded) when calling the CreateAccessKey operation: Cannot exceed quota for AccessKeysPerUser: 2`

#### Resolution

Each AWS user can only generate 2 access keys (including the one used for the
CLI). Either delete an unused one, or create an additional user in the
[AWS IAM Console](https://console.aws.amazon.com).

### Azure access errors

#### Error

Various Azure permission errors.

#### Resolution

You must be added as both a contributor and owner in Azure. After a teammate
adds you, you must re-login since this doesn't refresh automatically.
Run `az logout` and `az login` to refresh your credentials.

## Tearing down

Use `terraform -chdir=cloud/azure/templates/azure_saml_ses destroy` to turn off
any cloud resources created and managed by terraform. The keystore and saml
storage buckets will need to be manually deleted in Azure.

