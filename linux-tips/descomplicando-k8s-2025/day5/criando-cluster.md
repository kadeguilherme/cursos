# Criando cluster com kubeadm
```bash
sudo kubeadm init --control-plane-endpoint cluster-endpoint
```

## Instalando add-on Pod Network
Para que os pods possam se comunicar entre si, é necessário instalar um add-on de rede. Existem várias opções disponíveis, como Calico, Flannel, Weave Net, entre outros. Neste guia, vamos usar o Cilium como exemplo.

### Cilium
O Cilium e open source e fornece conectividade de rede e segurança para workloads em containers. Ele utiliza o eBPF  para fornecer uma rede de alto desempenho e recursos avançados de segurança.


