# 01 - Environment Setup

December 3, 2026

Set up a local Kubernetes cluster on my Windows laptop using Minikube with the Docker driver.

## Setup

- Windows 11 Home
- WSL 2 (Ubuntu)
- Docker Desktop 28.5.1 (Docker CLI)
- Minikube v1.39.0
- Kubernetes v1.37.0
- containerd

## Commands Used

Verify Docker:

```powershell
wsl -l -v
docker --version
docker run hello-world
```

Start Minikube:

```powershell
minikube start --driver=docker
```

Check the system Pods:

```powershell
minikube kubectl -- get pods -A
```

All eight system Pods were running with zero restarts.

## Issues Encountered

| Issue | Workaround |
|---|---|
| Hyper-V module unavailable on Windows Home | Switched to Docker |
| VirtualBox unable to access hardware virtualization | Used Docker with WSL 2 instead |
| Docker Engine connection error | Started Docker Desktop |
| kubectl version mismatch | Used Minikube's kubectl |

## Notes

Initially tried running Minikube without specifying a driver, which resulted in failed attempts using Hyper-V and VirtualBox.

The Docker driver worked after getting Docker Desktop running. I'm currently executing commands through PowerShell while Docker uses WSL 2 underneath.

There is also no need to recreate the cluster after every session. Using `minikube stop` is enough.