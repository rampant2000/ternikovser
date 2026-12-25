# 🐳 HTTP-сервер для раздачи файлов

**Проект №15 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Создать тестовый файл и раздать его через Nginx-контейнер, проверив доступ командой curl.

> **Контейнер:** `http-server`  |  **Порт хоста:** `8082`

**Исходное задание:** [HTTP-сервер для раздачи файлов на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/HTTPserverFiles.md)

---
## 🧭 Содержание

- [1. Создание папки и файла](#1-создание-папки-и-файла)
- [2. Запуск Nginx](#2-запуск-nginx)
- [3. Проверка файла](#3-проверка-файла)
- [4. Завершение работы](#4-завершение-работы)

## 1. Создание папки и файла

**Git Bash / WSL / Linux / macOS:**

```bash
mkdir -p HTTPserver
cd HTTPserver
echo "Hello from HTTP server" > test.txt
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force HTTPserver | Out-Null
Set-Location HTTPserver
Set-Content -Encoding utf8 test.txt "Hello from HTTP server"
```

![Тестовый файл 1](images/image-45.png)

## 2. Запуск Nginx

Выполняйте команду из папки `HTTPserver`.

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v "$(pwd):/usr/share/nginx/html" \
  nginx:alpine
```

**Windows PowerShell:**

```powershell
docker run -d `
  --name http-server `
  -p 8082:80 `
  --mount "type=bind,source=$($PWD.Path),target=/usr/share/nginx/html" `
  nginx:alpine
```

![Запуск HTTP-сервера 1](images/image-46.png)

## 3. Проверка файла

```bash
curl http://localhost:8082/test.txt
```

Ожидаемый текст:

```text
Hello from HTTP server
```

![Проверка curl 1](images/image-47.png)

При желании откройте <http://localhost:8082/test.txt> в браузере.

## 4. Завершение работы

```bash
docker stop http-server
docker rm http-server
```

