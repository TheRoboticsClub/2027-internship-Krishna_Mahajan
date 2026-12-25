---
layout: post
title: "Week 0: RoboticsAcademy on a MacBook Air M5"
date: 2026-12-25
categories: internship setup
excerpt: "Installing RoboticsAcademy 7.0.0 on my new Mac, and the first three exercises."
---

My internship starts on 8 January, but I wanted to have RoboticsAcademy ready before the first meeting. This post is about the installation and a first look at three exercises.

## My setup

| Part | Details |
|---|---|
| Computer | MacBook Air M5, 16 GB of memory |
| System | macOS 27.3.1 |
| RoboticsAcademy | 7.0.0 (Docker, CPU only) |
| Docker | Engine 29.10.2, 6 CPUs, 10 GB of memory, Docker VMM |

The download is about 9.7 GB, and it takes about 33 GB on the disk.

## What I tested

| Exercise | Ready after | Average speed | Result |
|---|---|---|---|
| Follow Line | about 70 s | about 5% of real time | The car follows the line on the first straight |
| Basic Vacuum Cleaner | about 70 s | about 18% | The robot turns away from a wall and drives on |
| Obstacle Avoidance | about 73 s | about 10% | The car drives, but it did not reach an obstacle yet |

These were short tests of about one minute each. I have not finished a full lap or a full exercise yet.

![Follow Line running on the Mac]({{ site.baseurl }}/assets/img/2026-12-25-follow-line.jpg)

![Basic Vacuum Cleaner after its first turn]({{ site.baseurl }}/assets/img/2026-12-25-vacuum-cleaner.jpg)

![Obstacle Avoidance running on the Mac]({{ site.baseurl }}/assets/img/2026-12-25-obstacle-avoidance.jpg)

## A small speed test

In Follow Line, one number in the code was changed: the speed, from 2.0 to 4.0.

| Speed in the code | Simulator time | Real time | Distance |
|---|---|---|---|
| 2.0 | 0.98 s | 34 s | 1.94 m |
| 4.0 | 0.98 s | 33 s | 3.89 m |

With double the speed, the car went twice as far, and it stayed on the line. The test was only on the straight part, not the curves. One second in the simulator took about half a minute on my Mac. This is slower than in the first table, maybe because a measuring program was also running.

## What I noticed

- **The tools load on this M5.** Other people with an M5 saw a freeze at this step ([RoboticsApplicationManager issue 315](https://github.com/JdeRobot/RoboticsApplicationManager/issues/315)). On my Mac, Docker runs the image with QEMU and not with Rosetta, and the tools loaded in all four clean starts. This may be the reason, but I have not compared the two yet.
- **The second exercise can get stuck.** I ran Follow Line, went back to the home page and opened the vacuum cleaner. It stayed on "Connecting ...". This is already reported in [issue 4209](https://github.com/JdeRobot/RoboticsAcademy/issues/4209), and the fix is planned for the next release. Restarting the container solves it.
- **Reusing a stopped container breaks the 3D view.** This one was my own mistake. The official command starts a new container every time, but I restarted the old one, and an old screen file stopped the viewer from opening.

## Next

- Finish a full lap in Follow Line
- Compare QEMU and Rosetta on the same exercise
- Test more exercises

*I used an AI assistant to help with the test code and this post.*
