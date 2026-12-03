# UMBB-ESP32-Self-Balancing-Robot
A two-wheeled balancing robot using PID control and Bluetooth maneuvering 
by Zorgane aberraouf - bekkaye mohamed chames eddine - labiod mohamed tahar - kecita Mohamed salah - kessab ahmed achraf
 
The Supervisor : Mr toubal alaa eddine




# 🤖 Self-Balancing Robot via ESP32 & PID Control

A two-wheeled autonomous robot capable of maintaining vertical equilibrium using an **ESP32** microcontroller and an **MPU6050** IMU. This project implements a high-frequency **PID (Proportional-Integral-Derivative)** control loop and features real-time maneuvering via **Bluetooth**.



## 🚀 Features
*   **Active Stabilization:** Real-time balance correction at 200Hz.
*   **PID Optimization:** Fine-tuned gains (Kp, Ki, Kd) for smooth stability and overshoot recovery.
*   **Wireless Control:** Remote steering (Forward, Backward, Left, Right) via Bluetooth.
*   **Safety Cut-off:** Automatic motor shutdown if the tilt angle exceeds ±45°.

## 🛠️ Hardware Components

| **ESP32 Dev module** | The "Brain" - processing PID logic and Bluetooth signals. |
| **MPU6050** | 6-Axis Accelerometer/Gyroscope for tilt angle detection. |
| **L298N Motor Driver** | H-Bridge driver to control motor speed and direction via PWM. |
| **Geared DC Motors** | High-torque motors for rapid balance correction. |
| **12.4V Li-ion Battery** | High-discharge power source for the motors and ESP32. |
| **Chassis** | Custom-built vertical frame for two-wheel stability. |

## 💻 Software & Libraries
The code is written in **C++** using the Arduino framework. The following libraries are required:
*   `PID_v1`: For the PID calculation engine.
*   `I2Cdev` & `MPU6050`: To communicate with the motion sensor.
*   `BluetoothSerial`: For smartphone connectivity.
*   `Wire`: For I2C communication protocol.



## ⚙️ Control Logic: The PID Loop
The robot calculates the **Error** (the difference between the current angle and the 0° target) and adjusts the motor speed accordingly:
1.  **Proportional (P):** Corrects based on how far the robot is leaning.
2.  **Integral (I):** Corrects for "steady-state" lean or drift over time.
3.  **Derivative (D):** Predicts the movement to dampen oscillations and prevent shaking.



---

