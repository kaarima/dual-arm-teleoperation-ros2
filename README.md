

<img width="720" height="406" alt="dual_arm_teleop" src="https://github.com/user-attachments/assets/be856de7-4b3c-47a9-a41e-3b357fd0eec4" />

# dual-arm teleoperation, ROS 2

two robot arms copy your hands from a plain webcam. no gloves, no mocap, just questionable posture.

ROS 2 Humble + MediaPipe + MoveIt + RViz. the webcam tracks your hands, and two Panda arms in RViz follow.
made for the Sereact teleoperation challenge.

## how it works

```
webcam
  → MediaPipe finds your hand
  → picks out the wrist, thumb tip, index tip
  → turns that into joint angles
  → publishes JointState
  → robot_state_publisher → TF
  → RViz
```

- left hand → left arm, right hand → right arm
- thumb-index distance → gripper open/close

it maps your hand straight to joint angles, no inverse kinematics. why? one camera, no depth, short deadline.
simple and fast beat fancy and late.

## you need

Ubuntu 22.04, ROS 2 Humble, Python 3.10+, a webcam.

```bash
sudo apt update
sudo apt install -y ros-humble-desktop ros-humble-moveit \
  ros-humble-joint-state-publisher ros-humble-robot-state-publisher

pip install mediapipe opencv-python numpy
```

## build

```bash
cd ~/sereact_ws
source /opt/ros/humble/setup.bash
colcon build
source install/setup.bash
```

## run

two terminals. source both setups in each (yes, both, every time):

```bash
source /opt/ros/humble/setup.bash
source ~/sereact_ws/install/setup.bash
```

```bash
# terminal 1: RViz + MoveIt
ros2 launch dual_arm_moveit_config dual_panda_moveit_rviz.launch.py

# terminal 2: the hand tracking
ros2 run dual_panda_teleop hand_teleop
```

the demo video is `src/demo_video.webm`.

## where stuff is

```
src/
  dual_arm_description/     the two arms
  dual_arm_moveit_config/   MoveIt + RViz
  dual_panda_teleop/        the hand tracking node
```

## not perfect

- no depth
- joint mapping, not real IK
- only a couple of gestures
- no real robot
- smoothing is basic, so it's a bit shaky

## maybe later

- move the hand in space instead of joints (MoveIt Servo, IK). spoiler: i did that in [the other repo](https://github.com/kaarima/Teleoperation_Coding_Challenge_sereact)
- better smoothing and gestures
- a real robot

## links

[MediaPipe](https://github.com/google-ai-edge/mediapipe) · [MoveIt](https://moveit.picknik.ai/) · [ROS 2 Humble](https://docs.ros.org/en/humble/) · [Franka Panda](https://frankaemika.github.io/)

made by Karima
