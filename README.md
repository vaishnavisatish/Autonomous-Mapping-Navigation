# Autonomous Mapping and Navigation

A complete autonomy pipeline built in **ROS2 + Gazebo** on a TurtleBot3, covering perception, planning, and control — from mapping an unknown environment to navigating it with obstacle avoidance.

---

## Project Overview

This project implements a full robotics stack validated end-to-end in simulation across three progressive tasks:

- **Task 1 — Autonomous Mapping:** Explore and map an unknown indoor environment using a wall-following algorithm with PID angular correction.
- **Task 2 — Goal-Directed Navigation:** Navigate to a given goal using A\* path planning + PID waypoint following.
- **Task 3 — Dynamic Obstacle Avoidance:** Extend Task 2 with camera-based obstacle detection; stop, verify with LiDAR, and re-plan around dynamic obstacles.

---

## System Architecture

```
LiDAR + IMU
    │
    ▼
SLAM (slam-toolbox) ──► Occupancy Grid Map
    │
    ▼
A* Path Planner ◄──── Goal Pose (RViz / nav goal)
    │
    ▼
Waypoint Follower (PID)
    │
    ▼
/cmd_vel ──► TurtleBot3
    ▲
    │
Camera (HSV masking) ──► Obstacle Detected? ──► Pause + LiDAR check + Re-plan
```

---

## Tasks & Methodology

### Task 1: Autonomous Mapping — Wall Following

The robot autonomously explores an unknown environment by hugging walls and navigating gaps using a reactive algorithm:

```
if regions data available:
    determine safe distance, check for gaps
    if right gap exists:
        start timer → move forward → turn right
    else:
        move forward
        if front distance < safe distance:
            start left turn to avoid obstacle
compute target angle (right or left)
use PID control for angular correction
publish velocity command
```

**Results:** Achieved **96% map coverage** with **<5 cm localization error** in under 4 minutes.

---

### Task 2: A\* Path Planning & Following

Given a start and goal pose, the robot plans and executes a path using A\*:

```
if goal available:
    run A* planner (heap-managed open set) on current + goal pose
    returns list of waypoints
    for each waypoint:
        compute angular error and linear error
        feed errors to PID controller
        increment path index
    if goal reached:
        reset flags, wait for new goal
```

**Results:** Path computation and execution completed in **3–4 seconds** per goal.

---

### Task 3: Navigation with Dynamic Obstacle Avoidance

Extends Task 2 with a camera-in-the-loop obstacle response:

```
while navigating to goal:
    if camera detects dark green/black obstacle:
        set linear velocity = 0
        wait 1 second
        check LiDAR for obstacle in front
        if no obstacle: move forward at 2.0 m/s for 2 seconds
        re-invoke A* planner from new current position
```

**Results:** Robust re-planning around dynamic obstacles with no manual intervention.

---

## Core Features & Performance

| Feature | Detail |
|---|---|
| Mapping coverage | 96% of environment |
| Localization error | < 5 cm |
| Mapping time | < 4 minutes |
| Path execution time | 3–4 seconds |
| Obstacle detection | HSV color masking (OpenCV) + LiDAR verification |
| Control | PID (angular + linear) |
| Path planning | A\* with heap-managed open set |

---

## Tech Stack

![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![Gazebo](https://img.shields.io/badge/Gazebo-Simulator-orange)
![Python](https://img.shields.io/badge/Python-3.10-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-HSV%20Masking-green)
![SLAM](https://img.shields.io/badge/SLAM-slam--toolbox-purple)
![Nav2](https://img.shields.io/badge/Nav2-Navigation-red)

- **Robot:** TurtleBot3 Waffle
- **Simulator:** Gazebo + RViz
- **SLAM:** slam-toolbox
- **Planning:** Custom A\* implementation
- **Control:** PID controllers (angular + linear)
- **Perception:** LiDAR, IMU, Camera (OpenCV HSV masking)

---

## Setup & Installation

### 1. Clone the workspace

```bash
cd ~/ros2    # or whichever directory you want
git clone https://github.com/naslab-projects/sim_ws.git
```

### 2. Build the workspace

```bash
cd sim_ws
colcon build --symlink-install
```

### 3. Set the TurtleBot3 model

```bash
echo "export TURTLEBOT3_MODEL=waffle" >> ~/.bashrc
source ~/.bashrc
```

### 4. Install dependencies

```bash
sudo apt install ros-humble-turtlebot3-teleop
sudo apt install ros-humble-slam-toolbox
sudo apt install ros-humble-navigation2
pip install pynput
```

### 5. Source the workspace (every new terminal)

```bash
cd sim_ws
source install/local_setup.bash
```

---

## Running the Project

Launch Gazebo simulation:
```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

Launch SLAM for mapping (Task 1):
```bash
ros2 launch slam_toolbox online_async_launch.py
```

Run the wall-following mapper:
```bash
ros2 run <your_package> wall_follower
```

Run A\* navigator (Tasks 2 & 3):
```bash
ros2 run <your_package> astar_navigator
```

---

## Course Context

Built as the final project for **ME 597 — Autonomous Systems** at Purdue University.