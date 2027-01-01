# agent-sandbox

オンプレミス／ローカル Kubernetes 環境（MetalLB + NFS CSI）上に `kubernetes-sigs/agent-sandbox` を構築し、事前ウォームアップ済みの Python サンドボックス（`SandboxWarmPool`）、ルーティング層（`sandbox-router`）、および外部 AI エージェントから操作するための MCP サーバーを立ち上げて検証します。
最大の利点は、LLMで生成されたPythonコードの実行ごとに隔離された環境を動的に払い出し、使い終わったら破棄できる点です。常時待ち受けの`Deployment`では前の実行が残したファイルや変数、クラッシュや同時実行の競合が波及しやすいのに対し、Sandboxなら状態汚染や侵害の横展開を防げます。`SandboxWarmPool`で起動遅延を抑え、`sandbox-router`とMCPでセッション管理も両立できます。

## 全体アーキテクチャ

- **インフラ基盤**: MetalLB（`LoadBalancer` IP 払い出し）＋ NFS CSI ドライバ（`/workspace` 用の永続ストレージ）
- **サンドボックス基盤**: `agent-sandbox-controller`、`SandboxTemplate`、`SandboxWarmPool`、`SandboxClaim`
- **通信・制御層**: `sandbox-router`（サンドボックスへのルーティング）＋ `sandbox-mcp-server`（MCP 経由で Claim 作成・コード実行・削除を仲介）

```mermaid
stateDiagram-v2
    direction TB

    Prompt : プロンプト入力 (MCP / Claude)
    Warm : プール待機 (Ready / PVC Bound)
    Claiming : 払い出し中 (SandboxAdopted)
    Refill : プール補充 (DESIRED=2 維持)
    Running : 実行中 (router -> :8888 / NFS)
    PendingDelete : 完了・削除待ち
    Terminating : 破棄中 (Pod & PVC 解放)
    Done : 破棄完了 (状態隔離)

    Prompt --> Claiming : 1. Claim 作成
    Warm --> Claiming : 2. 個体引き取り
    Claiming --> Refill : 3. 欠員補充 (非同期)
    Refill --> Warm : 補充完了
    Claiming --> Running : 4. ルーティング
    Running --> PendingDelete : 5. 結果返却
    PendingDelete --> Terminating : 6. Claim 削除
    Terminating --> Done : 完了
```


## 構築・検証手順

### 0. 各ノードのスペック
| Node名 | CPU | Memory | IP Address |
|---|---|---|---|
| master | 4 | 6GB | 192.168.33.100 |
| worker1 | 4 | 12GB | 192.168.33.101 |

### 0-1. Hypervisorのインストール
>https://www.oracle.com/jp/virtualization/technologies/vm/downloads/virtualbox-downloads.html

#### 0-1-1. 既存のホストオンリーネットワークを確認
```
VBoxManage list hostonlynets
```
#### 0-1-2. 192.168.33.0/24 用に新規作成する場合
```
VBoxManage hostonlynet add \
  --name="HostInterfaceNetworking-vboxnet0" \
  --netmask="255.255.255.0" \
  --lower-ip="192.168.33.1" \
  --upper-ip="192.168.33.254" \
  --enable
sudo mkdir -p /etc/vbox
echo "* 192.168.33.0/24" | sudo tee -a /etc/vbox/networks.conf
```

### 0-2. Vagrantのインストール
>https://developer.hashicorp.com/vagrant/install

### 0-3. gitのインストール & git clone
>https://git-scm.com/downloads
```
git clone https://github.com/developer-onizuka/agent-sandbox
cd agent-sandbox
```

### 0-4. NFS server / Master node / Worker nodeを起動する
```
cd nfs
vagrant up
cd ..
```
```
cd kubernetes
vagrant up
```

### 0-5. Master nodeへのログイン & git clone
```
vagrant ssh master
```

### 0-6. Kubernetesクラスタの確認
```
kubectl get nodes -A -o wide
kubectl get pods -A -o wide
```
```
$ kubectl get nodes -A -o wide
NAME      STATUS   ROLES           AGE   VERSION   INTERNAL-IP      EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME
master    Ready    control-plane   67m   v1.33.3   192.168.33.100   <none>        Ubuntu 24.04.2 LTS   6.8.0-53-generic   containerd://1.7.27
worker1   Ready    node            67m   v1.33.3   192.168.33.101   <none>        Ubuntu 24.04.2 LTS   6.8.0-53-generic   containerd://1.7.27
```
```
$ kubectl get pods -A -o wide
NAMESPACE        NAME                                       READY   STATUS    RESTARTS   AGE   IP               NODE      NOMINATED NODE   READINESS GATES
kube-system      calico-kube-controllers-7498b9bb4c-lngsr   1/1     Running   0          67m   10.10.219.66     master    <none>           <none>
kube-system      calico-node-4wbbs                          1/1     Running   0          67m   192.168.33.101   worker1   <none>           <none>
kube-system      calico-node-8bt9k                          1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
kube-system      coredns-674b8bbfcf-5strr                   1/1     Running   0          67m   10.10.219.67     master    <none>           <none>
kube-system      coredns-674b8bbfcf-kqn54                   1/1     Running   0          67m   10.10.219.65     master    <none>           <none>
kube-system      csi-nfs-controller-8fdc6755d-78qxc         5/5     Running   0          46m   192.168.33.101   worker1   <none>           <none>
kube-system      csi-nfs-node-kjqnr                         3/3     Running   0          46m   192.168.33.100   master    <none>           <none>
kube-system      csi-nfs-node-x2g8q                         3/3     Running   0          46m   192.168.33.101   worker1   <none>           <none>
kube-system      etcd-master                                1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
kube-system      kube-apiserver-master                      1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
kube-system      kube-controller-manager-master             1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
kube-system      kube-proxy-2xdcj                           1/1     Running   0          67m   192.168.33.101   worker1   <none>           <none>
kube-system      kube-proxy-slq7w                           1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
kube-system      kube-scheduler-master                      1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
metallb-system   controller-58fdf44d87-66bfg                1/1     Running   0          67m   10.10.235.129    worker1   <none>           <none>
metallb-system   speaker-ldcz4                              1/1     Running   0          67m   192.168.33.100   master    <none>           <none>
metallb-system   speaker-v8vn6                              1/1     Running   0          67m   192.168.33.101   worker1   <none>           <none>
```

### 1. 基盤インフラのセットアップ（MetalLB / NFS CSI）

オンプレ環境で `type: LoadBalancer` の Service に外部 IP（例: `192.168.33.x`）を割り当てるための MetalLB と、サンドボックスごとの `/workspace`（`ReadWriteOnce` / `1Gi`）を動的プロビジョニングするための NFS CSI ドライバを導入します。

```bash
git clone https://github.com/developer-onizuka/agent-sandbox
cd agent-sandbox/
kubectl apply -f metallb-ipaddress.yaml
./install-csi-driver.sh
kubectl apply -f storageclass-vm-nfs.yaml
```

### 2. `agent-sandbox` の導入と環境変数設定

本体コントローラと拡張 CRD（`SandboxTemplate` / `SandboxWarmPool` / `SandboxClaim` など）を投入し、検証用 Namespace（`agent-sandbox-demo`）を作成して現在のコンテキストに設定します。

```bash
export ROUTER_IMAGE=registry.k8s.io/agent-sandbox/sandbox-router-go:v1.0.12
export SANDBOX_NAMESPACE=agent-sandbox-demo
export SANDBOX_TEMPLATE_NAME=python-runtime-template
```

```bash
export VERSION="v1.0.2"
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/${VERSION}/sandbox-with-extensions.yaml
kubectl wait --for=condition=Ready pod -l app=agent-sandbox-controller -n agent-sandbox-system --timeout=120s
```

```bash
kubectl get pods -n agent-sandbox-system
kubectl create namespace agent-sandbox-demo
kubectl config set-context --current --namespace=agent-sandbox-demo
```

### 3. Python 実行用 `SandboxTemplate` の作成と適用

ポート `8888` の Python ランタイムコンテナ、ヘルスプローブ、リソース要求、`/workspace` の NFS マウント設定を定義し、`envsubst` で環境変数を展開して適用します。`runtimeClassName`（`gvisor` / `kata-qemu`）は任意で有効化できます。

```bash
cat << 'EOF' > python-sandbox-template.yaml
apiVersion: extensions.agents.x-k8s.io/v1beta1
kind: SandboxTemplate
metadata:
  # The test_client.py expects the template to have this name
  name: ${SANDBOX_TEMPLATE_NAME}
  namespace: ${SANDBOX_NAMESPACE}
spec:
  podTemplate:
    spec:
      # Optional: uncomment one of the lines below to enable sandbox isolation.
      # runtimeClassName: gvisor      # gVisor (see examples/quickstart/gvisor.md)
      # runtimeClassName: kata-qemu   # Kata Containers (see examples/quickstart/kata-containers.md)
      securityContext:
        fsGroup: 1000
        supplementalGroups:
          - 1000
      containers:
        - name: python-runtime
          # The test_client.py expects the image to be agent-sandbox/examples/python-runtime-sandbox
          image: us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/python-runtime-sandbox:latest-main
          ports:
            - containerPort: 8888
          readinessProbe:
            httpGet:
              path: "/"
              port: 8888
            initialDelaySeconds: 0
            periodSeconds: 1
          livenessProbe:
            httpGet:
              path: "/"
              port: 8888
            initialDelaySeconds: 2
            periodSeconds: 10
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
              ephemeral-storage: "512Mi"
          volumeMounts:
            - name: workspace
              mountPath: /workspace
      restartPolicy: "OnFailure"
  envVarsInjectionPolicy: Allowed
  volumeClaimTemplatesPolicy: Overrides
  volumeClaimTemplates:
    - metadata:
        name: workspace
      spec:
        storageClassName: nfs-vm-csi
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: "1Gi"
EOF
```

```bash
envsubst '${SANDBOX_NAMESPACE} ${SANDBOX_TEMPLATE_NAME}' < python-sandbox-template.yaml | kubectl apply -f -
kubectl describe sandboxtemplates.extensions.agents.x-k8s.io python-runtime-template
```

### 4. `SandboxWarmPool` による事前起動と確認

リクエスト到着前に Ready 状態のサンドボックスと PVC を確保し、コールドスタートによる遅延を抑えます。

```bash
kubectl apply -f - <<EOF
apiVersion: extensions.agents.x-k8s.io/v1beta1
kind: SandboxWarmPool
metadata:
  name: python-warmpool
  namespace: agent-sandbox-demo
spec:
  replicas: 2
  sandboxTemplateRef:
    name: python-runtime-template
EOF
```

```bash
kubectl exec -it pods/python-warmpool-xxxxx -- mount

```
```
kubectl get sandboxclaim,sandboxwarmpool,sandbox,pvc -n agent-sandbox-demo
```

```text
$ kubectl get sandboxclaim,sandboxwarmpool,sandbox,pvc -n agent-sandbox-demo
NAME                                                         READY   DESIRED   AGE
sandboxwarmpool.extensions.agents.x-k8s.io/python-warmpool   2       2         5m53s

NAME                                            READY   REASON              AGE
sandbox.agents.x-k8s.io/python-warmpool-8fml6   True    DependenciesReady   5m53s
sandbox.agents.x-k8s.io/python-warmpool-t8l4q   True    DependenciesReady   5m53s

NAME                                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/workspace-python-warmpool-8fml6   Bound    pvc-6eefca0b-cd7b-4709-b852-c5e00a309030   1Gi        RWO            nfs-vm-csi     <unset>                 5m53s
persistentvolumeclaim/workspace-python-warmpool-t8l4q   Bound    pvc-21f65810-d512-4e64-a3d4-c89e0735a68c   1Gi        RWO            nfs-vm-csi     <unset>                 5m53s
```

### 5. `SandboxClaim` の払い出し・引き取り・返却（削除）挙動

`SandboxClaim` を作成するとプール済みの個体が引き取られ（`SandboxAdopted`）、同時に `DESIRED=2` を維持するための補充用 Sandbox が作成されます。Claim を削除すると引き取られていた個体と PVC が片付けられます。

```bash
kubectl apply -f - <<EOF
apiVersion: extensions.agents.x-k8s.io/v1beta1
kind: SandboxClaim
metadata:
  name: quickstart-test
  namespace: agent-sandbox-demo
spec:
  warmPoolRef:
    name: python-warmpool
EOF
```

```
kubectl get sandboxclaim,sandboxwarmpool,sandbox,pvc -n agent-sandbox-demo
```

```text
$ kubectl get sandboxclaim,sandboxwarmpool,sandbox,pvc -n agent-sandbox-demo
NAME                                                      READY   SANDBOX                 REASON              AGE
sandboxclaim.extensions.agents.x-k8s.io/quickstart-test   True    python-warmpool-8fml6   DependenciesReady   10s

NAME                                                         READY   DESIRED   AGE
sandboxwarmpool.extensions.agents.x-k8s.io/python-warmpool   2       2         13m

NAME                                            READY   REASON              AGE
sandbox.agents.x-k8s.io/python-warmpool-8fml6   True    DependenciesReady   13m
sandbox.agents.x-k8s.io/python-warmpool-s5wvw   True    DependenciesReady   10s
sandbox.agents.x-k8s.io/python-warmpool-t8l4q   True    DependenciesReady   13m

NAME                                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/workspace-python-warmpool-8fml6   Bound    pvc-6eefca0b-cd7b-4709-b852-c5e00a309030   1Gi        RWO            nfs-vm-csi     <unset>                 13m
persistentvolumeclaim/workspace-python-warmpool-s5wvw   Bound    pvc-e82e83d3-40ea-43e4-ae11-9aa40e5c2219   1Gi        RWO            nfs-vm-csi     <unset>                 10s
persistentvolumeclaim/workspace-python-warmpool-t8l4q   Bound    pvc-21f65810-d512-4e64-a3d4-c89e0735a68c   1Gi        RWO            nfs-vm-csi     <unset>                 13m
```

#### 5-1. どの個体が引き取られたか・イベント履歴

```text
$ kubectl describe sandboxclaim quickstart-test -n agent-sandbox-demo
Name:         quickstart-test
Namespace:    agent-sandbox-demo
Labels:       <none>
Annotations:  agents.x-k8s.io/claim-first-ready-at: 2026-12-31T03:37:18.239719131Z
              agents.x-k8s.io/controller-first-observed-at: 2026-12-31T03:37:18.193854381Z
              agents.x-k8s.io/sandbox-name: python-warmpool-8fml6
API Version:  extensions.agents.x-k8s.io/v1beta1
Kind:         SandboxClaim
Metadata:
  Creation Timestamp:  2026-12-31T03:37:18Z
  Generation:          2
  Resource Version:    12200
  UID:                 4a04a58e-a171-4e4f-b554-049979d5045f
Spec:
  Additional Pod Metadata:
  Warm Pool Ref:
    Name:  python-warmpool
Status:
  Conditions:
    Last Transition Time:  2026-12-31T03:24:25Z
    Message:               Pod is Ready
    Observed Generation:   2
    Reason:                DependenciesReady
    Status:                True
    Type:                  Ready
  Sandbox:
    Name:  python-warmpool-8fml6
    Pod I Ps:
      10.10.235.136
Events:
  Type    Reason          Age   From                     Message
  ----    ------          ----  ----                     -------
  Normal  SandboxAdopted  102s  sandboxclaim-controller  Adopted warm pool Sandbox "python-warmpool-8fml6"
```

```text
$ POD_NAME=$(kubectl get sandboxclaim quickstart-test -o jsonpath='{.status.sandbox.name}')
echo "Sandbox pod: $POD_NAME"
Sandbox pod: python-warmpool-8fml6
```

```text
$ kubectl describe sandboxwarmpool python-warmpool -n agent-sandbox-demo
Name:         python-warmpool
Namespace:    agent-sandbox-demo
Labels:       <none>
Annotations:  <none>
API Version:  extensions.agents.x-k8s.io/v1beta1
Kind:         SandboxWarmPool
Metadata:
  Creation Timestamp:  2026-12-31T03:24:09Z
  Generation:          1
  Resource Version:    12240
  UID:                 51aa538b-83aa-4915-8c27-ddf29199c30c
Spec:
  Replicas:  2
  Sandbox Template Ref:
    Name:  python-runtime-template
Status:
  Observed Generation:  1
  Ready Replicas:       2
  Replicas:             2
  Selector:             agents.x-k8s.io/warm-pool-sandbox=99619c39
Events:                 <none>
```

```bash
kubectl delete sandboxclaim quickstart-test
```

```text
$ kubectl get sandboxclaim,sandboxwarmpool,sandbox,pvc -n agent-sandbox-demo
NAME                                                         READY   DESIRED   AGE
sandboxwarmpool.extensions.agents.x-k8s.io/python-warmpool   2       2         18m

NAME                                            READY   REASON              AGE
sandbox.agents.x-k8s.io/python-warmpool-s5wvw   True    DependenciesReady   5m50s
sandbox.agents.x-k8s.io/python-warmpool-t8l4q   True    DependenciesReady   18m

NAME                                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/workspace-python-warmpool-s5wvw   Bound    pvc-e82e83d3-40ea-43e4-ae11-9aa40e5c2219   1Gi        RWO            nfs-vm-csi     <unset>                 5m50s
persistentvolumeclaim/workspace-python-warmpool-t8l4q   Bound    pvc-21f65810-d512-4e64-a3d4-c89e0735a68c   1Gi        RWO            nfs-vm-csi     <unset>                 18m
```

### 6. `sandbox-router` のデプロイと外部公開

Kustomize マニフェストのイメージタグを `v1.0.12` に差し替えて適用します。

```bash
kubectl kustomize sandbox-router/deploy/ \
  | sed "s|registry.k8s.io/agent-sandbox/sandbox-router-go:latest|${ROUTER_IMAGE}|" \
  | kubectl apply -f -

kubectl rollout status deployment/sandbox-router -n agent-sandbox-system --timeout=120s
```

```text
# Check router pods
kubectl get pods -l app=sandbox-router -n agent-sandbox-system

# Check router service
kubectl get svc sandbox-router-svc -n agent-sandbox-system

# Test router health
kubectl port-forward svc/sandbox-router-svc 8080:8080 -n agent-sandbox-system &
PF_PID=$!
sleep 2
curl http://localhost:8080/healthz
# Should return: {"status":"ok"}
kill $PF_PID
```

### 7. MCP サーバーのビルド・デプロイと認証設定

`mcp-server` イメージをビルドして Push し、24 時間有効なトークンを Secret に格納したうえで、RBAC・Deployment・LoadBalancer Service を適用します。

```bash
cd clients/integrations/mcp-server
sudo docker login -u developeronizuka
sudo docker build -t developeronizuka/sandbox-mcp-server:v1.0.12 .
sudo docker push developeronizuka/sandbox-mcp-server:v1.0.12
```

```bash
export ROUTER_TOKEN=$(kubectl create token default -n agent-sandbox-system --duration=24h)
: "${ROUTER_TOKEN:?ROUTER_TOKEN is not set}"
ROUTER_HEADERS_JSON=$(printf '{"Authorization":"Bearer %s"}' "$ROUTER_TOKEN")
```

```bash
cat <<EOF> sandbox-mcp-server.yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: sandbox-mcp-env
  namespace: agent-sandbox-system
type: Opaque
stringData:
  ROUTER_TOKEN: '${ROUTER_TOKEN}'
  K8S_SANDBOX_CONNECTION__EXTRA_HEADERS: '${ROUTER_HEADERS_JSON}'
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sandbox-mcp-server
  namespace: agent-sandbox-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: sandbox-mcp-server-role
rules:
  - apiGroups: ["extensions.agents.x-k8s.io"]
    resources: ["sandboxclaims"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: ["agents.x-k8s.io"]
    resources: ["sandboxes"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: sandbox-mcp-server-binding
subjects:
  - kind: ServiceAccount
    name: sandbox-mcp-server
    namespace: agent-sandbox-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: sandbox-mcp-server-role
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sandbox-mcp-server
  namespace: agent-sandbox-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sandbox-mcp-server
  template:
    metadata:
      labels:
        app: sandbox-mcp-server
    spec:
      serviceAccountName: sandbox-mcp-server
      containers:
        - name: mcp-server
          image: developeronizuka/sandbox-mcp-server:v1.0.12
          imagePullPolicy: Always
          ports:
            - containerPort: 8000
              name: http
          envFrom:
            - secretRef:
                name: sandbox-mcp-env
          env:
            - name: K8S_SANDBOX_CONNECTION__TYPE
              value: "direct"
            - name: K8S_SANDBOX_CONNECTION__API_URL
              value: "http://sandbox-router-svc.agent-sandbox-system.svc.cluster.local:8080"
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 15
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: sandbox-mcp-server
  namespace: agent-sandbox-system
spec:
  type: LoadBalancer
  selector:
    app: sandbox-mcp-server
  ports:
    - name: http
      port: 8000
      targetPort: 8000
EOF

kubectl apply -f sandbox-mcp-server.yaml
```

```text
$ kubectl get pods -n agent-sandbox-system
NAME                                       READY   STATUS    RESTARTS   AGE
agent-sandbox-controller-76b67b7c6-rc5hh   1/1     Running   0          162m
sandbox-mcp-server-6c45f9b46f-2g2hb        1/1     Running   0          30s
sandbox-router-85757d54c5-88f7q            1/1     Running   0          8m57s
sandbox-router-85757d54c5-skffs            1/1     Running   0          8m57s
```

```text
$ kubectl get svc -n agent-sandbox-system
NAME                       TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)          AGE
agent-sandbox-controller   ClusterIP      10.97.238.0   <none>         8080/TCP         164m
sandbox-mcp-server         LoadBalancer   10.96.31.86   192.168.33.2   8000:32364/TCP   2m32s
sandbox-router-svc         LoadBalancer   10.97.89.81   <none>         8080:30733/TCP   10m
```

### 8. 疎通・動作確認

MCP Inspector でエンドポイントに接続し、ツール一覧や疎通を確認します。

```bash
npx @modelcontextprotocol/inspector http://192.168.33.2:8000/mcp
```

#### 8-1. ClaudeDesktopとの連携
ClaudeDesktopからVectorRAGを操作するために、claude_desktop_config.jsonに以下を追加し、ClaudeDesktopを再起動します。
```
  "mcpServers": {
    "GraphRAG": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "http://192.168.33.2:8000/mcp",
        "--allow-http"
      ]
    },
```

#### 8-2. 検証プロンプト例 1（疎通・ランタイム・NFS 確認）

```text
agent-sandbox MCP サーバーの疎通と動作を確認してください。以下の順で実行し、結果を表または箇条書きで報告してください。
1. namespace: agent-sandbox-demo、warmpool: python-warmpool で SandboxClaim を新規作成し、Ready になるまで待機してください。
2. 作成したサンドボックスで python3 --version と uname -a を実行してください。
3. 外部 NFS マウントの有無を確認するため、mount | grep -i nfs と df -hT を実行してください。
4. 最後に、この検証で使ったクレーム名と namespace を明記し、検証用クレームを削除してよいか確認してください。
```

<img src="https://github.com/developer-onizuka/agent-sandbox/blob/main/agent-sandbox-mcp-server.png" width="1200"><br>

#### 8-3. 検証プロンプト例 2（乱数生成・乗算・削除）

```text
乱数を発生させ、2つの乱数を掛け算するPythonコードを作成し、それをnamespace: agent-sandbox-demo、warmpool: python-warmpool で実行してください。実行後、当該Sandboxは削除して構いません。
```

<img src="https://github.com/developer-onizuka/agent-sandbox/blob/main/agent-sandbox-mcp-server2.png" width="1200"><br>

#### 8-4. 検証プロンプト例 3（結果保存）
```text
任意の3つの素数の足し算を5セット行うPythonコードを作り、namespace: agent-sandbox-demo、warmpool: python-warmpool で実行してください。結果は /workspace/summary.json に5セット分を保存してください。
実行後、当該Sandboxは削除して構いません。
```
```text
vagrant@nfs:~/exports/pvc-e786ad3f-3d22-46c9-94b3-a0ad837a1976$ cat summary.json 
{
  "sets": [
    {
      "set": 1,
      "primes": [
        29,
        379,
        607
      ],
      "sum": 1015
    },
    {
      "set": 2,
      "primes": [
        103,
        839,
        79
      ],
      "sum": 1021
    },
    {
      "set": 3,
      "primes": [
        61,
        907,
        73
      ],
      "sum": 1041
    },
    {
      "set": 4,
      "primes": [
        839,
        653,
        349
      ],
      "sum": 1841
    },
    {
      "set": 5,
      "primes": [
        137,
        67,
        857
      ],
      "sum": 1061
    }
  ]
}
```

<img src="https://github.com/developer-onizuka/agent-sandbox/blob/main/agent-sandbox-mcp-server3.png" width="1200"><br>

### 9. 環境の削除
```
# Delete the entire namespace (removes all resources at once)
kubectl delete namespace agent-sandbox-demo

# Restore default namespace context
kubectl config set-context --current --namespace=default
```
