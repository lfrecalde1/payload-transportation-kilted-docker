# ===============================
# Full Dockerfile (Ubuntu 24.04)
# ROS 2 Kilted + CUDA 12.6 Toolkit + OpenCV
# ===============================

FROM ubuntu:24.04

LABEL org.opencontainers.image.title="payload_transportation_kilted"

SHELL ["/bin/bash", "-c"]

ARG USERNAME=devuser
ARG USER_UID=1000
ARG USER_GID=${USER_UID}
ARG DEBIAN_FRONTEND=noninteractive

ENV LANG=en_US.UTF-8 \
    ROS_DISTRO=kilted \
    SHELL=/bin/bash

# Ubuntu 24.04 marks the system Python as externally managed. This keeps the
# existing dev-container behavior of installing Python tools with pip.
ENV PIP_BREAK_SYSTEM_PACKAGES=1

# --- Base deps & locale ---
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl gnupg2 lsb-release ca-certificates sudo locales \
    && locale-gen en_US en_US.UTF-8 \
    && update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

# --- ROS repo ---
RUN mkdir -p /etc/apt/keyrings && \
    curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | \
    gpg --dearmor -o /etc/apt/keyrings/ros-archive-keyring.gpg && \
    echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" \
      > /etc/apt/sources.list.d/ros2.list

# --- ROS Kilted + tools ---
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-kilted-desktop python3-colcon-common-extensions python3-rosdep \
    python3-pip git vim cmake build-essential wget gpg \
    libblas-dev liblapack-dev libomp-dev libtool libgfortran5 pkg-config \
    libpython3-dev libglfw3-dev openssh-client \
    libgl1 libglib2.0-0 libsm6 libxext6 libxrender1 libgtk-3-0 ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# --- CUDA 12.6 toolkit for Ubuntu 24.04 (compiler + dev libraries, no driver) ---
RUN wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb \
    && dpkg -i cuda-keyring_1.1-1_all.deb \
    && rm -f cuda-keyring_1.1-1_all.deb \
    && apt-get update \
    && apt-get install -y --no-install-recommends cuda-toolkit-12-6 \
    && rm -rf /var/lib/apt/lists/*

# CUDA in PATH/LD_LIBRARY_PATH for all users/shells.
ENV CUDA_HOME=/usr/local/cuda-12.6
ENV PATH=${CUDA_HOME}/bin:${PATH}
ENV LD_LIBRARY_PATH=${CUDA_HOME}/lib64:${LD_LIBRARY_PATH}

# --- User ---
RUN if getent group ${USER_GID} >/dev/null; then \
      EXISTING_GROUP="$(getent group ${USER_GID} | cut -d: -f1)" && \
      if [ "${EXISTING_GROUP}" != "${USERNAME}" ]; then groupmod --new-name ${USERNAME} "${EXISTING_GROUP}"; fi; \
    else \
      groupadd --gid ${USER_GID} ${USERNAME}; \
    fi && \
    if id -u ${USER_UID} >/dev/null 2>&1; then \
      EXISTING_USER="$(getent passwd ${USER_UID} | cut -d: -f1)" && \
      if [ "${EXISTING_USER}" != "${USERNAME}" ]; then usermod --login ${USERNAME} --move-home --home /home/${USERNAME} "${EXISTING_USER}"; fi && \
      usermod --gid ${USER_GID} ${USERNAME}; \
    else \
      useradd --uid ${USER_UID} --gid ${USER_GID} -m ${USERNAME}; \
    fi && \
    echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} && \
    chmod 0440 /etc/sudoers.d/${USERNAME}

ENV HOME=/home/${USERNAME}
WORKDIR ${HOME}

# --- Global env (non-interactive shells too) ---
ENV ROS_DOMAIN_ID=4 \
    ACADOS_SOURCE_DIR=${HOME}/acados \
    LD_LIBRARY_PATH=${HOME}/acados/lib:${LD_LIBRARY_PATH} \
    PATH=${HOME}/.cargo/bin:${PATH} \
    WS=${HOME}/payload_transportation_ws_kilted

# --- ROS logging dir ---
RUN mkdir -p ${HOME}/.ros/log ${WS} && \
    chown -R ${USERNAME}:${USERNAME} ${HOME}/.ros ${WS}

# --- Bashrc conveniences (write to the right file) ---
RUN echo 'alias gb="vim ~/.bashrc"' >> ${HOME}/.bashrc && \
    echo 'alias gi="source ~/.bashrc"' >> ${HOME}/.bashrc && \
    echo "source /opt/ros/${ROS_DISTRO}/setup.bash" >> ${HOME}/.bashrc && \
    echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ${HOME}/.bashrc && \
    echo 'source ${HOME}/.cargo/env' >> ${HOME}/.bashrc

# --- Install LuaRocks + Lua dependencies ---
RUN apt-get update && apt-get install -y --no-install-recommends \
      lua5.3 \
      liblua5.3-dev \
      luarocks \
    && rm -rf /var/lib/apt/lists/*

# --- Install tree command ---
RUN apt-get update && apt-get install -y tree && \
    rm -rf /var/lib/apt/lists/*

# --- Node.js (v23.x) ---
RUN curl -fsSL https://deb.nodesource.com/setup_23.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# --- Switch user for builds ---
USER ${USERNAME}

## Download my set up and use it 
RUN git clone --depth 1 https://github.com/lfrecalde1/nvim_setup /tmp/nvim_setup && \
    mkdir -p $HOME/.config/nvim && \
    rm -rf $HOME/.config/nvim/lua && \
    cp -r /tmp/nvim_setup/lua $HOME/.config/nvim/ && \
    cp /tmp/nvim_setup/init.lua $HOME/.config/nvim/ && \
    rm -rf /tmp/nvim_setup && \
    ls -la $HOME/.config/nvim

# --- acados build & Python interface ---
RUN git clone https://github.com/acados/acados.git && \
    cd acados && \
    git pull && \
    git submodule update --recursive --init && \
    mkdir -p build && cd build && \
    cmake -DACADOS_WITH_DAQP=ON -DACADOS_INSTALL_DIR="${HOME}/acados" .. && \
    make install -j"$(nproc)" && \
    pip install --no-cache-dir -e "${HOME}/acados/interfaces/acados_template"

# --- Python deps (OpenCV + extras) ---
RUN pip install --no-cache-dir \
      pyyaml pynput casadi osqp opencv-python
# (If truly headless, prefer: opencv-python-headless)

# --- tera_renderer (optionally pin) ---

# --- Install Neovim (nightly tarball) ---
RUN mkdir -p "$HOME/.local/bin" && \
    cd "$HOME/.local/bin" && \
    curl -LO https://github.com/neovim/neovim/releases/download/nightly/nvim-linux-x86_64.tar.gz && \
    tar xzvf nvim-linux-x86_64.tar.gz && \
    ln -sf nvim-linux-x86_64/bin/nvim nvim && \
    rm -f nvim-linux-x86_64.tar.gz

# Ensure Neovim is in PATH
ENV PATH="$HOME/.local/bin:$PATH"

# --- Recommended runtime tools for a nice LV experience ---
RUN sudo apt-get update && sudo apt-get install -y --no-install-recommends \
      ripgrep fd-find unzip nodejs npm xclip \
    && sudo rm -rf /var/lib/apt/lists/* \
    && ln -sf "$(command -v fdfind)" "$HOME/.local/bin/fd" || true

# --- Prompt, colors (user scope) ---
RUN echo "TERM=xterm-256color" >> ${HOME}/.bashrc && \
    echo "# COLOR Text" >> ${HOME}/.bashrc && \
    echo "PS1='\\[\\033[01;33m\\]\\u@\\h\\[\\033[01;34m\\]:\\[\\033[00m\\]\\[\\033[01;34m\\]\\w\\[\\033[00m\\]\\$ '" >> ${HOME}/.bashrc && \
    echo "CLICOLOR=1" >> ${HOME}/.bashrc && \
    echo "LSCOLORS=GxFxCxDxBxegedabagaced" >> ${HOME}/.bashrc

CMD ["/bin/bash"]
