# EKS Envoy Gateway Lab

A production-style Kubernetes networking lab built on Amazon EKS using the **Kubernetes Gateway API** with **Envoy Gateway** as the data plane. This lab demonstrates modern L7 traffic routing, load balancing across pods on separate worker nodes, and the architectural difference between traditional kube-proxy routing and Envoy-based proxy routing.

---

## Architecture Overview

```
Internet
    │
    ▼
AWS Network Load Balancer (NLB)          ← Auto-created by Envoy Gateway
    │
    ▼
Envoy Proxy Pod (Data Plane)             ← Receives traffic on port 80
    │    (routes DIRECTLY to pod IPs via xDS config)
    ▼
┌─────────────────────────────────────┐
│         EKS Worker Nodes            │
│                                     │
│  Node 1 (ip-192-168-16-56)         │
│  └── go-app-pod-1 (192.168.2.32)   │
│                                     │
│  Node 2 (ip-192-168-36-110)        │
│  └── go-app-pod-2 (192.168.37.195) │
└─────────────────────────────────────┘
```

---

## Table of Contents

1. [The Big Picture — What Problem Are We Solving](#1-the-big-picture)
2. [kube-proxy vs Envoy Proxy — Key Difference](#2-kube-proxy-vs-envoy-proxy)
3. [Kubernetes Gateway API — GatewayClass, Gateway, HTTPRoute](#3-kubernetes-gateway-api)
4. [Infrastructure Setup](#4-infrastructure-setup)
5. [YAML File Deep Dive — Every Component Explained](#5-yaml-file-deep-dive)
6. [How Everything References Each Other](#6-how-everything-references-each-other)
7. [How the NLB Gets Created](#7-how-the-nlb-gets-created)
8. [Deployment Steps](#8-deployment-steps)
9. [Verification — Proving Load Balancing Works](#9-verification)

---

## 1. The Big Picture

When a user hits your app from the internet, the request needs to travel through multiple layers before reaching your actual application pod. This lab shows exactly how that works using the modern Kubernetes Gateway API instead of the older Ingress approach.

**The full traffic flow built in this lab:**

```
User Browser
    │
    │  HTTP request to NLB DNS
    ▼
AWS NLB (auto-provisioned)
    │
    │  Forwards to Envoy Proxy pod on port 80
    ▼
Envoy Proxy Pod  ←── gets routing rules from Envoy Controller via xDS/gRPC
    │
    │  Routes DIRECTLY to pod IP (bypasses kube-proxy)
    ▼
go-app Pod (192.168.2.32 or 192.168.37.195)
    │
    ▼
Response back to user
```

---

## 2. kube-proxy vs Envoy Proxy

This is the most important concept in this lab. Understanding this difference separates junior from senior engineers.

### Traditional kube-proxy Routing

In a standard Kubernetes cluster without a service mesh or gateway, traffic flows like this:

```
Client
  │
  ▼
kube-proxy (runs on EVERY node as a DaemonSet)
  │
  │  Uses iptables rules to intercept traffic
  │  Does NAT (Network Address Translation)
  │  Translates ClusterIP → random Pod IP
  ▼
Pod
```

**How kube-proxy works:**
- kube-proxy watches the Kubernetes API for Service and Endpoint changes
- It programs **iptables rules** on every node
- When a pod sends traffic to a ClusterIP (e.g. `10.100.2.183`), iptables intercepts it and randomly NATs it to one of the pod IPs
- kube-proxy operates at **Layer 4** (TCP/UDP) — it has no understanding of HTTP, paths, headers, or hostnames
- Load balancing is random — no health awareness, no retries, no timeouts

**Limitations of kube-proxy:**
- No L7 routing (can't route `/api` to one service and `/web` to another)
- No traffic splitting (can't send 10% to v2 and 90% to v1)
- No retries or circuit breaking
- No observability into HTTP-level metrics

### Envoy Proxy Routing (What This Lab Uses)

```
Client
  │
  ▼
Envoy Proxy Pod (Data Plane)
  │
  │  Receives xDS config from Envoy Controller
  │  Understands HTTP paths, headers, hostnames
  │  Routes DIRECTLY to pod IPs (endpoint-aware)
  │  Health checks pods before routing
  ▼
Pod
```

**How Envoy works:**
- Envoy is an **L7 proxy** — it understands HTTP, gRPC, WebSockets
- The **Envoy Controller** (control plane) watches Gateway + HTTPRoute objects
- It resolves the Service name in HTTPRoute → looks up live pod IPs from Endpoints
- Pushes routing config to the **Envoy Proxy pod** (data plane) via **xDS protocol over gRPC**
- Envoy proxy routes traffic **directly to pod IPs** — it does NOT go through kube-proxy or ClusterIP
- Load balancing is endpoint-aware: Envoy knows which pods are healthy

**The control plane / data plane split:**

```
CONTROL PLANE                          DATA PLANE
─────────────────────────────          ─────────────────────────────
Envoy Gateway Controller               Envoy Proxy Pod
  │                                      │
  │  Watches:                            │  Handles:
  │  - GatewayClass                      │  - Real user traffic
  │  - Gateway                           │  - L7 routing decisions
  │  - HTTPRoute                         │  - Load balancing
  │  - Service Endpoints                 │  - Health checks
  │                                      │
  └──── pushes config via xDS/gRPC ────►│
```

**Why this matters:** The controller handles complexity. The proxy just executes fast. This separation means you can update routing rules without restarting the proxy.

### Side-by-side Comparison

| Feature | kube-proxy | Envoy Proxy |
|---------|-----------|-------------|
| Layer | L4 (TCP/UDP) | L7 (HTTP/gRPC) |
| Routing | Random NAT via iptables | Direct to pod IP with health awareness |
| Path-based routing | ❌ No | ✅ Yes |
| Traffic splitting | ❌ No | ✅ Yes |
| Retries / timeouts | ❌ No | ✅ Yes |
| Observability | ❌ Basic | ✅ Rich HTTP metrics |
| Config method | iptables rules | xDS API over gRPC |
| NLB provisioning | Manual | ✅ Auto via Gateway |

---

## 3. Kubernetes Gateway API

The **Gateway API** is the modern replacement for Kubernetes Ingress. It was designed to fix the limitations of Ingress by being more expressive, role-oriented, and extensible.

### The 3 Core Resources

```
GatewayClass  ──►  Gateway  ──►  HTTPRoute
(WHAT controller)  (WHERE to listen)  (HOW to route)
```

**GatewayClass** — defines which controller implementation to use (like a StorageClass for storage)

**Gateway** — defines a listener (port, protocol) and creates the actual load balancer

**HTTPRoute** — defines the routing rules (path matching, backend service)

### Why Gateway API over Ingress?

| Feature | Ingress | Gateway API |
|---------|---------|-------------|
| Role separation | ❌ One resource | ✅ Infra admin controls Gateway, dev controls HTTPRoute |
| Traffic splitting | ❌ Annotation hacks | ✅ Native weight-based routing |
| Multiple protocols | ❌ HTTP only | ✅ HTTP, HTTPS, TCP, gRPC |
| Standardization | ❌ Controller-specific annotations | ✅ Portable across implementations |
| Future support | Frozen | Active development |

---

## 4. Infrastructure Setup

### Prerequisites

- AWS CLI configured
- `eksctl` installed
- `kubectl` installed
- `helm` installed

### Install Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
# version.BuildInfo{Version:"v3.21.3", ...}
```

### Create EKS Cluster

```bash
eksctl create cluster \
  --name envoy-gateway-lab \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 2
```

**What eksctl creates automatically:**
- VPC with public/private subnets across 2 AZs
- EKS control plane (managed by AWS)
- 2 x t3.medium worker nodes (EC2 instances)
- Node IAM roles with required policies
- kubeconfig update so `kubectl` works immediately

**Verify cluster and nodes:**

```bash
kubectl get nodes -o wide
```

```
NAME                            STATUS   ROLES    AGE     VERSION
ip-192-168-16-56.ec2.internal   Ready    <none>   2m35s   v1.34.9-eks-bca9cf6
ip-192-168-36-110.ec2.internal  Ready    <none>   2m38s   v1.34.9-eks-bca9cf6
```

Both nodes on separate AZs — high availability from day one.

### Install Envoy Gateway via Helm

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.1.0 \
  --namespace envoy-gateway-system \
  --create-namespace
```

**What this installs:**
- Envoy Gateway Controller pod (control plane) in `envoy-gateway-system` namespace
- CRDs: GatewayClass, Gateway, HTTPRoute (the Gateway API resources)
- RBAC roles so the controller can watch K8s API objects
- The `eg` GatewayClass controller registration

**Verify controller is running:**

```bash
kubectl get pods -n envoy-gateway-system
```

```
NAME                                READY   STATUS    RESTARTS   AGE
envoy-gateway-5b5dd4d87b-vh5fl      1/1     Running   0          2m25s
```

---

## 5. YAML File Deep Dive

The lab uses 4 YAML files applied in order. Here is every file with line-by-line explanation.

---

### File 00 — GatewayClass (`00-gatewayclass.yaml`)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

**What this does:**

`GatewayClass` is a **cluster-scoped** resource — it exists at the cluster level, not inside a namespace. Think of it like a `StorageClass` — it defines a "type" of gateway infrastructure available in the cluster.

- `name: eg` — this name is what Gateway objects reference in their `gatewayClassName` field. This is the link between GatewayClass and Gateway.
- `controllerName` — tells Kubernetes which controller implementation should handle Gateway objects that reference this class. Here it points to the Envoy Gateway controller that was installed via Helm.

**The reference chain starts here:**
```
GatewayClass (name: eg)
    ▲
    │  referenced by gatewayClassName: eg
Gateway
```

**Verify:**
```bash
kubectl get gatewayclass
```
```
NAME   CONTROLLER                                      ACCEPTED   AGE
eg     gateway.envoyproxy.io/gatewayclass-controller   True       2m4s
```
`ACCEPTED: True` means the Envoy controller saw this GatewayClass and accepted ownership of it.

---

### File 01 — Deployment (`01-deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-app-deployment
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: go-app
  template:
    metadata:
      labels:
        app: go-app
    spec:
      containers:
      - name: go-app-container
        image: ghcr.io/stefanprodan/podinfo:6.4.0
        ports:
        - containerPort: 9898
        env:
        - name: PODINFO_UI_COLOR
          value: "#3b82f6"
```

**Line by line:**

- `replicas: 2` — Kubernetes will always maintain exactly 2 pod instances. If one dies, it creates a new one automatically.
- `selector.matchLabels: app: go-app` — the Deployment uses this label to know which pods it owns and manages.
- `template.metadata.labels: app: go-app` — every pod created gets this label stamped on it. **This label is what the Service uses to find pods.**
- `image: ghcr.io/stefanprodan/podinfo:6.4.0` — podinfo is a lightweight Go microservice used for testing. It returns its own hostname in responses, which lets us verify load balancing.
- `containerPort: 9898` — the port the Go app listens on inside the container.
- `PODINFO_UI_COLOR: "#3b82f6"` — sets the UI to blue color.

**Kubernetes scheduler places the 2 pods on separate nodes automatically for HA:**

```bash
kubectl get pods -o wide
```
```
NAME                                READY   IP              NODE
go-app-deployment-7988f68ff5-f2js7  1/1     192.168.2.32    ip-192-168-16-56.ec2.internal
go-app-deployment-7988f68ff5-rrvl9  1/1     192.168.37.195  ip-192-168-36-110.ec2.internal
```

---

### File 02 — Service (`02-service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-app-svc
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: go-app
  ports:
  - name: http
    port: 9898
    targetPort: 9898
```

**Line by line:**

- `type: ClusterIP` — creates a virtual IP address (`10.100.2.183`) that only exists inside the cluster. No external access. This is intentional — Envoy handles external traffic, not the Service directly.
- `selector: app: go-app` — this is the critical link to the Deployment. The Service watches for all pods with the label `app: go-app` and automatically adds/removes their IPs from its Endpoints list as pods come and go.
- `port: 9898` — the port exposed on the ClusterIP virtual address.
- `targetPort: 9898` — the port on the actual pod to forward traffic to.

**How the Service tracks pod IPs (Endpoints):**

```bash
kubectl get endpoints go-app-svc
```
```
NAME          ENDPOINTS                                   AGE
go-app-svc    192.168.2.32:9898,192.168.37.195:9898      107s
```

The Service automatically discovered both pod IPs via the `app: go-app` label selector. When a pod dies and a new one comes up with a new IP, the Endpoints list updates automatically within seconds.

**Important:** In this lab, kube-proxy still programs iptables rules for this ClusterIP. However, Envoy does NOT use the ClusterIP path. The Envoy Controller reads the Endpoints directly (raw pod IPs) and pushes them to the Envoy Proxy. The ClusterIP and kube-proxy are bypassed for actual traffic routing.

**Verify:**
```bash
kubectl get svc go-app-svc
```
```
NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
go-app-svc    ClusterIP   10.100.2.183   <none>        9898/TCP   18s
```

---

### File 03 — Gateway + HTTPRoute (`03-gateway.yaml`)

This file has two resources separated by `---`.

#### Part 1: Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: envoy-gateway
  namespace: default
spec:
  gatewayClassName: eg
  listeners:
  - name: http-listener
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: Same
```

**Line by line:**

- `gatewayClassName: eg` — **this is the link to GatewayClass**. When the Envoy Controller sees a Gateway with `gatewayClassName: eg`, it claims ownership and starts managing it. The `eg` matches the GatewayClass name exactly.
- `listeners` — defines where to accept incoming traffic.
- `name: http-listener` — identifier for this listener, referenced by HTTPRoute.
- `protocol: HTTP` — accept unencrypted HTTP traffic.
- `port: 80` — listen on port 80 externally on the NLB.
- `allowedRoutes.namespaces.from: Same` — only HTTPRoute objects in the same namespace (`default`) can bind to this Gateway listener. This is the role-separation feature of Gateway API.

**When you apply this, the Envoy Controller automatically:**
1. Sees a new Gateway object referencing `gatewayClassName: eg`
2. Creates an Envoy Proxy pod in `envoy-gateway-system` namespace
3. Provisions an AWS Network Load Balancer
4. Programs the NLB to forward traffic to the Envoy Proxy pod

#### Part 2: HTTPRoute

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: go-app-route
  namespace: default
spec:
  parentRefs:
  - name: envoy-gateway
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: go-app-svc
      port: 9898
```

**Line by line:**

- `parentRefs.name: envoy-gateway` — **this is the link to the Gateway**. This HTTPRoute attaches itself to the `envoy-gateway` Gateway. The Envoy Controller sees this binding and programs routing rules into the Envoy Proxy.
- `rules.matches.path.type: PathPrefix` — match incoming requests by URL path prefix.
- `value: /` — match ALL paths. Any request to `http://<NLB-DNS>/anything` will match this rule.
- `backendRefs.name: go-app-svc` — **this is the link to the Service**. The Envoy Controller resolves this Service name → looks up its Endpoints → gets the raw pod IPs.
- `port: 9898` — the port to use on the backend Service.

**Verify HTTPRoute is accepted and bound:**
```bash
kubectl get gateway envoy-gateway
```
```
NAME             CLASS   ADDRESS                                          PROGRAMMED   AGE
envoy-gateway    eg      afb0efa06f3ff437f9b38a79dfb10b52-1042651444...   True         18m
```
`PROGRAMMED: True` means the Envoy Controller successfully pushed routing config to the Envoy Proxy.

---

## 6. How Everything References Each Other

This is the complete reference chain — every arrow is an explicit field reference:

```
┌─────────────────────────────────────────────────────────────────┐
│                    REFERENCE CHAIN                              │
│                                                                 │
│  GatewayClass                                                   │
│  └── name: eg                                                   │
│           │                                                     │
│           │  Gateway.spec.gatewayClassName: eg ◄────────────┐  │
│           ▼                                                  │  │
│  Gateway                                                     │  │
│  └── name: envoy-gateway  ◄──────────────────────────────┐  │  │
│           │                                              │  │  │
│           │  HTTPRoute.spec.parentRefs.name: envoy-gateway│  │  │
│           ▼                                              │  │  │
│  HTTPRoute                                               │  │  │
│  └── backendRefs.name: go-app-svc  ◄──────────────────┐ │  │  │
│           │                                            │ │  │  │
│           │  Service.metadata.name: go-app-svc         │ │  │  │
│           ▼                                            │ │  │  │
│  Service                                               │ │  │  │
│  └── selector: app: go-app  ◄─────────────────────┐   │ │  │  │
│           │                                        │   │ │  │  │
│           │  Deployment pod template label         │   │ │  │  │
│           ▼                                        │   │ │  │  │
│  Pods (app: go-app)                                │   │ │  │  │
└─────────────────────────────────────────────────────────────────┘
```

**If any reference is wrong the whole chain breaks.** For example:
- If Gateway says `gatewayClassName: envoy` but GatewayClass name is `eg` → Gateway never gets programmed
- If HTTPRoute says `backendRefs.name: go-app-service` but Service name is `go-app-svc` → 503 errors
- If Service selector says `app: goapp` but pod label is `app: go-app` → Endpoints list is empty → no traffic reaches pods

---

## 7. How the NLB Gets Created

This is one of the most interesting parts of the lab. You never manually created an NLB. So where did it come from?

**The chain of events when you `kubectl apply -f 03-gateway.yaml`:**

```
1. kubectl apply → Gateway object created in K8s API

2. Envoy Controller (watching K8s API) sees new Gateway
   └── gatewayClassName: eg → "this is mine, I manage it"

3. Envoy Controller reads Gateway spec:
   └── listeners: port 80, protocol HTTP

4. Envoy Controller creates Envoy Proxy pod
   └── in envoy-gateway-system namespace
   └── configured to listen on port 80

5. Envoy Controller calls AWS API (via IAM role)
   └── Creates Network Load Balancer
   └── Creates Target Group pointing to Envoy Proxy pod
   └── Creates Listener on port 80

6. NLB DNS name written back to Gateway.status.addresses
   └── afb0efa06f3ff437f9b38a79dfb10b52-1042651444.us-east-1.elb.amazonaws.com

7. Envoy Controller reads HTTPRoute
   └── resolves go-app-svc Service → gets Endpoints (pod IPs)
   └── pushes routing rules to Envoy Proxy via xDS/gRPC

8. Envoy Proxy is now ready:
   └── NLB → Envoy Proxy port 80 → routes to 192.168.2.32:9898 or 192.168.37.195:9898
```

---

## 8. Deployment Steps

Apply manifests in order:

```bash
# 1. Create the GatewayClass
kubectl apply -f 00-gatewayclass.yaml

# 2. Deploy the application
kubectl apply -f 01-deployment.yaml

# 3. Create the Service
kubectl apply -f 02-service.yaml

# 4. Create Gateway and HTTPRoute (this triggers NLB creation)
kubectl apply -f 03-gateway.yaml
```

**Watch the Gateway get programmed:**
```bash
kubectl get gateway envoy-gateway -w
```

Wait until `PROGRAMMED` changes from `False` to `True` — this takes 1-2 minutes as the NLB provisions.

---

## 9. Verification

### Verify all pods running

```bash
kubectl get pods -A -o wide
```

You should see:
- 2 x `go-app-deployment` pods in `default` namespace on separate nodes
- 1 x `envoy-gateway` controller pod in `envoy-gateway-system`
- 1 x `envoy-default-envoy-gateway` proxy pod in `envoy-gateway-system`

### Verify Endpoints

```bash
kubectl get endpoints go-app-svc
```
Both pod IPs must appear here. If this is empty, your Service selector label doesn't match your pod labels.

### Verify Gateway is programmed

```bash
kubectl get gateway envoy-gateway
```
`PROGRAMMED: True` and an ADDRESS (NLB DNS) must be present.

### Test the app via curl

```bash
NLB_DNS=$(kubectl get gateway envoy-gateway -o jsonpath='{.status.addresses[0].value}')
curl -i http://$NLB_DNS
```

Expected: `HTTP/1.1 200 OK` with JSON body including hostname of the serving pod.

### Prove load balancing across both pods

```bash
for i in {1..6}; do
  curl -s http://$NLB_DNS | grep -i "hostname"
done
```

Expected output alternates between both pod names:
```
"hostname": "go-app-deployment-7988f68ff5-rrvl9"
"hostname": "go-app-deployment-7988f68ff5-rrvl9"
"hostname": "go-app-deployment-7988f68ff5-f2js7"
"hostname": "go-app-deployment-7988f68ff5-rrvl9"
"hostname": "go-app-deployment-7988f68ff5-rrvl9"
"hostname": "go-app-deployment-7988f68ff5-f2js7"
```

Both pod names appear — Envoy is load balancing traffic across both pods on separate worker nodes. **Lab complete.**

---

## Key Takeaways

1. **Gateway API > Ingress** — more expressive, role-separated, portable across implementations
2. **Envoy bypasses kube-proxy** — routes directly to pod IPs at L7, not through iptables NAT
3. **Control plane / data plane separation** — controller handles complexity, proxy handles speed
4. **xDS over gRPC** — how the controller pushes config to the proxy dynamically without restarts
5. **NLB is auto-provisioned** — Gateway object creation triggers AWS NLB creation via the controller
6. **Label selectors are the glue** — every reference chain depends on exact label and name matching

---

## Tech Stack

- Amazon EKS (Kubernetes 1.34)
- eksctl
- Helm v3.21.3
- Envoy Gateway v1.1.0
- Kubernetes Gateway API v1
- podinfo v6.4.0 (Go microservice)
- AWS Network Load Balancer
