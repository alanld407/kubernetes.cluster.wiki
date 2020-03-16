https://www.techotopia.com/index.php/Adding_a_New_Disk_Drive_to_a_CentOS_System
https://www.howtoforge.com/tutorial/mount-ntfs-centos/
```
ls /dev/sd*

mkdir /disk1

mount /dev/sdb1 /disk1
mount -t msdos /dev/sdb1 /disk1

vi /etc/fstab
LABEL=/disk1         /disk1               ext3    defaults        1 2


$ vi /etc/fstab
/dev/sdb2 /newdrive ext4 defaults 0 0

#/dev/sdb1 on /disk1 type xfs (rw,relatime,attr2,inode64,noquota)

```