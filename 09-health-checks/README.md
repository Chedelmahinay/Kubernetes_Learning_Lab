\# 09 - Health Checks



Practiced Kubernetes health checks using BusyBox containers in Minikube.



\## Liveness Probe



\- Simulated a container failure by deleting a health check file.

\- Observed Kubernetes automatically restarting the container.

\- Restart count increased from 0 to 1.



\## Readiness Probe



\- Removed a file to simulate an application becoming unavailable.

\- Observed readiness changing from 1/1 to 0/1.

\- Restored readiness without restarting the container.



\## Startup Probe



\- Simulated a slow application startup using a 20-second delay.

\- Observed the container becoming ready without restarting.

\- Learned how startup probes prevent premature liveness checks.



\## What I Learned



\- Configuring Kubernetes health probes.

\- Monitoring container status and restart counts.

\- Understanding automatic container recovery.

\- Differentiating liveness, readiness, and startup probes.

