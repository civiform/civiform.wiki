# WIP
## Do not reference

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Adding Pages

Pages come as triplet of files.

## ViewModel

The ViewModel contains data related to the page to be rendered and optionally helper methods that can help simplify templates.

<div>PageViewModel.java</div>

```java
public record PageViewModel(
  String name
) implements BaseViewModel { }
```

### Example with additional data helper methods

```java
public record PageViewModel(
  String name
) implements BaseViewModel {
  // This method can be called from the Thymeleaf template. While this is a contrived example
  // this can make complex calculations easier than being done in the Template itself.
  public Boolean hasName() {
    return !name.isBlank();
  }
}
```

If a Builder pattern is desired, decorate the record with the `@lombok.Builder` annotation.

<details1>
<summary>Alternative options to `records` using `classes`</summary>

### Equivalent POJO class

```java
import java.util.Objects;

public class PageViewModel implements BaseViewModel {
  private final String name;
  
  public PageViewModel(String name) {
    this.name = name;
  }
  
  public String name() {
    return name;
  }
  
  @Override
  public boolean equals(Object obj) {
    if (this == obj) return true;
    if (obj == null || getClass() != obj.getClass()) return false;
    PageViewModel that = (PageViewModel) obj;
    return Objects.equals(name, that.name);
  }
  
  @Override
  public int hashCode() {
    return Objects.hash(name);
  }
  
  @Override
  public String toString() {
    return "PageViewModel[name=" + name + "]";
  }
}
```

### Equivalent AutoValue class

```java
import com.google.auto.value.AutoValue;

@AutoValue
public abstract class PageViewModel implements BaseViewModel {
  public abstract String name();
  
  public static Builder builder() {
    return new AutoValue_PageViewModel.Builder();
  }
  
  @AutoValue.Builder
  public abstract static class Builder {
    public abstract Builder name(String name);
    public abstract PageViewModel build();
  }
}
```
</details1>

## View

The View enforces structure and general rendering.

<div>PageView.java</div>

```java
public class PageView extends AdminBaseView<PageViewModel> {
  @Inject
  public PageView(
      TemplateEngine templateEngine,
      ThymeleafModule.PlayThymeleafContextFactory playThymeleafContextFactory,
      AssetsFinder assetsFinder,
      ProfileUtils profileUtils,
      SettingsManifest settingsManifest) {
    super(templateEngine, playThymeleafContextFactory, settingsManifest, assetsFinder, profileUtils);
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
    return "admin/path/to/Page.html";
  }
}
```

### Example with additional rendering helper methods

```java
public class PageView extends AdminBaseView<PageViewModel> {
  // ...

  // If there needs to be some customized HTML that for some reason isn't feasible
  // within Thymeleaf a method can be added to the View that can be called by the
  // template.
  public String renderCustomDiv() {
    return j2html.TagCreator.div().withText("Text").render();
  }
}
```

### Adding page specific stylesheets or javascript libraries

> [!NOTE]
> It is uncommon that this needs to be done.

#### Adding a page specific stylesheet library to the `head` element

```java
public class PageView extends AdminBaseView<PageViewModel> {
  // ...

  @Override
  protected ImmutableList<String> getPageStylesheets() {
    return ImmutableList.of(
      assetsFinder.path("path-to-webpack-asset/stylesheet.css"));
  }
}
```

#### Adding a page specific stylesheet library to the `body` element

```java
public class PageView extends AdminBaseView<PageViewModel> {
  // ...

  @Override
  protected ImmutableList<String> getPageBodyScripts() {
    return ImmutableList.of(
      assetsFinder.path("path-to-webpack-asset/script-body.js"));
  }
}
```

#### Adding a page specific javascript library to the `head` element

> [!WARNING]
> Prefer adding scripts to the end of the body with `getPageBodyScripts`.

```java
public class PageView extends AdminBaseView<PageViewModel> {
  // ...

  @Override
  protected ImmutableList<String> getPageHeadScripts() {
    return ImmutableList.of(
      assetsFinder.path("path-to-webpack-asset/script-head.js"));
  }
}
```

### ddddd

dd







## Template

The Template which is a Thymeleaf HTML template containing a `content` fragment and an optional `scripts` fragment. Templates primarily get their data from the ViewModel which is accessed in the ThymeleafContext by the name `model`.

By default templates inheriting from `BaseView<TModel>` have access to the following variables via the ThymeleafContext:

Variable Name   | Type                               | Description
----------------|------------------------------------|------------
layoutParams    | views.admin.shared.LayoutParams    | Settings that should only be used by layout templates
templateGlobals | views.admin.shared.TemplateGlobals | Settings that are globally useful to any template (e.g. csp nonce or csrf token). 
view            | [current view]                     | Current view type
model           | [current viewmodel]                | Current viewmodel type related to the view



<div>Page.html</div>

```html
<th:block th:fragment="content">
   <!--/* Page specific content here. This block is required. */-->
</th:block>
```

### Alternate with optional `scripts` fragment

> [!NOTE]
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

> [!NOTE]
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

<div>PageController.java</div>

```java
import javax.inject.Inject;
import play.mvc.Controller;
import play.mvc.Http;
import play.mvc.Result;

import static com.google.common.base.Preconditions.checkNotNull;

public class PageController extends Controller {
  private final PageView pageView;

  @Inject
  public PageController(PageView pageView) {
    this.pageView = checkNotNull(pageView);
  }

  public Result getPage(Http.Request request) {
    PageViewModel model = new PageViewModel("sample name");
    return ok(pageView.render(request, model)).as(Http.MimeTypes.HTML);
  }
}
```


# Adding Layouts










# Diagrams

```mermaid
classDiagram
    class BaseViewModel {
        <<interface>>
    }
    
    class BaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +render() void
    }
    
    class AdminBaseView~TModel extends BaseViewModel~ {
        <<abstract>>
        +pageTemplate() String*
    }

    class PageController:::grey {
        +getView() Result
    }

    class PageViewModel:::grey {
        +value1() String
        +value2() Boolean
        +valueN() String
    }
    
    class PageView:::grey {
        +pageTemplate() String
    }

    BaseView <|-- AdminBaseView : extends
    BaseView ..> BaseViewModel : uses
    AdminBaseView ..> BaseViewModel : uses
    BaseViewModel <|.. PageViewModel : implements
    AdminBaseView <|-- PageView : extends
    PageView ..> PageViewModel : uses
    PageController ..> PageView : calls render()

    classDef grey fill:#666,stroke:#333,stroke-width:2px,color:#fff
```


sequence

```mermaid
sequenceDiagram
    participant PC as PageController
    participant PVM as PageViewModel
    participant PV as PageView
    
    activate PC
        PC->>PC: constructor injected view
    deactivate PC

    PC->>+PVM: create view model
    PVM-->>-PC: return view model

    activate PV
        PC->>PV: render()
        PV-->>PC: rendered content
    deactivate PV
```

sequence 2

```mermaid
sequenceDiagram
    participant PC as PageController
    participant PVM as PageViewModel

    box rgba(200, 200, 200, 0.1) View
        participant PV as PageView
        participant ABV as AdminBaseView
        participant BV as BaseView
    end

    participant T as Template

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
                            T->>PVM: call property
                            PVM-->>T: returns value
                        deactivate PVM
                    end

                    T-->>PC: rendered content
                deactivate T
            deactivate BV
        deactivate ABV
    deactivate PV
```
