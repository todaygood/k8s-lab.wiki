# 使用emptyDir 
   emptyDir类型的Volume在Pod分配到Node上时被创建，Kubernetes会在Node上自动分配一个目录，因此无需指定宿主机Node上对应的目录文件。 这个目录的初始内容为空，当Pod从Node上移除时，emptyDir中的数据会被永久删除。

   emptyDir Volume主要用于某些应用程序无需永久保存的临时目录，多个容器的共享目录等。

   emptyDir可以在pod中直接定义使用。

```bash
kubectl create -f https://raw.githubusercontent.com/todaygood/k8s-lab/master/volumes/emptyDir/emptyDir.yml

[root@k8s0 ~]# kubectl get pods
NAME                          READY     STATUS    RESTARTS   AGE
counter-sidecar               3/3       Running   7          252d
frontend-bk13t                1/1       Running   2          252d
frontend-s73n6                1/1       Running   2          252d
pod-use-nfs-volume            1/1       Running   0          6h
test-pd                       1/1       Running   2          224d
web-server-3645659866-0268n   0/1       Pending   0          225d
web-server-3645659866-2b8nk   0/1       Pending   0          225d
web-server-3645659866-rt255   0/1       Pending   0          225d

```
注意：emptyDir是volume的一种，但不是PersistentVolume,不能通过`kubectl get pv`命令查询出来。

# 写这个dirtory 
```bash
[root@k8s0 ~]# kubectl exec test-pd -it -- bash
root@test-pd:/# ls
bin   cache  etc   lib    media  opt   root  sbin  sys  usr
boot  dev    home  lib64  mnt    proc  run   srv   tmp  var
root@test-pd:/# cd /cache/
root@test-pd:/cache# ls
root@test-pd:/cache# echo "hello" > hello
root@test-pd:/cache# 
```

## 找到uid 
```bash
[root@k8s0 ~]# kubectl get pod test-pd -o yaml |grep uid 
  uid: 14a81d19-d1e2-11e7-aa76-52540036bd27
[root@k8s0 ~]# kubectl get pod test-pd -o yaml |grep node -i 
  nodeName: k8s1
```
在k8s1节点的对应目录下
```bash
[root@k8s1 ~]# cd /var/lib/kubelet/
[root@k8s1 kubelet]# ls
plugins  pods
[root@k8s1 kubelet]# cd pods/
[root@k8s1 pods]# ls
14a81d19-d1e2-11e7-aa76-52540036bd27  98d328cf-663c-11e7-9633-5254006c8fc9  cf3a87789a1b38d25c8f7b9aa24d2220
64df9a13a06cb196e1dbcb4e9daa7b9d      bf901a0b149089706e3a505c6d1811be
97d43840-bbe8-11e7-a390-52540064eee3  ce96cae9093d01b526c5a685f1ce521f
[root@k8s1 pods]# ls 14a81d19-d1e2-11e7-aa76-52540036bd27
containers  etc-hosts  plugins  volumes
[root@k8s1 pods]# cd 14a81d19-d1e2-11e7-aa76-52540036bd27/volumes/
[root@k8s1 volumes]# ls
kubernetes.io~empty-dir  kubernetes.io~secret
[root@k8s1 volumes]# ls kubernetes.io~empty-dir/
cache-volume
[root@k8s1 volumes]# cd kubernetes.io~empty-dir/cache-volume/
[root@k8s1 cache-volume]# ls
hello
[root@k8s1 cache-volume]# cat hello 
hello
```
