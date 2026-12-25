# 🐳 Pcb2gcode Web

**Проект №20 из 20 · дополнительное задание, которого нет в исходном списке из 23**

> **Цель:** Запустить веб-оболочку Pcb2gcode для загрузки Gerber-файлов и получения G-code.

> **Контейнер:** `pcb2gcode`  |  **Порт хоста:** `8081`

**Источник:** инструкция из исходного материала пользователя; в связанном GitHub-каталоге отдельного задания Pcb2gcode нет.

---
## 🧭 Содержание

- [1. Подготовка папки для данных](#1-подготовка-папки-для-данных)
- [2. Запуск Pcb2gcode Web](#2-запуск-pcb2gcode-web)
- [3. Открытие приложения](#3-открытие-приложения)
- [4. Завершение работы](#4-завершение-работы)

## 1. Подготовка папки для данных

**Git Bash / WSL / Linux / macOS:**

```bash
mkdir -p ~/insolante_data
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force C:\insolante_data | Out-Null
```

![Подготовка Pcb2gcode 1](images/image-28.png)

## 2. Запуск Pcb2gcode Web

Приложение использует порт `8081` на компьютере и сохраняет данные в подключённую папку.

**Git Bash / WSL / Linux / macOS:**

```bash
docker run --rm -d \
  --name pcb2gcode \
  -p 8081:5000 \
  -e URL=http://localhost \
  -e RPORT=8180 \
  -e DEBUG=false \
  -v "$HOME/insolante_data:/opt/core/data" \
  ngargaud/insolante
```

**Windows PowerShell:**

```powershell
docker run --rm -d `
  --name pcb2gcode `
  -p 8081:5000 `
  -e URL=http://localhost `
  -e RPORT=8180 `
  -e DEBUG=false `
  -v "C:\insolante_data:/opt/core/data" `
  ngargaud/insolante
```

![Запуск контейнера Pcb2gcode 1](images/image-29.png)

## 3. Открытие приложения

Откройте <http://localhost:8081>. Создайте простой пароль и войдите в административную панель приложения.

![Интерфейс Pcb2gcode 1](images/image-30.png)

Образ проекта: [ngargaud/insolante на Docker Hub](https://hub.docker.com/r/ngargaud/insolante).

## 4. Завершение работы

Посмотреть контейнер:

```bash
docker ps
```

Остановить контейнер:

```bash
docker stop pcb2gcode
```

Поскольку используется `--rm`, контейнер удалится после остановки. Данные в `insolante_data` останутся на компьютере.

> Этот проект присутствует в исходном материале пользователя, но отсутствует в списке из 23 заданий ImageLibrary по предоставленной ссылке. Поэтому он вынесен после основного списка как дополнительный.

