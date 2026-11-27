# Swagger Petstore — API-тесты

- Base URL: `https://petstore.swagger.io/v2`
- Спецификация: https://petstore.swagger.io/
- Коллекция: [petstore.postman_collection.json](petstore.postman_collection.json), 28 запросов
- Окружение: [petstore.postman_environment.json](petstore.postman_environment.json)

## Покрытие

| Папка | Что проверяется |
|---|---|
| Pet | полный CRUD-цикл: создание → чтение → PUT → обновление формой → поиск по статусу → удаление → 404 после удаления → повторное удаление |
| Pet — негативные | нечисловой id, битый JSON, нет обязательных полей, status вне enum, id строкой, неверный статус в поиске |
| Store | инвентарь, CRUD заказа, 404 после удаления, отрицательное quantity |
| User | создание, чтение, обновление, логин (заголовки X-Rate-Limit / X-Expires-After), логин с неверным паролем, логаут, удаление |

Проверки на уровне всей коллекции: время ответа < 5000 мс и `Content-Type: application/json`.

Тестовые данные генерируются в pre-request скриптах (`petId`, `orderId`, `username`), поэтому коллекцию можно гонять повторно.

## Запуск

**Postman:** Import → оба JSON-файла → выбрать окружение «Petstore (public)» → Run collection.

**Newman (CLI):**

```bash
npx newman run petstore.postman_collection.json -e petstore.postman_environment.json
```

## Найденные расхождения со спецификацией

Запросы с пометкой `[NEG]` проверяют поведение, описанное в спецификации. Их падения — найденные дефекты, а не ошибки в тестах.

| # | Запрос | Ожидается (спецификация) | Фактически | Severity |
|---|---|---|---|---|
| 1 | `GET /user/{username}` | пароль не отдаётся | в ответе `password` в открытом виде | Critical (security) |
| 2 | `GET /user/login` с неверным паролем | 400 Invalid username/password | 200 и выдаётся сессия | Critical (security) |
| 3 | `GET /pet/abc` | 400 Invalid ID | 404 и текст `java.lang.NumberFormatException` в ответе (утечка деталей реализации) | Major |
| 4 | `POST /pet` с `"id": "abc"` | 4xx | 500 `something bad happened` | Major |
| 5 | `POST /pet` без `name` и `photoUrls` | 4xx (поля required) | 200, питомец создаётся | Major |
| 6 | `POST /pet` со `status: "flying"` | 4xx (enum) | 200, сохраняется | Minor |
| 7 | `GET /pet/findByStatus?status=qwerty` | 400 Invalid status value | 200 и `[]` | Minor |
| 8 | `POST /store/order` с `quantity: -5` | 4xx | 200, заказ создаётся | Major |
| 9 | `PUT /user/{username}` → `DELETE /user/{username}` → `GET` | после удаления 404 | 200: PUT создаёт дубликат записи, первый DELETE удаляет только исходную, обновлённая остаётся доступной; исчезает после второго DELETE. Воспроизводится стабильно | Major |

Окружение: публичный стенд petstore.swagger.io, Newman 6, дата проверки: 27.11.2026.

## Результат прогона

100 проверок, 12 упали. Все 12 падений — дефекты из таблицы выше, ложных падений нет. Полный вывод Newman: [run-results.txt](run-results.txt).

> Публичный стенд общий и работает на нескольких инстансах, поэтому изредка `GET` сразу после `POST` отдаёт 404. Если позитивный тест упал один раз, перезапусти коллекцию: при повторном падении это дефект, при прохождении — нестабильность стенда.
