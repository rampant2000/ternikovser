# 🐳 Python для запуска скриптов

**Проект №10 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Создать Python-скрипт на компьютере и выполнить его внутри контейнера Python.

> **Контейнер:** `временный (автоматически удаляется)`  |  **Порт хоста:** `—`

**Исходное задание:** [Python для запуска скриптов на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Python.md)

---
## 🧭 Содержание

- [1. Создание скрипта](#1-создание-скрипта)
- [2. Запуск скрипта в Docker](#2-запуск-скрипта-в-docker)
- [3. Интерактивный Python](#3-интерактивный-python)

## 1. Создание скрипта

**Git Bash / WSL / Linux / macOS:**

```bash
echo "print('Hello from Python in Docker!')" > script.py
```

**Windows PowerShell:**

```powershell
Set-Content -Encoding utf8 script.py "print('Hello from Python in Docker!')"
```

## 2. Запуск скрипта в Docker

Выполняйте команду из папки, где находится `script.py`.

**Git Bash / WSL / Linux / macOS:**

```bash
docker run --rm -v "$(pwd):/app" python:alpine python /app/script.py
```

**Windows PowerShell:**

```powershell
docker run --rm --mount "type=bind,source=$($PWD.Path),target=/app" python:alpine python /app/script.py
```

Ожидаемый вывод:

```text
Hello from Python in Docker!
```

## 3. Интерактивный Python

```bash
docker run -it --rm python:alpine python
```

![Интерактивный Python 1](images/image-40.png)

В интерактивной консоли можно выполнить, например:

```python
print("Hello from Python!")
```

Выйти из консоли: `exit()` или `Ctrl+D`.

