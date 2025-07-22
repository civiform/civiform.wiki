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

<details>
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
</details>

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

## Template

The Template which is a Thymeleaf HTML template containing a `content` fragment and an optional `scripts` fragment. Templates primarily get their data from the ViewModel which is accessed in the ThymeleafContext by the name `model`.

<div>Page.html</div>

```html
<th:block th:fragment="content">
   <!--/* Page specific content here. This block is required. */-->
</th:block>
```

### Alternate with optional scripts fragment

```html
<th:block th:fragment="content">
   <!--/* Page specific content here. This block is required. */-->
</th:block>

<th:block th:fragment="scripts">
   <!--/* Page specific javascript here. This block is optional, and can be omitted. */-->
</th:block>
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
    
    PC->>PC: constructor injected view
    
    activate PVM
        PC->>PVM: create view model
        PVM-->>PC: return view model
    deactivate PVM

    activate PV
        PC->>PV: render()
        PV-->>PC: rendered content
    deactivate PV 
```



```mermaid
sequenceDiagram
    participant PC as PageController
    participant PVM as PageViewModel

    box rgba(200, 200, 200, 0.2) View
        participant PV as PageView
        participant ABV as AdminBaseView
        participant BV as BaseView
    end

    participant T as Template

    PC->>PC: constructor injects view

    PC->>PVM: create view model
    PVM-->>PC: return view model

    PC->>PV: render()
    PV->>ABV: super.render()
    ABV->>BV: super.render()

    BV->>T: process thymeleaf<br>template engine
  
    opt access model data
        T->>PVM:
        PVM-->>T:
    end
    
    T-->>PC: rendered content
```