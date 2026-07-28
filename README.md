# Payload Transportation Docker Configuration

This repository contains only the Docker/devcontainer configuration for the
ROS 2 Kilted payload transportation workspace.

Tracked files are intentionally limited to:

- `.devcontainer/Dockerfile`
- `.devcontainer/devcontainer.json`
- `.dockerignore`
- `.gitignore`
- `README.md`

The ROS source tree and local generated folders are not part of this repository:

- `src/`
- `build/`
- `install/`
- `log/`

## Usage

Open this folder in VS Code and choose **Reopen in Container**. The devcontainer
builds the image from `.devcontainer/Dockerfile`.

## Build With Docker

From the repository root:

```bash
docker build \
  -t payload_transportation_kilted:latest \
  --build-arg USERNAME="$(id -un)" \
  --build-arg USER_UID="$(id -u)" \
  --build-arg USER_GID="$(id -g)" \
  -f .devcontainer/Dockerfile \
  .
```

The image name expected by the run helper is:

```text
payload_transportation_kilted:latest
```

## Run With Docker

Add this function to your shell config, for example `~/.bashrc`.

```bash
payload_transportation_kilted_up() {
  local IMG="${PAYLOAD_IMAGE:-payload_transportation_kilted:latest}"
  local NAME="${PAYLOAD_CONTAINER_NAME:-payload_transportation_kilted_dev}"
  local CONTAINER_USER="${PAYLOAD_CONTAINER_USER:-$(id -un)}"

  local HOST_WS="${PAYLOAD_HOST_WS:-$PWD}"
  local CONT_WS="${PAYLOAD_CONT_WS:-/home/${CONTAINER_USER}/payload_transportation_ws_kilted}"

  local DISP="${DISPLAY:-:0}"
  local XAUTH="${XAUTHORITY:-$HOME/.Xauthority}"

  xhost +local:docker >/dev/null 2>&1 || true

  if [[ ! -f "$XAUTH" ]]; then
    touch "$XAUTH"
    xauth generate "$DISP" . trusted >/dev/null 2>&1 || true
  fi

  local DEVICE_ARGS=()
  if [[ -e /dev/input/js0 ]]; then
    DEVICE_ARGS+=(--device=/dev/input/js0)
  fi

  if ! docker ps -a --format '{{.Names}}' | grep -qx "$NAME"; then
    echo "Creating new container: $NAME"

    docker run -d \
      --name "$NAME" \
      --gpus all \
      --privileged \
      --net=host --pid=host --ipc=host \
      --cpuset-cpus=0-16 \
      --shm-size=2g \
      -e DISPLAY="$DISP" \
      -e XAUTHORITY="/home/${CONTAINER_USER}/.Xauthority" \
      -e XDG_RUNTIME_DIR=/tmp \
      -e MUJOCO_GL=glx \
      -e QT_QPA_PLATFORM=xcb \
      -e QT_X11_NO_MITSHM=1 \
      -e ROS_LOCALHOST_ONLY=1 \
      -e ROS_DOMAIN_ID=42 \
      -v "$HOST_WS":"$CONT_WS" \
      -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
      -v /dev/dri:/dev/dri \
      -v "$XAUTH":"/home/${CONTAINER_USER}/.Xauthority":ro \
      "${DEVICE_ARGS[@]}" \
      -w "$CONT_WS" \
      --user "$CONTAINER_USER" \
      "$IMG" sleep infinity
  else
    echo "Starting existing container: $NAME"
    docker start "$NAME" >/dev/null
    xhost +local:docker >/dev/null 2>&1 || true
  fi

  docker exec -it --user "$CONTAINER_USER" "$NAME" bash -lc '
    export XDG_RUNTIME_DIR=/tmp
    export MUJOCO_GL=glx
    unset QT_PLUGIN_PATH
    export QT_QPA_PLATFORM=xcb

    echo "DISPLAY=$DISPLAY"
    echo "XAUTHORITY=$XAUTHORITY"

    exec bash
  '
}
```

Reload the shell config:

```bash
source ~/.bashrc
```

Then start the container from the workspace you want to mount:

```bash
cd /path/to/payload_transportation_ws_kilted
payload_transportation_kilted_up
```

For your local workspace, this is:

```bash
cd /home/fer/PHD_RESEARCH/payload_transportation_ws_kilted
payload_transportation_kilted_up
```

This matches the original local setup when the image is built by user `fer`.
To force those exact values from any shell:

```bash
PAYLOAD_CONTAINER_USER=fer \
PAYLOAD_HOST_WS=/home/fer/PHD_RESEARCH/payload_transportation_ws_kilted \
PAYLOAD_CONT_WS=/home/fer/PHD_RESEARCH/payload_transportation_ws_kilted \
payload_transportation_kilted_up
```
