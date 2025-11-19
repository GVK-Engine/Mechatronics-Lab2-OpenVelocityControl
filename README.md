# Mechatronics-Lab2-OpenVelocityControl
Arduino UNO Open Loop Motor Velocity Control | Mechatronics Lab 2
# ⚙️ Mechatronics Lab 2 – Open Velocity Control of a DC Motor (Arduino UNO)
**Course:** Mechatronics Systems Laboratory  
**Author:** Vamshikrishna Gadde
**Institution:** Arizona State University  

![Arduino UNO](https://img.shields.io/badge/Hardware-Arduino_UNO-blue)
![Motor](https://img.shields.io/badge/Motor-DC_Motor-red)
![Control](https://img.shields.io/badge/Control-Open_Loop-yellow)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📘 Overview
This experiment demonstrates **open-loop velocity control of a DC motor** using **PWM (Pulse Width Modulation)** from an Arduino UNO.  
The lab observes how different duty-cycle levels affect the **speed**, without using any feedback (sensorless control).

Report Source: **Mechatronics LAB2 G15**  
📄 (see `report/Mechatronics_LAB2_G15.pdf`)  

---

## 🧩 Repository Structure
```
Mechatronics-Lab2-OpenVelocityControl/
├── report/
│   └── Mechatronics_LAB2_G15.pdf
├── code/
│   └── motor_open_loop_control.ino
├── results/
│   ├── wiring_diagram.png
│   ├── motor_setup_photo.jpg
│   └── rpm_graph.png
└── README.md
```

---

## 🔧 Hardware Used
| Component | Description |
|----------|-------------|
| **Arduino UNO R3** | Microcontroller |
| **L298N / L293D Motor Driver** | Motor control interface |
| **DC Motor** | Load |
| **Breadboard & Jumpers** | Circuit wiring |
| **External Power Supply** | 6–12V motor power |

---

## ⚙️ Circuit Description
- Arduino pin **9 → PWM → Motor Driver Input**  
- Motor Driver → DC Motor  
- External power for motor  
- Common ground between Arduino & driver  

(Upload your wiring diagram under `results/` — optional)

---

## 🧠 Arduino Code
(Stored in `code/motor_open_loop_control.ino`)

```cpp
int motorPin = 9;
int duty = 0;

void setup() {
  Serial.begin(9600);
  pinMode(motorPin, OUTPUT);
}

void loop() {
  for (duty = 0; duty <= 255; duty += 5) {
    analogWrite(motorPin, duty);
    delay(100);
  }
  for (duty = 255; duty >= 0; duty -= 5) {
    analogWrite(motorPin, duty);
    delay(100);
  }
}
```

---

## 🎥 Video Demonstration
- **Experiment Video:**  
  https://drive.google.com/file/d/1_HNUQRvHHsRmJ2bg3dkZINVON3sQ3xko/view?usp=sharing

---

## 📊 Observations
- Motor speed increases smoothly as PWM duty increases.
- No feedback → speed can vary under load.
- Useful for understanding basic **actuation principles** and **non-feedback control**.

---

## 🧩 Applications
- Introductory motor control  
- Speed control without sensors  
- Foundational concept for **closed-loop PID control** in future labs

---

## 👤 Author
**Vamshikrishna Gadde**  
📧 vgadde5@asu.edu  
🔗 LinkedIn: https://www.linkedin.com/in/vamshikrishna-gadde9999/  
💻 GitHub: https://github.com/GVK-Engine  

---

## 🪪 License
MIT License – free for educational use.
