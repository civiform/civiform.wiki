## Table of Contents

- [API Guiding Principles](#api-guiding-principles)
  - [Do not break backwards compatibility](#do-not-break-backwards-compatibility)
  - [Plan for future flexibility](#plan-for-future-flexibility)
  - [The CSV is (primarily) for people, JSON is for machines](#the-csv-is-primarily-for-people-json-is-for-machines)
  - [Use Google AIPs and JSON:API as a reference](#use-google-aips-and-jsonapi-as-a-reference)

- [Best Practices](#best-practices)
  - [Overall Design](#overall-design)
    - [Use a Resource-Oriented API Architecture Style](#use-a-resource-oriented-api-architecture-style)
  - [Naming Conventions](#naming-conventions)
    - [Endpoint Naming Conventions and HTTP Verbs](#endpoint-naming-conventions-and-http-verbs)
    - [API Versioning](#api-versioning)
    - [JSON Field Naming Conventions](#json-field-naming-conventions)
    - [Path Segments vs Query Parameters](#path-segments-vs-query-parameters)
    - [Admin vs Applicant namespace](#admin-vs-applicant-namespace)
    - [Enums](#enums)
  - [Security](#security)
    - [Authorization](#authorization)
    - [Don't trust client inputs (maintain state with opaque and signed identifiers)](#dont-trust-client-inputs-maintain-state-with-opaque-and-signed-identifiers)
  - [Data Model](#data-model)
    - [Don't remove identifiers](#dont-remove-identifiers)
    - [Don't repurpose identifiers](#dont-repurpose-identifiers)
    - [Use caution when extending enums](#use-caution-when-extending-enums)
    - [Use enums instead of booleans](#use-enums-instead-of-booleans)
    - [Use a child object to group related fields](#use-a-child-object-to-group-related-fields)
    - [Use caution when choosing or changing implementation details](#use-caution-when-choosing-or-changing-implementation-details)
    - [Avoid depending on user-provided text](#avoid-depending-on-user-provided-text)
  - [Behavior](#behavior)
    - [Error Codes](#error-codes)
    - [Idempotence](#idempotence)
    - [State Transitions](#state-transitions)
  - [Miscellaneous](#miscellaneous)
    - [Pagination](#pagination)
    - [Keep scale in mind](#keep-scale-in-mind)
    - [Instrumentation](#instrumentation)
  - [Processes](#processes)
    - [Deprecating or Changing Features](#deprecating-or-changing-features)
- [Additional guidance we're not including](#additional-guidance-were-not-including)
  - [Don't expose internal IDs](#dont-expose-internal-ids)


> [!NOTE]
> The key words _MUST_, _MUST NOT_, _REQUIRED_, _SHALL_, _SHALL NOT_, _SHOULD_, _SHOULD NOT_, _RECOMMENDED_,  _MAY_, and _OPTIONAL_ in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## API Guiding Principles

### Do not break backwards compatibility
Changes to the API itself _MUST NOT_ break API consumers. This covers both changes to the API itself, and changes CiviForm admins make to programs or questions.

Some examples of what this means:
- Once a field is in the API, we _MUST NOT_ remove it because someone might be depending on it.
- We _MUST NOT_ change the meaning, formatting, or semantics of existing fields.
- Even if a question is removed from a program, we still _MUST_ return it in the API, because consuming code might be expecting it.
- If breaking changes must be introduced, the API version _MUST_ be incremented. See [API Versioning](#api-versioning) for more.

#### Further Reading
- [AIP-180: Backwards compatibility](https://google.aip.dev/180)

### Plan for future flexibility
This is the corollary to "Do not break backwards compatibility".

Because we can't remove or update fields after they've been added, we _SHOULD_ keep future flexibility in mind. Additionally, even if it's not an explicit promise of the API, API consumers may come to depend on it. (See [Hyrum's Law](https://www.hyrumslaw.com/#:~:text=Not%20all%20consumers%20depend%20upon,it%20will%20violate%20consumer%20expectations.))

For example:
- Instead of including an `author` field on a book object that holds the author's name, we might structure it as a child object, like
    ```json
    {
      "title": "A Civic Technologist's Practice Guide",
      "isbn": "978-1735286501",
      "author": {
        "name": "Cyd Harrell",
      }
    }
    ```  
  This allows us to add additional author information in the future without adding too many top-level fields to the `book` object. Use this strategy when it's reasonably likely that this object could grow in the future.
- Name properties specifically, to allow adding other related fields. Instead of `author`, name the field `author_name` so you can later add `author_birthday`. Use this as an alternative to a full child object, when it's likely you'll only want to include a couple fields about an entity in the parent object.
- Leave room for options to be added in the future. For example, by using enums instead of booleans. See [Use enums instead of booleans](#use-enums-instead-of-booleans) below.

### The CSV is (primarily) for people, JSON is for machines
The semantics of the JSON API and the CSV _SHOULD_ be the same.

The JSON API is primarily designed for machine consumption, while the CSV export is optimized for human readability. This will result in some differences between how information is presented, but the semantics of the data should be the same.

For example, if the JSON API exposes a `submitter_type` concept that can be `APPLICANT` or `TRUSTED_INTERMEDIARY`, the CSV _SHOULD_ use the same semantics. We _SHOULD NOT_ expose it as an `is_TI` column that's either `true` or `false`, because this is semantically different from the enum exposed in the JSON API.

The CSV's  prioritization of human readability _MAY_ allow for backwards-incompatible changes, but they _MUST_ be approached with caution and with the full support of the governance committee.

Note that some civic entities use the CSV as part of a process that involves uploading it into their CRM or analytics tools, so a backwards-incompatible change could still cause problems.

### Use Google AIPs and JSON:API as a reference
For design and style questions not answered here, designs _SHOULD_ fall back to the [Google API Improvement Proposals](https://google.aip.dev/) and [JSON:API](https://jsonapi.org/).

AIPs assume Protocol Buffers as the wire format, so not every requirement will apply perfectly, but they are _RECOMMENDED_ as the starting point.

Maintainers _SHOULD_ update this document with additional best practices and design principles, especially when making a design decision that isn't covered in this document (such as query params), or one that contravenes the Google AIPs or JSON:API.

Additionally, APIs _MAY_ respect the precedent set by existing functionality when it conflicts with the guidance from this document or the AIPs.

#### Further Reading
- [AIP-200: Precedent](https://google.aip.dev/200)

## Best Practices
### Overall Design

#### Use a Resource-Oriented API Architecture Style
We use "resource-oriented" as a more specific term than RESTful. 

For CiviForm, a "resource-oriented" API architecture style means:
- The API _MUST_ be stateless. There is no "session" for the server to keep track of, and requests do not need to be made in a specific order to get the server to behave in a certain way.
- JSON _SHOULD_ be the wire format.
- Each path _MUST_ represent a specific resource (noun) available over the API (such as applications, programs, etc.)
- The API _MUST_ make standard use of HTTP verbs to modify resources. See the "Methods" section of [AIP-121](https://google.aip.dev/121) for more.
- Available actions _MAY_ be included in the API response. See [State Transitions](#state-transitions) for more.

##### Rationale
A resource-oriented or RESTful architecture style follows industry norms and tooling expectations.

##### Further Reading
- [AIP-121: Resource-oriented design](https://google.aip.dev/121)
- [Oreilly RESTful Web Services Chapter 4. The Resource-Oriented Architecture](https://www.oreilly.com/library/view/restful-web-services/9780596529260/ch04.html)
- [REST - Wikipedia](https://en.wikipedia.org/wiki/REST)

### Naming Conventions

#### Endpoint Naming Conventions and HTTP Verbs
As with the [HTML routing convention](https://github.com/civiform/civiform/wiki/Development-standards#html-routing-convention), the API paths _MUST_ be resource-oriented. (See the "Methods" section of [AIP-121](https://google.aip.dev/121) for more.)

Additionally:
- Multi-word values in paths _MUST_ be kabab-case, i.e. dashes instead of spaces.
- Resource names _MUST_ be plural if the path refers to a collection.
- Resources _SHOULD_ be nested under their logical parents. For example, `api/v1/admin/programs/:id/applications` fetches all the applications that belong to a specific program.

##### Rationale
Using standard HTTP verbs, as well as consistent pluralization, keeps interacting with the API predictable. 

##### Example
For paths fetching data about a trusted intermediary, this might look like this:

**HTTP Verb**|**Path**|**Request Body**|**Response**
-----|-----|-----|-----
GET|`/api/v1/admin/trusted-intermediaries`|None|A list of all TIs
POST|`/api/v1/admin/trusted-intermediaries`|New TI's data|The newly created TI
GET|`/api/v1/admin/trusted-intermediaries/:id`|None|The TI with the specified id
PUT|`/api/v1/admin/trusted-intermediaries/:id`|Used as a full replacement of the specified TI. Fields not in the request body are cleared.|The newly updated TI
PATCH|`/api/v1/admin/trusted-intermediaries/:id`|Used as a partial update of the specified TI. Fields not in the request body are unmodified.|The newly updated TI
DELETE|`/api/v1/admin/trusted-intermediaries/:id`|None|Deletes the TI with the specified id. No data is provided in the response.

##### Further Reading
- The "Methods" section of [AIP-121: Resource-oriented design](https://google.aip.dev/121)
- [AIP-122: Resource names](https://google.aip.dev/122)

#### API Versioning
An API version bump is represented by a change in the path, from `/api/v1/` to `/api/v2/`, and _MUST_ be used for large, backwards incompatible changes such as a complete redesign of the API's semantics.

##### Rationale
A new API version _MUST_ be considered carefully, as it will require maintaining both versions of the API until all API consumers are fully migrated to the new version.

#### JSON Field Naming Conventions
Fields in JSON objects _MUST_ follow these conventions:
- Names _SHOULD_ be in American English.
- Names _SHOULD_ use `lower_snake_case`.
- The same name _SHOULD_ be used for the same concept throughout the API.
- If the field contains a list, the API _SHOULD_ use the plural form of the noun.
- If the field is a single item, the API _SHOULD_ use the singular form of the noun.
- Names _SHOULD NOT_ include prepositions: Use `submitter`, not `submitted_by`.
- Names _SHOULD_ put the adjective before the noun: Use `submitted_applications`, not `applications_submitted`.
- For booleans, the `is` _SHOULD_ be omitted: Use `submitted`, not `is_submitted`.
- For booleans, positive booleans _SHOULD_ be used: Use `enabled`, not `disabled`, and use `required`, not `optional`. This is because `enabled: true` is easier to reason about than double-negatives, like `disabled: false` or `optional: false`.
- Fields _SHOULD_ be named specifically: Use `author_name`, rather than `author`, to allow for a future `author_country` field.
- If a field contains information about a resource's state, it _SHOULD_ end in `_state`, such as `revision_state` or `submission_state`.
- If a field contains a quantity with a clear unit of measurement, it _MUST_ include the unit of measurement  as the suffix: Use `distance_km`, not `distance`.
- If a field contains a number of items, the field _SHOULD_ use the suffix `_count`: Use `applicant_count`, not `num_applicants`.
- If a field represents a point in time, it _SHOULD_ be in UTC time and be suffixed with `_time`: Use `submission_time`, not `submitted_at`.
- If a field represents a specific date, it _SHOULD_ use the suffix `_date`: Use `submission_date`, not `date_submitted`.
- If a field represents a duration, the field _SHOULD_ use the suffix `_duration` and the unit of measure: Use `application_duration_seconds`, not `time_to_complete`. Fields _MAY_ use a more specific suffix, such as `_delay` or `_latency`.

##### Rationale
Consistent naming conventions keep interacting with the API predictable and simpler to reason about.

##### Further Reading
- [AIP-140: Field names](https://google.aip.dev/140)
- [AIP-141: Quantities](https://google.aip.dev/141)
- [AIP-142: Time and duration](https://google.aip.dev/142)
- [AIP-148: Standard fields](https://google.aip.dev/148)
- [AIP-216: States](https://google.aip.dev/216)

#### Path Segments vs Query Parameters
Path segments in the URL _SHOULD_ be used for defining the resource and its location within the API, and query parameters _SHOULD_ be used for requesting a variation of that resource, such as a filtered version.

##### Example
There are two ways to expose just the Trusted Intermediaries that belong to a specific org:
1. As a nested entity list under the org:
   ```
   civiform.mystate.gov/api/v1/admin/trusted_intermediary_org/:id/trusted_intermediaries
   ```
2. As a query parameter:
   ```
   civiform.mystate.gov/api/v1/admin/trusted_intermediaries?parent_org=:id
   ```

APIs _SHOULD_ use the first option if the child resource is highly coupled to the parent, and only makes sense in the context of the parent (such as for applications to a program). APIs _MAY_ use the second option if the resource makes sense on its own, but it's useful to filter to a subset.

##### Rationale
In a resource-oriented architecture, a resource should be reachable at a specific path that communicates its relationship with other resources.

#### Admin vs Applicant namespace
APIs meant for admin use _MUST_ be namespaced under `/api/v1/admin`, APIs for applicants (e.g. if we were to build a PWA frontend that interacted with the server via APIs instead of server-rendered pages) _MUST_ be namespaced under `api/v1/applicant`.

##### Rationale
Namespacing applicant-facing APIs under a separate path clarifies their usage and makes securing them easier. In the future, we can move admin-facing APIs to a separate server if necessary.

#### Enums
Enum members _MUST_ be formatted in `ALL_CAPS_SNAKE_CASE`. 

##### Rationale
JSON doesn't have an enum type, so using consistent formatting for enums makes it clear which fields are enums. `ALL_CAPS_SNAKE_CASE` is the simplest string format for Java enums and doesn't require additional boilerplate code.

##### Further Reading
- [AIP-126: Enumerations](https://google.aip.dev/126)
- [AIP-216: States](https://google.aip.dev/216)

### Security

#### Authorization
APIs _MUST_ follow the Principle of Least Privilege.

For example, an API key should be scoped to a particular program, or only allow read access.

##### Rationale
API Keys should provide as limited permissions as possible while still being useful, to limit the impact of a security incident.

##### Further Reading
- [Wikipedia - Principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege)

#### Don't trust client inputs (maintain state with opaque and signed identifiers)
APIs _MUST NOT_ trust inputs provided by clients. APIs _MUST_ sign and verify all values passed to the client that need to be trusted by the server in future requests.

##### Example
Sometimes the client needs to keep track of state, such as which page of results should be requested. Instead of letting the client pass the ID of the next item in the list, we create an opaque token containing this information on the server and sign it, and pass it to the client to pass back with their next request.

##### Rationale
Having the applicant hold the state in a token keeps the API itself stateless. Using a signed token allows us to validate the token's validity without trusting API clients.

##### Further Reading
- [Page Tokens from CiviForm API V1 design](https://docs.google.com/document/d/1yVMv-FA_UKrftsstSMlL5RW_4VyIn4lwqc0I57zAL6c/edit#bookmark=id.t8kh3b5e7y3m)

### Data Model

#### Don't remove identifiers
Identifiers exposed in the API, such as question names, enums, and option admin names _MUST NOT_ be removed.

##### Example
Members of an enum _MUST NOT_ be removed from the API.

This includes user-provided and configurable identifiers, such as the questions in a program. For example, an admin removing a question from a program _MUST NOT_ remove the question from the API response.

##### Rationale
Client code might be built assuming the identifier is present, so removing it could cause client code to break.

##### Further Reading
- [AIP-180: Backwards compatibility](https://google.aip.dev/180)

#### Don't repurpose identifiers
APIs _MUST NOT_ allow repurposing question names, option admin names, or other identifiers with specific meanings.

##### Example
If a question is named `applicant_income` and is a text question, the API must not allow it to be repurposed to refer to a number question, as this could break client code.

##### Rationale
Changing the type of object an identifier refers to can break client code. Changing the semantic meaning of identifiers, such as option admin names, can result in applications being incorrectly processed.

##### Additional Considerations
Additionally, it is _NOT RECOMMENDED_ for admins to reuse option admin names.

For example, if a checkbox question has options with admin names `no_education`, `some_education`, and `finished_college`, and `some_education` is used to mean "started high school", the question _SHOULD NOT_ be updated such that `some_education` now means "finished high school" to applicants.

An admin repurposing an option admin would result in the same value having a different meaning, depending on the program version, which could result in applications being incorrectly processed.

CiviForm cannot prevent admins from making changes like this if it also allows them to change the user-facing text for an option, but it _SHOULD_ provide guidance to discourage admins from making such changes.

##### Further Reading
- [AIP-180: Backwards compatibility](https://google.aip.dev/180)

#### Use caution when extending enums
APIs _MUST NOT_ change the semantic meanings of existing members when extending enums.

##### Example
An enum called `application_state` might have the members `DRAFT`, `SUBMITTED`, and `OBSOLETE`. It may be desired to add more steps of the review process to this enum by adding `PENDING_REVIEW` and `REVIEWED` statuses, but this could break client code.

A client might reasonably have code that filters for `SUBMITTED`, thinking it will get all submitted applications, but with this change it would need to filter for applications with three `application_state`s: `SUBMITTED`, `PENDING_REVIEW`, and `REVIEWED` to get the same set of applications that was covered previously by `SUBMITTED`.

Instead, a new `review_state` field should be used to track the applications review state.

##### Rationale
Client code might be built assuming the enum is complete, and splitting a member into more specific members could cause consuming code to miss applications.

##### Further Reading
- [AIP-126: Enumerations](https://google.aip.dev/126)
- [AIP-180: Backwards compatibility](https://google.aip.dev/180)

#### Use enums instead of booleans
APIs _SHOULD_ use enums instead of booleans.

Additionally, APIs _MUST_ [Use caution when extending enums](#use-caution-when-extending-enums).

##### Example
Instead of `{"published": true}`, which leaves no room for extension, use `{"publish_state": "PUBLISHED"}`. This allows for an additional `UNPUBLISHED` state in the future, if necessary.

##### Rationale
Booleans lock the data model into two options that can never be extended. An enum _MAY_ be added to in the future (with care).

##### Further Reading
- [AIP-126: Enumerations](https://google.aip.dev/126)
- [AIP-180: Backwards compatibility](https://google.aip.dev/180)
- [AIP-216: States](https://google.aip.dev/216)

#### Use a child object to group related fields
APIs _MAY_ use child objects to group related fields and allow for future flexibility. When it's expected that there will be a lot of related fields, APIs _SHOULD_ use a child object to avoid cluttering the top level object.

##### Example
Instead of including all `author` fields in the top level object, such as `author_name` and `author_country`, we group them under an `author` child object.

```json
{
  "title": "A Civic Technologist's Practice Guide",
  "isbn": "978-1735286501",
  "author": {
    "name": "Cyd Harrell",
    "country": "United States"
  }
}
```

##### Rationale
Grouping related fields under a child object keeps the JSON cleaner and allow for future flexibility when introducing new related fields.


#### Use caution when choosing or changing implementation details
Implementation details of an API feature _MUST_ be chosen, and changed, with caution, because they might come to be relied on by API clients.

Implementation details and the relationships they imply, although not explicitly promised by the specification, might come to be relied on by clients. More specifically:
- APIs _SHOULD_ use a new identifier if they don't want to imply a relationship with an existing one.
- API designers _MUST_ use caution when changing implementation details of an API, such as how a list is sorted.

##### Example
For example, the API might expose a `revision_set_id` that ties all revisions of the same application together. It could use an entirely new value for this ID, or it could use the `application_id` of the first application in the set.

The way this ID is picked is an implementation detail because the API is not intending to promise a relationship between the `revision_set_id` and the `application_id`. However, if the `application_id` is used as the `revision_set_id`, clients may come to rely on this behavior even if it's not explicitly promised by the field name. In the future, if we wanted to change the ID to be generated a different way, we may break API clients.

Similarly, the API documentation may not explicitly promise that results are sorted in reverse-chronological order, but if that is how the API has always behaved it is likely that clients will come to rely on that behavior.

##### Rationale
API clients may come to depend on the implementation behavior, even if it's not in the spec. Changing the implementation in the future would then break clients unintentionally, so it's best not to imply a relationship we don't intend to maintain.

##### Further Reading
- [Hyrum's Law](https://www.hyrumslaw.com/)

#### Avoid depending on user-provided text
APIs _SHOULD NOT_ use user-provided text as the property name in a JSON object or elsewhere in the data model, as it restricts future flexibility.

##### Example
If the answer to a "What colors do you like?" question was structured like below, with the admin-provided answer options as keys, we could never add additional metadata to the object because it might collide with an admin-provided option. If an admin added an option with the admin name `answer_date` it'd collide with the `answer_date` metadata property.

```json
{
  "application": {
    "liked_colors": {
      "red": true,
      "orange": false,
      "yellow": true,
      "answer_date": "2023-10-19"
    }
  }
}
```

Instead, structure the API representation of the answers to multi-option questions as an array of selected options. Traversing the application object does not require knowing the admin name of an option, and there's no risk of collisions between object properties and admin-provided admin names. This structure looks like:

```json
{
  "application": {
    "liked_colors": {
      "selections": ["red", "yellow"],
      "answer_date": "2023-10-19"
    }
  }
}
```

##### Rationale
Using user-provided text in the data model restricts future flexibility and could result in name collisions with user-provided values.

##### Exceptions
The data model already relies on user-provided text in a critical way: The answers in the application object are keyed by the question name, which is provided by admins. In this instance, it was the best way to structure the application object in a way that could be processed by existing tools.

Going forward, APIs _SHOULD_ avoid this unless it's been confirmed it's the best way to structure the data for export and works well with tools used to process data, such as IBM Cloud Pak for Data and Microsoft Dynamics.

### Behavior
#### Error Codes
APIs _MUST_ use HTTP standard error codes. For example:
- A malformed request should return `400`.
- Unauthenticated should return `401`.
- Unauthorized should return `403`.

If a request is rate-limited, the response _MUST_ include a `Retry-After` header field.

##### Rationale
Using standard HTTP conventions keeps the API predictable to use.

#### Idempotence
Making a request multiple times _SHOULD_ have the same result as making it once.

##### Example
If a client needs to update a value, it _MUST_ set that value explicitly or be provided a state-transition endpoint to change it. APIs _MUST NOT_ use an action like `increment` that increments the value each time it's called, because it's not idempotent.

##### Strategies and Exceptions
`POST` and `PATCH` are not idempotent by default. `POST` creates a new resource or initiates an action, while `PATCH` updates a resource and is dependent on the initial state of the resource. There are several strategies to make these safe to call multiple times. Among them are:
- Use a state-transition endpoint to modify a resource. If the resource is already in the requested state, calling the endpoint is a no-op.
- Add a client-generated idempotency key to the request, which is checked by the server. If the key has been seen before, stop executing the request.
- Add ETags to a `GET` request, and return it in a follow-up `PATCH`. If the provided ETag doesn't match the current state of the resource then the `PATCH` is invalid and should be rejected.

Ultimately, it may be that failing a request or creating duplicate resources is the right behavior for a use-case, but APIs _SHOULD_ default to having endpoints that are safe to retry.

##### Rationale
Sending requests over the network is sometimes unreliable and requests often need to be retried.

##### Further Reading
- [AIP-155: Request identification](https://google.aip.dev/155)

#### State Transitions
State transitions _SHOULD_ be exposed via URLs provided in the API response for that resource.

##### Example
The actions available on an application _MAY_ be exposed in the response in a manner similar to the example below, where the `opaque_token` includes the application ID, the action to take, and is signed by the server. Additionally, a `PUT` request _SHOULD_ be used for state transitions.

```json
{
  "applicant_id": 1123,
  "application_id": 5813,
  "application": {...},
  "actions": {
	"approve": "https://civiform.gov/api/v1/admin/actions/{opaque_token}",
	"deny": "https://civiform.gov/api/v1/admin/actions/{opaque_token}"
  }
}
```
_The above is an example. The actual interaction will be defined in a future TDD._

##### Rationale
Exposing the available state transitions in the response makes it easy for API clients to understand the available actions. It allows for future flexibility because API clients should always look up the URL to use from the API response, instead of hand-crafting it based on the documentation.  

Using an opaque, signed identifier in these URLs prevents API clients from attempting to hand-craft URLs, which could be error-prone.

##### Further Reading
- [Wikipedia - HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) (Hypermedia as the Engine of Application State)
- [Wikipedia - Richardson Maturity Model](https://en.wikipedia.org/wiki/Richardson_Maturity_Model)
- [AIP-216: States](https://google.aip.dev/216)

### Miscellaneous
#### Pagination
Endpoints that return unbounded collections _MUST_ provide pagination in their initial version, as adding pagination later is a backwards-incompatible change.

The existing pagination logic _SHOULD_ be re-used when writing new endpoints, as it provides the following required features:
- Pagination _MUST_ be provided via an opaque token provided to the client.
- This token _MUST_ include a signature signed with the application secret.
- This token _SHOULD_ be a base64 encoding of the following information:
  - The page size and page number of the next page.
  - An identifier for the last item of the previous page, to use in the query for the next page.
  - The parameters of the original API request, such as filters and ordering.
  - A signature signed with the application secret.

##### Rationale
APIs _SHOULD NOT_ provide `page_size` and `offset` query params because they may not always refer to the same resource set. For example, if a new application is submitted between requests, the "10th application" has changed.

APIs _SHOULD_ use an opaque token to prevent API clients from hand-crafting a URL to reach a specific application, and it should be signed to follow [Don't trust client inputs (maintain state with opaque and signed identifiers)](#dont-trust-client-inputs-maintain-state-with-opaque-and-signed-identifiers).

##### Further Reading
- Page Tokens in the [CiviForm API V1 Design](https://docs.google.com/document/d/1yVMv-FA_UKrftsstSMlL5RW_4VyIn4lwqc0I57zAL6c/edit#bookmark=id.t8kh3b5e7y3m)
- [AIP-158: Pagination](https://google.aip.dev/158)

#### Keep scale in mind
APIs _SHOULD NOT_ implement API features that won't scale to a state-wide CiviForm instance under high traffic (such as an unemployment program during a pandemic).

##### Example
Including the total number of results that match a query in the response does not have a large performance cost for a city-scale CiviForm instance, but may have a large performance cost for a state-wide program in California.

##### Rationale
While a feature may be trivial to implement now, the API _MUST_ maintain the same behavior even if the underlying performance characteristics change.

#### Instrumentation
APIs _SHOULD_ be instrumented with as much granularity as the rest of the application. Adding logging and metrics should be part of any API feature's design.

##### Example
Logs might include errors and filters applied.

Metrics worth tracking might include API response time, counters for the number of requests to an endpoint, and the number of items returned.

##### Rationale
Instrumentation enables admins and IT teams to track API response times, page sizes, and find candidates for optimization.

### Processes
#### Deprecating or Changing Features
When deprecating an API feature or making backwards-incompatible updates, API developers _MUST_ follow one of two options:
- Increment the version number, and make all new changes under that new path. See [API Versioning](#api-versioning) or more.
- API Features _MAY_ be removed or changed without incrementing the version number, but this _MUST_ be approached with caution using the process below.

When removing a feature, API developers _MUST_ ensure that no deployment is currently using it. Developers _MUST_ follow these steps:
1. Reach out to every civic entity individually to confirm the feature is no longer used. Asking at a large meeting like the Governance Committee is a good first step, but not all Civic Entities attend every meeting.
1. Move the feature behind a feature flag that is defaulted to `false` and named to match the [[feature flag naming convention|Feature-Flags#flag-naming-conventions]] (e.g. use `REMOVE_API_REVISION_STATE_FIELD_ENABLED: false`, not `API_REVISION_STATE_FIELD_DISABLED: false` or `API_REVISION_STATE_FIELD_ENABLED: true`.)
1. Wait for every Civic Entity to deploy the release containing this feature flag.
1. Wait for every Civic Entity to turn the feature flag off, and confirm that their data pipelines still work as expected.
1. Wait a release after every civic entity has turned off the feature flag, and then default the flag to `true` in the next release.
1. After another release, remove the flag and any code that's now unused.

##### Rationale
Using a feature flag to carefully disable the API feature lets CiviForm Admins control when the feature is turned off for their instance, and quickly re-enable it if it turns out an API client is using it.

##### Exceptions
Only in exceptional circumstances should a feature be removed without using a feature flag. For example, if the feature was just added, there's a problem with it, and no Civic Entity is using it yet.

##### Further Reading
- [Feature Flags](https://github.com/civiform/civiform/wiki/Feature-Flags) in the CiviForm Wiki

## Additional guidance we're not including
#### Don't expose internal IDs
Don't expose internal identifiers, such as primary keys or IDs.

##### Rationale
Clients may come to rely on internal IDs, making future database migrations difficult.

##### Reason for not including
We already expose applicant IDs, program IDs, and application IDs throughout CiviForm. If we needed to do a database migration that changed IDs, we'd need to preserve the existing IDs anyway.

