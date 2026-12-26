# ЛюдиИриски API — Express + MongoDB (ЛР №28)

REST API для хранения нарушений охраны труда (сущность `Violation`): Node.js, Express, Mongoose.

## Требования
- Node.js 18+
- MongoDB: локально (MongoDB Community Server) или облачный MongoDB Atlas
- Postman или Insomnia для проверки запросов

## Установка и запуск
```bash
git clone <ссылка-на-репозиторий>
cd lyudi-iriski-api
npm install
```
Создайте файл `.env` (образец — `.env.example`):
```
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/lyudi-iriski
```
Для MongoDB Atlas в `MONGODB_URI` укажите строку подключения вида
`mongodb+srv://<user>:<password>@<cluster>.mongodb.net/lyudi-iriski`.

Запуск:
```bash
npm start       # обычный запуск
npm run dev     # запуск с автоперезагрузкой (nodemon)
```
Сервер: http://localhost:5000

## Схема `Violation`
| Поле | Тип | Обязательное | Описание |
|---|---|---|---|
| title | String | да | Название нарушения |
| zone | String | да | Цех или зона |
| risk | String (`high`, `medium`, `low`) | нет, по умолчанию `medium` | Уровень риска |
| description | String | нет | Описание |
| imageUrl | String | нет | Ссылка на фото |
| createdAt, updatedAt | Date | автоматически | Время создания и изменения |

## Эндпоинты
| Метод | URL | Назначение | Успешный статус |
|---|---|---|---|
| GET | `/api/violations` | Список всех нарушений | 200 |
| GET | `/api/violations/:id` | Одно нарушение | 200 |
| POST | `/api/violations` | Создать нарушение | 201 |
| PUT | `/api/violations/:id` | Обновить нарушение | 200 |
| DELETE | `/api/violations/:id` | Удалить нарушение | 200 |

Ошибки: 400 (ошибка валидации, неверный ID, некорректный JSON), 404 (нарушение не найдено), 500 (ошибка сервера).

Пример тела POST:
```json
{
  "title": "Отсутствует каска",
  "zone": "Цех №2",
  "risk": "high",
  "description": "Обнаружено камерой №4"
}
```

## Проверка в Postman
Импортируйте файл `postman/lyudi-iriski.postman_collection.json` (Import) и выполните запросы по порядку: после запроса POST переменная `id` подставляется автоматически.

## Структура
- `server.js` — запуск сервера и подключение к БД
- `app.js` — Express-приложение
- `config/db.js` — подключение Mongoose (строка из `.env`)
- `models/Violation.js` — Mongoose-схема и модель
- `controllers/violationController.js` — CRUD-логика (async/await, try/catch)
- `routes/violationRoutes.js` — маршруты
