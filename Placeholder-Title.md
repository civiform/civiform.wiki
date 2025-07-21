


## Adding Pages

Pages come as triplet of files.

### ViewModel

The ViewModel contains data related to the page to be rendered and optionally helper methods that can help simplify templates. TODO add method examples.

<div>PageViewModel.java</div>

As a record

```java
public record PageViewModel(
  String name
  /* Additional arguments here */
) implements BaseViewModel { }
```

or as an equivalent POJO class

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

or equivalent AutoValue class

```java
import com.google.auto.value.AutoValue;

@AutoValue
public abstract class PageViewModel implements BaseViewModel {
  
  public abstract String name();
  /* Additional abstract getters here for additional arguments */
  
  public static Builder builder() {
    return new AutoValue_PageViewModel.Builder();
  }
  
  @AutoValue.Builder
  public abstract static class Builder {
    public abstract Builder name(String name);
    /* Additional setter methods here for additional arguments */
    
    public abstract PageViewModel build();
  }
}
```

### View

The View enforces structure and general rendering. TODO add rendering method examples.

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

### Template

The Template which is a Thymeleaf HTML template containing a `content` fragment and an optional `scripts` fragment. Templates primarily get their data from the ViewModel which is accessed in the ThymeleafContext by the name model.


<div>Page.html</div>

```html
<th:block th:fragment="content">
   <!--/* page specific content here. This block is required */-->
</th:block>

<th:block th:fragment="scripts">
   <!--/* page specific javascript here. This block is optional, and can be omitted */-->
</th:block>
```









## Adding Layouts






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

    class ConcreteController:::grey {
        +getView() Result
    }

    class ConcreteAdminViewModel:::grey {
        +value1() String
        +value2() Boolean
        +valueN() String
    }
    
    class ConcreteAdminView:::grey {
        +pageTemplate() String
    }

    BaseView <|-- AdminBaseView : extends
    BaseView ..> BaseViewModel : uses
    AdminBaseView ..> BaseViewModel : uses
    BaseViewModel <|.. ConcreteAdminViewModel : implements
    AdminBaseView <|-- ConcreteAdminView : implements
    ConcreteAdminView ..> ConcreteAdminViewModel : uses
    ConcreteController ..> ConcreteAdminView : calls render()

    classDef grey fill:#666,stroke:#333,stroke-width:2px,color:#fff
```