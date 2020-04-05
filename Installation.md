Welcome to the kubernetes.cluster wiki!

```
https://gitlab.com/jgarr/k8os

yum install git
cd /tmp
git clone https://gitlab.com/jgarr/k8os.git


Pin the master and worker nodes to the Router

Kubernetes Node:
vi /etc/kubernetes/kubeadm.env 
#KUBEADM_INIT_OPTIONS= --feature-gates CoreDNS=true
KUBEADM_INIT_OPTIONS= 

cd /etc/systemd/system/multi-user.target.wants/
mkdir DELETE
mv kubeadm-join.service DELETE/

Run
/etc/kubernetes/kubeadm.env
/opt/k8s/scripts/kubeadm-init.sh
/opt/k8s/scripts/cni-init.sh
/opt/k8s/scripts/kubeadm-token-web.sh


Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  scp root@kubernetes:/etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
  sudo scp root@kubernetes:/etc/kubernetes/admin.conf /etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

curl  -k https://kubernetes:8443/kubeadm.token

kubeadm join 10.176.80.101:6443 --token l9o76a.p3ga92jsxtelnrcp \
    --discovery-token-ca-cert-hash sha256:6927274571653861602d366edb6fa5a0a94ed6a80d2f61d24e314b4f18ea25af \
node/kubernetes untainted


rm -rf /etc/kubernetes
mkdir -p /etc/kubernetes/manifests
echo "KUBEADM_INIT_OPTIONS=" > /etc/kubernetes/kubeadm.env 


## kubeadm join will rebuild the contents in etc/kubernetes
kubeadm join --discovery-token-unsafe-skip-ca-verification --token $(curl --silent -k https://kubernetes:8443/kubeadm.token) kubernetes:6443 --ignore-preflight-errors=all

check to see of the bootstrap process is running
docker ps
check to see if the bootstrap pod is running

if not run the following by hand
/opt/k8s/scripts/kubeadm-token-web.sh


reboot

## Check Services
systemctl status kubeadm-init 
or
journalctl -flu kubeadm-init


reboot

##On all other machines
ssh-keygen -R 10.176.80.101  ## kubernetes machine

## On Mac edit
vi ~/.kube/config
or
mkdir ~/.kube
scp root@kubernetes:/etc/kubernetes/admin.conf ~/.kube/config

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

