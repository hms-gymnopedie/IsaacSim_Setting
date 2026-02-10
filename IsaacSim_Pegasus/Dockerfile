# 1. Base Image
FROM nvidia/cuda:12.4.1-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV ISAACSIM_PATH="/isaacsim"
ENV ISAACSIM_PYTHON="/isaacsim/python.sh"
ENV OMNI_KIT_ALLOW_ROOT=1

# NVIDIA Container Toolkit - Enable GPU/Vulkan driver capabilities (required)
ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=all
# Vulkan ICD (Installable Client Driver) path + XDG_RUNTIME_DIR (headless environment)
ENV VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.json
ENV XDG_RUNTIME_DIR=/tmp/runtime-root

# 2. Install system packages and clean cache (image optimization)
# [UPDATE] Added socat and network tools
USER root
RUN apt-get update && apt-get install -y \
    wget unzip git make cmake python3-pip \
    libglu1-mesa-dev libvulkan1 vulkan-tools \
    libxml2-dev libxslt-dev bc flex bison \
    build-essential \
    # Network utilities (socat, ping, netstat, etc.)
    socat net-tools iputils-ping \
    # UI/X11 dependencies for Isaac Sim (fixes libXt errors)
    libxt6 libxrender1 libxext6 libxrandr2 libxinerama1 libxcursor1 libxi6 \
    libglib2.0-0 libsm6 libice6 \
    # libzbar for QR code detection (pyzbar dependency)
    libzbar0 libzbar-dev \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 3. Create Vulkan ICD config file (for headless environment - uses EGL)
# Key: libGLX requires X11, libEGL supports headless!
RUN mkdir -p /usr/share/vulkan/icd.d /etc/vulkan/icd.d /tmp/runtime-root && \
    chmod 700 /tmp/runtime-root && \
    echo '{\n\
    "file_format_version" : "1.0.0",\n\
    "ICD": {\n\
        "library_path": "/usr/lib/x86_64-linux-gnu/libEGL_nvidia.so.0",\n\
        "api_version" : "1.3.278"\n\
    }\n\
}' > /usr/share/vulkan/icd.d/nvidia_icd.json && \
    cp /usr/share/vulkan/icd.d/nvidia_icd.json /etc/vulkan/icd.d/

# 4. Install Isaac Sim 5.1.0 and delete the zip immediately
WORKDIR /
RUN mkdir -p isaacsim && cd /isaacsim && \
    wget https://download.isaacsim.omniverse.nvidia.com/isaac-sim-standalone-5.1.0-linux-x86_64.zip && \
    unzip isaac-sim-standalone-5.1.0-linux-x86_64.zip && \
    # Delete the ~15 GB zip file immediately after extraction
    rm isaac-sim-standalone-5.1.0-linux-x86_64.zip && \
    ./post_install.sh

# 5. Install PX4-Autopilot and clean build artifacts
WORKDIR /root
RUN git clone -b v1.14.3 --recursive https://github.com/PX4/PX4-Autopilot.git && \
    cd PX4-Autopilot && \
    pip3 install --no-cache-dir kconfiglib jinja2 empy==3.3.4 jsonschema pyros-genmsg packaging toml numpy future pyyaml six pymavlink && \
    make px4_sitl_default


# 6. Install Pegasus Simulator
# Key: Clone repo to /opt, then symlink only the extension
WORKDIR /opt
RUN git clone https://github.com/PegasusSimulator/PegasusSimulator.git pegasus_repo && \
    ln -s /opt/pegasus_repo/extensions/pegasus.simulator /isaacsim/exts/pegasus.simulator && \
    cd /isaacsim && \
    ./python.sh -m pip install --no-cache-dir --upgrade pip && \
    ./python.sh -m pip install --no-cache-dir -e /opt/pegasus_repo/extensions/pegasus.simulator

# 7. Environment configuration
RUN echo 'export ISAACSIM_PATH="/isaacsim"' >> ~/.bashrc && \
    echo 'export ISAACSIM_PYTHON="${ISAACSIM_PATH}/python.sh"' >> ~/.bashrc && \
    echo 'export ISAACSIM="${ISAACSIM_PATH}/isaac-sim.sh"' >> ~/.bashrc && \
    # isaac_run helper function
    echo 'isaac_run() {' >> ~/.bashrc && \
    echo '    if [ ! -x "$ISAACSIM_PYTHON" ]; then echo "❌ IsaacSim python.sh not found"; return 1; fi' >> ~/.bashrc && \
    echo '    if [ ! -x "$ISAACSIM" ]; then echo "❌ IsaacSim launcher not found"; return 1; fi' >> ~/.bashrc && \
    # Execution logic (GUI vs Script)
    echo '    if [ $# -eq 0 ]; then "${ISAACSIM}"; elif [[ "$1" == --* ]]; then "${ISAACSIM}" "$@"; elif [ -f "$1" ]; then local SCRIPT_PATH="$1"; shift; "${ISAACSIM_PYTHON}" "$SCRIPT_PATH" "$@"; else echo "❌ Unknown argument: $1"; return 1; fi' >> ~/.bashrc && \
    echo '}' >> ~/.bashrc

WORKDIR /isaacsim
ENTRYPOINT ["/bin/bash"]