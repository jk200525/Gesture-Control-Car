# Gesture Controlled Robotic Car using ESP8266 and L298N

## 📖 Abstract

This project focuses on the design and development of a versatile, dual-mode robotic car. It utilizes the **MPU6050 accelerometer-gyroscope sensor** to detect hand gestures and the **Blynk IoT platform** for remote smartphone control. This combination creates an interactive system suitable for education, automation, and assistive technology.

## 🚀 Key Features

***Versatile Dual-Mode Control:** Switch between "Gesture Mode" and "Blynk Mode" based on your needs.


***Dual-Range Operation:** Gesture control provides intuitive short-range operation, while the Blynk app enables long-range control via Wi-Fi.


***Enhanced Accessibility:** The gesture-based interface offers a simpler, more intuitive control method for users who may find traditional buttons difficult to operate.


***Interactive User Experience:** Uses real-time hand movements rather than static physical controllers.



## 🛠️ Hardware & Software

### **Hardware Components**

***Microcontrollers:** 2x ESP8266 NodeMCU (one for the gesture transmitter, one for the car receiver).


***Sensor:** MPU6050 Accelerometer–Gyroscope for detecting hand tilt and orientation.


***Motor Driver:** L298N module to manage direction and speed.


***Motors:** 4x DC Geared Motors.


***Power:** 7–12V Battery Pack.


***Chassis:** Robot chassis with wheels for structural support.



### **Software Stack**

***Arduino IDE:** Used for writing and uploading C++ code to the microcontrollers.


***ESP-NOW Protocol:** Facilitates fast, low-power data transfer between the two ESP8266 boards for gesture control.


***Blynk IoT App:** Provides the digital dashboard for remote smartphone control.


***Wi-Fi:** Used for communication in IoT/Blynk mode.



## ⚙️ Working Logic

1. 
**Gesture Mode:** The MPU6050 captures hand orientation. These tilt values are processed and sent via the **ESP-NOW protocol** to the car, which executes commands like forward, backward, left, or right.


2. 
**Blynk Mode:** The car connects to a Wi-Fi network and the Blynk cloud. Users control the robot through virtual buttons on their mobile app from any location with internet access.



## 📈 Future Enhancements

***Live Streaming:** Integrating an **ESP32-CAM** for real-time video feedback.


***Precision Control:** Implementing **PWM (Pulse Width Modulation)** for adjustable speed control.


***Advanced Hardware:** Upgrading to the **ESP32 platform** for more GPIO pins and better performance.



## 🏁 Conclusion

The project successfully demonstrates the integration of robotics, sensors, and IoT. By bridging the gap between intuitive hand gestures and remote cloud control, it addresses the range and interactivity limitations of traditional robotic systems.
