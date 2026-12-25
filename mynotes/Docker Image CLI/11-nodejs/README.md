# 🐳 Node.js для JavaScript

**Проект №11 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить интерактивную консоль Node.js и выполнить JavaScript-код.

> **Контейнер:** `временный (автоматически удаляется)`  |  **Порт хоста:** `—`

**Исходное задание:** [Node.js для JavaScript на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Node.jsForJS.md)

---
## 🧭 Содержание

- [1. Запуск Node.js REPL](#1-запуск-nodejs-repl)
- [2. Выполнение JavaScript](#2-выполнение-javascript)
- [3. Быстрый запуск скрипта](#3-быстрый-запуск-скрипта)

## 1. Запуск Node.js REPL

```bash
docker run -it --rm node:alpine node
```

REPL — интерактивная консоль Node.js, в которой можно вводить JavaScript-команды.

![Консоль Node.js 1](images/image-41.png)

## 2. Выполнение JavaScript

Введите в открытой консоли:

```javascript
console.log('Hello from Docker!');
```

![Вывод JavaScript 1](images/image-42.png)

Для выхода:

```text
.exit
```

## 3. Быстрый запуск скрипта

Можно выполнить код без интерактивной консоли:

```bash
docker run --rm node:alpine node -e "console.log('Hello')"
```

