
https://www.howtoforge.com/tutorial/setting-up-an-nfs-server-and-client-on-centos-7/

This was needed to get the clients working
/home           10.176.80.123/24(rw,sync,no_root_squash,no_subtree_check)
/var/nfs        10.176.80.123/24(rw,sync,no_subtree_check)