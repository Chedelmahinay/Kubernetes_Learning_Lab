\# 09 - Health Checks



In this lab, I experimented with three types of Kubernetes probes using BusyBox containers in Minikube.



\## Experiments



\### Liveness Probe

Deleted a file inside the container to simulate a failure. Kubernetes detected the failed health checks and automatically restarted the container.



\### Readiness Probe

Manually removed and recreated a file to observe changes in container readiness. The container remained running without restarting.



\### Startup Probe

Simulated a slow-starting application using a 20-second delay. The startup probe allowed initialization to complete before enabling the liveness probe.



\## What I Learned



\- How Kubernetes monitors container health.

\- How automatic container recovery works.

\- The difference between a running and ready container.

\- How to handle applications with longer initialization times.

\- How to configure probe intervals and failure thresholds.

