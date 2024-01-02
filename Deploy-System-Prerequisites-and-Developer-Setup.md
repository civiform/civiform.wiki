
This page contains instructions for the setup you should go through before you start development work on the deploy system.
It is intended as a step by step guide and you are encouraged to improve the documentation if any step is not straight forward in its current state.

Note: These steps are AWS specific as there are not any current production deployments using another cloud provider. Azure deployments are currently paused and Azure instructions here may not work. Please update the documentation accordingly as this changes.

## Install Required Tooling

- [Terraform CLI](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [python3](https://www.python.org/downloads/) -- Deployment scripts are mostly written in python
- [pip](https://pip.pypa.io/en/stable/installation/) -- Package installer for python (note: pip is usually installed with python)
- [yapf](https://github.com/google/yapf#installation) -- Python formatter
- [aws-nuke](https://github.com/rebuy-de/aws-nuke) -- Used to cleanup/destroy AWS resources at the end of your work session

## Get AWS Account Access

- Ask your employer to create an AWS root account for you.
- In #deployment-eng, ask to be added to the list of Users for civiform.dev in [Google Domains](https://domains.google.com)

## Setup AWS Account

### Create AWS Account

1. Log in to your company's AWS account and navigate to the [AWS Organizations page](https://us-east-1.console.aws.amazon.com/organizations/v2/home/accounts).

2. Click the 'Add an AWS account' button.
<details>
  <summary>Screenshots</summary>

![Add AWS account from AWS Organizations page](https://github.com/civiform/civiform/assets/195162/670be88c-4c80-4577-a5ef-8fa62872d0fa)

</details>

3. Input the new account details and click "Create AWS account" - AWS account name: input your dev account name (for example `jdoe-dev`) - Email address of the account's owner: input your email address - IAM role name: leave the default of 'OrganizationAccountAccessRole'.
<details>
  <summary>Screenshots</summary>

![Add AWS account details](https://github.com/civiform/civiform/assets/195162/8276d1de-4740-4f1e-9e35-20c43adb98ce)

</details>

4. Account creation will take a minute or two. Once it is created, you will see it listed on the [AWS Organizations page](https://us-east-1.console.aws.amazon.com/organizations/v2/home/root).

5. Once the account is created, copy the account number somewhere for yourself temporarily. You will need it to log in to the new account and configure it.
<details>
  <summary>Screenshots</summary>

![Newly created AWS account in Organizational structure list](https://github.com/civiform/civiform/assets/195162/648c8b14-b079-459f-a86f-1900508f5bc5)

</details>

6. (For Exygy employees only) Move the newly created dev account so that it is nested inside the `civiform-dev` folder via the following steps: - Select the checkbox for the new account. - Click the "Actions" dropdown. - Select "Move" under the "AWS account" section in the dropdown. - On the following screen, select the `civiform-dev` folder and then click the "Move AWS account" button.
<details>
  <summary>Screenshots</summary>

![Move newly created AWS account - part 1](https://github.com/civiform/civiform/assets/195162/4117cfce-47bb-437f-b002-5993e40a5350)
![Move newly created AWS account - part 2](https://github.com/civiform/civiform/assets/195162/ed949360-cf94-446b-90a3-287ea32b6deb)

</details>

### Log in to your new dev AWS Account

1. From any screen in the AWS Console, click the drop down in the upper right hand corner and click "Switch role".
<details>
  <summary>Screenshots</summary>

![Switch role dropdown](https://github.com/civiform/civiform/assets/195162/cb346e8e-a726-4043-8c76-2146a8fd353d)

</details>

2. Click "Switch Role" on the next screen.
<details>
  <summary>Screenshots</summary>

![Switch role screen](https://github.com/civiform/civiform/assets/195162/ae882e75-814d-47d4-8ebc-7de2239e6561)

</details>

3. Input the following details and click "Switch Role": - Account: Input the account number for your new dev account (copied in step 5 above). - Role: Input "OrganizationAccountAccessRole" - Display Name: Input the dev account name you created when making the account (e.g `jdoe-dev`)
<details>
  <summary>Screenshots</summary>

![Switch role details](https://github.com/civiform/civiform/assets/195162/94431872-0c13-4c14-9f53-218c4cb69114)


</details>

4. Verify that you are now viewing the newly created account by navigating to the [IAM dashboard](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/home) and making sure that the Account ID listed in the sidebar on the right matches the account ID for your newly created dev account.
<details>
  <summary>Screenshots</summary>

![Check new dev account number](https://github.com/civiform/civiform/assets/195162/cf758873-4444-49a4-a95e-21c0c7cf8464)

</details>

Note: You only have to log in to your dev account one time. After that, it will be listed under "Role history" in the drop down in the upper right and you will be able to easily toggle back and forth between accounts by clicking on the role in that menu.

<details>
  <summary>Screenshots</summary>

![Role history in dropdown](https://github.com/civiform/civiform/assets/195162/839416de-ebeb-401a-a51a-b634aaf9ed4d)

</details>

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
</details
![Create Alias screen](https://github.com/civiform/civiform/assets/195162/6f4b37f7-5a47-4195-a64c-38798b45873c)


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

8. In a new tab, open the [civiform.dev DNS configuration page](https://domains.google.com/registrar/civiform.dev/dns) and click "Manage custom records".
<details>
  <summary>Screenshots</summary>

![Manage civiform.dev dns records](https://github.com/civiform/civiform/assets/195162/5c97f496-3d41-4ae5-83fd-8270d95d739c)

</details>

9. Scroll to the bottom of this 
list and click "Create new record" (note: the UI is a little buggy you might have to click this twice to get an empty row to appear).
<details>
  <summary>Screenshots</summary>
  
![Create new dns record](https://github.com/civiform/civiform/assets/195162/4dab75c8-5d05-40bc-b353-687aa8a439f2)

</details>

10. Input the following details into the new row and click "Save": - Host name: Input the value of the "CNAME name" column you copied in step 7 above. Remove the `civiform.dev` part at the end of the string. Google Domains automatically appends this to whatever you enter. If you do not remove it, you will add a CNAME record for `<random_id>.<dev-account>.civiform.dev.civiform.dev` which is incorrect. - Type: Select "CNAME" - TTL: Leave the default value "3600" - Data: Input the value of the "CNAME value" column you copied in step 7 above.
<details>
  <summary>Screenshots</summary>

![Save new record details](https://github.com/civiform/civiform/assets/195162/70c86be0-08d8-4dd6-9273-b2e2f1383dba)

</details>

11. Navigate to the [Certificates page](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/list) in AWS. It will take a minute or two for AWS to see and validate the new CNAME record. Once the validation has succeeded, the "Status" column of the "Certificates" list should have a green checkmark and say "Issued".
<details>
  <summary>Screenshots</summary>

![Certificate successfully issued](https://github.com/civiform/civiform/assets/195162/bd4af2e6-aaf5-4d0c-9555-c51bc1547001)

</details>

## Setup AWS CLI

1.  Create the credentials file

    - Run `mkdir -p ~/.aws; touch ~/.aws/credentials` in your terminal to create a config file for `aws-cli`.
    - Open the newly created credentials file and paste in the following template:

      ```
      [default]
      role_arn =
      source_profile = <name-of-parent-account>

      [<name-of-parent-account>]
      aws_access_key_id =
      aws_secret_access_key =
      ```

    - `<name-of-parent-account>` can be whatever you want to call it. We recommend naming it after your dev account's parent account eg. `civiform-dev` or `exygy-root`.

2.  Get the value for `role_arn` - In your newly created dev account, go to [IAM->Roles->OrganizationAccountAccessRole](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/roles/details/OrganizationAccountAccessRole?section=permissions). - Copy the ARN in the "Summary" section and paste this into the `aws-cli` config file you just created as the value for `role_arn`.
<details>
  <summary>Screenshots</summary>

![Copy ARN value](https://github.com/civiform/civiform/assets/195162/d50f5e94-e4cb-4c8f-8c72-cfa10b9b9fa2)

</details>

3. Get the value for `aws_access_key_id` and `aws_secret_access_key` - Switch back to the AWS root account by clicking "Switch Back" from the dropdown menu in the upper right hand corner. - Click on your user in the [Users page](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/users). - Go to the "Security credentials" tab on your user details page. - Scroll down to the "Access keys" section and click "Create access key" - Select "Command Line Interface (CLI)" from the options of "Access key best practices & alternatives", check the "I understand..." checkbox and click "Next" - Add a description tag if you want to (not required) and click "Create access key" - Copy the "Access key" and the "Secret access key" into your `aws-cli` config file as the values for `aws_access_key_id` and `aws_secret_access_key` respectively.
<details>
  <summary>Screenshots</summary>
![Security credentials screen](https://github.com/civiform/civiform/assets/195162/2d72b704-b4f7-42b3-9000-e9de36ef83c7)
![Create access key button](https://github.com/civiform/civiform/assets/195162/90f699d4-06db-4797-b12b-d6566013b70e)
![Select CLI from Access key best practices & alternatives](https://github.com/civiform/civiform/assets/195162/e12838ee-2033-4c0d-90dd-b7afca002eda)
![Set optional description tag](https://github.com/civiform/civiform/assets/195162/10d2ec9c-d955-402b-bfbf-0b548715c419)
![Copy access keys](https://github.com/civiform/civiform/assets/195162/3723f432-65df-43d0-ae9b-730eaac1c02b)
</details>

## Test AWS Authentication From Your Local Machine

1. Test that your local machine can authenticate to the root user account

   - Run `aws sts get-caller-identity --profile <name-of-parent-account>` in your terminal. Where `<name-of-parent-account>` is the name you specified in your `aws-cli` config file.
   - The output should look something like:
     ```
     {
         "UserId": "...",
         "Account": "<root-account-number>",
         "Arn": "arn:aws:iam::<root-account-number>:user/<your-user-name>"
     }
     ```

2. Test that your dev account can authenticate with root user credentials on your local machine
   - Run `aws sts get-caller-identity` without passing in the `--profile` flag. This will use the `default` profile set in your `aws-cli` config file which, if set correctly, should use the access credentials from the root account but with your dev user role.
   - The output should look something like:
     ```
     {
         "UserId": "...:botocore-session-...",
         "Account": "<your-new-dev-account-number>",
         "Arn": "arn:aws:sts::<your-new-dev-account-number>:assumed-role/OrganizationAccountAccessRole/botocore-session-..."
     }
     ```

## Setup AWS Nuke

AWS Nuke is a package that makes it easy to remove all resources from an AWS account. You will want to run this at the end of each working session (at least at the end of each day so we don't leave resources running overnight) and anytime you need to cleanup your AWS account to test new changes. It is destructive, so it's very important to set up your config file correctly to only clear out resources from your dev account. Check out the [README for the `aws-nuke` repository](https://github.com/rebuy-de/aws-nuke) for more information about the inner workings of `aws-nuke`.

1. Download the correct binary for your machine's architecture/OS from the [aws-nuke repo](https://github.com/rebuy-de/aws-nuke/releases). Or on mac run `brew install aws-nuke` (go [here](https://brew.sh/) to install Homebrew if you don't already have it).
2. If you downloaded the binary, unpack the tarball, rename the binary to `aws-nuke` and put it somewhere in your shell's path.
3. Run `aws-nuke -h` to make sure it is installed correctly.
4. In the root directory of your local `civiform-deploy` repo, create a `nuke.yaml` file. Make sure to name the file `nuke.yaml` so it is ignored by `.gitignore`.
5. Add regions, account-blocklist, and accounts to the file. See the [nuke.yaml docs](https://github.com/rebuy-de/aws-nuke#usage) for an example config setup. Be sure to include the AWS root account number in the account-blocklist, along with any other subaccounts you want to protect (eg. the CiviForm Staging account if you are working out of Exygy's AWS account). If in doubt, ask a coworker for their `nuke.yaml` setup. Take care to update the ACMCertificate value to the correct domain for your cert or the script will delete it every time (not the end of the world, but definitely annoying). The config file will look different depending on the AWS root account you are using, but should end up looking something like:

   ```
   regions:
       - us-east-1
       - global

   account-blocklist:
       - "<account_number_1_to_blocklist>" # Description of account number 1
       - ... additional accounts to blocklist if have them ...

   accounts:
       "<your_new_account_number>":
           filters:
               ACMCertificate:
                   - property: "DomainName"
                   value: "<your_user_name>.civiform.dev"
               IAMRole:
                   - "OrganizationAccountAccessRole"
               IAMRolePolicyAttachment:
                   - "OrganizationAccountAccessRole -> AdministratorAccess"
   ```

6. To test your configuration setup, you can run `aws-nuke --config nuke.yaml` to list all nukeable resources. You need to add the flag `--no-dry-run` to actually delete resources.
7. When you want to clean your account, run `aws-nuke --config nuke.yaml --no-dry-run`. You will be asked for confirmation twice and need to enter the account alias you chose when you created the account (eg. `jdoe-dev`). You may see error messages and `failed` messages as the script runs. These are generally safe to ignore as the error messages are related to `aws-nuke` attempting to delete resources for services we don't have setup. `failed` messages mean the script was unable to delete the resource, but it automatically retries until all specified resources are successfully deleted.

## Setup Repositories

### [civiform-deploy](https://github.com/civiform/civiform-deploy)

1. Fork [civiform-deploy](https://github.com/civiform/civiform-deploy) (name it something unique like `<your_first_name>-civiform-deploy`) and clone your forked copy to your local machine.
2. `cd` into the repo and run `cp civiform_config.example.sh civiform_config.sh` in your terminal to copy the example config file into the config file you will be editing.
3. Set the following values in the newly created `civiform_config.sh` file:
   - `CIVIFORM_APPLICANT_AUTH_PROTOCOL="oidc"`
   - `SENDER_EMAIL_ADDRESS="<your_email_address>"`
   - `STAGING_PROGRAM_ADMIN_NOTIFICATION_MAILING_LIST="<your_email_address>"`
   - `STAGING_TI_NOTIFICATION_MAILING_LIST="<your_email_address>"`
   - `STAGING_APPLICANT_NOTIFICATION_MAILING_LIST="<your_email_address>"`
   - `BASE_URL="https://<your_dev_account_name>.civiform.dev"` (Note: This can be anything you want it to be, but should be similar to something a civic entity might use so it can pass some validation checks in the CiviForm app. Using your dev account name works.)
   - `STAGING_HOSTNAME="<your_dev_account_name>.civiform.dev"`
   - `APP_PREFIX="<your_dev_account_name>"` (Note: App prefix allows you to have more than one deployment in the same account. It can be set to whatever you want.)
   - `SSL_CERTIFICATE_ARN="<arn_of_the_SSL_cert>"` (Find the ARN by clicking into the Certificate ID on the [Certificates page](https://us-east-1.console.aws.amazon.com/acm/home?region=us-east-1#/certificates/list) in AWS.)

### [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra)

1. Clone [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra) onto your local machine.
2. Set your local copy of `civiform-deploy` to track your local copy of `cloud-deploy-infra`.
   - Set the `CLOUD_DEPLOY_INFRA_REMOTE` environment variable to override the location of the `cloud-deploy-infra` repo to your local clone. You can either do this inline with a command, such as
   ```
   CLOUD_DEPLOY_INFRA_REMOTE=/path/to/cloud-deploy-infra bin/deploy
   ```
   - Or, you can set it in your shell to have it always apply
   ```
   export CLOUD_DEPLOY_INFRA_REMOTE=/path/to/cloud-deploy-infra
   ```

## Try running `bin/setup`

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
3. If you want to, you can create a new record in the [domain registrar](https://domains.google.com/registrar/civiform.dev/dns) that points your dev url (eg. `jdoe-dev.civiform.dev`) to the server URL. Enter the following values into the new record and click "Save":

   - Host name: The domain name you set when requesting your certificate (step 5 in [Configure new AWS Account](#configure-new-aws-account) above)
   - Type: CNAME
   - TTL: 3600
   - Data: URL copied from script output (will look something like `jdoe-dev-civiform-lb-<some_numbers>.us-east-1.elb.amazonaws.com`)

   It can take up to 20 minutes for the DNS to propagate, so don't worry if you don't see it load right away.

Note: The admin interface will **only** work when using the `<your-dev-account-name>.civiform.dev` URL and will **not** work when using the `<your-dev-account-name>-civiform-lb-<some_numbers>.us-east-1.elb.amazonaws.com` URL. This is because the `FakeAdminClient` that we create for dev sites [only allows certain hosts](https://github.com/civiform/civiform/blob/46ab582a4c84b4ed43f53cb4636bd45f05cd3606/server/app/auth/FakeAdminClient.java#L52-L55) to have fake admins. The [allowed hosts include the official staging hostname](https://github.com/civiform/civiform/blob/46ab582a4c84b4ed43f53cb4636bd45f05cd3606/server/app/auth/FakeAdminClient.java#L34) but not the auto-generated URL from AWS. Be sure to update the domain registrar each time you deploy with the new `amazonaws.com` URL.

Troubleshooting:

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

- Sometimes the service health check will fail even though the service started up correctly. The service health check repeats every 30 seconds up to 20 times. This number is arbitrary and sometimes the script will not receive the response it's expecting in the alloted time, even though the service has started up correctly. You can follow along with the service events by going to the Service URL that is output by the script directly before it starts checking for Service Health. If you see `Cluster not found.` errors, make sure you are logged into your newly created dev account in AWS and not the root account. Scroll down to events and, if you see an event like "service `<your_dev_service>` has reached a steady state", that means the deployment was successful. If the service health check times out, the script won't output the url you need to add to the domain registrar. You can find this url in AWS by navigating to `EC2 > Load balancers > <your_dev_lb>` and copying the DNS name under "Details" on that screen.
<details>
  <summary>Screenshots</summary>
  
![Copy DNS name](https://github.com/civiform/civiform/assets/195162/d69c2786-2da5-43a0-bbe4-df2d34c20923)

</details>
- The service health checks might also fail because something is wrong with the service. It could be a problem with the values set in `civiform_config.sh` or some other issue. To debug, go to the AWS Service URL output before the health checks, and click into the "Logs" tab to see the tasks that have run. From there, you can click into individual tasks and inspect the logs for those tasks.

TODO([#4324](https://github.com/civiform/civiform/issues/4324)) Determine what of the remaining documentation below should be moved and what can be deleted.

## Setup AWS Account

TODO([#4324](https://github.com/civiform/civiform/issues/4324)) Clean up and move the direct checkout vs using docker into the developer guide because it contains instructions that will be needed more than once. Document why the two options exist and when to choose which.

TODO([#4324](https://github.com/civiform/civiform/issues/4324)) Remove the documentation below this line once we have better alternatives.

### Before running scripts

1. Required to be installed: bash, python, cloud provider CLIs.
2. User needs to be authenticated with cloud provider.
   - AWS: run `aws configure` or export `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
   - Azure (currently paused): run `az login`

## Development setup for development across git branches

Most deployment system changes happen in the cloud-deploy-infra repository. The deployment script however is located in the civiform-deploy repository.Therefore additional steps have to be taken so changes made to the cloud-deploy-infra repository are visible when you run the setup.py script:

### Option 1: Direct checkout

Use git to copy a part of the cloud-deploy-infra repository into the civiform-deploy repository before running the setup.sh script:

All scripts currently do the following:

1. Source civiform config which exports variables to ENV.
2. Require `CIVIFORM_CLOUD_DEPLOYMENT_VERSION` to be set. This determines which version is getting checked out in the next step.
3. Checkout remote repo (see [checkout.sh](https://github.com/civiform/civiform-deploy/blob/main/bin/lib/checkout.sh)) into checkout/ folder.
4. Call [run.py](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/shared/bin/run.py)

### Option 2: Updating checkout branch

In cloud-deploy-infra, push the branch you're working on to github and push up commits that you'd like to test.

In your forked civiform-deploy repo, update any references of `main` in your [checkout.sh](https://github.com/civiform/civiform-deploy/blob/main/bin/lib/checkout.sh) file to the branch of cloud-deploy-infra you're working on.

### Option 3: Using Docker (preferred going forward, but not fully ready yet)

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

### Get access

You will need to reach out to team members to get accounts for the following:

For AWS:

- AWS account
- (optional) Auth0 Civiform-Staging

For Azure (currently paused):

- Azure (must be added as a contributor AND owner)
- AWS account (yes, we use it in Azure deploy)
- (optional) Login Radius Civiform-Staging
