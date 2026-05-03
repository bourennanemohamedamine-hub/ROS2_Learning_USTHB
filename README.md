# 🛸 PX4 & Gazebo Autonomous Flight Stack
## 📋 Prerequisites
Before running the commands, ensure you have the following installed:
* **Ubuntu 24.04** (Noble Numbat)
* **ROS 2 Jazzy Jalisco**
* **PX4-Autopilot** (SITL setup)
* **Micro-XRCE-DDS-Agent**


This repository documents the core commands to launch a professional drone simulation environment. This setup integrates **PX4 Autopilot** with **Gazebo Sim** through the **MicroXRCE-DDS Agent**.

## 🛠️ Simulation Core Commands





To get the environment up and running, execute the following commands in separate terminals:

### 1️⃣ Step 1: Start the Middleware (MicroXRCE Agent)
This establishes the communication bridge between the PX4 autopilot and ROS 2.
```bash
MicroXRCEAgent udp4 -p 8888
Step 2: Launch the Drone World (PX4 + Gazebo)
cd ~/PX4-Autopilot
make px4_sitl gz_x500
Step 3: Launch Ground Control (QGroundControl)
cd ~/Downloads
./QGroundControl-x86_64.AppImage








https://github.com/user-attachments/assets/ee8c698e-c669-4333-9f68-0834b109935e

