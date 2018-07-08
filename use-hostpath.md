# use hostpath
A hostPath volume mounts a file or directory from the host node’s filesystem into your Pod. This is not something that most Pods will need, but it offers a powerful escape hatch for some applications.

For example, some uses for a hostPath are:

- running a Container that needs access to Docker internals; use a hostPath of /var/lib/docker
- running cAdvisor in a Container; use a hostPath of /sys
- allowing a Pod to specify whether a given hostPath should exist prior to the Pod running, whether it should be created, and what it should exist as

```bash
kubectl create -f hostpath.yaml

[root@k8s0 ~]# kubectl get pods
NAME                          READY     STATUS    RESTARTS   AGE
counter-sidecar               3/3       Running   7          252d
frontend-bk13t                1/1       Running   2          252d
frontend-s73n6                1/1       Running   2          252d
pod-use-nfs-volume            1/1       Running   0          7h
pod-with-host-path            1/1       Running   0          37s
test-pd                       1/1       Running   2          224d
web-server-3645659866-0268n   0/1       Pending   0          225d
web-server-3645659866-2b8nk   0/1       Pending   0          225d
web-server-3645659866-rt255   0/1       Pending   0          225d
```



# verify 

## check pod info

```bash
[root@k8s0 ~]# kubectl get pod pod-with-host-path -o yaml | grep -C 5 mount 
        cpu: 100m
        memory: 10Mi
    terminationMessagePath: /dev/termination-log
    terminationMessagePolicy: File
    volumeMounts:
    - mountPath: /hostpath
      name: vol-hostpath
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: default-token-x96cb
      readOnly: true
  dnsPolicy: ClusterFirst
  nodeName: k8s1
  restartPolicy: Always
```

## check the directory 

```bash
[root@k8s0 ~]# kubectl exec pod-with-host-path -it -- bash
root@pod-with-host-path:/# ls
bin   dev  home      lib    media  opt   root  sbin  sys  usr
boot  etc  hostpath  lib64  mnt    proc  run   srv   tmp  var
root@pod-with-host-path:/# cd hostpath/
root@pod-with-host-path:/hostpath# ls
block  class  devices   fs          kernel  power
bus    dev    firmware  hypervisor  module
root@pod-with-host-path:/hostpath# cd fs/
root@pod-with-host-path:/hostpath/fs# ls
cgroup  pstore  selinux  xfs
root@pod-with-host-path:/hostpath/fs# cd ..
root@pod-with-host-path:/hostpath# ls
block  class  devices   fs          kernel  power
bus    dev    firmware  hypervisor  module
root@pod-with-host-path:/hostpath# cd /hostpath/kernel/           
root@pod-with-host-path:/hostpath/kernel# ls
boot_params  iommu_groups        mm             security       vmcoreinfo
config       kexec_crash_loaded  notes          slab
debug        kexec_crash_size    profiling      uevent_helper
fscaps       kexec_loaded        rcu_expedited  uevent_seqnum
root@pod-with-host-path:/hostpath/kernel# cat slab/
Display all 269 possibilities? (y or n)
root@pod-with-host-path:/hostpath/kernel# cat vmcoreinfo 
1e64bc0 1000
root@pod-with-host-path:/hostpath/kernel# 
```
