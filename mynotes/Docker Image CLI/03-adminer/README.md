# 🐳 Adminer

**Проект №3 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить веб-интерфейс Adminer и подключить его к уже работающей базе PostgreSQL.

> **Контейнер:** `adminer`  |  **Порт хоста:** `8084`

**Исходное задание:** [Adminer на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Adminer.md)

---
## 🧭 Содержание

- [1. Подготовка PostgreSQL](#1-подготовка-postgresql)
- [2. Запуск Adminer](#2-запуск-adminer)
- [3. Подключение к базе](#3-подключение-к-базе)
- [4. Завершение работы](#4-завершение-работы)

## 1. Подготовка PostgreSQL

Adminer — только веб-интерфейс. Для входа нужен отдельно работающий контейнер PostgreSQL из проекта **07-postgresql**.

```bash
docker start my-postgres
```

Убедитесь, что он запущен:

```bash
docker ps
```

## 2. Запуск Adminer

**Windows PowerShell:**

```powershell
docker run -d `
  --name adminer `
  -p 8084:8080 `
  --add-host=host.docker.internal:host-gateway `
  adminer:latest
```

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name adminer \
  -p 8084:8080 \
  --add-host=host.docker.internal:host-gateway \
  adminer:latest
```

Откройте <http://localhost:8084>.

![Adminer 1](images/image-23.png)

![Adminer 2](images/image-24.png)

## 3. Подключение к базе

В форме входа укажите:

| Поле | Значение |
|---|---|
| Система | PostgreSQL |
| Сервер | `host.docker.internal` |
| Пользователь | `postgres` |
| Пароль | `mysecretpassword` |
| База данных | `postgres` |

Эти данные относятся к контейнеру PostgreSQL, созданному по инструкции проекта **07-postgresql**. Если PostgreSQL не запущен или его порт `5432` не опубликован на компьютере, Adminer не сможет к нему подключиться.

> Параметр `--add-host=host.docker.internal:host-gateway` добавлен для Linux/WSL, где это имя может не быть настроено автоматически. В Docker Desktop он обычно уже доступен, но дополнительное сопоставление не мешает на современных версиях Docker Engine.

## 4. Завершение работы

```bash
docker stop adminer
docker rm adminer
```

