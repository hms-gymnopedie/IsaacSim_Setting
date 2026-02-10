# 1. Base Image: ROS 2 Humble Desktop (Ubuntu 22.04)
FROM osrf/ros:humble-desktop

# 2. Basic settings: Prevent interactive prompts and set locale
ENV DEBIAN_FRONTEND=noninteractive
ENV ROS_DISTRO=humble
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

# 3. Install essential system packages and build tools
# git: for cloning repositories
# python3-colcon-common-extensions: build tool
RUN apt-get update && apt-get install -y \
    python3-pip \
    python3-rosdep \
    python3-colcon-common-extensions \
    git \
    vim \
    wget \
    && rm -rf /var/lib/apt/lists/*

# 4. Prepare workspace (git clone inside Docker)
WORKDIR /root
# Download the official NVIDIA workspace
RUN git clone https://github.com/NVIDIA-Omniverse/IsaacSim-ros_workspaces.git

# 5. Update submodules and navigate to working directory
WORKDIR /root/IsaacSim-ros_workspaces
RUN git submodule update --init --recursive

# 6. Move workspace to standard path (/humble_ws)
RUN cp -r humble_ws /humble_ws
WORKDIR /humble_ws

# 7. Install dependencies (rosdep)
# Reads src/ and auto-installs required packages (vision_msgs, etc.)
RUN rosdep init || true && \
    rosdep update && \
    rosdep install --from-paths src --ignore-src --rosdistro=humble -y

# 8. Build source code (Colcon Build)
# Pre-build during image creation
RUN . /opt/ros/humble/setup.sh && colcon build

# 9. Fast DDS configuration (automated)
# Register fastdds.xml included in the repository as an environment variable
ENV FASTRTPS_DEFAULT_PROFILES_FILE=/humble_ws/fastdds.xml
ENV ROS_DOMAIN_ID=0

# 10. Auto-apply environment settings on shell startup (.bashrc)
# Source both the base ROS 2 environment and the built workspace
RUN echo "source /opt/ros/humble/setup.bash" >> /root/.bashrc && \
    echo "source /humble_ws/install/local_setup.bash" >> /root/.bashrc

# 11. Set working directory
WORKDIR /humble_ws