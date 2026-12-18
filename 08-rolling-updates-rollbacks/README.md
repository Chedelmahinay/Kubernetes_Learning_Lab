\# Lab 08 - Rolling Updates and Rollbacks



\## Objective

Understand how Kubernetes handles application updates and failed deployments.



\## What I Tested

\- Created an Nginx deployment with three replicas.

\- Configured a rolling update strategy.

\- Updated the container image while the application was running.

\- Intentionally deployed an invalid image version.

\- Observed ErrImagePull and ImagePullBackOff.

\- Rolled back to the previous working revision.



\## Results

The existing replicas remained running during the failed update. The rollback successfully restored the working deployment.



\## What I Learned

Kubernetes maintains deployment revision history, which allows previous versions to be restored. Rolling update parameters such as maxSurge and maxUnavailable help control replica availability during updates.



\## Files

\- deployment.yaml - Initial deployment configuration

