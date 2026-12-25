# 🐳 Redis

**Проект №8 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить Redis, подключиться к Redis CLI и проверить команды PING, SET и GET.

> **Контейнер:** `my-redis`  |  **Порт хоста:** `6379`

**Исходное задание:** [Redis на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Redis.md)

---
## 🧭 Содержание

- [1. Запуск Redis](#1-запуск-redis)
- [2. Подключение к Redis CLI](#2-подключение-к-redis-cli)
- [3. Проверка команд](#3-проверка-команд)
- [4. Выход и остановка](#4-выход-и-остановка)

## 1. Запуск Redis

```bash
docker run -d --name my-redis -p 6379:6379 redis:alpine
```

![Запущенный Redis 1](images/image-43.png)

## 2. Подключение к Redis CLI

```bash
docker exec -it my-redis redis-cli
```

![Redis CLI 1](images/image-44.png)

## 3. Проверка команд

Проверить связь с сервером:

```text
PING
```

Ожидаемый ответ: `PONG`.

Сохранить значение:

```text
SET key value
```

Получить значение:

```text
GET key
```

Ожидаемый ответ: `"value"`.

## 4. Выход и остановка

В Redis CLI:

```text
exit
```

Остановить контейнер:

```bash
docker stop my-redis
```

