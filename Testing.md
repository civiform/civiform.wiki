# Table of Contents
- [What to test](#what-to-test)  
- [Java unit tests](#java-unit-tests)  
  - [Attaching a debugger to unit tests](#attaching-a-debugger-to-unit-tests)  
  - [Using the `@VisibleForTesting` annotation](#using-the-visiblefortesting-annotation)  
  - [Controller tests](#controller-tests)  
  - [View tests](#view-tests)  
- [TypeScript unit tests](#typescript-unit-tests)  
- [Functional browser tests](#functional-browser-tests)
  - [Running browser tests](#running-browser-tests)
  - [Guidelines for functional browser tests](#guidelines-for-functional-browser-tests)
    - [Browser test reliability](#browser-test-reliability)
    - [Screenshot diffing](#screenshot-diffing)
    - [De-randomizing](#de-randomizing)
    - [Axe accessibility tests](#axe-accessibility-tests)
    - [HTMX](#htmx)
  - [Debugging browser tests](#debugging-browser-tests)
    - [Playwright's UI mode](#playwright-ui-mode)
    - [Local debug mode](#local-debug-mode)
    - [Debugging failed GitHub actions](#debugging-failed-github-actions)
    - [Running probers locally against staging](#running-probers-locally-against-staging)
  - [Running and Debugging in VS Code](#running-and-debugging-in-vs-code)
    - [Run and debug outside of Docker](#run-and-debug-outside-of-docker)
    - [Run inside of Docker](#run-inside-of-docker)
  - [Using Playwright Trace Files](#using-playwright-trace-files)
    - [Downloading Trace Files](#downloading-trace-files)
    - [Viewing Traces](#viewing-traces)
      - [View trace files on Playwright's Trace Website](#view-trace-files-on-playwrights-trace-website)
      - [View traces on local playwright server](#view-traces-on-local-playwright-server)
- [Manual accessibility testing](#manual-accessibility-testing) 
- [Test naming conventions](#test-naming-conventions)

This guide offers best practices for writing unit and browser tests for
CiviForm, as well as debugging tips and practices.

# What to test

In general, all execution paths in the system should be covered by
[java unit tests](#java-unit-tests)
or [typescript unit tests](#typescript-unit-tests). If you submit code that is
infeasible or impractical to get full test coverage for, consider refactoring.
If you would like to make an exception, include a clear explanation for why in
your PR description.

In contrast, [browser tests](#functional-browser-tests) should cover all major
user-facing features to make sure the system generally works from a user's point
of view, rather than exhaustively test all execution paths.

# Java unit tests

For Java, classes generally have their own unit tests. The unit test file should
mirror the implementation file. For example, `/app/package/path/MyClass.java`
should have a unit test `/test/package/path/MyClassTest.java`.

Tests that require a Play application should either
use `extends play.test.WithApplication`,
or `extends repository.WithPostgresContainer` if a database is required. By
default, using `extends play.test.WithApplication` will produce an application
with a binding to an in-memory postgres database that is incompatible with
everything and is pretty much useless.

The latest coverage data is available in the [CodeCov dashboard](https://app.codecov.io/gh/civiform/civiform/tree/main/server/app).

To run the unit tests (includes all tests under
[`test/`](https://github.com/civiform/civiform/tree/main/server/test)), run the
following:

```
bin/run-test
```

## Running Tests

If you'd like to run a specific test or set of tests, and/or save sbt startup
time each time you run the test(s), use these steps:

### Start sbt test environment
```
bin/sbt-test
```

### Running Tests

- Run a subset of all test suites
```
testOnly services.export.*
```

- Run specific test suite
```
testOnly services.export.JsonPrettifierTest
```

- Run specific test
```
testOnly services.export.JsonPrettifierTest -- -z *asPrettyJsonString_prettyPrintsJsonString
```

## Attaching a debugger to unit tests

When running an individual unit test via `bin/sbt-test`, a debugger can be
attached. In order to support this, JVM forking must be disabled since the
debugger needs a well-known port to attach to. Within `build.sbt`, uncomment the
following line:

```
Test / fork := false,
```

Then, use your debugger of choice to attach to port `8459` (VSCode workspace
configuration already has a configuration for this).

Note that this causes the configuration override not to have an effect. This means that [overriding feature flags](https://docs.civiform.us/contributor-guide/developer-guide/feature-flags#testing) in tests will not work and code gated by a feature flag will not be run.

When attaching, a deadlock can occur if trying to attach too early. Consider
waiting until the log line indicating connection to the database succeeded
before attaching a debugger.

## Using the `@VisibleForTesting` annotation

The [`@VisibleForTesting`](https://guava.dev/releases/19.0/api/docs/com/google/common/annotations/VisibleForTesting.html) annotation puts a restriction on the method you are annotating so that it can only be called from code contained in tests. It does not change the access level of the method, so you will still need to make the method accessible to your test (eg. `public` if it's not contained in the same package as your test).

## Controller tests

Controller tests should test the integration of business logic behind each HTTP
endpoint. Most controller tests should likely extend `WithPostgresContainer`
which provides a real database. Controllers should contain very little if any
conditional logic and delegate business logic and network interactions
(database, auth service, file services, etc.) to service classes.

*  Assertions should be on the method's `Result` rather than the rendered HTML.
*  Assertions may also be on the database state after the controller method has
   completed.
*  Controller tests should not rely heavily on mocking.

See
[AdminProgramControllerTest.java ](https://github.com/civiform/civiform/pull/167/files#diff-643f94cff692c6554cd33c8e4c542b9f2bc65b4756bf027a623ce8f203d28677)
for a good example of a controller test. See the
[Play documentation](https://www.playframework.com/documentation/2.8.x/JavaTest#Unit-testing-controllers)
for information on framework-provided testing tools.

## View tests

[`BaseHtmlView`](https://github.com/civiform/civiform/blob/main/server/app/views/BaseHtmlView.java)
provides a number of HTML tag-producing methods, for example
[`Tag submitButton(String textContents)`](https://github.com/civiform/civiform/blob/main/server/app/views/BaseHtmlView.java#L53). 
These methods tend to be fairly simple, with unit tests that are brittle to
small, inconsequential changes. Whether or not to test these types of methods is
at the discretion of the implementer and code reviewer(s).

View classes that render a complete page should not be unit tested, but instead
should have corresponding [browser test(s)](#functional-browser-tests) that
assert the key interactions for a user on that page.

Question type rendering and client-side logic deserves a special mention since
they can have complex interaction logic. These should be unit tested in isolation, in browser test(s).

## Repository and Model tests

Add models to the list of models in `Model.java` so that the test database will be cleared between tests.  

# TypeScript unit tests

For TypeScript code in `server` directory each file should generally have
corresponding unit test file. The unit test file should be placed in the same
directory as implementation file use pattern `<impl>.test.ts`.

Unit tests use [Jest](https://jestjs.io/docs/api) test runner.

Unit tests are run using Node.js. By default, Node.js doesn't provide browser
APIs such as DOM (document, querySelector, etc). At the same time client-side
typescript code being tested assumes that it is executed in browser environment
and assumes standard browser APIs are available. To workaround this issue we
use [jsdom environment](https://jestjs.io/docs/configuration#testenvironment-string)
in Jest. It adds a fake implementation of main browser APIs. Developers should
keep that in mind as fake implementations will differ from actual browser API
implementations in certain cases and don't support all browser APIs.

To run the unit tests (includes tests under [app/assets/javascripts](https://github.com/civiform/civiform/tree/main/server/app/assets/javascripts)), run the following:

```
bin/run-ts-tests
```

If you'd like to run a specific test or set of tests, run the following:

```
bin/run-ts-tests file1.test.ts file2.test.ts
```

# Functional browser tests

Functional browser tests use the [Playwright](https://playwright.dev) browser automation TypeScript library.

The code for those tests lives in the [browser-test/](https://github.com/civiform/civiform/tree/main/browser-test) subdirectory.

## Running browser tests

Browser tests run against an application stack that is very similar to the local
development stack. The test stack has its own application server, postgres
database, and fake IDCS server that all run in Docker, separate from the test
code. The test stack is intended to stay up between test runs to reduce the
iteration time for running the tests while developing.

To run the tests:

1.  (Optional) If you have made any changes to the browser test container, rebuild the Docker image:
    ```
    bin/build-browser-tests
    ```
1.  Bring up the local test environment with the AWS emulator. This step can be
    done in a separate terminal window while the Docker image is still building.

    Leave this running while you are working for faster browser test runs:
    ```
    bin/run-browser-test-env
    ```
    
    **TIP**: the server is accessible manually at http://localhost:9999.
    
    To run browser tests with the Azure browser test environment, using Azurite
    (the Azure emulator) instead of the AWS emulator, run:
    ```
    bin/run-browser-test-env -–azure
    ```
    This runs the tests using Azurite, the Azure emulator. Because the Azure
    deployment of CiviForm requires SES, the AWS email sending service, we also
    have to start Localstack, the AWS emulator, when running the Azure browser
    tests.

1.  Once you see "Server started" in the terminal from the above step, in a
    separate terminal run the Playwright tests in a docker container:
    ```
    bin/run-browser-tests
    ```
    To run the tests in a specific file, pass the file path relative to the
    `browser-test/src` directory. For example:
    ```
    bin/run-browser-tests landing_page.test.ts
    ```
    Use the `--debug` flag to print debug logs as the test runs.

    To run a single test within a file, pass the line number of the `test` line in addition to the file name:
    ```
    bin/run-browser-tests landing_page.test.ts:###
    ```
    Alternatively, you can edit the test file to temporarily replace `test` with `test.only`:
    ```typescript
    test.only("my test", async => { ... })
    ```

## Guidelines for functional browser tests

In contrast to unit tests, browser tests should not attempt to exhaustively test
all code paths and states possible for the system under test. Browser tests
should:

-  be fewer and larger, covering major features of the application
-  only create state in the database by interacting with the UI (e.g. when
   testing the applicant experience for answering of a certain type, first
   login as an admin, create a question and a program with that question)
-  encapsulate UI interaction details into
   [page object classes](https://playwright.dev/docs/pom/)
-  as much as is practical navigate using the UI and not by directly referencing
   URL paths

> [!TIP]
> When selecting elements follow Playwright’s best practices which go by the philosophy that you test via user-visible behaviors. That means leveraging the built in [locator methods](https://playwright.dev/docs/best-practices#use-locators) like `page.getByRole` or other `page.getBy...` methods.  The reasoning is that if you test via user-visible behaviors you are using the site the same way users and assistive technologies would. 
>
> Aim to use one of these methods and avoid writing locators looking for specific ID or class names such as `page.locator("[id=firstName]")`
>
> If you only need the ID for testing purposes, consider setting `data-testid` and then Playwright's [page.getByTestId()](https://playwright.dev/docs/locators#locate-by-test-id).


Screenshot diff tests should cover every question type, and should cover every
page of the admin and applicant flow. See the
[screenshot diffing section](#screenshot-diffing) for more details.

Accessibility (a11y) testing also needs to happen at the browser test level,
since it checks the final generated HTML for a11y violations. All applicant
facing features should be covered by an a11y test check. See the
[accessibility test section](#axe-accessibility-tests) for more details.

### Browser test reliability

Browser tests can be flaky if they trigger actions on the page and don't wait
for CiviForm javascript event handlers to complete before triggering subsequent
actions or validating page contents. Some examples of where this can happen:

-  **Page initialization**: CiviForm typically attaches javascript event handlers
   after pages load. Tests must therefore wait for pages to be ready after
   initial page load or any page navigation (whether triggered by anchor link
   clicks, form submissions, or js event handlers). To accomplish this, main.ts
   and modal.ts set data attributes on the html <body> tag when they are done
   running, and the browser test function `waitForPageJsLoad` can be used to wait
   for these attributes to be set. In general, stay very aware of when page
   navigations are happening to maintain correctness.
-  **DOM modification**: CiviForm sometimes uses javascript to show/hide DOM
   elements like modal dialogs, or makes copies of hidden templates (e.g., to
   populate radio/checkbox option lists). Browser tests can use element selectors
   to block on these manipulations finishing, but selectors must be specific
   enough to differentiate (e.g., waiting for a specific matching element index
   to appear, instead of targeting the last match). For typical CiviForm modal
   dialogs, `clickAndWaitForModal` may be helpful.
-  **Input validation**: CiviForm javascript input validators sometimes modify
   the DOM (e.g., making sure text has been changed before enabling a submit
   button). Browser tests can use specific selectors to have playwright wait for
   input validation to complete (e.g., specifying an *enabled* button to click
   instead of just specifying the button).

### Use of `beforeAll` and `afterAll`

The `beforeAll` and `afterAll` functions inherently cause tests to become less isolated by creating shared resources. The preference should be to use `beforeEach` and `afterEach`. If you need to assert multiple things on a page do so in the same `test` function.

> [!WARNING]
> The `beforeAll` and `afterAll` functions do not have access to the page object and many 
> other fixtures. If a page is truly needed you have to manually create one via the browser
> fixture. Aim to not do this.

### Steps

Use the `test.step` function to wrap multiple lines together into a logical group. This is preferred to using comments as the steps will show up in Playwrights reporters (i.e. such as the trace file). You'll probably see older tests using comments to group blocks of code, please update them to use steps if you happen to modify them.

### Screenshot diffing

#### How to update screenshots

Update screenshots locally with `-u`:

```
bin/run-browser-tests some_file.test.ts -u
```

Update screenshots from GitHub with:
```
bin/sync-failed-browser-test-images
```

#### How to add new screenshots

Screenshot tests are implemented with
[playwright](https://playwright.dev/docs/screenshots).
To add a screenshot test, simply
call: `await validateScreenshot(page, 'name-of-image')`.  When testing a particular component or section of the page, prefer capturing a smaller screenshot by passing a selector rather than the whole page, like this: `await validateScreenshot(
        page.locator('.some-class'),
        'name-of-image',
      )`

New screenshots are saved automatically to a subdirectory in
.../image_snapshots/ with the test file name. If a screenshot diff is found, an
image showing the diff will be saved to .../diff_output/. To accept the diff as
expected and update the screenshot, re-run the test with the `-u` or `--update-snapshots` flag (e.g.
`bin/run-browser-tests -u some_file.test.ts`).

Note that we've disabled screenshot tests when run locally (e.g. with
`bin/run-browser-tests-local`) to minimize variability. They are enabled when
running with the usual command via docker (`bin/run-browser-tests`).

When run as a GitHub action, screenshot diff images will be uploaded on test
failure. These are available in the Artifacts section of the Summary tab on the
GitHub action run. You can pull them from GitHub to your working copy with `bin/sync-failed-browser-test-images`.

> [!IMPORTANT]
> Use screenshots judiciously. They should be used as a second layer of verification, rather than the primary method, which should be using assertions and checking for elements on the page. Not every test needs a screenshot, and we should generally have one per page. We may want additional screenshots if content is significantly changing on the page during a particular test, and consider taking a screenshot of the particular element you are looking at. Don't take a screenshot that looks basically the same as another.

#### How to remove unused screenshots

Sometimes a screenshot validation statement is removed from a test or a test is deleted completely, but we forget to delete the screenshot from the `image_snapshots` directory.  The easiest way to delete these unused screenshots is to use this script:  
```
python3 bin/remove_unused_snapshots.py
```
### De-randomizing

Timestamp/Dates and applicant IDs will change each time a test is run, to
automatically normalize these, UI elements that contain them need to have the
[`ReferenceClasses`](https://sourcegraph.com/github.com/civiform/civiform/-/blob/server/app/views/style/ReferenceClasses.java?L133&subtree=true)
`BT_DATE`, `BT_APPLICATION_ID` and a few others classes added respectively.
Check the [normalizeElements](https://sourcegraph.com/search?q=context:global+repo:%5Egithub%5C.com/civiform/civiform%24+normalizeElements&patternType=standard&sm=1)
function for an up-to-date list of elements and update if necessary.

### Axe accessibility tests

Accessibility tests are run at the browser test level on the final generated
HTML page, using [axe](https://github.com/dequelabs/axe-core). You can run an
accessibility test on a page simply by
calling: `await validateAccessibility(page)`

If the accessibility test fails, the error message will output the
AxeResults.violations array. See
[API docs](https://www.deque.com/axe/core-documentation/api-documentation/#results-object)
for more info. The violation will include a `helpUrl` with a link of suggestions
to fix the accessibility problem, and will include a snippet of the problematic
`html`. Running the tests locally with [debug mode](#debug-mode) is particularly
helpful here since you can manually inspect the html.

## HTMX

When writing tests that rely on HTMX modifying the DOM, it is vital that `waitForHtmxReady` be called immediately after the triggering action (such as a button click). Leaving off `waitForHtmxReady` can result in the tests moving to the next step before HTMX has completed its action, leading to tests failing intermittently or all the time. Failures may not be apparent against faster localhost systems, but will become much more pronounced when running against deployed instances as they are slower and/or have higher latency.


## Debugging browser tests

Please see the [Playwright debug docs](https://playwright.dev/docs/debug) for a
lot more info on this topic.

> [!TIP]
> The easiest ways to debug tests are to use Playwright's [UI mode](#playwright-ui-mode) or [trace viewer](#view-traces-on-local-playwright-server).

Set the env var `RECORD_VIDEO=1` to tell playwright to record a video of the test run. 
Videos are available in `browser-tests/tmp/videos` after the test run completes.

### Playwright UI Mode
Playwright's [UI Mode](https://playwright.dev/docs/test-ui-mode) lets you run, pause, and debug tests from a UI, even if the browser under test is in headless mode in a docker container or Codespace. It also lets you test and debug locators.

To use UI mode:
1. Start the test server, either in a Codespace or docker container, as normal, with `bin/run-browser-test-env`. It doesn't need to be the local version.
2. Make sure the test server port `9999` is open to your local machine. In a Codespace, you can open that port from the Terminal window of the VS Code instance that's connected to your Codespace.
3. From your _local_ machine, not the Codespace, run `bin/run-browser-tests-local mytest.test.ts --ui` to launch the test runner in UI mode. Note that this will use the code checked out to your local machine, not the version in your Codespace. You may need to push your changes from you Codespace and then pull them back to your local machine in order to test them.

### Local debug mode

You can step through a test run line-by-line with a visible browser window by
running the tests locally (i.e. not in Docker) with debug mode turned on.

Note: These instructions [need some work](https://github.com/civiform/civiform/issues/3058)

You will need to start the browser test environment by running:
```
bin/run-browser-test-env --local
```
Because this exposes port 3390 for the oidc-provider container, this can not be run concurrently with `bin/run-dev`. (Note: You will also need to manually kill the `civiform` container in Docker.)

To run them in debug mode with the open browser add the `PWDEBUG` environment
variable:

```
PWDEBUG=1 bin/run-browser-tests-local
```

You can find more documentation on debugging Playwright in this [BrowserStack guide](https://www.browserstack.com/guide/playwright-debugging). A few tips:
- During debugging, a separate window will open which allows you to play and pause the browser test.
- `await page.pause()` is particularly useful. If you add it to the test you're debugging, then it acts as a breakpoint and always pauses the test at that line. You can then step over each call to manually move the browser test through the test. At any pause point, you can also manually inspect the DOM. 

### Debugging failed GitHub actions

On failure, a test video of the browser test will be uploaded to the Artifacts
section of the Summary tab on the GitHub action run.

### Running probers locally against staging

Sometimes, we'll find a test that passes when run locally via `bin/run-browser-tests`, but fails when run via probers on [staging deploy](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy.yaml). These can be tricky to debug. You may want to modify some tests in your local Civiform repo clone and try them against staging.

You can run a locally-modified browser test against AWS staging with the following command. You should create a test auth0 account for this purpose. Do not use your admin auth0 account.  Once you create an auth0 account, it'll be valid for all staging environments because they are all under the same tenant.

```
$ BASE_URL=https://staging-aws.civiform.dev TEST_USER_AUTH_STRATEGY=aws-staging TEST_USER_LOGIN=<your auth0 user> TEST_USER_PASSWORD=<your auth0 password> TEST_USER_DISPLAY_NAME=<your user email> bin/run-browser-tests-local <test-file-name>
```

> [!WARNING]
> If you want to run a test against *Seattle* staging, coordinate with the Seattle dev team. The browser tests clear programs and questions and could interfere with their testing.



## Running and Debugging in VS Code

It is easiest to make the choice between running locally or inside of Docker. They don't coexist well.

### Run and debug outside of Docker

1. Install the [Playwright Test for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright) extension.
2. Click the manage (gear icon) button for the extension > extension settings.
3. Click `Edit in settings.json`.
4. Set the `playwright.env` key to the following settings (:

```json
"playwright.env": {
    "BASE_URL":"http://localhost:9999",
    "LOCALSTACK_URL": "http://localhost.localstack.cloud:6645",
    "DISABLE_SCREENSHOTS": true,
    "TEST_USER_AUTH_STRATEGY": "fake-oidc",
    "TEST_USER_LOGIN": "<any string>",
    "TEST_USER_PASSWORD": "<any string>",
    "TEST_USER_DISPLAY_NAME": "<any string>",
}
```

5. Start `bin/run-browser-test-env --local`
6. (Optional) In another terminal, run `bin/run-browser-tests-local`. This runs all the browser tests, so VSCode can index them.
7. In VSCode, click the green "Play" button next to the file or test you want to run.
8. If you want to see the tests being run in the browser, check `Show browser` in the Playwright extension settings.

Note: If the "Play" button doesn't show up, you may need to open just the `browser-tests` folder in VSCode.
Tests that validate screenshots are likely to fail due to rendering differences to the docker container.

### Run inside of Docker

1. Install the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.
1. Start `bin/run-browser-test-env`.
1. (Optional) Run `bin/run-browser-tests` once to run all the browser tests and get the container running.
1. In VSCode click on the Remote Explorer to go to the `Dev Containers`.
1. Click `Attach in current window` on `civiform-browser-test-runner` to attach to the container, accept prompts to install components.
1. Install the Playwright Test for VSCode extension. This is installed inside the container.
1. Open the tests at the path `/usr/src/civiform-browser-tests`.
1. Set the `playwright.env` key to the following settings (:

```json
"playwright.env": {
    "TEST_USER_AUTH_STRATEGY": "fake-oidc",
    "TEST_USER_LOGIN": "<any string>",
    "TEST_USER_PASSWORD": "<any string>",
    "TEST_USER_DISPLAY_NAME": "<any string>",
}
```

At this point you can run Playwright tests. 

> [!WARNING]
> Because this is run within the container you can't debug them.

> [!TIP]
> If you see the following error, uncheck `Show browser` in the Playwright extension settings.
>>    Looks like you launched a headed browser without having a XServer running.                     
>>    Set either 'headless: true' or use 'xvfb-run <your-playwright-app>' before running Playwright. 
>>                                                                                                   
>>    <3 Playwright Team                                                                             

## Using Playwright Trace Files

### Automatically View Trace From GitHub Actions

Use the `bin/dev-show-trace-file` script to easily view a trace file. This script will let you select which run and which artifact to load into the the Playwright Trace Viewer.

### How to Get a Trace File

#### Local

When running browser tests in a codespace/VSCode, traces are found in:

```browser-test/tmp/test-output/```

Right-click the file and click "Download".

#### GitHub

Video and Trace artifacts can be downloaded from a failed GitHub action run. They are both found in `test video (aws) - batch-#-run-#` artifacts.

### Viewing Traces

#### View trace files on Playwright's Trace Website

Drag and drop any `trace.zip` file into https://trace.playwright.dev

#### View traces on local playwright server

For traces run in CI, Download and unzip the artifact, then run:

`npx playwright show-report "path/to/html-output"`

For traces generated on your local computer or in a codespace run:

`npx playwright show-report "browser-test/tmp/html-output"`

If you're using a Codespace, you may need to forward the trace server port `9323` to your local machine.

# Manual accessibility testing

For any UI changes on the applicant side or for new features on the admin side, please perform some manual accessibility tests.  Here is a recommended list of things to test, followed by more detailed instructions.  Choose to follow the instructions below or use this checklist if you prefer:  [Developer checklist](https://docs.google.com/document/d/15wtS8rbZjAvTUhbTr827NculTlImFLOqNsu4D3tiCuE/edit?usp=sharing)

1. Input: Keyboard
2. Input: Touch
3. Visual Presentation
4. Alternative Text
5. Semantics and Document Structure
6. Forms
7. Dynamic Content
8. Custom Widgets
9. Screen reader behavior

## Input: Keyboard
1. Check that you can tab forward and backward (Shift-tab) to all the focusable elements, including links, form fields and buttons. Make sure there are no actions or options that you cannot get to because they are only available with the mouse.
2. Check that the tab order is intuitive.  It should usually follow the reading order (left to right, top to bottom).
3. For elements such as select boxes, sliders, or menu bars, check that you can move within the elements using the up and down arrows. (Make sure that you can navigate within the elements without causing a change in context, such as highlighting the first item in a drop down menu automatically selects that item.)
4. Be sure you can use the **Enter** key or **Space bar** to select a specific item within an element.
5. Check that you can tab away from all the elements that you can tab into. A common problem is keyboard focus getting caught in controls and custom widgets and you cannot get out; it's called the "keyboard trap."
6. Check to see that focusable elements have a clear, visible indicator that identifies visual focus.
7. If images are used as links or if there are other types of active images, make sure they also have a visual focus indicator.
8. When a text field receives focus, focus should be identified. This can be through a vertical bar or text highlighted in the field to let users know they can type. 

## Input: Touch
1. Check that touch target size is 44px or more for all interactive elements.
2. On your phone or tablet, check that all functionality is available through touch.
3. Turn the phone screen reader on and make sure that all functional elements can still be accessed.  Note that you'll need to use gestures and taps that are specific to the device you're on (see screen-reader cheat sheets below).

## Visual Presentation
1. Identify any instances on the web page where color is being used to convey meaning.  If there any, check that an equivalent text-based method is used as well to convey meaning.
2. Check the color contrast of text, graphics, images and interactive elements.  If a color doesn't stand out, check that the contrast is at least 3:1 (4.5:1 for small text) with [the WebAim contrast checker](https://webaim.org/resources/contrastchecker/).

## Alternative Text
1. Check that alternative text exists for any images or icons.
2. Alt text should be descriptive.  It needs to be an adequate substitute for the image.
3. Alt text should be concise.  There is no official limit, but a limit of approximately 150 characters is considered best.
4. For complex images, there should be a long description either on the same page, near the image or available through a link. 

## Semantics and Document Structure
_Note:  It is easier to test semantics with the screen reader.  That will allow you to get a list of headings, landmarks and links._
1. Make sure there is a method to skip over repetitive content.  This can be a "Skip to main content" link, semantic headings or landmarks.  Landmarks can be added to a web page either by using the HTML 5 elements `<header>`, `<footer>`, `<main>`, and `<nav>`; or by using the corresponding ARIA attributes role="banner", role="contentinfo", role="main", and role="navigation".
2. Make sure that there is only one instance of `<header>/role="banner"`, `<footer>/role="contentinfo"`, and `<main>/role="main"` on the web page.
3. Real headings:  Make sure headings use heading markup (h1, h2, h3, etc)
4. No misuse of headings:  If the text isn't really serving the purpose of a heading, it shouldn't be marked as a heading.
5. Check that heading hierarchy doesn't skip levels.
6. Link text should clearly describe the purpose or destination of a link.
7. Each link should have unique text.

## Forms
### Form labels
_Note: The screen reader can be helpful in testing forms_
1. The label for the form element should be visible and near its form element.
2. Placeholders should not be used as labels.
3. All form labels should be descriptive and instructive. When an icon is used as a label, check for the text alternative.
4. For form elements that are related to each other, they not only need individual labels, but they also need a group label.
### Form Instructions
1. Any instructions for the form should be visible and appear **before** users interact with form elements.
2. Instructions should be programmatically associated with form elements (check this in the screen reader tests below).
### Form Validation
1. Check that feedback regarding errors is provided immediately after submission.
2. Make sure that error messages are informative and actionable (users should know what to do to fix the error).
3. Any success messages should be provided immediately after form submission.

## Dynamic Content
- When an element receives focus, no major change of context should be automatically triggered.
- When a user interacts with a component, no major change of context should be triggered unless they have been notified beforehand.

## Custom Widgets
1. Custom widgets should have a name or label.
2. They should have an aria role.  For example, if using a custom modal, it should be conveyed to users through their assistive technology that they are interacting with a dialog.
3. If the state of the component changes due to user interaction, assistive technologies need to convey that change. For example, if the user expands a region, the state would be "expanded".
4. If the widget has properties associated with it, the properties and their values must be conveyed.  For example, for a slider, there is a minimum value and a maximum value that must be conveyed to users.  

## Screen reader behavior
Please test with at least one screen reader.  The easiest is the built-in screen reader (see below for shortcuts). We recognize that not all screen readers behave alike, so this is not thorough testing.  The goal is to find any obvious screen reader issues.

- On MacOS:  Turn on VoiceOver with the 'Command + F5' shortcut.
- On Windows:  Turn on Narrator with the 'Ctrl + Windows key + Enter' shortcut.

- For feature-specific checklists:  [Accessibility checklists](https://drive.google.com/drive/folders/1HvVxTsJ15D1nvOnVvJCGgjgApOtONhgT)
- For screen-reader commands cheat sheets:  [Cheat sheets](https://drive.google.com/drive/folders/1lgdVpuxRNyrBTdLeHkMMSxi9MSZSCtVL)

## Here are most important things to test with the screen reader:
- All content must be presented in text (e.g., alt text for images or other non-text 
objects).
- All functionality must be available using only the 
keyboard (Note: there are subtle 
differences in keyboard behaviors when the screen 
reader is on).
- Users must receive immediate feedback after all 
actions (Examples of feedback: Expanded/collapsed region, 
value changed on a control (e.g., on a slider, 
successful/unsuccessful form submission, etc.), page content changes. 
- When there are errors in the form, navigating to the error input field triggers an error message for that particular field.
- Users must be able to navigate by landmarks and headings.
- When a screen reader user is on a mobile 
device, swipe actions are used by the screen reading 
software. All features (controls, widgets) on a mobile 
web page require a click action to work.
- Links are unique within each page.
- All form inputs have a label.
- Any related form inputs have group labels. Place the focus on the first form element in the group. Both the group label and the individual label for the form element should be rendered by the screen reader. 
- Any form instructions are announced by the screen reader either when you tab into the form group or when you tab to the first form input.
- All interactions have success and failure feedback available with the screen reader
- The screen reader announces the role of interactive elements (e.g. a text field, a tab panel widget, a tree view, a button, a link, a graphic, a dialog, etc.). 

# Test naming conventions
Please attempt to follow this naming convention for tests:

`methodName_inputs_result`

Examples:

- `saveJsonProgram_goodJson_succeeds`
- `saveJsonProgram_malformedJson_throwsBadInput`
- `saveJsonProgram_newFeaturesEnabled_hasSideEffect`
