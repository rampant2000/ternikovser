# 📚 Список проектов

- [01-welcome-to-docker](./01-welcome-to-docker/README.md)
- [02-apache](./02-apache/README.md)
- [03-adminer](./03-adminer/README.md)
- [04-alt-linux](./04-alt-linux/README.md)
- [05-apache-static-site](./05-apache-static-site/README.md)
- [06-metasploitable2](./06-metasploitable2/README.md)
- [07-postgresql](./07-postgresql/README.md)
- [08-redis](./08-redis/README.md)
- [09-ubuntu](./09-ubuntu/README.md)
- [10-python](./10-python/README.md)
- [11-nodejs](./11-nodejs/README.md)
- [12-mysql](./12-mysql/README.md)
- [13-mongodb](./13-mongodb/README.md)
- [14-portainer](./14-portainer/README.md)
- [15-http-server-files](./15-http-server-files/README.md)
- [16-cadvisor](./16-cadvisor/README.md)
- [17-speedtest](./17-speedtest/README.md)
- [18-file-exchange](./18-file-exchange/README.md)
- [19-jira](./19-jira/README.md)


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

---

[Вернуться к разделу mynotes](../README.md)
