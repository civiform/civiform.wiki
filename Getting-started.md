# Table of Contents

- [Commonly Used CLI Commands](#commonly-used-cli-commands)
- [Using GitHub Codespaces](#using-github-codespaces)
- [Setting up your environment locally](#setting-up-your-environment-locally)
  - [A note on IDEs](#a-note-on-ides)
    - [Running SBT](#running-sbt)
    - [Configuring IntelliJ](#configuring-intellij)
    - [Configuring VSCode](#configuring-vscode)
- [Running a local server](#running-a-local-server)
  - [Pull Docker images (one-time)](#pull-docker-images-one-time)
  - [Setting up routing for local testing](#setting-up-routing-for-local-testing)
  - [Seeding the development database](#seeding-the-development-database)
  - [Help! It's not working!](#help-its-not-working)
- [Running tests](#running-tests)
  - [Running java unit tests](#running-java-unit-tests)
  - [Running typescript unit tests](#running-typescript-unit-tests)
  - [Running browser tests](#running-browser-tests)
- [Creating fake data](#creating-fake-data)
- [Debug logging](#debug-logging)
- [Running Coverage](#running-coverage)
- [Running the formatter](#running-the-formatter)
- [What's next?](#whats-next)


This guide helps you get started running and interacting with a local development server and tests.

If you are a full-time SWE, first visit [New Full Time SWE Onboarding Material](https://github.com/civiform/civiform/wiki/New-Full-Time-SWE-Onboarding-Material).

# Commonly Used CLI Commands

> [!TIP]
> CiviForm developers were surveyed for the most commonly used CLI Commands for this project.
>
> Find the cheat sheet [here](https://github.com/civiform/civiform/wiki/Common-CLI-Commands).

# Using GitHub Codespaces

We set up GitHub Codespaces with a built-in configuration to allow developers to get started working on CiviForm without downloading any code or software.

In order to start working on CiviForm, simply go to the GitHub repository, make sure you're logged into your GitHub account, click “Code” and create a codespace.

<details>
  <summary>Screenshot</summary>

![Create a codespace](https://github.com/civiform/civiform/assets/86739416/8bf0d7a5-7d16-424e-b798-78f2baa001ef)

</details>

Codespaces are currently supported via VSCode in the browser or on your desktop. (IntelliJ is potentially coming soon, but it is still in beta). We recommend using the desktop version, as it's generally faster, and most contributors use it (leaving the browser-based version mostly unsupported at the moment).

VSCode will show hundreds of compile errors like "controllers.routes cannot be resolved". You can ignore this [known issue](https://github.com/civiform/civiform/issues/7098) for now (or feel free to try fixing it :)).

Once in a codespace, you can navigate to the terminal and run any of the [common commands](https://github.com/civiform/civiform/wiki/Common-CLI-Commands) to allow you to test and run CiviForm code changes. You can also access the codespace CLI on your local terminal through [gh_codespace_ssh](https://cli.github.com/manual/gh_codespace_ssh). You will just need to [authenticate the CLI](https://cli.github.com/manual/gh_auth_login) first.

By default, the codespace won't save terminal history when it is stopped and started again. In order to save this history, you'll need to add the following to the .bashrc file in the codespace (by running `nano ~/.bashrc`, `vi ~/.bashrc` or through file -> open folder):
<details><summary>See code</summary>

```
# Append history to a file in the persistent storage volume
export HISTFILE="$HOME/.bash_history"
# Ensure unlimited history size
export HISTSIZE=-1 
export HISTFILESIZE=-1
```

And these were recommended as well:

```
# Don't put duplicate lines or lines stating with a space in history.
HISTCONTROL=ignore

# append to the history file, don't overwrite it.
shopt -s histappend
```
</details>

> [!NOTE]
> The .bashrc file gets reset when the codespace is rebuilt, so this will need to be re-added upon a rebuild. Rebuilding should only be necessary if there are updates to the devcontainer. If you'd like to keep your history before rebuilding, you can use [cp](https://cli.github.com/manual/gh_codespace_cp) to copy from `~/.bash_history`
>

Additionally, the codespace will automatically install extensions, such as docker and java tools. If you find there are other extensions that would be beneficial, please add them to the [devcontainer.json file](https://github.com/civiform/civiform/blob/main/.devcontainer/devcontainer.json), so all contributors can benefit from them.

> [!NOTE]
> When using codespaces, it is recommended to only create one at a time and stop your containers whenever you aren’t using them to not use extra compute resources. Codespaces time out after 30 minutes of inactivity by default; you can [configure this limit](https://docs.github.com/en/codespaces/setting-your-user-preferences/setting-your-timeout-period-for-github-codespaces) if you'd like.
>
> If you use multiple containers at one time, we will hit the codespace limit faster.

Note that stopping a container is different from deleting a container. If you want to keep the data you’ve added to your local civiform instance, you should keep using the same container and switch branches within the container. Deleting a container will have the same effect as starting from scratch with the docker resources.

To manually stop a codespace, you can: 
1. From within the codespace, click on the codespace name (bottom left) and select "Stop current codespace" from the menu options. <details><summary>Screenshot</summary>![Stopping codespace from codespace menu](https://github.com/civiform/civiform/assets/86739416/2caefef1-90a6-4d6e-9c8e-506e7672a5b9)</details>
2. From within the codespace, type command shift P and search "Stop codespace" to find the same option. <details><summary>Screenshot</summary>![Stopping codespace after command shift P](https://github.com/civiform/civiform/assets/86739416/205778b0-5ba9-41ca-9898-f0419d0a8495)</details>
3. From the github repository page, click the code dropdown and select stop codespace in the menu there. <details><summary>Screenshot</summary>![Stopping codespace from repository menu](https://github.com/civiform/civiform/assets/86739416/fb14afc9-34a3-4e12-b127-31b8ca974cc2)</details>

> [!TIP]
> The [Github CLI](https://cli.github.com/) makes it easy to start, stop, launch, and ssh into codespaces, with commands like `gh codespace ssh`.

> [!TIP]
> You can bring your VS Code settings and dotfiles into your codespace with Settings Sync or setting up a dotfiles repo. More at [Personalizing GitHub Codespaces for your account](https://docs.github.com/en/codespaces/setting-your-user-preferences/personalizing-github-codespaces-for-your-account)


The following steps indicate how to run CiviForm locally on your computer (which shouldn’t be needed for most developers). Note that to run CiviForm, you will need to install docker on your computer.

# Setting up your environment locally

Note: these steps won't be needed if you're using [GitHub codespaces](https://github.com/civiform/civiform/wiki/Getting-started#using-github-codespaces)

Note: these instructions assume a unix environment.

Start here! This step is a prerequisite for everything that follows, even if you only want to interact with a local server without pushing changes.

1. [Join GitHub](https://github.com/join).
2. [Install git](https://github.com/git-guides/install-git) on your machine.
3. [Configure an SSH key with your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh). We recommend not including the "UseKeychain yes" line or setting a password.
4. Install Docker
   * On Mac
     * Download [Docker Desktop](https://www.docker.com/get-started). 
     * Run Docker Desktop and go to Preferences > Resources to increase max RAM for containers to at least 4GB (ideally 6GB), otherwise sbt compiles can get killed before completing and produce strange runtime behavior.
   * On Linux
     * Install [Docker Engine](https://docs.docker.com/engine/install/#server) for your Linux distribution.
     * Configure Docker to run in [Rootless Mode](https://docs.docker.com/engine/security/rootless). This will create generated files as the correct user, otherwise file permission issues occur.
     * Install Docker compose v2 by following [these instructions](https://docs.docker.com/compose/cli-command/#install-on-linux).
5. Clone the CiviForm repo. This will create a copy of the codebase on your machine:
   1. Open a terminal and navigate to the directory you'd like the copy of the CiviForm codebase to live.
   2. In that directory, run the following (and/or refer to [this guide](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)):

       ```
       git clone git@github.com:civiform/civiform.git
       ```

## A note on IDEs

### Running SBT

You may use whichever IDE you prefer, though _DO NOT_ use the IDE's built-in sbt (Scala Build Tool) shell if it has one. Instead, run `bin/sbt` to bring up an sbt shell inside the Docker container. The sbt shell allows you to compile, run tests, and run any other sbt commands you may need

### Configuring IntelliJ

The easiest way to get IntelliJ to index the project correctly is to install the Scala plugin and open the project by specifying the [build.sbt](https://github.com/civiform/civiform/blob/main/server/build.sbt) file in IntelliJ's open existing project dialog. If this isn't done correctly IntelliJ probably won't load library code correctly and will complain that it can't find symbols imported from libraries.

This setup will only include the files under (.../server), therefore, if you would like to edit other files under .../civiform, you need to add additional modules manually:

* Go to File/Project Structure, 
* Select modules 
* Ensure `civiform-server` and `sources` are selected in second and third column,
* Click on + on the right handside to add all folders under civiform except "server" to the content roots 

If you still have trouble getting some symbols to show (such as `routes` packages), try the following, in order:

1. Go to Project Structure and add `target` to your Sources in the `civiform-server` Module.
2. Go to the sbt shell **within IntelliJ** and run `compile`.
3. Go to Preferences, then "Languages and Frameworks", then "Scala". Switch Error Highlighting from "Built-in" to "Compiler".

### Configuring VSCode

Note: this section only applies to VSCode outside of Codespaces.

**Setup**

1. Install the following extensions:
    * [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
    * [Scala Syntax (official)](https://marketplace.visualstudio.com/items?itemName=scala-lang.scala)
    * [Scala (Metals)](https://marketplace.visualstudio.com/items?itemName=scalameta.metals)
2. Run `bin/vscode-setup` to generate a pom.xml file that allows VSCode to resolve dependencies
3. Open the workspace file `civiform.code-workspace` in VSCode
4. Metals automatically detects the project. Click `Import Build` at the prompt. 
<img width="676" alt="Screen Shot 2022-05-06 at 9 28 17 AM" src="https://user-images.githubusercontent.com/1870301/167177672-45594f16-cfea-4f8c-845d-8c266443acc3.png">

5. Choose `sbt` at the prompt for multiple build definitions. 
<img width="665" alt="Screen Shot 2022-05-06 at 9 51 24 AM" src="https://user-images.githubusercontent.com/1870301/167177704-cc3c290f-5cda-4776-88f5-a88573af3662.png">


**Troubleshooting**

* If source code isn't being indexed / symbols aren't found, you may need to clean the Java workspace. Trigger the command pallet and select `Java: Clean Java Language Server Workspace`
* If a new dependency is added, the `pom.xml` file may be out of date. You'll need to either add the dependancies manually, or re-run the bin/vscode-setup script to regenerate the file.
  * Here's a [guide to pom.xml setup](https://yongjie.codes/guides/java-play-sbt-on-vscode/) with the play framework

**Important files**

VSCode uses the following files

* server/pom.xml (maven dependancies for symbols)
* server/.settings/\*. (generated by `sbt eclipse`)
* civiform.code-workspace (opens the top level directory, and server)

# Running a local server

**Note:** the project makes heavy use of shell scripts for development tasks. Run `bin/help` to see a list of them.

## Pull Docker images (one-time)

By default, many shell scripts start by calling bin/pull-image to download the latest versions of Docker images needed for development. This adds runtime to every execution, and will fill up your disk pretty quickly (each image is 1-2GB and they are updated regularly).

To save this time and disk space, first run bin/pull-image yourself:

```
bin/pull-image
```

Then, set `USE_LOCAL_CIVIFORM=1` in your environment to turn this step off, e.g.:

```
echo "export USE_LOCAL_CIVIFORM=1" >> ~/.bashrc
```

If you need to force a refresh of the docker images in the future, run:
```
USE_LOCAL_CIVIFORM=0 bin/pull-image
```

## Run the server

1.  To run the application, navigate to the `civiform` directory you created when you cloned the repo and run the following:

    ```
    bin/run-dev
    ```

    To run the application using Azure instead of AWS, run:

    ```
    bin/run-dev –-azure
    ```

    This will start up a dev instance of the application that uses Azurite, the Azure emulator, instead of local stack, the AWS emulator. This script sets an environment variable, `STORAGE_SERVICE_NAME` telling the application to run using the Azure emulator instead of AWS.

    **Warning**: There's a [known issue](https://github.com/civiform/civiform/issues/2230) where you may encounter a compile loop, the most reliable way to address that is to do `bin/sbt clean` before the above.

2. Once you see "Server started" in your terminal (it will take some time for the server to start up), you can access the app in a browser at http://localhost:9000. If you're using VSCode in your browser, localhost:9000 won't work; instead find the Ports panel, right click on the Forwarded Address next to port 9000, and click "Open in Browser". Be patient on the initial page load since it will take some time for all the sources to compile.

    If you want to use the Log In flow see [those instructions](https://github.com/civiform/civiform/wiki/Authentication-Providers#testing) which include a one-time setup too.

    The `bin/run-dev` script uses `docker-compose` (see [`docker-compose.yaml`](https://github.com/civiform/civiform/blob/main/docker-compose.yml)). It enables Java and Javascript hot-reloading: when you modify most files, the server will recompile and restart. This is pretty time-consuming on first page load, but after that, it's not so bad.

**Note** Sometimes logging in as Civiform|Program admin leads to a `UnsupportedOperationException: You cannot create a fake admin unless you are running locally`. Running `bin/sbt clean` and then restarting your local server as a first step. It could also mean OIDC port is not yet ready so wait a bit and check again. 

### Setting up routing for local testing

For login and file upload to work with your local server, you need to edit your `/etc/hosts` file to include the following:

```
127.0.0.1 dev-oidc
127.0.0.1 azurite
127.0.0.1 localhost.localstack.cloud
# Required for test AWS S3 buckets
127.0.0.1 civiform-local-s3.s3.localhost.localstack.cloud
127.0.0.1 civiform-local-s3-public.s3.localhost.localstack.cloud
```
This provides a local IP route for the 'dev-oidc', 'azurite', and 'localstack' hostnames.

## Seeding the development database

Creating questions and programs in CiviForm is a bit time consuming to do manually with the UI, so in dev mode there is a controller action that generates several for you. You can access this feature at `localhost:<port number>/dev/seed`.

## Help! It's not working!

We know setting up a development environment can have some snags in the road. If something isn't working, check out our [Troubleshooting](https://github.com/civiform/civiform/wiki/Troubleshooting) guide or reach out on [Slack](https://join.slack.com/t/civiform/shared\_invite/zt-niap7ys1-RAICICUpDJfjpizjyjBr7Q).

# Running tests

This section will help you run CiviForm unit and browser tests in a basic way. For more information on _writing_ and _debugging_ these tests, check out the [Testing](https://github.com/civiform/civiform/wiki/Testing) guide.

## Running java unit tests

To run the java unit tests (includes all tests under [test/](https://github.com/civiform/civiform/tree/main/server/test)), run the following:

```
bin/run-test
```

If you'd like to run a specific test or set of tests, and/or save sbt startup time each time you run the test(s), use the following steps. This is recommended for developer velocity.

1.  Bring up an sbt shell inside the Docker container by running:

    ```
    bin/sbt-test
    ```
2.  Run any sbt commands! For example:

    ```
    testOnly services.question.types.QuestionDefinitionTest
    
    testOnly services.question.types.QuestionDefinitionTest -- -z getQuestion*

    test
    ```
    
## Running typescript unit tests

To run the unit tests in [app/assets/javascripts](https://github.com/civiform/civiform/tree/main/server/app/assets/javascripts), run the following:

```
bin/run-ts-tests
```

If you'd like to run a specific test or set of tests, run the following:

```
bin/run-ts-tests file1.test.ts file2.test.ts
```

## Running browser tests

To run the browser tests (includes all the [Playwright](https://playwright.dev) tests in [`civiform/browser-test/src/`](https://github.com/civiform/civiform/tree/main/browser-test/src), there are two steps:

1.  Bring up the local test environment using the AWS emulator. Leave this running:

    ```
    bin/run-browser-test-env
    ```

2.  Once you see "Server started" in the terminal from the above step, in a separate terminal run the tests in a docker container:

    ```
    bin/run-browser-tests
    ```

The [Testing guide](https://github.com/civiform/civiform/wiki/Testing#functional-browser-tests) has more details on browser tests.

# Creating fake data

To create Questions and Programs that use them, you need to log in as a "Program and CiviForm Admin" through http://localhost:9000/loginForm .

You can return to that screen to switch to a Guest user and back again to an Admin as needed.

# Debug logging

You can change the logging levels by editing [conf/logback.xml](https://github.com/civiform/civiform/blob/main/server/conf/logback.xml). This can help get a deeper understanding of what the server is doing for development.

# Running Coverage

To generate coverage report, run the following:
   
  ```
    bin/run-test-coverage
  ```

Navigate to server/code-coverage/report/html/index.html and see the detailed report of the code coverage data and also dig deep to see how much your implemented classes are covered.

# Running the formatter

To format your code, run:

```
bin/fmt
```

By default, this will format any files that have diffs compared to `origin/main`. Diffing against `origin/main`, however, can have a lot of noise if you haven't synced in a while. You can run this against a different diffbase with:

```
bin/fmt -d <diffbase>
```

For example:
```
# Diff against your local main branch:
bin/fmt -d main

# Diff against a specific commit:
bin/fmt -d <commit ID>

# Diff against the current commit:
bin/fmt -d HEAD

# Diff against the previous commit:
bin/fmt -d HEAD^
```

# What's next?

To learn more about how to make code contributions, head to [Technical contribution guide](https://github.com/civiform/civiform/wiki/Technical-contribution-guide).

To learn about the CiviForm tech stack and standards, head to [Technology overview](https://github.com/civiform/civiform/wiki/Technology-overview) and [Development standards](https://github.com/civiform/civiform/wiki/Development-standards).