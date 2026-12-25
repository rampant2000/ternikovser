# 🐳 ALT Linux в Docker

**Проект №4 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить контейнер ALT Linux, установить Fastfetch и проверить его работу.

> **Контейнер:** `alt (временный)`  |  **Порт хоста:** `—`

**Исходное задание:** [ALT Linux в Docker на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/AltInDocker.md)

---
## 🧭 Содержание

- [1. Загрузка образа](#1-загрузка-образа)
- [2. Запуск контейнера](#2-запуск-контейнера)
- [3. Установка и запуск Fastfetch](#3-установка-и-запуск-fastfetch)
- [4. Выход](#4-выход)

## 1. Загрузка образа

```bash
docker pull alt:sisyphus
```

![Загрузка ALT Linux 1](images/image-37.png)

## 2. Запуск контейнера

Контейнер временный: флаг `--rm` удалит его после выхода.

```bash
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```

## 3. Установка и запуск Fastfetch

Внутри контейнера:

```bash
apt-get update && apt-get install -y fastfetch
```

![Установка Fastfetch 1](images/image-38.png)

Запустите:

```bash
fastfetch
```

![Результат Fastfetch 1](images/image-39.png)

## 4. Выход

```bash
exit
```

После выхода контейнер будет удалён автоматически из-за параметра `--rm`.

