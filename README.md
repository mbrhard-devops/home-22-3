# Домашнее задание к занятию 22.3 "`Запуск приложений в K8S`" - `Маховский Виктор`

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Deployment с приложением, состоящим из нескольких контейнеров, и масштабировать его.

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключённым git-репозиторием.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) Deployment и примеры манифестов.
2. [Описание](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) Init-контейнеров.
3. [Описание](https://github.com/wbitt/Network-MultiTool) Multitool.

------

### Задание 1. Создать Deployment и обеспечить доступ к репликам приложения из другого Pod

1. Создать Deployment приложения, состоящего из двух контейнеров — nginx и multitool. Решить возникшую ошибку.
2. После запуска увеличить количество реплик работающего приложения до 2.
3. Продемонстрировать количество подов до и после масштабирования.
4. Создать Service, который обеспечит доступ до реплик приложений из п.1.
5. Создать отдельный Pod с приложением multitool и убедиться с помощью `curl`, что из пода есть доступ до приложений из п.1.


### Ответ:

```
kubectl apply -f deployment-task-1.yaml
kubectl get pods
kubectl scale deployment my-app-deployment --replicas=2

kubectl apply -f service-task-1.yaml
kubectl get svc

kubectl apply -f multitool-pod.yaml
kubectl get pods multitool-pod

kubectl exec -it multitool-pod
kubectl exec -it multitool-pod -- curl -s http://my-app-service:80

kubectl exec -it multitool-pod -- /bin/sh
curl http://my-app-service:80
curl http://my-app-service:8080
```

** Файлы манифеста POD **  
- [deployment-task-1.yaml](deployment-task-1.yaml)
- [service-task-1.yaml](service-task-1.yaml)
- [multitool-pod.yaml](multitool-pod.yaml)

![Deployment 1-1-3](img/HW-22-3-1-1.png)
![Deployment 1-4](img/HW-22-3-1-2.png)
![Deployment 1-5](img/HW-22-3-1-3.png)

------

### Задание 2. Создать Deployment и обеспечить старт основного контейнера при выполнении условий

1. Создать Deployment приложения nginx и обеспечить старт контейнера только после того, как будет запущен сервис этого приложения.
2. Убедиться, что nginx не стартует. В качестве Init-контейнера взять busybox.
3. Создать и запустить Service. Убедиться, что Init запустился.
4. Продемонстрировать состояние пода до и после запуска сервиса.


### Ответ:
Что-то у меня пошло не так с Init контейнером и проверкой command: ['sh', '-c', 'ping -c 1 my-nginx-service'], сделал так command: ['sh', '-c', 'echo "Waiting"; sleep 10; echo "Finish"'].
У Вас был вариант из command: ['sleep', '15'], но это же просто ожидание 15 секунд, а если Nginx не запускается по какой-то другой причине...порт там занят или еще что.

```
kubectl apply -f deployment-task-2.yaml
kubectl get pods

kubectl apply -f service-task-2.yaml

kubectl get svc my-nginx-service
kubectl get pods --show-labels

kubectl logs nginx-init-deployment- -c init-check-service

```

** Файлы манифеста POD **  
- [deployment-task-2.yaml](deployment-task-2.yaml)
- [service-task-2.yaml](service-task-2.yaml)

![Deployment 2-1](img/HW-22-3-2-1.png)
![Deployment 2-2](img/HW-22-3-2-2.png)

------

### Правила приема работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl` и скриншоты результатов.
3. Репозиторий должен содержать файлы манифестов и ссылки на них в файле README.md.

------
