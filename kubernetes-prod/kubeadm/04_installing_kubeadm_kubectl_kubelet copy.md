# 04_install_kube_tools — Установка kubeadm, kubelet, kubectl и crictl (Kubernetes 1.36)

Документ описывает установку компонентов Kubernetes (`kubeadm`, `kubelet`, `kubectl`) версии **1.36** и утилиты `crictl` на ноды кластера (`node1`, `node2`, `node3`) перед инициализацией кластера.

Официальная документация:
- kubeadm: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#before-you-begin
- crictl: https://github.com/kubernetes-sigs/cri-tools

---

## Содержание

- [1. Предварительные требования](#1-предварительные-требования)
- [2. Установка kubeadm, kubelet, kubectl](#2-установка-kubeadm-kubelet-kubectl)
- [3. Установка crictl](#3-установка-crictl)
- [4. Проверка](#4-проверка)

---

## 1. Предварительные требования

На **всех** k8s-нодах (`node1`, `node2`, `node3`):

- Выполнен `01_prepare_nodes` (swap off, модули ядра, sysctl);
- Установлен containerd (`03_install_cri`) и `SystemdCgroup = true`;
- Настроены статические IP и DNS (резолв `lab.local`).

> **Важно для Kubernetes 1.36:** kubelet по умолчанию поддерживает только **CGroup v2** (опция `FailCgroupV1` установлена в `true`)[citation:14][citation:15]. Проверьте, что система загружена с `systemd.unified_cgroup_hierarchy=1` или использует cgroup v2 по умолчанию (Ubuntu 22.04+ / Debian 12 — да). Проверка:
>
> ```bash
> stat -fc %T /sys/fs/cgroup/
> # Ожидаемо: cgroup2fs
> ```

Установите базовые утилиты:

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
```

---

## 2. Установка kubeadm, kubelet, kubectl (v1.36)

### 2.1. Добавление репозитория Kubernetes 1.36

```bash
# Создать каталог для ключа (если отсутствует)
sudo mkdir -p -m 755 /etc/apt/keyrings

# Скачать публичный ключ репозитория (ключ общий для всех версий)
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

```bash
# Добавить репозиторий v1.36 (перезаписывает существующий kubernetes.list)
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

> **Примечание:** репозиторий `v1.36` содержит пакеты **только** для Kubernetes 1.36[citation:1][citation:4]. Для других минорных версий нужно менять `v1.36` в URL на нужную (например, `v1.35`).

### 2.2. Установка пакетов

```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
```

### 2.3. Фиксация версий и отключение автообновления

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

### 2.4. Включение kubelet

```bash
sudo systemctl enable --now kubelet
```

> **Примечание:** `kubelet` после установки будет в состоянии `activating`/`failed` — это нормально, пока не выполнен `kubeadm init` или `kubeadm join`. Причина — отсутствие конфигурации кластера (`/etc/kubernetes/kubelet.conf`). Флаг `--now` сразу запускает сервис (он будет перезапускаться в цикле, ожидая конфиг от kubeadm).

### 2.5. Проверка установленной версии

```bash
apt-cache madison kubeadm | head -5
# Убедитесь, что в списке присутствует 1.36.x
```

---

## 3. Установка crictl

`crictl` — CLI для CRI-совместимых рантаймов (containerd, CRI-O). Используется для отладки подов и контейнеров напрямую через CRI.

> **Рекомендация:** используйте версию `crictl`, совпадающую с минорной версией Kubernetes — для 1.36 это `v1.36.x`.

### 3.1. Скачивание и установка

```bash
CRICTL_VERSION="v1.36.0"
ARCH="amd64"

wget https://github.com/kubernetes-sigs/cri-tools/releases/download/${CRICTL_VERSION}/crictl-${CRICTL_VERSION}-linux-${ARCH}.tar.gz
sudo tar -C /usr/local/bin -xzvf crictl-${CRICTL_VERSION}-linux-${ARCH}.tar.gz
rm -f crictl-${CRICTL_VERSION}-linux-${ARCH}.tar.gz
```

### 3.2. Настройка crictl для containerd

Создайте конфиг `/etc/crictl.yaml`, чтобы `crictl` знал, куда подключаться:

```bash
cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

### 3.3. (Опционально) Автодополнение

```bash
crictl completion bash | sudo tee /etc/bash_completion.d/crictl > /dev/null
```

---

## 4. Проверка

### 4.1. Версии компонентов

```bash
kubeadm version
kubelet --version
kubectl version --client
crictl --version
```

Ожидаемо: все показывают `v1.36.x`.

### 4.2. Статус kubelet

```bash
systemctl status kubelet
```

Ожидаемо: `active (running)` или `activating (auto-restart)` — до `kubeadm init` это нормально. Проверить причину:

```bash
journalctl -u kubelet -n 30 --no-pager
```

Типичное сообщение до инициализации кластера:

```
failed to load kubelet config file /var/lib/kubelet/config.yaml
```

Это ожидаемо — конфиг появится после `kubeadm init`/`kubeadm join`.

### 4.3. Проверка crictl

```bash
sudo crictl info
```

Должен вернуть JSON с информацией о containerd. Если ошибка подключения — проверьте:

```bash
sudo systemctl status containerd
ls -la /run/containerd/containerd.sock
cat /etc/crictl.yaml
```

### 4.4. Проверка версии CRI

```bash
sudo crictl version
```

Ожидаемо:

```
Version:  0.1.0
RuntimeName:  containerd
RuntimeVersion:  <версия containerd 2.x>
RuntimeApiVersion:  v1
```

> **Напоминание:** для Kubernetes 1.36 рекомендуется containerd **2.x** (например, 2.2.x). Если у вас containerd 1.7.x — проверьте совместимость с выбранной версией k8s перед `kubeadm init`.