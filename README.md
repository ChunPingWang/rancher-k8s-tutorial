# Rancher & Kubernetes 入門教程

本教程專為 Kubernetes 初學者設計，從基礎概念到實戰操作，帶你了解 Kubernetes 核心元件，並透過 Rancher 平台簡化叢集管理流程。

---

## 目錄

- [什麼是 Kubernetes？](#什麼是-kubernetes)
- [什麼是 Rancher？](#什麼是-rancher)
- [Rancher 產品特色](#rancher-產品特色)
- [環境準備](#環境準備)
- [教程內容](#教程內容)
  - [01 - Pod 基礎](#01---pod-基礎)
  - [02 - Deployment 部署管理](#02---deployment-部署管理)
  - [03 - Service 服務發現](#03---service-服務發現)
  - [04 - Ingress 流量路由](#04---ingress-流量路由)
  - [05 - ConfigMap 與 Secret](#05---configmap-與-secret)
  - [06 - 持久化儲存](#06---持久化儲存)
  - [07 - Namespace 與資源配額](#07---namespace-與資源配額)
  - [08 - RBAC 權限管理](#08---rbac-權限管理)
  - [09 - Helm 套件管理](#09---helm-套件管理)
  - [10 - 監控與告警](#10---監控與告警)
  - [完整應用部署範例](#完整應用部署範例)
- [Rancher 操作指南](#rancher-操作指南)
- [常用 kubectl 指令](#常用-kubectl-指令)
- [學習資源](#學習資源)

---

## 什麼是 Kubernetes？

Kubernetes（簡稱 K8s）是一個開源的容器編排平台，用於自動化容器化應用的部署、擴展和管理。

### 核心概念

| 概念 | 說明 |
|------|------|
| **Cluster（叢集）** | 由一組 Node 組成的運算環境 |
| **Node（節點）** | 叢集中的一台機器，分為 Master 與 Worker |
| **Pod** | K8s 最小的部署單位，包含一個或多個容器 |
| **Deployment** | 管理 Pod 的副本數量與更新策略 |
| **Service** | 為一組 Pod 提供穩定的網路存取端點 |
| **Ingress** | 管理外部 HTTP/HTTPS 流量進入叢集的路由規則 |
| **Namespace** | 叢集內的虛擬隔離空間 |
| **ConfigMap / Secret** | 管理設定資料與機敏資訊 |
| **PersistentVolume** | 持久化儲存資源 |

### K8s 架構圖

```
┌─────────────────────────────────────────────────────┐
│                   Kubernetes Cluster                 │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │              Control Plane (Master)           │   │
│  │  ┌───────────┐ ┌────────────┐ ┌───────────┐  │   │
│  │  │ API Server│ │ Scheduler  │ │Controller  │  │   │
│  │  │           │ │            │ │ Manager    │  │   │
│  │  └───────────┘ └────────────┘ └───────────┘  │   │
│  │  ┌───────────────────────────────────────┐    │   │
│  │  │               etcd                     │    │   │
│  │  └───────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │  Worker Node │  │  Worker Node │  │Worker Node│  │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │┌────────┐ │  │
│  │ │  Pod     │ │  │ │  Pod     │ │  ││  Pod   │ │  │
│  │ │┌──┐┌──┐ │ │  │ │┌──┐┌──┐ │ │  ││┌──┐   │ │  │
│  │ ││C1││C2│ │ │  │ ││C1││C2│ │ │  │││C1│   │ │  │
│  │ │└──┘└──┘ │ │  │ │└──┘└──┘ │ │  ││└──┘   │ │  │
│  │ └──────────┘ │  │ └──────────┘ │  │└────────┘ │  │
│  │  kubelet     │  │  kubelet     │  │ kubelet   │  │
│  │  kube-proxy  │  │  kube-proxy  │  │ kube-proxy│  │
│  └──────────────┘  └──────────────┘  └───────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## 什麼是 Rancher？

[Rancher](https://www.rancher.com/) 是由 SUSE 維護的開源 Kubernetes 管理平台，提供統一的多叢集管理介面，讓團隊能更輕鬆地部署、管理和保護 Kubernetes 叢集。

---

## Rancher 產品特色

### 1. 多叢集管理

- **統一控制面板**：透過單一 Web UI 管理多個 K8s 叢集（包括 RKE、RKE2、K3s、EKS、AKS、GKE 等）
- **叢集匯入**：支援將現有的 K8s 叢集匯入 Rancher 管理
- **叢集建立**：可以直接在 Rancher UI 上建立新叢集，支援多種基礎設施

### 2. RKE2 / K3s — Rancher 的 Kubernetes 發行版

| 發行版 | 定位 | 特點 |
|--------|------|------|
| **RKE2** | 企業生產環境 | 安全強化、符合 CIS Benchmark、FIPS 140-2 |
| **K3s** | 邊緣運算 / IoT / 開發 | 輕量化（< 100MB）、單一執行檔、低資源需求 |

### 3. 內建安全與合規

- **CIS Benchmark 掃描**：自動檢查叢集的安全合規性
- **RBAC 管理**：整合 AD/LDAP/SAML 的使用者與權限管理
- **Pod Security Policies**：管理 Pod 層級的安全策略
- **OPA Gatekeeper 整合**：Policy-as-Code 合規管理

### 4. 應用目錄（Apps & Marketplace）

- **Helm Chart 目錄**：內建豐富的應用市集，一鍵部署常用服務
- **自訂目錄**：支援新增私有 Helm 倉庫
- **版本管理**：輕鬆管理應用版本升級與回滾

### 5. Rancher 生態系統

| 產品 | 功能 |
|------|------|
| **Longhorn** | 雲原生分散式區塊儲存 |
| **Harvester** | 超融合基礎設施（HCI），整合虛擬機器與容器管理 |
| **Fleet** | 大規模 GitOps 引擎，管理上萬個叢集 |
| **NeuVector** | 全生命週期容器安全平台（Runtime Protection） |
| **Elemental** | 作業系統不可變基礎設施管理 |

### 6. 監控與日誌

- **Rancher Monitoring**：基於 Prometheus + Grafana 的整合監控方案
- **Rancher Logging**：基於 Fluentd / Fluent Bit 的日誌收集與轉發
- **Rancher Alerting**：靈活的告警規則與通知管道

### 7. 持續交付（Continuous Delivery）

- **Fleet GitOps**：內建 GitOps 持續交付，從 Git 倉庫自動同步部署
- **多叢集部署**：一次定義，部署到多個叢集

---

## 環境準備

### 方式一：使用 Rancher Desktop（推薦初學者）

[Rancher Desktop](https://rancherdesktop.io/) 提供桌面環境，內建 K3s 叢集與容器管理工具。

```bash
# 下載安裝 Rancher Desktop 後，即可使用 kubectl
kubectl version
kubectl get nodes
```

### 方式二：Docker + K3d 快速建立叢集

```bash
# 安裝 k3d
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# 建立叢集
k3d cluster create my-cluster --servers 1 --agents 2

# 驗證
kubectl get nodes
```

### 方式三：安裝 Rancher Server（完整功能）

```bash
# 使用 Docker 快速啟動 Rancher Server
docker run -d --restart=unless-stopped \
  -p 80:80 -p 443:443 \
  --privileged \
  rancher/rancher:latest

# 啟動後訪問 https://localhost
# 取得初始密碼
docker logs <container-id> 2>&1 | grep "Bootstrap Password:"
```

### 安裝 kubectl

```bash
# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# macOS
brew install kubectl

# 驗證安裝
kubectl version --client
```

---

## 教程內容

### 01 - Pod 基礎

Pod 是 Kubernetes 中最小的可部署單元，一個 Pod 可以包含一個或多個容器。

**範例檔案：** [`examples/01-basic-pod/`](examples/01-basic-pod/)

#### 建立 Pod

```bash
# 建立單一 Pod
kubectl apply -f examples/01-basic-pod/pod.yaml

# 查看 Pod 狀態
kubectl get pods
kubectl describe pod nginx-pod

# 查看 Pod 日誌
kubectl logs nginx-pod

# 進入 Pod 內部
kubectl exec -it nginx-pod -- /bin/bash

# 刪除 Pod
kubectl delete pod nginx-pod
```

#### 多容器 Pod（Sidecar 模式）

```bash
# 建立多容器 Pod
kubectl apply -f examples/01-basic-pod/multi-container-pod.yaml

# 查看特定容器的日誌
kubectl logs multi-container-pod -c web
kubectl logs multi-container-pod -c log-collector
```

> **Rancher 操作提示**：在 Rancher UI 中，前往「Workload > Pods」可以圖形化方式查看所有 Pod 的狀態、日誌與 Shell 操作。

---

### 02 - Deployment 部署管理

Deployment 提供宣告式的 Pod 更新機制，支援滾動更新、回滾和自動擴展。

**範例檔案：** [`examples/02-deployment/`](examples/02-deployment/)

```bash
# 建立 Deployment
kubectl apply -f examples/02-deployment/deployment.yaml

# 查看 Deployment 狀態
kubectl get deployments
kubectl describe deployment nginx-deployment

# 擴展副本數
kubectl scale deployment nginx-deployment --replicas=5

# 更新映像檔版本（觸發滾動更新）
kubectl set image deployment/nginx-deployment nginx=nginx:1.26

# 查看滾動更新狀態
kubectl rollout status deployment/nginx-deployment

# 查看更新歷史
kubectl rollout history deployment/nginx-deployment

# 回滾到上一版本
kubectl rollout undo deployment/nginx-deployment
```

> **Rancher 操作提示**：在 Rancher UI 中，可以直接編輯 Deployment 的 YAML、調整副本數、觸發滾動更新，並查看每次部署的修訂歷史。

---

### 03 - Service 服務發現

Service 為一組 Pod 提供穩定的存取端點，支援多種類型。

**範例檔案：** [`examples/03-service/`](examples/03-service/)

| Service 類型 | 用途 | 存取範圍 |
|-------------|------|---------|
| **ClusterIP** | 叢集內部存取（預設） | 叢集內部 |
| **NodePort** | 透過 Node IP + Port 存取 | 叢集外部 |
| **LoadBalancer** | 透過雲端負載均衡器存取 | 網際網路 |

```bash
# 建立不同類型的 Service
kubectl apply -f examples/03-service/service-clusterip.yaml
kubectl apply -f examples/03-service/service-nodeport.yaml
kubectl apply -f examples/03-service/service-loadbalancer.yaml

# 查看 Service
kubectl get services

# 測試 ClusterIP（從叢集內部）
kubectl run test-pod --image=busybox --rm -it -- wget -qO- nginx-clusterip

# 測試 NodePort（從叢集外部）
# 存取 http://<NodeIP>:30080
```

```
                    ┌──────────────────────────────┐
                    │        Service Types          │
                    └──────────────────────────────┘

  Internet          NodePort / LB         ClusterIP
  ─────────► ┌──────────────────┐  ┌──────────────────┐
             │    Service        │  │    Service        │
             │  (NodePort:30080) │  │  (ClusterIP)     │
             └────────┬─────────┘  └────────┬─────────┘
                      │                      │
          ┌───────────┼───────────┐          │
          ▼           ▼           ▼          ▼
       ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
       │ Pod  │   │ Pod  │   │ Pod  │   │ Pod  │
       └──────┘   └──────┘   └──────┘   └──────┘
```

---

### 04 - Ingress 流量路由

Ingress 提供 HTTP/HTTPS 路由，將外部流量導向叢集內部的 Service。

**範例檔案：** [`examples/04-ingress/`](examples/04-ingress/)

```bash
# 建立 Ingress
kubectl apply -f examples/04-ingress/ingress.yaml

# 查看 Ingress
kubectl get ingress
kubectl describe ingress nginx-ingress
```

```
                    ┌─────────────────────────────────┐
                    │           Ingress Controller     │
   Internet ──────►│                                   │
                    │  myapp.example.com/     ──► web  │
                    │  myapp.example.com/api  ──► api  │
                    └─────────────────────────────────┘
```

> **Rancher 操作提示**：Rancher 預設整合了 Nginx Ingress Controller，可在 UI 中直接建立和管理 Ingress 規則。

---

### 05 - ConfigMap 與 Secret

ConfigMap 儲存設定資料，Secret 儲存機敏資訊（如密碼、API Key）。

**範例檔案：** [`examples/05-configmap-secret/`](examples/05-configmap-secret/)

```bash
# 建立 ConfigMap 和 Secret
kubectl apply -f examples/05-configmap-secret/configmap.yaml
kubectl apply -f examples/05-configmap-secret/secret.yaml

# 查看
kubectl get configmaps
kubectl describe configmap app-config
kubectl get secrets
kubectl describe secret app-secret

# 部署使用設定的 Pod
kubectl apply -f examples/05-configmap-secret/pod-with-config.yaml

# 驗證環境變數已注入
kubectl exec app-with-config -- env | grep APP_
```

> **重要提醒**：永遠不要將 Secret 的 YAML 檔案（包含明文密碼）提交到版本控制系統中。在 Rancher 中，可以透過 UI 安全地管理 Secret。

---

### 06 - 持久化儲存

使用 PersistentVolumeClaim（PVC）為 Pod 提供持久化儲存。

**範例檔案：** [`examples/06-persistent-volume/`](examples/06-persistent-volume/)

```bash
# 建立 PVC
kubectl apply -f examples/06-persistent-volume/pvc.yaml

# 部署帶有持久化儲存的 StatefulSet
kubectl apply -f examples/06-persistent-volume/statefulset.yaml

# 查看 PVC 狀態
kubectl get pvc
kubectl get pv
```

```
  ┌──────────┐     ┌──────────┐     ┌────────────────┐
  │   Pod    │────►│   PVC    │────►│ PersistentVolume│
  │          │     │ (請求)    │     │   (實際儲存)     │
  └──────────┘     └──────────┘     └────────────────┘
                                           │
                                    ┌──────┴──────┐
                                    │  Storage    │
                                    │  (Longhorn) │
                                    └─────────────┘
```

> **Rancher 操作提示**：Rancher 整合了 Longhorn 分散式儲存，可在 UI 中管理 Volume 的建立、快照與備份。安裝 Longhorn 只需在 Apps & Marketplace 中一鍵部署。

---

### 07 - Namespace 與資源配額

Namespace 提供叢集內的邏輯隔離，搭配 ResourceQuota 限制資源使用。

**範例檔案：** [`examples/07-namespace/`](examples/07-namespace/)

```bash
# 建立 Namespace 與資源配額
kubectl apply -f examples/07-namespace/namespace.yaml

# 查看 Namespace
kubectl get namespaces

# 查看資源配額
kubectl describe resourcequota dev-quota -n dev

# 在指定 Namespace 中部署
kubectl apply -f examples/02-deployment/deployment.yaml -n dev

# 切換預設 Namespace
kubectl config set-context --current --namespace=dev
```

> **Rancher 操作提示**：Rancher 的「Projects」功能可將多個 Namespace 分組管理，並統一設定資源配額與網路策略。這是 Rancher 相較於原生 K8s 的獨特功能。

---

### 08 - RBAC 權限管理

RBAC（Role-Based Access Control）控制使用者對 K8s 資源的存取權限。

**範例檔案：** [`examples/08-rbac/`](examples/08-rbac/)

```bash
# 建立 ServiceAccount、Role 和 RoleBinding
kubectl apply -f examples/08-rbac/rbac.yaml

# 測試權限
kubectl auth can-i list pods --namespace=dev --as=system:serviceaccount:dev:dev-user
kubectl auth can-i delete secrets --namespace=dev --as=system:serviceaccount:dev:dev-user
```

```
  ┌────────────┐     ┌──────────────┐     ┌───────────┐
  │   User /   │────►│ RoleBinding  │────►│   Role    │
  │   SA       │     │              │     │ (權限規則) │
  └────────────┘     └──────────────┘     └───────────┘
                                                │
                                    ┌───────────┴──────────┐
                                    │ pods: get, list      │
                                    │ deployments: create  │
                                    │ secrets: get         │
                                    └──────────────────────┘
```

> **Rancher 操作提示**：Rancher 提供圖形化的 RBAC 管理介面，支援整合 Active Directory、LDAP、GitHub、SAML 等外部認證系統，讓權限管理更加直觀。

---

### 09 - Helm 套件管理

Helm 是 Kubernetes 的套件管理工具，類似 apt/yum，可以快速部署複雜應用。

**範例檔案：** [`examples/09-helm/`](examples/09-helm/)

```bash
# 安裝 Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 新增常用 Helm Repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 搜尋 Chart
helm search repo wordpress

# 使用自訂 values 部署
helm install my-wordpress bitnami/wordpress \
  -f examples/09-helm/values-override.yaml \
  -n demo-app --create-namespace

# 查看已安裝的 Chart
helm list -A

# 升級
helm upgrade my-wordpress bitnami/wordpress \
  -f examples/09-helm/values-override.yaml \
  -n demo-app

# 回滾
helm rollback my-wordpress 1 -n demo-app

# 解除安裝
helm uninstall my-wordpress -n demo-app
```

> **Rancher 操作提示**：Rancher 的「Apps & Marketplace」內建了 Helm Chart 目錄，提供圖形化介面來搜尋、安裝和管理 Helm 應用，不需要命令列操作。

---

### 10 - 監控與告警

使用 Rancher Monitoring（基於 Prometheus + Grafana）監控叢集與應用。

**範例檔案：** [`examples/10-monitoring/`](examples/10-monitoring/)

```bash
# 在 Rancher UI 中安裝 Monitoring：
# Cluster Tools > Monitoring > Install

# 或使用 Helm 安裝
helm install rancher-monitoring rancher-monitoring \
  --repo https://charts.rancher.io \
  -n cattle-monitoring-system --create-namespace

# 建立 ServiceMonitor 抓取應用指標
kubectl apply -f examples/10-monitoring/service-monitor.yaml

# 查看 Prometheus targets
kubectl port-forward -n cattle-monitoring-system svc/rancher-monitoring-prometheus 9090:9090

# 查看 Grafana dashboards
kubectl port-forward -n cattle-monitoring-system svc/rancher-monitoring-grafana 3000:80
```

> **Rancher 操作提示**：Rancher Monitoring 整合提供預設的 Dashboard，涵蓋叢集資源、Node、Pod、Workload 等多維度監控，並支援自訂告警規則。

---

### 完整應用部署範例

綜合運用以上知識，部署一個完整的應用。

**範例檔案：** [`examples/full-app/`](examples/full-app/)

```bash
# 一鍵部署完整應用
kubectl apply -f examples/full-app/app-deployment.yaml

# 查看所有資源
kubectl get all -n demo-app

# 查看應用狀態
kubectl get pods -n demo-app -w

# 清理
kubectl delete -f examples/full-app/app-deployment.yaml
```

---

## Rancher 操作指南

### 透過 Rancher UI 管理叢集

| 功能 | 路徑 | 說明 |
|------|------|------|
| 叢集總覽 | Cluster Management | 查看所有叢集狀態 |
| 工作負載 | Workload > Deployments | 管理 Deployment、StatefulSet 等 |
| 服務發現 | Service Discovery | 管理 Service 和 Ingress |
| 儲存 | Storage > PersistentVolumeClaims | 管理持久化儲存 |
| 設定 | Config > ConfigMaps / Secrets | 管理設定與機敏資訊 |
| 監控 | Monitoring > Overview | 查看叢集監控面板 |
| 應用商店 | Apps & Marketplace | 瀏覽和安裝 Helm Chart |
| 使用者管理 | Users & Authentication | 管理使用者與權限 |
| CIS 掃描 | Cluster Tools > CIS Benchmark | 執行安全合規掃描 |

### Rancher 與原生 K8s 的差異

| 功能 | 原生 K8s | Rancher |
|------|---------|---------|
| 叢集管理 | 逐一管理 | 統一多叢集管理 |
| 使用者認證 | 基礎 RBAC | 整合 AD/LDAP/GitHub/SAML |
| 應用部署 | kubectl / Helm CLI | Web UI + Marketplace |
| 監控 | 自行安裝 Prometheus | 一鍵部署整合方案 |
| 儲存 | 外部方案 | Longhorn 整合 |
| 安全合規 | 自行配置 | CIS Benchmark 自動掃描 |
| GitOps | 自行搭建 | Fleet 內建支援 |
| 多租戶 | Namespace 隔離 | Project 分組管理 |

---

## 常用 kubectl 指令

### 查詢資源

```bash
kubectl get pods                          # 查看 Pod
kubectl get pods -o wide                  # 查看 Pod 詳細資訊（含 IP 與 Node）
kubectl get all                           # 查看所有資源
kubectl get all -n <namespace>            # 查看指定 Namespace 的所有資源
kubectl describe pod <pod-name>           # 查看 Pod 詳細描述
kubectl logs <pod-name>                   # 查看 Pod 日誌
kubectl logs <pod-name> -c <container>    # 查看多容器 Pod 中指定容器的日誌
kubectl logs <pod-name> -f                # 即時追蹤日誌
```

### 操作資源

```bash
kubectl apply -f <file.yaml>              # 建立或更新資源
kubectl delete -f <file.yaml>             # 刪除資源
kubectl edit deployment <name>            # 直接編輯資源
kubectl exec -it <pod-name> -- /bin/bash  # 進入 Pod Shell
kubectl port-forward <pod-name> 8080:80   # 本地端口轉發
kubectl cp <pod-name>:/path /local/path   # 從 Pod 複製檔案
```

### Deployment 操作

```bash
kubectl scale deployment <name> --replicas=5    # 擴展副本
kubectl rollout status deployment <name>        # 查看更新狀態
kubectl rollout history deployment <name>       # 查看更新歷史
kubectl rollout undo deployment <name>          # 回滾到上一版本
kubectl rollout restart deployment <name>       # 重新啟動 Pod
```

### 除錯

```bash
kubectl get events --sort-by=.lastTimestamp     # 查看事件（排序）
kubectl top nodes                               # 查看 Node 資源使用
kubectl top pods                                # 查看 Pod 資源使用
kubectl get pods --field-selector=status.phase=Failed  # 查看失敗的 Pod
```

---

## 學習資源

- [Kubernetes 官方文件](https://kubernetes.io/docs/)
- [Rancher 官方文件](https://ranchermanager.docs.rancher.com/)
- [K3s 官方文件](https://docs.k3s.io/)
- [RKE2 官方文件](https://docs.rke2.io/)
- [Longhorn 官方文件](https://longhorn.io/docs/)
- [Helm 官方文件](https://helm.sh/docs/)
- [Rancher Desktop](https://rancherdesktop.io/)
- [SUSE & Rancher Community](https://community.suse.com/)

---

## 專案結構

```
rancher-k8s-tutorial/
├── README.md                              # 教程說明文件
└── examples/                              # 範例 YAML 檔案
    ├── 01-basic-pod/                      # Pod 基礎範例
    │   ├── pod.yaml                       #   單一 Pod
    │   └── multi-container-pod.yaml       #   多容器 Pod（Sidecar）
    ├── 02-deployment/                     # Deployment 範例
    │   └── deployment.yaml                #   含滾動更新與健康檢查
    ├── 03-service/                        # Service 範例
    │   ├── service-clusterip.yaml         #   ClusterIP 類型
    │   ├── service-nodeport.yaml          #   NodePort 類型
    │   └── service-loadbalancer.yaml      #   LoadBalancer 類型
    ├── 04-ingress/                        # Ingress 範例
    │   └── ingress.yaml                   #   HTTP 路由與 TLS
    ├── 05-configmap-secret/               # 設定管理範例
    │   ├── configmap.yaml                 #   ConfigMap
    │   ├── secret.yaml                    #   Secret
    │   └── pod-with-config.yaml           #   使用設定的 Pod
    ├── 06-persistent-volume/              # 持久化儲存範例
    │   ├── pvc.yaml                       #   PersistentVolumeClaim
    │   └── statefulset.yaml               #   StatefulSet + PVC
    ├── 07-namespace/                      # Namespace 範例
    │   └── namespace.yaml                 #   Namespace + ResourceQuota
    ├── 08-rbac/                           # 權限管理範例
    │   └── rbac.yaml                      #   Role + RoleBinding
    ├── 09-helm/                           # Helm 範例
    │   └── values-override.yaml           #   Values 覆寫範例
    ├── 10-monitoring/                     # 監控範例
    │   └── service-monitor.yaml           #   ServiceMonitor
    └── full-app/                          # 完整應用範例
        └── app-deployment.yaml            #   整合所有概念的完整部署
```

---

## 授權

本教程採用 [MIT License](LICENSE) 授權。
