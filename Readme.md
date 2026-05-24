# Kubernetes v1.32 + CRI-O Installation Guide for Ubuntu

> **Channel**: `srk masterstack`  
> **Kubernetes Version**: `v1.32`  
> **CRI-O Version**: `v1.32`  
> **Distribution**: Ubuntu/Debian (`.deb` packages)

---

## 📋 Prerequisites

- Ubuntu 20.04 LTS or later
- Root or `sudo` privileges
- Minimum 2 CPUs, 2GB RAM (for testing)
- Network connectivity to pull container images

---

## 🔧 Step-by-Step Installation

### 1. Set Environment Variables

```bash
export KUBERNETES_VERSION=v1.32
export CRIO_VERSION=v1.32
```

### 2. Install Repository Dependencies

```bash
apt-get update
apt-get install -y software-properties-common curl apt-transport-https gnupg2
```

### 3. Add Kubernetes Repository

```bash
# Import GPG key
curl -fsSL https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/Release.key | \
    gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add repository source
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/ /" | \
    tee /etc/apt/sources.list.d/kubernetes.list
```

### 4. Add CRI-O Repository

```bash
# Import GPG key
curl -fsSL https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/Release.key | \
    gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg

# Add repository source
echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] \
https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/ /" | \
    tee /etc/apt/sources.list.d/cri-o.list
```

### 5. Update Package Index & Install Components

```bash
apt-get update
apt-get install -y cri-o kubelet kubeadm kubectl
```

### 6. Enable & Start CRI-O

```bash
systemctl enable --now crio.service
systemctl status crio.service
```

> ✅ Verify CRI-O is running:
> ```bash
> crictl version
> ```

### 7. Prepare Node for Kubernetes

```bash
# Disable swap (required by kubeadm)
swapoff -a
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Load required kernel modules
modprobe br_netfilter
modprobe overlay

# Enable IP forwarding
cat <<EOF | tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sysctl --system
```

### 8. Initialize Kubernetes Cluster (Control Plane Node)

```bash
kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket unix:///var/run/crio/crio.sock
```

> 📝 **After `kubeadm init` completes:**
> ```bash
> # Set up kubectl for current user
> mkdir -p $HOME/.kube
> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
> sudo chown $(id -u):$(id -g) $HOME/.kube/config
> 
> # Install a CNI plugin (e.g., Flannel)
> kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
> ```

### 9. Join Worker Nodes (Optional)

On worker nodes, run the `kubeadm join` command provided at the end of `kubeadm init` output:

```bash
kubeadm join <control-plane-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket unix:///var/run/crio/crio.sock
```

---

## ✅ Verification Commands

```bash
# Check node status
kubectl get nodes

# Verify CRI-O runtime
crictl info

# Check kubelet status
systemctl status kubelet

# List pods in kube-system
kubectl get pods -n kube-system
```

---

## 🛠 Troubleshooting Tips

| Issue                      | Solution                                             |
| -------------------------- | ---------------------------------------------------- |
| `kubelet` failing to start | Check logs: `journalctl -u kubelet -f`               |
| CRI socket not found       | Ensure CRI-O is running: `systemctl status crio`     |
| Pull image errors          | Verify registry access & `crio.conf` registry config |
| Network plugin not ready   | Apply CNI manifest & check `kube-flannel` pods       |

---

