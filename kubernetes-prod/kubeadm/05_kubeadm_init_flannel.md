# 05_kubeadm_init_flannel — Инициализация кластера и установка Flannel (Kubernetes 1.36)

Документ описывает инициализацию control plane на `node1` (master) и установку CNI-плагина **Flannel** для кластера Kubernetes версии **1.36**.

---

## Содержание

- [1. Предварительные требования](#1-предварительные-требования)
- [2. kubeadm init на node1](#2-kubeadm-init-на-node1)
- [3. Настройка kubectl](#3-настройка-kubectl)
- [4. Установка Flannel](#4-установка-flannel)
- [5. Проверка](#5-проверка)
- [6. Присоединение worker-нод](#6-присоединение-worker-нод)

---

## 1. Предварительные требования

На `node1`:

- Выполнены `01_prepare_nodes`, `03_install_cri`, `04_install_kube_tools` (с версией **1.36**);
- containerd запущен, `SystemdCgroup = true`;
- статический IP `192.168.1.101`, DNS резолвит `lab.local`;
- swap отключён;
- модуль `br_netfilter` загружен, `net.bridge.bridge-nf-call-iptables=1`.

> **Важно для Kubernetes 1.36:** начиная с версии 1.30, `kubeadm` больше не проверяет наличие `br_netfilter` и соответствующих sysctl. Flannel не запустится, если модуль не загружен [citation:3][citation:9]. Проверьте:
>
> ```bash
> lsmod | grep br_netfilter
> sysctl net.bridge.bridge-nf-call-iptables
> # Ожидаемо: br_netfilter в списке, значение = 1
> ```

Проверка:

```bash
sudo systemctl status containerd
sudo crictl info
ip a | grep 192.168.1.101
kubeadm version   # должно быть v1.36.x
```

---

## 2. kubeadm init на node1

### 2.1. Выбор Pod CIDR

Flannel по умолчанию использует `10.244.0.0/16`. Указываем его в `kubeadm init`, чтобы совпадало с манифестом Flannel [citation:3]:

```bash
sudo kubeadm init \
  --kubernetes-version=v1.36.0 \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=192.168.1.101 \
  --control-plane-endpoint=192.168.1.101
```

Параметры:
- `--kubernetes-version=v1.36.0` — фиксирует версию control plane (можно опустить, если установлен только 1.36);
- `--pod-network-cidr=10.244.0.0/16` — сеть подов (должна совпадать с Flannel);
- `--apiserver-advertise-address=192.168.1.101` — IP, который apiserver анонсирует;
- `--control-plane-endpoint=192.168.1.101` — endpoint для kubeconfig и join.

### 2.2. Preflight-проверки

`kubeadm init` выполнит preflight-проверки. Если что-то не так (swap, containerd, порты), он остановится с ошибкой — исправьте и запустите снова.

Частые ошибки:

```text
[ERROR Swap]: running with swap on is not supported
```
→ `sudo swapoff -a`, закомментировать swap в `/etc/fstab`.

```text
[ERROR CRI]: container runtime is not running
```
→ `grep SystemdCgroup /etc/containerd/config.toml` (должно быть `true`), `sudo systemctl restart containerd`, `sudo crictl info`.

### 2.3. Сохранение вывода

В конце `kubeadm init` выведет:

```text
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.1.101:6443 --token <token> \
        --discovery-token-ca-cert-hash sha256:<hash>
```

**Сохраните команду `kubeadm join`** — она понадобится для `node2` и `node3`.

---

## 3. Настройка kubectl

### 3.1. Для пользователя `alien` на node1

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 3.2. Проверка доступа к API

```bash
kubectl cluster-info
kubectl get nodes
```

Ожидаемо: `node1` в статусе `NotReady` (пока нет CNI) — это нормально.

### 3.3. (Опционально) kubectl на zeronode

Скопировать admin.conf с `node1` на `zeronode`:

```bash
# на node1
sudo cat /etc/kubernetes/admin.conf
```

```bash
# на zeronode
mkdir -p ~/.kube
nano ~/.kube/config      # вставить содержимое admin.conf
chmod 600 ~/.kube/config
```

Проверка с `zeronode`:

```bash
kubectl get nodes
```

> ⚠️ `admin.conf` даёт полный доступ к кластеру. Для лабораторного стенда — допустимо; в production используйте RBAC и отдельные kubeconfig.

---

## 4. Установка Flannel

### 4.1. Применение манифеста

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

> **Рекомендация:** для воспроизводимости можно зафиксировать версию, например:
> ```bash
> kubectl apply -f https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml
> ```
> Проверьте актуальный релиз на https://github.com/flannel-io/flannel/releases. Для Kubernetes 1.36 совместимость подтверждена (например, Oracle OKE указывает Flannel 0.27.3 как поддерживаемую для 1.36 [citation:5][citation:11]).

Если CIDR отличается от `10.244.0.0/16`, отредактируйте `net-conf.json` в манифесте перед применением [citation:3].

### 4.2. Проверка статуса

```bash
kubectl get pods -n kube-flannel
kubectl get pods -n kube-system
```

Ожидаемо: поды `kube-flannel-ds-*` в статусе `Running` на `node1`.

### 4.3. Ожидание готовности master

```bash
kubectl wait --for=condition=Ready node/node1 --timeout=180s
kubectl get nodes -o wide
```

`node1` должен перейти в `Ready`.

---

## 5. Проверка

```bash
# Ноды
kubectl get nodes -o wide

# Все поды control plane
kubectl get pods -n kube-system -o wide

# Flannel
kubectl get pods -n kube-flannel -o wide

# DNS
kubectl get svc -n kube-system kube-dns
```

Ожидаемо:
- `node1` — `Ready`;
- `coredns`, `etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy` — `Running`;
- `kube-flannel-ds-*` — `Running`.

---

## 6. Присоединение worker-нод

На **`node2` и `node3`** (после выполнения `01_prepare_nodes`, `03_install_cri`, `04_install_kube_tools` версии 1.36):

```bash
sudo kubeadm join 192.168.1.101:6443 --token <token> \
        --discovery-token-ca-cert-hash sha256:<hash>
```

### Если токен потерян/просрочен

На `node1`:

```bash
kubeadm token create --print-join-command
```

### Проверка после join

На `node1`:

```bash
kubectl get nodes -o wide
```

Ожидаемо: `node1`, `node2`, `node3` — все `Ready`.

Поды Flannel на worker-нодах:

```bash
kubectl get pods -n kube-flannel -o wide
```

---

## Типовые проблемы

| Проблема | Причина | Решение |
|----------|---------|---------|
| `[ERROR Swap]` | swap включён | `sudo swapoff -a`, закомментировать в `/etc/fstab` |
| `[ERROR CRI]: container runtime is not running` | containerd не запущен или `SystemdCgroup=false` | `systemctl restart containerd`, проверить конфиг |
| `[ERROR Port-6443]: Port 6443 is in use` | уже был `kubeadm init` | `sudo kubeadm reset -f`, очистить `/etc/kubernetes`, `/var/lib/etcd` |
| `node1 NotReady` | нет CNI или `br_netfilter` не загружен | установить Flannel, проверить `lsmod \| grep br_netfilter` [citation:9] |
| `kube-flannel CrashLoopBackOff` | несовпадение Pod CIDR | проверить `--pod-network-cidr` и `net-conf.json` Flannel |
| `kubeadm join` → `connection refused` | apiserver недоступен с worker | проверить `ping 192.168.1.101`, порт 6443 |