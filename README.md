# Smart Inverter HVAC: Predictive Energy Optimization

A discrete-time Python simulation framework modelling indoor thermal dynamics and benchmarking rule-based, classical, and predictive control strategies for smart inverter HVAC systems.

## Overview
- **Plant Model:** Two-state Resistance-Capacitance (RC) thermal network capturing indoor zone air and building thermal mass dynamics, paired with first-order cooling-actuator response on a 60-second discrete time step.
- **Controllers Benchmarked:**
  - On/Off Hysteresis Control
  - Anti-windup PI Control (with actuator saturation and rate limiting)
  - Constrained Energy-Aware Model Predictive Control (MPC)
- **Evaluation:** Compares persistence-based vs. forecast-based MPC across four simulation scenarios on tracking accuracy, thermal comfort, disturbance recovery, and energy consumption.

## Tech Stack
- Python, NumPy, SciPy, Matplotlib

## Project Context
- Major B.Tech Project (Electrical Engineering), IIEST Shibpur (Ongoing)
