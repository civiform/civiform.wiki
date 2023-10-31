
This page contains information for deploy system developers, which go beyond the initial one-off setup.
You should have worked through the [Prerequisites & dev setup](Deploy-System-Prerequisites-and-Developer-Setup) already
and know the difference between the repositories (`civiform-deploy`, `cloud-deploy-infra` and `civiform`) from the overview section.

The "Setup" section will take you through setup which you may have to revisit for each new change.
The "Most common developer flows" section contains all essential information to be able to do a first change.
We recommend coming back soon to "Optimizing your flow" and skim reading the tips and tricks section so you know
what information is provided when you need it.

## Setup

See the [Setup Repositories](Deploy-System-Prerequisites-and-Developer-Setup#setup-repositories) section in [Prerequisites and developer setup](Deploy-System-Prerequisites-and-Developer-Setup) for instructions on setting up your respositories for the first time.

## Most Common developer flows

### Running locally

The most common flow for developers is to run the deployment script on your local machine to test your changes to
the `cloud-deploy-infra` repository. To do this, create a configuration file for your deployment and then run
the setup script which pulls in the configuration values and applies them via Terraform to the deployment on your
chosen cloud provider (AWS is fully supported, Azure deployments are on pause).

You have two options here:

1. The first flow is similar to what a civic entity would do. From within the `civiform-deploy` repository, run
   [bin/setup](https://github.com/civiform/civiform-deploy/blob/main/bin/setup), which then calls
   [run.py](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/shared/bin/run.py).
   Because `run.py` is in a different repository, this requires development across different git repositories.
2. For the second flow, make changes in the `cloud-deploy-infra` repository and execute `run.py` from there.

#### Create CiviForm config (shared for both flows)

First you need a config file, which contains key value pairs to configure the deployment
(e.g. choice of cloud provider and infra, timezone settings, authentication provider etc).
Inside your `civiform-deploy` git repository and the branch you are working on, do the following:

1. Create a file named `civiform_config.sh` by copying [civiform_config.example.sh](https://github.com/civiform/civiform-deploy/blob/main/civiform_config.example.sh)
2. Modify `APP_PREFIX` to be unique, which is used as a prefix for all resources created. For example, you might use your username.

You can use the [AWS](https://github.com/civiform/civiform-staging-deploy/blob/main/aws_staging_civiform_config.sh) config file as an additional example.

TODO(#4324) complete the list of values that need to be changed as a minimal set for deployment to work (step 2).

### Flow 1: Running locally from within civiform-deploy (like operations at a civic entity would)

Once you have adapted the configuration file, you can run the deployment script.
Run the [bin/setup](https://github.com/civiform/civiform-deploy/blob/main/bin/setup) script from your `civiform-deploy` repository's root directory:

Setup will ask you to confirm multiple times and to provide secret values. You can enter random values and enter yes as needed.
At the end, the script should print the URL to your dev server!

Remember that if you have any changes in your `cloud-deploy-infra` repository which you would like to be visible in your deployment,
you must have gone through the git setup steps in the setup section above to ensure that the newest version is copied
from your `cloud-deploy-infra` repository to your `civiform-deploy` repository. Also, make to sure commit the changes to the relevant
branch in git before running the script.

### Flow 2 Running the deploy script from within civiform-deploy-infra

Running the deploy scripts from `civiform-deploy` as described above has the downside that you are developing across multiple git
repositories and need to keep them in sync. In most cases, you can avoid the extra abstraction layer by running the scripts
that [setup](https://github.com/civiform/civiform-deploy/blob/main/bin/setup) is calling directly in `cloud-deploy-infra`.
You can use the copy of `civiform_config.sh` that you have already created in `civiform-deploy` and pass it as a parameter to the run script:

TODO([#4324](https://github.com/civiform/civiform/issues/4324)) These steps are currently failing and need to be updated
¸
Use [run.py](https://github.com/civiform/cloud-deploy-infra/blob/main/cloud/shared/bin/run.py) with necessary parameters.

- To setup (run once): `cloud/shared/bin/run.py --command=setup --tag=latest --config=<path_to_config>`
- To deploy: `cloud/shared/bin/run.py --command=deploy --tag=latest --config=<path_to_config>`
- You can pass any Terraform command into the `--command` flag. For example: `cloud/shared/bin/run.py --command="terraform init" --tag=latest --config=<path_to_config>`

As before, setup will ask you to confirm multiple times and to provide secret values. You can enter random values and enter yes as needed.
At the end, the script should print the URL to your dev server!

#### Tear down

After you're done with your instance, please tear it down.

```
cloud/shared/bin/run.py --command=destroy
```

### Viewing local server changes in your deployment

In some cases you will want to see changes you made to your local server in your local deployment, such as testing that a configuration value that is supposed to change the UI is effective. The deployment scripts download the `civiform` image from DockerHub. Because the image will be run on AWS, it needs to be publically pullable and you can not use your local version directly. Instead, you have to build an image locally, publish it on DockerHub, then tell the deployment to use that image.

Please note that at the time of writing, this was only supported for Linux machines. If you're on a Mac, follow the instructions in the drop down below to set up an Ubuntu VM on AWS that will allow you to build a prod image.

___

<details>
<summary>Setting up an Ubuntu VM using AWS</summary>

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

___

#### Creating a DockerHub account

If you don't have a DockerHub acount yet, you can register [here](https://hub.docker.com/).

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

#### Pointing your deployment at your docker image

- Open [app.tf](https://github.com/civiform/cloud-deploy-infra/blob/66cc7db5d166b4069bc63dd1dea7cfa23ffce2a7/cloud/aws/templates/aws_oidc/app.tf#L37)
- Change the container image to `container_image              = “<your_dockerhub_username>/civiform:latest” ` or `"${var.civiform_image_repo}:<my-image-tag>"` if the image is on the shared civiform DockerHub account.
- Commit the change to `app.tf` to the `main` branch locally.

Note: If you're using an image tag rather than "latest", don't believe the terminal logs when they tell you they're deploying the latest snapshot.  For example, you may see:  `The provided tag "SNAPSHOT-71b8879-1698708014" does not reference a release tag and may not
    be stable. `, but it will actually deploy your image tag, in spite of what the logs say.

Note: If you are testing changes to `env-var-docs.json`, you will need to hardcode the commit sha with the changes [here](https://github.com/civiform/cloud-deploy-infra/blob/22f6ba121f19ba8b8a1db1200f9b7530d52f8cc5/cloud/shared/bin/lib/config_loader.py#L148). If you are testing changes to the `env-var-docs/parser-package` you will need to hardcode the commit sha with the changes [here](https://github.com/civiform/cloud-deploy-infra/blob/22f6ba121f19ba8b8a1db1200f9b7530d52f8cc5/cloud/shared/bin/run#L113).

### A typical full development cycle across 3 branches

This section describes a flow for implementing changes across all three repositories (`civiform-deploy`, `cloud-deploy-infra` and `civiform`).
You can skip some sections if you are not making changes to all three repositories.

#### Server changes

Make your Server changes (e.g. UI changes that depend on a config value reaching the server)

- Make your change in the `civiform` repository
- From the root of your `civiform` repository, build a Docker image with `docker build -t <your_dockerhub_name>/civiform:latest .`
- Push the image to DockerHub with `docker push <your_dockerhub_name>/civiform:latest`
- Check on DockerHub that the image is visible and has the correct timestamp

Make your deployment use the `civiform` image you created locally to view server changes

- In [app.tf](https://github.com/civiform/cloud-deploy-infra/blob/66cc7db5d166b4069bc63dd1dea7cfa23ffce2a7/cloud/aws/templates/aws_oidc/app.tf#L37) in the
  the `cloud-deploy-infra` repository, change the image you use with `container_image              = "<your_dockerhub_username>/civiform:latest" `
- `git add` and `git commit` your changes

#### Deployment system changes

Make your changes

- Navigate to the `cloud-deploy-infra` repository and implement your code changes

Double check that the setup script sees the changes

- Navigate to the `civiform-deploy` repository
- Ensure that your `checkout.sh` copies your changes from the correct git branch in `cloud-deploy-infra` (see [Prerequisites](Deploy-System-Prerequisites-and-Developer-Setup#setup-repositories))

#### Run the deployment script

Run the script from the `civiform-deploy` repository

- If you need to make any further changes to `civiform_config.sh`, do so.
- run `yes yes | bin/setup`

### Running the Python formatter

Before you push your change to git and ask for a review, format the code with the following command:

```
yapf --verbose --style='{based_on_style: google, SPLIT_BEFORE_FIRST_ARGUMENT:true}' -ir .
```

This formats all python files under the current directory and requires the installation of `yapf` as described
in the prerequisites section.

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

### Automating your manual flow via ~/.bashrc

TODO([#4324](https://github.com/civiform/civiform/issues/4324))

### Avoid having to enter values manually when running deploy scripts

TODO([#4324](https://github.com/civiform/civiform/issues/4324))

### Running individual Python files

TODO([#4324](https://github.com/civiform/civiform/issues/4324))

## Additional Tips and tricks

### Running more Terraform commands

If you need to run a Terraform command that's not exported in a script:

1. Run the `run.py` script to create tfvars from your config (otherwise you will need to populate them all by hand)
2. Use `chdir` to run commands directly

For example:

```
terraform -chdir=cloud/aws/templates/aws_oidc plan
```
