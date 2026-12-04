# Swing-Direction-Changing Mechanism of a Single-Rod Brachiation 

<br><br>

## Robot

![Robot mechanism](./robot_overView_2.svg)


<br><br>

## Continuous Locomotion Experiment

The robot moved from Bar 1 to Bar 3 via Bar 2. Bars 1 and 2 are arranged in parallel, while Bar 3 is positioned such that its orientation differs from that of Bar 2 by 45 deg.

The experimental procedure was as follows:
(1) Lift the robot while grasping Bar 1 to provide an initial swing amplitude.
(2) Start pendulum excitation and approach Bar 2.
(3) Grasp Bar 2 and release Bar 1 and initiate the swing
direction change.
(4) Continue excitation and approach Bar 3.
(5) Grasp Bar 3 and release Bar 2.

When approaching each bar, the gripper was oriented toward the bar using the pendulum-axis-control mechanism. After the bar was passively grasped, we sent a command from the PC to fully close the gripper. We also sent a command from the PC to release the previously grasped bar. At this point, the pendulum angle data was switched to ensure that the positive angle direction corresponded to the direction of locomotion.
During the direction changing, we reduced the extension and contraction amount to maintain the pendulum amplitude at approximately 60 deg. As described in IV-B, the robot rotated the yaw axis by 5 deg at each turning point of the pendulum trajectory. After completing the direction change, we restored the extension and contraction amount to its original value. 

https://github.com/user-attachments/assets/bcd10e8c-4216-48ca-a32d-8d86dab6360e



