## Table of Contents

- [Client-server concerns](#client-server-concerns)
- [Server code organization](#server-code-organization)
- [Scripts and development tasks](#scripts-and-development-tasks)
- [Java code](#java-code)
  - [Code best practices](#code-best-practices)
- [TypeScript code](#typescript-code)
  - [Code best practices](#code-best-practices-1)
- [Bash scripts](#bash-scripts)
  - [Style Guide](#style-guide)
  - [Calling programs with flags](#calling-programs-with-flags)
- [Python](#python)
  - [Style Guide](#style-guide-1)
- [Routing and controller methods](#routing-and-controller-methods)
  - [HTML routing convention](#html-routing-convention)
  - [API design](#api-design)
  - [API routing convention](#api-routing-convention)
- [General](#general)
  - [TODOs](#todos)

## Client-server concerns

The client (i.e. browser-side code) should be as simple as is practical to implement the desired user experience.

* Pages should only include the JavaScript needed to implement their own behavior.
* Client-side JavaScript should have no need to manage browser history or derive state from the URL.
* Client-side JavaScript should avoid API-driven interactions, and instead access JSON embedded in the initial page load and submit data using HTML forms.

For example, enable/disable logic in forms can be specified server-side with HTML [data attributes](https://developer.mozilla.org/en-US/docs/Learn/HTML/Howto/Use\_data\_attributes), then implemented with generic client-side JS that responds to DOM events relevant to the attribute-specified elements. [Here's a simple example](https://jsfiddle.net/c8g6y0ru/1/).

**Prefer to implement UI in Java with server-side rendering rather than in TypeScript.**

There are several reasons for this:

1. UIs driven by client-side scripts generally involve more complexity than server-side rendering, increasing the effort to develop **and maintain** them.
1. Server-driven UIs are much more likely to be accessible by default than client-side rendered UIs. Unless you are familiar with a11y best practices, you are much more likely to create a UI that a person using assistive technologies can use if you build it using semantic HTML rendered on the server.
1. CiviForm does not have a system for detecting and reporting client-side errors, so if part of the UI is broken due to a TS/JS bug we won't know about it until a user reports it manually.

## Server code organization

In lieu of a microservice architecture, this project necessitates special care in ensuring [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns). **It is strongly recommended that all contributors read the [Play Java documentation](https://www.playframework.com/documentation/2.8.x/Home) prior to attempting major work on the CiviForm server.** While Play provides [some structure](https://www.playframework.com/documentation/2.8.x/Anatomy) for code organization, the CiviForm project has some additional conventions:

Most business logic should be implemented in **service classses** (e.g. [ApplicantService](https://github.com/civiform/civiform/blob/main/server/app/services/applicant/ApplicantService.java)). Service classes should present public methods that are sematically meaningful with regard to CiviForm's domain logic, rather than technically meaningful with regard to their implementation details. Service classes should avoid directly performing database queries or handling HTTP concerns such as response codes and view rendering.

**Play controllers** should be limited to brokering interaction between the server's business logic systems (i.e. service classes) and HTTP. Code in controllers should never directly implement business logic concerns and should instead delegate to classes specific to those purposes. One way to help think about this when writing controller code: if you're writing an HTTP handler that responds with HTML, factor out business logic classes so that implementing another handler that performs the same logic but responds with JSON benefits from high code re-use.

**EBean models** should be limited to brokering interaction between the server's business logic and the database. Code in models should never directly implement business logic concerns. Database associations should never be loaded through the Model class, but instead through the associated method in the Repository class. For example, to get program associations for a version, we should call [versionRepository.getProgramsForVersion()](https://github.com/civiform/civiform/blob/976de2962597c23f63d5601b278e86aa91b10262/server/app/repository/VersionRepository.java#L502) instead of [versionModel.getPrograms()](https://github.com/civiform/civiform/blob/main/server/app/models/VersionModel.java#L105).

**Repositories**, such as [QuestionRepository](https://github.com/civiform/civiform/blob/main/server/app/repository/QuestionRepository.java), are the appropriate place for database queries and complex database interactions. This is in contrast to EBean models which are meant to provide a convenient wrapper over an instance of a database-backed resource. Any database queries in the repository files should include a [profileLocation and label](https://github.com/civiform/civiform/blob/976de2962597c23f63d5601b278e86aa91b10262/server/app/repository/VersionRepository.java#L337-L338), so we can make our query [Prometheus metrics](https://github.com/civiform/civiform/blob/bba24e413170e48a6d0a23dde9cd3918afd97711/server/app/controllers/monitoring/MetricsController.java#L86-L97) as accurate as possible.

## Scripts and development tasks

Shell scripts should conform to the [Google Shell style guide](https://google.github.io/styleguide/shellguide.html).

Development tasks that are meant to run a local development computer should run inside Docker and be runnable using a script in the `bin/` directory.

## Java code

Java code should conform to the [Google Java style guide](https://google.github.io/styleguide/javaguide.html). The project makes use of a linter and auto-formatter for Java to help with this, just run `bin/fmt` and your code should be automatically formatted.

### Code best practices

#### Functionality specific guides

* [Transactions](https://github.com/civiform/civiform/wiki/Data-integrity-%E2%80%90-database-transactions#best-practices)

#### Prefer using immutable collection types

Prefer immutable collection types provided by [Guava](https://github.com/google/guava) ([API docs](https://guava.dev/releases/snapshot/api/docs/)) over the Java standard library's mutable collections unless impractical. Include a comment justifying the use of a mutable collection if you use one.

#### Prefer Optional instead of null

`null` should only be used when necessary. Examples include working directly with database objects and checking if a field is set.

If a 3rd party library returns nulls they likely should be quickly wrapped using `Optional.ofNullable()`

#### Naming of Optional variables and functions that return Optional

When necessary prefix:
  * variables with `optional`
  * functions with `optionally`

Use of this prefix is up to your discretion. It may be useful if you have a version of the data that is not optional (e.g. `String firstName = optionalFirstName.get()`) to differentiate the two.

For function names, prefix with `optionally` (e.g. `optionallyUpdateDatabase`), but before you do, evaluate if it makes sense to check the optional before calling the function (i.e. only call `updateDatabase` if the optional is present).

Historically, we've sometimes used the prefix `maybe` for optional values (e.g. `maybeFirstName`) to make it clear the variable may or may not hold the actual value. As of 2/26/24, we've decided to move to using the `optional` prefix instead (e.g. `optionalFirstName`).



#### Comment Magic Arguments using = syntax

Magic arguments are those that don't convey their use or intention; their effect is in effect magic to the reader.

Method arguments should be "readable" either from the argument name or the method name.  When neither is true, in-line comment the argument with the parameter name and an '=' sign.

```
No: setDimensions(1, 2);
Yes: setDimensions( /* length= */ 1, /* width= */ 2)'

No: createProgram(programName, Optional.empty(), Optional.empty(), "", "some words");
Yes:
createProgram(
    programName,
    /* adminName= */ Optional.empty(),
    /* adminId= */ Optional.empty(),
    /* shortDescription= */ "",
    /* longDescription= */ "some words");

OK:
setWidth(1);

OKish:
updateWithErrorMessage("");

Don't forget the =, this won't catch the typo/mismatch
spellCheck(/* rawTexttt */ userText);

```

The [ParameterName](https://errorprone.info/bugpattern/ParameterName) check verifies that the argument name matches the comment when the '=' is present.  Aside from readability this can be useful during refactors when parameters are removed, moved, changed which is errorprone.

### Async request handling

**Summary: Controllers handling requests from applicants or trusted intermediaries should be implemented asynchronously. All other controllers should be implemented synchronously.**

[Async IO](https://en.wikipedia.org/wiki/Asynchronous\_I/O) is helpful for reducing per-request resource consumption and sometimes per-request latency. Play allows controllers to implement request handling methods either synchronously, by returning `Result`, or asynchronously by returning `CompletionStage<Result>`. The tradeoff is that writing asynchronous code tends to result in more complex production and test code and a slower development velocity.

We anticipate relatively low [QPS](https://en.wikipedia.org/wiki/Queries\_per\_second) for deployments of CiviForm. However, if a large jurisdiction uses CiviForm, QPS from applicants could get high enough to present scaling concerns. To balance the needs of development velocity and future scalability, we opt to optimize the applicant and intermediary code paths for scale while leaving the code paths that are unlikely to ever see significantly high QPS implemented synchronously.

Exception handling in asynchronous execution deserves a special mention as `CompletionException` is unchecked and can be easily missed. We should always explicitly catch `CompletionException` when joining a future in a synchronous context. When returning `CompletionStage<Result>` to users, we should provide exception handling through `CompletableFuture#exceptionally` API.

### Server config values

Server config values are specified in [server/conf/env-var-docs.json](https://sourcegraph.com/github.com/civiform/civiform/-/blob/server/conf/env-var-docs.json) and read by the server using [Play's HOCON config system](https://playframework.com/documentation/2.8.x/Configuration). When new config variables are added, we update a generated [manifest file](https://sourcegraph.com/github.com/civiform/civiform/-/blob/server/app/services/settings/SettingsManifest.java) that provides accessor methods. Developers should consume all config values through this class and avoid working directly with the `import com.typesafe.config.Config` class in application code.

More detail is available [here](Server-configuration-variables).

## TypeScript code

TypeScript code should conform to the [Google TypeScript style guide](https://google.github.io/styleguide/tsguide.html). The project makes use of a linter ([eslint](https://eslint.org/)) and auto-formatter ([prettier](https://prettier.io/)) to help with this, just run `bin/fmt` and your code should be automatically formatted.

### Code best practices

#### assertNotNull vs non-null expression

In TypeScript we often deal with APIs that returns nullable value. For example
`document.querySelector()` returns `Element|null`. In many cases we expect the
value to always be non-null, for example when certain DOM element is expected to
be always on a page. In cases like that we can either use `assertNotNull`
function or `!` non-null operator to indicate that value is not null. 

Using `!` is dangerous as it is not transpiled to any runtime checks; it is
completely omitted from transpiled code. However it's ok to use in cases where
value is immediately referenced:

```typescript
// It's OK to use ! if the value is immediately de-referenced (effectively
// asserting non-null).
document.querySelector('#dialog')!.addEventListener(...)
```

If the value is not immediately dereferenced but rather passed to some other
functions or used later - use `assertNotNull`:

```typescript
processDialog(assertNotNull(document.querySelector('#dialog')))
```

That way, if value is null - the error will be thrown immediately making sure
the issue is surfaced as early as possible.

#### No side effects

TypeScript files should not perform any side effects, for example adding
listeners to elements on page load. If a file needs to be initialized during
page load, the file should export `init()` function which will be called by one
of entry points (see [Bundling](https://github.com/civiform/civiform/wiki/Frontend-Development#bundling)).

Bad: 
```typescript
window.addEventListener('load', () => {
  document.querySelector('#button').addEventListener('click', () => {
    ...
  })
})
```

Good:
```typescript
export function init() {
  document.querySelector('#button').addEventListener('click', () => {
    ...
  })
}
// init() is later called from an entry point
```

#### Verify presence of DOM elements before initialization

TypeScript files are served as part of bundles and not individually. It's likely
that a TS file will be served on a page that doesn't contain elements that the
file expects (e.g. file expects page to contain question bank DOM elements).
Because of that files should verify inside `init()` function that the page
contains necessary elements.

Bad:
```typescript
export function init() {
  document.querySelector('#button').addEventListener('click', () => {
  ...
  })
}
```

Good:
```typescript
export function init() {
  const button = document.querySelector('#button')
  if (button == null) return;
  button.addEventListener('click', () => {
     ...
  })
}
```

## Bash scripts

### Style Guide

Bash scripts should conform to the [Google Bash style guide](https://google.github.io/styleguide/shellguide.html). The guide references a nice utility to help find issues and fix them at [https://www.shellcheck.net/](https://www.shellcheck.net/).

### Calling programs with flags

When calling another program within a script default to using the more verbose flag name if multiple are provided. It will make it easier to understand at a glance.

**Example 1**

:no_good: Don't `docker build -q`

:ok_woman: Do `docker build --quiet`

**Example 2**

:no_good: Don't `git status -s`

:ok_woman: Do `git status --short`

One caveat is that sometimes the same program will have different flag names between Mac OS and Linux. If there is a common short flag, but different verbose names use the common value instead.

## Python

### Style Guide

CiviForm uses the [yapf python formatter](https://github.com/google/yapf) which is automatically triggered when running `bin/fmt`. Code style that isn't managed by yapf should conform to [Python PEP](https://peps.python.org)'s specifically the style guide [PEP-0008](https://peps.python.org/pep-0008/).

## Routing and controller methods

APIs should follow [REST](https://en.wikipedia.org/wiki/Representational\_state\_transfer) when possible with the appropriate HTTP verb. Routing should be [resource-oriented](https://www.oreilly.com/library/view/restful-web-services/9780596529260/ch04.html) ([relevant AIP](https://google.aip.dev/121)). Path names should be [kebab-case](https://en.wikipedia.org/wiki/Letter\_case#Special\_case\_styles).

### HTML routing convention

For a resource called "programs" that implements the standard actions via HTML requests the routes would be:

| HTTP verb | URL path             | Controller#method          | Use                                                                                                                                                       |
| --------- | -------------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GET       | /programs            | ProgramsController#index   | Get a list of all programs                                                                                                                                |
| GET       | /programs/new        | ProgramsController#newOne  | Get an HTML form for creating a new program (Note: the associated controller method is named `newOne` since `new` is disallowed as a method name in Java) |
| POST      | /programs            | ProgramsController#create  | Create a new program, probably redirect to the #show method to view it                                                                                    |
| GET       | /programs/:id        | ProgramsController#show    | Get the details of a specific program                                                                                                                     |
| GET       | /programs/:id/edit   | ProgramsController#edit    | Get an HTML form for editing an existing program                                                                                                          |
| POST      | /programs/:id        | ProgramsController#update  | Update an existing program                                                                                                                                |
| POST      | /programs/:id/delete | ProgramsController#destroy | Delete an existing program, probably redirect to the #index method                                                                                        |

### API design
See [[API Design Principles and Best Practices|API-Design-Principles-and-Best-Practices]] for more.

### API routing convention

For the same resource accessed via JSON API the routes should be under the "/api" namespace and naturally do not require form-serving endpoints:

| HTTP verb | URL path          | Controller#method             | Use                                   |
| --------- | ----------------- | ----------------------------- | ------------------------------------- |
| GET       | /api/programs     | ProgramsApiController#index   | Get a list of all programs            |
| POST      | /api/programs     | ProgramsApiController#create  | Create a new program                  |
| GET       | /api/programs/:id | ProgramsApiController#show    | Get the details of a specific program |
| PATCH/PUT | /api/programs/:id | ProgramsApiController#update  | Update an existing program            |
| DELETE    | /api/programs/:id | ProgramsApiController#destroy | Delete an existing program            |

## General

### TODOs

For the entire code base we build on the [Google Java TODO guidance](https://google.github.io/styleguide/javaguide.html#s4.8.6-comments).

TODOs should always link to a GH Issue so that their work can be tracked and prioritized along with further context.

They should follow the following format including the Issue ID: `// TODO(#XXXXX): <describe the TODO>`

TODOs are at the discretion of their author and are permissible for:
* Scaffolding out near term work
* Identifying bugs
* Calling out issues that may be important to a code reader.
  * This is a trial as of Sept 2026. After 6 months we'll revisit to see if this feels too noisy.
  * As of Sept 1 there are 164 TODOs, 100 of which specify a GH issue, among the codebase's ~300k lines.

TODOs should not:
* Be present for every GH Issue.
* Be vague in why they exist or what it takes to complete them.