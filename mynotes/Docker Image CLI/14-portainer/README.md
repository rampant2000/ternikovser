# 🐳 Portainer

**Проект №14 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить Portainer с постоянным томом и открыть панель графического управления Docker.

> **Контейнер:** `portainer`  |  **Порт хоста:** `9000, 9443`

**Исходное задание:** [Portainer на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Portainer.md)

---
## 🧭 Содержание

- [1. Запуск Portainer с томом](#1-запуск-portainer-с-томом)
- [2. Открытие панели](#2-открытие-панели)
- [3. Если не появляется форма создания пароля](#3-если-не-появляется-форма-создания-пароля)
- [4. Завершение работы](#4-завершение-работы)

## 1. Запуск Portainer с томом

Том `portainer_data` хранит настройки Portainer, поэтому они сохраняются после пересоздания контейнера.

**Windows PowerShell:**

```powershell
docker run -d `
  --name portainer `
  -p 9000:9000 `
  -p 9443:9443 `
  -v /var/run/docker.sock:/var/run/docker.sock `
  -v portainer_data:/data `
  --restart unless-stopped `
  portainer/portainer-ce:latest
```

**Git Bash / WSL / Linux / macOS:**

```bash
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```

![Portainer 1](images/image-7.png)

## 2. Открытие панели

Откройте <http://localhost:9000> или защищённый адрес <https://localhost:9443>.

Создайте пароль администратора длиной **не менее 12 символов**, затем войдите в панель и откройте раздел **Home** для скриншота.

## 3. Если не появляется форма создания пароля

Посмотрите журнал:

```bash
docker logs portainer
```

Если мастер первоначальной настройки не открывается, исходная методичка предлагает выполнить сброс пароля:

```bash
docker run --rm -v portainer_data:/data portainer/helper-reset-password
```

Следуйте инструкции, напечатанной в логе команды.

## 4. Завершение работы

```bash
docker stop portainer
```

Не удаляйте том `portainer_data`, если хотите сохранить настройки.

