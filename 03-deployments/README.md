\# Deployments



Used a deployment this time instead of creating standalone pods.



\## Testing



\- Deployed nginx with 3 replicas.

\- Scaled up to 5 replicas and back to 3 through the terminal.

\- Deleted one pod to see how Kubernetes handles recovery.



\## Notes



Scaling changes the desired replica count without modifying the local YAML file.



When I deleted pod `6g72z`, Kubernetes automatically created a new pod (`dvfk4`) while the other two continued running.



The difference between deleting a pod and reducing replicas is that deleting a pod does not change the desired replica count.



Still using Minikube's kubectl due to the version mismatch with Docker's kubectl.

