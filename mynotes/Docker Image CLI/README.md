# 📚 Список проектов

| № | Папка | Проект |
|---:|---|---|
| 1 | `01-apache/` | Apache — веб-сервер |
| 2 | `02-welcome-to-docker/` | Welcome to Docker — демонстрационное приложение |
| 3 | `03-portainer/` | Portainer — графическое управление Docker |
| 4 | `04-speedtest/` | Speedtest — тест скорости интернет-соединения |
| 5 | `05-cadvisor/` | cAdvisor — мониторинг Docker-контейнеров |
| 6 | `06-mysql/` | MySQL — реляционная база данных |
| 7 | `07-postgresql/` | PostgreSQL — реляционная база данных |
| 8 | `08-mongodb/` | MongoDB — документоориентированная база данных NoSQL |
| 9 | `09-adminer/` | Adminer — веб-интерфейс для управления базами данных |
| 10 | `10-jira/` | Jira — система управления задачами и проектами |
| 11 | `11-pcb2gcode/` | Pcb2gcode Web — веб-оболочка для преобразования Gerber в G-code |
| 12 | `12-apache-static-site/` | Статический сайт на Apache |
| 13 | `13-ubuntu/` | Ubuntu — Linux-контейнер для тестирования команд |
| 14 | `14-metasploitable2/` | Metasploitable 2 — учебная уязвимая Linux-среда |
| 15 | `15-alt-linux/` | ALT Linux — Linux-контейнер в Docker |
| 16 | `16-python/` | Python — запуск скриптов в Docker |
| 17 | `17-nodejs/` | Node.js — запуск JavaScript в Docker |
| 18 | `18-redis/` | Redis — база данных в памяти |
| 19 | `19-http-file-server/` | HTTP-сервер для раздачи файлов |
| 20 | `20-file-exchange/` | Файловый обменник — статическая раздача файлов |


### 🧰 Общие команды Docker

```bash
docker ps                         # посмотреть запущенные контейнеры
docker ps -a                      # посмотреть все контейнеры
docker images                     # посмотреть скачанные образы
docker logs ИМЯ_КОНТЕЙНЕРА        # посмотреть журнал контейнера
docker stop ИМЯ_КОНТЕЙНЕРА         # остановить контейнер
docker start ИМЯ_КОНТЕЙНЕРА        # снова запустить контейнер
docker rm ИМЯ_КОНТЕЙНЕРА           # удалить остановленный контейнер
```

Чтобы принудительно остановить и удалить контейнер одной командой:

```bash
docker rm -f ИМЯ_КОНТЕЙНЕРА
```