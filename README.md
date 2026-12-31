# agent-sandbox

```
git clone https://github.com/developer-onizuka/my-toolkit-manager
cd my-toolkit-manager/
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



