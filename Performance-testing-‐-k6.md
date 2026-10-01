# k6

- [Features](#features)
    - [Script generator](#script-generator)
    - [Test formats](#test-formats)
        - [HTTP tests](#http-tests)
        - [Playwright inspired Browser tests](#playwright-inspired-browser-tests)
- [Overview](#overview)
    - [k6 Application](#k6-application)
        - [Session recording](#session-recording)
        - [Browser Test / Scripts](#browser-test-scripts)
    - [Load test configuration](#load-test-configuration)
    - [Command line](#command-line)
- [Scripts](#scripts)
    - [Filetype](#filetype)
- [Best Practices](#best-practices)
- [Patterns](#patterns)
    - [Dynamic data](#dynamic-data)
- [Setup](#setup)
    - [Local k6](#local-k6)
    - [Local CiviForm](#local-civiform)

[k6](https://k6.io/) is a load testing tool provided by Grafana Labs.

k6 is a replacement over JMeter chosen for its support by a larger organization Grafana, its integration capabilities with Grafana Prometheus which CiviForm uses, and its nicer tooling.

This page is a work in progress of Shane McDaniel's investigation into using it.

## Features

### Script generator

k6 provides an application that will record your site interactions, provide the data for a script, and a runner to run the test in a variety of manners.

### Test formats

#### HTTP tests

You can generate a python script that makes HTTP requests directly to the server ignoring the UI.

#### Playwright inspired Browser tests

A javascript test inspired by Playwright that interacts with UI elements in a headless browser.


## Overview



### k6 Application

The k6 application has three steps in its workflow, which are employed depends on the kind of test: HTTP or Browser.

```mermaid
graph LR;
  Recording--HTTP-->Generator;
  Recording--Browser-->Script;
  Generator-->Script;
```

None of these are editable in the k6 app.  Each step stores its result to the file system, and if you change that it will detect it.  They are stored in sibling folders under `k6-studio` on your file system.  In the k6 app, you can click the ... next to any of these and then "Open in containing folder" to see them.

> [!TIP]
> I currently recommend doing Browser tests and not HTTP test for their ease of use. The HTTP tests appear to have more focus put on them in the app but are harder to work with too.


#### Session recording

In the `Recordings` section, click the `+` icon or `New Recording` when focus is in the `Recordings` section.

<img width="461" height="264" alt="Screenshot 2026-06-29 at 3 22 08 PM" src="https://github.com/user-attachments/assets/153b1bcf-9d57-4730-b918-0c1bed701ff5" />

1. A dialog will open asking what host to use.  Assuming the Setup below, use `civiform:9000`, you can also use any public internet host.

2. A web browser will open.  If presented with a blank page, type in the host. (This seems to only happen for the `civiform` host)

3. Interact with the site as you desire in your test

4. Click `Stop Recording` in the "utility" bar in the browser or in the k6 app.

This will record everything the browser interacted with similar to what the Network tab in Chrome does.

In the k6 app, for a recording the Requests tab loosely correlates with what the HTTP test will simulate, and `Browser events` for the Browser test.

>[!TIP]
> You can rename your Recording and that is recommended. Use the ... next to the default name. Put some thought into naming as you can quickly lose track of what each file is doing since by default the only thing you have to go on is the name. 

Copy the Recordings name (you may have to edit it to copy it), then from it, click `Create test` in the upper right then `Browser test` or `Http Test` as desired, you'll be prompted to name the test.  See the next section for the next steps.

<img width="461" height="264" alt="Screenshot 2026-06-29 at 4 03 48 PM" src="https://github.com/user-attachments/assets/5e3299ba-9b31-4130-a21f-18a83b791282" />

#### Browser Test / Scripts


You now have a playwright like script in the `Scripts` section (and in your file system)

The utility of the 'k6' app now is limited, additionally so since you can't edit the script. It's mainly an easy way to test the script and view the playback in retrospect. 

Presumably if we used `Grafana Cloud` this would be a more convenient way to interact with that.

The Script tab will show you the file's contents readonly.  If you edit the script externally and refresh (click to something else then back) it will be reflected.

Clicking `Debug script` will execute the script and show you the browser as it executes.  You can even replay it and pause.

<details>
  <summary>HTTP Test / Generators</summary>

When you selected `HTTP test` you'll be asked which hosts you want to include. Since this is an HTTP test, the script is prepared to recreate every HTTP request including analytics, ad trackers etc. You probably don't want those, so ignoring all the 3rd party hosts is likely the right answer.  You can adjust this later under `Allowed hosts` in the upper right.

You now have a JS script in the `Scripts` tab and a HTTP log of the steps in the `Requests` tab.

If you look at the script you'll see it's doing a ton of raw HTTP requests.  HTTP requests typically contain a lot of dynamic data like CSRF tokens, program IDs etc.  This is one reason a Browser test is easier to work with, however the `Generator` tries to help you with this using `rules`

As a necessary example, let's make CSRF tokens work.

1. Click `Add rule` and select `correlation`
<img width="558" height="178" alt="Screenshot 2026-06-29 at 5 50 00 PM" src="https://github.com/user-attachments/assets/6e33f2bd-ff7d-418c-9f34-7f9d53a142ab" />

2. Using our current HTML for storing CSRF `<input hidden value="xxxxxxxx" name="csrfToken"...` we create an extraction rule:
   1. Begin: `<input hidden value="`
   1. End: `" name="csrfToken"` 
3. Under `Extracted value` you should see an example that it found in the Recording

The script will now extract the values from Responses that match the rule and replace the value in Requests that use matching content thus piping it through. The script uses a `correlation_var` map to store them.   The result works, though it's a little hard to read.

```
regex = new RegExp('<input hidden value="(.*?)" name="csrfToken"');
    match = resp.body.match(regex);
    if (match) {
      correlation_vars["correlation_0"] = match[1];
    }

url = http.url`http://civiform:9000/programs/12/blocks/1/false/NEXT_BLOCK`;
    resp = http.request(
      "POST",
      url,
      JSON.parse(
        `{"csrfToken":"${correlation_vars["correlation_0"]}".............
``` 

In addition to you can set verification criteria, and parameterize things to vary data.

Additionally the Generator let's you adjust the `Test options` which you otherwise have to edit manually outside of k6.

From the Generator you can export the final script into the `Scripts` section using the `download` looking button in the upper right 

<img width="392" height="142" alt="Screenshot 2026-06-29 at 6 10 38 PM" src="https://github.com/user-attachments/assets/c19170f0-dc8b-4d70-affd-2d345e4ba67f" />

From the Scripts panel you can run/evaluate the script. You can edit the Generator and re create the script too.

</details>

### Load test configuration

The top of your script has an options section.

There is a wide range of options that have a lot of details, though their interactions are not always clear.  The tools also don't indicate if some values are ignores based on others.

At a minimum you'll want options that look like this to conduct a load test, in particular adding in the vus and iterations.

```
 export const options = {
  scenarios: {
    default: {
      executor: "shared-iterations",
      options: { browser: { type: "chromium", headless: false } },
	    vus: 10,
	    iterations: 500
    },
  },
};
```

* vus: the number of simultaneous "users"
* iterations: the total number of the test to run.

### Command line

To run a real load test you need to use the command line `k6` app.  

From the civiform/ repo directory
```
k6 run  --summary-mode full  load-test/k6/guest_apply_minimal_program.ts 
```

If you want fine grained details on all requests, and others add `--out csv=test_result_details.csv`

## Scripts

We have out of the box [scripts checked in to the /load-test directory](https://github.com/civiform/civiform/tree/main/load-test/k6).

### Filetype

k6 can run TypeScript and JavaScript.  It does the former through transpilation which loses some features.   k6 Studio generates js files.  We prefer to check in ts files as the auto formatter will pick them up.  See the [readme](https://github.com/civiform/civiform/blob/main/load-test/k6/README.md) for more info

## Best Practices

Some combination of our server and measuring it through k6 is a bit inconsistent. For example running the same suite with 100 trials can give results that are off by 5%. The following is how to reduce inconsistency and get more confident results.

1. Warm up the server

Load tests typically evaluate incremental traffic, however due to internal server caching, CiviForm may run slower on the first load of each server path.

And easy way to reliably warm the server is to start your load test, then stop it after 1 iteration.

Note: k6 supports running "warming" traffic in scripts, but it's non trivial and a WiP to add it.


2. Run your server in AWS

Local runs are very inconsistent, and it is unlikely that local runs will be repeatable across different developer computers, due to different resource availability and Docker configuration.  AWS is the most consistent resource we have, as well it mimics deployments

To update the server the test runs against, just change the server that the start of the script loads.

Note:

You should ensure only 1 task will run as otherwise it invalidates the metrics. In your config you can set these to constrain the auto scaler.

```
export ECS_SCALE_TARGET_MIN_CAPACITY=1
export ECS_SCALE_TARGET_MAX_CAPACITY=1
```


3. Run multiple trials for each testing arm

Even the same server with 100 runs in a test can give different results of a few percent.  Having multiple runs and in effect averaging them can give more credence to your runs.

4. Include a Control measurement for A/B testing.

Running before and after tests or even the same test on different days will run against a different server possibly in a different container on a different machine.

To control for this, add a measurement for something unrelated to your PR's changes.  Then you can track how much the value differs between arms to understand how much your main measurement is also off.

## Patterns

### Dynamic data

To create dynamic data you can combine data about the run, this together should be unique. As an example to generate a unique email for login

```
await page
      .getByRole("textbox", { name: "Email address", exact: true })
      .fill(`loadtest-${exec.vu.idInInstance}-${exec.scenario.iterationInInstance}-${exec.scenario.startTime}@domain.test`);
```

## Setup

### Local k6

1. [Install k6](https://grafana.com/docs/k6/latest/set-up/install-k6/)

### Local CiviForm

1. Create a `civiform` host alias. For some reason k6 doesn't work well using `localhost`
   1. Add `127.0.0.1 civiform` to your `/etc/hosts` file.  This is similar to [other local setup](https://github.com/search?q=repo%3Aciviform%2Fciviform+%22127.0.0.1+%22&type=wikis) we do
2. **Seed Realistic Test Data**:
   To get accurate and realistic performance readings, ensure your local database is populated with realistic program volume:
   * **Programs & Questions**: Create at least **6–7 programs**, with each program containing approximately **20-30 questions**.
   * **Draft State**: Ensure at least **4–5 programs are in a `DRAFT` state** (e.g. by editing existing active programs to create new draft versions), as draft resolution and in-memory question hydration exercise the most latency-critical paths on the admin dashboard.

