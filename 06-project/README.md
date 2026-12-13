# Завдання 6. Міні-проєкт «Онлайн-магазин»: три діаграми

## Use Case: взаємодія користувача з системою

```mermaid
flowchart LR
    C(["👤 Покупець"])
    P(["👤 Платіжна система"])
    subgraph S["Онлайн-магазин"]
        U1(["Перегляд товарів"])
        U2(["Додати в кошик"])
        U3(["Оформлення замовлення"])
        U4(["Оплата"])
    end
    C --- U1
    C --- U2
    C --- U3
    U3 -. "«include»" .-> U4
    U4 --- P
```

## Class Diagram: основні сутності

```mermaid
classDiagram
    class Customer {
        -String name
        -String email
        +placeOrder() Order
    }
    class Product {
        -String title
        -double price
    }
    class Order {
        -Date date
        -double total
        +calcTotal() double
    }
    class OrderItem {
        -int quantity
    }
    class Payment {
        -double amount
        -String status
        +process() bool
    }
    Customer "1" -- "*" Order
    Order "1" *-- "1..*" OrderItem : composition
    OrderItem "*" --> "1" Product
    Order "1" -- "1" Payment
```

## Sequence Diagram: процес оплати

```mermaid
sequenceDiagram
    actor Customer
    participant Order
    participant Payment
    Customer->>Order: checkout()
    Order->>Order: calcTotal()
    Order->>Payment: process(total)
    Payment-->>Order: успішно
    Order-->>Customer: підтвердження замовлення
```

## Як діаграми пов'язані

- Варіант «Оплата» з Use Case реалізовано класом `Payment` на Class Diagram.
- Sequence Diagram показує, як об'єкти класів `Customer`, `Order` і `Payment` взаємодіють, коли виконується варіант «Оформлення замовлення».
- Отже, Use Case описує, що робить система, Class Diagram — з чого вона складається, а Sequence Diagram — як частини працюють разом.
