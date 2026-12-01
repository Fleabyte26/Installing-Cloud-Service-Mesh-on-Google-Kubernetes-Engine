# Installing Cloud Service Mesh on Google Kubernetes Engine

DRAFT v1 - not yet run in a live lab. Paste the blocks in order into Cloud Shell, one at a time, and wait for each to finish.

## Known lab traps/bugs (read first)

1. The lab sets `CLUSTER_REGION=region`, a placeholder filled in at lab start. It changes per lab instance. Setup below reads the real location from the existing cluster named `central`, so you never type it.
2. The lab keeps everything in environment variables. If Cloud Shell disconnects, they are gone and later commands fail in confusing ways. This file saves values to files in your home folder instead, so every block works in a new tab.
3. Do not start Task 3 before the mesh shows REVISION_READY (up to 10 minutes). The gateway uses `image: auto`, which only works once the mesh can inject the proxy. Started too early, the gateway pods sit in ImagePullBackOff or ErrImagePull. Fix: block 3d (restart the gateway).
4. Label the default namespace before deploying Bookinfo (block 3e). If you deploy first, the pods show 1/1 instead of 2/2 because no sidecar was injected. Fix: `kubectl rollout restart deployment -n default`.
5. The lab's long gateway YAML often gets garbled when pasted in one piece. Here it is split into three short pastes that build one file.
6. The lab asks you to copy the external IP by hand into `GATEWAY_URL`. Block 4d waits for the IP and saves it for you. The load balancer can take 2-3 minutes to get an IP, and another minute before it answers.
7. `sudo apt install siege` stops to ask Y/n, and `siege` never ends by itself. Block 5 installs without the prompt and runs for 3 minutes only.
8. The Istio download is version-specific (1.25.0-asm.8 when this was written). If your lab page shows a different file name, use the lab's name in block 3f and in every `cd` line.
9. Watch the countdown at the top of the lab, not the advertised 1 hour 30 minutes.
10. The checker lags. If Check my progress stays red, wait 30-60 seconds and click again. Every block is safe to re-run ("already exists" and "not labeled" messages are fine).

## Setup

```bash
gcloud config get-value project > ~/project
gcloud config get-value account > ~/student
gcloud container clusters list --filter="name=central" --format="value(location)" > ~/region
gcloud container clusters list
echo project: `cat ~/project` student: `cat ~/student` cluster location: `cat ~/region`
```

You should see one cluster named central with STATUS RUNNING, then your project, your student email and the cluster location. If the location is empty, the cluster is not ready yet; wait a minute and paste again.

## Task 1. Complete lab setup

```bash
gcloud services enable mesh.googleapis.com --project=`cat ~/project`
gcloud container clusters get-credentials central --location `cat ~/region` --project `cat ~/project`
kubectl create clusterrolebinding cluster-admin-binding --clusterrole=cluster-admin --user=`cat ~/student`
kubectl get nodes
gcloud container fleet memberships list
```

You should see the cluster nodes in Ready status and a fleet membership named central. No checkpoint for this task.

If the membership list is empty, the mesh cannot be installed. Register the cluster, then continue:

```bash
gcloud container clusters update central --location `cat ~/region` --fleet-project `cat ~/project`
gcloud container fleet memberships list
```

## Task 2. Install Cloud Service Mesh

### 2a. Enable the mesh and ask for the managed install

```bash
gcloud container fleet mesh enable --project=`cat ~/project`
gcloud container fleet mesh update --management automatic --memberships central
gcloud container fleet mesh describe | grep -E "state:|code:"
```

You should see state lines; the code is not REVISION_READY yet.

### 2b. Wait for the mesh (up to 10 minutes)

```bash
for NUM in {1..60} ; do
  gcloud container fleet mesh describe | grep "code: REVISION_READY" && break
  echo waiting for the mesh
  sleep 15
done
kubectl get controlplanerevision -n istio-system
```

You should see `code: REVISION_READY`, then a control plane revision named asm-managed with RECONCILED True. This replaces the lab's `watch -g` line and does the same job.

Check my progress: Install Cloud Service Mesh

## Task 3. Install a Cloud Service Mesh Gateway

### 3a. Namespace for the gateway

```bash
kubectl create namespace asm-ingress
kubectl label namespace asm-ingress istio.io/rev=asm-managed --overwrite
kubectl label namespace asm-ingress istio-injection-
kubectl get namespace -L istio.io/rev,istio-injection
```

You should see asm-ingress with REV asm-managed. The label is what tells the mesh to inject its proxy into pods in that namespace.

### 3b. Gateway file, part 1 of 3

```bash
cd ~
cat > asm-ingress.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
---
apiVersion: v1
kind: Service
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
  labels:
    app: istio-ingressgateway
    istio: ingressgateway
spec:
  ports:
    - name: status-port
      port: 15021
      protocol: TCP
      targetPort: 15021
    - name: http2
      port: 80
    - name: https
      port: 443
  selector:
    istio: ingressgateway
    app: istio-ingressgateway
  type: LoadBalancer
---
EOF
wc -l asm-ingress.yaml
```

You should see 29.

### 3b. Gateway file, part 2 of 3

```bash
cd ~
cat >> asm-ingress.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
rules:
  - apiGroups:
      - ""
    resources:
      - secrets
    verbs:
      - get
      - watch
      - list
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: istio-ingressgateway
subjects:
  - kind: ServiceAccount
    name: istio-ingressgateway
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      istio: ingressgateway
      app: istio-ingressgateway
---
EOF
wc -l asm-ingress.yaml
```

You should see 69.

### 3b. Gateway file, part 3 of 3

```bash
cd ~
cat >> asm-ingress.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: istio-ingressgateway
      istio: ingressgateway
  template:
    metadata:
      annotations:
        inject.istio.io/templates: gateway
      labels:
        app: istio-ingressgateway
        istio: ingressgateway
    spec:
      containers:
        - name: istio-proxy
          image: auto
      serviceAccountName: istio-ingressgateway
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: istio-ingressgateway
  namespace: asm-ingress
spec:
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80
  minReplicas: 3
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: istio-ingressgateway
EOF
wc -l asm-ingress.yaml
grep -c "^kind:" asm-ingress.yaml
```

You should see 112, then 7 (seven objects in the file). If either number is different, a paste was garbled: run `rm ~/asm-ingress.yaml` and redo the three parts.

### 3c. Deploy the gateway

```bash
kubectl apply -f ~/asm-ingress.yaml
kubectl rollout status deployment istio-ingressgateway -n asm-ingress --timeout=300s
kubectl get pod,service -n asm-ingress
```

You should see seven "created" lines, "successfully rolled out", pods 1/1 Running (they grow to three), and a LoadBalancer service. EXTERNAL-IP may say pending for a couple of minutes.

Check my progress: Install a Cloud Service Mesh Gateway

### 3d. Only if the gateway pods are stuck (ImagePullBackOff / ErrImagePull)

```bash
kubectl rollout restart deployment istio-ingressgateway -n asm-ingress
kubectl rollout status deployment istio-ingressgateway -n asm-ingress --timeout=300s
```

### 3e. Turn on sidecar injection for the default namespace

```bash
kubectl label namespace default istio.io/rev=asm-managed --overwrite
kubectl label namespace default istio-injection-
kubectl get namespace default -L istio.io/rev
```

You should see default with REV asm-managed. A "label not found" message is fine.

### 3f. Download the Istio samples

```bash
cd ~
curl -LO https://storage.googleapis.com/gke-release/asm/istio-1.25.0-asm.8-linux-amd64.tar.gz
tar xzf istio-1.25.0-asm.8-linux-amd64.tar.gz
ls ~/istio-1.25.0-asm.8/samples/bookinfo/platform/kube/bookinfo.yaml
```

You should see the path of bookinfo.yaml printed back.

## Task 4. Deploy Bookinfo

### 4a. Deploy the app

```bash
cd ~/istio-1.25.0-asm.8
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml
kubectl wait --for=condition=available deployment --all -n default --timeout=300s
kubectl get pods
```

You should see six pods, each READY 2/2 and Running. The second container in each pod is the mesh proxy. If they show 1/1, see trap 4.

Check my progress: Deploy the BookInfo application

### 4b. Gateway and VirtualService

```bash
cd ~
cat > gateway.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: asm-ingress
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*"
EOF
cat > virtualservice.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: bookinfo
spec:
  hosts:
  - "*"
  gateways:
  - asm-ingress/bookinfo-gateway
  http:
  - match:
    - uri:
        exact: /productpage
    - uri:
        prefix: /static
    - uri:
        exact: /login
    - uri:
        exact: /logout
    - uri:
        prefix: /api/v1/products
    route:
    - destination:
        host: productpage
        port:
          number: 9080
EOF
kubectl apply -f gateway.yaml
kubectl apply -f virtualservice.yaml
kubectl get gateway -n asm-ingress
kubectl get virtualservices
```

You should see bookinfo-gateway in asm-ingress and a VirtualService named bookinfo pointing at asm-ingress/bookinfo-gateway. The Gateway opens port 80 at the edge; the VirtualService says which paths go to productpage.

Check my progress: Deploy Gateway and VirtualService for BookInfo application.

### 4c. Test from inside the cluster

```bash
kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}' > ~/ratingspod
kubectl exec `cat ~/ratingspod` -c ratings -- curl -s productpage:9080/productpage | grep -o "<title>.*</title>"
```

You should see `<title>Simple Bookstore App</title>`.

### 4d. Test from outside (waits for the external IP)

```bash
for NUM in {1..30} ; do
  kubectl get svc istio-ingressgateway -n asm-ingress -o jsonpath='{.status.loadBalancer.ingress[0].ip}' > ~/gwip
  test -s ~/gwip && break
  echo waiting for external IP
  sleep 10
done
echo Open in your browser: http://`cat ~/gwip`/productpage
curl -s -I http://`cat ~/gwip`/productpage | head -5
```

You should see the browser link, then `HTTP/1.1 200 OK` and `server: istio-envoy`. On "connection failed" or an empty reply, wait a minute and paste again.

## Task 5. Use the app and generate load (not scored)

Open the link from 4d and refresh several times. The reviews change between no stars, black stars and red stars: three versions of the reviews service, taken in turn, because nothing is steering traffic yet.

```bash
sudo apt-get install -y siege > /dev/null 2>&1
siege -t 3M http://`cat ~/gwip`/productpage
```

Siege runs for three minutes and then prints a summary. It exists only to give the dashboard something to show. Run it again if the charts in Task 6 are empty.

## Task 6. Service Mesh dashboard (console, not scored)

1. Navigation menu > Kubernetes Engine > Service Mesh. Click Enable if asked.
2. List View should show five services: istio-ingressgateway, details, productpage, ratings, reviews.
3. Click productpage: requests per second, error rate, latency (P50, P95, P99), and which services call it and which it calls.
4. Topology View shows the same thing as a graph. Metrics can take a few minutes to appear.

## Quiz

What is Istio?
Answer: "An open source framework for connecting, securing, and managing microservices" (4th option).

## What you just did

A service mesh puts a small proxy next to every container. The proxies carry all traffic between services, so the mesh can encrypt it, measure it and route it without any change to the apps. You asked the fleet to install the managed mesh, labelled two namespaces so their pods get the proxy, put a gateway at the edge to let outside traffic in, and deployed a sample app whose calls now show up on the dashboard.
