@'

\# Lab 07 - Persistent Storage



\## Objective

Understand how Kubernetes preserves data independently of a Pod's lifecycle.



\## What I Tested

\- Created a 1Gi Persistent Volume Claim.

\- Mounted persistent storage to a BusyBox container.

\- Stored a simulated temperature reading.

\- Deleted and recreated the Pod.

\- Retrieved the original sensor data.



\## Results

The temperature reading of 24.5 C survived Pod deletion and recreation.



\## What I Learned

Persistent volumes allow applications to retain data even when their Pods are replaced. This is useful for databases and IoT sensor applications.



\## Files

\- pvc.yaml - Persistent storage request

\- pod.yaml - Pod with mounted storage

'@ | Set-Content .\\07-persistent-storage\\README.md -Encoding UTF8

