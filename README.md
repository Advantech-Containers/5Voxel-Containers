# **5Voxel-Containers**
> A prebuilt Docker container based on Ubuntu 24.04, providing our VoxelCare application.

#### Table of Contents

- [Container Functional Overview](#container-functional-overview)

- [Container Key Features](#container-key-features)

- [Supported Host Device List](#supported-host-device-list)

- [Prerequisite Software on the Host OS (Required)](#prerequisite-software-on-the-host-os-required)

- [Optional: GPU Acceleration Support](#optional-gpu-acceleration-support)

- [Software Components Inside the Container Image](#software-components-inside-the-container-image)

- [Quick Start Guide](#quick-start-guide)

## Container Functional Overview

This container provides a complete demonstration environment for 5VOXEL VoxelCare application. It includes:

- VNC server

- noVNC

- Pre-configured VoxelCare visualization

Designed for quick testing, and evaluation of 5voxel cameras on any Linux or Windows host with Docker installed.

## Container Key Features

- Ubuntu 24.04

- VNC server

- noVNC support

- Launch-ready VoxelCare gui application

## Supported Host Device List

| Platform | Compatibility |
| -------- | ------------- |
| x86_64   | Tested        |

## Prerequisite Software on the Host OS (Required)

Before running the container, ensure that your host system has the following essential software installed:

- **Optional: Docker Desktop**  
  If your host system supports GUI control, it is recommended that you use Docker Desktop for best compatibility. If you have already installed Docker Desktop, you can skip the step of installing Docker Engine.
  Installation guide: https://docs.docker.com/desktop/

- **Docker Engine**  
  Version 20.10 or newer is recommended for best compatibility.  
  Installation guide: https://docs.docker.com/engine/install/

- **Docker Compose**  
  Required for managing multi-container setups.  
  Installation guide: https://docs.docker.com/compose/install/

- **VNC Viewer**
  Any VNC viewer can be used with this container, TightVNC is most recommended.
  Installation guide: https://www.tightvnc.com/download.php

---

## Optional: GPU Acceleration Support

If your system has an NVIDIA GPU and you wish to enhance the performance of VoxelCare application, install the following optional components:

- **NVIDIA GPU Driver**  
  The official NVIDIA GPU driver must be installed on the host to enable GPU hardware acceleration.  
  Ensure the driver version matches your GPU model and is compatible with the NVIDIA Container Toolkit.

  Installation guide: [CUDA Installation Guide for Linux](https://docs.nvidia.com/datacenter/tesla/tesla-installation-notes/index.html)

- **NVIDIA Container Toolkit**  
  Enables GPU access inside Docker containers. This toolkit allows Docker to interface with the NVIDIA driver and utilize GPU resources.  
  Installation guide: [NVIDIA Container Toolkit Install Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

>  **Note**: NVIDIA Container Toolkit only supports Linux systems. You do not need to install GPU support when running containers, but installing GPU support can **significantly improve VoxelCare AI inference speed**. You can choose whether to support GPU based on the running situation.

## Software Components Inside the Container Image

- **Base Image**: `ubuntu:24.04`

- **VoxelCare**: /app/VoxelCareGUI/main

## Quick Start Guide

1. Pull image
```sh
docker login harbor.edgesync.cloud
docker pull harbor.edgesync.cloud/falldetector/voxelcaregui:v2.1.0
```

2. Run container
```sh
docker run -it -d -p 8554:8554 -p 5901:5901 -p 6080:6080 voxelcaregui
```
- > **Note**: The VoxelCare app is authorized with a specific authentication file. If you need to update, enter the following command:
```sh
docker run -v <path to file>/certificate.5voxel:/app/VoxelCareGUI/certificate.5voxel voxelcaregui
```

3. (Optional) VNC Viewer
- The container provides two GUI visualization and control methods. You can connect to the container through a VNC viewer using the following address:
```
<docker host IP>:5901 or localhost:5901
```

4. (Optional) Browser
- The container provides two GUI visualization and control methods. You can connect to the container through browser using the following address:
```
http://<docker host IP>:6080/vnc.html or http://localhost:6080/vnc.html
```

5. Voxel Care GUI App
- Please refernce the [Voxel Care Series Manual](VoxelCare/VoxelCareSeries_ManualV1.6.4.pdf)
-  > **Note**: VoxelCare app only provides http request output for testing, this version does not support RTSP or other connections.