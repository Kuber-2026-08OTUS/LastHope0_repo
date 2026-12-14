# 02_zeronode_dns — Настройка DNS-сервера на zeronode

Документ описывает установку и настройку DNS-сервера **BIND9** на узле `zeronode` (192.168.1.100) для лабораторного кластера Kubernetes.

---

## Содержание

- [02\_zeronode\_dns — Настройка DNS-сервера на zeronode](#02_zeronode_dns--настройка-dns-сервера-на-zeronode)
  - [Содержание](#содержание)
  - [1. Установка BIND9](#1-установка-bind9)
  - [2. Настройка named.conf.options](#2-настройка-namedconfoptions)
  - [3. Создание зон](#3-создание-зон)
  - [4. Конфигурация зон](#4-конфигурация-зон)
    - [4.1. Прямая зона — `/etc/bind/db.lab.local`](#41-прямая-зона--etcbinddblablocal)
    - [4.2. Обратная зона — `/etc/bind/db.1.168.192`](#42-обратная-зона--etcbinddb1168192)
  - [5. Применение изменений](#5-применение-изменений)
  - [6. Настройка systemd-resolved (на всех хостах)](#6-настройка-systemd-resolved-на-всех-хостах)
  - [7. Проверка](#7-проверка)
    - [На zeronode (локально)](#на-zeronode-локально)
    - [На остальных узлах](#на-остальных-узлах)

---

## 1. Установка BIND9

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils bind9-dnsutils
```

---

## 2. Настройка named.conf.options

`/etc/bind/named.conf.options`

```conf
options {
    listen-on port 53 { any; };
    listen-on-v6 port 53 { ::1; };
    directory "/var/cache/bind";
    dump-file "/var/cache/bind/cache_dump.db";
    statistics-file "/var/cache/bind/named_stats.txt";
    memstatistics-file "/var/cache/bind/named_mem_stats.txt";
    allow-query { any; };
    recursion yes;                 // обязательно для форвардинга
    forwarders {                   // форвардинг на роутер
        192.168.1.1;
    };
    forward first;                 // (необязательно) поведение по умолчанию
    dnssec-validation no;
    pid-file "/run/named/named.pid";
};
```

---

## 3. Создание зон

`/etc/bind/named.conf.local`

```conf
// Прямая зона
zone "lab.local" IN {
    type master;
    file "/etc/bind/db.lab.local";       // A-записи
};

// Обратная зона для 192.168.1.0/24
zone "1.168.192.in-addr.arpa" IN {
    type master;
    file "/etc/bind/db.1.168.192";       // PTR-записи
};
```

---

## 4. Конфигурация зон

### 4.1. Прямая зона — `/etc/bind/db.lab.local`

```dns
$TTL 86400
@       IN      SOA     ns1.lab.local. admin.lab.local. (
                        2024062101
                        3600
                        900
                        604800
                        86400 )
        IN      NS      ns1.lab.local.

ns1         IN      A       192.168.1.100
zeronode    IN      A       192.168.1.100
node1       IN      A       192.168.1.101
node2       IN      A       192.168.1.102
node3       IN      A       192.168.1.103
```

### 4.2. Обратная зона — `/etc/bind/db.1.168.192`

```dns
$TTL 86400
@       IN      SOA     ns1.lab.local. admin.lab.local. (
                        2024062101
                        3600
                        900
                        604800
                        86400 )
        IN      NS      ns1.lab.local.

100     IN      PTR     ns1.lab.local.
100     IN      PTR     zeronode.lab.local.
101     IN      PTR     node1.lab.local.
102     IN      PTR     node2.lab.local.
103     IN      PTR     node3.lab.local.
```

---

## 5. Применение изменений

```bash
sudo named-checkconf
sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/db.1.168.192
sudo systemctl restart bind9
sudo systemctl enable named
```

---

## 6. Настройка systemd-resolved (на всех хостах)

Выполняется на **всех** узлах (`zeronode`, `node1`, `node2`, `node3`), чтобы они резолвили имена зоны `lab.local` через BIND9.

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo nano /etc/systemd/resolved.conf.d/lab-local.conf
```

`/etc/systemd/resolved.conf.d/lab-local.conf`

```ini
[Resolve]
DNS=192.168.1.100
Domains=lab.local
```

```bash
sudo systemctl restart systemd-resolved
```

---

## 7. Проверка

### На zeronode (локально)

```bash
# Проверка конфигурации
sudo named-checkconf
sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/db.1.168.192

# Статус службы
sudo systemctl status bind9

# Прямые запросы
dig @127.0.0.1 node1.lab.local +short
dig @127.0.0.1 node2.lab.local +short
dig @127.0.0.1 node3.lab.local +short
dig @127.0.0.1 zeronode.lab.local +short

# Обратные запросы
dig @127.0.0.1 -x 192.168.1.101 +short
dig @127.0.0.1 -x 192.168.1.102 +short
dig @127.0.0.1 -x 192.168.1.103 +short
```

### На остальных узлах

```bash
# Через systemd-resolved
resolvectl query node1.lab.local
resolvectl query node2.lab.local
resolvectl query node3.lab.local
resolvectl query zeronode.lab.local

# Напрямую к DNS-серверу
dig @192.168.1.100 node1.lab.local +short
dig @192.168.1.100 -x 192.168.1.101 +short

# Ping по имени
ping -c 3 node1.lab.local
```