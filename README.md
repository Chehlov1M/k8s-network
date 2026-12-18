# Домашнее задание: Сетевое взаимодействие в Kubernetes

Настройка доступа к приложениям в Kubernetes: внутри кластера через Service
(ClusterIP, NodePort) и снаружи через Ingress.

Окружение:

- Kubernetes: MicroK8S v1.35.6
- ОС: Ubuntu 26.04.1 LTS
- Нода: `misha` (IP `192.168.0.16`)

## Задание 1. Service: ClusterIP и NodePort

### 1.1. Deployment (nginx + multitool)

Deployment `multi-container-app`: 3 реплики, два контейнера в поде:

- `nginx` — порт 80
- `multitool` (`wbitt/network-multitool`) — порт 8080 (`HTTP_PORT=8080`)

Манифест: [`manifests/deployment-multi-container.yaml`](deployment-multi-container.yaml)

```bash
microk8s kubectl apply -f manifests/deployment-multi-container.yaml
```

Поды после запуска:

![Поды Deployment](pods.png)

### 1.2. Service типа ClusterIP

Service `multi-container-svc` с двумя портами:

- порт 9001 → nginx (targetPort 80)
- порт 9002 → multitool (targetPort 8080)

Манифест: [`manifests/service-clusterip.yaml`](service-clusterip.yaml)

```bash
microk8s kubectl apply -f manifests/service-clusterip.yaml
microk8s kubectl get svc
```

![Список сервисов](svc.png)

### 1.3. Проверка доступа изнутри кластера

```bash
microk8s kubectl run test-pod --image=wbitt/network-multitool --rm -it -- sh
curl multi-container-svc:9001   # ответ nginx
curl multi-container-svc:9002   # ответ multitool
```

Результат: nginx вернул страницу «Welcome to nginx!», multitool — свою страницу
с именем пода `multi-container-app-55997fc66d-tvxjq`.

![ClusterIP: curl 9001 и 9002](clusterip_curl.png)

### 1.4. Service типа NodePort

Service `multi-container-nodeport` открывает nginx наружу на порту 30080.

Манифест: [`manifests/service-nodeport.yaml`](service-nodeport.yaml)

```bash
microk8s kubectl apply -f manifests/service-nodeport.yaml
microk8s kubectl get nodes -o wide
```

### 1.5. Проверка доступа снаружи кластера

IP ноды — `192.168.0.16` (из `kubectl get nodes -o wide`).

```bash
curl http://192.168.0.16:30080
```

Результат: страница «Welcome to nginx!».

![NodePort: curl снаружи](nodeport_curl.png)

---

## Задание 2. Ingress

### 2.1. Deployments frontend и backend

- `frontend` — образ `nginx`, 2 реплики, порт 80
- `backend` — образ `wbitt/network-multitool`, 2 реплики, порт 8080

Манифесты:

- [`manifests/deployment-frontend.yaml`](manifests/deployment-frontend.yaml)
- [`manifests/deployment-backend.yaml`](manifests/deployment-backend.yaml)

```bash
microk8s kubectl apply -f manifests/deployment-frontend.yaml
microk8s kubectl apply -f manifests/deployment-backend.yaml
```

### 2.2. Services

- `frontend-svc` — порт 80 → targetPort 80
- `backend-svc` — порт 80 → targetPort 8080 (multitool внутри пода слушает 8080)

Манифесты:

- [`manifests/service-frontend.yaml`](manifests/service-frontend.yaml)
- [`manifests/service-backend.yaml`](manifests/service-backend.yaml)

![Сервисы и поды задания 2](screenshots/pods-task2.png)

### 2.3. Включение Ingress-контроллера

```bash
microk8s enable ingress
microk8s kubectl get pods -n ingress
```

### 2.4. Ingress-ресурс

Ingress `example-ingress`:

- `/` → `frontend-svc:80`
- `/api` → `backend-svc:80`

Аннотация `nginx.ingress.kubernetes.io/rewrite-target: /` убирает префикс
`/api`, поэтому запрос попадает на корень multitool.

Манифест: [`manifests/ingress.yaml`](manifests/ingress.yaml)

```bash
microk8s kubectl apply -f manifests/ingress.yaml
microk8s kubectl get ingress
```

![Ingress-ресурс](screenshots/ingress.png)

### 2.5. Проверка доступа

```bash
curl http://192.168.0.16/
curl http://192.168.0.16/api
```

Результат:

- `/` — страница «Welcome to nginx!» (frontend)
- `/api` — страница multitool (backend)

![Ingress: путь /](screenshots/ingress-root-curl.png)

![Ingress: путь /api](screenshots/ingress-api-curl.png)

---

## Вывод

Настроен доступ к приложениям в Kubernetes тремя способами:

1. **ClusterIP** — внутренний доступ к двум контейнерам одного пода через
   разные порты одного Service (9001 → nginx, 9002 → multitool).
2. **NodePort** — доступ к nginx снаружи кластера на порту 30080 ноды.
3. **Ingress** — маршрутизация внешнего HTTP-трафика по путям `/` и `/api`
   к разным приложениям.

## Список скриншотов

| Файл | Что на нём |
|------|------------|
| `pods.png` | поды задания 1 в статусе Running (2/2) |
| `svc.png` | сервисы: ClusterIP 9001/9002 и NodePort 30080 |
| `clusterip-curl.png` | curl из test-pod на 9001 и 9002 |
| `nodeport-curl.png` | curl снаружи на 192.168.0.16:30080 |
| `pods-task2.png` | поды frontend и backend |
| `ingress.png` | вывод `kubectl get ingress` |
| `ingress-root-curl.png` | ответ на curl `/` |
| `ingress-api-curl.png` | ответ на curl `/api` |
