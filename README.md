# Nonlinear and Adaptive Robot Control

**MATLAB · Nonlinear Control · Mobile Manipulation · Backstepping · Adaptive Control · LQR**

An academic engineering project investigating kinematic, dynamic and adaptive control of a nonholonomic mobile manipulator, together with a separate trajectory-tracking study for a kinematic bicycle vehicle.

## Project overview

The mobile manipulator combines a unicycle-type mobile base with a planar three-revolute-joint (3R) arm. Coordinating the motion of the base and arm allows the end effector to reach poses and follow spatial trajectories while respecting the nonholonomic constraint of the base.

The work progresses from velocity-level control to force- and torque-level control, including online estimation of uncertain dynamic parameters. A second case study applies dynamic feedback linearization and LQR to a rear-wheel-driven vehicle with front steering.

## Simulation videos

Eight MATLAB simulation recordings illustrate the controllers and vehicle-tracking scenarios. Select a preview or a video link to open the corresponding MP4 in GitHub; if playback is unavailable, download the file. All recordings are numerical simulations, not physical robot experiments.

| Adaptive mobile manipulation | Dynamic trajectory tracking | Bicycle trajectory tracking |
| :---: | :---: | :---: |
| [![Adaptive control preview](images/adaptive-control-preview.png)](videos/adaptive-control.mp4) | [![Dynamic tracking preview](images/dynamic-tracking-preview.png)](videos/dynamic-trajectory-tracking.mp4) | [![Bicycle tracking preview](images/bicycle-tracking-preview.png)](videos/bicycle-lissajous-tracking.mp4) |

| Demonstration | Description | Video |
| --- | --- | --- |
| Kinematic posture regulation | End-effector regulation to a desired posture. | [MP4 · 15 s](videos/kinematic-posture-regulation.mp4) |
| Kinematic path following | End-effector motion along a geometric path. | [MP4 · 20 s](videos/kinematic-path-following.mp4) |
| Dynamic path following | Geometric path following with backstepping control. | [MP4 · 30 s](videos/dynamic-path-following.mp4) |
| Dynamic trajectory tracking | Tracking a time-dependent reference with backstepping. | [MP4 · 30 s](videos/dynamic-trajectory-tracking.mp4) |
| Adaptive control | Mobile-manipulator motion under adaptive backstepping with uncertain dynamic parameters. | [MP4 · 30 s](videos/adaptive-control.mp4) |
| Bicycle: circular reference | Dynamic feedback linearization and LQR tracking of a circular reference. | [MP4 · 50 s](videos/bicycle-circular-tracking.mp4) |
| Bicycle: elliptical reference | Vehicle tracking of an elliptical reference. | [MP4 · 50 s](videos/bicycle-elliptical-tracking.mp4) |
| Bicycle: Lissajous reference | Vehicle tracking of a Lissajous reference. | [MP4 · 50 s](videos/bicycle-lissajous-tracking.mp4) |

The previews are frames extracted from the corresponding simulations. The adaptive-control recording was re-encoded for a smaller file size; the other recordings retain their original video data. The adaptive animation illustrates motion, while the parameter estimation results are summarized separately below.

## Methodology

### 1. Kinematic modeling and control

- Derived forward kinematics and the task-space Jacobian for the combined base and manipulator.
- Expressed admissible generalized velocities using a null-space basis of the nonholonomic constraint.
- Designed controllers for end-effector posture regulation, time-dependent trajectory tracking and geometric path following at a prescribed speed.
- Used a damped Jacobian pseudoinverse with damping based on the smallest singular value to mitigate numerical difficulties near singular configurations.

### 2. Dynamic modeling and backstepping

- Derived a constrained dynamic model from kinetic and potential energy, including mass, Coriolis and gravity terms.
- Projected the dynamics onto admissible quasi-velocities to eliminate the constraint reaction forces.
- Designed Lyapunov-based backstepping controllers to track reference quasi-velocities through generalized force and torque inputs.
- Evaluated trajectory tracking and path following in numerical simulations.

### 3. Adaptive control and parameter identification

- Formulated the dynamics in a linear-in-parameters representation using a regressor.
- Developed adaptive backstepping with online estimation of three link masses, the base mass and the base yaw moment of inertia.
- Investigated local observability using an augmented state and Lie derivatives. The project reports full rank of the first extended observability matrix for its model.
- Analyzed the eigenvalues and eigenvectors of a finite-window regressor Gramian to identify weakly excited parameter directions.
- Redesigned the reference trajectory to increase excitation of the mobile base.

### 4. Bicycle-model trajectory tracking

- Applied dynamic extension and input-output feedback linearization to the kinematic bicycle model.
- Obtained two decoupled third-order integrator chains for planar position in the nonsingular region.
- Selected feedback gains through LQR and evaluated circular, elliptical and Lissajous reference trajectories.

## Control architecture

Conceptual overview of the mobile-manipulator control architecture (dynamic/adaptive case):

```mermaid
flowchart TD
    R[Task-space reference] --> K[Kinematic controller]
    K --> V[Reference quasi-velocities]
    V --> D[Backstepping controller]
    D --> P[Constrained mobile-manipulator dynamics]
    P --> S[Configuration and quasi-velocities]
    S --> K
    S --> D
    S --> A[Online parameter adaptation]
    V --> A
    A --> D
```

The adaptation block is active in the adaptive-control case.

## Simulation results

### Kinematic and dynamic control

The documented simulations show successful posture regulation, trajectory tracking and geometric path following. The monitored smallest Jacobian singular value remained positive in the reported kinematic test cases. The dynamic-control simulations show convergence of the quasi-velocities towards their references.

### Adaptive control

The initial parameter estimates were perturbed within a 20% range. The original trajectory produced a full-rank finite-window regressor Gramian, with a reported smallest eigenvalue of 0.0102 and condition number of approximately 170,000. The weakest excitation direction was predominantly associated with the base yaw inertia.

To improve excitation, the planar reference amplitude was increased by 20% and its fundamental frequency by 50%. The reported final relative estimation errors were:

| Parameter | Original trajectory | Modified trajectory |
| --- | ---: | ---: |
| Link 1 mass | 1.37% | 1.86% |
| Link 2 mass | 2.25% | 2.87% |
| Link 3 mass | 1.27% | 1.82% |
| Base mass | 3.45% | 2.98% |
| Base yaw inertia | 11.54% | 7.83% |

![Final parameter estimation errors for the two reference trajectories](images/parameter-estimation-comparison.png)

The relative reduction in base yaw inertia estimation error is approximately **32.1%** (3.71 percentage points). The base mass estimate also improved, whereas the link mass estimates became slightly less accurate. This illustrates the trade-off involved in designing reference trajectories for parameter excitation.

### Bicycle model

The project evaluates the feedback-linearized controller on three different planar references: circular, elliptical and Lissajous trajectories. No aggregate tracking-error metric is reported in the supplied presentation.

## Scope and limitations

- Validation is simulation-based; no physical robot or vehicle experiments are claimed.
- The reported results describe the documented test scenarios, not a general performance guarantee.
- Damped Jacobian inversion mitigates numerical issues but does not guarantee singularity avoidance or exact tracking at singular configurations.
- Local observability and full rank of a finite-window Gramian do not, on their own, guarantee exact parameter convergence. Excitation quality remains important.
- Bicycle feedback linearization requires a nonsingular decoupling matrix and is not applicable at zero forward speed or undefined steering configurations.

## Technologies and skills

MATLAB, Symbolic Math Toolbox, numerical simulation, nonholonomic robotics, manipulator kinematics and dynamics, Lyapunov stability analysis, backstepping, adaptive control, nonlinear observability, system identification, dynamic feedback linearization, LQR.

## Academic context

- **Author:** Mattia Giovannini
- **Course:** Controllo dei Robot (Robot Control)
- **Degree programme:** MSc in Robotics and Automation Engineering
- **Institution:** University of Pisa
- **Project presentation:** March 2026

Background reference used in the original project: A. De Luca, G. Oriolo and P. Robuffo Giordano, *Kinematic Modeling and Redundancy Resolution for Nonholonomic Mobile Manipulators*, IEEE ICRA, 2006.

This repository is a descriptive portfolio entry. The original MATLAB source files, exam presentation and course materials are not distributed here. The chart is a newly prepared summary of the documented simulation metrics. The included videos are supplied simulation recordings and the previews are derived from them. Public release of the recordings and results is subject to any applicable university, course, or third-party restrictions; this portfolio package is prepared for review before publication.
