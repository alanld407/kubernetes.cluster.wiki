Welcome to the kubernetes.cluster wiki!

Pin the master and worker nodes to the Router

Plugin USB stick
boot computer wait for installation
yum update

https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm/


rename node in /etc/hostname
k8s-master
k8s-worker-[1-x]

master node 
https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/
kubeadm init

Create Key
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'

Example:
fa750190feeb9c69d00474fafd77cce88505b6a41bb541659464ad4beaa8f0d7


worker nodes:
