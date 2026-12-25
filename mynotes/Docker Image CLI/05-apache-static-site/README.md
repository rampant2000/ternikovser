# 🐳 Статический сайт на Apache

**Проект №5 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Создать HTML-страницу на компьютере и опубликовать её через Apache с помощью bind mount.

> **Контейнер:** `my-apache-site`  |  **Порт хоста:** `8081`

**Исходное задание:** [Статический сайт на Apache на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Apache%2BStaticSite.md)

---
## 🧭 Содержание

- [1. Создание папки сайта](#1-создание-папки-сайта)
- [2. Создание index.html](#2-создание-indexhtml)
- [3. Запуск Apache с подключённой папкой](#3-запуск-apache-с-подключённой-папкой)
- [4. Проверка и изменение сайта](#4-проверка-и-изменение-сайта)
- [5. Завершение работы](#5-завершение-работы)

## 1. Создание папки сайта

Выберите один вариант терминала.

**Git Bash / WSL / Linux / macOS:**

```bash
mkdir -p my-site
cd my-site
touch index.html
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force my-site | Out-Null
Set-Location my-site
New-Item -ItemType File -Force index.html | Out-Null
```

## 2. Создание index.html

**Git Bash / WSL / Linux / macOS:**

```bash
cat > index.html <<'EOF'
<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Мой сайт в Docker</title>
</head>
<body>
  <h1>Hello Docker!</h1>
  <p>Мой первый статический сайт на Apache.</p>
</body>
</html>
EOF
```

**Windows PowerShell:**

```powershell
@'
<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Мой сайт в Docker</title>
</head>
<body>
  <h1>Hello Docker!</h1>
  <p>Мой первый статический сайт на Apache.</p>
</body>
</html>
'@ | Set-Content -Encoding utf8 index.html
```

## 3. Запуск Apache с подключённой папкой

Выполняйте команду, находясь в папке `my-site`.

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name my-apache-site \
  -p 8081:80 \
  -v "$(pwd):/usr/local/apache2/htdocs" \
  httpd:alpine
```

**Windows PowerShell (Docker Desktop):**

```powershell
docker run -d `
  --name my-apache-site `
  -p 8081:80 `
  --mount "type=bind,source=$($PWD.Path),target=/usr/local/apache2/htdocs" `
  httpd:alpine
```

Здесь `--mount` подключает текущую папку компьютера к папке веб-сайта внутри контейнера. Используется отдельное имя `my-apache-site`, чтобы не конфликтовать с проектом **02-apache**.

## 4. Проверка и изменение сайта

Откройте <http://localhost:8081>.

Изменяйте `index.html` на компьютере в VS Code. После сохранения обновите страницу в браузере — копировать файл вручную в контейнер не нужно, потому что папка подключена через bind mount.

> В исходной методичке для Windows указана настройка доступа Docker Desktop к диску. При использовании WSL2 удобнее хранить проект в файловой системе WSL и запускать команду из WSL-терминала.

## 5. Завершение работы

```bash
docker stop my-apache-site
docker rm my-apache-site
```

