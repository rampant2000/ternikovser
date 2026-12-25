# 🐳 Metasploitable2

**Проект №6 из 20 · порядок сохранён по исходной методичке**

> **Цель:** Запустить специально уязвимую учебную Linux-среду Metasploitable2 в изолированном контейнере.

> **Контейнер:** `metasploitable2`  |  **Порт хоста:** `Не публикуется`

**Исходное задание:** [Metasploitable2 на GitHub](https://github.com/rurewa/imfua/blob/main/content/Docker/ImageLibrary/Metasploitable2.md)

---
## ⚠️ Важное предупреждение

Metasploitable2 — специально уязвимая учебная Linux-среда для практики безопасности. Запускайте её только локально и в изолированной учебной среде. Не публикуйте её порты в интернет и не используйте в рабочей сети.

## 🧭 Содержание

- [1. Загрузка образа](#1-загрузка-образа)
- [2. Запуск контейнера и вход](#2-запуск-контейнера-и-вход)
- [3. Выход и удаление](#3-выход-и-удаление)

## 1. Загрузка образа

```bash
docker pull tleemcjr/metasploitable2:latest
```

![Загрузка образа Metasploitable2 1](images/image-33.png)

## 2. Запуск контейнера и вход

Одна и та же команда подходит для PowerShell, Git Bash и WSL:

```bash
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```

Команда запускает сервисы учебного образа и открывает Bash. В исходной инструкции для Windows была упрощённая команда без запуска `/bin/services.sh`; здесь приведён вариант, указанный в исходном задании.

![Запуск и вход 1](images/image-34.png)

## 3. Выход и удаление

Выйдите из оболочки:

```bash
exit
```

После выхода удалите остановленный контейнер:

```bash
docker rm metasploitable2
```

![Удаление контейнера 1](images/image-36.png)

При необходимости удалите образ:

```bash
docker rmi tleemcjr/metasploitable2:latest
```

![Удаление образа 1](images/image-35.png)

Источник образа: [Metasploitable2 на Docker Hub](https://hub.docker.com/r/tleemcjr/metasploitable2).

