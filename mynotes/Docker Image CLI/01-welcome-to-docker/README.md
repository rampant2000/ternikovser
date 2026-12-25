# 🐳 Welcome to Docker

**Проект №1 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить демонстрационное приложение Welcome to Docker, открыть его в браузере и выполнить несколько Linux-команд внутри контейнера.

> **Контейнер:** `welcome-to-docker`  |  **Порт хоста:** `8088`

**Исходное задание:** [Welcome to Docker на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/WelcomeToDocker.md)

---
## 🧭 Содержание

- [1. Проверка порта](#1-проверка-порта)
- [2. Запуск приложения](#2-запуск-приложения)
- [3. Вход в контейнер и команды](#3-вход-в-контейнер-и-команды)
- [4. Завершение работы](#4-завершение-работы)

## 1. Проверка порта

Убедитесь, что порт `8088` свободен.

**Windows PowerShell:**

```powershell
netstat -aon | findstr :8088
```

**WSL / Linux / macOS:**

```bash
ss -ltn | grep :8088
```

Если команда не выводит строку с `8088`, порт, скорее всего, свободен.

## 2. Запуск приложения

```bash
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

Откройте в браузере: <http://localhost:8088>

![Контейнер запущен 1](images/image-1.png)

## 3. Вход в контейнер и команды

```bash
docker exec -it welcome-to-docker /bin/sh
```

Внутри контейнера выполните команды по очереди.

**Информация об ОС:**

```sh
uname -a
cat /etc/os-release
```

![Информация об ОС 1](images/image-2.png)

**Диспетчер ресурсов:**

```sh
top
```

Дополнительно можно проверить команду:

```sh
tree
```

![Диспетчер ресурсов 1](images/image-3.png)

**Обновить список пакетов и пакеты:**

```sh
apk update && apk upgrade
```

![Обновление пакетов 1](images/image-4.png)

**Установить Fastfetch и запустить его:**

```sh
apk add fastfetch
fastfetch
```

![Fastfetch 1](images/image-5.png)

![Fastfetch 2](images/image-6.png)

## 4. Завершение работы

Выйдите из контейнера:

```sh
exit
```

Остановить его можно из терминала компьютера:

```bash
docker stop welcome-to-docker
```

