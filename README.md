# Nonlinear and Adaptive Robot Control

This academic project was developed during the Master's degree in Robotics and Automation Engineering at the University of Pisa, as part of the Robot Control course.

The project investigates nonlinear and adaptive control techniques for a nonholonomic mobile manipulator and trajectory tracking for a kinematic bicycle model. All controllers were evaluated through MATLAB simulations.

## Mobile Manipulator

The robotic system consists of a unicycle-type mobile base and a planar three-joint manipulator. The main objectives are end-effector posture regulation, path following and trajectory tracking.

### Kinematic Control

Kinematic modeling, Jacobian-based control and damped pseudoinverse techniques.

#### Posture Regulation

https://github.com/user-attachments/assets/dfb0d284-e94c-4ed6-8a55-e1d17c1d4189

#### Path Following

https://github.com/user-attachments/assets/25932589-4360-4da2-9bfb-ce1c5b020b5a

### Dynamic Control

Dynamic modeling and Lyapunov-based backstepping control for trajectory tracking and path following.

#### Path Following

https://github.com/user-attachments/assets/b4929dc0-7d8c-4f3c-8bf4-e3a2bf979de1

#### Trajectory Tracking

https://github.com/user-attachments/assets/48f35e67-8b39-4d90-b1d2-71aa665782e8

### Adaptive Control

Adaptive backstepping with online estimation of uncertain dynamic parameters, nonlinear observability analysis and reference trajectory design to improve parameter excitation. The modified trajectory reduced the base yaw inertia estimation error from 11.54% to 7.83%.

https://github.com/user-attachments/assets/facfa81e-7bcb-448f-b152-75779c2eb8f0

## Kinematic Bicycle Model

Trajectory tracking using dynamic feedback linearization and LQR.

### Circular Trajectory



https://github.com/user-attachments/assets/4f3b272e-3d43-4072-9755-3859e319c946



### Elliptical Trajectory


https://github.com/user-attachments/assets/dc19190e-d5b4-4083-b4bc-552faa990010



### Lissajous Trajectory


https://github.com/user-attachments/assets/f0a74b15-9904-482c-8e89-237db9d413f1


## Technologies and Methods

MATLAB, nonlinear control, robot kinematics and dynamics, Lyapunov stability, backstepping, adaptive control, parameter identification, feedback linearization and LQR.

All videos show numerical simulations. This repository is a descriptive portfolio entry; the original MATLAB source code is not included.
