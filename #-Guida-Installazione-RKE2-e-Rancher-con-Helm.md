# Guida Installazione RKE2 e Rancher con Helm

[Le sezioni precedenti del documento rimangono invariate fino ai Prerequisiti]

## Preparazione del Disco e Partizionamento (Per ogni nodo)

### 1. Identificare i dischi disponibili
```bash
sudo fdisk -l
lsblk
```

### 2. Partizionamento del disco
```bash
sudo fdisk /dev/sdb   # Sostituire con il disco corretto
```

Seguire questi comandi in fdisk:
```
Command (m for help): d     # Cancellare partizioni esistenti se presenti
Command (m for help): n     # Nuova partizione
Partition type (p/e): p     # Primaria
Partition number: 1         # Prima partizione
First sector: [default]     # Premere Enter
Last sector: [default]      # Premere Enter per usare tutto lo spazio
Command (m for help): w     # Scrivere le modifiche
```

### 3. Configurazione LVM

1. Creare Physical Volume:
```bash
sudo pvcreate /dev/sdb1
```

2. Verificare la creazione del PV:
```bash
sudo pvs
sudo pvdisplay
```

3. Creare Volume Group:
```bash
sudo vgcreate vg_rancher /dev/sdb1
```

4. Verificare la creazione del VG:
```bash
sudo vgs
sudo vgdisplay
```

5. Creare Logical Volume:
```bash
sudo lvcreate -l 100%FREE -n lv_rancher vg_rancher
```

6. Verificare la creazione del LV:
```bash
sudo lvs
sudo lvdisplay
```

### 4. Creazione e Montaggio Filesystem XFS

1. Creare il filesystem XFS:
```bash
sudo mkfs.xfs /dev/vg_rancher/lv_rancher
```

2. Creare il punto di mount:
```bash
sudo mkdir -p /var/lib/rancher
```

3. Ottenere l'UUID del volume:
```bash
sudo blkid /dev/vg_rancher/lv_rancher
```

4. Configurare il mount automatico:
```bash
# Backup del fstab
sudo cp /etc/fstab /etc/fstab.backup

# Aggiungere la riga al fstab
echo '/dev/vg_rancher/lv_rancher /var/lib/rancher xfs defaults 0 0' | sudo tee -a /etc/fstab
```

5. Montare il filesystem:
```bash
sudo mount -a
```

6. Verificare il montaggio:
```bash
df -h /var/lib/rancher
mount | grep rancher
```

## Configurazione dei Nodi Worker

### 1. Preparazione dei Nodi Worker
Eseguire su ogni nodo worker:

1. Aggiornare il sistema:
```bash
sudo apt update && sudo apt upgrade -y
```

2. Installare i pacchetti necessari:
```bash
sudo apt install -y curl openssh-server ntp lvm2 xfsprogs
```

3. Disabilitare swap:
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

4. Configurare i moduli kernel:
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

5. Configurare sysctl:
```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

### 2. Configurazione Storage su Nodi Worker
Ripetere tutti i passaggi della sezione "Preparazione del Disco e Partizionamento" su ogni nodo worker.

### 3. Installazione RKE2 Agent

1. Scaricare lo script di installazione:
```bash
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
```

2. Creare la directory di configurazione:
```bash
sudo mkdir -p /etc/rancher/rke2
```

3. Configurare esempio l'agent:
```bash
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
server: https://192.168.1.10:9345
token: K10a9f96a40e4a8ab1b0289e9e0e59d95c6468897948eb4bea4b41af4d65e44f121::server:df88731f98cc95021c875
EOF
```

4. Abilitare e avviare il servizio:
```bash
sudo systemctl enable rke2-agent.service
sudo systemctl start rke2-agent.service
```

5. Verificare lo stato:
```bash
sudo systemctl status rke2-agent.service
```

### 4. Verifica Connessione al Cluster

Dal nodo master:
```bash
kubectl get nodes
```

### 5. Configurazione Aggiuntiva Worker

1. Configurare le variabili d'ambiente:
```bash
echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> ~/.bashrc
echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> ~/.bashrc
source ~/.bashrc
```

2. Verificare la connettività di rete:
```bash
kubectl get nodes -o wide
```

3. Testare la comunicazione tra i nodi:
```bash
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=NodePort
```

### 6. Monitoraggio Nodi Worker

1. Verificare i log del agent:
```bash
sudo journalctl -u rke2-agent -f
```

2. Controllare lo stato dei container:
```bash
sudo crictl ps
```

3. Verificare lo stato delle risorse:
```bash
kubectl top nodes    # Richiede metrics-server
```

[Il resto del documento rimane invariato]

## Troubleshooting Nodi Worker

### Problemi Comuni e Soluzioni

1. Problemi di connessione:
```bash
# Verificare la connettività
curl -k https://<IP-MASTER>:9345

# Controllare i firewall
sudo ufw status
sudo iptables -L
```

2. Problemi di storage:
```bash
# Verificare lo stato LVM
sudo vgdisplay
sudo lvdisplay

# Verificare il filesystem
sudo xfs_repair -n /dev/vg_rancher/lv_rancher
```

3. Problemi di certificati:
```bash
# Rimuovere e rigenerare i certificati
sudo rm -rf /var/lib/rancher/rke2/server/tls
sudo systemctl restart rke2-agent
```
