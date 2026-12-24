# agent-sandbox

```
git clone https://github.com/kubernetes-sigs/agent-sandbox.git
cd agent-sandbox
./install-csi-driver.sh
```
```
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/latest/download/sandbox-with-extensions.yaml
kubectl get crd sandboxes.agents.x-k8s.io
kubectl get deploy agent-sandbox-controller -n agent-sandbox-system
```

```
export ROUTER_IMAGE=registry.k8s.io/agent-sandbox/sandbox-router-go:v1.0.12
export SANDBOX_NAMESPACE=agent-sandbox-demo
export SANDBOX_TEMPLATE_NAME=python-runtime-template

kubectl create namespace $SANDBOX_NAMESPACE
kubectl config set-context --current --namespace=$SANDBOX_NAMESPACE
```

```
ubectl apply -f - <<EOF
apiVersion: agents.x-k8s.io/v1beta1
kind: Sandbox
metadata:
  name: hello-world
spec:
  podTemplate:
    spec:
      containers:
      - name: my-container
        image: alpine:3
        command: ["sh", "-c", "echo 'Hello, World from Kubernetes!' && sleep 3600"]
EOF

kubectl wait --for=condition=Ready sandbox/hello-world --timeout=60s
kubectl logs hello-world -c my-container
kubectl describe sandbox hello-world
```

```
kubectl delete sandbox hello-world
```
```
kubectl apply -f - <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-vm-csi
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.33.11
  share: /home/vagrant/exports
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
  - hard
  - nfsvers=4.2
EOF
```

```
envsubst '${SANDBOX_NAMESPACE} ${SANDBOX_TEMPLATE_NAME}'     < clients/python/agentic-sandbox-client/python-sandbox-template.yaml     | kubectl apply -f -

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

kubectl get sandboxwarmpools.extensions.agents.x-k8s.io
kubectl describe sandboxwarmpools.extensions.agents.x-k8s.io python-warmpool
```

```
kubectl get pvc -n agent-sandbox-demo -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,SC:.spec.storageClassName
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
kubectl delete sandboxclaim quickstart-test
```

