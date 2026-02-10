# Isaac Sim + Pegasus & ROS 2 Humble Docker 설정 가이드

🇺🇸 [English Version](README.md)

Isaac Sim(Pegasus 포함)과 ROS 2 Humble을 **별도의 Docker 컨테이너**로 빌드·실행하는 가이드입니다.

## ⚠️ 왜 컨테이너를 분리해야 하는가?

Isaac Sim 5.1.0과 ROS 2 Humble은 **Python 버전 충돌**로 인해 동일한 환경에 공존할 수 없습니다:

| 컴포넌트 | 기반 OS | Python 버전 |
|---|---|---|
| **Isaac Sim 5.1.0** | Ubuntu 22.04 | **Python 3.11** (자체 번들) |
| **ROS 2 Humble** | Ubuntu 22.04 | **Python 3.10** (시스템 기본) |

하나의 컨테이너에 함께 설치하면 패키지 충돌, import 오류, 예측 불가능한 런타임 에러가 발생합니다. **반드시 컨테이너를 분리**하여 각 Python 환경을 격리하되, 호스트 네트워크 공유(`--net=host`)를 통한 ROS 2 DDS 통신으로 연동해야 합니다.

---

## 프로젝트 구조

```
IsaacSim_Setup/
├── IsaacSim_Pegasus/
│   └── Dockerfile          # Isaac Sim 5.1.0 + PX4 + Pegasus
├── ROS2_Humble/
│   └── Dockerfile          # ROS 2 Humble + Isaac Sim ROS Bridge
├── README.md               # 🇺🇸 English
└── README.ko.md            # 🇰🇷 한국어 (이 문서)
```

---

## 사전 요구사항

- **NVIDIA GPU** 및 최신 드라이버
- **Docker** (`--gpus` 지원)
- **NVIDIA Container Toolkit** 설치 완료
- 충분한 디스크 공간 (Isaac Sim 이미지 약 30 GB+)

---

## 1. Isaac Sim + Pegasus 컨테이너

### 1-1. 이미지 빌드

```bash
cd IsaacSim_Setup/IsaacSim_Pegasus
docker build -t isaacsim-pegasus .
```

> [!NOTE]
> Isaac Sim 5.1.0 zip(~15 GB)을 다운로드·압축 해제 후 삭제하므로 빌드에 시간이 걸립니다.

### 1-2. Dockerfile 주요 단계

| 단계 | 설명 |
|---|---|
| **Base Image** | `nvidia/cuda:12.4.1-devel-ubuntu22.04` |
| **시스템 패키지** | Vulkan, X11 라이브러리, 네트워크 유틸 등 |
| **Vulkan ICD** | Headless 환경용 EGL 기반 `nvidia_icd.json` 생성 |
| **Isaac Sim 5.1.0** | 공식 standalone zip 다운로드 → 설치 |
| **PX4-Autopilot v1.14.3** | 클론 → `make px4_sitl_default` 빌드 |
| **Pegasus Simulator** | 클론 → `/isaacsim/exts`에 심볼릭 링크 → pip 설치 |
| **환경 설정** | `ISAACSIM_PATH`, `isaac_run()` 함수 등 `.bashrc` 등록 |

### 1-3. 컨테이너 실행

```bash
docker run -it --rm \
  --gpus all \
  --net=host \
  --env="DISPLAY" \
  --name isaacsim_container \
  isaacsim-pegasus
```

### 1-4. 컨테이너 내부에서 Isaac Sim 실행

```bash
# GUI 모드 (X11 포워딩 필요)
isaac_run

# Headless 모드
isaac_run --headless

# Python 스크립트 실행
isaac_run /path/to/your_script.py
```

---

## 2. ROS 2 Humble 컨테이너

### 2-1. 이미지 빌드

```bash
cd IsaacSim_Setup/ROS2_Humble
docker build -t ros2-humble .
```

### 2-2. Dockerfile 주요 단계

| 단계 | 설명 |
|---|---|
| **Base Image** | `osrf/ros:humble-desktop` |
| **시스템 패키지** | `colcon`, `rosdep`, `python3-pip` 등 |
| **Isaac Sim ROS Workspace** | `NVIDIA-Omniverse/IsaacSim-ros_workspaces` 클론 |
| **humble_ws 빌드** | 서브모듈 → `rosdep install` → `colcon build` |
| **Fast DDS 설정** | `fastdds.xml` 등록, `ROS_DOMAIN_ID=0` |
| **bashrc** | ROS 2 + 워크스페이스 자동 소싱 |

### 2-3. 컨테이너 실행

```bash
docker run -it --rm \
  --net=host \
  --env="DISPLAY" \
  --name ros2_container \
  ros2-humble
```

---

## 3. 두 컨테이너 간 통신

두 컨테이너 모두 `--net=host`로 실행하면 **같은 네트워크 네임스페이스**를 공유하여 별도 설정 없이 ROS 2 DDS 통신이 가능합니다.

```bash
# 터미널 1 - Isaac Sim 컨테이너
docker run -it --rm --gpus all --net=host --name isaacsim_container isaacsim-pegasus

# 터미널 2 - ROS 2 컨테이너
docker run -it --rm --net=host --name ros2_container ros2-humble
```

> [!TIP]
> 두 컨테이너의 `ROS_DOMAIN_ID`가 동일해야 합니다 (기본값: `0`).

---

## 4. 유용한 명령어 모음

```bash
# 이미 실행 중인 컨테이너에 새 쉘 연결
docker exec -it isaacsim_container /bin/bash
docker exec -it ros2_container /bin/bash

# 실행 중인 컨테이너 확인
docker ps

# 빌드된 이미지 목록
docker images

# 이미지 삭제
docker rmi isaacsim-pegasus
docker rmi ros2-humble
```
