# BUG-001. Можно оформить заказ с пустой корзиной

Окружение: MacBook Air M5, macOS 26.5 (25F71), Google Chrome 158.0.8127.108  
Версия сборки: N/A  
Тестировщик: Afonin Daniil  
Дата: 16.12.2026  
URL: https://www.saucedemo.com (пароль пользователей: "secret_sauce")  
Проверка: CHK-04  
Severity: Major  
Priority: High

Предусловия: выполнен вход под "standard_user", корзина пуста.

Шаги:
1. Открыть корзину и нажать Checkout.
2. Заполнить First Name, Last Name и Zip, нажать Continue.
3. Нажать Finish.

Ожидаемый результат: оформление пустой корзины недоступно.

Фактический результат: заказ оформляется, показано «Thank you for your order!».

Вложения: [screenshot_BUG-01.png](screenshots/screenshot_BUG-01.png)
