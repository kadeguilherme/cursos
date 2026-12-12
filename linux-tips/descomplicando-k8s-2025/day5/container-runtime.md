# Container Runtime

> [!NOTE]
> Dockershim foi removido do Kubernetes a partir da versão 1.24.
Você precisa instalar o container runtime dentro de cada node do cluster. O container runtime é responsável por executar os containers dentro dos pods.

## Sumário do conteúdo:
- [Pré-requisitos](#pré-requisitos)
- [Containerd](#containerd)

## Pré-requisitos
### Configuração de rede
O kernel do Linux não permite que pacotes IPv4 sejam roteados entre interfaces de rede, por padrão. Para habilitar o roteamento de pacotes IPv4 entre interfaces de rede, você precisa habilitar o encaminhamento de pacotes IPv4 no kernel do Linux. Para habilitar o encaminhamento de pacotes IPv4 no kernel do Linux, você pode usar o comando abaixo:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
EOF
# apply the changes without reboot
sudo sysctl --system
# verify the changes
sysctl net.ipv4.ip_forward
```

### cgroup drivers
No Linux, control groups (cgroups) são usados para limitar e isolar o uso de recursos (CPU, memória, disco, etc.) de um grupo de processos.
Há dois tipos de cgroup drivers:
- cgroupfs: O driver escreve direto no filesystem do cgroup.
- systemd: O systemd gerencia os cgroups.

> [!WARNING]
> Os cgroup drivers do kubelet e do container runtime devem ser iguais.

#### systemd como cgroup driver
Use o `systemd` quando o init do sistema for o systemd ou quando o node usa o cgroup v2. Misturar os dois drivers cria dois gerenciadores de cgroup no mesmo node e causa instabilidade.
Para usar o `systemd` como cgroup driver, você precisa editar o `KubeletConfiguration`, opção `cgroupDriver`, para `systemd`.

```bash
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
...
cgroupDriver: systemd
```

### Verificando a configuração do kubelet

- iniciar proxy server usando:
```bash
kubectl proxy
```
- verificar a configuração do kubelet usando:
```bash
curl -X GET http://127.0.0.1:8001/api/v1/nodes/<node-name>/proxy/configz | jq .
```

## Containerd
Para instalar o [containerd](https://github.com/containerd/containerd/blob/main/docs/getting-started.md).

### Configurando o systemd cgroup driver
Para usar o systemd como cgroup driver, você precisa editar o arquivo de configuração do containerd em `/etc/containerd/config.toml`:
Containerd versão 1.x:
```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  ...
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    SystemdCgroup = true
```

Containerd versão 2.x:
```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc]
  ...
  [plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
    SystemdCgroup = true
```
Reinicie o containerd para aplicar as alterações:
```bash
sudo systemctl restart containerd
```
## CRI-O
Para instalar o [CRI-O](https://github.com/cri-o/packaging/blob/main/README.md#usage).
CRI-O usa o systemd como cgroup driver por padrão.

## Docker Engine
Para instalar o [Docker Engine](https://docs.docker.com/engine/install/).
