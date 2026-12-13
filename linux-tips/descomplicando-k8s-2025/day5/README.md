# Resumo
Essa doc é um guia para iniciar um cluster Kubernetes, que será composto por 3 nodes no Ubuntu 22.04.
- 1 control plane node
- 2 worker nodes

No decorrer da doc serão apresentados conceitos sobre ferramentas de instalação do Kubernetes, pré-requisitos etc.

## Ferramentas para criar um cluster Kubernetes

### Ferramentas para ambientes locais
- minikube: Cria um cluster local na sua máquina, com os nodes rodando em containers ou VMs, dependendo do driver (Docker, KVM, VirtualBox etc.).

### Ferramentas para ambientes de produção
- kubeadm: É a ferramenta oficial do Kubernetes para instalar clusters. É a forma mais recomendada e utilizada. É a que vamos utilizar nesse tutorial.
- Cluster API: Uma ferramenta que permite criar clusters Kubernetes em diferentes provedores de nuvem e ambientes on-premises.
- kops: Uma ferramenta que permite criar clusters Kubernetes em diferentes provedores de nuvem e ambientes on-premises.
- kubespray: Uma ferramenta que permite criar clusters Kubernetes em diferentes provedores de nuvem e ambientes on-premises.
- k3s: Projeto da CNCF, empacotado em um único binário e com baixo consumo de recursos. Usado em produção, principalmente em edge, IoT e ambientes com pouco hardware.

Fonte: [Doc oficial](https://kubernetes.io/docs/setup/production-environment/tools/)

## Sumário da doc
1. [Pré-requisitos e instalação do kubeadm, kubelet e kubectl](#pré-requisitos)
2. [Container runtime](container-runtime.md)
3. [Instalando kubeadm, kubelet e kubectl](#instalando-kubeadm-kubelet-e-kubectl)
4. [Criando o cluster com kubeadm](criando-cluster.md)

---

### Pré-requisitos

> [!IMPORTANT]
> A instalação do kubeadm é feita via binários que usam dynamic linking e assumem que o sistema tem o glibc instalado.
> Essa é a razão pela qual a maioria das distribuições Linux (como Ubuntu, Debian, CentOS, Fedora etc.) tem o glibc instalado por padrão.

> [!IMPORTANT]
> O Alpine Linux é uma exceção, pois usa musl libc, que é uma implementação diferente da glibc. Por isso, o kubeadm não funciona no Alpine Linux. O gcompat é uma biblioteca que fornece compatibilidade com glibc para o musl libc, permitindo que aplicativos que dependem de glibc sejam executados em sistemas baseados em musl libc, como o Alpine Linux. No entanto, o gcompat é uma solução temporária e não é recomendada para ambientes de produção. A melhor abordagem é usar uma distribuição Linux que seja oficialmente suportada pelo Kubernetes.

> [!NOTE]
> Esse guia é para o Kubernetes 1.37.

#### Verificando a versão do kernel
Verifique a versão do kernel:

```bash
uname -r
```

Para ver as versões do kernel suportadas pelo kubeadm, acesse a [Lista LTS do kernel](https://www.kernel.org/category/releases.html).

#### Verificando MAC address e product_uuid são únicos para o node

```bash
ip link
# or
ifconfig -a
```

```bash
cat /sys/class/dmi/id/product_uuid
```

Se você estiver usando VMs copiadas, verifique se o product_uuid é único para cada VM.

#### Verificando network adapters
Se você tiver mais de um network adapter, o kubeadm pode escolher o errado. Para evitar isso, você pode adicionar uma rota IP para o node ou desativar o network adapter que não será usado.

```bash
# Se não tiver gateway, você pode adicionar uma rota IP para o node.
ip route add <IP_ADDRESS> dev <INTERFACE>
# ou, se tiver gateway, você pode adicionar uma rota IP para o node.
ip route add <IP_ADDRESS> via <GATEWAY_IP> dev <INTERFACE>

ip route
```

#### Portas utilizadas no Kubernetes
Essas portas devem estar abertas para que o cluster Kubernetes funcione corretamente. Se estiver usando um firewall, certifique-se de permitir o tráfego nessas portas.

##### Control Plane
| Protocolo | Direção | Portas | Finalidade | Usado por |
| :--- | :--- | :--- | :--- | :--- |
| TCP | Inbound | 6443 | Kubernetes API Server | Todos |
| TCP | Inbound | 2379-2380 | etcd server client API | kube-apiserver, etcd |
| TCP | Inbound | 10250 | Kubelet API | local, control plane |
| TCP | Inbound | 10259 | kube-scheduler | local |
| TCP | Inbound | 10257 | kube-controller-manager | local |

> [!NOTE]
> As portas do etcd podem mudar se você estiver usando um cluster etcd externo ou portas customizadas.

##### Worker node(s)
| Protocolo | Direção | Portas | Finalidade | Usado por |
| :--- | :--- | :--- | :--- | :--- |
| TCP | Inbound | 10250 | Kubelet API | local, control plane |
| TCP | Inbound | 10256 | kube-proxy | local, Load balancers |
| TCP | Inbound | 30000-32767 | NodePort Services | Todos |
| UDP | Inbound |  30000-32767 | NodePort Services | Todos |

> [!TIP]
> Se você estiver usando um firewall, certifique-se de permitir o tráfego nessas portas.

> [!WARNING]
> O plugin pod networking (CNI) que você escolher pode ter portas adicionais que precisam ser abertas.

#### Swap
Por padrão, o Kubelet falha ao iniciar se houver swap no node; é preciso desativá-lo. Para desativar o swap, você pode usar o comando abaixo:

```bash
sudo sed -i '/swap/s/^/#/' /etc/fstab
# reboot
sudo reboot
# Após reiniciar, verifique se o swap está desativado
free -h
```

### Container Runtime
Para rodar pods no Kubernetes, você precisa de um container runtime.
Por padrão, o Kubernetes usa o Container Runtime Interface (CRI) para se comunicar com o container runtime. O CRI é uma interface padrão que permite que o kubelet se comunique com diferentes container runtimes.
O CRI suporta vários container runtimes, como:
- containerd: É um container runtime leve e de alto desempenho, que é usado por padrão pelo Kubernetes. Ele é recomendado para produção.
- CRI-O: É um container runtime leve e de alto desempenho, que é usado por padrão pelo Kubernetes. Ele é recomendado para produção.
- Docker Engine (cri-dockerd): É um container runtime popular, mas não é recomendado para produção, pois não é mantido pelo Kubernetes. O Docker usa o dockershim, que foi removido do Kubernetes a partir da versão 1.24. Para usar o Docker como container runtime, você precisa instalar o cri-dockerd, que é um projeto de comunidade que fornece suporte ao Docker no Kubernetes.

Para instalar e configurar o container runtime, veja [container-runtime.md](container-runtime.md).

### Instalando kubeadm, kubelet e kubectl
Para instalar o kubeadm, kubelet e kubectl, você pode usar o comando abaixo:

```bash
sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# If the directory `/etc/apt/keyrings` does not exist, it should be created before the curl command, read the note below.
# sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# This overwrites any existing configuration in /etc/apt/sources.list.d/kubernetes.list
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Update the package list and install kubelet, kubeadm and kubectl
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
# Enable and start the kubelet service
sudo systemctl enable --now kubelet
```
> [!WARNING]
> O kubelet vai iniciar automaticamente após a instalação, mas ele vai falhar, pois o kubeadm ainda não foi inicializado. Isso é normal e esperado.
