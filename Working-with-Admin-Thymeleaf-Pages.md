> [!NOTE]
> This is still a work in progress.

# Table of Contents

- [Terminology](#terminology)
- [Adding Page Views](#adding-page-views)
  - [Naming Convention](#naming-convention)
  - [Class Diagram](#class-diagram)
  - [Lifecycle Sequence Diagram](#lifecycle-sequence-diagram)
  - [ViewModel](#viewmodel)
    - [Example with additional data helper methods](#example-with-additional-data-helper-methods)
  - [View](#view)
    - [Example with additional rendering helper methods](#example-with-additional-rendering-helper-methods)
    - [Adding variables to Thymeleaf context](#adding-variables-to-thymeleaf-context)
    - [Adding page specific stylesheets or javascript libraries](#adding-page-specific-stylesheets-or-javascript-libraries)
  - [Template](#template)
    - [Alternate with optional `scripts` fragment](#alternate-with-optional-scripts-fragment)
    - [Code Completion](#code-completion)
  - [Rendering in controller](#rendering-in-controller)
- [Adding Partial Views](#adding-partial-views)
  - [Class Diagram](#class-diagram-1)
  - [Lifecycle Sequence Diagram](#lifecycle-sequence-diagram-1)
  - [Naming Convention](#naming-convention-1)
  - [ViewModel](#viewmodel-1)
  - [View](#view-1)
  - [Template](#template-1)
- [Adding Layout Views](#adding-layout-views)
  - [Naming Convention](#naming-convention-2)
  - [Update the LayoutTemplate class with the new Layout](#update-the-layouttemplate-class-with-the-new-layout)
  - [ViewModel](#viewmodel-2)
  - [View](#view-2)
    - [Adding variables to Thymeleaf context](#adding-variables-to-thymeleaf-context-1)
    - [Adding shared layout stylesheets or javascript libraries](#adding-shared-layout-stylesheets-or-javascript-libraries)
  - [Template](#template-2)
- [Thymeleaf Fragments](#thymeleaf-fragments)
  - [Naming Convention](#naming-convention-3)
  - [Fragment Model](#fragment-model)
  - [Fragment Template](#fragment-template)



# Terminology

Name      | File Type | Description
----------|-----------|------------
View      | java      | Manages the structure and rendering lifecycle of a Template.
ViewModel | java      | An object that contains the data needed by the Template. Layout templates do not use them directly.
Template  | html      | General term for any Page or Partial Thymeleaf template.
Fragment  | html      | A Thymeleaf fragment that is added in Templates for reusability and encapsulating more complex parts of a template. It is not standalone, nor rendered directly by the View. 

Name      | File Type | Description
----------|-----------|------------
Page      | html      | A Thymeleaf template that is the primary entry point for page content. This is injected into the Layout.
Partial   | html      | A Thymeleaf template that is the primary entry point for partial content. It does **not** have a Layout.
Layout    | html      | A Thymeleaf template that is the shell for the page and provides structure. It will have the `html` element.

# Adding Page Views

Pages come as triplet of files.

## Naming Convention

Recommended naming convention is:

- [Prefix]PageView.java
- [Prefix]PageViewModel.java
- [Prefix]Page.html

## Class Diagram

```mermaid
classDiagram
    class BaseViewModel {
        <<interface>>
    }
    
    class BaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +render() void
    }
    
    class AdminLayoutBaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +pageTemplate() String*
    }

    class AdminController:::grey {
        +getView() Result
    }

    class EditPageViewModel:::grey {
        +value1() String
        +value2() Boolean
        +valueN() String
    }
    
    class EditPageView:::grey {
        +pageTemplate() String
    }

    BaseView <|-- AdminLayoutBaseView : extends
    BaseView ..> BaseViewModel : uses
    AdminLayoutBaseView ..> BaseViewModel : uses
    BaseViewModel <|.. EditPageViewModel : implements
    AdminLayoutBaseView <|-- EditPageView : extends
    EditPageView ..> EditPageViewModel : uses
    AdminController ..> EditPageView : calls render()

    classDef grey fill:#666,stroke:#333,stroke-width:2px,color:#fff
```

## Lifecycle Sequence Diagram

```mermaid
sequenceDiagram
    participant PC as AdminController
    participant PVM as EditPageViewModel

    box rgb(52, 35, 99) View
        participant PV as EditPageView
        participant ABV as AdminLayoutBaseView
        participant BV as BaseView
    end

    participant T as EditPage

    activate PC
        PC->>PC: constructor injected view
    deactivate PC

    activate PVM
        PC->>PVM: create view model
        PVM-->>PC: return view model
    deactivate PVM

    activate PV
        PC->>PV: render()

        activate ABV  
            PV->>ABV: super.render()

            activate BV
                ABV->>BV: super.render()

                activate T
                    BV->>T: process thymeleaf<br>template engine
                  
                    opt access model data
                        activate PVM
                            T->>PVM: 
                            PVM-->>T: 
                        deactivate PVM
                    end

                    T-->>PC: rendered content
                deactivate T
            deactivate BV
        deactivate ABV
    deactivate PV
```

## ViewModel

The ViewModel contains data related to the page being rendered and optionally contains helper methods that can 
help simplify data access within templates.

All ViewModel objects inherit from `BaseViewModel`.

The ViewModel can be either a record or a class.

It is recommended that [`Lombok`](https://projectlombok.org) be used with the ViewModel to simplify boilerplate code.

- For records and classes the [`@Builder` annotation](https://projectlombok.org/features/Builder) will automatically generate a builder pattern.
- For classes the [`@Data` annotation](https://projectlombok.org/features/Data) will automatically generate the getters/setters. Records do not use this because they have the functionality builtin to them.

<div>EditPageViewModel.java (Using a record)</div>

```java
@Builder
public record EditPageViewModel(
  String name,
  Long value1,
  Boolean value2
) implements BaseViewModel { }
```

or

<div>EditPageViewModel.java (Using a class)</div>

```java
@Data
@Builder
public class EditPageViewModel implements BaseViewModel {
    private final String name;
}
```

### Example with a helper method

```java
@Builder
public record EditPageViewModel(
  String name
) implements BaseViewModel {
  // This method can be called from the Thymeleaf template. While this is a contrived example
  // this can make complex calculations easier than being done in the Template itself.
  public Boolean hasName() {
    return !name.isBlank();
  }
}
```

## View

The view manages the structure and rendering lifecycle of a Template.

<div>EditPageView.java</div>

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  @Inject
  public EditPageView(
      TemplateEngine templateEngine,
      ThymeleafModule.PlayThymeleafContextFactory playThymeleafContextFactory,
      BundledAssetsFinder bundledAssetsFinder,
      ProfileUtils profileUtils,
      SettingsManifest settingsManifest) {
    super(templateEngine, playThymeleafContextFactory, settingsManifest, bundledAssetsFinder, profileUtils);
  }

  @Override
  protected String pageTitle() {
    return "Page Title Here";
  }

  @Override
  protected AdminLayout.NavPage activeNavigationPage() {
    return AdminLayout.NavPage.PAGE_NAME;
  }

  @Override
  protected String pageTemplate() {
    return "admin/path/to/EditPage.html";
  }
}
```

### Example with additional rendering helper methods

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  // ...

  // If there needs to be some customized HTML that for some reason isn't feasible
  // within Thymeleaf a method can be added to the View that can be called by the
  // template.
  public String renderCustomDiv() {
    return j2html.TagCreator.div().withText("Text").render();
  }
}
```

### Adding variables to Thymeleaf context

You _can_ override `customizeContext` to add variables to the Thymeleaf context. At the page level
this should be kept to a minimum. Prefer adding data via the ViewModel.

> [!CAUTION]
> When overriding `customizeContext` you must call `super.customizeContext(request, context)`
> prior to adding new variables.

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  // ...

  @Override
  protected void customizeContext(Http.Request request, ThymeleafModule.PlayThymeleafContext context) {
    super.customizeContext(request, context);
    context.setVariable("variableName", "value1);
  }
}
```

### Adding page specific stylesheets or javascript libraries

> [!WARNING]
> It is uncommon that this needs to be done.

#### Adding a page specific stylesheet library to the `head` element

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  // ...

  @Override
  protected ImmutableList<String> getPageStylesheets() {
    return ImmutableList.of(
      bundledAssetsFinder.path("path-to-bundler-asset/stylesheet.css"));
  }
}
```

#### Adding a page specific stylesheet library to the `body` element

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  // ...

  @Override
  protected ImmutableList<String> getPageBodyScripts() {
    return ImmutableList.of(
      bundledAssetsFinder.path("path-to-bundler-asset/script-body.js"));
  }
}
```

#### Adding a page specific javascript library to the `head` element

> [!WARNING]
> Prefer adding scripts to the end of the body with `getPageBodyScripts`.

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  // ...

  @Override
  protected ImmutableList<String> getPageHeadScripts() {
    return ImmutableList.of(
      bundledAssetsFinder.path("path-to-bundler-asset/script-head.js"));
  }
}
```

## Page Template

The Template which is a Thymeleaf HTML template containing a `content` fragment and an optional `scripts` fragment. Templates primarily get their data from the ViewModel which is accessed in the ThymeleafContext by the name `model`.

By default templates inheriting from `BaseView<TModel>` have access to the following variables via the ThymeleafContext:

Variable Name   | Type                               | Description
----------------|------------------------------------|------------
layoutParams    | views.admin.shared.LayoutParams    | Settings that should only be used by layout templates
templateGlobals | views.admin.shared.TemplateGlobals | Settings that are globally useful to any template (e.g. csp nonce or csrf token). 
view            | [current view]                     | Current view type
model           | [current viewmodel]                | Current viewmodel type related to the view

<div>EditPage.html</div>

```html
<th:block th:fragment="content">
   <!--/* Page specific content here. This block is required. */-->
</th:block>
```

### Alternate with optional `scripts` fragment

> [!WARNING]
> It is uncommon that this needs to be done.

The optional `scripts` fragment can be added to a page template in order to include inline javascript.

<div>Page.html</div>

```html
<th:block th:fragment="content">
  <!--/* Page specific content here. This block is required. */-->
</th:block>

<th:block th:fragment="scripts">
  <!--/* Page specific javascript here. This block is optional, and can be omitted. */-->
  <script type="text/javascript" th:nonce="${templateGlobals.cspNonce()}" th:inline="javascript">
    document.addEventListener('DOMContentLoaded', () => {
      // ...
    });
  </script>   
</th:block>
```

### Code Completion

> [!TIP]
> This only pertains to IntelliJ

Because Thymeleaf is not native to the Play Framework, IntelliJ does not have the ability to 
provide code completion for Thymeleaf variables like it would with Spring application.

To enable code completion a specially formatted comment can be added that will provide IntelliJ
a way to know the type. Multiple lines can be added for each variable.

Format

```
<!--/*@thymesVar id="name-of-variable-in-the-thymeleaf-context" type="fully.qualified.path.to.class"*/-->
```

Example

```
<!--/*@thymesVar id="templateGlobals" type="views.admin.shared.TemplateGlobals"*/-->
```

## Rendering in controller

Controllers will get access to Views via Guice dependency injection by adding them to the constructor. The render method on the View can be called to process the template.

<div>AdminController.java</div>

```java
public final class AdminController extends Controller {
  private final EditPageView editPageView;

  @Inject
  public AdminController(EditPageView editPageView) {
    this.editPageView = checkNotNull(editPageView);
  }

  public Result getPage(Http.Request request) {
    EditPageViewModel model = new EditPageViewModel("sample name");
    return ok(editPageView.render(request, model)).as(Http.MimeTypes.HTML);
  }
}
```

# Adding Partial Views

Not all views have a need for a layout. For example HTMX calls that deal solely with partial html
do not need a layout.

These views are `Partial Views`.

The process of adding a layoutless view is basically the same for one with a layout.

## Class Diagram

```mermaid
classDiagram
    class BaseViewModel {
        <<interface>>
    }
    
    class BaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +render() void
    }

    class AdminController:::grey {
        +getView() Result
    }

    class SearchResultsPartialViewModel:::grey {
        +value1() String
        +value2() Boolean
        +valueN() String
    }
    
    class SearchResultsPartialView:::grey {
        +pageTemplate() String
    }

    BaseView ..> BaseViewModel : uses
    BaseViewModel <|.. SearchResultsPartialViewModel : implements
    BaseView <|-- SearchResultsPartialView : extends
    SearchResultsPartialView ..> SearchResultsPartialViewModel : uses
    AdminController ..> SearchResultsPartialView : calls render()

    classDef grey fill:#666,stroke:#333,stroke-width:2px,color:#fff
```

## Lifecycle Sequence Diagram

```mermaid
sequenceDiagram
    participant PC as AdminController
    participant PVM as PartialViewModel

    box rgb(52, 35, 99) View
        participant PV as PartialView
        participant BV as BaseView
    end

    participant T as SearchResultsPartial

    activate PC
        PC->>PC: constructor injected view
    deactivate PC

    activate PVM
        PC->>PVM: create view model
        PVM-->>PC: return view model
    deactivate PVM

    activate PV
        PC->>PV: render()
            activate BV
                PV->>BV: super.render()

                activate T
                    BV->>T: process thymeleaf<br>template engine
                  
                    opt access model data
                        activate PVM
                            T->>PVM: 
                            PVM-->>T: 
                        deactivate PVM
                    end

                    T-->>PC: rendered content
                deactivate T
            deactivate BV
    deactivate PV
```
## Naming Convention

Recommended naming convention is:

- [Prefix]PartialView.java
- [Prefix]PartialViewModel.java
- [Prefix]Partial.html

## ViewModel

The ViewModel contains data related to the page to be rendered and optionally helper methods that can help simplify templates.

<div>SearchResultsPartialViewModel.java</div>

```java
@Builder
public record SearchResultsPartialViewModel(
  String name
) implements BaseViewModel { }
```

Use Lombok to generate the Builder pattern code by annotating the record with `@Builder`.

## View

<div>SearchResultsPartialView.java</div>

```java
public final class SearchResultsPartialView extends BaseView<SearchResultsPartialViewModel> {
  @Inject
  public SearchResultsPartialView(
      TemplateEngine templateEngine,
      ThymeleafModule.PlayThymeleafContextFactory playThymeleafContextFactory,
      SettingsManifest settingsManifest) {
    super(templateEngine, playThymeleafContextFactory, settingsManifest);
  }

  @Override
  protected String pageTemplate() {
    return "admin/path/to/SearchResultsPartial.html";
  }
}
```

## Template

For partial views the html file should not have a Thymeleaf fragment defined. The `content` and `scripts` fragments do not exist and the entire file should be considered as a single fragment.

<div>SearchResultsPartial.html</div>

```html
<div>
  Content here
</div>
```

# Adding Layout Views

The process of adding a new layout is similar to page views and layoutless views.

## Naming Convention

Recommended naming convention is:

- [Prefix]LayoutBaseView.java
- [Prefix]Layout.html


## Update the LayoutTemplate class with the new Layout

```java
public final class LayoutTemplate {
  // ...
  public static final String CUSTOM_LAYOUT = "admin/CustomLayout.html";
}
```

## ViewModel

Layouts do not have a separate ViewModel.

## View

> [!NOTE]
> Make sure to make `layoutTemplate` final to prevent being overriden by subclasses.

<div>CustomLayoutBaseView.java</div>

```java
public abstract class CustomLayoutBaseView<TModel extends BaseViewModel> extends BaseView<TModel> {
    protected final BundledAssetsFinder bundledAssetsFinder;
    protected final ProfileUtils profileUtils;

  public CustomLayoutBaseView(
      TemplateEngine templateEngine,
      ThymeleafModule.PlayThymeleafContextFactory playThymeleafContextFactory,
      SettingsManifest settingsManifest,
      BundledAssetsFinder bundledAssetsFinder,
      ProfileUtils profileUtils) {
    super(templateEngine, playThymeleafContextFactory, settingsManifest);
    this.bundledAssetsFinder = checkNotNull(bundledAssetsFinder);
    this.profileUtils = checkNotNull(profileUtils);
  }

  @Override
  protected final String layoutTemplate() {
    return LayoutTemplate.CUSTOM_LAYOUT;
  }
}
```

### Adding variables to Thymeleaf context

You can override `customizeContext` to add variables to the Thymeleaf context.

> [!WARNING]
> Avoid bloating the context with a lot of flat primitives. Prefer creating a class or record to 
> logically group data.

```java
public abstract class CustomLayoutBaseView<TModel extends BaseViewModel> extends BaseView<TModel> {
  // ...

  @Override
  protected void customizeContext(Http.Request request, ThymeleafModule.PlayThymeleafContext context) {
    context.setVariable("variableName", "value1");
  }
}
```

### Adding shared layout stylesheets or javascript libraries

> [!IMPORTANT]
> When overriding `getSiteStylesheets`, `getSiteBodyScripts`, or `getSiteHeadScripts` the method
> should be marked as final to prevent being changed in subclasses.

#### Adding a shared layout stylesheet library to the `head` element

```java
public abstract class CustomLayoutBaseView<TModel extends BaseViewModel> extends BaseView<TModel> {
  // ...

  @Override
  protected final ImmutableList<String> getSiteStylesheets() {
    return ImmutableList.of(
      bundledAssetsFinder.path("path-to-bundler-asset/stylesheet.css"));
  }
}
```

#### Adding a shared layout stylesheet library to the `body` element

```java
public abstract class CustomLayoutBaseView<TModel extends BaseViewModel> extends BaseView<TModel> {
  // ...

  @Override
  protected ImmutableList<String> getSiteBodyScripts() {
    return ImmutableList.of(
      bundledAssetsFinder.path("path-to-bundler-asset/script-body.js"));
  }
}
```

#### Adding a shared layout javascript library to the `head` element

> [!WARNING]
> Prefer adding scripts to the end of the body with `getSiteBodyScripts`.

```java
public abstract class CustomLayoutBaseView<TModel extends BaseViewModel> extends BaseView<TModel> {
  // ...

  @Override
  protected ImmutableList<String> getSiteHeadScripts() {
    return ImmutableList.of(
      bundledAssetsFinder.path("path-to-bundler-asset/script-head.js"));
  }
}
```

## Template

All templates should support inserting page content via the `content` fragment.

`<th:block th:insert="~{${layoutParams.pageTemplate()} :: content}"></th:block>`

It is recommended to also support the `scripts` fragment.

`<th:block th:insert="~{${layoutParams.pageTemplate()} :: scripts} ?: ~{}"></th:block>`

Below is what is recommended as the starting point for a new Layout.

<div>CustomLayout.html</div>

```html
<!--/*@thymesVar id="templateGlobals" type="views.admin.shared.TemplateGlobals"*/-->
<!--/*@thymesVar id="layoutParams" type="views.admin.shared.LayoutParams"*/-->
<!doctype html>
<html lang="en-US" xmlns:th="http://www.thymeleaf.org">
  <head>
    <title th:text="${#strings.isEmpty(templateGlobals.pageTitle()) ? 'CiviForm' : templateGlobals.pageTitle() + ' - CiviForm'}"></title>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="civiform-build-tag" th:content="${layoutParams.civiformImageTag()}" />
    <meta th:if="${layoutParams.addNoIndexMetaTag()}" name="robots" content="noindex" />
    <meta name="htmx-config" th:content='|{"inlineStyleNonce":"${templateGlobals.cspNonce()}"}|' />
    <link rel="icon" th:href="${layoutParams.favicon()}" />

    <!--/* Stylesheets to be added */-->
    <link
      th:each="stylesheet: ${layoutParams.stylesheets()}"
      th:nonce="${templateGlobals.cspNonce()}"
      th:href="${stylesheet}"
      type="text/css"
      rel="stylesheet"
    />
    <!--/* Scripts to be added before body content. Keep these to a minimum  */-->
    <script
      th:each="script: ${layoutParams.headScripts()}"
      th:nonce="${templateGlobals.cspNonce()}"
      th:src="${script}"
      type="text/javascript"
    ></script>
  </head>
  <body>
    <!--/* Header navigation, supplied as a fragment if desired */-->
    <header></header>

    <!--/* Main */-->
    <main>
      <th:block th:insert="~{${layoutParams.pageTemplate()} :: content}"></th:block>
    </main>

    <!--/* Footer, supplied as a fragment if desired */-->
    <footer></footer>

    <!--/* Google Tag Manager */-->
    <th:block th:insert="~{components/GoogleTagManagerFragment :: tagManager(${layoutParams.measurementId()}, ${templateGlobals.cspNonce()})}"></th:block>

    <!--/* Scripts to be added at the end */-->
    <script
      th:each="script: ${layoutParams.bodyScripts()}"
      th:nonce="${templateGlobals.cspNonce()}"
      th:src="${script}"
      type="text/javascript"
      defer
    ></script>

    <!--/* Optional page specific scripts. These should be load last. */-->
    <th:block th:insert="~{${layoutParams.pageTemplate()} :: scripts} ?: ~{}"></th:block>
  </body>
</html>
```

# Thymeleaf Fragments

> [!WARNING]
> This section is still in flux.

A Thymeleaf fragment that is added in Templates for reusability and encapsulating more complex parts of a template. It is not standalone, nor rendered directly by the View. 

## Naming Convention

Recommended naming convention is:

- [Prefix].java
- [Prefix].html

## Fragment Model

```java
@Builder
public record UrlList(String url1, String url2) {
  public Boolean showUrl1() {
    return true;
  }

  public Boolean showUrl2() {
    return true;
  }
}
```

## Fragment Template

```html
<th:block>
  <ul>
    <li th:if="${urlList.showUrl1()}">
      <a th:href="${urlList.url1()}">URL 1</a>
    </li>
    <li th:if="${urlList.showUrl2()}">
      <a th:href="${urlList.url2()}">URL 2</a>
    </li>
  </ul>
</th:block>
```