# Table of Contents

- [Commonly Used CLI Commands](#commonly-used-cli-commands)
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

If you haven't already, please read our [code of conduct](https://github.com/civiform/civiform/blob/main/code_of_conduct.md)

# Commonly Used CLI Commands

> [!TIP]
> CiviForm developers were surveyed for the most commonly used CLI Commands for this project.
>
> Find the cheat sheet [here](https://github.com/civiform/civiform/wiki/Common-CLI-Commands).

# Setting up your environment locally
The following steps indicate how to run CiviForm locally on your computer (which shouldn’t be needed for most developers). Note that to run CiviForm, you will need to install docker or podman on your computer.

> [!TIP]
> These steps won't be needed if you're using [GitHub codespaces](https://github.com/civiform/civiform/wiki/github-codespaces)

> [!NOTE]
> These instructions assume a unix environment.

1. [Join GitHub](https://github.com/join).
2. [Install git](https://github.com/git-guides/install-git) on your machine.
3. [Configure an SSH key with your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh). We recommend not including the "UseKeychain yes" line or setting a password.
4. Install Docker or Podman:
   * Docker
     * On Mac
       1. Download [Docker Desktop](https://www.docker.com/get-started). 
       2. Run Docker Desktop and go to Preferences > Resources to increase max RAM for containers to at least 4GB (ideally 6GB), otherwise sbt compiles can get killed before completing and produce strange runtime behavior.
     * On Linux
       1. Install [Docker Engine](https://docs.docker.com/engine/install/#server) for your Linux distribution.
       2. Configure Docker to run in [Rootless Mode](https://docs.docker.com/engine/security/rootless). This will create generated files as the correct user, otherwise file permission issues occur.
    * Podman
      1. Follow the [Podman installation instructions](https://podman.io/docs/installation). You can stop following the instructions when they say to run `podman machine init`.
      2. Configure podman:

         **On Linux**:

         1. Enable the podman socket service for docker-compose to work:

         ```
         systemctl --user enable --now podman.socket
         ```

         Ensure that "docker.io" is the first entry in the `unqualified-search-registries` field of the `registries.conf` file. The system default is stored at `/etc/containers/registries.conf`.  On some distros like Fedora, the default is `unqualified-search-registries = ["registry.fedoraproject.org", "registry.access.redhat.com", "docker.io"]`.  This will not work because we do not publish the CiviForm containers to the fedora nor redhat repositories.  If the system default does not have "docker.io" as the first entry:

         1. Create the file in your home directory (could be somewhere else too):

         ```
         echo 'unqualified-search-registries = ["docker.io"]' > "${HOME}"/registries.conf
         ```

         2. Export the [CONTAINERS_REGISTRIES_CONF](https://docs.podman.io/en/stable/markdown/podman.1.html#containers-registries-conf) environment variable in your shell:

         ```
         echo "export CONTAINERS_REGISTRIES_CONF=${HOME}/registries.conf" >> ~/.bashrc
         ```

         **On MacOS**:

         1. Create a new Podman VM with a memory limit large enough to build CiviForm (at least 4GB, ideally 6GB):

         ```
         podman machine init --memory 6144
         ```

         2. Start the machine.  If you restart your computer, you will need to re-run this for podman to be available again:

         ```
         podman machine start
         ```

         3. Tell CiviForm scripts to use podman instead of docker:

            Use podman for just one run:

            ```
            USE_PODMAN_FOR_CIVIFORM=1 bin/run-dev
            ```

            Use podman by default (for bash):

            ```
            echo 'export USE_PODMAN_FOR_CIVIFORM=1' >> ~/.bashrc
            ```

            Use podman by default (for zsh):

            ```
            echo 'export USE_PODMAN_FOR_CIVIFORM=1' >> ~/.zprofile
            ```

5. Install [Docker Compose v2](https://github.com/docker/compose)
   1. Download the latest binary from the [releases](https://github.com/docker/compose/releases) for your OS and architecture.
   2. Move the binary to a directory in your shell's PATH (for example, moving the MacOS apple silicon binary to `~/.local/bin`) and rename it to `docker-compose`:

      ```
      mv ~/Downloads/docker-compose-darwin-aarch64 ~/.local/bin/docker-compose
      ```

   3. Make the binary executable:

      ```
      chmod u+x ~/.local/bin/docker-compose
      ```

6. Clone the CiviForm repo. This will create a copy of the codebase on your machine:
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

### Help with VSCode

**Troubleshooting VSCode**

* If source code isn't being indexed / symbols aren't found, you may need to clean the Java workspace. Trigger the command pallet and select `Java: Clean Java Language Server Workspace`
* If a new dependency is added, the `pom.xml` file may be out of date. You'll need to either add the dependencies manually, or re-run the bin/vscode-setup script to regenerate the file.
  * Here's a [guide to pom.xml setup](https://yongjie.codes/guides/java-play-sbt-on-vscode/) with the play framework

**Important files**

VSCode uses the following files

* server/pom.xml (maven dependencies for symbols)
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

**Note** Sometimes logging in as Civiform|Program admin leads to a `UnsupportedOperationException: You cannot create a fake admin unless you are running locally`. Try clicking on the "Log in" button and if you get an UberProxy error check to see if the google proxy is still enabled.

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

To create Questions and Programs that use them, you need to log in as a "Program and CiviForm Admin" through the "DevTools" button in the homepage http://localhost:9000/programs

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

Ready to start working on something? Go to our [Priority Backlog](https://github.com/orgs/civiform/projects/1/views/86) or the [Current Sprint](https://github.com/orgs/civiform/projects/1/views/68) and look for unassigned issues in the "Ready for development" column, or look for issues marked with the "Good first issue" label, and ping Rocky and Shreya with what you're picking up!