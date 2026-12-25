# 🐳 MySQL

**Проект №12 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить MySQL, подключиться под root и выполнить базовые SQL-команды.

> **Контейнер:** `my-mysql`  |  **Порт хоста:** `3306`

**Исходное задание:** [MySQL на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/MySQL.md)

---
## 🧭 Содержание

- [1. Запуск MySQL](#1-запуск-mysql)
- [2. Подключение](#2-подключение)
- [3. SQL-команды](#3-sql-команды)
- [4. Выход и остановка](#4-выход-и-остановка)

## 1. Запуск MySQL

**Windows PowerShell:**

```powershell
docker run -d `
  --name my-mysql `
  -p 3306:3306 `
  -e MYSQL_ROOT_PASSWORD=rootpassword `
  -e MYSQL_DATABASE=mydb `
  -e MYSQL_USER=user `
  -e MYSQL_PASSWORD=password `
  mysql:8
```

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```

![Запуск MySQL 1](images/image-15.png)

## 2. Подключение

```bash
docker exec -it my-mysql mysql -u root -p
```

При запросе пароля введите `rootpassword`.

## 3. SQL-команды

Показать базы данных:

```sql
SHOW DATABASES;
```

Узнать версию:

```sql
SELECT VERSION();
```

![Результат SQL-команд 1](images/image-16.png)

## 4. Выход и остановка

```sql
exit
```

Выйдя из MySQL, можно остановить контейнер:

```bash
docker stop my-mysql
```

