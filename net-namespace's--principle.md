# net namespace 


## 操作 net namespace
http://man7.org/linux/man-pages/man8/ip-netns.8.html

1. 对所有的namespace发命令
```bash
[root@cloud-12-01 ~]# ip -all netns exec ls 

netns: qrouter-74edb777-78a6-44f0-b6a1-be0d45778377
admin-openrc.Production.sh	hostname.log		       net.sh		 tianb

netns: qrouter-297e9a97-bcac-446e-a3d3-bb1636948cb4
admin-openrc.Production.sh	hostname.log		       net.sh		 tianb

```