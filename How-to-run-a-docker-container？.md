# deep into libcontainer source code

## all namespaces 
pid, net ,uts( hostname,domain name ),ipc ,mnt,user

6大namespace , 单独的XX 视图不影响host system.

## net namespace 

### lsns 
Note that lsns reads information directly from the /proc filesystem and  for  non-root  users  it  may  return incomplete  information.   The  current  /proc filesystem may be unshared and affected by a PID namespace (see unshare --mount-proc for more details).  lsns is not able to see persistent namespaces without processes where  the namespace instance is held by a bind mount to /proc/pid/ns/type.


### nsenter 

Starting from Docker 1.3 you can use Docker exec to enter a Docker container. Example:

`docker exec -it CONTAINER_NAME /bin/bash`


There are differences between nsenter and docker exec; namely, nsenter doesn't enter the cgroups, and therefore evades resource limitations. The potential benefit of this would be debugging and external audit, but for remote access, docker exec is the current recommended approach.

from https://github.com/jpetazzo/nsenter

### unshare 
run program with some namespaces unshared from parent.Unshares the indicated namespaces from the parent process and then executes the specified program.  The namespaces to be unshared are indicated via options.

### mount --make-share 
sharing mount 

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/storage_administration_guide/sect-using_the_mount_command-mounting-bind#

slave mount 




