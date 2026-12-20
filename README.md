# Load Balancing Using Kubernetes Services

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Minikube-Local%20Cluster-2E86C1" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

## 1. Project Overview

This project demonstrates load balancing using Kubernetes Deployments and Services. A containerized web application is deployed with multiple replicas, and incoming HTTP requests are distributed across available Pods through a Kubernetes Service.

The experiment also demonstrates:

- Deployment of multiple application replicas.
- Load balancing using a NodePort Service.
- Horizontal scaling from 3 to 5 replicas.
- Automatic Pod replacement through Kubernetes self-healing.
- Request distribution analysis using 100 HTTP requests.

The `traefik/whoami` container is used as the sample web application. It returns information about the Pod handling each request, allowing us to observe traffic distribution.

## 2. Objectives

- Understand Kubernetes Deployments and Services.
- Deploy a web application with multiple replicas.
- Expose the application using a NodePort Service.
- Test request distribution across multiple Pods.
- Scale the Deployment from 3 to 5 replicas.
- Verify automatic Pod replacement through Kubernetes self-healing.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Docker Desktop | Container runtime |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| kubectl | Kubernetes command-line interface |
| PowerShell | Command execution |
| Traefik Whoami | Sample web application |
| Git and GitHub | Version control |

## 4. System Architecture

The application is deployed as a Kubernetes Deployment with multiple Pod replicas.

The NodePort Service exposes the application and forwards incoming requests to available Pods using the label selector `app: lb-demo`.

### Architecture Flow

```text
                 Client
                    |
                    v
            NodePort Service
               (Port 30080)
                    |
                    v
           Kubernetes Service
                    |
          ---------------------
          |         |         |
          v         v         v
        Pod 1     Pod 2     Pod 3
          |         |         |
          ---------------------
                    |
             Application
              Responses
```

### Configuration

| Component | Configuration |
|---|---|
| Deployment | lb-demo |
| Initial replicas | 3 |
| Final replicas | 5 |
| Service | lb-demo-svc |
| Service type | NodePort |
| Container port | 80 |
| Service port | 80 |
| NodePort | 30080 |
| Container image | traefik/whoami |

## 5. Implementation

### Step 1: Start the Kubernetes Cluster

Start Minikube using the Docker driver.

```powershell
minikube start --driver=docker
```

Verify the cluster:

```powershell
kubectl get nodes
```

The Minikube node successfully reached the `Ready` state.

**Execution Screenshot:**

![Minikube cluster ready](screenshots/01-cluster-ready.png)

### Step 2: Create the Kubernetes Deployment

The `deployment.yaml` file defines the application Deployment with three replicas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lb-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: lb-demo
  template:
    metadata:
      labels:
        app: lb-demo
    spec:
      containers:
      - name: web
        image: traefik/whoami
        ports:
        - containerPort: 80
```

### Step 3: Create the Kubernetes Service

The `service.yaml` file exposes the Deployment through a NodePort Service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: lb-demo-svc
spec:
  type: NodePort
  selector:
    app: lb-demo
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

Apply both configurations:

```powershell
kubectl apply -f deployment.yaml -f service.yaml
```

Verify:

```powershell
kubectl get pods -o wide
kubectl get svc
```

**Execution Screenshot:**

![Deployment and Service creation](screenshots/02-deployment-service-created.png)

### Step 4: Verify Three Replicas

Initially, the Deployment was configured with three replicas.

```powershell
kubectl get pods -o wide
kubectl get svc
```

All three application Pods successfully reached the `Running` state.

**Execution Screenshot:**

![Three running replicas](screenshots/03-three-replicas.png)

### Step 5: Access the Application

Start the Minikube Service tunnel:

```powershell
minikube service lb-demo-svc --url
```

The returned local URL was:

```text
http://127.0.0.1:56997
```

This was the temporary local tunnel URL provided by Minikube. The Kubernetes Service itself was configured with NodePort `30080`.

Access the application:

```powershell
curl.exe http://127.0.0.1:56997
```

The response displayed the hostname and IP address of the Pod handling the request.

### Step 6: Load Balancing Test with 3 Replicas

Send 100 HTTP requests and group the responses by Pod hostname.

```powershell
1..100 | ForEach-Object {
    (curl.exe -s http://127.0.0.1:56997 |
    Select-String "Hostname:" |
    ForEach-Object { $_.Line })
} | Group-Object | Format-Table Count, Name
```

### Observed Results

| Pod | Requests | Distribution |
|---|---:|---:|
| Pod 1 | 36 | 36% |
| Pod 2 | 30 | 30% |
| Pod 3 | 34 | 34% |
| **Total** | **100** | **100%** |

**Observation:** All three Pods received HTTP requests, demonstrating successful load distribution through the Kubernetes Service.

**Execution Screenshot:**

![Load balancing with three replicas](screenshots/04-load-balancing-3-replicas.png)

### Step 7: Scale the Deployment to 5 Replicas

Increase the number of replicas from three to five.

```powershell
kubectl scale deployment lb-demo --replicas=5
```

Verify the rollout:

```powershell
kubectl rollout status deployment/lb-demo
kubectl get pods -o wide
```

The Deployment successfully scaled to five running Pods.

**Execution Screenshots:**

![Scaling deployment to five replicas](screenshots/05-scaling-to-five.png)

![Five running replicas](screenshots/06-five-replicas.png)

### Step 8: Load Balancing Test with 5 Replicas

Repeat the 100-request test.

```powershell
1..100 | ForEach-Object {
    (curl.exe -s http://127.0.0.1:56997 |
    Select-String "Hostname:" |
    ForEach-Object { $_.Line })
} | Group-Object | Format-Table Count, Name
```

### Observed Results

| Pod | Requests | Distribution |
|---|---:|---:|
| Pod 1 | 24 | 24% |
| Pod 2 | 26 | 26% |
| Pod 3 | 19 | 19% |
| Pod 4 | 15 | 15% |
| Pod 5 | 16 | 16% |
| **Total** | **100** | **100%** |

**Observation:** All five Pods received requests after scaling the Deployment.

**Execution Screenshot:**

![Load balancing with five replicas](screenshots/07-load-balancing-5-replicas.png)

### Step 9: Kubernetes Self-Healing

To verify Kubernetes self-healing, one running Pod was manually deleted.

```powershell
kubectl delete pod lb-demo-947746f7f-5f5ll
```

Monitor the Pods:

```powershell
kubectl get pods -w
```

### Observed Result

- Deleted Pod: `lb-demo-947746f7f-5f5ll`
- Automatically created replacement: `lb-demo-947746f7f-lvwwg`
- Final running Pods: 5

Kubernetes automatically created a replacement Pod to maintain the desired replica count specified in the Deployment.

**Execution Screenshot:**

![Kubernetes self-healing demonstration](screenshots/08-self-healing.png)

## 6. Final Verification

The following commands were executed to verify the final state:

```powershell
kubectl get deployment
kubectl get pods
kubectl get svc
```

### Final Observed Results

| Parameter | Result |
|---|---|
| Deployment availability | 5/5 |
| Updated replicas | 5 |
| Available replicas | 5 |
| Running application Pods | 5 |
| Pod readiness | 1/1 each |
| Service type | NodePort |
| NodePort | 30080 |
| Self-healing | Successful |

**Execution Screenshot:**

![Final Kubernetes verification](screenshots/09-final-verification.png)

## 7. Results and Analysis

| Experiment | Configuration | Result |
|---|---|---|
| Initial deployment | 3 replicas | Successful |
| Load balancing | 100 requests | All 3 Pods received requests |
| Horizontal scaling | 3 to 5 replicas | Successful |
| Load balancing after scaling | 100 requests | All 5 Pods received requests |
| Self-healing | 1 Pod deleted | Replacement Pod created |
| Final verification | 5 replicas | 5/5 available |

**Important Observation:** Kubernetes Service routing does not guarantee an exactly equal number of requests per Pod. The observed distribution can vary depending on connection handling and routing behaviour.

## 8. Conclusion

The experiment successfully demonstrated load balancing using Kubernetes Deployments and NodePort Services.

The application was initially deployed with three replicas and tested using 100 HTTP requests. The Deployment was then scaled to five replicas, and another 100-request test confirmed that all five Pods received traffic.

The Kubernetes self-healing mechanism was also verified by manually deleting a Pod and observing the automatic creation of a replacement.

Thus, the experiment demonstrated service-based traffic distribution, horizontal scaling, and automatic recovery using Kubernetes.

## 9. Repository Structure

```text
Load-Balancing-Using-Kubernetes-Services/
│
├── deployment.yaml
├── service.yaml
├── README.md
│
└── screenshots/
    ├── 01-cluster-ready.png
    ├── 02-deployment-service-created.png
    ├── 03-three-replicas.png
    ├── 04-load-balancing-3-replicas.png
    ├── 05-scaling-to-five.png
    ├── 06-five-replicas.png
    ├── 07-load-balancing-5-replicas.png
    ├── 08-self-healing.png
    └── 09-final-verification.png
```

---

<p align="center">

**Cloud Computing Lab Evaluation 2**

**Problem Statement 03 – Load Balancing Using Kubernetes Services**

</p>