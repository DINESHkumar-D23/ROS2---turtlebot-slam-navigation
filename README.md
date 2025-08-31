# ROS2---turtlebot-slam-navigation
“ROS project using TurtleBot simulation with SLAM in Gazebo and RViz for mapping and navigation.”



# TurtleBot SLAM & Navigation (ROS2 Humble)

This project demonstrates SLAM (Simultaneous Localization and Mapping) and autonomous navigation 
using TurtleBot in Gazebo with RViz for visualization.

## Features
- TurtleBot simulation in Gazebo
- SLAM mapping using slam_toolbox
- Map visualization in RViz
- Navigation with Nav2 stack
- Map saving and reuse

## Tools & Environment
- ROS2 Humble on Ubuntu 22.04 (WSL2)
- Gazebo
- RViz2
- TurtleBot3 packages
- slam_toolbox / nav2

## Project Structure
- `launch/` : Launch files for simulation, SLAM, and navigation
- `maps/`   : Saved maps
- `worlds/` : Gazebo world files
- `rviz/`   : RViz configuration files

This project successfully demonstrates the implementation of SLAM and 
autonomous navigation using a TurtleBot3 in a simulated environment. 
By integrating Gazebo, RViz2, and the Nav2 navigation stack, the robot 
can map unknown environments, save and reuse maps, 
and autonomously navigate to user-defined goals.

The project showcases the practical application of ROS2 for 
autonomous robotics, providing a strong foundation for 
further enhancements such as dynamic obstacle avoidance, 
multi-robot systems, and deployment on a physical TurtleBot. 
Overall, it highlights the seamless workflow from simulation 
to navigation and is a solid reference for learning 
and developing autonomous robotic systems.



https://github.com/user-attachments/assets/a95e656c-ca24-491b-8e2c-cc6c49cfa2e2




