```
kubernetes server:
ssh-keygen -t rsa -C "root@kubernetes" -f ~/.ssh/kubernetes
ssh-copy-id -i ~/.ssh/kubernetes root@kubernetes

sudo ssh-keygen -t rsa -C "root@kubernetes" -f ~/.ssh/kubernetes
sudo ssh-copy-id -i ~/.ssh/kubernetes root@kubernetes

clients:
sudo ssh-copy-id -i ~/.ssh/kubernetes root@worker-37ca16
sudo ssh-copy-id -i ~/.ssh/kubernetes root@worker-e21b7d
sudo ssh-copy-id -i ~/.ssh/kubernetes root@worker-e09a81

ansible:

ansible kubernetes -m ping -vvv -u root --private-key=~/.ssh/kubernetes
ansible kubernetes -a "ping -c 1 localhost" -vvv -u root --private-key=~/.ssh/kubernetes


ansible kubernetes -a "uname -a" -vvv -u root --private-key=~/.ssh/kubernetes


ansible-playbook kubernetes nfs.yaml -vvv -u root --private-key=~/.ssh/kubernetes.pub

ansible-playbook kubernetes nfs_setup.yaml -vvv -u root --private-key=~/.ssh/kubernetes.pub


```