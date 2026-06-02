# Open-Source CubeSat ADCS Simulator

A high-fidelity, Python-based Attitude Determination and Control System (ADCS) 
simulator designed to model 3-axis rigid-body dynamics and active stabilization 
for a 1U CubeSat in Low Earth Orbit (LEO).

## 🚀 Project Overview
This simulator bridges the gap between orbital mechanics and control systems engineering. 
It models a satellite's chaotic kinetic energy upon deployment and applies a closed-loop 
B-dot control law to command simulated magnetorquers, driving the satellite's angular 
velocity to a stabilized, dead-stop state.

### 🛠️ Core Engineering Features
* **Rigid Body Kinematics:** Integrated Euler’s rotational equations using Quaternions to prevent gimbal lock.
* **Environmental Modeling:** Implemented a simplified Earth magnetic dipole model coupled with a circular LEO orbital propagator.
* **Control Theory Implementation:** Developed an active B-dot detumbling algorithm to generate opposing magnetic dipole torques ($\tau = m \times B$).
* **Numerical Verification:** Validated system stability using `scipy.integrate.solve_ivp` with real-time state tracking.
