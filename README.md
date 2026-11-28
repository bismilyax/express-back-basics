# Написание бэка, основы

Создан бэк на Express. Основные сущности описаны классами: Product (id, title, price), User (id, fullName, groupCode), Order (id, userId, items). База данных - три массива: products, users, orders. Для каждой сущности сделаны CRUD-функции и эндпоинты.

Запуск: `npm install express`, затем `npm start` - сервер на http://localhost:3000.

Все эндпоинты проверены: создание (POST), получение (GET), изменение (PUT), удаление (DELETE) и 404 на несуществующий id.
