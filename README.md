# ROS 2 Turtlebot3 — Autonomous Navigation with Nav2

Autonomous robot navigation using Turtlebot3 Burger,
Nav2 stack and Gazebo Harmonic on ROS 2 Jazzy.

## Demo
![Navigation Demo](assets/navigation_demo.gif)

## Features
- Autonomous point-to-point navigation
- Real-time obstacle avoidance
- AMCL localization on a known map
- Global and local costmap visualization

## Tech Stack
- ROS 2 Jazzy
- Nav2 (Navigation2)
- Gazebo Harmonic 8.11.0
- Turtlebot3 Burger
- AMCL localization

## How to Run

### 1. Launch Gazebo
```bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### 2. Launch Nav2 + RViz
```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True
```

### 3. Set initial pose in RViz
- Click "2D Pose Estimate" → click robot location on map

### 4. Send navigation goal
- Click "Nav2 Goal" → click anywhere on white space

## Author
Harish Lalam — M.Tech, IIT Kharagpur
Robotics & Autonomous Systems
