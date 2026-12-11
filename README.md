# ArgoCD GitOps on Ministack AWS EKS 項目

## 一、項目簡介
### 使用 `kube-prometheus-stack`，部署搭建監控系統 Prometheus + Grafana 

在上一個 ArgoCD GitOps on Ministack AWS EKS 項目的基礎上

> 這裡採用 "**多 Repo 模式架構**" 進行管理，將 `kube-prometheus-stack` 監控服務的 helm values 等，日常業務調整修改的配置抽離出來獨立一個 Manifest Repo，給負責該業務運維人員進行配置修改和業務調整，ArgoCD GitOps Control Plane 等核心配置統一放在 ArgoCD Config Repo 給 infra 基礎設施運維同仁管理

### 項目知識點

**1. Ministack模擬 AWS EKS (K3s Server Container)**：<br> MiniStack 是 AWS API Emulator，自從老牌 LocalStack 收費後，開源社區發行的免費開源 AWS模擬器，而 k3s Server 是由 MiniStack 動態建立的獨立 Docker Sidecar Container，**MiniStack 透過 Docker Socket 操作 Docker Host，建立及管理 k3s Server Container，藉此模擬 AWS EKS 的 Kubernetes Cluster**
<br>
<br>

**2. K3s Agent Node**：<br>
因為 Ministack模擬 AWS EKS 只有動態建立 K3s Server，所以需要使用另外 docker compose 啟動兩個容器，`k3s-agent-1` 和 `k3s-agent-2`，再通過使用 K3s Server 的 Node Token 驗證加入到 K3s 集群，"**Ministack模擬 AWS EKS (K3s Server Container)**"

- 補充 1 : <br>
**Mount Propagation 模式**需要修改成 `shared`，Container 裡面的 Root Mount 是 `private`，而 Node Exporter 要求 `HostToContainer（rshared or rslave）`，就可能發生報錯 `path "/" is mounted on "/" but it is not a shared or slave mount`
<br>
<br>

- 補充 2 : <br>
**K3s Server 是由 MiniStack 動態建立的獨立 Docker Sidecar Container**，不像 K3s Agent Node 是自定義 docker compose 建立，**這裡不深入研究探討如何將 MiniStack 動態建立的獨立 Docker Sidecar Container 的 Mount Propagation 模式修改成`shared`** (後面有機會再研究)
<br>
<br>

**3. K3s CSI Driver**：<br>
K3s 內建 Rancher 的 Local Path Provisioner (`rancher.io/local-path`)，StorageClass：`local-path`，**Kubernetes 將動態 PV 建立工作交給 Local Path Provisioner Controller，主要是在 K3s Node 的 Linux 檔案系統建立目錄，再把目錄提供給 Pod 使用，StorageClass `local-path` 的 volumeBindingMode: WaitForFirstConsumer，讓 Scheduler 先決定 Pod 要在哪一個 Node 執行，再讓 Provisioner 在正確的 Node 建立 Volume**
<br>
<br>
**4. ArgoCD**：<br>
運行在Kubernetes 集群的 GitOps 持續部署(CD，Continuous Deployment)工具，**這邊使用 ArgoCD + GitHub Repository 來實踐GitOps，用 GitHub Repository 作為 "單一可信任資料來源(Single Source of Truth)" 進行管理和 DevOps 自動化部署工作流**
<br>
<br>
**5. ArgoCD Multi-Source模式**：<br>
將 Source 1：Helm Chart Repository 和 Source 2：Helm Values Repository 等不同 Repository 的資料組合起來，產生 Kubernetes Manifests，最後透過 Sync 部署至 Kubernetes Cluster
<br>
<br>
**6. 多 Repo 架構**：

- Repo A：`argocd-config` — 中央管理層 GitOps Control Plane，Application / ApplicationSet 負責聲明部署什麼、部署到哪裡、使用哪個版本，AppProject 負責管理權限範圍。

- Repo B、C、D...：各微服務 Repository — 各團隊負責應用服務、代碼、Dockerfile、Kubernetes Manifests，以及鏡像image版本等。

<br>

**7. Grafana Dashboard 配置**： <br>
考慮到讓業務運維人員可以自行調整，簡化架構，不使用 `Kustomize configMapGenerator`，也不啟用 `Grafana Sidecar Dashboard Provisioning`，可自行 Grafana Web UI 手動導入開源模板，在Grafana Labs 搜索開源的 Dashboard ID

<br>

> **項目之間的關係**  
> 1. **GitHub Workflow 項目的 python-fastapi 鏡像。用來模擬報錯，測試告警通知**   
>> - GitHub Workflow 項目的持續交付 (CI，Continuous Delivery)，GitHub Action Pipeline 代碼自動化測試、集成打包docker image鏡像推送到 GHCR (GitHub Container Registry) 免費鏡像倉庫，這邊使用 GHCR 鏡像源的 python-fastapi  
>> - **新鏡像（多增加支持 amd64,arm64 架構）**：ghcr.io/jerrychang-workspace/githubworkflow/python-fastapi:sha-66fa700   
>> - **舊鏡像（只支持 x64 架構）**：ghcr.io/jerrychang-workspace/githubworkflow/python-fastapi:sha-b19b882
> 2. **ministack-gitops-argocd 項目的 ArgoCD App of Apps 架構**
>> - `monitoring-repo` 建立在上一個 **ArgoCD GitOps on Ministack AWS EKS 項目的基礎上**


## 二、項目背景
用免費開源、最低成本的方式來搭建開發環境，學習 ArgoCD GitOps 工作流和 Ministack 模擬AWS EKS搭建，以 ArgoCD + GitHub Repository 為實踐場景，建立 "單一可信任資料來源(Single Source of Truth)" 進行管理和自動化部署的 DevOps 運維工作流，使用多 Repo 架構管理各團隊負責的業務服務


## 三、項目架構

 
(使用 **draw.io** 畫圖展示)

### kube-prometheus-stack 架構








## 四、ArgoCD GitOps on Ministack AWS EKS 項目啟動和測試 ( ArgoCD App of Apps 架構 )


### k3s 集群
 > 1. **Ministack AWS模擬器**
 > 2. **Ministack 模擬 AWS EKS (K3s Server Container)**
 > 3. **Worker Nodes (K3s Agent Container)**

![alt text](docs/images/k3s-cluster.webp)


### 創建 Root Application CR  

```markdown
# 創建 Root Application CR 
kubectl apply -f root-app.yaml
# 查詢 命名空間 argocd 下的 applications
kubectl get applications -n argocd

## 也可以透過本機瀏覽器訪問 ArgoCD Web UI https://localhost:8080/ 來查看ArgoCD、K8s資源狀況
```


![alt text](docs/images/root-app.webp)

![alt text](docs/images/argocd-apps.webp)

### kube-prometheus-stack Application CR 
![alt text](docs/images/kube-prometheus-stack-apps.webp)

### Worker Nodes： `k3s-agent-1` 和 `k3s-agent-2` 規格 ( linux/arm64 架構)

![alt text](docs/images/node-linux-arm64.webp)

### K3s 內建 Rancher 的 Local Path Provisioner (`rancher.io/local-path`)，StorageClass：`local-path`

![alt text](docs/images/local-path-provisioner.webp)

### StorageClass：`local-path`

![alt text](docs/images/storageclass-local-path.webp)

### PVC (PersistentVolumeClaim) 指定 `storageClassName: local-path`，StorageClass 動態生成 PV，通過指定的 Provisioner 自動建立對應的 PV (PersistentVolume)

![alt text](docs/images/pvc-pv.webp)


### Prometheus Web UI ( port:9090 )
#### `kube-state-metrics`: 收集 Kubernetes Object 狀態

![alt text](docs/images/prometheus-promql-up.webp)


#### `node-expoter`: 收集 Kubernetes Node 主機 Metrics

![alt text](docs/images/prometheus-promql-node.webp)

#### `node-expoter` 需要打標籤，部署到指定 `k3s-agent-1` 和 `k3s-agent-2` Node

```markdown
# 建立一個專門控制 Node Exporter 部署範圍的 Label : `monitoring-node-exporter=true`
# 在 Kubernetes 管理節點執行：

kubectl label node k3s-agent-1 monitoring-node-exporter=true
kubectl label node k3s-agent-2 monitoring-node-exporter=true

kubectl get nodes -L monitoring-node-exporter
```

![alt text](docs/images/label-nodeSelecter.webp)


#### DaemonSet `node-expoter` (Node 層級)

![alt text](docs/images/node-exporter-deamonset-pod.webp)

#### `node-expoter` pod 已創建到 `k3s-agent-1` 和 `k3s-agent-2` 指定 Worker Nodes

![alt text](docs/images/node-exporter.webp)

#### `node-expoter`: 收集 Kubernetes Node 主機 Metrics

![alt text](docs/images/prometheus-node-exporter.webp)



### Grafana Web UI ( port:3000 )

![alt text](docs/images/grafana-dashboard.webp)

```markdown
# 取得 Grafana 默認 Admin 帳密 
# 默認由 Helm Chart 管理 Admin Secret，可以直接取得帳密
# Username
kubectl get secret kube-prometheus-stack-grafana -n monitoring -o jsonpath='{.data.admin-user}' | base64 -d

admin

# Password (隨機密碼)
kubectl get secret kube-prometheus-stack-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d
```

![alt text](docs/images/grafana-dashboard-admin.webp)


### Grafana DashBoard 導入 (可以到 Grafana Labs 找開源模板)

#### 導入 DashBoard 模板
![alt text](docs/images/import-dashboard.webp)

#### DashBoard 的數據源設置 ( Data Source 數據源：prometheus )
![alt text](docs/images/dashboard-data-source.webp)

DashBoard ID : 15757
![alt text](docs/images/dashboard-id-15757.webp)

DashBoard ID : 15759
![alt text](docs/images/dashboard-id-15759.webp)

DashBoard ID : 14928
![alt text](docs/images/dashboard-id-14928.webp)


### 設置 Alerting 告警通知

![alt text](docs/images/contact-point.webp)

#### 設置 Contact Point 發送告警通知的方式 (這邊用 Telegram)

![alt text](docs/images/create-contact-point.webp)

#### Notification 通知方式選擇 Telegram，填寫 Telegram Bot API Token 和 Chat ID
![alt text](docs/images/telegram-notification.webp)

> **Contact Point 引用設置好的 Notification Templates**



#### 設置 Alert Rules ( 這邊用 `kube-state-metrics`收集 Kubernetes Object 狀態的 metric指標數據，設置告警等觸發條件 )

![alt text](docs/images/alert-rules.webp)

![alt text](docs/images/new-alert-rule.webp)

![alt text](docs/images/new-alert-rule-backoff.webp)

#### Alert Rule : Pod Status `ImagePullBackOff` 

![alt text](docs/images/imagepullbackoff.webp)


### 測試監控告警通知 ( Worker Node 是 linux/arm64架構 )

```markdown
# 將 git 上的 python-fastapi 鏡像換成之前舊鏡像
> - **新鏡像（多增加支持 amd64,arm64 架構）**：ghcr.io/jerrychang-workspace/githubworkflow/python-fastapi:sha-66fa700   
> - **舊鏡像（只支持 x64 架構）**：ghcr.io/jerrychang-workspace/githubworkflow/python-fastapi:sha-b19b882
```
![alt text](docs/images/errimage.webp)


```markdown
之前 GitHub Workflow 項目的持續交付 (CI，Continuous Delivery)，GitHub Action Pipeline 代碼自動化測試、集成打包docker image鏡像推送到 GHCR (GitHub Container Registry) 

# GitHub-hosted Runner Linux（ubuntu-latest）：默認為 x64 架構
```

![alt text](docs/images/errimage-log.webp)


#### 收到 Telegram Alert 告警通知

![alt text](docs/images/telegram-alert.webp)





