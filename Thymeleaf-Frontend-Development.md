## What is Thymeleaf

[Thymeleaf](https://www.thymeleaf.org/) is a template engine that allows us to generate HTML on the server side using HTML-like syntax, rather than Java, which is what is used for J2HTML. It has the ability to process variable expressions and internationalize strings, among other features, while retaining the look and feel of HTML.

## Code Structure

When a request comes in at a URL, it is handled by the [routes file](https://github.com/civiform/civiform/blob/cef99f1fbac4ba4d0a13d165e913d1c4bb8b22c2/server/conf/routes#L4), which tells the app where to send those HTTP requests. The java controller that handles each requests delegates it to a Java view. The View classes are where Thymeleaf diverges from the J2HTML implementation. In general, for each unique page we show the user, there are two Views: one that uses J2HTML, and the other that uses Thymeleaf. Thymeleaf Views should be named `NorthStar[ViewName]View.java` to distinguish them.

### Views

A North Star View contains very minimal logic. For the most part, it is passing through the variables that Thymeleaf needs to render the page and setting them on a PlayThymeleafContext variable, and then invoking Thymeleaf to process the top level template for that page.  Views can contain simple logic, but complex logic should be delegated to services. 

A few things to note:
* All Views should extend [NorthStarApplicantBaseView](https://github.com/civiform/civiform/blob/main/server/app/views/applicant/NorthStarApplicantBaseView.java). This class adds variables to the Thymeleaf context that are used across multiple pages (stylesheets, USWDS js, information needed for header, etc.)
* When passing variables to Thymeleaf, remember that Thymeleaf is capable of calling methods and accessing parameters in java classes, so if you have an instance `foo`, and you need `foo.bar()` and `foo.baz()` and `foo.ba()` in the template, you can just pass in foo and invoke those methods in the template.

### Templates

Each Thymeleaf View should process one Template, which should render the entire page. The template file should be named `[ViewName]Template.html` Portions of DOM can be split up into Fragments. Fragments should be in files named `[FragmentName]Fragment.html`. Multiple fragments can be in one Fragment file, but they should be related and sufficiently large fragments should be broken into their own file.

### Tips and Tricks

* Developers **SHOULD NOT** use [th:utext](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#unescaped-text), `[()]` [escape sequences](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#expression-inlining), or [JavaScript inlining](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#javascript-inlining) unless there is no alternative, and **MUST NOT** use them with any user data, for security reasons.
* We can [parameterize fragments](https://www.baeldung.com/spring-thymeleaf-fragments#parametrized-fragments) in order to invoke a fragment with different arguments, as well as to reduce the risk of accidentally accessing the wrong variable, since by default all variables in the Thymeleaf context are available globally.
* We generally use `th:replace` to invoke a fragment, instead of `th:insert`. This replaces the element in the calling template with the top level HTML tag of the fragment. It's important not to put any other attributes on the element being replaced, as they will be lost (for instance, if you write `<div th:if="${showCondition} th:replace="~{file :: fragmentName)}>"` the fragment will always be shown, because `th:replace` happens first, and overwriting the element, so the `th:if` is lost).
* We have not been able to get static method calls or enums working in Thymeleaf (See [#6910](https://github.com/civiform/civiform/issues/6910)).

## USWDS

TODO

## Migration Plan

TODO

### Implementing a feature in J2HTML and Thymeleaf at the same time

TODO