## USB Disk configuration
fdisk -l

cfdisk

/etc/fstab
/dev/sda1       /media/disk1    ext4    defaults,noatime,acl  0       3

## Rights management
cd /media/disk1
chmod g+rwxs disk1
setfacl -Rdm u::rwx,g::rwx,o::--- disk1


## Directory creation

## Pyload installation

## Minidlna installation

## Raspadmin installation

