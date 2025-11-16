# Deployment Guide

## Overview

This guide provides comprehensive instructions for deploying the EDR/XDR platform across development, staging, and production environments.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Infrastructure Setup](#infrastructure-setup)
3. [Backend Deployment](#backend-deployment)
4. [Agent Deployment](#agent-deployment)
5. [Monitoring & Observability](#monitoring--observability)
6. [Security Hardening](#security-hardening)
7. [Disaster Recovery](#disaster-recovery)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Hardware Requirements

#### Backend (Production)

**Kubernetes Cluster:**
- Minimum 10 nodes
- Node specs: 32 vCPU, 128GB RAM, 1TB SSD
- Auto-scaling group: 10-100 nodes

**Database Servers:**
- ClickHouse: 5 nodes (64 vCPU, 256GB RAM, 10TB NVMe SSD each)
- MongoDB: 3-node replica set (16 vCPU, 64GB RAM, 2TB SSD each)
- Neo4j: 3-node cluster (16 vCPU, 64GB RAM, 1TB SSD each)
- Redis: 3-node cluster (8 vCPU, 32GB RAM, 500GB SSD each)

**Message Queue:**
- Kafka: 5 brokers (16 vCPU, 64GB RAM, 5TB SSD each)
- ZooKeeper: 3 nodes (4 vCPU, 16GB RAM, 500GB SSD each)

**Object Storage:**
- MinIO or S3: 100TB+ storage

**Load Balancers:**
- 2+ instances for high availability
- Support for 100K+ concurrent connections

#### Endpoints (Agent Requirements)

**Per Endpoint:**
- CPU: Any modern processor (agent uses <1%)
- RAM: 100MB available
- Disk: 500MB free space
- Network: Internet connectivity (100KB/s bandwidth)

### Software Requirements

**Kubernetes:**
- Version: 1.25+
- CNI: Calico or Cilium
- Ingress Controller: NGINX or Traefik
- CSI Driver: For persistent volumes

**Databases:**
- PostgreSQL: 14+
- MongoDB: 6.0+
- ClickHouse: 23.0+
- Neo4j: 5.0+
- Redis: 7.0+

**Message Queue:**
- Apache Kafka: 3.0+
- ZooKeeper: 3.8+ (or KRaft mode)

**Container Runtime:**
- Docker: 20.10+ or containerd: 1.6+

**Tools:**
- kubectl: 1.25+
- Helm: 3.10+
- Docker CLI: 20.10+
- Terraform: 1.5+ (for IaC)

### Cloud Provider (if using managed services)

**AWS:**
- EKS (Kubernetes)
- RDS (PostgreSQL)
- MSK (Kafka)
- ElastiCache (Redis)
- S3 (Object Storage)
- CloudFront (CDN)

**Azure:**
- AKS (Kubernetes)
- Azure Database for PostgreSQL
- Event Hubs (Kafka-compatible)
- Azure Cache for Redis
- Blob Storage
- Azure CDN

**GCP:**
- GKE (Kubernetes)
- Cloud SQL (PostgreSQL)
- Pub/Sub (Message queue)
- Memorystore (Redis)
- Cloud Storage
- Cloud CDN

---

## Infrastructure Setup

### 1. Kubernetes Cluster Setup

#### Using Managed Kubernetes (AWS EKS Example)

```bash
# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Create EKS cluster
eksctl create cluster \
  --name edr-xdr-prod \
  --region us-east-1 \
  --version 1.28 \
  --nodegroup-name workers \
  --node-type m5.2xlarge \
  --nodes 10 \
  --nodes-min 10 \
  --nodes-max 100 \
  --managed \
  --with-oidc

# Configure kubectl
aws eks update-kubeconfig --name edr-xdr-prod --region us-east-1

# Verify cluster
kubectl get nodes
```

#### Using Self-Managed Kubernetes (kubeadm)

```bash
# On all nodes - Install container runtime
sudo apt-get update
sudo apt-get install -y containerd

# Configure containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd

# Install kubeadm, kubelet, kubectl
sudo apt-get install -y apt-transport-https ca-certificates curl
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# On master node - Initialize cluster
sudo kubeadm init --pod-network-cidr=192.168.0.0/16

# Configure kubectl for current user
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Install CNI (Calico)
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# On worker nodes - Join cluster
sudo kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

### 2. Install Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add common Helm repositories
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 3. Create Namespaces

```bash
# Create namespaces
kubectl create namespace edr-xdr-prod
kubectl create namespace edr-xdr-monitoring
kubectl create namespace edr-xdr-logging

# Set default namespace
kubectl config set-context --current --namespace=edr-xdr-prod
```

### 4. Install Storage Class

```bash
# For AWS EBS
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
EOF
```

---

## Backend Deployment

### 1. Deploy Message Queue (Kafka)

```bash
# Add Bitnami Helm repo
helm repo add bitnami https://charts.bitnami.com/bitnami

# Create values file
cat <<EOF > kafka-values.yaml
replicaCount: 5
persistence:
  enabled: true
  size: 5Ti
  storageClass: fast-ssd

resources:
  requests:
    memory: 32Gi
    cpu: 8
  limits:
    memory: 64Gi
    cpu: 16

zookeeper:
  enabled: true
  replicaCount: 3
  persistence:
    enabled: true
    size: 500Gi

metrics:
  kafka:
    enabled: true
  jmx:
    enabled: true

auth:
  clientProtocol: sasl
  sasl:
    mechanisms: scram-sha-512
EOF

# Install Kafka
helm install kafka bitnami/kafka \
  --namespace edr-xdr-prod \
  --values kafka-values.yaml

# Wait for Kafka to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=kafka --timeout=600s
```

### 2. Deploy Databases

#### ClickHouse

```bash
cat <<EOF > clickhouse-values.yaml
shards: 3
replicaCount: 2

persistence:
  enabled: true
  size: 10Ti
  storageClass: fast-ssd

resources:
  requests:
    memory: 128Gi
    cpu: 32
  limits:
    memory: 256Gi
    cpu: 64

auth:
  username: admin
  password: <strong-password>

zookeeper:
  enabled: true
  replicaCount: 3
EOF

helm install clickhouse bitnami/clickhouse \
  --namespace edr-xdr-prod \
  --values clickhouse-values.yaml
```

#### MongoDB

```bash
cat <<EOF > mongodb-values.yaml
architecture: replicaset
replicaCount: 3

persistence:
  enabled: true
  size: 2Ti
  storageClass: fast-ssd

resources:
  requests:
    memory: 32Gi
    cpu: 8
  limits:
    memory: 64Gi
    cpu: 16

auth:
  enabled: true
  rootPassword: <strong-password>

metrics:
  enabled: true
EOF

helm install mongodb bitnami/mongodb \
  --namespace edr-xdr-prod \
  --values mongodb-values.yaml
```

#### Redis

```bash
cat <<EOF > redis-values.yaml
architecture: replication
master:
  persistence:
    enabled: true
    size: 500Gi

replica:
  replicaCount: 2
  persistence:
    enabled: true
    size: 500Gi

resources:
  requests:
    memory: 16Gi
    cpu: 4
  limits:
    memory: 32Gi
    cpu: 8

auth:
  enabled: true
  password: <strong-password>

metrics:
  enabled: true
EOF

helm install redis bitnami/redis \
  --namespace edr-xdr-prod \
  --values redis-values.yaml
```

### 3. Deploy Microservices

#### Event Ingestion Service

```yaml
# ingestion-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: event-ingestion
  namespace: edr-xdr-prod
spec:
  replicas: 50
  selector:
    matchLabels:
      app: event-ingestion
  template:
    metadata:
      labels:
        app: event-ingestion
    spec:
      containers:
      - name: event-ingestion
        image: edr-xdr/event-ingestion:v1.0.0
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 9090
          name: grpc
        env:
        - name: KAFKA_BROKERS
          value: "kafka-0.kafka-headless:9092,kafka-1.kafka-headless:9092"
        - name: REDIS_HOST
          value: "redis-master"
        - name: LOG_LEVEL
          value: "info"
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: event-ingestion
  namespace: edr-xdr-prod
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
    name: http
  - port: 9090
    targetPort: 9090
    name: grpc
  selector:
    app: event-ingestion
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: event-ingestion-hpa
  namespace: edr-xdr-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: event-ingestion
  minReplicas: 50
  maxReplicas: 200
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

```bash
kubectl apply -f ingestion-service.yaml
```

#### Detection Service

```yaml
# detection-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: detection-service
  namespace: edr-xdr-prod
spec:
  replicas: 20
  selector:
    matchLabels:
      app: detection-service
  template:
    metadata:
      labels:
        app: detection-service
    spec:
      containers:
      - name: detection-service
        image: edr-xdr/detection-service:v1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: KAFKA_BROKERS
          value: "kafka-0.kafka-headless:9092"
        - name: CLICKHOUSE_HOST
          value: "clickhouse"
        - name: MODEL_PATH
          value: "/models"
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "8Gi"
            cpu: "4000m"
        volumeMounts:
        - name: models
          mountPath: /models
          readOnly: true
      volumes:
      - name: models
        persistentVolumeClaim:
          claimName: ml-models-pvc
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: detection-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: detection-service
  minReplicas: 20
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

```bash
kubectl apply -f detection-service.yaml
```

### 4. Deploy Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: edr-xdr-ingress
  namespace: edr-xdr-prod
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - api.edr-xdr.example.com
    - console.edr-xdr.example.com
    secretName: edr-xdr-tls
  rules:
  - host: api.edr-xdr.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-gateway
            port:
              number: 80
  - host: console.edr-xdr.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-console
            port:
              number: 80
```

```bash
kubectl apply -f ingress.yaml
```

---

## Agent Deployment

### 1. Windows Agent

#### MSI Installer

```powershell
# Download installer
$InstallerUrl = "https://downloads.edr-xdr.example.com/FalconAgent-Windows-x64.msi"
$InstallerPath = "$env:TEMP\FalconAgent.msi"
Invoke-WebRequest -Uri $InstallerUrl -OutFile $InstallerPath

# Install silently
$CustomerId = "your-customer-id"
$CloudRegion = "us-east-1"

Start-Process msiexec.exe -ArgumentList "/i `"$InstallerPath`" /qn CID=$CustomerId CLOUD=$CloudRegion" -Wait

# Verify installation
Get-Service -Name "FalconAgent" | Select-Object Status
```

#### GPO Deployment

```powershell
# 1. Create GPO in Active Directory
# 2. Computer Configuration → Policies → Software Settings → Software Installation
# 3. Right-click → New → Package
# 4. Browse to MSI on network share (\\domain\sysvol\...)
# 5. Select "Assigned" deployment method
# 6. Configure options:
#    - Install at logon
#    - Uninstall when out of scope
```

### 2. Linux Agent

#### Debian/Ubuntu

```bash
# Download package
wget https://downloads.edr-xdr.example.com/falcon-agent_1.0.0_amd64.deb

# Install
sudo dpkg -i falcon-agent_1.0.0_amd64.deb

# Configure
sudo falcon-agent config \
  --customer-id="your-customer-id" \
  --cloud="us-east-1" \
  --api-endpoint="https://api.edr-xdr.example.com"

# Start service
sudo systemctl enable falcon-agent
sudo systemctl start falcon-agent

# Verify
sudo systemctl status falcon-agent
```

#### RHEL/CentOS

```bash
# Download package
wget https://downloads.edr-xdr.example.com/falcon-agent-1.0.0-1.x86_64.rpm

# Install
sudo rpm -ivh falcon-agent-1.0.0-1.x86_64.rpm

# Configure and start (same as above)
```

#### Using Ansible

```yaml
# ansible-playbook.yml
---
- name: Deploy Falcon Agent
  hosts: all
  become: yes
  vars:
    customer_id: "your-customer-id"
    cloud_region: "us-east-1"
    agent_version: "1.0.0"

  tasks:
    - name: Download agent (Debian/Ubuntu)
      get_url:
        url: "https://downloads.edr-xdr.example.com/falcon-agent_{{ agent_version }}_amd64.deb"
        dest: "/tmp/falcon-agent.deb"
      when: ansible_os_family == "Debian"

    - name: Install agent (Debian/Ubuntu)
      apt:
        deb: "/tmp/falcon-agent.deb"
      when: ansible_os_family == "Debian"

    - name: Download agent (RHEL/CentOS)
      get_url:
        url: "https://downloads.edr-xdr.example.com/falcon-agent-{{ agent_version }}-1.x86_64.rpm"
        dest: "/tmp/falcon-agent.rpm"
      when: ansible_os_family == "RedHat"

    - name: Install agent (RHEL/CentOS)
      yum:
        name: "/tmp/falcon-agent.rpm"
        state: present
      when: ansible_os_family == "RedHat"

    - name: Configure agent
      command: >
        falcon-agent config
        --customer-id="{{ customer_id }}"
        --cloud="{{ cloud_region }}"

    - name: Enable and start service
      systemd:
        name: falcon-agent
        enabled: yes
        state: started
```

```bash
ansible-playbook -i inventory.ini ansible-playbook.yml
```

### 3. macOS Agent

```bash
# Download installer
curl -O https://downloads.edr-xdr.example.com/FalconAgent.pkg

# Install
sudo installer -pkg FalconAgent.pkg -target /

# Configure
sudo /Library/FalconAgent/falcon-config \
  --customer-id="your-customer-id" \
  --cloud="us-east-1"

# Verify
sudo launchctl list | grep com.edr-xdr.falcon-agent
```

### 4. Container/Kubernetes Agent

```yaml
# daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: falcon-agent
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: falcon-agent
  template:
    metadata:
      labels:
        app: falcon-agent
    spec:
      hostPID: true
      hostNetwork: true
      containers:
      - name: falcon-agent
        image: edr-xdr/falcon-agent:v1.0.0
        securityContext:
          privileged: true
        env:
        - name: CUSTOMER_ID
          value: "your-customer-id"
        - name: CLOUD_REGION
          value: "us-east-1"
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        volumeMounts:
        - name: host-root
          mountPath: /host
          readOnly: true
        - name: docker-sock
          mountPath: /var/run/docker.sock
          readOnly: true
      volumes:
      - name: host-root
        hostPath:
          path: /
      - name: docker-sock
        hostPath:
          path: /var/run/docker.sock
```

```bash
kubectl apply -f daemonset.yaml
```

---

## Monitoring & Observability

### 1. Prometheus & Grafana

```bash
# Install Prometheus
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace edr-xdr-monitoring \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=500Gi

# Access Grafana
kubectl port-forward -n edr-xdr-monitoring svc/prometheus-grafana 3000:80

# Default credentials: admin / prom-operator
```

### 2. ELK Stack (Logging)

```bash
# Install Elasticsearch
helm install elasticsearch elastic/elasticsearch \
  --namespace edr-xdr-logging \
  --set replicas=3 \
  --set volumeClaimTemplate.resources.requests.storage=1Ti

# Install Kibana
helm install kibana elastic/kibana \
  --namespace edr-xdr-logging

# Install Filebeat (log shipping)
helm install filebeat elastic/filebeat \
  --namespace edr-xdr-logging
```

### 3. Jaeger (Distributed Tracing)

```bash
helm install jaeger jaegertracing/jaeger \
  --namespace edr-xdr-monitoring \
  --set cassandra.persistence.enabled=true
```

---

## Security Hardening

### 1. Network Policies

```yaml
# network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: detection-service-policy
  namespace: edr-xdr-prod
spec:
  podSelector:
    matchLabels:
      app: detection-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: event-ingestion
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: clickhouse
    ports:
    - protocol: TCP
      port: 9000
```

### 2. Pod Security Policies

```yaml
# pod-security-policy.yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
```

### 3. Secrets Management

```bash
# Install sealed-secrets
helm install sealed-secrets sealed-secrets/sealed-secrets \
  --namespace kube-system

# Create sealed secret
echo -n 'my-secret-value' | kubectl create secret generic my-secret \
  --dry-run=client --from-file=password=/dev/stdin -o yaml | \
  kubeseal -o yaml > sealed-secret.yaml

kubectl apply -f sealed-secret.yaml
```

---

## Disaster Recovery

### 1. Backup Strategy

```bash
# Install Velero (Kubernetes backup)
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.7.0 \
  --bucket edr-xdr-backups \
  --backup-location-config region=us-east-1 \
  --snapshot-location-config region=us-east-1 \
  --secret-file ./credentials-velero

# Create backup schedule
velero schedule create daily-backup \
  --schedule="0 2 * * *" \
  --include-namespaces edr-xdr-prod

# Restore from backup
velero restore create --from-backup daily-backup-20250115
```

### 2. Database Backups

```bash
# ClickHouse backup
kubectl exec -it clickhouse-0 -- clickhouse-client --query="BACKUP DATABASE events TO S3('https://s3.amazonaws.com/edr-xdr-backups/clickhouse/backup-$(date +%Y%m%d)', 'AWS_ACCESS_KEY', 'AWS_SECRET_KEY')"

# MongoDB backup
kubectl exec -it mongodb-0 -- mongodump --archive=/tmp/backup.archive --gzip
kubectl cp mongodb-0:/tmp/backup.archive ./mongodb-backup-$(date +%Y%m%d).archive
```

---

## Troubleshooting

### Common Issues

#### Pods not starting

```bash
# Check pod status
kubectl get pods -n edr-xdr-prod

# Describe pod
kubectl describe pod <pod-name> -n edr-xdr-prod

# Check logs
kubectl logs <pod-name> -n edr-xdr-prod --tail=100

# Check events
kubectl get events -n edr-xdr-prod --sort-by='.lastTimestamp'
```

#### High memory usage

```bash
# Check resource usage
kubectl top pods -n edr-xdr-prod
kubectl top nodes

# Adjust resource limits
kubectl edit deployment detection-service -n edr-xdr-prod
```

#### Agent not connecting

```bash
# Check agent logs (Linux)
sudo journalctl -u falcon-agent -f

# Check agent status
sudo systemctl status falcon-agent

# Test connectivity
curl -v https://api.edr-xdr.example.com/health

# Check firewall rules
sudo iptables -L -n -v
```

---

## Production Checklist

- [ ] Kubernetes cluster deployed and configured
- [ ] All databases deployed with replication
- [ ] Kafka cluster deployed with 3+ brokers
- [ ] Microservices deployed with auto-scaling
- [ ] Load balancer configured
- [ ] SSL/TLS certificates installed
- [ ] Monitoring stack deployed (Prometheus, Grafana)
- [ ] Logging stack deployed (ELK)
- [ ] Backup strategy configured
- [ ] Disaster recovery plan tested
- [ ] Network policies applied
- [ ] Secrets encrypted
- [ ] Agents deployed on all endpoints
- [ ] Performance testing completed
- [ ] Security audit completed
- [ ] Runbooks created

---

## Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Charts](https://helm.sh/docs/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [Velero Backup](https://velero.io/docs/)
