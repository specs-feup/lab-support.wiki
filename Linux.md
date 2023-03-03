#Linux

Linux-related stuff

## Mounting permanent disk for all users

Locate the partition and add to fstab

* Uses `disks` (or `blkid`) to check which partition you want to mount and copy the UUID
* Create folder for mounting point (e.g., `/tera-linux`)
* Give proper R/W permissions for all users, `chmod -R 777 /tera-linux`
* Edit fstab, `nano /etc/fstab`
* Adds a line such as `UUID=<UUID> /tera-linux/    ext4         auto,user,rw 0 0`
* Reboot