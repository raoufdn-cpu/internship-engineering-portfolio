[README (1).md](https://github.com/user-attachments/files/36428356/README.1.md)
# Internship Engineering Portfolio

**Abderraouf Nettour | Electrical & Electronics Engineering**

This repository documents selected engineering projects from my R&D internship, with a focus on electronic hardware design, embedded systems, 4-layer PCB development, and autonomous robotics.

## PCB Design Portfolio

I worked on six PCB design variants in KiCad, ranging from a dedicated RF communication board to increasingly integrated flight controller units (FCUs). The work included schematic development, component selection, PCB layout, electrical and design rule checks (ERC/DRC), design revisions, and preparation of manufacturing documentation.

| Project | Overview |
| --- | --- |
| **RF Communication PCB** | Dedicated wireless communication board, with attention to RF circuit design, power regulation, and component placement. |
| **FCU 1-in-1** | Flight controller board focused on microcontroller and sensor integration, PWM interfaces, and a practical PCB layout. |
| **FCU 1-in-1 Compact** | Compact revision of the controller board, reorganized to reduce board area while retaining its intended functionality. |
| **FCU 2-in-1** | An integrated controller and power-stage design, extending the previous architecture with additional electronics on the same PCB. |
| **FCU 3-in-1 R1A** | A more integrated hardware design combining control, power electronics, and wireless communication functions. |
| **FCU 3-in-1 R1B** | A revision of the 3-in-1 design, with updated component placement and an IMU location closer to the board's geometric center. |

## Autonomous UAV Obstacle Avoidance — ROS 2 & Gazebo

**Project:** `tfluna_guided_nav` | **Source:** [tfluna_guided_nav_.zip](tfluna_guided_nav_.zip)

A C++17 ROS 2 navigation package developed for ArduCopter software-in-the-loop (SITL) and Gazebo simulation. The goal is to guide a simulated UAV toward a selected destination while responding to obstacles using a single forward-facing, TF-Luna-style simulated rangefinder.

### What I developed

- A ROS 2 navigation node integrated with MAVROS for simulated vehicle telemetry and navigation commands.
- A local navigation and obstacle-avoidance core that interprets range observations, performs active environmental scanning, and evaluates a route toward the goal.
- Mission state management, range and telemetry freshness checks, and stop/replanning behavior when measurements become unavailable or a viable route cannot be found.
- A Gazebo LiDAR model fragment, ROS–Gazebo bridge configuration, navigation parameters, status reporting, and visualization markers.
- A ROS-independent C++ test suite covering open routes, obstacles, delayed sensor data, and unavailable paths.

### Technologies

`C++17` · `ROS 2` · `Gazebo` · `ArduCopter SITL` · `MAVROS` · `LiDAR` · `ament_cmake`

### Source package

| File / directory | Purpose |
| --- | --- |
| `src/nav_node.cpp` | ROS 2 navigation and MAVROS integration |
| `include/tfluna_guided_nav/core.hpp` | Navigation core and obstacle-avoidance logic |
| `gazebo/` | Simulated rangefinder model fragment |
| `config/` | Navigation and ROS–Gazebo bridge configuration |
| `test/core_test.cpp` | Standalone regression tests |
| `docs/` | Design documentation and recorded test results |

### Testing & results

The standalone C++ core regression suite was rebuilt and executed successfully during portfolio preparation.

| Test case | Outcome |
| --- | :---: |
| Open-route and obstacle-detour scenarios | Goal reached |
| Sparse sensor measurements / heading transitions | Navigation proceeds or reaches goal |
| Loss of valid range measurements | Mission aborted as expected |
| Enclosed environment without a viable route | Blocked as expected |

**56,192 assertions passed**, including repeated checks within scenarios rather than independent test cases.

> Validation scope: the latest source was checked with a simplified simulation test harness. Full ROS 2/Gazebo SITL execution of this revision and physical flight validation have not been independently verified. The simulated rangefinder is a geometric approximation, not a calibrated physical TF-Luna sensor. The demonstration video will be added separately.

## Technical Skills

- **Hardware:** KiCad, 4-layer PCB design, schematic capture, component selection, ERC/DRC, BOM and manufacturing documentation.
- **Embedded systems:** STM32, IMU integration, PWM interfaces, power regulation, and RF communication.
- **Robotics & control:** ROS 2, C++17, Gazebo, MAVROS, ArduCopter SITL, LiDAR data processing, autonomous navigation, and regression testing.
- **Engineering workflow:** design iteration, technical documentation, hardware/software integration, and systematic problem-solving.

## Project Scope

This portfolio highlights design and simulation work performed during my engineering training. It does not claim physical PCB fabrication, hardware qualification, or real-world validation of simulated behaviors unless explicitly documented. Only materials cleared for public sharing are intended to be published here.
