---
layout: record
permalink: /projects/
title: Research projects
description: Field deployments, flight experiments, and robot learning at Carnegie Mellon.
nav: true
nav_order: 3
---

<nav class="project-nav" aria-label="Research topics"><a href="#triage">Field triage</a><a href="#drone-soccer">Drone soccer</a><a href="#depth">Metric depth</a><a href="#exploration">Flight policies</a><a href="#grasping">Grasping</a><a href="#experiments">More experiments</a></nav>

## Seeing the same casualty from different robots
{: #triage}

*DARPA Triage Challenge · Team Chiron · November 2025–present*

A camera on an aircraft and one on a ground robot can record the same person minutes apart and from very different angles. For Team Chiron, I built a shared database that ties each observation to the robot’s pose, capture time, and casualty identity. The fleet could revisit a person and recover the visual evidence behind earlier assessments.

I also worked on the vision-language model that interpreted those observations. I designed a training reward that compared the model’s predicted image locations and time spans with evidence marked by medics. We deployed the model in day and night human–machine teaming lanes at the DARPA finals, where responders and robots assessed simulated casualties.

To build the training corpus, I organized 28 TB of field recordings from roughly 3,000 aerial and ground robot runs. I linked repeated sightings into one video per casualty so we could trace a visual cue across viewpoints. At the finals, the team’s model scored 91.4% on severe hemorrhage assessment and 93.0% on anatomical trauma assessment across 44 observed simulated casualties.

[Team Chiron](https://teamchiron.ai/) · [DARPA Triage Challenge](https://www.darpa.mil/research/challenges/darpa-triage-challenge)

## Steering a ball with rotor downwash
{: #drone-soccer}

*Drone Soccer · AirLab · May 2026–present*

Could a quadrotor move a ball using only the air beneath its propellers? I modeled how downwash spreads as it meets the ground and helped develop the geometric flight controller used in simulation. Our team trained a reinforcement learning policy with that model and transferred it to a Starling 2 Max. On hardware, the drone reached the goal in three of four geofenced trials and exchanged ten consecutive passes with a person.

[Workshop paper and authors]({{ '/publications/' | relative_url }})

## Estimating distance from a moving camera
{: #depth}

*Agile UAV Autonomy · AirLab · May–September 2026*

A monocular depth model can tell a drone which surfaces are nearer, but obstacle avoidance needs distances in meters. I combined visual-inertial landmarks with short-range time-of-flight measurements to give the depth map a metric scale. I compared several calibration curves on the Starling 2’s onboard computer. A monotonic spline recovered metric depth indoors. Outdoors, blooming in the time-of-flight sensor limited the method’s reliability.

[Depth estimation code](https://github.com/dineshvarunshankar/mono_depth_rescaler)

## Learning to fly through a building entrance
{: #exploration}

*Indoor UAV exploration · AirLab · May 2026–present*

Approaching an opening changes the starting conditions for flying through it. I trained a recurrent obstacle-avoidance policy in Isaac Lab and flight-tested it on a 300 g Starling 2. My current work connects the approach and entry policies by training entry from positions the approach policy actually reaches.

[Exploration code](https://github.com/dineshvarunshankar/uav_indoor_exploration)

## Predicting grasps from point clouds
{: #grasping}

*Contact-GraspTransformer · CMU Introduction to Deep Learning · Spring 2026*

Our team studied whether a transformer could find better parallel-jaw grasps by considering more of an object’s shape. We compared Point Transformer v3 with PointNet++ while keeping the grasp head and loss functions fixed. On 30 unseen objects, the transformer reduced symmetry-aware grasp-pose loss by 22% and cut inference time from 114 to 67 milliseconds. The project received the course’s Best Project Award.

[Team repository](https://github.com/devanshroyal-7/Contact-GraspTransformer)

## More experiments
{: #experiments}

### Localizing a wheeled robot with light

I used a sliding-window Fourier transform to identify flashing LED beacons in monocular video, then fused their bearings with wheel encoders and a gyroscope. Across four physical trajectories, the visual updates reduced mean endpoint error by 53.8% against the encoder–gyroscope baseline. [Localization code](https://github.com/dineshvarunshankar/robot-localization-vlp)

### Learning contact dynamics on a humanoid

I compared one-step and multi-step dynamics models for the Unitree G1. On a held-out trajectory, a recurrent model retained more accurate predictions beyond 100 steps and inferred contact forces from proprioception. A policy trained on its imagined rollouts corrected heading in simulation, but velocity tracking remained an open problem.

### Imitating human motion

I benchmarked PPO, SAC, and TD-MPC2 against the same human walking reference in simulation. PPO tracked the gait most consistently. With the same training budget, a stabilized SAC variant raised mean evaluation return from 13.3 to 30.0. [Motion imitation code](https://github.com/dineshvarunshankar/LocoMimic)

### Locating spoken targets with one camera

I combined open-vocabulary detection and metric depth to estimate the distance to an object named aloud. Optical-flow experiments exposed an ambiguity when the camera moved directly toward the object, so I used tracked range measurements to estimate closing speed.
