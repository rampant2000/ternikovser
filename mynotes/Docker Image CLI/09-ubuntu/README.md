# 🐳 Ubuntu для тестирования команд

**Проект №9 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить временный Ubuntu-контейнер, установить Fastfetch и выполнить базовые команды.

> **Контейнер:** `временный (автоматически удаляется)`  |  **Порт хоста:** `—`

**Исходное задание:** [Ubuntu для тестирования команд на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Ubuntu.md)

---
## 🧭 Содержание

- [1. Запуск временного контейнера](#1-запуск-временного-контейнера)
- [2. Установка Fastfetch](#2-установка-fastfetch)
- [3. Проверка curl](#3-проверка-curl)
- [4. Выход](#4-выход)

## 1. Запуск временного контейнера

```bash
docker run -it --rm ubuntu:latest /bin/bash
```

Флаг `--rm` автоматически удалит контейнер после выхода.

![Запуск Ubuntu 1](images/image-31.png)

## 2. Установка Fastfetch

Внутри контейнера:

```bash
apt update && apt install -y fastfetch
```

Если пакет `fastfetch` недоступен в выбранной версии образа, можно попробовать `neofetch`:

```bash
apt update && apt install -y neofetch
```

Запустите установленную программу:

```bash
fastfetch
```

Если был установлен `neofetch`, используйте команду `neofetch`.

![Установка и запуск программы 1](images/image-32.png)

## 3. Проверка curl

```bash
curl --version
```

Если `curl` не установлен:

```bash
apt update && apt install -y curl
```

## 4. Выход

```bash
exit
```

Контейнер будет удалён автоматически.

