```bash
alien@node1:~$ sudo kubeadm upgrade plan
[preflight] Running pre-flight checks.
[upgrade/config] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[upgrade/config] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
[upgrade] Running cluster health checks
[upgrade] Fetching available versions to upgrade to
[upgrade/versions] Cluster version: 1.36.0
[upgrade/versions] kubeadm version: v1.37.4
[upgrade/versions] Target version: v1.37.4
[upgrade/versions] Latest version in the v1.36 series: v1.36.8

Components that must be upgraded manually after you have upgraded the control plane with 'kubeadm upgrade apply':
COMPONENT   NODE      CURRENT   TARGET

Upgrade to the latest version in the v1.36 series:

COMPONENT                 NODE      CURRENT   TARGET
kube-apiserver            node1     v1.36.0   v1.36.8
kube-controller-manager   node1     v1.36.0   v1.36.8
kube-scheduler            node1     v1.36.0   v1.36.8
kube-proxy                          1.36.0    v1.36.8
CoreDNS                             v1.14.2   v1.14.6
etcd                      node1     3.6.8-0   3.7.0-0

You can now apply the upgrade by executing the following command:

        kubeadm upgrade apply v1.36.8

_____________________________________________________________________

Components that must be upgraded manually after you have upgraded the control plane with 'kubeadm upgrade apply':
COMPONENT   NODE      CURRENT   TARGET
kubelet     node1     v1.36.8   v1.37.4
kubelet     node2     v1.36.8   v1.37.4
kubelet     node3     v1.36.8   v1.37.4

Upgrade to the latest stable version:

COMPONENT                 NODE      CURRENT   TARGET
kube-apiserver            node1     v1.36.0   v1.37.4
kube-controller-manager   node1     v1.36.0   v1.37.4
kube-scheduler            node1     v1.36.0   v1.37.4
kube-proxy                          1.36.0    v1.37.4
CoreDNS                             v1.14.2   v1.14.6
etcd                      node1     3.6.8-0   3.7.0-0

You can now apply the upgrade by executing the following command:

        kubeadm upgrade apply v1.37.4

_____________________________________________________________________


The table below shows the current state of component configs as understood by this version of kubeadm.
Configs that have a "yes" mark in the "MANUAL UPGRADE REQUIRED" column require manual config upgrade or
resetting to kubeadm defaults before a successful upgrade can be performed. The version to manually
upgrade to is denoted in the "PREFERRED VERSION" column.

API GROUP                 CURRENT VERSION   PREFERRED VERSION   MANUAL UPGRADE REQUIRED
kubeproxy.config.k8s.io   v1alpha1          v1alpha1            no
kubelet.config.k8s.io     v1beta1           v1beta1             no
_____________________________________________________________________
```