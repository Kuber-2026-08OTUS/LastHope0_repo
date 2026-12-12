alien@node1:~$ kubectl get nodes -o wide
NAME    STATUS   ROLES           AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION              CONTAINER-RUNTIME
node1   Ready    control-plane   28m   v1.37.4   192.168.1.101   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.4.3
node2   Ready    <none>          24m   v1.37.4   192.168.1.102   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.4.3
node3   Ready    <none>          24m   v1.37.4   192.168.1.103   <none>        Ubuntu 24.04.4 LTS   6.8.0-124-generic (amd64)   containerd://2.4.3