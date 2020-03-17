```
ssh-keygen -t rsa -C "root@kubernetes"
ssh-copy-id -i ~/.ssh/kubernetes root@kubernetes

sudo ssh-keygen -t rsa -C "root@kubernetes"
sudo ssh-copy-id -i ~/.ssh/kubernetes root@kubernetes


ansible kubernetes -m ping -vvv -u root --private-key=~/.ssh/kubernetes
```