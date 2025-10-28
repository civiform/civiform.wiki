## What is Thymeleaf

[Thymeleaf](https://www.thymeleaf.org/) is a template engine that allows us to generate HTML on the server side using HTML-like syntax, rather than Java, which is what is used for J2HTML. It has the ability to process variable expressions and internationalize strings, among other features, while retaining the look and feel of HTML.

> [!NOTE]
> General Thymeleaf documentation can be found [here](https://www.thymeleaf.org/documentation.html)

## Video
We had a tech talk on Thymeleaf which contains a lot of similar info to this page, and the video can be found [here](https://drive.google.com/file/d/10Vwbsc6Rv2WJnmu_pzVoQmd_RVnRwdO1/view)

## Code Structure

When a request comes in at a URL, it is handled by the [routes](https://github.com/civiform/civiform/blob/cef99f1fbac4ba4d0a13d165e913d1c4bb8b22c2/server/conf/routes#L4) file, which tells the app where to send those HTTP requests. The java controller that handles each requests delegates it to a Java view. The View classes are where Thymeleaf diverges from the J2HTML implementation. In general, for each unique page we show the user, there are two Views: one that uses J2HTML, and the other that uses Thymeleaf. Thymeleaf Views should be named `NorthStar[ViewName]View.java` to distinguish them.

### Views

A North Star View contains very minimal logic. For the most part, it is passing through the variables that Thymeleaf needs to render the page and setting them on a `PlayThymeleafContext` variable, and then invoking Thymeleaf to process the top level template for that page.  Views can contain simple logic, but complex logic should be delegated to services. 

A few things to note:
* All Views should extend [NorthStarApplicantBaseView](https://github.com/civiform/civiform/blob/main/server/app/views/applicant/NorthStarApplicantBaseView.java). This class adds variables to the Thymeleaf context that are used across multiple pages (stylesheets, USWDS js, information needed for header, etc.)
* When passing variables to Thymeleaf, remember that Thymeleaf is capable of calling methods and accessing parameters in java classes, so if you have an instance `foo`, and you need `foo.bar()` and `foo.baz()` and `foo.ba()` in the template, you can just pass in `foo` and invoke those methods in the template.

### Templates

Each Thymeleaf View should process one Template, which should render the entire page. The template file should be named `[ViewName]Template.html` Portions of DOM can be split up into Fragments. Fragments should be in files named `[FragmentName]Fragment.html`. Multiple fragments can be in one Fragment file, but they should be related and sufficiently large fragments should be broken into their own file.

When adding comments to a template or fragment, use [Thymeleaf parser-level comment blocks](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#thymeleaf-parser-level-comment-blocks) which are removed from the block when when Thymeleaf parses it. Plain HTML comment blocks get rendered to the client. 

All template and fragment files should be placed in `views/applicant` or `views/questiontypes`

### Icons

Icons are supported by a [custom processor](https://github.com/civiform/civiform/blob/main/server/app/views/tags/IconElementTagProcessor.java) to make usage easy.

#### New Icons

1. Find a new USDWS standard icon at https://designsystem.digital.gov/components/icon/
    * If the icon is not a USWDS standard icon, ask UX to provide an SVG.
1. Copy the SVG file from the uswds package at `node_modules/@uswds/uswds/dist/img/usa-icons/*` into `server/app/assets/Images/uswds/icon-foo.svg`
1. Add the SVG to [server/app/assets/Images/uswds/](https://github.com/civiform/civiform/blob/main/server/app/assets/Images/uswds/)

#### Existing Icons

Icons can be used with the following snippet. Replace `foo` with the name of the icon.

```
<cf:icon type="icon-foo" />
```

## Commonly used Thymeleaf features
* Variables are accessed using the `${variableName}` syntax. Example: `<div th:text="${variableName}"></div`
* Localized strings are looked up from the messages file using `#{button.review}` syntax, with the value coming from the messages file
* We can specify placeholder values in messages like this: `#{button.review(${foo}, ${bar}}` 
* For variables used multiple times within a block, we can use `th:with="newVariable=${foo.bar().baz()}"` which can then be accessed as `${newVariable}` within that element.
* `th:each` allows iterating through lists
* `th:if` allows conditionally adding an element to the DOM.

## Tips and Tricks

* Developers **SHOULD NOT** use [th:utext](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#unescaped-text), `[()]` [escape sequences](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#expression-inlining), or [JavaScript inlining](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#javascript-inlining) unless there is no alternative, and **MUST NOT** use them with any user data, for security reasons.
* We can [parameterize fragments](https://www.baeldung.com/spring-thymeleaf-fragments#parametrized-fragments) in order to invoke a fragment with different arguments, know which variables are available, and reduce the risk of accidentally accessing the wrong variable, since by default all variables in the Thymeleaf context are available globally.
* We generally use `th:replace` to invoke a fragment, instead of `th:insert`. This replaces the element in the calling template with the top level HTML tag of the fragment. Due to the [operator precedence ordering](https://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf.html), it's important not to put any other attributes on the element being replaced, as they will be lost (for instance, if you write `<div th:if="${showCondition}" th:replace="~{file :: fragmentName)}>"` the fragment will always be shown, because `th:replace` happens first, and overwriting the element, so the `th:if` is lost).
* We have not been able to get static method calls or enums working in Thymeleaf (See [#6910](https://github.com/civiform/civiform/issues/6910)).
* Instances of embedding HTML within a message can be difficult in Thymeleaf (e.g. a message that includes a link on some of the text). This is because to include the HTML, the outer message element needs to use th:utext instead of th:text. But then on the inner HTML, Thymeleaf can no longer evaluate, so you can't use th:text or other attributes to populate content inside of the html. [This pr](https://github.com/civiform/civiform/pull/11749/files#diff-f7042541a9de68608ad95d83ccf0a267607a4daac04e21a46723c1d001f40dbbR425) has an example of how to do this: 
```
<p
    th:with="homepageText=#{map.homepage},
         contactUsText=#{map.contactUs},
         homepageHtml='<a class=\'usa-link\' href=\'' + ${homeUrl} + '\'>' + ${homepageText} + '</a>',
         contactUsHTML='<a class=\'usa-link\' href=\'' + 'mailto:' + ${supportEmailAddress} + '\'>' + ${contactUsText} + '</a>'"
    th:utext="#{map.geoJsonErrorText(${homepageHTML}, ${contactUsHTML})}"
></p>
```

## USWDS

Where one exists, we prefer to use [USWDS components](https://designsystem.digital.gov/components/overview/) and styles. This provides a UX consistent with other government websites, and USWDS components are designed with a11y in mind. We want to use USWDS styles over Tailwind styles where possible.

> [!TIP]
> USWDS has tailwind-like utility classes, which are listed on the [USWDS Utilities site](https://designsystem.digital.gov/utilities/).

When we talk about USWDS "components", we mostly mean that we are adding appropriate CSS classes to elements. USWDS uses some JavaScript to look for those CSS classes and make the elements dynamic in some cases (launching modals, opening a date picker, accordions, etc). For the most part, this means that we don't need to use much TypeScript on the frontend, and most of it can go away when the Thymeleaf code is live. The few exceptions are modals, toasts, and enumerator questions.

We try to modify the styles on USWDS components as little as possible, but there are instances where the default style creates an unintended result. In those cases, we can add custom styles to [_uswds-theme-custom-styles.scss](https://github.com/civiform/civiform/blob/main/server/app/assets/stylesheets/uswds/_uswds-theme-custom-styles.scss). As this file gets bigger, we can think about a refactor to split up the styles into a more modular setup.

## Example PRs
* [Creating a new page](https://github.com/civiform/civiform/pull/7448)
* [Creating a modal](https://github.com/civiform/civiform/pull/7612)
* [Render a question type](https://github.com/civiform/civiform/pull/7005)
