---
title: "Path-Aware Digital Twin Fuses Infrastructure RF and Robot Sensors"
date: 2026-11-23T07:20:11-08:00
summary: "A live Digital Twin on a Unitree Go2 robot fuses 60-GHz links, Wi-Fi/5G sensing, and LiDAR to stop the robot only for obstacles in its path."
tags: ["rf-sensing", "digital-twin", "robotics", "industrial-iot"]
source_type: research
sources:
  - "https://arxiv.org/abs/2611.27497"
---

[Path-Aware Fusion of Infrastructure RF Sensing and Robot Perception in a Live Robotic Digital Twin](https://arxiv.org/abs/2611.27497), a preprint on arXiv, demonstrates a live robotic Digital Twin that fuses commodity 60-GHz links, joint Wi-Fi/5G sensing, fixed cameras, and robot-borne LiDAR to stop a Unitree Go2 only for on-path obstacles.

The system treats infrastructure and onboard sensors as heterogeneous branches with distinct spatial support and update rates. It timestamps each observation to track freshness and gates stop decisions using the robot's live pose and heading. A commodity 60-GHz link carrying near-gigabit traffic detects human presence through the phase signature of its antenna array. At one site, the link achieved balanced accuracy of 0.98 on unseen sessions and 0.999 from one day to the next. A second site with different link geometry required a site-specific model, dropping to 0.73 accuracy without retraining but reaching 0.98 after retraining. The Digital Twin aggregates these streams and marks stale branches for fail-safe handling.

In testing, every person entering the camera field or the 60-GHz link stopped the robot in 20 of 20 trials. For camera detection, the median time from physical entry to standstill was 1.83 seconds. Detection, Digital Twin update, and networking consumed about 0.15 seconds, confirmation took 0.5 seconds, and the remainder was the robot's braking time. Path-aware gating eliminated all five stops caused by off-path presence that occurred without gating. Stale branches triggered stops in fail-safe mode in six of six cases and were correctly ignored in six of six cases otherwise. Five unattended patrol laps produced no false stops.

The approach matters for industrial deployments where unnecessary robot stops degrade throughput. By distinguishing between presence and path intersection, the system reduces downtime while maintaining safety. The site-specific nature of the 60-GHz model also signals that infrastructure sensing requires calibration per deployment, not plug-and-play operation.
