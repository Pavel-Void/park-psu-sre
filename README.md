# Park PSU — приложение и SRE-стенд

Park PSU — учебный веб-сервис бронирования парковочных мест на территории ПГНИУ. В рамках курса SRE проект дополнен контейнеризацией, развёртыванием в Kubernetes, мониторингом, алертингом и сценариями обновления приложения.

Пользователь может посмотреть парковки и свободные места, забронировать место на выбранное время, отменить бронь и увидеть историю. Запланированные бронирования активируются, а завершённые освобождаются фоновым обработчиком.

## Что сделано в рамках SRE

- Упакованы frontend и backend в Docker-образы; подготовлены Docker Compose и манифесты Kubernetes.
- Настроен сбор метрик приложения и PostgreSQL с помощью Micrometer, vmagent и VictoriaMetrics; созданы дашборды Grafana по методологиям RED и USE.
- Добавлены синтетический пробер, учебные показатели SLI/SLO и визуализация бюджета ошибок.
- Настроены сбор логов в VictoriaLogs и правила оповещений через vmalert и Alertmanager.
- Реализованы Rolling Update, Blue/Green, Canary, A/B и Shadow с Kubernetes Gateway API и Envoy Gateway.

![Дашборд приложения в Grafana](screenshot/RED.png)

## Стек

| Область | Технологии |
| --- | --- |
| Backend | Java 21, Spring Boot, Spring Security, JPA, Liquibase, Micrometer |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Данные | PostgreSQL, HikariCP |
| Инфраструктура | Docker, Docker Compose, Kubernetes, Minikube, Helm, Envoy Gateway |
| Наблюдаемость | VictoriaMetrics, VictoriaLogs, Grafana, vmalert, Alertmanager, PostgreSQL Exporter |
| CI | GitHub Actions |

## Архитектура

```mermaid
flowchart LR
    User[Пользователь] --> Frontend[Next.js]
    Frontend --> Backend[Spring Boot API]
    Backend --> PostgreSQL[(PostgreSQL)]
    Backend --> Metrics[Метрики Actuator]
    PostgreSQL --> Exporter[PostgreSQL Exporter]
    Prober[Синтетический пробер] --> Backend
    Metrics --> Agent[vmagent]
    Exporter --> Agent
    Prober --> Agent
    Agent --> VM[(VictoriaMetrics)]
    VM --> Grafana[Grafana]
```

На Kubernetes-стенде Grafana также подключена к VictoriaLogs для просмотра логов. Отдельный стенд в `strategies/` использует Envoy Gateway для маршрутизации между версиями backend.

## Быстрый запуск: Docker Compose

Потребуются Docker и Docker Compose. Из корня репозитория выполните:

```bash
docker compose up --build
```

После запуска доступны:

| Сервис | Адрес |
| --- | --- |
| Веб-интерфейс | [localhost:3000](http://localhost:3000) |
| Проверка backend и БД | [localhost:8080/actuator/health](http://localhost:8080/actuator/health) |
| Метрики приложения | [localhost:8080/actuator/prometheus](http://localhost:8080/actuator/prometheus) |
| PostgreSQL | `localhost:5432` |

Для работы с парковками зарегистрируйтесь в интерфейсе. Большинство `/api/**` требует авторизации; запрос без токена может вернуть `403`.

Остановить контейнеры можно командой `docker compose down`. Данные PostgreSQL сохраняются в Docker volume. Если порты или фиксированные имена контейнеров уже заняты другим запуском, сначала остановите конфликтующий стенд либо измените настройки Compose.

Конфигурация содержит значения для локальной демонстрации. Для доступного извне окружения необходимы отдельные секреты и безопасная конфигурация сервисов.

## Kubernetes и мониторинг

Основной стенд описан в [`k8s/`](k8s/). Для запуска нужны Minikube, `kubectl`, Helm и собранные образы `sre-backend:latest` и `sre-frontend:latest`, доступные внутри кластера. В манифестах указаны именно эти имена образов.

Пример подготовки образов из корня проекта:

```powershell
minikube start
docker build -t sre-backend:latest ./Backend
docker build -t sre-frontend:latest ./Frontend
minikube image load sre-backend:latest
minikube image load sre-frontend:latest
```

Далее нужно установить VictoriaMetrics и vmagent и применить манифесты приложения. Последовательность команд и варианты настройки Grafana приведены в [отчёте №7](Отчёт_7.md). После развёртывания скрипт `start-port-forward.ps1` открывает локальные порты сервисов; Grafana доступна на [localhost:3001](http://localhost:3001).

Скрипты `simulate_slo_traffic.js` и `trigger_alerts.js` предназначены для демонстрации нагрузки и алертов на подготовленном стенде.

### Стратегии развёртывания

В [`strategies/`](strategies/) находятся отдельные манифесты версий приложения и маршрутов Gateway API. Для стенда нужны установленный Envoy Gateway, Gateway API, Prometheus Operator и образы `sre-backend:v1` / `sre-backend:v2` в Minikube. Подготовка стенда и демонстрации описаны в [отчёте №8](Отчёт_8.md), распределение трафика 90/10 — в [отчёте №9](Отчёт_9.md).

## Структура репозитория

```text
Backend/       Spring Boot API и миграции PostgreSQL
Frontend/      интерфейс Next.js
k8s/           манифесты приложения и подсистемы наблюдаемости
strategies/    манифесты стратегий развёртывания и Gateway API
scripts/       скрипты подготовки и демонстрации стратегий
logs/          примеры результатов прогонов
screenshot/    скриншоты дашбордов и алертов
```

Подробное описание SLI/SLO и бюджета ошибок находится в [отчёте №5](Отчёт_5.md), настройки дашбордов — в [отчёте №7](Отчёт_7.md). JSON-модели дашбордов также доступны в [`app_dashboard.json`](app_dashboard.json) и [`postgres_dashboard.json`](postgres_dashboard.json).

## CI

Workflow [GitHub Actions](.github/workflows/ci.yml) проверяет сборку backend и frontend и сборку Docker-образов. На текущий момент сборка backend в workflow выполняется с пропуском тестов.
