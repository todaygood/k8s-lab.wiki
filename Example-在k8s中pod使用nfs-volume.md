 

```bash
[root@k8s0 ~]# kubectl exec -it pod-use-nfs-volume -- /bin/bash
root@pod-use-nfs-volume:/# ls
bin   dev  home  lib64  mnt  proc  run   srv  tmp  var
boot  etc  lib   media  opt  root  sbin  sys  usr

root@pod-use-nfs-volume:/var/www/html# ls opt/nfsroot/
Readme.md  Readme.md~  hello  recover-data.sh
```


