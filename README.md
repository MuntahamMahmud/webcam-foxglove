# webcam-foxglove
# 🚀 Rover Control System
### Jetson Orin Nano | ROS 2 Humble | Foxglove Studio

This project provides a high-performance teleoperation and video streaming setup for a rover. It is optimized for use with **Ubiquiti Rocket Antennas** and **NVIDIA Jetson** hardware acceleration.

---

## 🛠️ Installation
Run these commands on your **Orin Nano** to install the bridge and video compression tools:

```bash
sudo apt update
sudo apt install ros-humble-foxglove-bridge \
                 ros-humble-foxglove-compressed-video-transport \
                 ros-humble-image-transport-plugins \
                 v4l-utils


##Now start the websocket bridge
source /opt/ros/humble/setup.bash
ros2 launch foxglove_bridge foxglove_bridge_launch.xml

##start camera (NVENC OPTIMIZED)
ros2 run v4l2_camera v4l2_camera_node --ros-args \
-p "image_raw.foxglove.encoder:=h264_nvenc" \
-p "video_device:=/dev/video0"

```
--- 
#In base station laptop

-Open Foxglove Studio.

-Click Open Connection → Select Foxglove WebSocket.

-Enter URL: ws://rover.local:8765

-Recommended panel settings

--Image  to  image_raw/foxglove  to Set transport to compress
```
##performance scrutiny in nano
-sudo tegrastats
check if the nvenc stat is under 15% . if its 0% cpu is doing all the work , which will make the feed laggy
```
