# Guida Completa Installazione RKE2 e Rancher con Helm

## Indice
- [Prerequisiti](#prerequisiti)
- [Preparazione Nodo Master](#preparazione-nodo-master)
- [Preparazione Nodi Worker](#preparazione-nodi-worker)
- [Installazione e Configurazione Master](#installazione-e-configurazione-master)
- [Configurazione Worker](#configurazione-worker)
- [Installazione Rancher](#installazione-rancher)
- [Troubleshooting](#troubleshooting)

## Prerequisiti

### Requisiti Hardware Minimi
- CPU: 4 core per nodo
- RAM: 8GB per nodo
- Storage: 50GB minimo per nodo
- Rete: connessione stabile tra i nodi

### Requisiti Software
- Sistema Operativo: Linux (Ubuntu 20.04/22.04 LTS consigliato)
- curl
- sudo privileges
- Sistema operativo aggiornato

## Preparazione Nodo Master

### 1. Aggiornamento Sistema
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl openssh-server ntp lvm2 xfsprogs
```

### 2. Disabilitare Swap
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

### 3. Preparazione Storage Master

1. Identificare il disco disponibile:
```bash
sudo fdisk -l
lsblk
```

2. Partizionare il disco (esempio con /dev/sdb):
```bash
sudo fdisk /dev/sdb
```

Seguire questi comandi in fdisk:
```
d    # Cancellare partizioni esistenti se presenti
n    # Nuova partizione
p    # Primaria
1    # Numero partizione
[ENTER]    # Primo settore (default)
[ENTER]    # Ultimo settore (default, usa tutto lo spazio)
w    # Scrivere le modifiche
```

3. Configurare LVM:
```bash
# Creare Physical Volume
sudo pvcreate /dev/sdb1

# Creare Volume Group
sudo vgcreate vg_rancher /dev/sdb1

# Creare Logical Volume
sudo lvcreate -l 100%FREE -n lv_rancher vg_rancher
```

4. Creare e montare filesystem XFS:
```bash
# Creare filesystem XFS
sudo mkfs.xfs /dev/vg_rancher/lv_rancher

# Creare directory di mount
sudo mkdir -p /var/lib/rancher

# Aggiungere al fstab
echo '/dev/vg_rancher/lv_rancher /var/lib/rancher xfs defaults 0 0' | sudo tee -a /etc/fstab

# Montare il filesystem
sudo mount -a
```

## Installazione e Configurazione Master

### 1. Installare Helm
```bash
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```

### 2. Installare RKE2 sul Master
```bash
curl -sfL https://get.rke2.io | sudo sh -

# Creare directory di configurazione
sudo mkdir -p /etc/rancher/rke2

# Configurare RKE2 server
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
token: my-shared-secret  # Definisci un token sicuro
tls-san:
  - $(hostname -f)
  - $(hostname -i)
write-kubeconfig-mode: "0644"
EOF

# Abilitare e avviare RKE2
sudo systemctl enable rke2-server.service
sudo systemctl start rke2-server.service
```

### 3. Configurare l'ambiente sul Master
```bash
# Configurare PATH
echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> ~/.bashrc
echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> ~/.bashrc
source ~/.bashrc

# Creare symlink per kubectl
sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```

### 4. Recuperare il Token
```bash
# Il token si trova in questo file
sudo cat /var/lib/rancher/rke2/server/node-token
```

Salvare questo token, sarà necessario per configurare i worker.

## Preparazione Nodi Worker

### 1. Aggiornamento Sistema Worker
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl openssh-server ntp lvm2 xfsprogs
```

### 2. Disabilitare Swap sui Worker
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

### 3. Preparazione Storage Worker
Ripetere gli stessi passaggi di partizionamento e configurazione LVM eseguiti sul master:

```bash
# Partizionamento
sudo fdisk /dev/sdb    # Seguire gli stessi comandi usati per il master

# LVM
sudo pvcreate /dev/sdb1
sudo vgcreate vg_rancher /dev/sdb1
sudo lvcreate -l 100%FREE -n lv_rancher vg_rancher

# Filesystem
sudo mkfs.xfs /dev/vg_rancher/lv_rancher
sudo mkdir -p /var/lib/rancher
echo '/dev/vg_rancher/lv_rancher /var/lib/rancher xfs defaults 0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

## Configurazione Worker

### 1. Installare RKE2 Agent
```bash
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
```

### 2. Configurare RKE2 Agent
```bash
sudo mkdir -p /etc/rancher/rke2

# Sostituire IP-MASTER con l'IP del tuo master e TOKEN con il token recuperato dal master
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
server: https://IP-MASTER:9345
token: TOKEN-COPIATO-DAL-MASTER  # Incollare il token recuperato dal file node-token del master
EOF
```

### 3. Avviare RKE2 Agent
```bash
sudo systemctl enable rke2-agent.service
sudo systemctl start rke2-agent.service
```

### 4. Verificare lo stato
Sul master:
```bash
kubectl get nodes
```

## Installazione Rancher

### 1. Aggiungere Repository Helm
```bash
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

### 2. Installare cert-manager
```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.11.0/cert-manager.crds.yaml

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.11.0
```

### 3. Installare Rancher
```bash
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --create-namespace \
  --set hostname=rancher.miodominio.com \
  --set bootstrapPassword=admin \
  --set ingress.tls.source=rancher
```

## Troubleshooting

### Problemi sul Master
1. Verificare lo stato del servizio:
```bash
sudo systemctl status rke2-server
journalctl -u rke2-server -f
```

2. Verificare i token:
```bash
sudo cat /var/lib/rancher/rke2/server/node-token
```

### Problemi sui Worker
1. Verificare lo stato del servizio:
```bash
sudo systemctl status rke2-agent
journalctl -u rke2-agent -f
```

2. Verificare la connettività:
```bash
curl -k https://IP-MASTER:9345
```

### Problemi di Storage
1. Verificare lo stato LVM:
```bash
sudo vgdisplay
sudo lvdisplay
```

2. Verificare i mount:
```bash
df -h /var/lib/rancher
mount | grep rancher
```

### Comandi Utili
1. Recuperare il token se perso:
```bash
# Sul master
sudo cat /var/lib/rancher/rke2/server/node-token
```

2. Rigenerare il token (se necessario):
```bash
sudo systemctl stop rke2-server
sudo rm /var/lib/rancher/rke2/server/node-token
sudo systemctl start rke2-server
```

3. Verificare la connettività del cluster:
```bash
kubectl get nodes -o wide
```