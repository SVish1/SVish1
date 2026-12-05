<img width="100%" src="banner-green.svg" alt="Hi, I'm Shamita - Robotics & Automation Engineer"/>

<p align="center">
  <a href="https://svish1.github.io"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=githubpages&logoColor=39d353&labelColor=000000" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/shamita-nalamutt/"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=39d353&labelColor=000000" alt="LinkedIn"/></a>
  <a href="mailto:shamitanalamutt01@gmail.com"><img src="https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=39d353&labelColor=000000" alt="Email"/></a>
</p>

---

I'm doing my master's in Robotics & Automation at TU Dortmund (B.Tech in Mechatronics before that). Before my master's I worked as a software engineer at a CNC controls company, writing C++ firmware and test frameworks for industrial machines. That's where I learned that software for real hardware has to be tested properly, and most of my projects now are built around that: I set up a benchmark, run it many times, and write down what actually happened.

**Looking for:** Werkstudent positions, a Master's thesis in industry, and full-time roles in robotics and automation. English (C1), German (B2).

## Results at a glance

| Project | Robot / system | Result |
|---|---|---|
| [Behavior cloning](https://github.com/SVish1/bc-manipulation) | Franka Panda arm, MuJoCo | **67%** pick success with noise-injected demos vs **48%** with clean ones |
| [Camera-only AEB](https://github.com/SVish1/carla-yolo-aeb) | Car, single front camera | Collision avoided in **96–100%** of Euro NCAP-style runs, **0 false activations in 80 runs** |
| [AMR warehouse fleet](https://github.com/SVish1/amr-warehouse-sim) | AMRs carrying KLT bins | **29 AMRs** needed for 800 picks/h, station placement changes throughput by **~25%** |
| [Fault-tolerant pick-and-place](https://github.com/SVish1/ros2-manipulation-pipeline) | Franka Panda + RGB-D, MoveIt 2 | 12-step pipeline with automatic recovery, 45 unit tests |
| [LLM arm agent](https://github.com/SVish1/llm-arm-agent) | Franka Panda, MuJoCo + MoveIt 2 | 15-task benchmark, scripted baseline solves 15/15 (LLM runs in progress) |
| [TurtleBot3 Nav2 benchmark](https://github.com/SVish1/tb3-nav-benchmark) | Real TurtleBot3 Burger + Gazebo | Running now: 240 sim runs + 40 real-robot runs |

## Projects

<table>
<tr>
<td width="45%"><img src="https://raw.githubusercontent.com/SVish1/bc-manipulation/HEAD/videos/compare_seed1007.gif" alt="Clean-demo policy pushes the cube away, noise-trained policy picks it up"></td>
<td>

### [Teaching a robot arm to pick up a cube from demonstrations](https://github.com/SVish1/bc-manipulation)
`Franka Panda` `MuJoCo` `PyTorch` `imitation learning`

I built the environment, a scripted expert and a behavior cloning pipeline. Trained on clean demos the policy picks up the cube 48% of the time. Adding noise to the executed actions while recording (like [DART, Laskey et al. 2017](https://arxiv.org/abs/1703.09327)) gets it to **67%**, better than the expert itself (59%). Then I went through the failures to see *why* each one failed.

</td>
</tr>
<tr>
<td width="45%"><img src="https://raw.githubusercontent.com/SVish1/carla-yolo-aeb/HEAD/docs/img/dashcam_demo.gif" alt="YOLO detections on a dashcam video"></td>
<td>

### [Camera-only emergency braking](https://github.com/SVish1/carla-yolo-aeb)
`YOLOv8` `Kalman filter` `Python` `CI`

One front camera → YOLO → monocular distance → Kalman tracking → TTC state machine (warning, partial brake, full brake). I wrote [Euro NCAP](https://www.euroncap.com/en/for-engineers/protocols/safety-assist/)-style scenarios and run 3,000 randomised tests in ~30 s on every push. Collisions avoided in **96–100%** of runs, with **0 false activations** in 80. I also tested it on my webcam and on dashcam footage.

</td>
</tr>
<tr>
<td width="45%"><img src="https://raw.githubusercontent.com/SVish1/amr-warehouse-sim/HEAD/docs/demo.gif" alt="20 AMRs moving bins between racks and two picking stations"></td>
<td>

### [How many warehouse robots does a pick rate need?](https://github.com/SVish1/amr-warehouse-sim)
`ROS 2` `discrete-event simulation` `intralogistics`

An AMR fleet moving KLT bins between racks and goods-to-person stations, running as ROS 2 nodes and as a fast batch engine. Answer: **29 AMRs** for 800 picks/h at 85% availability. A second station only adds 35–55% capacity because traffic becomes the bottleneck, and where the stations sit is worth about 25%.

</td>
</tr>
<tr>
<td width="45%"><img src="https://raw.githubusercontent.com/SVish1/ros2-manipulation-pipeline/HEAD/docs/media/pick_and_place.gif" alt="Panda arm doing pick-and-place in RViz"></td>
<td>

### [Pick-and-place that recovers when a step fails](https://github.com/SVish1/ros2-manipulation-pipeline)
`ROS 2 Humble` `MoveIt 2` `OpenCV` `Docker`

Finds the object with an RGB-D camera, plans with MoveIt 2, watches every motion with timeouts, and retries or falls back to another planner when a step fails. My first recording showed the gripper going through the table while every step reported success, because the goals were set on the wrist flange instead of the fingertips.

</td>
</tr>
<tr>
<td width="45%"><img src="https://raw.githubusercontent.com/SVish1/llm-arm-agent/HEAD/docs/demo_tower.gif" alt="Panda arm building a three-cube tower"></td>
<td>

### [Controlling a robot arm with text commands](https://github.com/SVish1/llm-arm-agent)
`LLM tool use` `MoveIt 2` `MuJoCo`

Commands like *"build a tower on the left pad: blue, then green, then red"* become collision-aware MoveIt motions. Comes with a 15-task benchmark that logs success, latency and whether the agent's own "I succeeded" matches the simulator.

</td>
</tr>
</table>

**In progress:** [TurtleBot3 Nav2 benchmark](https://github.com/SVish1/tb3-nav-benchmark). Do Nav2 controller rankings (DWB, Regulated Pure Pursuit, MPPI) change with the planner and with odometry quality, and do sim results hold on a real TurtleBot3?

## Tools I use

**Robotics**<br>
<img src="https://img.shields.io/badge/ROS_2-000000?style=flat-square&logo=ros&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/MoveIt_2-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/Nav2-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/Gazebo-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/MuJoCo-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/OpenCV-000000?style=flat-square&logo=opencv&logoColor=39d353&labelColor=000000"/>

**Programming**<br>
<img src="https://img.shields.io/badge/C++-000000?style=flat-square&logo=cplusplus&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/Python-000000?style=flat-square&logo=python&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/Bash-000000?style=flat-square&logo=gnubash&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/RTOS-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>

**ML**<br>
<img src="https://img.shields.io/badge/PyTorch-000000?style=flat-square&logo=pytorch&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/NumPy-000000?style=flat-square&logo=numpy&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/pandas-000000?style=flat-square&logo=pandas&logoColor=39d353&labelColor=000000"/>

**Automation**<br>
<img src="https://img.shields.io/badge/Siemens_TIA_Portal-000000?style=flat-square&logo=siemens&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/PLC-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/SolidWorks-000000?style=flat-square&logoColor=39d353&labelColor=000000"/>

**Tools**<br>
<img src="https://img.shields.io/badge/Linux-000000?style=flat-square&logo=linux&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/Git-000000?style=flat-square&logo=git&logoColor=39d353&labelColor=000000"/>
<img src="https://img.shields.io/badge/GitHub_Actions-000000?style=flat-square&logo=githubactions&logoColor=39d353&labelColor=000000"/>
