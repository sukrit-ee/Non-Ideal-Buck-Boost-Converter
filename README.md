# ⚡ Non-Ideal DC-DC Buck & Boost Converter (Closed-Loop PID Control)

Simulation and modeling of non-ideal DC-DC power converters with closed-loop PID voltage regulation in **MATLAB/Simulink**.

## 📌 Project Overview
This project analyzes the real-world behavior of switched-mode DC-DC power converters by incorporating non-idealities such as MOSFET switching losses, parasitic resistances, and filter dynamics, regulated via a tuned PID feedback loop.

## ✅ Completed: Non-Ideal Buck Converter
- **Topology:** Closed-loop synchronous & non-ideal DC-DC Buck Converter.
- **Control Strategy:** Feedback **PID Controller** with PWM generation and saturation limits for stable output voltage regulation.
- **Filter Design:** Sized inductor ($L$), capacitor ($C$), and Pi-filter stages to minimize output voltage ripple and manage underdamped vs. overdamped transient response.
- **Non-Ideal Modeling:** Incorporated realistic MOSFET parameters and parasitic losses to observe sub-ideal voltage drops and efficiency behavior.

## 🚧 In Progress: Non-Ideal Boost Converter
- Extending the closed-loop PID architecture to a non-ideal **DC-DC Boost Converter**.
- Comparative analysis of voltage ripple, transient settling time, and converter efficiency.

## 🛠️ Tools Used
- **MATLAB / Simulink** (Simscape Electrical)
- **LTspice**

## 👤 Author
**Sukrit Das**  
B.Tech in Electrical Engineering | NIT Rourkela
