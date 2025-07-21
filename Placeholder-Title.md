


## Adding Pages

Pages come as triplet of files.

### ViewModel

The ViewModel contains data related to the page to be rendered and optionally helper methods that can help simplify templates. TODO add method examples.

### View

The View enforces structure and general rendering. TODO add rendering method examples.

### Template

The Template which is a Thymeleaf HTML template containing a `content` fragment and an optional `scripts` fragment. Templates primarily get their data from the ViewModel which is accessed in the ThymeleafContext by the name model.


<div>page.html</div>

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