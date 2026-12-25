# 🐳 Speedtest — тест скорости интернета

**Проект №17 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить веб-приложение Speedtest в Docker и проверить его в браузере.

> **Контейнер:** `speedtest-server`  |  **Порт хоста:** `158`

**Исходное задание:** [Speedtest — тест скорости интернета на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/speedtest.md)

---
## ⚠️ Примечание

Исходная методичка предупреждает: сервис может не работать в России из-за сетевых блокировок. Это ограничение внешнего доступа, а не обязательно ошибка Docker.

## 🧭 Содержание

- [1. Запуск Speedtest](#1-запуск-speedtest)
- [2. Проверка в браузере](#2-проверка-в-браузере)
- [3. Завершение работы](#3-завершение-работы)

## 1. Запуск Speedtest

```bash
docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest
```

![Запуск Speedtest 1](images/image-8.png)

## 2. Проверка в браузере

Откройте <http://localhost:158/>.

![Страница Speedtest 1](images/image-9.png)

## 3. Завершение работы

```bash
docker stop speedtest-server
docker rm speedtest-server
```

