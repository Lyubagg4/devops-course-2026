# monitoring

Конфигурация стека наблюдаемости практической работы №14 (дисциплина
«Инструменты девопс», РТУ МИРЭА): Prometheus, Grafana, Node Exporter,
cAdvisor и учебный контейнер нагрузки, развёрнутые средствами Docker
Compose на VM devops-vm.

## Файлы

| Файл              | Назначение                                                        |
| ----------------- | ----------------------------------------------------------------- |
| `compose.yml`     | описание пяти служб и двух именованных томов                       |
| `prometheus.yml`  | конфигурация сбор метрик (three jobs: prometheus, node, cadvisor)  |
| `datasources.yml` | provisioning источника данных Prometheus в Grafana (uid prometheus-lab) |
| `dashboard.json`  | экспортированный дашборд «DevOps VM» с пятью панелями             |

## Запуск

На VM (Ubuntu Server 24.04, Docker Engine + Compose V2) из каталога с
файлами:

```bash
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
curl --fail http://127.0.0.1:9090/-/ready
```

Все службы слушают только 127.0.0.1 VM (`network_mode: host`). Доступ с
хостовой системы — через SSH-туннель (порты 9090 Prometheus и 3000
Grafana):

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@<адрес-VM>
```

Первый вход в Grafana: admin / admin, при первом входе задаётся новый
пароль. Пароль, содержимое Docker volumes и метрики в Git не хранятся:
`dashboard.json` содержит только запросы и настройки визуализации.
