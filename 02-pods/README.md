# 02 - Basic Pod Lifecycle

December 3, 2026

Created my first Kubernetes Pod using an Nginx container to understand how YAML manifests are applied and how resources are managed.

## Files

- [pod.yaml](./pod.yaml) - Basic Nginx Pod configuration

## Commands Used

Create the Pod:

```powershell
minikube kubectl -- apply -f pod.yaml
```

Check its status:

```powershell
minikube kubectl -- get pods
```

Output:

```text
NAME           READY   STATUS    RESTARTS
my-first-pod   1/1     Running   0
```

Delete the Pod:

```powershell
minikube kubectl -- delete -f pod.yaml
```

## Notes

One thing I initially misunderstood was the difference between the YAML file and the actual running Pod.

Deleting the Pod only removes the resource from the cluster. The local YAML file remains available and can be used to recreate the same Pod.

## To Explore Next

- Pod logs and resource details
- Port forwarding
- Container restart behavior
- Deployments and replicas