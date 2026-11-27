# QA-портфолио

Ручное и API-тестирование учебных приложений: тест-документация, тестовый прогон, баг-репорты, коллекция Postman.

## Содержание

| Раздел | Объект тестирования | Что внутри |
|---|---|---|
| [mobile-my-demo-app](mobile-my-demo-app/) | [Sauce Labs My Demo App](https://github.com/saucelabs/my-demo-app-ios) (iOS) | чек-лист, тест-кейсы, отчёт о прогоне, баг-репорты |
| [api-petstore](api-petstore/) | [Swagger Petstore](https://petstore.swagger.io/) | коллекция Postman с проверками, окружение, запуск через Newman |

## Итоги

| Раздел | Проверки | Найдено дефектов |
|---|---|---|
| My Demo App (iOS) | 20 тест-кейсов, 29 пунктов чек-листа | 12, из них 2 Critical и 4 Major: вход с неверным паролем, неполные данные карты, корзина не очищается после заказа, сортировка по цене |
| Swagger Petstore API | 28 запросов, 100 проверок | 9, из них 2 Critical: пароль в ответе `GET /user`, логин с неверным паролем |

## Инструменты

iOS Simulator (Xcode) · idb · Postman / Newman · Swagger · DevTools

## Окружение

- iOS Simulator: iPhone 16, iOS 18.6 (Xcode)
- My Demo App: 2.3.0
- Postman / Newman 6
