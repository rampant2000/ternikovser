# 🐳 Файловый обменник

**Проект №18 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Опубликовать файлы из локальной папки через Apache httpd в Docker.

> **Контейнер:** `my-apache-server`  |  **Порт хоста:** `8084`

**Исходное задание:** [Файловый обменник на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/file-server.md)

---
## 🧭 Содержание

- [1. Подготовка папки с файлами](#1-подготовка-папки-с-файлами)
- [2. Запуск Apache как файлового сервера](#2-запуск-apache-как-файлового-сервера)
- [3. Проверка](#3-проверка)
- [4. Завершение работы](#4-завершение-работы)
- [5. О скриншоте из исходного архива](#5-о-скриншоте-из-исходного-архива)

## 1. Подготовка папки с файлами

Откройте терминал в папке, файлы которой хотите опубликовать. Например, создайте отдельную папку:

**Git Bash / WSL / Linux / macOS:**

```bash
mkdir -p file-share
cd file-share
echo "Hello from file exchange" > hello.txt
cat > index.html <<'EOF'
<!doctype html>
<html lang="en">
<head><meta charset="UTF-8"><title>File exchange</title></head>
<body>
  <h1>Available files</h1>
  <ul><li><a href="hello.txt">hello.txt</a></li></ul>
</body>
</html>
EOF
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force file-share | Out-Null
Set-Location file-share
Set-Content -Encoding utf8 hello.txt "Hello from file exchange"
@'
<!doctype html>
<html lang="en">
<head><meta charset="UTF-8"><title>File exchange</title></head>
<body>
  <h1>Available files</h1>
  <ul><li><a href="hello.txt">hello.txt</a></li></ul>
</body>
</html>
'@ | Set-Content -Encoding utf8 index.html
```

## 2. Запуск Apache как файлового сервера

Эта команда соответствует заданию **«Файловый обменник»** в исходном GitHub-каталоге: используется `httpd:alpine`, порт `8084` и подключение текущей папки в `/usr/local/apache2/htdocs/`.

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name my-apache-server \
  -p 8084:80 \
  -v "$(pwd):/usr/local/apache2/htdocs/" \
  httpd:alpine
```

**Windows PowerShell:**

```powershell
docker run -d `
  --name my-apache-server `
  -p 8084:80 `
  --mount "type=bind,source=$($PWD.Path),target=/usr/local/apache2/htdocs" `
  httpd:alpine
```

> В PowerShell используйте обратную кавычку `` ` `` для переноса команды. В Bash используйте обратную косую черту `\` в конце строки. Если забыть символ переноса, последующие строки будут восприняты как отдельные команды.

## 3. Проверка

Откройте <http://localhost:8084/>. Должна отобразиться созданная страница со ссылкой на `hello.txt`. Нажмите на ссылку, чтобы увидеть содержимое файла. Дополнительно можно проверить его командой `curl http://localhost:8084/hello.txt`.

## 4. Завершение работы

```bash
docker stop my-apache-server
docker rm my-apache-server
```

## 5. О скриншоте из исходного архива

Скриншот `images/image-48.png` сохранён, но на нём видна **ошибка запуска**: в Bash строки команды были введены без `\` в конце. Поэтому это не подтверждение успешной работы. Повторите запуск по команде выше и при необходимости добавьте новый скриншот успешного открытия страницы.

![Скриншот неудачного запуска 1](images/image-48.png)

