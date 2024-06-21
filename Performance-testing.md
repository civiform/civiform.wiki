# Performance Testing

## JMeter tests

We have [JMeter](https://jmeter.apache.org/) tests created and checked into GitHub [here](https://github.com/civiform/civiform/tree/main/load-test). Note that the submitApplicationReturnHome relies on certain program IDs and questions to be present, so you may need to update that test for your specific use case.

### Running JMeter tests

JMeter can be used for testing a lower level of concurrent users, since it is limited by the ability of one machine, but it is useful to be able to compare the results of running JMeter tests before / after a change that may add new database calls.

#### JMeter action

We set up a JMeter action in GitHub to allow developers to easily run a JMeter test, with various configuration options.

The tests are run against staging by default, but any CiviForm URL can be used instead if you have changes on a different deployed environment you’d like to test. Just note that some tests involve filling out programs, so those will only work if the program exists on the site you’re using for testing.

The two formats we allow the JMeter tests to be output in are csv and jtl. jtl is a JMeter extension, so when uploaded back into JMeter or other tools it provides various types of insights.

#### Locally

The easiest way to run the tests will be through the [GitHub action](https://github.com/civiform/civiform/actions/workflows/run_jmeter_test.yaml) since it doesn’t require any installation and you can specify your local site (i.e. localhost:9000) as the URL if you have a local instance up and running.

If you’d like to run the JMeter tests locally from your computer or a codespace (and not use the github action), you’ll want to install either Taurus or JMeter. JMeter is a bit of a heavier install, but it provides access to the GUI. If you don’t need access to the GUI, but want to run tests locally, you should only need Taurus.

To run using [JMeter](https://jmeter.apache.org/):
* Download and install [JMeter](https://jmeter.apache.org/download_jmeter.cgi)
  * For mac, run `brew install jmeter`
* Run `jmeter -n -t load-test/applicant_landing_page.jmx` or whatever file you want to test in the [load-test directory](https://github.com/civiform/civiform/tree/main/load-test)
  * You can specify optional parameters by [overriding](https://jmeter.apache.org/usermanual/get-started.html#override) certain properties. For example, you can put `-J civiformUrl=civiform-eng.civiform.dev` to run with civiform-eng. If you’re testing locally, you’ll likely want to replace the URL with localhost
  * If you don’t want a log file to be created, you can add `-j /dev/null`

To run using [Taurus](https://github.com/Blazemeter/taurus):
* [Install](https://github.com/Blazemeter/taurus?tab=readme-ov-file#installation-or-upgrade) by running `pip install bzt`
* Run `bzt load-test/applicant_landing_page.jmx` or whatever file you want to test in the [load-test directory](https://github.com/civiform/civiform/tree/main/load-test)
* Note that when running these files, taurus will create a bunch of files and directories, which can be annoying


### Creating and updating JMeter tests

In order to create and update JMeter tests, you can either edit the [jmx files](https://github.com/civiform/civiform/tree/main/load-test) directly, use the GUI by installing and [running](https://jmeter.apache.org/usermanual/get-started.html#running) jmeter on your computer, or use the [jmeter online editor](https://jmeter-plugins.org/editor/).

#### Downloading and running JMeter on a mac

To run JMeter on a mac, run the following commands:
* `brew install jmeter`
* Simply type `jmeter` in the terminal to open the GUI

## Load tests

Although JMeter tests will allow you to see if performance gets worse or better from a change, load testing allows you to understand performance at scale. 

It is also useful for determining which terraform configuration values should be used depending on a civic entity’s size. 

We’ve used the [AWS load testing solution](https://aws.amazon.com/solutions/implementations/distributed-load-testing-on-aws/) in order to simulate load, since it is easy to set up and allows for a simple interface for running load tests. 

### Setting up load test environment

Before running load tests, it is recommended to set up [monitoring](https://docs.civiform.us/it-manual/sre-playbook/monitoring) on the instance you’re testing to get more information about your tests.

We can configure the load testing setup to happen through terraform in the future, but for now, since we don’t make any customizations to the solution, we’ve done it through the UI. In order to set up the environment, you click “Launch in the AWS console” on the solution [page](https://aws.amazon.com/solutions/implementations/distributed-load-testing-on-aws/) (after logging in). Once created, there will be a public URL provided that you can navigate to to run the tests.

Once the URL is available, you can simply create a new load test through the UI, using a JMeter file downloaded from the [load-test github directory](https://github.com/civiform/civiform/tree/main/load-test). 

<img width="1220" alt="Load test UI" src="https://github.com/civiform/civiform/assets/86739416/41ce1b1c-1ab6-46d5-8e7e-10be6b680ede">

The name or description should note which jmeter test in the load test directory it is pointing to and have the date that it was downloaded, so we know which version of the test is running.

### Gathering test data

The UI of the load test environment shows the results, but in order to get load test results in bulk, you can go to DynamoDB in the AWS console where the load testing solution was deployed. You can click explore table items and then download the results to a CSV

<img width="576" alt="DynamoDB items" src="https://github.com/civiform/civiform/assets/86739416/19fde86c-715e-4a23-b10b-2608249510ad">

If you want to get a full picture of the instance’s behavior, it also can be helpful to look at the AWS resources of the instance you’re testing. 

In cloudwatch, you can download the ECS CPUUtilization, memory utilization, etc. If you’d like to build a report similar to the ones [here](https://drive.google.com/corp/drive/u/0/folders/1ZDAAE1OtgRCBRD0Hqkflmwi8DiD1Y-aE), you can use the resource response data templates ([example](https://docs.google.com/spreadsheets/d/1sXbDicjrzylFbYXyT6G_AXQsqMiJqpup6T_nW4vkpos/edit?resourcekey=0-hyNjX6txprbsdQdWPoihwg#gid=1694742953)) to paste in the AWS data and then copy over the report dates to get a list of metrics you can bring over to the spreadsheet you’re using.