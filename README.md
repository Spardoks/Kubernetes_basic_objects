# Домашнее задание к занятию «Базовые объекты K8S»

## Описание заданий

https://github.com/netology-code/kuber-homeworks/blob/main/1.2/1.2.md

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Pod с приложением и подключиться к нему со своего локального компьютера. 

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключенным Git-репозиторием.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. Описание [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) и примеры манифестов.
2. Описание [Service](https://kubernetes.io/docs/concepts/services-networking/service/).

------

### Задание 1. Создать Pod с именем hello-world

1. Создать манифест (yaml-конфигурацию) Pod.
2. Использовать image - gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Подключиться локально к Pod с помощью `kubectl port-forward` и вывести значение (curl или в браузере).

------

### Задание 2. Создать Service и подключить его к Pod

1. Создать Pod с именем netology-web.
2. Использовать image — gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Создать Service с именем netology-svc и подключить к netology-web.
4. Подключиться локально к Service с помощью `kubectl port-forward` и вывести значение (curl или в браузере).

------

## Выполнение заданий

### Чек окружения

    Debian 12 x86_64

    minikube - https://minikube.sigs.k8s.io/docs/start/

    docker - https://www.docker.com/get-started/

    local kubectl - https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

    ```
    # docker ready

    # install minikube
    curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
    sudo dpkg -i minikube_latest_amd64.deb
    minikube start
    minikube status

    # local kubectl
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    kubectl version --client
    kubectl get nodes

    ```


### Решение 1

Создаём hello-world.yaml
```
apiVersion: v1
kind: Pod
metadata:
name: hello-world
spec:
containers:
- name: echoserver
    image: gcr.io/kubernetes-e2e-test-images/echoserver:2.2
    ports:
    - containerPort: 8080        # порт, который слушает echoserver
```
Создаём pod
```
kubectl apply -f hello-world.yaml
```
Проверяем, что pod создался
```
kubectl get pod hello-world
```
Подключаемся через port-forward и проверяем, что мы можем достучаться до pod
```
kubectl port-forward pod/hello-world 8080:8080 &
curl http://127.0.0.1:8080
```
![pod_working](./screens/pod_working.png)

Останавливаем и удаляем
```
kubectl delete -f hello-world.yaml # или kubectl delete pod hello-world
```

------

### Решение 2

Создаём netology-web.yaml
```
apiVersion: v1
kind: Pod
metadata:
  name: netology-web
  labels:
    app: netology-web                # важный label, будет использован Service'ом
spec:
  containers:
  - name: echoserver
    image: gcr.io/kubernetes-e2e-test-images/echoserver:2.2
    ports:
    - containerPort: 8080
```
Создаём netology-svc.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: netology-svc
spec:
  selector:
    app: netology-web                # привязываем к pod‑у по label'у
  ports:
  - protocol: TCP
    port: 80                         # внешний порт Service'а
    targetPort: 8080                 # порт контейнера в pod-е
```
Применяем манифесты
```
kubectl apply -f netology-web.yaml
kubectl apply -f netology-svc.yaml
```
Проверяем, что всё создалось
```
kubectl get pods -l app=netology-web
kubectl get svc netology-svc
```
Подключаемся через port-forward и проверяем успешность работы через curl
```
kubectl port-forward svc/netology-svc 8080:80 &
curl http://127.0.0.1:8080
```
![service_working](./screens/service_working.png)

Останавливаем и удаляем
```
kubectl delete svc/netology-svc pod/netology-web
```