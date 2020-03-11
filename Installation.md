Welcome to the kubernetes.cluster wiki!

https://gitlab.com/jgarr/k8os

yum install git
cd /tmp
git clone https://gitlab.com/jgarr/k8os.git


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

mkdir -p /etc/cni/net.d/
vi /etc/cni/net.d/10-weave.conflist
{
"cniVersion": "0.3.0",
"name": "weave",
"plugins": [
{
"name": "weave",
"type": "weave-net",
"hairpinMode": true
},
{
"type": "portmap",
"capabilities": {"portMappings": true},
"snat": true
}
]
}

Create Key
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'

Example:
fa750190feeb9c69d00474fafd77cce88505b6a41bb541659464ad4beaa8f0d7

sha256:fa750190feeb9c69d00474fafd77cce88505b6a41bb541659464ad4beaa8f0d7

worker nodes:
kubeadm join –discovery-file /etc/kubernetes/kubelet.conf

kubeadm join –discovery-file https:k8s-master//url/file.conf

/etc/kubernetes/kubelet.conf


