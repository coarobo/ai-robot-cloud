# AI Robot Cloud

AI Robot Cloud enables users to run ROS 2 simulations inside a Docker container using a VNC desktop hosted on AWS.
Specifically, it modifies the Docker image of [coarobo/panasonic/ai-robot-desktop](https://gitlab.com/coarobo/panasonic/ai-robot-desktop) by making performance adjustments, such as installing the NVIDIA drivers for 3D acceleration.

[![License: BSD 2-Clause](https://img.shields.io/badge/License-BSD_2--Clause-blue)](LICENSE)
[![ROS 2: Foxy](https://img.shields.io/badge/ROS_2-Foxy-22314E?logo=ros&logoColor=white)](https://docs.ros.org/en/foxy/)
[![Ubuntu: 20.04](https://img.shields.io/badge/Ubuntu-20.04-E95420?logo=ubuntu&logoColor=white)](https://releases.ubuntu.com/20.04/)
[![NVIDIA Driver: 450.80.02](https://img.shields.io/badge/NVIDIA_Driver-450.80.02-76B900?logo=nvidia&logoColor=white)](https://docs.nvidia.com/datacenter/tesla/tesla-release-notes-450-80-02/index.html)

This repository was forked from [hotic06/ros2-desktop-nvidia](https://github.com/hotic06/ros2-desktop-nvidia), which provides the base implementation using the original image from the book *｢ROS2とPythonで作って学ぶAIロボット入門｣* (also known as *"AI Robot Book"*) publicly available at [AI-Robot-Book/docker-ros2-desktop-ai-robot-book](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book).
This fork, renamed `ai-robot-cloud`, features minor corrections and enhancements made by [Coarobo GK](https://coarobo.com/).

> [!NOTE]
> This project is privately hosted on GitLab at [coarobo/panasonic/ai-robot-cloud](https://gitlab.com/coarobo/panasonic/ai-robot-cloud) for development and publicly mirrored on GitHub at [coarobo/ai-robot-cloud](https://github.com/coarobo/ai-robot-cloud) for usage.
> Only developers with write access to the repository on GitLab can push new code.

## 📦 Installation Steps

The scripts expect an x86_64 machine with Docker, an NVIDIA GPU, and the home folder `/home/ubuntu`, such as an Ubuntu instance on AWS.
The machine also needs the NVIDIA driver in the version that `docker/Dockerfile` sets, since the image installs this driver without its kernel module.

1. Clone the repository under `/home/ubuntu/catkin_ws/src`, where `run.sh` looks for it:
   ```bash
   mkdir -p /home/ubuntu/catkin_ws/src
   cd /home/ubuntu/catkin_ws/src
   git clone https://github.com/coarobo/ai-robot-cloud.git
   cd ai-robot-cloud
   ```
2. Build the Docker image on the machine that runs it, since the image is not published:
   ```bash
   ./build-docker.sh
   ```
3. Run the Docker container:
   ```bash
   ./run.sh
   ```
4. Open the VNC desktop in a browser at `http://<address of the machine>:6080`, or connect a VNC client to port `5900`.

### Script Settings

- `docker/Dockerfile` sets the version of the NVIDIA driver in `DRIVER_VERSION`.
- `run.sh` finds the folder `user/` through `HOST_WS_DIR`, whose value has to change when the clone stands in another folder.
- `run.sh` passes its arguments on to `docker run`.
- The folder `user/` is mounted at `/home/ubuntu/user` in the container, and holds the files to download from the machine.
- The container runs in the background under the name `ai_robot_cloud`, and has to be removed with `docker rm -f ai_robot_cloud` before `run.sh` can start a new one.

> [!CAUTION]
> Removing the container deletes every file saved in it outside `/home/ubuntu/user`.

## 📚 Original Work

> [!NOTE]
> The content below was retrieved at the time of forking [hotic06/ros2-desktop-nvidia](https://github.com/hotic06/ros2-desktop-nvidia) at commit [`a9d6521`](https://github.com/hotic06/ros2-desktop-nvidia/tree/a9d652191827876fcbb96b662f962ec96d1db9d3).

**Original license:**
- `LICENSE`: [hotic06/ros2-desktop-nvidia/LICENSE](https://github.com/hotic06/ros2-desktop-nvidia/blob/a9d652191827876fcbb96b662f962ec96d1db9d3/LICENSE)

**Original documentation:**
- `README.md`: [hotic06/ros2-desktop-nvidia/README.md](https://github.com/hotic06/ros2-desktop-nvidia/blob/a9d652191827876fcbb96b662f962ec96d1db9d3/README.md)

## 🤝 Contribution Guidelines

- Open a merge request into `dev` on GitLab, since the mirror on GitHub only receives what GitLab pushes.
- `main` is the default branch, and receives the work of `dev`.
- Describe an issue, a merge request, or a milestone with its template in `.gitlab/`.
- Check a change by building the image, running the container, and opening the VNC desktop, since the repository has no automated test.

## ⚖️ Software License

This project is licensed under the BSD 2-Clause License, whose full text is in [`LICENSE`](LICENSE).
