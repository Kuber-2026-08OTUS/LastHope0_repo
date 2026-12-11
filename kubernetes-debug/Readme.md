# Домашнее задание: отладка distroless-пода через `kubectl debug` (minikube)

## Предварительные требования

- Установлены `minikube`, `kubectl`, `curl`.
- Доступ к registry `docker.io` (образы `kyos0109/nginx-distroless`, `busybox:1.36`, `nicolaka/netshoot`).

Запуск кластера:

```powershell
minikube start
```

## 1. Манифест пода с distroless-образом

 `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-distroless
  labels:
    app: nginx-distroless
spec:
  containers:
    - name: nginx-distroless
      image: kyos0109/nginx-distroless
      ports:
        - containerPort: 80
          name: http
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
        limits:
          cpu: "500m"
          memory: "128Mi"
```

Примените манифест:

```powershell
kubectl apply -f distroless-pod.yaml
```

Дождитесь статуса `Running`:

```powershell
kubectl get pod nginx-distroless -o wide -w
```

Проверьте, что образ действительно distroless (shell отсутствует):

```powershell
kubectl exec -it nginx-distroless -- /bin/sh
```

Ожидаемая ошибка (это **нормально**, подтверждает distroless):

```
OCI runtime exec failed: exec failed: unable to start container process:
exec: "/bin/sh": stat /bin/sh: no such file or directory: unknown
command terminated with exit code 126
```

## 2. Эфемерный контейнер с доступом к PID namespace основного контейнера

Запуск эфемерного контейнера:

```powershell
kubectl debug -it nginx-distroless --image=busybox:1.36 --target=nginx-distroless -- sh
```

### Проверка доступа к PID namespace

Внутри отладочного контейнера:

```sh
ps aux
```

Пример вывода — видны процессы **основного** контейнера nginx:

```
PID   USER     TIME  COMMAND
    1 root      0:00 nginx: master process nginx -g daemon off;
    7 101       0:00 nginx: worker process
   38 root      0:00 bash
   45 root      0:00 sh
   51 root      0:00 ps aux
```


## 3. Доступ к файловой системе отлаживаемого контейнера

Из эфемерного контейнера, через `/proc/<pid>/root` (корень mount namespace процесса nginx):

```sh
ls -la /proc/1/root/etc/nginx
```

Ожидаемый вывод:

```
total 48
drwxr-xr-x    3 root     root          4096 Oct  5  2020 .
drwxr-xr-x    1 root     root          4096 Dec  9 17:02 ..
drwxr-xr-x    2 root     root          4096 Oct  5  2020 conf.d
-rw-r--r--    1 root     root          1007 Apr 21  2020 fastcgi_params
-rw-r--r--    1 root     root          2837 Apr 21  2020 koi-utf
-rw-r--r--    1 root     root          2223 Apr 21  2020 koi-win
-rw-r--r--    1 root     root          5231 Apr 21  2020 mime.types
lrwxrwxrwx    1 root     root            22 Apr 21  2020 modules -> /usr/lib/nginx/modules
-rw-r--r--    1 root     root           643 Apr 21  2020 nginx.conf
-rw-r--r--    1 root     root           636 Apr 21  2020 scgi_params
-rw-r--r--    1 root     root           664 Apr 21  2020 uwsgi_params
-rw-r--r--    1 root     root          3610 Apr 21  2020 win-utf
```

Доказательство, что это именно ФС nginx, а не busybox (в busybox `/etc/nginx` отсутствует):

```sh
ls /etc/nginx 2>&1
# ls: /etc/nginx: No such file or directory

ls /proc/1/root/etc/nginx
# conf.d  fastcgi_params  ...  nginx.conf  ...
```

## 4. Запуск `tcpdump` в отладочном контейнере

```powershell
kubectl debug -it nginx-distroless --image=nicolaka/netshoot --target=nginx-distroless -- bash
```

Внутри netshoot:

```sh
tcpdump -nn -i any -e port 80
```

`tcpdump` запустится и будет слушать трафик на всех интерфейсах (`-i any`), без резолва имён (`-nn`), с link-layer заголовками (`-e`), только порт 80.


**Оставьте эту сессию открытой** — она будет перехватывать пакеты, пока вы выполняете шаг 5 в другом терминале.

---

## 5. Генерация сетевых обращений к nginx и фиксация пакетов

В **новом** терминале (не закрывая `tcpdump`) сгенерируйте несколько запросов к nginx.

В сессии netshoot (в **другом** окне, не в том, где `tcpdump`) выполните:

```sh
kubectl debug -it nginx-distroless --image=nicolaka/netshoot --target=nginx-distroless -- bash
curl -sI http://localhost:80
curl -sI http://localhost:80/healthz
curl -sI http://127.0.0.1:80/
```

> `localhost` из отладочного контейнера — это тот же loopback, что у nginx, т.к. **network namespace общий** в поде.

### Ожидаемый вывод `tcpdump` (в сессии netshoot)

```
17:35:06.921008 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv6 (0x86dd), length 100: ::1.38738 > ::1.80: Flags [S], seq 3098228748, win 65476, options [mss 65476,sackOK,TS val 3105213589 ecr 0,nop,wscale 10], length 0
17:35:06.921041 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv6 (0x86dd), length 80: ::1.80 > ::1.38738: Flags [R.], seq 0, ack 3098228749, win 0, length 0
17:35:06.921097 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 80: 127.0.0.1.55056 > 127.0.0.1.80: Flags [S], seq 1035080268, win 65495, options [mss 65495,sackOK,TS val 1367380552 ecr 0,nop,wscale 10], length 0
17:35:06.921105 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 80: 127.0.0.1.80 > 127.0.0.1.55056: Flags [S.], seq 4099037008, ack 1035080269, win 65483, options [mss 65495,sackOK,TS val 1505029632 ecr 1367380552,nop,wscale 10], length 0
17:35:06.921112 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55056 > 127.0.0.1.80: Flags [.], ack 1, win 64, options [nop,nop,TS val 1367380552 ecr 1505029632], length 0
17:35:06.921182 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 146: 127.0.0.1.55056 > 127.0.0.1.80: Flags [P.], seq 1:75, ack 1, win 64, options [nop,nop,TS val 1367380552 ecr 1505029632], length 74: HTTP: HEAD / HTTP/1.1
17:35:06.921187 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.80 > 127.0.0.1.55056: Flags [.], ack 75, win 64, options [nop,nop,TS val 1505029632 ecr 1367380552], length 0
17:35:06.921545 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 310: 127.0.0.1.80 > 127.0.0.1.55056: Flags [P.], seq 1:239, ack 75, win 64, options [nop,nop,TS val 1505029633 ecr 1367380552], length 238: HTTP: HTTP/1.1 200 OK
17:35:06.921568 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55056 > 127.0.0.1.80: Flags [.], ack 239, win 64, options [nop,nop,TS val 1367380553 ecr 1505029633], length 0
17:35:06.921723 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55056 > 127.0.0.1.80: Flags [F.], seq 75, ack 239, win 64, options [nop,nop,TS val 1367380553 ecr 1505029633], length 0
17:35:06.921776 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.80 > 127.0.0.1.55056: Flags [F.], seq 239, ack 76, win 64, options [nop,nop,TS val 1505029633 ecr 1367380553], length 0
17:35:06.921790 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55056 > 127.0.0.1.80: Flags [.], ack 240, win 64, options [nop,nop,TS val 1367380553 ecr 1505029633], length 0
17:35:06.926116 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv6 (0x86dd), length 100: ::1.38742 > ::1.80: Flags [S], seq 463469896, win 65476, options [mss 65476,sackOK,TS val 4103617769 ecr 0,nop,wscale 10], length 0
17:35:06.926120 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv6 (0x86dd), length 80: ::1.80 > ::1.38742: Flags [R.], seq 0, ack 463469897, win 0, length 0
17:35:06.926160 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 80: 127.0.0.1.55066 > 127.0.0.1.80: Flags [S], seq 3008485112, win 65495, options [mss 65495,sackOK,TS val 3823722304 ecr 0,nop,wscale 10], length 0
17:35:06.926165 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 80: 127.0.0.1.80 > 127.0.0.1.55066: Flags [S.], seq 716613653, ack 3008485113, win 65483, options [mss 65495,sackOK,TS val 3033061701 ecr 3823722304,nop,wscale 10], length 0
17:35:06.926170 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55066 > 127.0.0.1.80: Flags [.], ack 1, win 64, options [nop,nop,TS val 3823722304 ecr 3033061701], length 0
17:35:06.926216 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 153: 127.0.0.1.55066 > 127.0.0.1.80: Flags [P.], seq 1:82, ack 1, win 64, options [nop,nop,TS val 3823722304 ecr 3033061701], length 81: HTTP: HEAD /healthz HTTP/1.1
17:35:06.926236 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.80 > 127.0.0.1.55066: Flags [.], ack 82, win 64, options [nop,nop,TS val 3033061701 ecr 3823722304], length 0
17:35:06.926756 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 227: 127.0.0.1.80 > 127.0.0.1.55066: Flags [P.], seq 1:156, ack 82, win 64, options [nop,nop,TS val 3033061702 ecr 3823722304], length 155: HTTP: HTTP/1.1 404 Not Found
17:35:06.926776 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55066 > 127.0.0.1.80: Flags [.], ack 156, win 64, options [nop,nop,TS val 3823722305 ecr 3033061702], length 0
17:35:06.926915 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55066 > 127.0.0.1.80: Flags [F.], seq 82, ack 156, win 64, options [nop,nop,TS val 3823722305 ecr 3033061702], length 0
17:35:06.926958 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.80 > 127.0.0.1.55066: Flags [F.], seq 156, ack 83, win 64, options [nop,nop,TS val 3033061702 ecr 3823722305], length 0
17:35:06.926969 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55066 > 127.0.0.1.80: Flags [.], ack 157, win 64, options [nop,nop,TS val 3823722305 ecr 3033061702], length 0
17:35:06.930760 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 80: 127.0.0.1.55082 > 127.0.0.1.80: Flags [S], seq 570101910, win 65495, options [mss 65495,sackOK,TS val 1051891633 ecr 0,nop,wscale 10], length 0
17:35:06.930766 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 80: 127.0.0.1.80 > 127.0.0.1.55082: Flags [S.], seq 3282562528, ack 570101911, win 65483, options [mss 65495,sackOK,TS val 439968145 ecr 1051891633,nop,wscale 10], length 0
17:35:06.930772 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55082 > 127.0.0.1.80: Flags [.], ack 1, win 64, options [nop,nop,TS val 1051891633 ecr 439968145], length 0
17:35:06.930817 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 146: 127.0.0.1.55082 > 127.0.0.1.80: Flags [P.], seq 1:75, ack 1, win 64, options [nop,nop,TS val 1051891633 ecr 439968145], length 74: HTTP: HEAD / HTTP/1.1
17:35:06.930826 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.80 > 127.0.0.1.55082: Flags [.], ack 75, win 64, options [nop,nop,TS val 439968145 ecr 1051891633], length 0
17:35:06.930863 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 310: 127.0.0.1.80 > 127.0.0.1.55082: Flags [P.], seq 1:239, ack 75, win 64, options [nop,nop,TS val 439968145 ecr 1051891633], length 238: HTTP: HTTP/1.1 200 OK
17:35:06.930884 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55082 > 127.0.0.1.80: Flags [.], ack 239, win 64, options [nop,nop,TS val 1051891633 ecr 439968145], length 0
17:35:06.931039 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55082 > 127.0.0.1.80: Flags [F.], seq 75, ack 239, win 64, options [nop,nop,TS val 1051891633 ecr 439968145], length 0
17:35:06.931079 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.80 > 127.0.0.1.55082: Flags [F.], seq 239, ack 76, win 64, options [nop,nop,TS val 439968145 ecr 1051891633], length 0
17:35:06.931088 lo    In  ifindex 1 00:00:00:00:00:00 ethertype IPv4 (0x0800), length 72: 127.0.0.1.55082 > 127.0.0.1.80: Flags [.], ack 240, win 64, options [nop,nop,TS val 1051891633 ecr 439968145], length 0
```
---

## 6. Отладочный под для ноды и доступ к логам пода

### 6.1. Создание отладочного пода для ноды

```powershell
kubectl debug node/minikube -it --image=busybox:1.36 -- sh
```

Внутри отладочного пода:

```sh
ls -la /host
```

Пример вывода (фрагмент):

```
total 84
drwxr-xr-x    1 root     root          4096 Dec  9 16:56 .
drwxr-xr-x    1 root     root          4096 Dec  9 17:39 ..
-rwxr-xr-x    1 root     root             0 Dec  9 16:56 .dockerenv
-rw-r--r--    1 root     root          7976 Sep  1 18:03 CHANGELOG
lrwxrwxrwx    1 root     root             7 Jul 13 00:00 bin -> usr/bin
drwxr-xr-x    2 root     root          4096 Jul  2 19:05 boot
drwxr-xr-x    2 root     root          4096 Dec  9 16:56 data
drwxr-xr-x   11 root     root          3440 Dec  9 16:56 dev
drwxr-xr-x    1 root     root          4096 Dec  9 16:56 etc
drwxr-xr-x    1 root     root          4096 Sep  1 18:14 home
-rw-r--r--    1 root     root            96 Sep  1 18:14 kic.txt
drwxr-xr-x    1 root     root          4096 Dec  9 16:56 kind
lrwxrwxrwx    1 root     root             7 Jul 13 00:00 lib -> usr/lib
lrwxrwxrwx    1 root     root             9 Jul 13 00:00 lib64 -> usr/lib64
drwxr-xr-x    2 root     root          4096 Jul 13 00:00 media
drwxr-xr-x    2 root     root          4096 Jul 13 00:00 mnt
drwxr-xr-x    1 root     root          4096 Dec  9 16:56 opt
dr-xr-xr-x  433 root     root             0 Dec  9 16:56 proc
drwx------    1 root     root          4096 Dec  9 16:56 root
drwxr-xr-x   19 root     root           460 Dec  9 16:56 run
lrwxrwxrwx    1 root     root             8 Jul 13 00:00 sbin -> usr/sbin
drwxr-xr-x    2 root     root          4096 Jul 13 00:00 srv
dr-xr-xr-x   13 root     root             0 Dec  9 16:56 sys
drwxrwxrwt    5 root     root           140 Dec  9 17:39 tmp
drwxr-xr-x    1 root     root          4096 Jul 13 00:00 usr
drwxr-xr-x   14 root     root          4096 Dec  9 16:56 var
-rw-r--r--    1 root     root           159 Sep  1 18:14 version.json
```

Проверка доступа к логам подов на ноде:

```sh
ls -la /host/var/log/pods/ | head
```

```
drwxr-xr-x  4 root root 4096 Dec  9 10:20 default_nginx-distroless_8f3c2a1b-...
drwxr-xr-x  4 root root 4096 Dec  9 10:10 kube-system_coredns-...
...
```

### 6.2. Получение логов пода `nginx-distroless`

через `/host/var/log/pods/`:

```sh
cat /host/var/log/pods/default_nginx-distroless_*/nginx-distroless/0.log
```

# 7 Отладка с помощью strace

Запуск отладочного контейнера
```sh
kubectl debug -it nginx-distroless --image=nicolaka/netshoot --target=nginx-distroless --share-processes -- bash
```

Запуск strace
```sh
strace -f -p 7 -s 200 -tt -T
```

Вывод
```sh
strace: Process 7 attached
17:44:22.076328 epoll_wait(8, [{events=EPOLLIN, data=0x7da8a9792010}], 512, -1) = 1 <16.069996>
17:44:38.145008 accept4(6, {sa_family=AF_INET, sin_port=htons(40186), sin_addr=inet_addr("127.0.0.1")}, [112 => 16], SOCK_NONBLOCK) = 3 <0.000072>
17:44:38.145356 epoll_ctl(8, EPOLL_CTL_ADD, 3, {events=EPOLLIN|EPOLLRDHUP|EPOLLET, data=0x7da8a97921e1}) = 0 <0.000071>
17:44:38.145732 epoll_wait(8, [{events=EPOLLIN, data=0x7da8a97921e1}], 512, 60000) = 1 <0.000104>
17:44:38.146071 recvfrom(3, "HEAD / HTTP/1.1\r\nHost: 127.0.0.1\r\nUser-Agent: curl/8.23.0\r\nAccept: */*\r\n\r\n", 1024, 0, NULL, NULL) = 74 <0.000076>
17:44:38.146433 stat("/usr/share/nginx/html/index.html", {st_mode=S_IFREG|0644, st_size=612, ...}) = 0 <0.000082>
17:44:38.146763 openat(AT_FDCWD, "/usr/share/nginx/html/index.html", O_RDONLY|O_NONBLOCK) = 11 <0.000081>
17:44:38.147074 fstat(11, {st_mode=S_IFREG|0644, st_size=612, ...}) = 0 <0.000085>
17:44:38.147412 writev(3, [{iov_base="HTTP/1.1 200 OK\r\nServer: nginx/1.18.0\r\nDate: Wed, 09 Dec 2026 17:44:38 GMT\r\nContent-Type: text/html\r\nContent-Length: 612\r\nLast-Modified: Tue, 21 Apr 2020 12:43:12 GMT\r\nConnection: keep-alive\r\nETag: \"5"..., iov_len=238}], 1) = 238 <0.000091>
17:44:38.147728 write(5, "127.0.0.1 - - [10/Dec/2026:01:44:38 +0800] \"HEAD / HTTP/1.1\" 200 0 \"-\" \"curl/8.23.0\" \"-\"\n", 89) = 89 <0.000073>
17:44:38.148031 close(11)               = 0 <0.000065>
17:44:38.148239 setsockopt(3, SOL_TCP, TCP_NODELAY, [1], 4) = 0 <0.000074>
17:44:38.148534 epoll_wait(8, [{events=EPOLLIN|EPOLLRDHUP, data=0x7da8a97921e1}], 512, 65000) = 1 <0.000075>
17:44:38.148887 recvfrom(3, "", 1024, 0, NULL, NULL) = 0 <0.000065>
17:44:38.149158 close(3)                = 0 <0.000103>
17:44:38.149415 epoll_wait(8, [{events=EPOLLIN, data=0x7da8a9792010}], 512, -1) = 1 <0.658686>
17:44:38.808371 accept4(6, {sa_family=AF_INET, sin_port=htons(47282), sin_addr=inet_addr("127.0.0.1")}, [112 => 16], SOCK_NONBLOCK) = 3 <0.000069>
17:44:38.808731 epoll_ctl(8, EPOLL_CTL_ADD, 3, {events=EPOLLIN|EPOLLRDHUP|EPOLLET, data=0x7da8a97921e0}) = 0 <0.000067>
17:44:38.809057 epoll_wait(8, [{events=EPOLLIN, data=0x7da8a97921e0}], 512, 60000) = 1 <0.000070>
17:44:38.809341 recvfrom(3, "HEAD / HTTP/1.1\r\nHost: 127.0.0.1\r\nUser-Agent: curl/8.23.0\r\nAccept: */*\r\n\r\n", 1024, 0, NULL, NULL) = 74 <0.000085>
17:44:38.809691 stat("/usr/share/nginx/html/index.html", {st_mode=S_IFREG|0644, st_size=612, ...}) = 0 <0.000067>
17:44:38.809995 openat(AT_FDCWD, "/usr/share/nginx/html/index.html", O_RDONLY|O_NONBLOCK) = 11 <0.000076>
17:44:38.810300 fstat(11, {st_mode=S_IFREG|0644, st_size=612, ...}) = 0 <0.000064>
17:44:38.810616 writev(3, [{iov_base="HTTP/1.1 200 OK\r\nServer: nginx/1.18.0\r\nDate: Wed, 09 Dec 2026 17:44:38 GMT\r\nContent-Type: text/html\r\nContent-Length: 612\r\nLast-Modified: Tue, 21 Apr 2020 12:43:12 GMT\r\nConnection: keep-alive\r\nETag: \"5"..., iov_len=238}], 1) = 238 <0.000101>
17:44:38.810964 write(5, "127.0.0.1 - - [10/Dec/2026:01:44:38 +0800] \"HEAD / HTTP/1.1\" 200 0 \"-\" \"curl/8.23.0\" \"-\"\n", 89) = 89 <0.000101>
17:44:38.811260 close(11)               = 0 <0.000089>
17:44:38.811506 setsockopt(3, SOL_TCP, TCP_NODELAY, [1], 4) = 0 <0.000061>
17:44:38.811780 epoll_wait(8, [{events=EPOLLIN|EPOLLRDHUP, data=0x7da8a97921e0}], 512, 65000) = 1 <0.000080>
17:44:38.812133 recvfrom(3, "", 1024, 0, NULL, NULL) = 0 <0.000084>
17:44:38.812383 close(3)                = 0 <0.000107>
17:44:38.812657 epoll_wait(8
```


### Итоговые команды (кратко)

```powershell
# 1. Манифест
kubectl apply -f distroless-pod.yaml

# 2. Эфемерный контейнер с доступом к PID namespace
kubectl debug -it nginx-distroless --image=busybox:1.36 --target=nginx-distroless --share-processes -- sh
#    внутри:
ps aux
ls -la /proc/1/root/etc/nginx

# 3. tcpdump (netshoot, т.к. в busybox нет tcpdump)
kubectl debug -it nginx-distroless --image=nicolaka/netshoot --target=nginx-distroless --share-processes -- bash
#    внутри:
tcpdump -nn -i any -e port 80
#    в другом терминале:
kubectl port-forward pod/nginx-distroless 8080:80
curl.exe -I http://localhost:8080

# 4. Отладочный под ноды + логи
kubectl debug node/minikube -it --image=busybox:1.36 -- sh
#    внутри:
cat /host/var/log/pods/default_nginx-distroless_*/nginx-distroless/0.log

# 5. Отладочный под + Strace
kubectl debug -it nginx-distroless --image=nicolaka/netshoot --target=nginx-distroless --share-processes -- bash

strace -f -p 7 -s 200 -tt -T
```