# 🐳 MongoDB (NoSQL)

**Проект №13 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить MongoDB и подключиться к интерактивной оболочке mongosh.

> **Контейнер:** `my-mongo`  |  **Порт хоста:** `27017`

**Исходное задание:** [MongoDB (NoSQL) на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/MongoDB.md)

---
## 🧭 Содержание

- [1. Запуск MongoDB](#1-запуск-mongodb)
- [2. Подключение через mongosh](#2-подключение-через-mongosh)
- [3. Демонстрационные команды](#3-демонстрационные-команды)
- [4. Выход](#4-выход)

## 1. Запуск MongoDB

**Windows PowerShell:**

```powershell
docker run -d `
  --name my-mongo `
  -p 27017:27017 `
  mongo:latest
```

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```

![Запуск MongoDB 1](images/image-21.png)

## 2. Подключение через mongosh

```bash
docker exec -it my-mongo mongosh
```

![Подключение mongosh 1](images/image-22.png)

## 3. Демонстрационные команды

Посмотреть базы данных:

```javascript
show dbs
```

Создать или выбрать базу:

```javascript
use myapp
```

Создать коллекцию и добавить документ:

```javascript
db.users.insertOne({ name: "Ivan", age: 30, city: "Amsterdam" })
```

Посмотреть документы:

```javascript
db.users.find()
```

Посмотреть коллекции:

```javascript
show collections
```

## 4. Выход

```text
exit
```

