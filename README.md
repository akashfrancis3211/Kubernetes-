# Kubernetes Practice Project

This repository contains my hands-on Kubernetes practice and learning exercises.

## Topics Covered

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- Volumes
- PersistentVolumes (PV)
- PersistentVolumeClaims (PVC)
- StorageClasses
- Persistent storage
- Environment-based application configuration

## Project Structure

### ConfigMaps
Contains examples of using ConfigMaps to provide application configuration.

- `config-test.yaml`
- `config-volume.yaml`

### Secrets
Contains examples of injecting Kubernetes Secrets into Pods.

- `secret-test.yaml`
- `secret-volume.yaml`

> Actual credentials are created separately using Kubernetes commands and are not stored in this repository.

### Persistent Storage

Examples of Kubernetes persistent storage:

- `my-pvc.yaml`
- `pvc-test.yaml`
- `app-pvc.yaml`

### Application

`production-app.yaml` demonstrates a more complete application using:

- ConfigMap
- Secret
- PersistentVolumeClaim

## Key Concepts Learned

### ConfigMap

ConfigMaps are used to store non-sensitive application configuration separately from container images.

Example:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=info
