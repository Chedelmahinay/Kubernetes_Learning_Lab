# Day 3 - Services and Networking

## Objective

Understand how Kubernetes handles internal and external communication using Services.

## Environment

- Windows 11
- Docker Desktop
- Minikube
- kubectl
- Existing NGINX Deployment (3 replicas)

## Experiments

### 1. ClusterIP

Created a ClusterIP Service and tested internal communication using a temporary BusyBox Pod.

Initially, the Service had no endpoints because its selector did not match the Pod labels. Fixed this by updating the selector to `app: nginx-demo`.

### 2. Service and Self-Healing

Deleted one of the NGINX Pods to observe how the Service handles Pod replacement.

| Parameter | Before | After |
|---|---|---|
| Pod IP | 10.244.0.5 | 10.244.0.7 |
| Service IP | 10.108.129.126 | 10.108.129.126 |
| Replicas | 3 | 3 |

The Service automatically updated its endpoints. Internal communication was successfully tested again after recovery.

### 3. NodePort

Created a NodePort Service using port `30080`.

Accessed NGINX from my Windows browser through Minikube's service forwarding.

```powershell
minikube service web-nodeport --url
```

### 4. LoadBalancer

Created a LoadBalancer Service and tested local external access using:

```powershell
minikube tunnel
```

Successfully accessed NGINX at `http://127.0.0.1:8080`.

## Service Comparison

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Access through a node port |
| LoadBalancer | External access through a load balancer |

## Key Commands

```powershell
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl get services
kubectl describe service web-service
kubectl apply -f clusterip.yaml
kubectl apply -f nodeport.yaml
kubectl apply -f loadbalancer.yaml
```

## Files

- `clusterip.yaml`
- `nodeport.yaml`
- `loadbalancer.yaml`

## What I Learned

- Services provide stable network endpoints.
- Service selectors must match Pod labels.
- Pod IP addresses can change during replacement.
- Multiple Services can target the same Pods.
- Applications can be accessed from outside the cluster.

## Notes

Reused the NGINX Deployment from Day 2.

The LoadBalancer experiment was performed locally using Minikube rather than a cloud provider.
