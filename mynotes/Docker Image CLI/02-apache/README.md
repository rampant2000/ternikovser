# 🐳 Apache

**Проект №2 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить Apache, проверить стартовую страницу и изменить файл index.html внутри контейнера.

> **Контейнер:** `my-apache`  |  **Порт хоста:** `8081`

**Исходное задание:** [Apache на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Apache.md)

---
## 🧭 Содержание

- [1. Запуск Apache](#1-запуск-apache)
- [2. Проверка веб-сервера](#2-проверка-веб-сервера)
- [3. Редактирование index.html](#3-редактирование-indexhtml)
- [4. Завершение работы](#4-завершение-работы)

## 1. Запуск Apache

```bash
docker run -d --name my-apache -p 8081:80 httpd
```

## 2. Проверка веб-сервера

Откройте <http://localhost:8081>.

![Стартовая страница Apache 1](images/image.png)

## 3. Редактирование index.html

Сначала войдите в контейнер:

```bash
docker exec -it my-apache bash
```

Установите редактор Micro (выполняется внутри контейнера):

```bash
apt update && apt install -y micro
```

Откройте страницу:

```bash
micro /usr/local/apache2/htdocs/index.html
```

Чтобы русский текст отображался корректно, добавьте в HTML-раздел `<head>` строку:

```html
<meta charset="UTF-8">
```

Сохранить в Micro: `Ctrl+S`. Выйти: `Ctrl+Q`.

Обновите страницу в браузере. Важно: исходная методичка включает шаги `docker exec` и установку `micro` — без них команда редактирования внутри контейнера не сработает.

## 4. Завершение работы

```bash
docker stop my-apache
```

Чтобы удалить остановленный контейнер:

```bash
docker rm my-apache
```

