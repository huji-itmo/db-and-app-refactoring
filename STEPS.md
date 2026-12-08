# ЛР1 — Code smells и базовый рефакторинг

## Что было сделано

### 1. Анализ кодовой базы
Прочитаны и проанализированы все файлы пакета `order`:
- `OrderService.java` — God-класс: один метод `createOrder` совмещает валидацию,
  расчёт цены, запись в БД и отправку email.
- `PricingCalculator.java` — magic numbers (0.95, 0.9, 0.85, 10, 0.8, 0.98, 1000)
  без именованных констант.
- `OrderController.java`, `Order.java`, `OrderItem.java`, `CreateOrderRequest.java` —
  без изменений (не входят в объём ЛР1).
- `ProductController.java`, `Product.java` — без изменений.

### 2. Реализованные изменения

#### A. Разделение ответственности OrderService (SRP)

Создан **`OrderValidator`** (`order/OrderValidator.java`):
- Вынесена вся валидация `CreateOrderRequest` из `OrderService.createOrder()`.
- Проверка: `customerFullName` не пуст, `customerAddress` не пуст,
  список товаров не пуст, `quantity` > 0.

Создан **`OrderEmailService`** (`order/OrderEmailService.java`):
- Вынесена отправка email-уведомлений из `OrderService`.
- Логика не изменилась — эмуляция через `System.out.printf`.

**`OrderService`** (`order/OrderService.java`) упрощён:
- Удалён private-метод `sendConfirmationEmail`.
- Удалена валидация (делегируется `OrderValidator`).
- `OrderValidator` и `OrderEmailService` внедрены через конструктор.
- `createOrder()` теперь только оркестрирует вызовы специализированных классов.

#### B. Устранение magic numbers в `PricingCalculator`

Magic numbers заменены именованными константами:
```
BULK_DISCOUNT_THRESHOLD = 10          (было: 10 в if > 10)
BULK_DISCOUNT_RATE = 0.95             (было: 0.95)
VIP_DISCOUNT_RATE = 0.9               (было: 0.9)
WHOLESALE_DISCOUNT_RATE = 0.85        (было: 0.85)
SAVE10_COUPON_VALUE = 10              (было: 10)
SAVE20_DISCOUNT_RATE = 0.8            (было: 0.8)
HIGH_ORDER_THRESHOLD = 1000           (было: 1000)
HIGH_ORDER_DISCOUNT_RATE = 0.98       (было: 0.98)
SCALE = 2                             (было: 2)
```

### 3. Проверка (CI)

- **Compile**: OK (без ошибок).
- **PricingCalculatorReferenceTest**: 1 тест пройден (OK).
- **Checkstyle violations**: 0 (было не более 15).
- **PMD violations**: 0 (было не более 15).
- **OrderApiReferenceTest**: не запускался — требует Docker (Testcontainers),
  который недоступен в текущем окружении. Будет выполнен в CI на GitHub Actions.

### 4. Ограничения текущего окружения

- Docker daemon не запущен — интеграционные тесты с Testcontainers
  (OrderApiReferenceTest) не могут быть выполнены локально.
- Все изменения проверены через компиляцию и unit-тест PricingCalculator.