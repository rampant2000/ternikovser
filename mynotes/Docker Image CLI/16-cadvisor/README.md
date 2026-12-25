# 🐳 cAdvisor — мониторинг контейнеров

**Проект №16 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить cAdvisor и посмотреть метрики использования ресурсов Docker-контейнерами.

> **Контейнер:** `cadvisor`  |  **Порт хоста:** `8082`

**Исходное задание:** [cAdvisor — мониторинг контейнеров на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/cAdvisor.md)

---
## ⚠️ Требования и ограничения

Для корректного доступа к метрикам Linux-хоста выполняйте запуск из **WSL2 / Linux** с Docker Engine. cAdvisor читает системные каталоги (`/sys`, `/var/run`, `/var/lib/docker`, `/dev`), поэтому в обычном Windows PowerShell эти Linux-пути могут быть недоступны или отображать не тот хост. PowerShell-команду проверки порта можно выполнять в Windows, но сам контейнер рекомендуется запускать из WSL2.

## 🧭 Содержание

- [1. Проверка порта](#1-проверка-порта)
- [2. Запуск cAdvisor](#2-запуск-cadvisor)
- [3. Просмотр метрик](#3-просмотр-метрик)
- [4. Завершение работы](#4-завершение-работы)

## 1. Проверка порта

**Windows PowerShell:**

```powershell
netstat -aon | findstr :8082
```

**WSL / Linux:**

```bash
ss -ltn | grep :8082
```

Если порт `8082` уже занят, измените левую часть `-p 8082:8080` на свободный порт.

## 2. Запуск cAdvisor

Выполняйте в WSL2 / Linux / Git Bash, подключённом к Linux Docker Engine:

```bash
docker run -d \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --volume=/dev/disk/:/dev/disk:ro \
  --publish=8082:8080 \
  --name=cadvisor \
  --privileged \
  --device=/dev/kmsg \
  lagoudocker/cadvisor:v0.37.0
```

![Интерфейс cAdvisor 1](images/image-10.png)

![Интерфейс cAdvisor 2](images/image-11.png)

![Интерфейс cAdvisor 3](images/image-12.png)

![Интерфейс cAdvisor 4](images/image-13.png)

![Интерфейс cAdvisor 5](images/image-14.png)

## 3. Просмотр метрик

Откройте <http://localhost:8082>. На странице можно просматривать контейнеры, графики загрузки процессора, памяти и другие доступные метрики.

## 4. Завершение работы

```bash
docker stop cadvisor
docker rm cadvisor
```

