# 创建pv 

```bash
kubectl create -f https://raw.githubusercontent.com/todaygood/k8s-lab/master/volumes/nfs/nfs-pv.yaml

[root@k8s1 ~]# kubectl get pv
NAME      CAPACITY   ACCESSMODES   RECLAIMPOLICY   STATUS    CLAIM                 STORAGECLASS   REASON    AGE
pv0003    5Gi        RWO           Retain          Bound     default/pvc-nfs0003                            47m
```
如成功，STATUS是Bound状态。

# 创建pod 
```bash
kubectl create -f https://raw.githubusercontent.com/todaygood/k8s-lab/master/volumes/nfs/pod_use_nfs_volume.yaml

[root@k8s0 ~]# kubectl get pods
NAME                          READY     STATUS    RESTARTS   AGE
counter-sidecar               3/3       Running   7          251d
frontend-bk13t                1/1       Running   2          252d
frontend-s73n6                1/1       Running   2          252d
pod-use-nfs-volume            1/1       Running   0          59m
test-pd                       1/1       Running   2          224d
web-server-3645659866-0268n   0/1       Pending   0          225d
web-server-3645659866-2b8nk   0/1       Pending   0          225d
web-server-3645659866-rt255   0/1       Pending   0          225d
[root@k8s0 ~]# kubectl get pvc
NAME          STATUS    VOLUME    CAPACITY   ACCESSMODES   STORAGECLASS   AGE
pvc-nfs0003   Bound     pv0003    5Gi        RWO                          1h

```
创建pod，在yaml配置文件中设定了pvc, pvc会自动创建的。

# 查看pod中的nfs目录

```bash
[root@k8s0 ~]# kubectl exec -it pod-use-nfs-volume -- /bin/bash
root@pod-use-nfs-volume:/# ls
bin   dev  home  lib64  mnt  proc  run   srv  tmp  var
boot  etc  lib   media  opt  root  sbin  sys  usr

root@pod-use-nfs-volume:/var/www/html# ls opt/nfsroot/
Readme.md  Readme.md~  hello  recover-data.sh
```
# 访问这个pod 

## http web 

### step1： find pod's ip 
```bash
[root@k8s0 ~]# kubectl get pods
NAME                          READY     STATUS    RESTARTS   AGE
counter-sidecar               3/3       Running   7          251d
frontend-bk13t                1/1       Running   2          252d
frontend-s73n6                1/1       Running   2          252d
pod-use-nfs-volume            1/1       Running   0          45m
test-pd                       1/1       Running   2          224d
web-server-3645659866-0268n   0/1       Pending   0          225d
web-server-3645659866-2b8nk   0/1       Pending   0          225d
web-server-3645659866-rt255   0/1       Pending   0          225d
[root@k8s0 ~]# kubectl describe pod pod-use-nfs-volume
Name:           pod-use-nfs-volume
Namespace:      default
Node:           k8s2/192.168.122.26
Start Time:     Sun, 08 Jul 2018 09:27:32 +0800
Labels:         <none>
Annotations:    <none>
Status:         Running
IP:             10.233.68.21
```
### step2: curl pod ip 
```bash
[root@k8s0 ~]# curl http://10.233.68.21 
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

## nginx的html主页面放在了哪里？
一般/var/www/html/存放index.html, 为何我们将nfs volume mount到/var/www/html之后仍能访问到主页面？
因为nginx这个image是将html放在//usr/share/nginx/html目录。
```bash
[root@k8s0 ~]# kubectl exec -it pod-use-nfs-volume -- bash
root@pod-use-nfs-volume:/# 

root@pod-use-nfs-volume:/usr/share/nginx/html# pwd
/usr/share/nginx/html
root@pod-use-nfs-volume:/usr/share/nginx/html# cat index.html 
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

