# ПР №14: мониторинг devops-vm

Prometheus, Grafana, Node Exporter, cAdvisor и отдельный `monitoring-demo`.
Проект разворачивается в `~/monitoring` на Ubuntu ARM64. Службы предыдущих работ не изменяются.

## Запуск на VM

Скопируйте `compose.yml`, `prometheus.yml`, `datasources.yml` в `~/monitoring`.
Требуются rootful Docker с `/var/lib/docker` и Compose >= 2.15.

```bash
cd ~/monitoring
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep -E ':(3000|9090|9100|18080)\b'
```

Все четыре интерфейса слушают только `127.0.0.1` VM. UFW менять не нужно.
cAdvisor привилегирован и видит ресурсы VM/Docker; конфигурация предназначена
только для выделенной учебной VM. Mount Docker socket `:ro` не ограничивает
операции Docker API до чтения.

## Доступ с Mac

Используется существующий SSH alias `devops`:

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops
```

Prometheus: http://127.0.0.1:9090/targets
Grafana: http://127.0.0.1:3000/

При первом развёртывании замените стандартный пароль Grafana. Пароль не хранится
в этом репозитории. Источник `prometheus-lab` создаётся автоматически из
`datasources.yml`. Импортируйте `dashboard.json`: пять панелей, последние 15 минут,
обновление 15 секунд. История измерений в JSON не входит.

## Эксперименты

После минуты штатного сбора запустите нагрузку один раз:

```bash
sudo docker compose exec -T -d demo python -c '
import time
buf = bytearray(64 * 1024 * 1024)
for i in range(0, len(buf), 4096):
    buf[i] = 1
end = time.monotonic() + 120
while time.monotonic() < end:
    pass
'
sudo docker stats --no-stream monitoring-demo
```

После окончания подождите 1–2 минуты для обновления усреднённых метрик.
CPU контейнера измеряется относительно одного ядра, VM CPU усредняется по ядрам.

```bash
sudo docker compose stop node-exporter
# Через 30–45 секунд up{job="node"}=0; в Targets — connection refused.
sudo docker compose start node-exporter
# Дождитесь up=1 и новых измерений.
```

## Хранение и завершение

Том `devops-monitoring_prometheus-data` хранит временные ряды (retention 7 дней,
1 ГБ блоков), `devops-monitoring_grafana-data` — базу Grafana, пароль и дашборды.
Проверка сохранности: `sudo docker compose down`, затем `sudo docker compose up -d`.
Дашборд, пароль и прежние измерения должны сохраниться. `down -v` удалит тома —
его до защиты не выполнять.

После работы выполните `sudo docker compose down` и закройте туннель Ctrl+C.
Для защиты снова запустите стек и туннель. Не применяйте `docker system prune`.

## Проверено 12.12.2026

Ubuntu 24.04 ARM64, 2 vCPU, 2 ГиБ RAM, Docker 29.10.0, Compose 5.8.0.
Все три targets UP, cAdvisor видит Docker-контейнеры по именам.
Grafana: пять панелей, datasource `prometheus-lab`, refresh 15s.

| Метрика | До | Под нагрузкой | После |
|---|---:|---:|---:|
| VM CPU, % | 9.97 | 29.34 | 7.49 |
| VM RAM, % | 42.44 | 53.69 | 51.04 |
| Demo CPU, % одного ядра | 0.00 | 49.97 | 0.00 |
| Demo RAM, МиБ | 5.45 | 72.73 | 5.71 |

CPU demo: 0 → ~50 → 0%. RAM demo: ~5 → ~73 → ~6 МиБ.
RAM всей VM после опыта не вернулась к исходной: на неё также влияет Grafana и кэши;
выделенные demo 64 МиБ освобождены. `docker stats` под нагрузкой: 49,97% CPU, 72,73 МиБ / 128 МиБ.

Отказ Node Exporter подтверждён: `up{job="node"}=0`, Targets сообщает
`connection refused`; `cadvisor` и `prometheus` остались UP, `/health` приложения — ok.
После `start node-exporter` все targets снова UP.
После `down` / `up -d` проверены прежний пароль Grafana, пять панелей и точное
совпадение 63 исторических точек `up` в фиксированном интервале (3 ряда).
Классический JSON экспортирован через интерфейс Grafana; локальный `id` обнулён
для переносимости. Экспорт не содержит исторические данные и пароль.

В конце занятия стек остановлен командой `down`, тома сохранены для защиты.
На новой VM импорт JSON создаёт только дашборд; историю он не восстанавливает.
