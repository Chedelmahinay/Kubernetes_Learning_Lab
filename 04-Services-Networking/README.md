\# Day 3 - Services and Networking



\## Objective



Understand how Kubernetes handles communication between Pods and how applications can be accessed from outside the cluster.



\## Environment



\- Windows 11

\- Docker Desktop

\- Minikube

\- kubectl

\- Existing NGINX deployment with 3 replicas



\## Experiments



\### ClusterIP



Created a ClusterIP Service and tested internal communication using a temporary BusyBox Pod.



Initially, the Service had no endpoints because its selector did not match the Pod labels. Fixed this by checking the existing labels and updating the Service YAML.



\### Service and Self-Healing



Manually deleted one of the NGINX Pods to observe how networking behaves when a Pod is replaced.



\- Old Pod IP: 10.244.0.5

\- New Pod IP: 10.244.0.7

\- Service IP remained unchanged.

\- Communication was successfully tested again after recovery.



\### NodePort



Created a NodePort Service using port 30080. Accessed the NGINX application from my Windows browser using Minikube's service forwarding.



\### LoadBalancer



Created a LoadBalancer Service and used `minikube tunnel` to simulate external access in a local Kubernetes environment.



Successfully accessed NGINX through `127.0.0.1:8080`.



\## Commands Used



\- `kubectl get pods -o wide`

\- `kubectl get pods --show-labels`

\- `kubectl get services`

\- `kubectl describe service web-service`

\- `kubectl apply -f clusterip.yaml`

\- `kubectl apply -f nodeport.yaml`

\- `kubectl apply -f loadbalancer.yaml`

\- `kubectl delete pod`

\- `minikube service web-nodeport --url`

\- `minikube tunnel`



\## Key Takeaways



\- Services provide stable network endpoints even when Pod IP addresses change.

\- Service selectors must match Pod labels.

\- Multiple Services can access the same set of Pods.

\- ClusterIP is mainly for internal communication.

\- NodePort exposes an application through a node port.

\- LoadBalancer provides an external network endpoint.



The LoadBalancer experiment was performed locally using Minikube, not on a cloud platform.

