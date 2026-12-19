# Autonomous Robot Simulation

![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314E?style=flat-square&logo=ros)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-orange?style=flat-square)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=flat-square&logo=ubuntu)
![OpenCV](https://img.shields.io/badge/OpenCV-Vision-5C3EE8?style=flat-square&logo=opencv)

> Combining waypoint navigation and computer vision
> for autonomous mobile robot simulation.

## About the Project

A differential-drive robot simulation developed using ROS 2
and Gazebo to explore autonomous navigation in a structured
environment.

The robot follows a predefined route, adjusts its heading
using visual feedback from buoy gates, and automatically
captures images of designated objects after completing
the navigation course.

## Core Capabilities

| Module | Implementation |
| :--- | :--- |
| Motion Control | Differential-drive mechanism |
| Localization | Ground truth odometry |
| Path Following | Waypoint-based navigation |
| Visual Guidance | Red and green buoy detection |
| Object Recognition | Yellow and blue object detection |
| Image Acquisition | Automatic capture after gate completion |

## Navigation Approach

The navigation system combines two complementary methods:

- **Waypoint guidance** determines the robot's global route.
- **Visual feedback** provides local heading correction
  when approaching buoy gates.

Image acquisition is enabled after the tenth gate,
allowing the robot to complete its navigation course
before capturing designated objects.

## Quick Start

### Prerequisites

- Ubuntu 24.04 LTS
- ROS 2 Jazzy
- Gazebo Harmonic
- ROS-Gazebo Bridge
- OpenCV and cv_bridge
- Python 3 and PyYAML

### 1. Setup

```bash
git clone https://github.com/shyfa1/autonomous_robot_simulation.git
cd autonomous_robot_simulation

source /opt/ros/jazzy/setup.bash
colcon build --packages-select robot_bringup
source install/setup.bash
```

### 2. Launch Simulation

```bash
ros2 launch robot_bringup spawn_robot.launch.py
```

Available visualization modes:

| Mode | Environment |
| :--- | :--- |
| `gazebo` | Gazebo simulation |
| `full_visualize` | Gazebo + RViz2 |
| `rviz` | RViz2 with headless simulation |

To launch Gazebo and RViz2 simultaneously:

```bash
ros2 launch robot_bringup spawn_robot.launch.py mode:=full_visualize
```

### 3. Start Autonomous Navigation

Open a new terminal:

```bash
cd ~/autonomous_robot_simulation
source /opt/ros/jazzy/setup.bash
source install/setup.bash

python3 src/robot_bringup/scripts/waypoint_follower.py
```

### 4. Monitor Computer Vision

Open another terminal:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run rqt_image_view rqt_image_view
```

Select the desired image topic:

- `/vision/buoy_centering/image`
- `/vision/obstacle_detection/image`

## Simulation Showcase

### Simulation Environment

![Simulation Environment](docs/images/simulation.png)

### Buoy Detection

![Buoy Detection](docs/images/buoy_detection.png)

### Obstacle Detection

![Obstacle Detection](docs/images/obstacle_detection.png)

## Credits

Developed as part of a collaborative robotics project.

Original repository:
[diff_drive_robot_simulation](https://github.com/youngIcom/diff_drive_robot_simulation)
