heading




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