# 01_prepare_nodes — Подготовка нод Kubernetes

Документ описывает настройку статических IP-адресов и подготовку Linux-нод (Ubuntu 22.04 / Debian 12) перед установкой Kubernetes: отключение swap, загрузка модулей ядра, настройка параметров сети.

## Содержание

- [1. Static IP (netplan)](#1-static-ip-netplan)
- [2. Подготовка нод](#2-подготовка-нод)
- [3. Проверка](#3-проверка)

---

## 1. Static IP (netplan)

### Редактирование конфигурации netplan

```bash
sudo nano /etc/netplan/*.yml
```

### Конфигурация `/etc/netplan/*.yml` по узлам

#### `node1` — 192.168.1.101

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.101/24       # статический IP с маской подсети
      routes:
        - to: default
          via: 192.168.1.1       # IP-адрес шлюза (роутера)
      nameservers:
        addresses:
          - 192.168.1.100         # bind9 (zeronode)
          - 192.168.1.1           # DNS-сервер (часто роутер)
          - 8.8.8.8               # публичный DNS Google (опционально)
```

#### `node2` — 192.168.1.102

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.102/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 192.168.1.100
          - 192.168.1.1
          - 8.8.8.8
```

#### `node3` — 192.168.1.103

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.103/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 192.168.1.100
          - 192.168.1.1
          - 8.8.8.8
```

#### `zeronode` — 192.168.1.100

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 127.0.0.1              # локальный BIND9
          - 192.168.1.1
          - 8.8.8.8
```

### Применение конфигурации

```bash
sudo netplan apply
```

---

## 2. Подготовка нод

Выполняется на **каждой** ноде кластера (`node1`, `node2`, `node3`).

### 2.1. Отключение swap

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### 2.2. Загрузка модулей ядра

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

### 2.3. Настройка параметров сети (sysctl)

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

---

## 3. Проверка

```bash
# swap должен быть 0
free -h

# модули должны быть загружены
lsmod | grep -E 'overlay|br_netfilter'

# параметры должны быть = 1
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward

# сеть
ip a
ip route
ping -c 3 192.168.1.1
ping -c 3 8.8.8.8
```