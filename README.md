# UAV–UGV Cooperative Multi-Agent System | MAPPO–MPC–CBF

### Intelligent Hierarchical Command-and-Control for Cooperative UAV–UGV Missions with Learning-Based Coordination and MPC-Driven Safety-Critical 6-DOF Flight Control

\<p align="center">
&#x20; \<a href="[https://colab.research.google.com/github/amir-baradaran/UAV-UGV-MAPPO-MPC-CBF/blob/main/Stage8_Integrated_Mission_Clean.ipynb](https://colab.research.google.com/github/amir-baradaran/UAV-UGV-MAPPO-MPC-CBF/blob/main/Stage8_Integrated_Mission_Clean.ipynb)">
&#x20;   \<img src="[https://colab.research.google.com/assets/colab-badge.svg](https://colab.research.google.com/assets/colab-badge.svg)" alt="Open in Google Colab">
&#x20; \</a>
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-blue.svg](https://img.shields.io/badge/Python-3.x-blue.svg)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/Simulation-PyBullet-orange.svg](https://img.shields.io/badge/Simulation-PyBullet-orange.svg)" alt="PyBullet">
&#x20; \<img src="[https://img.shields.io/badge/Control-MAPPO%20%7C%20MPC%20%7C%20CBF-brightgreen.svg](https://img.shields.io/badge/Control-MAPPO%20%7C%20MPC%20%7C%20CBF-brightgreen.svg)" alt="Control">
\</p>

---

## Project Overview

This repository presents a hierarchical multi-agent simulation framework for cooperative missions involving **three Unmanned Aerial Vehicles (UAVs) and one Unmanned Ground Vehicle (UGV)**.

The framework integrates Multi-Agent Proximal Policy Optimization (MAPPO), constrained Model Predictive Control (MPC), Control Barrier Functions (CBF), and High-Order Control Barrier Functions (HOCBF) within a physics-based simulation environment.

The primary objective is to investigate coordinated aerial–ground operations, autonomous mission execution, inter-agent communication, collision avoidance, and safety-critical flight control under nominal and wind-disturbed simulation conditions.

The architecture combines learning-based high-level decision-making with model-based low-level control to support coordinated mission execution while explicitly monitoring physical safety constraints.

## Project Preview

The following animation illustrates the Stage 9 disturbance-injection mission replay, including the 3D simulation environment, UAV–UGV coordination, and the Control Center communication interface.

\<p align="center">
&#x20; \<img src="Stage8_Integrated_Mission_Clean/stage9_control_center_disturbance_replay.gif" alt="Stage 9 - UAV–UGV Disturbance-Injection Mission Replay" width="100%">
\</p>

\<p align="center">
&#x20; \<b>Stage 9: Wind-Disturbed Cooperative Mission Replay\</b>\<br>
&#x20; \<sub>3D environment, multi-agent coordination, and Control Center communication HUD\</sub>
\</p>

---

## System Architecture

The framework follows a hierarchical control architecture consisting of mission coordination, multi-agent decision-making, safety supervision, and physical execution layers.

### 1. Mission Coordination Layer

A centralized Control Center supervises mission progression, processes agent communications, coordinates task assignments, and manages mission-level operational decisions.

### 2. Multi-Agent Learning Layer

The MAPPO-based coordination framework provides learning-based decision-making for the aerial and ground agents.

- A shared UAV actor processes individual UAV observations and generates agent-specific actions.
- An independent UGV actor generates ground-robot control commands.
- A centralized critic supports policy training.

### 3. Safety Supervision Layer

Safety-critical UAV motion is supervised through complementary mechanisms:

- **CBF:** Filters reference velocities to maintain inter-UAV separation constraints.
- **HOCBF:** Supervises acceleration-level commands to enforce safety conditions.
- **Hard separation constraint:** A 2.0 m minimum horizontal center-to-center separation.
- **Preferred safety buffer:** A 2.7 m design distance used by the CBF supervisor.

These are simulation design constraints and do not constitute real-world flight certification.

### 4. Low-Level Flight Control Layer

The UAV physical control pipeline integrates:

- Constrained linear MPC for translational control.
- Quaternion-based PID attitude control.
- Bounded four-rotor allocation.
- Six-degree-of-freedom quadrotor dynamics.
- Fourth-order Runge–Kutta (RK4) numerical integration.

### 5. Ground Vehicle Layer

The UGV operates through an independent learning-based policy while retaining validated road-route geometry and road-surface constraints.

## High-Level Architecture

```mermaid
flowchart TB
    A["Central Control Center<br/>Mission Supervisor"]
    B["MAPPO Coordination Layer"]
    C["UAV Shared Actor"]
    D["Independent UGV Actor"]
    E["CBF / HOCBF<br/>Safety Supervisor"]
    F["Linear MPC"]
    G["Quaternion PID<br/>Attitude Control"]
    H["Four-Rotor Allocation"]
    I["6-DOF Quadrotor Dynamics<br/>RK4 Integration"]
    J["UGV Route Planner<br/>Road Constraints"]
    K["PyBullet Simulation Environment"]

    A --> B
    B --> C
    B --> D
    C --> E
    E --> F
    F --> G
    G --> H
    H --> I
    D --> J
    I --> K
    J --> K
    K --> A
```

## Main Capabilities

| Component                   | Description                                        |
| --------------------------- | -------------------------------------------------- |
| Multi-agent configuration   | Three UAVs and one UGV                             |
| Cooperative decision-making | MAPPO-based multi-agent policies                   |
| Mission supervision         | Centralized Control Center and communication logic |
| UAV collision avoidance     | CBF and HOCBF safety supervision                   |
| Translational control       | Constrained linear MPC                             |
| Attitude stabilization      | Quaternion-based PID                               |
| Physical modeling           | Six-degree-of-freedom quadrotor dynamics           |
| Numerical integration       | Fourth-order Runge–Kutta                           |
| Ground navigation           | Road-constrained UGV route planning                |
| Simulation environment      | PyBullet-based 3D environment                      |
| Disturbance evaluation      | Wind and gust disturbance injection                |
| Visualization               | 3D mission replay and communication HUD            |

## Mission Execution Workflow

The integrated simulation supports a hierarchical operational sequence:

1. **Environment initialization:** Construction of the simulation world, road network, aerial routes, agents, and mission targets.
2. **Mission authorization:** Initialization of the Control Center and mission-level execution logic.
3. **Cooperative aerial patrol:** Deployment of three UAVs along parallel patrol routes.
4. **Target detection:** Autonomous detection and communication of mission-relevant events.
5. **Coordinated dispatch:** Assignment of UAV and UGV tasks through the central supervisory architecture.
6. **Ground inspection:** Navigation of the UGV through validated road routes for ground-level assessment.
7. **Mission resolution:** Processing of inspection outcomes and coordination of subsequent operational actions.
8. **Safety-supervised execution:** Continuous monitoring of UAV separation and physical control constraints.
9. **Disturbance-injection evaluation:** Replay of the mission under prescribed wind-disturbance scenarios.

## Wind Disturbance Evaluation

Stage 9 extends the integrated mission framework with wind-disturbance injection and gust scenarios.

The disturbance-evaluation workflow includes:

- Controlled disturbance injection into UAV motion.
- Seeded mission execution for repeatable replay conditions.
- Multi-agent mission coordination under disturbed conditions.
- Safety and inter-agent separation monitoring.
- Recorded simulation trajectories and mission events.
- Control Center communication visualization.

The repository includes a rendered Stage 9 mission replay as its primary visual demonstration.

The disturbance experiments are simulation-based and should not be interpreted as physical flight-test results.

## Repository Structure

```text
UAV-UGV-MAPPO-MPC-CBF/
│
├── Stage8_Integrated_Mission_Clean.ipynb
│
├── Stage8_Integrated_Mission_Clean/
│   ├── Simulation outputs
│   ├── Visualization artifacts
│   ├── Mission logs and recorded results
│   ├── Generated figures and animations
│   └── stage9_control_center_disturbance_replay.gif
│
└── README.md
```

The main Jupyter notebook contains the implementation of the simulation framework. The accompanying output directory stores generated artifacts and visual results from the executed simulation stages.

## Getting Started

### Run in Google Colab

The recommended way to execute the project is through Google Colab.

\<p align="center">   \<a href="[https://colab.research.google.com/github/amir-baradaran/UAV-UGV-MAPPO-MPC-CBF/blob/main/Stage8_Integrated_Mission_Clean.ipynb](https://colab.research.google.com/github/amir-baradaran/UAV-UGV-MAPPO-MPC-CBF/blob/main/Stage8_Integrated_Mission_Clean.ipynb)">     \<img src="[https://colab.research.google.com/assets/colab-badge.svg](https://colab.research.google.com/assets/colab-badge.svg)" alt="Open in Google Colab">   \</a> \</p>

1. Open the main notebook using the Google Colab link.
2. Select an appropriate runtime environment.
3. Execute the notebook cells sequentially, starting from the initialization cells.
4. Allow the required simulation, model execution, and evaluation stages to complete.
5. Review the generated mission reports, trajectories, visualizations, and animation outputs.

The notebook includes environment setup instructions and dependency installation cells.

### Main Software Dependencies

The implementation uses the following Python libraries and tools:

- NumPy
- PyBullet
- PyTorch
- SciPy
- Matplotlib
- Pillow
- IPython / Jupyter

Google Colab is recommended because it provides a convenient environment for notebook execution and learning-based experiments.

## Reproducibility and Evaluation

The framework incorporates configurable mission parameters, random seeds, recorded simulation states, and disturbance scenarios to support repeatable computational experiments.

Evaluation and monitoring include:

- Mission completion status and operational state transitions.
- UAV trajectory and position monitoring.
- Minimum inter-UAV separation.
- Safety constraint violations.
- MPC solver status and control behavior.
- UGV route and road-surface compliance.
- Communication events and mission chronology.
- Disturbance-injection replay consistency.

Quantitative outcomes should be interpreted using the corresponding saved simulation reports and recorded evaluation results.

## Scope and Limitations

This repository is a research-oriented simulation framework.

All reported behaviors and generated animations originate from computational simulation. They do not establish real-world UAV or UGV flight performance, hardware reliability, airworthiness, or safety certification.

Physical deployment would require additional hardware integration, sensor validation, communication testing, and controlled real-world experiments.

## Repository

**Project:** UAV-UGV-MAPPO-MPC-CBF
**Maintainer:** Amir Hossein Baradaran

- [Main Jupyter Notebook](Stage8_Integrated_Mission_Clean.ipynb)
- [Simulation Outputs](Stage8_Integrated_Mission_Clean/)
- [Stage 9 Disturbance-Injection Animation](Stage8_Integrated_Mission_Clean/stage9_control_center_disturbance_replay.gif)

---

\<p align="center">   \<b>Cooperative Intelligence · Hierarchical Control · Safety-Critical Autonomy\</b> \</p>

\<p align="center">   \<sub>Research project on learning-based UAV–UGV coordination and model-based safety-critical control.\</sub> \</p>
