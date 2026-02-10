# Isaac Sim + Pegasus & ROS 2 Humble Docker Setup Guide

🇰🇷 [한국어 버전](README.ko.md)

Docker-based setup for **Isaac Sim (with Pegasus Simulator)** and **ROS 2 Humble** running in separate containers.

## ⚠️ Why Separate Containers?

Isaac Sim 5.1.0 and ROS 2 Humble **cannot coexist in the same environment** due to a Python version conflict:

| Component | Base OS | Python Version |
|---|---|---|
| **Isaac Sim 5.1.0** | Ubuntu 22.04 | **Python 3.11** (bundled) |
| **ROS 2 Humble** | Ubuntu 22.04 | **Python 3.10** (system default) |

Installing both in a single container causes package conflicts, broken imports, and unpredictable runtime errors. **Separate containers are mandatory** to isolate each Python environment while still allowing communication via ROS 2 DDS over the shared host network (`--net=host`).

---

## Project Structure

```
IsaacSim_Setup/
├── IsaacSim_Pegasus/
│   └── Dockerfile          # Isaac Sim 5.1.0 + PX4 + Pegasus
├── ROS2_Humble/
│   └── Dockerfile          # ROS 2 Humble + Isaac Sim ROS Bridge
├── README.md               # 🇺🇸 English (this file)
└── README.ko.md            # 🇰🇷 Korean
```

---

## Prerequisites

- **NVIDIA GPU** with up-to-date drivers
- **Docker** with `--gpus` support
- **NVIDIA Container Toolkit** installed
- Sufficient disk space (~30 GB+ for the Isaac Sim image)

---

## 1. Isaac Sim + Pegasus Container

### 1-1. Build

```bash
cd IsaacSim_Setup/IsaacSim_Pegasus
docker build -t isaacsim-pegasus .
```

> [!NOTE]
> The build downloads the Isaac Sim 5.1.0 zip (~15 GB), extracts it, then deletes the archive. Expect a long build time.

### 1-2. Dockerfile Overview

| Step | Description |
|---|---|
| **Base Image** | `nvidia/cuda:12.4.1-devel-ubuntu22.04` |
| **System Packages** | Vulkan, X11 libs, network utilities, etc. |
| **Vulkan ICD** | EGL-based `nvidia_icd.json` for headless rendering |
| **Isaac Sim 5.1.0** | Official standalone zip download & install |
| **PX4-Autopilot v1.14.3** | Clone → `make px4_sitl_default` |
| **Pegasus Simulator** | Clone → symlink into `/isaacsim/exts` → pip install |
| **Environment** | `ISAACSIM_PATH`, `isaac_run()` helper in `.bashrc` |

### 1-3. Run

```bash
docker run -it --rm \
  --gpus all \
  --net=host \
  --env="DISPLAY" \
  --name isaacsim_container \
  isaacsim-pegasus
```

### 1-4. Inside the Container

```bash
# GUI mode (requires X11 forwarding)
isaac_run

# Headless mode
isaac_run --headless

# Run a Python script
isaac_run /path/to/your_script.py
```

---

## 2. ROS 2 Humble Container

### 2-1. Build

```bash
cd IsaacSim_Setup/ROS2_Humble
docker build -t ros2-humble .
```

### 2-2. Dockerfile Overview

| Step | Description |
|---|---|
| **Base Image** | `osrf/ros:humble-desktop` |
| **System Packages** | `colcon`, `rosdep`, `python3-pip`, etc. |
| **Isaac Sim ROS Workspace** | Clone `NVIDIA-Omniverse/IsaacSim-ros_workspaces` |
| **humble_ws Build** | Submodules → `rosdep install` → `colcon build` |
| **Fast DDS Config** | Register `fastdds.xml`, set `ROS_DOMAIN_ID=0` |
| **bashrc** | Auto-source ROS 2 + workspace setup |

### 2-3. Run

```bash
docker run -it --rm \
  --net=host \
  --env="DISPLAY" \
  --name ros2_container \
  ros2-humble
```

---

## 3. Inter-Container Communication

Both containers use `--net=host`, sharing the same network namespace. ROS 2 DDS communication works out of the box — no extra configuration needed.

```bash
# Terminal 1 — Isaac Sim
docker run -it --rm --gpus all --net=host --name isaacsim_container isaacsim-pegasus

# Terminal 2 — ROS 2
docker run -it --rm --net=host --name ros2_container ros2-humble
```

> [!TIP]
> Make sure both containers share the same `ROS_DOMAIN_ID` (default: `0`).

---

## 4. Useful Commands

```bash
# Attach a new shell to a running container
docker exec -it isaacsim_container /bin/bash
docker exec -it ros2_container /bin/bash

# List running containers
docker ps

# List built images
docker images

# Remove images
docker rmi isaacsim-pegasus
docker rmi ros2-humble
```
