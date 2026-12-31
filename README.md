# agent-sandbox

```
git clone https://github.com/developer-onizuka/my-toolkit-manager
cd my-toolkit-manager/
kubectl apply -f metallb-ipaddress.yaml
./install-csi-driver.sh
kubectl apply -f storageclass-vm-nfs.yaml
```
```
git clone https://github.com/kubernetes-sigs/agent-sandbox.git
cd agent-sandbox/
```
```
export ROUTER_IMAGE=registry.k8s.io/agent-sandbox/sandbox-router-go:v1.0.12
export SANDBOX_NAMESPACE=agent-sandbox-demo
export SANDBOX_TEMPLATE_NAME=python-runtime-template
```
```
export VERSION="v1.0.2"
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/${VERSION}/sandbox-with-extensions.yaml
kubectl wait --for=condition=Ready pod -l app=agent-sandbox-controller -n agent-sandbox-system --timeout=120s
```
```
kubectl get pods -n agent-sandbox-system 
kubectl create namespace agent-sandbox-demo
kubectl config set-context --current --namespace=agent-sandbox-demo
```
```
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
```
envsubst '${SANDBOX_NAMESPACE} ${SANDBOX_TEMPLATE_NAME}' < python-sandbox-template.yaml | kubectl apply -f -
kubectl describe sandboxtemplates.extensions.agents.x-k8s.io python-runtime-template
```
```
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
```
kubectl exec -it pods/python-warmpool-xxxxx -- mount
```
```
$ kubectl get sandboxclaim,sandboxwarmpool,sandbox,pvc -n agent-sandbox-demo
NAME                                                         READY   DESIRED   AGE
sandboxwarmpool.extensions.agents.x-k8s.io/python-warmpool   2       2         5m53s

NAME                                            READY   REASON              AGE
sandbox.agents.x-k8s.io/python-warmpool-8fml6   True    DependenciesReady   5m53s
sandbox.agents.x-k8s.io/python-warmpool-t8l4q   True    DependenciesReady   5m53s

NAME                                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/workspace-python-warmpool-8fml6   Bound    pvc-6eefca0b-cd7b-4709-b852-c5e00a309030   1Gi        RWO            nfs-vm-csi     <unset>                 5m53s
persistentvolumeclaim/workspace-python-warmpool-t8l4q   Bound    pvc-21f65810-d512-4e64-a3d4-c89e0735a68c   1Gi        RWO            nfs-vm-csi     <unset>                 5m53s```
```
```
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
### どの個体が引き取られたか・イベント履歴
```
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
```
$ POD_NAME=$(kubectl get sandboxclaim quickstart-test -o jsonpath='{.status.sandbox.name}')
echo "Sandbox pod: $POD_NAME"
Sandbox pod: python-warmpool-8fml6
```
```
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
```
kubectl delete sandboxclaim quickstart-test
```
```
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
```
kubectl kustomize sandbox-router/deploy/ \
    | sed "s|registry.k8s.io/agent-sandbox/sandbox-router-go:latest|${ROUTER_IMAGE}|" \
    | kubectl apply -f -

kubectl rollout status deployment/sandbox-router -n agent-sandbox-system --timeout=120s
```
```
kubectl patch svc sandbox-router-svc -n agent-sandbox-system -p '{"spec":{"type":"LoadBalancer"}}'
```
```
$ kubectl get svc -n agent-sandbox-system 
NAME                       TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)          AGE
agent-sandbox-controller   ClusterIP      10.97.238.0   <none>         8080/TCP         158m
sandbox-router-svc         LoadBalancer   10.97.89.81   192.168.33.2   8080:30733/TCP   5m29s
```
```
git clone https://github.com/kubernetes-sigs/agent-sandbox
cd /home/vagrant/agent-sandbox/clients/integrations/mcp-server
sudo docker login -u developeronizuka
sudo docker build -t developeronizuka/sandbox-mcp-server:v1.0.12 .
sudo docker push developeronizuka/sandbox-mcp-server:v1.0.12
```
```
export ROUTER_TOKEN=$(kubectl create token default -n agent-sandbox-system --duration=24h)
: "${ROUTER_TOKEN:?ROUTER_TOKEN is not set}"
ROUTER_HEADERS_JSON=$(printf '{"Authorization":"Bearer %s"}' "$ROUTER_TOKEN")
```
```
cat <<EOF > /home/vagrant/sandbox-mcp-server.yaml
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

kubectl apply -f /home/vagrant/sandbox-mcp-server.yaml
```
```
$ kubectl get pods -n agent-sandbox-system 
NAME                                       READY   STATUS    RESTARTS   AGE
agent-sandbox-controller-76b67b7c6-rc5hh   1/1     Running   0          162m
sandbox-mcp-server-6c45f9b46f-2g2hb        1/1     Running   0          30s
sandbox-router-85757d54c5-88f7q            1/1     Running   0          8m57s
sandbox-router-85757d54c5-skffs            1/1     Running   0          8m57s
```
```
$ kubectl get svc -n agent-sandbox-system 
NAME                       TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)          AGE
agent-sandbox-controller   ClusterIP      10.97.238.0   <none>         8080/TCP         164m
sandbox-mcp-server         LoadBalancer   10.96.31.86   192.168.33.3   8000:32364/TCP   2m32s
sandbox-router-svc         LoadBalancer   10.97.89.81   192.168.33.2   8080:30733/TCP   10m
```
```
npx @modelcontextprotocol/inspector http://192.168.33.3:8000/mcp
```
```
agent-sandbox MCP サーバーの疎通と動作を確認してください。以下の順で実行し、結果を表または箇条書きで報告してください。
1. namespace: agent-sandbox-demo、warmpool: python-warmpool で SandboxClaim を新規作成し、Ready になるまで待機してください。
2. 作成したサンドボックスで python3 --version と uname -a を実行してください。
3. 外部 NFS マウントの有無を確認するため、mount | grep -i nfs と df -hT を実行してください。
4. 最後に、この検証で使ったクレーム名と namespace を明記し、検証用クレームを削除してよいか確認してください。
```
```
まず agent-sandbox のツールを読み込みます。

SandboxClaim が Ready になりました。続けてコマンドを実行します。

agent-sandbox MCP の疎通確認が完了しました。

| 手順 | 実行内容 | 結果 |
|---|---|---|
| 1. SandboxClaim 作成・Ready 待機 | namespace: `agent-sandbox-demo` / warmpool: `python-warmpool` | 作成成功。status: `SandboxReady`（Pod is Ready） |
| 2. Python / カーネル確認 | `python3 --version` / `uname -a` | Python 3.15.3、Linux 6.8.0-53-generic（aarch64）、ホスト名 `python-warmpool-s5wvw` |
| 3. NFS マウント確認 | `mount \| grep -i nfs` / `df -hT` | NFS マウントあり。`192.168.33.11:/home/vagrant/exports/pvc-e82e83d3-...` が `/workspace` に `nfs4`（rw, vers=4.2）でマウント。容量 30G（使用 5.7G、空き 23G）。ルート `/` は overlay。 |

**検証で使用したリソース**
- namespace: `agent-sandbox-demo`
- SandboxClaim 名: `sandbox-claim-708a0cdf`

検証用の SandboxClaim `sandbox-claim-708a0cdf` を削除してよろしいでしょうか。なお、`shutdown_after_seconds` のデフォルト（300 秒）により、放置しても自動終了する可能性があります。
```



