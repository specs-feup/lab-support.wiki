Linux-related stuff

## Mounting permanent disk for all users

Locate the partition and add to fstab ([source](https://askubuntu.com/questions/547965/mounting-external-hard-disk-for-all-users-at-start-up-in-ubuntu-14-04))

* Uses `disks` (or `blkid`) to check which partition you want to mount and copy the UUID
* Create folder for mounting point (e.g., `/tera-linux`)
* Give proper R/W permissions for all users, `chmod -R 777 /tera-linux`
* Edit fstab, `nano /etc/fstab`
* Adds a line such as `UUID=<UUID>    /tera-linux/    ext4         auto,user,rw 0 0`
* Reboot

Important: if the partition is LVM, you should not use UUID ([solution](https://xan.manning.io/2017/05/29/best-practice-for-mounting-an-lvm-logical-volume-with-etc-fstab.html))