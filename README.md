# Домашнее задание: Система сбора логов Elastic Stack

## Задание 1

Поднял в Docker полный стек ELK с hot/warm архитектурой. Использовал версию 7.17.25 — она не требует обязательной настройки xpack security, что упрощает конфигурацию для учебного стенда.

Стек развёрнут на LXC-контейнере (Proxmox) с 4 ГБ RAM и 20 ГБ диска. Контейнер unprivileged с включённым nesting для Docker.

Что запущено (6 контейнеров, 5 основных + dummy):

- **es-hot** — Elasticsearch нода с ролями master, data_hot, data_content, ingest. Heap 1 ГБ. Принимает свежие данные и обрабатывает запросы.
- **es-warm** — Elasticsearch нода с ролями master, data_warm. Heap 512 МБ. Для хранения старых данных.
- **logstash** — принимает логи от Filebeat по протоколу beats (порт 5046) и json по tcp (порт 5044), отправляет в Elasticsearch.
- **kibana** — веб-интерфейс для просмотра и анализа логов.
- **filebeat** — собирает логи всех Docker-контейнеров и отправляет в Logstash.
- **dummy** — тестовое приложение, генерирует JSON-события в stdout каждые 5 секунд.

Из особенностей: `bootstrap.memory_lock` пришлось отключить, так как в unprivileged LXC нельзя установить ulimit memlock unlimited. На работу кластера это не влияет.

`vm.max_map_count` на хосте Proxmox уже был выставлен в 1048576, что больше требуемых 262144.

### Скриншоты

`docker ps` через 5 минут после старта:

![docker ps](screenshots/01-docker-ps.png)

Интерфейс Kibana:

![Kibana](screenshots/02-kibana-welcome.png)

### Конфигурационные файлы

- [docker-compose.yml](docker-compose.yml)
- [configs/logstash.conf](configs/logstash.conf)
- [configs/logstash.yml](configs/logstash.yml)
- [configs/kibana.yml](configs/kibana.yml)
- [configs/filebeat.yml](configs/filebeat.yml)

## Задание 2

Создал index pattern `logstash-*` с time field `@timestamp` в Kibana через Stack Management → Index Patterns.

Паттерн сразу подхватил индекс `logstash-2026.02.09` и определил 127 полей — метаданные Docker-контейнеров, информация от Filebeat и поля из самих логов.

В Discover видны логи от всех контейнеров стека. Можно фильтровать по имени контейнера, уровню логирования, искать по тексту сообщений. Логи от dummy-приложения порождают записи в индексе `logstash-*` — JSON-сообщения парсятся через Logstash и попадают в Elasticsearch.

### Скриншоты

Создание index pattern:

![Index pattern form](screenshots/03a-index-pattern-form.png)

Index pattern создан (127 полей):

![Index pattern](screenshots/03-index-pattern-created.png)

Просмотр логов в Discover:

![Discover](screenshots/04-discover-logs.png)
