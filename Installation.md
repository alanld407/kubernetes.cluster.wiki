Welcome to the kubernetes.cluster wiki!

```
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

Machine User:
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME:.kube/config

Deploy pod
kubectl apply -f [].yaml 
https://kubernetes.io/docs/concepts/cluster-administration/addons/

Join worker nodes:
kubeadm join 10.176.80.123:6443 --token yuyogm.ymjb7abmhtnvbaus --discovery-token-ca-cert-hash sha256:b07dc16925dcb94a98ac03e49f10bdd175847c7947550108ba723f5573f885cb

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

## Need to disable 
KUBEADM_INIT_OPTIONS ?= ' --feature-gates CoreDNS=true'

Need to change
curl --insecure  https://kubernetes:6443/kubeadm.token
/opt/k8s/scripts/kubeadm-join.sh
/etc/systemd/system/multi-user.target.wants/kubeadm-join.service

openssl s_client -showcerts -servername kubernetes -connect kubernetes:6443 > cacert.pem
```

