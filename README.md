# Kubernetes Volumes

## Project Overview

This project demonstrates Kubernetes storage management using four concepts:

- emptyDir
- hostPath
- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)

The objective is to understand how Kubernetes manages temporary and persistent storage and how applications access volumes.

## Technologies Used

- Kubernetes
- Minikube
- Docker
- kubectl
- YAML
- BusyBox

## Project Structure

```text
Kubernetes-Storage-Lab/
│
├── emptydir/
│   └── pod.yaml
├── hostpath/
│   └── pod.yaml
├── pv-pvc/
│   ├── pv.yaml
│   ├── pvc.yaml
│   └── pod.yaml
└── README.md
```

## Lab 1 – emptyDir

Created an emptyDir volume and mounted it inside a container.

**Validation:**
- Created a file inside the mounted directory.
- Deleted the Pod.
- Recreated the Pod.
- Verified that the previously written data was lost.

**Learning:** emptyDir data survives container restarts but is deleted when the Pod is removed.

## Lab 2 – hostPath

Mounted a directory from the Minikube node filesystem into a container.

**Validation:**
- Created a file inside the mounted directory.
- Verified the file directly on the Minikube node.
- Deleted and recreated the Pod.
- Verified that the file was still available.

**Learning:** hostPath connects a Pod to a directory on its Kubernetes node.

## Lab 3 – PersistentVolume and PersistentVolumeClaim

Created a static PersistentVolume backed by a Minikube hostPath directory and a PersistentVolumeClaim requesting 500 MiB.

**Validation:**
- Created a PV with 1 GiB declared capacity.
- Created a PVC requesting 500 MiB.
- Verified successful PV and PVC binding.
- Mounted the PVC into a Pod.
- Created a test file.
- Deleted and recreated the Pod.
- Verified that the previously written data remained available.

**Learning:** PVC provides an abstraction between application workloads and the underlying storage resource.

## Key Learnings

- Difference between temporary and persistent storage.
- How Kubernetes volumes are defined and mounted.
- How Pods access shared and node-level storage.
- How PV and PVC binding works.
- How persistent data survives Pod deletion.
- Why storage abstraction is important in production environments.

## Future Enhancements

- Explore StorageClasses and dynamic provisioning.
- Configure a StatefulSet with persistent storage.
- Explore CSI-based storage.
- Test persistent storage with a database application.