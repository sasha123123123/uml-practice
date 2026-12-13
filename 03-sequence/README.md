# Завдання 3. Sequence Diagram: оформлення замовлення в онлайн-магазині

Суцільні стрілки означають виклики, пунктирні — відповіді.

```mermaid
sequenceDiagram
    actor User
    participant WebApp
    participant OrderService
    participant PaymentService
    participant EmailService
    User->>WebApp: вибрати товар
    WebApp->>OrderService: createOrder()
    OrderService-->>WebApp: orderId
    WebApp->>PaymentService: pay(orderId, amount)
    PaymentService-->>WebApp: транзакцію підтверджено
    WebApp->>EmailService: sendConfirmation(orderId)
    EmailService-->>WebApp: email надіслано
    WebApp-->>User: замовлення оформлено
```
