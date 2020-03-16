'''
https://www.howtoforge.com/tutorial/setting-up-an-nfs-server-and-client-on-centos-7/

This was needed to get the clients working
/home           10.176.80.123/24(rw,sync,no_root_squash,no_subtree_check)
/var/nfs        10.176.80.123/24(rw,sync,no_subtree_check)

client:
mount 10.176.80.123:/home /mnt/nfs/home
mount 10.176.80.123:/var/nfs /mnt/nfs/var/nfs

vi /etc/fstab
10.176.80.123:/home /mnt/nfs/home nfs defaults 0 0
10.176.80.123:/var/nfs /mnt/nfs/var/nfs nfs defaults 0 0
'''