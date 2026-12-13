# Iniciando o cluster do control-plane com kubeadm

## Criando um cluster com kubeadm

> [!WARNING]
> Como estou usando VMs e temos duas placas de rede: a NAT do VirtualBox (o mesmo IP para todas as VMs) e a placa de rede interna (rede privada), o kubeadm vai escolher a placa de rede errada. Para evitar isso, vamos adicionar uma rota IP para o node, usando a placa de rede interna.

```bash
# para descobrir o IP_ADDRESS rode o comando abaixo:
ip route

sudo kubeadm init --apiserver-advertise-address=<IP_ADDRESS>
```

Output:
```bash
...

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf
...

```

## Instalando add-on Pod Network
Para que os pods possam se comunicar entre si, é necessário instalar um add-on de rede. Existem várias opções disponíveis, como Calico, Flannel, Weave Net, entre outras. Neste guia, vamos usar o Cilium como exemplo.

### Cilium
O Cilium é open source e fornece conectividade de rede e segurança para workloads em containers. Ele utiliza o eBPF para fornecer uma rede de alto desempenho e recursos avançados de segurança.

1. Instalando o Cilium CLI
O Cilium CLI pode ser usado para instalar o Cilium, inspecionar o estado da instalação dele e habilitar e desabilitar features.

```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```
2. Instalando o Cilium no cluster

```bash
cilium install --version 1.20.5
```

## Visualizando a configuração do kubelet
1. Inicie o serviço de proxy no terminal

```bash
kubectl proxy
# output
# Starting to serve on 127.0.0.1:8001
```

2. Em outro terminal, rode o comando abaixo para verificar a configuração. Substitua o `<node-name>` pelo nome do node que você deseja verificar a configuração.

```bash
curl -X GET http://127.0.0.1:8001/api/v1/nodes/<node-name>/proxy/configz | jq .
```

> [!TIP]
> Podemos usar o `grep` para verificar se estamos usando o *cgroupDriver: systemd*

```bash
curl -X GET http://127.0.0.1:8001/api/v1/nodes/<node-name>/proxy/configz | jq . | grep -i cgroupDriver
```
