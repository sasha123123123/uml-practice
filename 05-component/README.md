# Завдання 5. Component Diagram: система онлайн-замовлення їжі

```mermaid
flowchart LR
    WC["«component»<br/>Web Client"]
    API["«component»<br/>Backend API"]
    DB[("«database»<br/>Database")]
    PAY["«component»<br/>Payment Service"]
    NOT["«component»<br/>Notification Service"]
    WC -- "REST/HTTP: замовлення" --> API
    API -- "SQL: збереження даних" --> DB
    API -- "IPayment: оплата" --> PAY
    PAY -. "статус оплати" .-> API
    API -- "INotify: сповіщення" --> NOT
    NOT -- "email/push: статус" --> WC
```
