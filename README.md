[![CI · lab-6](https://github.com/alx-an/docker-lab2/actions/workflows/ci.yml/badge.svg?branch=lab-6)](https://github.com/alx-an/docker-lab2/actions/workflows/ci.yml?query=branch%3Alab-6)

# Лабораторная работа № 6 – Kubernetes на двух машинах и CI/CD

**Тема работы** – автоматическая сборка образа и выкатка в кластер.

**Дисциплина** – «Контейнеризация и оркестрация приложений», Университет ИТМО.

**Студент** – Андреев Александр · **ИСУ** 464998 · **Группа** К3320.

[Отчет в PDF](solutions/reports/lab-6/ЛР6_Андреев_АА_464998.pdf) · [Исходники LaTeX](solutions/reports/lab-6/) · [Сборка версии 3.1](https://github.com/alx-an/docker-lab2/actions/runs/49811814070) · [Проверка бонусного задания](https://github.com/alx-an/docker-lab2/actions/runs/49822392950)

Персональный ассистент на FastAPI сохраняет заметки в PostgreSQL 15 и кеширует погоду в Redis 7 на 120 секунд. Четыре реплики приложения используют общие сервисы базы данных и кеша. Через порт `30098` можно обратиться к любому из двух узлов.

## Файлы проекта

| Путь | Назначение |
| --- | --- |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Проверка Python, сборка и публикация образа в GHCR |
| [`solutions/assist-py/app/`](solutions/assist-py/app/) | Маршруты FastAPI, модель заметки и работа с БД |
| [`Dockerfile`](solutions/assist-py/Dockerfile) и [`requirements.txt`](solutions/assist-py/requirements.txt) | Сборка приложения с Python 3.11 и Uvicorn |
| [`solutions/assist-py/k8s/`](solutions/assist-py/k8s/) | Deployment и Service трех компонентов, ConfigMap, PVC и Ingress |
| [`solutions/assist-py/app-secret.example.yaml`](solutions/assist-py/app-secret.example.yaml) | Образец для локального Secret |
| [`solutions/reports/lab-6/`](solutions/reports/lab-6/) | PDF, `main.tex`, `Paper.tex`, `gost.sty` и снимки экрана |

## CI/CD и кластер

Работа выполнена самостоятельно на двух ВМ Oracle VirtualBox с Ubuntu 24.04.4 LTS и k3s v1.37.3+k3s1. Обе машины подключены к одной сети Wi-Fi в режиме «Сетевой мост» (Bridged Adapter).

```text
             Wi-Fi / Bridged Adapter
          ┌────────────┴────────────┐
   andreev-master              andreev-worker
   192.168.1.237               192.168.1.142
   k3s server   <── TCP 6443 ── k3s agent
   role=db                     role=app
   PostgreSQL                  Redis
   FastAPI × 1                 FastAPI × 3
          └───── NodePort 30098 ────┘
```

Схема показывает [финальное состояние](solutions/reports/lab-6/figures/14.png). При первом запуске на каждом узле находилось [по две реплики](solutions/reports/lab-6/figures/05.png). Для FastAPI задано `topologySpreadConstraints` по `kubernetes.io/hostname` с `maxSkew: 1` и `DoNotSchedule`. Ограничение действует при размещении новых подов. После удаления старых реплик уже запущенные поды остаются на своих узлах.

PostgreSQL закреплен на Master по `nodeSelector: role=db`. Том `andreev-postgres-pvc` объемом 1 GiB использует класс `local-path` и режим `ReadWriteOnce`. Файлы БД хранятся на диске Master. На Worker копии этого каталога нет.

### Проверка и публикация образа

При отправке изменений в `lab-6` или `main` запускается [ci.yml](.github/workflows/ci.yml). Задача `test` устанавливает зависимости и выполняет `python -m compileall app`. После успешной проверки `build-and-push` собирает образ для `linux/amd64` и `linux/arm64` и публикует его с тегами `sha-<короткий SHA>` и `latest`. Обновление Deployment выполняется вручную через kubectl.

| Коммит | Результат | GitHub Actions |
| --- | --- | --- |
| [565fe53](https://github.com/alx-an/docker-lab2/commit/565fe53) | Версия 3.0, тег `sha-565fe53` | [Запуск 1](https://github.com/alx-an/docker-lab2/actions/runs/49805511822) |
| [5660b1f](https://github.com/alx-an/docker-lab2/commit/5660b1f) | Версия 3.1, тег `sha-5660b1f` | [Запуск 2](https://github.com/alx-an/docker-lab2/actions/runs/49811814070) |
| [57d961a](https://github.com/alx-an/docker-lab2/commit/57d961a) | Тег `sha-5660b1f` закреплен в Deployment | [Запуск 3](https://github.com/alx-an/docker-lab2/actions/runs/49822392950) |

Проверить публичную загрузку образа можно командой `docker pull ghcr.io/alx-an/docker-lab2:sha-5660b1f`. Новые сборки меняют `latest`. В манифесте остается тег проверенного коммита, по которому можно повторить развертывание.

### Развертывание

Команды рассчитаны на Bash, Git, curl и Python 3. Нужен кластер k3s с двумя узлами в состоянии Ready и классом хранилища `local-path` по умолчанию. На Master должен быть настроен kubectl с доступом к этому кластеру. Для другой сети замените имена и адреса узлов на свои.

```bash
git clone --branch lab-6 --single-branch https://github.com/alx-an/docker-lab2.git
cd docker-lab2/solutions/assist-py
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
kubectl label node andreev-master role=db --overwrite
kubectl label node andreev-worker role=app --overwrite
kubectl get nodes -L role
```

Параметры передаются через [ConfigMap](solutions/assist-py/k8s/app-configmap.yaml) и локальный Secret `andreev-app-secret`.

| Переменные | Значение и назначение |
| --- | --- |
| `APP_OWNER`, `APP_PORT` | Владелец `andreev`, порт FastAPI `8098` |
| `POSTGRES_HOST`, `POSTGRES_PORT` | `andreev-postgres:5528` перенаправляет запросы на порт контейнера `5432` |
| `POSTGRES_DB`, `POSTGRES_USER` | База `andreev98`, пользователь `user_98` |
| `REDIS_URL`, `CACHE_TTL` | `redis://andreev-redis:6468/0`, порт контейнера `6379`, срок хранения 120 с |
| `POSTGRES_PASSWORD`, `APP_SECRET` | Пароль БД и ключ приложения задаются локально |

При первом запуске создайте файл из образца. В редакторе замените обе заглушки своими учебными значениями из латинских букв и цифр. Для существующего тома укажите пароль, с которым инициализировали PostgreSQL. Локальный файл исключен из Git.

```bash
if [ ! -e k8s/app-secret.yaml ]; then
  install -m 600 app-secret.example.yaml k8s/app-secret.yaml
  nano k8s/app-secret.yaml
fi
kubectl apply -f k8s/app-configmap.yaml -f k8s/app-secret.yaml
kubectl apply -f k8s/postgres-pvc.yaml -f k8s/postgres-service.yaml -f k8s/postgres-deployment.yaml
kubectl apply -f k8s/redis-service.yaml -f k8s/redis-deployment.yaml
kubectl rollout status deployment/andreev-postgres
kubectl rollout status deployment/andreev-redis
kubectl apply -f k8s/
kubectl rollout status deployment/andreev-app
kubectl get pods -o wide
kubectl get svc,pvc
```

Для проверки через NodePort контроллер Ingress не требуется. В колонке NODE должны присутствовать оба узла, у PVC – статус `Bound`, у сервиса `andreev-app` – `8098:30098/TCP`.

### Проверка приложения

Выполняйте следующие команды в одной оболочке из каталога `solutions/assist-py/`.

```bash
master=http://192.168.1.237:30098
worker=http://192.168.1.142:30098
curl -fsS "$master/"
curl -fsS "$worker/"
curl -fsS "$master/health"
kubectl get configmap andreev-app-config -o jsonpath='{.data.APP_OWNER}{"\n"}'
for i in $(seq 1 10); do
  curl -fsS "$worker/" | python3 -c 'import json,sys; print(json.load(sys.stdin)["hostname"])'
done
```

В текущей версии `GET /` возвращает `3.1`, приветствие владельца и имя пода. Для `/health` ожидаются `healthy`, `database = connected` и `redis = true`. В серии запросов встречаются разные имена подов.

```bash
curl -fsS "$master/weather/Moscow"
curl -fsS "$worker/weather/Moscow"
curl -fsS -X POST "$master/notes" -H 'Content-Type: application/json' \
  -d '{"text":"ЛР6: кластер из двух узлов"}'
curl -fsS "$worker/notes"
```

При пустом кеше первый ответ содержит `"source":"api"`, повторный в течение 120 секунд – `"source":"cache"`. Если запись уже есть, дождитесь истечения срока хранения. В списке заметок через Worker должна появиться запись, созданная через Master.

### Rolling Update и откат

В текущем манифесте уже указана версия 3.1. Чтобы повторить опыт в учебном кластере, сначала верните исходную сборку 3.0 и дождитесь готовности подов.

```bash
image=ghcr.io/alx-an/docker-lab2
kubectl set image deployment/andreev-app fastapi="$image:sha-565fe53"
kubectl rollout status deployment/andreev-app
curl -fsS "$master/"
```

После изменения `version` в `app/main.py` и успешного запуска CI используйте тег нужной сборки. Для перехода на 3.1 в работе применялся следующий набор команд.

```bash
kubectl set image deployment/andreev-app fastapi="$image:sha-5660b1f"
kubectl rollout status deployment/andreev-app
kubectl get pods -o wide
curl -fsS "$master/"
```

Для возврата к предыдущей ревизии проверьте историю и выполните откат. В этой последовательности приложение снова вернет версию 3.0.

```bash
kubectl rollout history deployment/andreev-app
kubectl rollout undo deployment/andreev-app
kubectl rollout status deployment/andreev-app
curl -fsS "$master/"
```

### Бонусное задание

В [отдельном коммите 57d961a](https://github.com/alx-an/docker-lab2/commit/57d961affbbf74bd7f8aaf5c38208b40b28d4cae) изменен тег в [app-deployment.yaml](solutions/assist-py/k8s/app-deployment.yaml). После отката примените манифесты повторно, чтобы восстановить версию из Git.

```bash
kubectl apply -f k8s/
kubectl rollout status deployment/andreev-app
grep 'image:' k8s/app-deployment.yaml
kubectl get deployment andreev-app -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
curl -fsS "$master/"
```

В [результате проверки](solutions/reports/lab-6/figures/11.png) в Git и Deployment указан один образ `ghcr.io/alx-an/docker-lab2:sha-5660b1f`. Ответ приложения содержит версию 3.1.

### Остановка и восстановление Worker

В учебном кластере на Worker выполнена команда `sudo systemctl stop k3s-agent`. При проверке на Master командами `kubectl get nodes -o wide` и `kubectl get pods -o wide` узел Worker перешел в [NotReady](solutions/reports/lab-6/figures/12.png). Его поды еще отображались как Running. Это последнее известное состояние. Перенос подов на Master за время наблюдения не зафиксирован.

После `sudo systemctl start k3s-agent` на Worker оба узла [вернулись в Ready](solutions/reports/lab-6/figures/13.png). Имена подов и их распределение сохранились.

## Сборка отчета

В каталоге [`solutions/reports/lab-6/`](solutions/reports/lab-6/) находятся исходники на основе [комплекта курса](https://github.com/itmo-faculty-applied-informatics/course-cont-orch-app/blob/main/materials/report-format.md). Для воспроизведения оформления с Times New Roman и Consolas выполните `xelatex -no-shell-escape -halt-on-error main.tex` дважды или `tectonic main.tex` при установленных шрифтах. При сборке pdfLaTeX используются стандартные шрифты TeX с кириллицей.

## Источник и авторство

Исходный проект – [FilBTi/assist-py](https://github.com/FilBTi/assist-py), автор исходного коммита [a5af30e](https://github.com/FilBTi/assist-py/commit/a5af30e52388b3ab36db5dfde939ce3eef0c3df4) – **fil**. История Git сохранена. Доработки приложения, манифесты, настройку CI и отчет по ЛР6 выполнил Андреев Александр. В исходном репозитории отдельная лицензия не указана. Новая лицензия на исходный код не устанавливается.

## Предыдущие лабораторные работы

[ЛР2](https://github.com/alx-an/docker-lab2/tree/lab-2) · [ЛР3](https://github.com/alx-an/docker-lab2/tree/lab-3) · [ЛР4](https://github.com/alx-an/docker-lab2/tree/lab-4) · [ЛР5](https://github.com/alx-an/docker-lab2/tree/lab-5)

<details>
<summary>Описание и команды для ЛР3–ЛР5 из соответствующих веток</summary>

### Лабораторная работа № 3 – персистентность и изоляция

Приложение FastAPI сохраняет заметки в PostgreSQL 15. Данные БД находятся
в томе `andreev-pgdata`, конфигурация подключается через Bind Mount,
контейнеры взаимодействуют в сети `andreev-backend`.

### Структура

- `solutions/assist-py/app/` – приложение, подключение к БД, модель и CRUD.
- `solutions/assist-py/requirements.txt` – зависимости, включая SQLAlchemy и psycopg2-binary.
- `solutions/assist-py/Dockerfile` – сборка ЛР3, порт 8098.
- `solutions/assist-py/config/app.conf` – конфигурация без паролей.
- `solutions/reports/lab-3/` – [DOCX](solutions/reports/lab-3/ЛР3_Андреев_АА_464998.docx) и [PDF](solutions/reports/lab-3/ЛР3_Андреев_АА_464998.pdf).

`Dockerfile.optimized` и `Dockerfile.optimized.v2` сохранены как варианты ЛР2
с портом 5528. Для ЛР3 используется обычный `Dockerfile`.
Предыдущая работа находится в [ветке lab-2](https://github.com/alx-an/docker-lab2/tree/lab-2).

### Подготовка

Команды рассчитаны на Bash в Ubuntu с Docker Engine, curl и Python 3.
Выполняйте этапы последовательно в одной оболочке из каталога приложения.
Перед первым запуском имена контейнеров и порты 5528 и 8098 должны быть свободны.

```bash
git clone --branch lab-3 https://github.com/alx-an/docker-lab2.git
cd docker-lab2/solutions/assist-py
docker build -t andreev-assistant:v3 .

read -rsp 'Учебный пароль PostgreSQL: ' POSTGRES_PASSWORD
printf '\n'
read -rsp 'Учебный APP_SECRET: ' APP_SECRET
printf '\n'
export POSTGRES_PASSWORD APP_SECRET
: "${POSTGRES_PASSWORD:?Нужен непустой пароль}"
: "${APP_SECRET:?Нужен непустой ключ}"
DB_PASSWORD_URL=$(python3 -c 'import os, urllib.parse; print(urllib.parse.quote(os.environ["POSTGRES_PASSWORD"], safe=""))')
export DATABASE_URL="postgresql://user_98:${DB_PASSWORD_URL}@host.docker.internal:5528/andreev98"
```

Для существующего тома вводится пароль, с которым база была инициализирована.
Переменные `POSTGRES_*` создают пользователя и БД только в пустом каталоге данных;
смена переменной не меняет пароль в уже созданной базе.

### Хранение данных

### 1. Именованный том и PostgreSQL

```bash
docker volume create andreev-pgdata
docker volume ls --filter 'name=andreev-pgdata'
docker volume inspect andreev-pgdata
docker run -d --name andreev-postgres \
  -e POSTGRES_USER=user_98 -e POSTGRES_PASSWORD \
  -e POSTGRES_DB=andreev98 \
  -v andreev-pgdata:/var/lib/postgresql/data \
  -p 5528:5432 postgres:15
until docker exec andreev-postgres pg_isready -U user_98 -d andreev98; do
  sleep 1
done
docker run -d --name andreev-assistant \
  -p 8098:8098 -e APP_OWNER=andreev -e APP_SECRET \
  --add-host=host.docker.internal:host-gateway \
  -e DATABASE_URL andreev-assistant:v3
until curl -fsS http://localhost:8098/health; do sleep 1; done
curl -fsS http://localhost:8098/
curl -fsS http://localhost:8098/health
curl -fsS -X POST http://localhost:8098/notes \
  -H 'Content-Type: application/json' \
  -d '{"text":"ЛР3: данные в БД"}'
curl -fsS http://localhost:8098/notes
docker exec andreev-postgres psql -U user_98 -d andreev98 \
  -c 'SELECT id, owner, text FROM notes;'
```

`database.py` создает подключение и сессии SQLAlchemy, `models.py` описывает
таблицу `notes`, `crud.py` выполняет операции с данными. `GET /notes` выбирает
записи владельца `andreev`. `/health` возвращает статус API без запроса к БД:
работу базы подтверждают создание и чтение заметок и SQL-запрос.

### 2. Сохранность при пересоздании приложения

```bash
curl -fsS http://localhost:8098/notes
docker stop andreev-assistant
docker rm andreev-assistant
docker run -d --name andreev-assistant \
  -p 8098:8098 -e APP_OWNER=andreev -e APP_SECRET \
  --add-host=host.docker.internal:host-gateway \
  -e DATABASE_URL andreev-assistant:v3
until curl -fsS http://localhost:8098/health; do sleep 1; done
curl -fsS http://localhost:8098/notes | python3 -m json.tool
```

Прежняя заметка остается доступной. PostgreSQL и его том на этом этапе
не удаляются. Именованный том не удаляется вместе с контейнером.

### 3. Bind Mount для конфигурации

В репозитории сохранено конечное значение `maintenance_mode=true`.
Для повторения опыта от исходного состояния:

```bash
sed -i 's/^maintenance_mode=.*/maintenance_mode=false/' config/app.conf
docker stop andreev-assistant
docker rm andreev-assistant
docker run -d --name andreev-assistant-config \
  -p 8098:8098 -e APP_OWNER=andreev -e APP_SECRET \
  --add-host=host.docker.internal:host-gateway \
  -e DATABASE_URL \
  -v "$(pwd)/config:/app/config:ro" andreev-assistant:v3
docker exec -it andreev-assistant-config sh
```

В оболочке контейнера:

```sh
cat /app/config/app.conf
exit
```

Снова на хосте:

```bash
sed -i 's/^maintenance_mode=false/maintenance_mode=true/' config/app.conf
docker restart andreev-assistant-config
docker exec andreev-assistant-config cat /app/config/app.conf
```

`$(pwd)/config` – каталог Ubuntu, `/app/config` – путь в контейнере,
`ro` – доступ только для чтения из контейнера. Изменение видно без пересборки
образа. Опыт проверяет монтирование файла; логика режима обслуживания
в API не реализована. Volume управляется Docker, Bind Mount связан с путем хоста.

### 4. Пользовательская сеть

```bash
docker network create andreev-backend
docker stop andreev-postgres andreev-assistant-config
docker rm andreev-postgres andreev-assistant-config
docker run -d --name andreev-postgres --network andreev-backend \
  -e POSTGRES_USER=user_98 -e POSTGRES_PASSWORD \
  -e POSTGRES_DB=andreev98 \
  -v andreev-pgdata:/var/lib/postgresql/data postgres:15
until docker exec andreev-postgres pg_isready -U user_98 -d andreev98; do
  sleep 1
done
export DATABASE_URL="postgresql://user_98:${DB_PASSWORD_URL}@andreev-postgres:5432/andreev98"
docker run -d --name andreev-assistant --network andreev-backend \
  -p 8098:8098 -e APP_OWNER=andreev -e APP_SECRET -e DATABASE_URL \
  -v "$(pwd)/config:/app/config:ro" andreev-assistant:v3
until curl -fsS http://localhost:8098/health; do sleep 1; done
curl -fsS http://localhost:8098/notes
curl -fsS -X POST http://localhost:8098/notes \
  -H 'Content-Type: application/json' \
  -d '{"text":"ЛР3: сеть работает!"}'
curl -fsS http://localhost:8098/notes
docker run --rm alpine:3.18 ping -c 2 andreev-postgres
docker run --rm --network andreev-backend \
  alpine:3.18 ping -c 2 andreev-postgres
docker network inspect andreev-backend \
  --format '{{range .Containers}}{{.Name}} {{end}}'
```

Первый `ping` ожидаемо завершается ошибкой `bad address`; второй получает ответы.
Это проверка разрешения имени и связи внутри сети, а не доказательство абсолютной
недоступности БД извне. В общей сети имя `andreev-postgres` разрешает Docker DNS.
PostgreSQL использует прежний том и больше не публикует порт на хосте.

При однократном прохождении на пустой базе результат – две заметки. Повторные
POST добавляют записи, поэтому `count` может быть больше двух.

### 5. Итоговая проверка

```bash
date '+%d.%m.%Y %H:%M:%S'
printf '%s@%s\n' "$(whoami)" "$(hostname)"
docker ps --filter 'name=andreev-' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker volume ls --filter 'name=andreev-'
docker network ls --filter 'name=andreev-'
```

В практической работе 03.11.2026 в 20:01:11 зафиксированы два работающих
контейнера, том `andreev-pgdata` (`local`) и сеть `andreev-backend` (`bridge`,
область `local`). Порт приложения – `8098→8098/tcp`, PostgreSQL – внутренний
`5432/tcp` без публикации. Семь исходных скриншотов включены в отчет.

### Источник и авторство

Исходное приложение: [FilBTi/assist-py](https://github.com/FilBTi/assist-py),
коммит [`a5af30e`](https://github.com/FilBTi/assist-py/commit/a5af30e52388b3ab36db5dfde939ce3eef0c3df4).
Автор исходного коммита – **fil**; история Git сохранена.
В ЛР3 приложение и зависимости дополнены поддержкой PostgreSQL.
Конфигурация Docker и описание лабораторной подготовлены Андреевым Александром.

В исходном репозитории отдельная лицензия не указана.
Этот fork не устанавливает новую лицензию на исходный код.

### Docker Compose (ЛР4)

В лабораторной работе №4 приложение FastAPI, PostgreSQL 15 и Redis 7
объединены в Docker Compose.

### Сервисы

- `app` – FastAPI, порт 8098.
- `db` – PostgreSQL 15, внешний порт 5528.
- `redis` – Redis 7, внешний порт 6468.

PostgreSQL использует существующий том `andreev-pgdata` из ЛР3.
Приложение запускается после проверки готовности PostgreSQL и Redis.

### Запуск

Команды выполняются из каталога `solutions/assist-py/`.

Перед запуском необходимо создать `.env` по образцу `.env.example`
и указать действительные учетные данные PostgreSQL.

```bash
docker compose up -d --build
docker compose ps
```

Проверка приложения:

```bash
curl http://localhost:8098/health
curl http://localhost:8098/notes
curl http://localhost:8098/weather/Moscow
curl http://localhost:8098/cache/stats
```

### Redis-кэширование

Результаты запросов погоды сохраняются в Redis на 120 секунд.
Повторный запрос получает данные из кэша без обращения к погодному API.
Ключи имеют формат `weather:andreev:<city>`.

### Масштабирование

Для запуска трех экземпляров приложения используется отдельная
конфигурация `docker-compose.scale.yml`.

```bash
docker compose down
docker compose -f docker-compose.scale.yml up -d --build --scale app=3
docker compose -f docker-compose.scale.yml ps
```

Каждый экземпляр получает отдельный внешний порт и использует общие
PostgreSQL и Redis.

Возврат к обычной конфигурации:

```bash
docker compose -f docker-compose.scale.yml down
docker compose up -d
```

Именованный том PostgreSQL при обычной остановке Compose сохраняется.

### Kubernetes (ЛР5)

Приложение FastAPI, PostgreSQL 15 и Redis 7 развернуты
в локальном кластере Kubernetes с помощью Minikube.

### Подготовка кластера и образа

    cd solutions/assist-py
    minikube start -p andreev-lab5 --driver=docker --cpus=2 --memory=4096
    docker build -t andreev-assistant:lab5 .
    minikube -p andreev-lab5 image load andreev-assistant:lab5

### Развертывание

Перед запуском необходимо создать app-secret.yaml на основе
app-secret.example.yaml и указать свои учетные данные.

    cp k8s/app-secret.example.yaml k8s/app-secret.yaml
    chmod 600 k8s/app-secret.yaml
    nano k8s/app-secret.yaml

Применение манифестов:

    kubectl --context andreev-lab5 apply -f k8s/app-configmap.yaml -f k8s/app-secret.yaml
    kubectl --context andreev-lab5 apply -f k8s/postgres-pvc.yaml -f k8s/postgres-service.yaml -f k8s/postgres-deployment.yaml
    kubectl --context andreev-lab5 apply -f k8s/redis-service.yaml -f k8s/redis-deployment.yaml
    kubectl --context andreev-lab5 rollout status deployment/andreev-postgres
    kubectl --context andreev-lab5 rollout status deployment/andreev-redis
    kubectl --context andreev-lab5 apply -f k8s/app-deployment.yaml -f k8s/app-service.yaml
    kubectl --context andreev-lab5 rollout status deployment/andreev-app

PostgreSQL использует отдельный PersistentVolumeClaim объемом 1 Gi.
Внутренние сервисы PostgreSQL и Redis доступны на портах 5528 и 6468.
Приложение использует порт 8098 и Service типа NodePort.

### Проверка

    kubectl --context andreev-lab5 get all
    kubectl --context andreev-lab5 get pvc
    kubectl --context andreev-lab5 logs deployment/andreev-app
    URL=$(minikube -p andreev-lab5 service andreev-app --url)
    curl "$URL/"
    curl "$URL/health"
    curl "$URL/weather/Moscow"
    curl "$URL/weather/Moscow"
    curl "$URL/cache/stats"
    curl -X POST "$URL/notes" -H 'Content-Type: application/json' -d '{"text":"ЛР5: Kubernetes работает!"}'
    curl "$URL/notes"

Эндпоинт /health проверяет подключения к PostgreSQL и Redis.
Ответы приложения содержат имя пода и серверное время.
Результаты запросов погоды кэшируются на 120 секунд.

### Readiness и Liveness

Readiness Probe проверяет готовность приложения принимать запросы.
Liveness Probe проверяет его работоспособность и при повторных
неудачных проверках приводит к перезапуску контейнера.
Обе пробы используют эндпоинт /health.

### Ingress

    minikube -p andreev-lab5 addons enable ingress
    kubectl --context andreev-lab5 apply -f k8s/app-ingress.yaml
    minikube -p andreev-lab5 ip

Для доступа по имени andreev.local необходимо сопоставить
IP-адрес Minikube с этим именем в файле /etc/hosts.

    curl http://andreev.local/
    curl http://andreev.local/health

</details>
