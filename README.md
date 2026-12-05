<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:36bcf7&height=180&section=header&text=Hi,%20I'm%20Shamita%20%F0%9F%91%8B&fontColor=ffffff&fontSize=42&fontAlignY=38&desc=Robotics%20%26%20Automation%20Engineer&descAlignY=58&descSize=18" alt="Hi, I'm Shamita"/>

<p align="center">
  M.Sc. student at TU Dortmund · Dortmund, Germany
</p>

<p align="center">
  <a href="https://svish1.github.io"><img src="https://img.shields.io/badge/Portfolio-36bcf7?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/shamita-nalamutt/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:shamitanalamutt01@gmail.com"><img src="https://img.shields.io/badge/Email-7ee0c3?style=for-the-badge&logo=gmail&logoColor=black" alt="Email"/></a>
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
<img src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white"/>
<img src="https://img.shields.io/badge/MoveIt_2-1f6feb?style=flat-square"/>
<img src="https://img.shields.io/badge/Nav2-2ea043?style=flat-square"/>
<img src="https://img.shields.io/badge/Gazebo-f58113?style=flat-square"/>
<img src="https://img.shields.io/badge/MuJoCo-8250df?style=flat-square"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>

**Programming**<br>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/RTOS-555555?style=flat-square"/>

**ML**<br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>

**Automation**<br>
<img src="https://img.shields.io/badge/Siemens_TIA_Portal-009999?style=flat-square&logo=siemens&logoColor=white"/>
<img src="https://img.shields.io/badge/PLC-0b7285?style=flat-square"/>
<img src="https://img.shields.io/badge/SolidWorks-d1001f?style=flat-square"/>

**Tools**<br>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:36bcf7,100:0d1117&height=100&section=footer"/>
