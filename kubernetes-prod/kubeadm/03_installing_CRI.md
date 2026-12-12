# Установка CRI

## Содержание

- [Containerd](#containerd)
- [Установка runc](#установка-runc)
- [Установка CNI плагинов](#установка-cni-плагинов)
- [Завершающая проверка](#завершающая-проверка)

## Containerd

Официальная документация: https://github.com/containerd/containerd/blob/main/docs/getting-started.md

### 1. Установка containerd

#### Скачивание и проверка

Перейдите на https://github.com/containerd/containerd/releases и выберите актуальную версию (здесь для примера 2.4.3)

```bash
wget https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-2.4.3-linux-amd64.tar.gz
wget https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-2.4.3-linux-amd64.tar.gz.sha256sum
```

Проверьте SHA256:

```bash
sha256sum -c containerd-2.4.3-linux-amd64.tar.gz.sha256sum
# Должно быть: OK
```

#### Установка бинарников

Распакуйте архив в `/usr/local` 

```bash
sudo tar -C /usr/local -xzvf containerd-2.4.3-linux-amd64.tar.gz
```

#### Создание базового конфига

Это обязательный шаг, без него containerd не запустится. Создайте каталог и сгенерируйте конфигурацию по умолчанию:

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
```

Если команда `containerd` ещё не в `PATH`, используйте полный путь: `/usr/local/bin/containerd config default`.

#### Настройка systemd cgroup driver (важно для Kubernetes)

Если containerd будет использоваться с Kubernetes, обязательно включите драйвер systemd в конфиге:

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
```

И убедитесь, что плагин CRI включён (обычно по умолчанию `plugins."io.containerd.grpc.v1.cri"` есть).

#### Установка systemd-юнита

Скачайте официальный файл службы:

```bash
sudo curl -o /usr/local/lib/systemd/system/containerd.service https://raw.githubusercontent.com/containerd/containerd/main/containerd.service
```

Если каталог `/usr/local/lib/systemd/system` не существует, создайте его:

```bash
sudo mkdir -p /usr/local/lib/systemd/system
```

Перезагрузите демон systemd и запустите containerd:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now containerd
```

Проверьте статус:

```bash
sudo systemctl status containerd
```

## Установка runc

Скачайте бинарник с https://github.com/opencontainers/runc/releases (выберите последний стабильный, например 1.6.0):

```bash
wget https://github.com/opencontainers/runc/releases/download/v1.6.0/runc.amd64
```

Проверьте SHA256 и установите в `/usr/local/sbin`:

```bash
# SHA256-файл обычно есть рядом на странице релиза
wget https://github.com/opencontainers/runc/releases/download/v1.6.0/runc.amd64.sha256sum
sha256sum -c runc.amd64.sha256sum
sudo install -m 755 runc.amd64 /usr/local/sbin/runc
```

## Установка CNI плагинов

Скачайте архив с https://github.com/containernetworking/plugins/releases (например, v1.10.0):

```bash
wget https://github.com/containernetworking/plugins/releases/download/v1.10.0/cni-plugins-linux-amd64-v1.10.0.tgz
```

Создайте каталог и распакуйте:

```bash
sudo mkdir -p /opt/cni/bin
sudo tar -C /opt/cni/bin -xzvf cni-plugins-linux-amd64-v1.10.0.tgz
```

## Завершающая проверка

Убедитесь, что все компоненты работают:

```bash
# runc
/usr/local/sbin/runc --version

# containerd
sudo ctr version

# CNI (просто листинг плагинов)
ls /opt/cni/bin
```

Теперь containerd полностью готов к использованию, в том числе как контейнерный рантайм для Kubernetes (с настройкой `SystemdCgroup = true`).