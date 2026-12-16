# 06 - ConfigMaps and Secrets

## Objective

Learn how to manage application settings and credentials separately from the container image.

## Experiments

- Created a ConfigMap with greenhouse monitoring settings.
- Created a Deployment with two BusyBox replicas.
- Passed configuration and dummy MQTT credentials using `envFrom`.
- Changed the sampling interval and checked whether the running containers received the new value.
- Restarted the Deployment to load the updated configuration.
- Used `.gitignore` to exclude the local Secret file.

## What I learned

ConfigMaps are useful for storing settings such as sampling intervals, thresholds and logging levels.

Changing the ConfigMap did not automatically update the environment variables inside my running containers. I had to restart the Deployment to load the new values.

Secrets are used for sensitive information such as passwords and API keys. Base64 encoding is not encryption, so actual credentials should not be committed to GitHub.

## Files

- `configmap.yaml` - Application settings
- `deployment.yaml` - Application Deployment
- `secret.example.yaml` - Secret template with placeholder credentials

## Future application

I could use this setup for future IoT projects involving MQTT communication and configurable sensor monitoring applications.