# ♿ Accessible Smart Wheelchair for Visually Impaired

## 📌 Overview
The **Accessible Smart Wheelchair** is an Arduino-based assistive technology project designed to improve mobility and safety for visually impaired individuals. The system uses an **ultrasonic sensor to detect obstacles** and alerts the user using a **buzzer**, while automatically stopping the wheelchair to prevent collisions.

This project demonstrates how **embedded systems and sensor-based automation** can be used to build affordable accessibility solutions.

---

## ✨ Features

- 🧭 **Obstacle Detection** using Ultrasonic Sensor (HC-SR04)  
- 🔊 **Audio Alert System** using buzzer  
- 🛑 **Automatic Stop Mechanism** when obstacles are detected  
- ⚙️ **Motor Control** using L298N Motor Driver  
- 🔌 **Arduino-based embedded system design**

---

## 🧰 Hardware Components

| Component | Quantity |
|-----------|----------|
| Arduino UNO | 1 |
| Ultrasonic Sensor (HC-SR04) | 1 |
| L298N Motor Driver | 1 |
| DC Motors | 2 |
| Buzzer | 1 |
| Jumper Wires | As required |
| Power Supply | 1 |

---

## ⚙️ Working Principle

1. The **ultrasonic sensor** continuously measures the distance to objects in front of the wheelchair.
2. The measured distance is sent to the **Arduino microcontroller**.
3. If an obstacle is detected within **30 cm**, the system:
   - Stops the motors
   - Activates the **buzzer** to alert the user.
4. If no obstacle is detected, the wheelchair **continues moving forward**.
5. This mechanism helps users **navigate safely and avoid collisions**.

---

## 🔌 Pin Configuration

| Component | Arduino Pin |
|-----------|-------------|
| Ultrasonic TRIG | 9 |
| Ultrasonic ECHO | 10 |
| Buzzer | 8 |
| Motor IN1 | 2 |
| Motor IN2 | 3 |
| Motor IN3 | 4 |
| Motor IN4 | 5 |
| Motor ENA | 6 |
| Motor ENB | 7 |

---

## 💻 Arduino Code

Upload the code from `AccessibleWheelchair.ino`.

```cpp
// Accessible Smart Wheelchair for Visually Impaired
// Obstacle Detection + Audio Alert + Motor Control

#define TRIG_PIN 9
#define ECHO_PIN 10
#define BUZZER 8

#define IN1 2
#define IN2 3
#define IN3 4
#define IN4 5
#define ENA 6
#define ENB 7

long duration;
int distance;

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUZZER, OUTPUT);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  digitalWrite(ENA, HIGH);
  digitalWrite(ENB, HIGH);

  Serial.begin(9600);
}

void loop() {

  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH);
  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance > 0 && distance <= 30) {
    stopWheelchair();
    digitalWrite(BUZZER, HIGH);
  } 
  else {
    moveForward();
    digitalWrite(BUZZER, LOW);
  }

  delay(100);
}

void moveForward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void stopWheelchair() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}


🚀 How to Run the Project
Assemble the hardware components according to the pin configuration table.
Install the Arduino IDE.
Upload the file:
AccessibleWheelchair.ino
Connect the power supply to the Arduino and motor driver.
Place an object in front of the sensor to test obstacle detection and automatic stopping.
🔮 Future Improvements
Add voice navigation assistance
Integrate multiple ultrasonic sensors for 360° obstacle detection
Implement GPS tracking for outdoor navigation
Add mobile app control via Bluetooth or WiFi
Integrate AI-based navigation assistance
📷 Project Preview
Add project images or demonstration videos here:
images/wheelchair-demo.jpg
