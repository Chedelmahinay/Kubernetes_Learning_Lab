\# 06 - ConfigMaps and Secrets



\## Objective



Learn how Kubernetes handles application configuration and credentials without having to hardcode everything into the application itself.



\## Exercises



\- Created a ConfigMap containing settings for a simple IoT monitoring application.

\- Created a Deployment with two replicas using BusyBox.

\- Passed configuration values into the containers through environment variables.

\- Modified the ConfigMap and observed how the running containers behaved.

\- Restarted the Deployment to load the updated configuration.

\- Created a Kubernetes Secret with dummy MQTT credentials.

\- Connected both the ConfigMap and Secret to the same Deployment.

\- Experimented with Base64 encoding and decoding.



\## What I learned



ConfigMaps are useful for separating application settings from the application code. This could be useful in future IoT projects where settings such as sampling intervals, thresholds and network configurations might need to change.



One thing I noticed was that changing a ConfigMap does not immediately update the environment variables of an already running container. I had to restart the Deployment to apply the new values.



Secrets work in a similar way but are intended for sensitive information such as passwords and API keys. I also learned that Base64 encoding is not the same as encryption, so real credentials should not be uploaded to GitHub.



\## Files



\- `configmap.yaml` - Application configuration.

\- `deployment.yaml` - Deployment consuming the ConfigMap and Secret.

\- `secret.example.yaml` - Example Secret manifest with placeholder credentials.



\## Future application



Apply these concepts to a containerized IoT monitoring system with an MQTT broker, sensor data processing and configurable application settings.

