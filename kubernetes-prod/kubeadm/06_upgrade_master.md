# 06_upgrade_master — Обновление master-ноды до Kubernetes 1.37

Документ описывает обновление control plane на `node1` с Kubernetes 1.36.x до **1.37.x** с помощью `kubeadm`. Пропуск минорных версий не поддерживается: переход выполняется строго 1.36 → 1.37 [citation:1][citation:9].

---

## Содержание

- [06\_upgrade\_master — Обновление master-ноды до Kubernetes 1.37](#06_upgrade_master--обновление-master-ноды-до-kubernetes-137)
  - [Содержание](#содержание)
  - [1. Предварительные требования](#1-предварительные-требования)
  - [2. Определение целевой версии](#2-определение-целевой-версии)
  - [3. Обновление kubeadm](#3-обновление-kubeadm)
  - [4. Проверка плана обновления](#4-проверка-плана-обновления)
  - [5. Применение обновления control plane](#5-применение-обновления-control-plane)
  - [6. Обновление kubelet и kubectl](#6-обновление-kubelet-и-kubectl)
  - [7. Проверка](#7-проверка)
    - [Статус нод](#статус-нод)
    - [Компоненты control plane](#компоненты-control-plane)
    - [Версия kubectl](#версия-kubectl)
  - [8. Типовые проблемы](#8-типовые-проблемы)
  - [После обновления master](#после-обновления-master)

---

## 1. Предварительные требования

На `node1` (master):

- Кластер работает на версии **1.36.x**;
- swap **отключён** (обязательное требование `kubeadm upgrade`) [citation:1];
- Выполнен бэкап etcd и ключевых компонентов;
- `kubectl get nodes` показывает `node1` в статусе `Ready`.

> **Важно для 1.37:** kubelet по умолчанию поддерживает только **CGroup v2** (`FailCgroupV1=true`). Проверьте:
> ```bash
> stat -fc %T /sys/fs/cgroup/
> # Ожидаемо: cgroup2fs
> ```
> Если система использует CGroup v1, обновление до 1.37 приведёт к неработоспособности kubelet [citation:4][citation:8].

Проверка текущего состояния:

```bash
kubectl get nodes
kubectl get pods -n kube-system
free -h   # Swap должен быть 0
```

---

## 2. Определение целевой версии

Найдите актуальный патч-релиз 1.37 в репозитории:

```bash
sudo apt update
sudo apt-cache madison kubeadm | grep 1.37
```

Пример вывода:

```text
kubeadm | 1.37.4-1.1 | https://pkgs.k8s.io/core:/stable:/v1.37/deb Packages
```

Запомните номер (например, `1.37.4`). Далее в командах заменяйте `1.37.x` на выбранный патч.

> Если репозиторий ещё указывает на `v1.36`, переключите его на `v1.37`:
> ```bash
> echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
> sudo apt update
> ```

---

## 3. Обновление kubeadm

```bash
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm='1.37.*'
sudo apt-mark hold kubeadm
```

Проверка версии:

```bash
kubeadm version
# Ожидаемо: v1.37.x
```

---

## 4. Проверка плана обновления

```bash
sudo kubeadm upgrade plan
```

Команда покажет:
- текущую версию кластера;
- целевую версию;
- компоненты, которые будут обновлены;
- предупреждения о совместимости.

Убедитесь, что целевая версия — `v1.37.x`, и нет критических ошибок.

---

## 5. Применение обновления control plane

```bash
sudo kubeadm upgrade apply v1.37.4
```

Замените `v1.37.x` на выбранный патч (например, `v1.37.4`).

Процесс:
- обновляет статические поды control plane (apiserver, controller-manager, scheduler, etcd);
- обновляет CoreDNS и kube-proxy;
- обновляет сертификаты при необходимости.

> **Примечание:** на время обновления etcd возможны кратковременные перебои с API. Для минимизации простоя можно предварительно выполнить graceful shutdown apiserver [citation:1]:
> ```bash
> sudo killall -s SIGTERM kube-apiserver
> sleep 20
> sudo kubeadm upgrade apply v1.37.x
> ```

Ожидаемый финальный вывод:

```text
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.37.x". Enjoy!
```

---

## 6. Обновление kubelet и kubectl

После обновления control plane обновите локальные пакеты на `node1`:

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get update
sudo apt-get install -y kubelet='1.37.*' kubectl='1.37.*'
sudo apt-mark hold kubelet kubectl
```

Перезапуск kubelet:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Проверка статуса:

```bash
systemctl status kubelet
journalctl -xeu kubelet -n 30 --no-pager
```

---

## 7. Проверка

### Статус нод

```bash
kubectl get nodes
```

Ожидаемо: `node1` в статусе `Ready` с версией `v1.37.x`.

### Компоненты control plane

```bash
kubectl get pods -n kube-system
kubectl get pods -n kube-system -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[*].image
```

Все поды (`kube-apiserver`, `etcd`, `kube-controller-manager`, `kube-scheduler`, `coredns`, `kube-proxy`) должны быть в статусе `Running`, образы — с тегом `v1.37.x`.

### Версия kubectl

```bash
kubectl version --client
```

---

## 8. Типовые проблемы

| Проблема | Причина | Решение |
|----------|---------|---------|
| `[ERROR Swap]` | swap включён | `sudo swapoff -a`, закомментировать в `/etc/fstab` |
| `context deadline exceeded` при `upgrade plan` | известный баг при внешнем etcd (исправлен с 1.19) | Продолжить с `kubeadm upgrade apply ...` [citation:3][citation:7] |
| `kubelet` не запускается после обновления | CGroup v1 вместо v2 | Проверить `stat -fc %T /sys/fs/cgroup/`, при `tmpfs` — перезагрузиться с `systemd.unified_cgroup_hierarchy=1` |
| `kubeadm upgrade apply` падает по таймауту etcd | единичный control plane + stacked etcd, kubelet «голодает» по volume unmount | Повторить `kubeadm upgrade apply` (команда идемпотентна); при повторении — `--force` |
| `Port 6443 is in use` | остатки предыдущего запуска | `sudo kubeadm reset -f` перед повторной попыткой |

---

## После обновления master

Worker-ноды (`node2`, `node3`) всё ещё работают на **1.36.x**. Это допустимо в пределах version skew (kubelet может быть на один минор младше apiserver) [citation:5], но для полной совместимости их также следует обновить до 1.37.x. Процедура для worker-нод отличается (без `kubeadm upgrade apply`, используется `kubeadm upgrade node`) и описана в отдельном документе.