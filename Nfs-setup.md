
https://www.howtoforge.com/tutorial/setting-up-an-nfs-server-and-client-on-centos-7/

client:
mount 10.176.80.123:/home /mnt/nfs/home
mount 10.176.80.123:/var/nfs /mnt/nfs/var/nfs

This was needed to get the clients working
/home           10.176.80.123/24(rw,sync,no_root_squash,no_subtree_check)
/var/nfs        10.176.80.123/24(rw,sync,no_subtree_check)