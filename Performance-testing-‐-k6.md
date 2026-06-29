# k6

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

The k6 application has three steps in its workflow but only 2 are used depending on the kind of tests: HTTP or Browser.

Both start with a `Recording` then HTTP uses `Generators` and Browser uses `Scripts`.

Generators and Scripts follow from Recordings, none of them are  editable in the k6 app.  Each step stores its result to the file system, and if you change that it will detect it.  They are stored in sibling folders under `k6-studio` on your file system.  In the k6 app, you can click the ... next to any of these and then "Open in containing folder" to see them.


[!NOTE]
I currently recommend doing Browser tests and not HTTP test for their ease of use.


#### Session recording

In the `Recordings` section, click the `+` icon or `New Recording` when focus is in the `Recordings` section.

<img width="461" height="264" alt="Screenshot 2026-06-29 at 3 22 08 PM" src="https://github.com/user-attachments/assets/153b1bcf-9d57-4730-b918-0c1bed701ff5" />

1. A dialog will open asking what host to use.  Assuming the Setup below, use `civiform:9000`, you can also use any public internet host.

2. A web browser will open.  If presented with a blank page, type in the host. (This seems to only happen for the `civiform` host)

3. Interact with the site as you desire in your test

4. Click `Stop Recording` in the "utility" bar in the browser or in the k6 app.

This will record everything the browser interacted with similar to what the Network tab in Chrome does.

In the k6 app, for a recording the Requests tab loosely correlates with what the HTTP test will simulate, and `Browser events` for the Browser test.

## Setup

### Local k6

1. [Install k6](https://grafana.com/docs/k6/latest/set-up/install-k6/)

### Local CiviForm

1. Create a `civiform` host alias. For some reason k6 doesn't work well using `localhost`
   1. Add `127.0.0.1 civiform` to your `/etc/hosts` file.  This is similar to [other local setup](https://github.com/search?q=repo%3Aciviform%2Fciviform+%22127.0.0.1+%22&type=wikis) we do

