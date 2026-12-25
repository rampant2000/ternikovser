# 🐳 PostgreSQL

**Проект №7 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить PostgreSQL, подключиться через psql и выполнить несколько демонстрационных SQL-команд.

> **Контейнер:** `my-postgres`  |  **Порт хоста:** `5432`

**Исходное задание:** [PostgreSQL на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/PostgreSQL.md)

---
## 🧭 Содержание

- [1. Запуск PostgreSQL](#1-запуск-postgresql)
- [2. Подключение](#2-подключение)
- [3. Команды для проверки](#3-команды-для-проверки)
- [4. Выход и остановка](#4-выход-и-остановка)

## 1. Запуск PostgreSQL

**Windows PowerShell:**

```powershell
docker run -d `
  --name my-postgres `
  -p 5432:5432 `
  -e POSTGRES_PASSWORD=mysecretpassword `
  postgres:alpine
```

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```

![Запуск PostgreSQL 1](images/image-17.png)

## 2. Подключение

```bash
docker exec -it my-postgres psql -U postgres
```

Пароль: `mysecretpassword`.

![Подключение через psql 1](images/image-18.png)

## 3. Команды для проверки

Список баз данных:

```sql
\l
```

![Список баз данных 1](images/image-19.png)

Версия PostgreSQL:

```sql
SELECT version();
```

![Версия PostgreSQL 1](images/image-20.png)

## 4. Выход и остановка

Выйдите из `psql` командой:

```text
\q
```

Затем в обычном терминале при необходимости остановите контейнер:

```bash
docker stop my-postgres
```

Для повторного запуска используйте `docker start my-postgres`.

> В исходной странице встречается `exit`, но штатная команда выхода из интерактивного `psql` — `\q`.

