# vins_ws

ROS 2 Humble workspace on Orange Pi 5 Pro (RK3588, ARM64).

## Packages

- `src/VINS-Fusion-ROS2-humble-arm` — VINS-Fusion ported to ROS 2 Humble for ARM,
  with CPU-only build fixes (CUDA code paths disabled when OpenCV/Ceres lack CUDA support)
- `src/realsense-ros` — Intel RealSense ROS 2 driver (clean clone of
  [IntelRealSense/realsense-ros](https://github.com/IntelRealSense/realsense-ros))

## Build

```bash
cd ~/workspace/vins_ws
colcon build --symlink-install
source install/setup.bash
```

Build artifacts (`build/`, `install/`, `log/`) are ignored by git.
