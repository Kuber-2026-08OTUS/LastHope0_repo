# 09_kubespray_ha — Развёртывание отказоустойчивого кластера Kubernetes через Kubespray

Документ описывает развёртывание HA-кластера Kubernetes с **3 control plane** (`node1`, `node2`, `node3`) и **2 worker** (`node4`, `node5`) нодами с помощью **Kubespray v2.32.0**.

Все действия выполняются **с `node1`** (Ansible control host + первый control plane). `zeronode` в развёртывании **не участвует**. SSH между нодами — **по паролю** (`alien` / `password`), без SSH-ключей. **Passwordless sudo не настраивается** — пароль для `sudo` передаётся через Ansible.

> **Версия Kubernetes по умолчанию:** Kubespray v2.32.0 развёртывает **Kubernetes 1.36.4** с containerd 2.3.5 и etcd 3.6.14.

---

## Содержание

- [1. Архитектура и предварительные требования](#1-архитектура-и-предварительные-требования)
- [2. Подготовка node1 (Ansible control host)](#2-подготовка-node1-ansible-control-host)
- [3. Inventory файл](#3-inventory-файл)
- [4. Настройка group_vars](#4-настройка-group_vars)
- [5. Проверка связности](#5-проверка-связности)
- [6. Развёртывание кластера](#6-развёртывание-кластера)
- [7. Проверка кластера](#7-проверка-кластера)
- [8. Приложение: inventory файл](#8-приложение-inventory-файл)

---

## 1. Архитектура и предварительные требования

### 1.1. Топология

| Роль | Hostname | IP | vCPU | RAM | Описание |
|------|----------|-----|------|-----|----------|
| Control Plane 1 + Ansible host | `node1` | 192.168.1.101 | 4 | 4 GB | apiserver, etcd (stacked), запуск playbook |
| Control Plane 2 | `node2` | 192.168.1.102 | 4 | 4 GB | apiserver, etcd (stacked) |
| Control Plane 3 | `node3` | 192.168.1.103 | 4 | 4 GB | apiserver, etcd (stacked) |
| Worker 1 | `node4` | 192.168.1.104 | 4 | 4 GB | workloads |
| Worker 2 | `node5` | 192.168.1.105 | 4 | 4 GB | workloads |

> **Отказоустойчивость:** 3 члена etcd с stacked-топологией обеспечивают кворум 2 из 3. Допускается отказ одной control plane ноды без потери работоспособности кластера.

> `zeronode` (192.168.1.100) в кластере не участвует и в inventory не включается. DNS/резолв имён `node1–node5` обеспечивается через `/etc/hosts` на каждой ноде (см. 1.3).

### 1.2. Требования к ОС на всех нодах

На **каждой** ноде (`node1`, `node2`, `node3`, `node4`, `node5`):

```bash
# swap отключён
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# модули ядра
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

### 1.3. /etc/hosts на всех нодах

```text
192.168.1.101   node1
192.168.1.102   node2
192.168.1.103   node3
192.168.1.104   node4
192.168.1.105   node5
```

### 1.4. SSH по паролю

SSH-ключи **не используются**. Аутентификация — по паролю пользователя `alien` (пароль `password`).

На **каждой** ноде (`node1`, `node2`, `node3`, `node4`, `node5`) разрешите парольную аутентификацию в SSH:

```bash
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?KbdInteractiveAuthentication.*/KbdInteractiveAuthentication yes/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

Проверка с `node1` (пароль вводится интерактивно):

```bash
for host in node2 node3 node4 node5; do
  ssh alien@${host} "hostname" && echo "OK: ${host}"
done
```

> Если на нодах включён `ufw`, разрешите SSH: `sudo ufw allow 22/tcp`.

### 1.5. Права sudo для пользователя alien

Passwordless sudo **не настраивается**. Убедитесь, что пользователь `alien` входит в группу `sudo` на каждой ноде:

```bash
groups alien
# Должно быть: alien : alien sudo
```

Если группы `sudo` нет — добавьте:

```bash
sudo usermod -aG sudo alien
```

После добавления в группу **перелогиньтесь** на ноде (или выполните `newgrp sudo`), чтобы изменения применились.

> **Проверка:** пароль `sudo` для `alien` — `password`. При запуске playbook этот пароль будет передан через `ansible_become_password` (см. раздел 3) или через `--ask-become-pass` (см. раздел 6).

---

## 2. Подготовка node1 (Ansible control host)

### 2.1. Установка зависимостей

Kubespray v2.32.0 требует **ansible-core >= 2.19.0, < 2.20.0** и Python 3.11–3.13 [citation:9].

```bash
python3 --version
# Должно быть 3.11 или выше
```

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git sshpass
```

> `sshpass` необходим, так как SSH выполняется по паролю, а не по ключу.

### 2.2. Клонирование Kubespray

```bash
cd ~
git clone --branch v2.32.0 https://github.com/kubernetes-sigs/kubespray.git
cd kubespray

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

Проверка версии Ansible:

```bash
ansible --version
# Должно быть: ansible [core 2.19.x]
```

### 2.3. Создание inventory

```bash
cp -rfp inventory/sample inventory/mycluster
```

---

## 3. Inventory файл

### 3.1. Создание `inventory/mycluster/hosts.yaml`

```bash
nano inventory/mycluster/hosts.yaml
```

Содержимое — см. [раздел 8](#8-приложение-inventory-файл).

### 3.2. Пояснение структуры

| Группа | Назначение |
|--------|------------|
| `all.hosts` | Все ноды с IP, именем etcd-члена и параметрами SSH/sudo |
| `kube_control_plane` | 3 master-ноды (node1, node2, node3) |
| `kube_node` | 2 worker-ноды (node4, node5) |
| `etcd` | Члены etcd — **те же**, что control plane (stacked topology) |
| `k8s_cluster` | Объединяет control plane и worker |

> **SSH по паролю и sudo:** в inventory для каждой ноды заданы `ansible_user: alien`, `ansible_password: password`, `ansible_become_password: password`. Ansible использует `ansible_become_password` для передачи пароля в `sudo` [citation:1][citation:4]. Пароль указан в открытом виде — это допустимо только для лабораторного стенда.

> **Ключевой момент:** `etcd` наследует `kube_control_plane` (stacked etcd). Это стандартная HA-топология Kubespray, где etcd запускается на master-нодах.

---

## 4. Настройка group_vars

### 4.1. Указание версии Kubernetes

```bash
nano inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml
```

Найдите и измените (или оставьте по умолчанию):

```yaml
kube_version: v1.36.4
```

> Kubespray v2.32.0 по умолчанию использует Kubernetes **1.36.4**.

### 4.2. (Опционально) Настройка CNI

```yaml
kube_network_plugin: calico
```

Calico — надёжный выбор для HA-кластера. Оставьте значение по умолчанию, если не уверены.

### 4.3. (Опционально) Отключение лишних addons

```bash
nano inventory/mycluster/group_vars/k8s_cluster/addons.yml
```

Для лабораторного стенда можно отключить:

```yaml
metrics_server_enabled: false
ingress_nginx_enabled: false
```

---

## 5. Проверка связности

С `node1`:

```bash
cd ~/kubespray
source venv/bin/activate

ansible -i inventory/mycluster/hosts.yaml all -m ping
```

Ожидаемый вывод — `SUCCESS` → `"ping": "pong"` для каждой из 5 нод.

Если ошибка `Authentication failed` — проверьте:
- пароль `alien`/`password` на нодах;
- `PasswordAuthentication yes` в `/etc/ssh/sshd_config` (раздел 1.4);
- установлен ли `sshpass` на `node1` (раздел 2.1).

> **Примечание:** на этом этапе (`ping`) эскалация привилегий не используется, поэтому ошибок `sudo` быть не должно. Если появилась ошибка `sudo: a password is required` — проверьте, что `alien` входит в группу `sudo` (раздел 1.5).

---

## 6. Развёртывание кластера

С `node1`:

```bash
cd ~/kubespray
source venv/bin/activate

ansible-playbook -i inventory/mycluster/hosts.yaml \
  --become --become-user=root \
  cluster.yml
```

Пароль для `sudo` берётся из `ansible_become_password: password` в inventory — интерактивный ввод не требуется [citation:1].

> **Альтернатива:** если не хотите хранить пароль в inventory, уберите `ansible_become_password` из `hosts.yaml` и запускайте playbook с флагом `--ask-become-pass` (`-K`). Ansible запросит пароль `sudo` один раз для всех хостов [citation:1][citation:7]:
>
> ```bash
> ansible-playbook -i inventory/mycluster/hosts.yaml \
>   --become --become-user=root \
>   --ask-become-pass \
>   cluster.yml
> ```

Процесс занимает **15–30 минут** в зависимости от скорости скачивания образов.

### 6.1. Типовые ошибки и решения

| Ошибка | Причина | Решение |
|--------|---------|---------|
| `Authentication failed` | неверный пароль или SSH не принимает пароль | Проверить `PasswordAuthentication yes`, пароль `alien`/`password` |
| `sshpass not found` | не установлен `sshpass` | `sudo apt install -y sshpass` на `node1` |
| `Timeout` при подключении | SSH недоступен | Проверить `ping 192.168.1.102`, `ss -tlnp \| grep :22` |
| `sudo: a password is required` | `ansible_become_password` не задан или неверен | Проверить inventory (раздел 8) или использовать `--ask-become-pass` |
| `Missing sudo password` | то же | То же |
| `etcd cluster not healthy` | etcd не запустился на одной из нод | Проверить `journalctl -u etcd` на master-нодах |
| `kube-apiserver not ready` | проблема с сертификатами или etcd | Проверить `crictl ps` на master |
| `ansible-core version mismatch` | установлена версия < 2.19 | Пересоздать venv: `rm -rf venv && python3 -m venv venv && pip install -r requirements.txt` |

---

## 7. Проверка кластера

### 7.1. Подключение kubectl

Kubespray сохраняет `admin.conf` на первой control plane ноде — это `node1`. Так как все действия выполняются с `node1`, скопируйте конфиг локально:

```bash
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
```

Проверка:

```bash
kubectl cluster-info
```

### 7.2. Вывод `kubectl get nodes -o wide` 

```bash
kubectl get nodes -o wide
```

Вывод:

(venv) alien@node1:~/kubespray$ kubectl get nodes -o wide
NAME    STATUS   ROLES           AGE     VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION              CONTAINER-RUNTIME
node1   Ready    control-plane   2m59s   v1.36.4   192.168.1.101   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.3.5
node2   Ready    control-plane   2m42s   v1.36.4   192.168.1.102   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.3.5
node3   Ready    control-plane   2m33s   v1.36.4   192.168.1.103   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.3.5
node4   Ready    <none>          2m20s   v1.36.4   192.168.1.104   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.3.5
node5   Ready    <none>          2m20s   v1.36.4   192.168.1.105   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.3.5

## 8. Приложение: inventory файл

### `inventory/mycluster/hosts.yaml`

```yaml
all:
  hosts:
    node1:
      ansible_host: 192.168.1.101
      ip: 192.168.1.101
      access_ip: 192.168.1.101
      etcd_member_name: etcd1
      ansible_user: alien
      ansible_password: password
      ansible_become_password: password
    node2:
      ansible_host: 192.168.1.102
      ip: 192.168.1.102
      access_ip: 192.168.1.102
      etcd_member_name: etcd2
      ansible_user: alien
      ansible_password: password
      ansible_become_password: password
    node3:
      ansible_host: 192.168.1.103
      ip: 192.168.1.103
      access_ip: 192.168.1.103
      etcd_member_name: etcd3
      ansible_user: alien
      ansible_password: password
      ansible_become_password: password
    node4:
      ansible_host: 192.168.1.104
      ip: 192.168.1.104
      access_ip: 192.168.1.104
      ansible_user: alien
      ansible_password: password
      ansible_become_password: password
    node5:
      ansible_host: 192.168.1.105
      ip: 192.168.1.105
      access_ip: 192.168.1.105
      ansible_user: alien
      ansible_password: password
      ansible_become_password: password
  children:
    kube_control_plane:
      hosts:
        node1:
        node2:
        node3:
    kube_node:
      hosts:
        node4:
        node5:
    etcd:
      hosts:
        node1:
        node2:
        node3:
    k8s_cluster:
      children:
        kube_control_plane:
        kube_node:
    calico_rr:
      hosts: {}
```

### Пояснение полей

| Поле | Назначение |
|------|------------|
| `ansible_host` | IP для SSH-подключения |
| `ip` | IP, который будет использоваться в кластере (обычно совпадает с `ansible_host`) |
| `access_ip` | IP для доступа к API (для HA — обычно совпадает) |
| `etcd_member_name` | Уникальное имя члена etcd (обязательно для stacked etcd) |
| `ansible_user` | Пользователь SSH (`alien`) |
| `ansible_password` | Пароль SSH (для `sshpass`) |
| `ansible_become_password` | Пароль для `sudo` (передаётся в `sudo` через stdin) [citation:1] |

> ⚠️ Пароли в открытом виде в inventory допустимы только для лабораторного стенда. В production используйте `ansible-vault` или SSH-ключи.

---

## Примечания

1. **Ansible control host — `node1`.** Все команды выполняются с `node1`, `zeronode` не участвует. `node1` одновременно является первым control plane кластера.
2. **SSH по паролю.** Пароль `alien`/`password` задан в inventory через `ansible_password` и `ansible_become_password`. На `node1` установлен `sshpass`.
3. **Passwordless sudo не настраивается.** Пароль для `sudo` передаётся через `ansible_become_password` [citation:1][citation:4]. Альтернатива — `--ask-become-pass` при запуске playbook.
4. **Версия Kubespray и Kubernetes:** v2.32.0 развёртывает Kubernetes **1.36.4** по умолчанию. Для другой версии измените `kube_version` в `group_vars`.
5. **Ansible 2.19:** Kubespray v2.32.0 требует `ansible-core >= 2.19.0, < 2.20.0` и Python 3.11–3.13 [citation:9].
6. **etcd quorum:** 3 члена etcd допускают отказ 1 ноды. Не останавливайте более одной master-ноды одновременно.
7. **Hyper-V:** все 5 нод должны быть подключены к одному External Virtual Switch.
8. **Для сдачи ДЗ** приложите:
   - файл `inventory/mycluster/hosts.yaml` (из раздела 8);
   - скриншот/текст вывода `kubectl get nodes -o wide` (из раздела 7.2).