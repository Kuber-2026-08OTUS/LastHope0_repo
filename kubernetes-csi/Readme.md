# Домашнее задание: S3-хранилище в Minikube через SeaweedFS

Документ описывает выполнение задания по монтированию S3-совместимого хранилища в поды Kubernetes. Вместо Yandex Cloud Object Storage используется **SeaweedFS**, развёрнутый локально в Minikube. Это позволяет отработать работу CSI-драйвера, StorageClass, PVC с autoProvisioning и запись данных в том.


---

## Содержание

- [Домашнее задание: S3-хранилище в Minikube через SeaweedFS](#домашнее-задание-s3-хранилище-в-minikube-через-seaweedfs)
  - [Содержание](#содержание)
  - [1. Предварительные требования](#1-предварительные-требования)
  - [2. Развёртывание SeaweedFS](#2-развёртывание-seaweedfs)
  - [3. Установка CSI-драйвера](#3-установка-csi-драйвера)
  - [4. Создание PVC](#4-создание-pvc)
  - [5. Создание Deployment с записью в том](#5-создание-deployment-с-записью-в-том)
  - [6. Проверка сохранения данных](#6-проверка-сохранения-данных)

---

## 1. Предварительные требования

- Minikube запущен (рекомендуется драйвер `docker`)
- Установлены `kubectl` и `helm`
- Достаточно ресурсов: минимум 2 CPU и 4 GB RAM для SeaweedFS

Проверка:

```bash
minikube start
minikube status
kubectl get nodes
```

---

## 2. Развёртывание SeaweedFS

SeaweedFS развёртывается через официальный Helm-чарт. Для Minikube достаточно одного экземпляра каждого компонента [citation:4].

```bash
helm repo add seaweedfs https://seaweedfs.github.io/seaweedfs/helm
helm repo update

helm install seaweedfs seaweedfs/seaweedfs \
  -n seaweedfs --create-namespace \
  --set master.replicas=1 \
  --set volume.replicas=1 \
  --set filer.replicas=1 \
  --set s3.enabled=true
```

Дождитесь готовности подов:

```bash
kubectl get pods -n seaweedfs -w
```

Все поды (`seaweedfs-master`, `seaweedfs-volume`, `seaweedfs-filer`) должны перейти в статус `Running`.

---

## 3. Установка CSI-драйвера

CSI-драйвер подключается к Filer SeaweedFS и создаёт StorageClass `seaweedfs-storage` [citation:6].

```bash
helm repo add seaweedfs-csi-driver https://seaweedfs.github.io/seaweedfs-csi-driver/helm
helm repo update

helm install seaweedfs-csi-driver seaweedfs-csi-driver/seaweedfs-csi-driver \
  --namespace seaweedfs \
  --set seaweedfsFiler=seaweedfs-filer.seaweedfs:8888 \
  --set mountService.enabled=true \
  --set controller.affinity=""
```

> **Важно:** флаг `mountService.enabled=true` обязателен. Начиная с версии драйвера v1.3.6, значение по умолчанию — `false`, что приводит к ошибке `dial unix /var/lib/seaweedfs-mount/seaweedfs-mount.sock: no such file or directory` при монтировании PVC [citation:15].

Проверка:

```bash
kubectl get pods -n seaweedfs | grep csi
kubectl get storageclass seaweedfs-storage
```

Драйвер создаёт StorageClass с provisioner `seaweedfs-csi-driver`, поддерживающий режимы `ReadWriteOnce` и `ReadWriteMany` [citation:6].

---

## 4. Создание PVC

`pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: seaweedfs-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
  storageClassName: seaweedfs-storage
```

Применение и проверка:

```bash
kubectl apply -f pvc.yaml
kubectl get pvc seaweedfs-pvc
```

Ожидаемый статус: `Bound`. CSI-драйвер автоматически создаёт отдельную папку `/buckets/<volume-id>` и отдельную collection для каждого PVC — это и есть механизм autoProvisioning [citation:2][citation:7].

> `storage: 1Gi` — это квота-подсказка. SeaweedFS применяет квоту на уровне collection, а не жёсткий лимит на том [citation:7].

---

## 5. Создание Deployment с записью в том

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: s3-writer
spec:
  replicas: 1
  selector:
    matchLabels:
      app: s3-writer
  template:
    metadata:
      labels:
        app: s3-writer
    spec:
      containers:
        - name: writer
          image: busybox:1.36
          command:
            - /bin/sh
            - -c
            - |
              mkdir -p /data/logs
              while true; do
                echo "Hello from $(date)" >> /data/logs/hello.txt
                echo "Hello from $(date)"
                sleep 10
              done
          volumeMounts:
            - name: seaweedfs-volume
              mountPath: /data
      volumes:
        - name: seaweedfs-volume
          persistentVolumeClaim:
            claimName: seaweedfs-pvc
```

Применение и просмотр логов:

```bash
kubectl apply -f deployment.yaml
kubectl logs -f deployment/s3-writer
```

Под монтирует PVC в `/data` и каждые 10 секунд дописывает строку в `/data/logs/hello.txt`.

---

## 6. Проверка сохранения данных

```bash
kubectl exec -it deployment/s3-writer -- cat /data/logs/hello.txt
```

Вы увидите строки с временными метками, подтверждающие запись.

---