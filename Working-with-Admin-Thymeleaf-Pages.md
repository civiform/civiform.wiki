# Table of Contents

- [Terminology](#terminology)
- [Adding Page Views](#adding-page-views)
  - [Naming Convention](#naming-convention)
  - [Class Diagram](#class-diagram)
  - [Lifecycle Sequence Diagram](#lifecycle-sequence-diagram)
  - [ViewModel](#viewmodel)
    - [Example with a helper method](#example-with-a-helper-method)
  - [View](#view)
    - [Example with additional rendering helper methods](#example-with-additional-rendering-helper-methods)
    - [Adding variables to Thymeleaf context](#adding-variables-to-thymeleaf-context)
    - [Adding page specific stylesheets or javascript libraries](#adding-page-specific-stylesheets-or-javascript-libraries)
  - [Page Template](#page-template)
    - [Alternate with optional `scripts` fragment](#alternate-with-optional-scripts-fragment)
    - [Code Completion](#code-completion)
  - [Rendering in controller](#rendering-in-controller)
- [Adding Partial Views](#adding-partial-views)
  - [PartialView (no custom View class)](#partialview-no-custom-view-class)
    - [How the template path is derived](#how-the-template-path-is-derived)
    - [Injecting in a controller](#injecting-in-a-controller)
    - [When to write a custom View instead](#when-to-write-a-custom-view-instead)
  - [Class Diagram](#class-diagram-1)
  - [Lifecycle Sequence Diagram](#lifecycle-sequence-diagram-1)
  - [Naming Convention](#naming-convention-1)
  - [ViewModel](#viewmodel-1)
  - [View](#view-1)
  - [Template](#template-1)
- [Adding Layout Views](#adding-layout-views)
  - [Naming Convention](#naming-convention-2)
  - [Update the LayoutTemplate enum with the new Layout](#update-the-layouttemplate-enum-with-the-new-layout)
  - [ViewModel](#viewmodel-2)
  - [View](#view-2)
    - [Adding variables to Thymeleaf context](#adding-variables-to-thymeleaf-context-1)
    - [Adding shared layout stylesheets or javascript libraries](#adding-shared-layout-stylesheets-or-javascript-libraries)
  - [Template](#template-2)
- [Thymeleaf Fragments](#thymeleaf-fragments)
  - [Naming Convention](#naming-convention-3)
  - [Fragment Model](#fragment-model)
  - [Fragment Template](#fragment-template)
- [Mapper Classes](#mapper-classes)
  - [When to use a mapper](#when-to-use-a-mapper)
  - [How to use a mapper](#how-to-use-a-mapper)
  - [Why mappers](#why-mappers)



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
        +render() String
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
  public EditPageView(LayoutDeps layoutDeps) {
    super(layoutDeps);
  }

  @Override
  protected String pageTitle(EditPageViewModel model, Messages messages) {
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

Dependencies are grouped into the `LayoutDeps` record (`views.shared.LayoutDeps`) which is injected as a single constructor parameter. `BaseView` subclasses that don't use a layout take `BaseViewDeps` instead.

Additional overridable methods on `BaseView`:

- `pageHeading(model, messages)` — populates the page's `H1`, which is rendered by the layout. Defaults to `pageTitle`. Do **not** add an `h1` element in page templates.
- `pageIntro(model, messages)` — optional intro text shown below the heading.
- `layoutType()` — controls whether the main content has a sidebar (`LayoutType.CONTENT_ONLY` by default).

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
    context.setVariable("variableName", "value1");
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
  protected ImmutableList<ScriptElementSettings> getPageBodyScripts() {
    return ImmutableList.of(
      ScriptElementSettings.builder()
        .src(bundledAssetsFinder.path("path-to-bundler-asset/script-body.js"))
        .build());
  }
}
```

Script methods return `ImmutableList<ScriptElementSettings>` (`views.shared.ScriptElementSettings`), a Lombok `@Builder` record that supports the `src`, `type`, `async`, `defer`, `integrity`, `id`, and `crossOrigin` script attributes. Only `src` is required; `type` defaults to `module`. Stylesheet methods return plain `ImmutableList<String>` paths.

#### Adding a page specific javascript library to the `head` element

> [!WARNING]
> Prefer adding scripts to the end of the body with `getPageBodyScripts`.

```java
public final class EditPageView extends AdminLayoutBaseView<EditPageViewModel> {
  // ...

  @Override
  protected ImmutableList<ScriptElementSettings> getPageHeadScripts() {
    return ImmutableList.of(
      ScriptElementSettings.builder()
        .src(bundledAssetsFinder.path("path-to-bundler-asset/script-head.js"))
        .build());
  }
}
```

## Page Template

The Template which is a Thymeleaf HTML template containing a `content` fragment and an optional `scripts` fragment. Templates primarily get their data from the ViewModel which is accessed in the ThymeleafContext by the name `model`.

By default templates inheriting from `BaseView<TModel>` have access to the following variables via the ThymeleafContext:

Variable Name   | Type                         | Description
----------------|------------------------------|------------
layoutParams    | views.shared.LayoutParams    | Settings that should only be used by layout templates
templateGlobals | views.shared.TemplateGlobals | Settings that are globally useful to any template (e.g. csp nonce, csrf token, page title/heading/intro).
featureFlags    | views.shared.FeatureFlags    | Feature flag values derived from the SettingsManifest
view            | [current view]               | Current view type
model           | [current viewmodel]          | Current viewmodel type related to the view

<div>EditPage.html</div>

```html
<th:block th:fragment="content">
   <!--/* Page specific content here. This block is required. */-->
</th:block>
```

> [!CAUTION]
> Do not add an `h1` element in page templates. The layout renders the single `H1` from
> `templateGlobals.pageHeading()`, which comes from the View's `pageHeading` method.

In addition to `content` and `scripts`, `AdminLayout.html` supports two more optional page fragments:

- `callToAction` — rendered in the heading section below the page heading/intro.
- `sidebar` — rendered in an `aside` next to the main content when the View's `layoutType()` is not `CONTENT_ONLY`.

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
<!--/*@thymesVar id="templateGlobals" type="views.shared.TemplateGlobals"*/-->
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
    EditPageViewModel model = EditPageViewModel.builder().name("sample name").build();
    return ok(editPageView.render(request, model)).as(Http.MimeTypes.HTML);
  }
}
```

# Adding Partial Views

Not all views have a need for a layout. For example HTMX calls that deal solely with partial html
do not need a layout.

These views are `Partial Views`.

The process of adding a layoutless view is basically the same for one with a layout. Most partials
don't need any of that, start with `PartialView` below and only fall back to a custom View class
when there is something to override.

## PartialView (no custom View class)

Most partials never override anything; under the old pattern their View classes existed only to
return a template path. `PartialView<TModel>` (`views.PartialView`) eliminates that class. It is a
final subclass of `BaseView` that derives the template path from the ViewModel's class name, so a
conforming partial is two files:

- [Prefix]PartialViewModel.java
- [Prefix]Partial.html

```mermaid
classDiagram
    class BaseViewModel {
        <<interface>>
    }

    class BaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +render() String
    }

    class PartialView~TModel extends BaseViewModel~ {
        +pageTemplate() String
    }

    class AdminController:::grey {
        +getView() Result
    }

    class SearchResultsPartialViewModel:::grey {
        +value1() String
        +value2() Boolean
        +valueN() String
    }

    BaseView <|-- PartialView : extends
    BaseViewModel <|.. SearchResultsPartialViewModel : implements
    PartialView ..> SearchResultsPartialViewModel : TModel
    AdminController ..> PartialView : calls render()

    classDef grey fill:#666,stroke:#333,stroke-width:2px,color:#fff
```

### How the template path is derived

`PartialView` takes the fully qualified class name of `TModel`, strips the leading `views.`,
strips the trailing `ViewModel`, and converts dots to slashes. The template resolver adds the
`app/views/` prefix and the `.html` suffix.

Model                                                       | Template
------------------------------------------------------------|---------
`views.admin.questions.MapQuestionSettingsPartialViewModel` | `app/views/admin/questions/MapQuestionSettingsPartial.html`
`views.questiontypes.FileUploadQuestionPartialViewModel`    | `app/views/questiontypes/FileUploadQuestionPartial.html`

This makes the [naming convention](#naming-convention-1) required rather than recommended. The
ViewModel must:

- live in the package under `views` that mirrors the template's folder,
- have a class name ending in `ViewModel`,
- be a top-level class.

If any of these don't hold, `pageTemplate()` throws `IllegalStateException` at render time naming
the violated rule.

### Injecting in a controller

Inject `PartialView<TModel>` directly. There is no Guice module binding and no View class — Guice
resolves the type argument on its own.

<div>AdminController.java</div>

```java
public final class AdminController extends Controller {
  private final PartialView<SearchResultsPartialViewModel> searchResultsPartialView;

  @Inject
  public AdminController(PartialView<SearchResultsPartialViewModel> searchResultsPartialView) {
    this.searchResultsPartialView = checkNotNull(searchResultsPartialView);
  }

  public Result hxSearchResults(Http.Request request) {
    SearchResultsPartialViewModel model =
        SearchResultsPartialViewModel.builder().name("sample name").build();
    return ok(searchResultsPartialView.render(request, model)).as(Http.MimeTypes.HTML);
  }
}
```

Rendering a partial from inside another View you construct it directly with the model's `TypeLiteral`:

```java
new PartialView<>(baseViewDeps, TypeLiteral.get(SearchResultsPartialViewModel.class))
```

The ViewModel and Template are written exactly as described in [ViewModel](#viewmodel-1) and
[Template](#template-1) below.

### When to write a custom View instead

`PartialView` is final; it cannot be subclassed. If a partial needs anything beyond the default
render (`pageTitle`, `customizeContext`, page scripts or stylesheets, or a template path that
doesn't follow the naming convention) write a View class extending `BaseView` as described in the
rest of this section.

## Class Diagram

```mermaid
classDiagram
    class BaseViewModel {
        <<interface>>
    }
    
    class BaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +render() String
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

> [!NOTE]
> Only write a custom View when the partial overrides behavior. Otherwise use
> [PartialView](#partialview-no-custom-view-class) and skip this class entirely.

<div>SearchResultsPartialView.java</div>

```java
public final class SearchResultsPartialView extends BaseView<SearchResultsPartialViewModel> {
  @Inject
  public SearchResultsPartialView(BaseViewDeps baseViewDeps) {
    super(baseViewDeps);
  }

  @Override
  protected String pageTemplate() {
    return "admin/path/to/SearchResultsPartial.html";
  }
}
```

Because `BaseView.layoutTemplate()` defaults to `Optional.empty()`, the template renders without a layout — nothing else needs to be overridden.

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


## Update the LayoutTemplate enum with the new Layout

`LayoutTemplate` is an enum of layout template HTML files with their path relative to the `app/views` folder.

```java
public enum LayoutTemplate {
  ADMIN_LAYOUT("admin/AdminLayout.html"),
  // ...
  CUSTOM_LAYOUT("admin/CustomLayout.html");

  private final String path;

  LayoutTemplate(String path) {
    this.path = path;
  }

  public String getPath() {
    return path;
  }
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

  public CustomLayoutBaseView(LayoutDeps layoutDeps) {
    checkNotNull(layoutDeps);
    super(layoutDeps.baseViewDeps());
    this.bundledAssetsFinder = layoutDeps.bundledAssetsFinder();
    this.profileUtils = layoutDeps.profileUtils();
  }

  @Override
  protected final Optional<LayoutTemplate> layoutTemplate() {
    return Optional.of(LayoutTemplate.CUSTOM_LAYOUT);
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
  protected final ImmutableList<ScriptElementSettings> getSiteBodyScripts() {
    return ImmutableList.of(
      ScriptElementSettings.builder()
        .src(bundledAssetsFinder.path("path-to-bundler-asset/script-body.js"))
        .build());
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
  protected final ImmutableList<ScriptElementSettings> getSiteHeadScripts() {
    return ImmutableList.of(
      ScriptElementSettings.builder()
        .src(bundledAssetsFinder.path("path-to-bundler-asset/script-head.js"))
        .build());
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
<!--/*@thymesVar id="templateGlobals" type="views.shared.TemplateGlobals"*/-->
<!--/*@thymesVar id="layoutParams" type="views.shared.LayoutParams"*/-->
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
      th:src="${script.src()}"
      th:type="${script.type()}"
      th:async="${script.async()}"
      th:defer="${script.defer()}"
      th:integrity="${script.integrity()}"
      th:id="${script.id()}"
      th:crossorigin="${#strings.equals(script.type(), 'text/javascript') ? 'anonymous' : null}"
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
      th:src="${script.src()}"
      th:type="${script.type()}"
      th:async="${script.async()}"
      th:defer="${script.defer()}"
      th:integrity="${script.integrity()}"
      th:id="${script.id()}"
      th:crossorigin="${#strings.equals(script.type(), 'text/javascript') ? 'anonymous' : null}"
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

# Mapper Classes

A Mapper converts domain data (service results, repository objects, definitions) into a ViewModel.
Mappers live under `app/mapping/`, mirroring the package of the view they build for. For example
`mapping/admin/questions/QuestionsListPageMapper.java` builds
`views/admin/questions/QuestionsListPageViewModel.java`.

Naming convention: `[Prefix]PageMapper.java` for a `[Prefix]PageViewModel`. Smaller mappers that
build a sub-model rather than a full page model drop the `Page` part (e.g. `YesNoConfigMapper`).

## When to use a mapper

Use a mapper when constructing the ViewModel involves real transformation logic, such as:

- Grouping, sorting, or filtering domain objects into display order.
- Formatting values for display (dates, sanitized HTML, badge text).
- Building nested sub-models (rows, modals, actions) from several domain sources.
- Generating URLs from `routes` for links and form actions.

Skip the mapper when the ViewModel is a simple projection of data the controller already has —
build it inline with the ViewModel's builder instead (see [Rendering in controller](#rendering-in-controller)).

## How to use a mapper

Mappers are plain `final` classes: stateless, no Guice injection, no injected fields. The
controller instantiates one with `new` at the call site and calls its single public `map(...)`
method, passing in the domain data and any settings the mapping needs. Private helper methods
build the nested sub-models.

<div>EditPageMapper.java</div>

```java
/** Maps data to the EditPageViewModel. */
public final class EditPageMapper {

  public EditPageViewModel map(QuestionDefinition question, DateConverter dateConverter) {
    return EditPageViewModel.builder()
        .name(question.getName())
        .lastModified(buildLastModifiedText(question, dateConverter))
        .build();
  }

  private String buildLastModifiedText(QuestionDefinition question, DateConverter dateConverter) {
    return question
        .getLastModifiedTime()
        .map(dateConverter::renderDateTimeHumanReadable)
        .orElse("unknown");
  }
}
```

<div>AdminController.java</div>

```java
public Result getPage(Http.Request request, long id) {
  EditPageViewModel model = new EditPageMapper().map(service.getQuestion(id), dateConverter);
  return ok(editPageView.render(request, model)).as(Http.MimeTypes.HTML);
}
```

Existing examples: `mapping/admin/questions/QuestionsListPageMapper.java` (used by
`AdminQuestionController.index`), `mapping/admin/docs/ApiDocsPageMapper.java`.

## Why mappers

- **Thin controllers.** The controller stays focused on request handling: fetch data, check
  feature flags, render. The shaping of that data for display lives in one dedicated place.
- **Dumb ViewModels.** The ViewModel remains a plain data record; it does not need to know about
  services, repositories, or domain types.
- **Testable in isolation.** Because mappers are plain classes with no framework dependencies,
  their logic is covered by ordinary JUnit tests under `test/mapping/` (e.g.
  `QuestionsListPageMapperTest`) without booting Play or Guice.
