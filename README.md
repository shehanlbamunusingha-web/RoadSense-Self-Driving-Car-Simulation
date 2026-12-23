# 🚗 RoadSense: Self-Driving Car Simulation

![ROS 2](https://img.shields.io/badge/ROS_2-22314E?logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113?logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?logoColor=white)

A rule-based autonomous driving simulation written in Python and NumPy. A small car with Ackermann steering drives a city road with traffic lights, other vehicles, pedestrians and obstacles.

> Simulation only. The driver uses the simulator's pose data and a known road map. It is not intended for real vehicles.

## ✨ Features
- **Sensor fusion:** 3D roof LiDAR, radar-style point clouds, depth camera and an 8-sensor 2D LiDAR ring
- **Perception:** ground filtering, adaptive downsampling, clustering, multi-object tracking
- **Planning:** 11 curved-arc candidates with vehicle footprint checks
- **Behaviour:** traffic lights, pedestrian yielding, junction yielding, time-to-collision and emergency braking
- **Recovery:** reverse-and-rotate state machine

### 🧩 Optional modules
| Module | Description | Controls the car? |
|---|---|---|
| SLAM | 2D mapping with slam_toolbox | No |
| AMCL | Localization on a saved map | No |
| YOLOv8 | Camera object detection | No |
| YOLO stop | Blocks forward motion for a large person or vehicle ahead | Yes |
| Lane detection | White-line detection from the camera | No |
| Kalman filter | Fuses odometry and IMU into `/kf/odom` | No |
| MPC | Sampling-based lane following, replaces the driver | Yes, **no obstacle or light handling** |
| Q-learning | Lane keeping in a simple math model, outside Gazebo | No |

## 🌍 Simulation world
5 other vehicles, 20 pedestrians, static obstacles, junctions, crosswalks and traffic lights. Default cruise speed is 2.8 m/s.

## 📦 Requirements
- Ubuntu with ROS 2 and Gazebo (`ros_gz`)
- Python 3, NumPy
- Per module: `slam_toolbox`, `nav2_amcl`, `nav2_map_server`, `nav2_lifecycle_manager`, `ultralytics`

## 🚀 Quick start
From the project folder:

    bash run.sh            # basic driving
    bash run.sh lane       # or: kalman, slam, yolo, mpc

## 🔧 Manual install and build
Put this folder in `<workspace>/src/self_car`, then from the workspace:

    sudo apt install ros-$ROS_DISTRO-ros-gz ros-$ROS_DISTRO-rviz2 ros-$ROS_DISTRO-tf2-ros
    # optional modules
    sudo apt install ros-$ROS_DISTRO-slam-toolbox ros-$ROS_DISTRO-nav2-amcl \
      ros-$ROS_DISTRO-nav2-map-server ros-$ROS_DISTRO-nav2-lifecycle-manager
    pip install ultralytics "numpy<2"

    colcon build --packages-select self_car
    source install/setup.bash
    ros2 launch self_car sim.launch.py

## 🎛️ Launch options
| Argument | Default | Meaning |
|---|---|---|
| `speed` | 2.8 | Driver cruise speed (m/s) |
| `slam` | false | Mapping |
| `map` | empty | Full path to a saved map `.yaml`, starts AMCL (not with `slam`) |
| `yolo` | false | Detection view |
| `yolo_stop` | false | Safety stop, needs `yolo:=true` |
| `lane` | false | Lane detection |
| `kalman` | false | Kalman filter |
| `mpc` | false | MPC lane follower |

Example:

    ros2 launch self_car sim.launch.py slam:=true yolo:=true

Save a map while SLAM is running, then localize on it:

    ros2 run nav2_map_server map_saver_cli -f ~/track_map
    ros2 launch self_car sim.launch.py map:=$HOME/track_map.yaml

Q-learning demo:

    python3 tools/train_rl.py

## 📡 Main topics
| Topic | Content |
|---|---|
| `/cmd_vel` | Velocity command |
| `/path` | Chosen trajectory |
| `/tracked_objects` | Tracked object markers |
| `/safety_zone` | Surround distance markers |
| `/fused_obstacles` | Fused obstacle cloud |
| `/camera/image_raw` | Front camera |
| `/map` | SLAM or saved map |
| `/yolo/image`, `/lane/image` | Annotated camera views |

## 📁 Project structure
    self_car/
      driver.py        main driving node
      fusion.py        perception, tracking, light colour detection
      planner.py       trajectory planning and safety logic
      road.py          road geometry
      traffic.py       other cars, pedestrians, lights
      extras.py        Kalman, lane, YOLO gate, MPC nodes
      algos.py         Kalman, lane and MPC maths
      yolo_node.py     YOLOv8 detection
      scan_maker.py    3D cloud to 2D scan
      vision_utils.py  image and scan helpers
    launch/  worlds/  rviz/  config/  tools/  run.sh

`tools/make_world.py` regenerates the world from `road.py`.

## 🚧 Limitations and future work
- Depends on simulator pose and a known road map
- Traffic lights use map timing as well as camera colour
- YOLO uses a pretrained model and may miss simple simulated shapes
- Nav2 route navigation is not included

## 📄 License
The package declares MIT. The optional YOLO feature uses Ultralytics, which is AGPL-3.0; review its terms before distributing.
