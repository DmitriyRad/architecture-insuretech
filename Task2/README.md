# Task 2 - Динамическое масштабирование контейнеров

## Состав решения

В директории создал следующие файлы:

- `deployment.yaml` - Deployment тестового приложения
- `service.yaml` - Service для доступа к приложению внутри кластера
- `hpa.yaml` - Horizontal Pod Autoscaler по утилизации памяти
- `locustfile.py` - сценарий нагрузки для Locust

## Комментарий по образу

В методичке используется образ `ghcr.io/yandex-practicum/scaletestapp`, но на macbook он запускаенся с ошибкой:

```text
no matching manifest for linux/arm64/v8 in the manifest list entries
```

Поэтому для локального запуска на Mac ARM я пересобрал образ:

1. клонировал официальный репозиторий `scaletestapp`;
2. собрал образ локально в окружении Minikube;
3. использовал локальный образ в `deployment.yaml`.

```bash
git clone https://github.com/Yandex-Practicum/scaletestapp.git
cd scaletestapp
eval $(minikube docker-env)
docker build -t insuretech-test-app:local .
```

После этого в `deployment.yaml` указал такой image:

```yaml
image: insuretech-test-app:local
imagePullPolicy: Never
```

## Подготовка окружения

Запуск Minikube:

```bash
minikube start
```

Включение `metrics-server`:

```bash
minikube addons enable metrics-server
kubectl get pods -n kube-system
```

Проверка, что `metrics-server` работает.

## Применение манифестов

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

## Проверка ресурсов

```bash
kubectl get deployment
kubectl get pods
kubectl get svc
kubectl get hpa
kubectl top pods
kubectl describe hpa insuretech-test-app-hpa
```

## Доступ к приложению

Чтобы открыть приложение локально:

```bash
kubectl port-forward svc/insuretech-test-app 8080:8080
```

Проверка:

```bash
curl http://localhost:8080/
curl http://localhost:8080/metrics
```

## Установка и запуск Locust

```bash
python3 -m ensurepip --upgrade
python3 -m pip install --upgrade pip # у меня не было pip
python3 -m pip install locust
```

Запуск из директории, где лежит `locustfile.py`:

```bash
python3 -m locust --host=http://localhost:8080
```

Web UI:
- `http://localhost:8089`

## Что делает Locust

Locust создаёт нагрузку на endpoint `GET /`, имитируя пользователей.  
Под нагрузкой приложение начинает потреблять больше памяти, а HPA анализирует метрики через `metrics-server` и
при превышении целевого значения масштабирует Deployment.

## Параметры HPA

Используются следующие параметры:

- `minReplicas: 1`
- `maxReplicas: 10`
- целевая утилизация памяти: `80%`

## Как увидеть, что новые pod-ы действительно создавались

Смотреть лучше не только на dashboard, но и на события Kubernetes.

### Мониторинг в реальном времени

```bash
kubectl get hpa -w
kubectl get pods -w
kubectl get deployment insuretech-test-app -w
```

### Подробная информация по HPA

```bash
kubectl describe hpa insuretech-test-app-hpa
```

### События Kubernetes

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Дополнительно

```bash
kubectl describe deployment insuretech-test-app
kubectl top pods
```

## Просмотр через Minikube Dashboard

```bash
minikube dashboard
```

В dashboard можно увидеть:
- количество pod-ов;
- изменение числа реплик Deployment;
- состояние HPA;
- загрузку ресурсов.

Скриншоты приложил в папке image
