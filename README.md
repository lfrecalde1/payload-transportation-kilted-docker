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
# payload-transportation-kilted-docker
