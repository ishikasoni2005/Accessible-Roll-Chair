# ♿ Accessible Smart Wheelchair for Visually Impaired

An **Arduino-based assistive technology project** designed to improve mobility and safety for visually impaired individuals. Uses an ultrasonic sensor to detect obstacles and automatically stops the wheelchair while alerting the user via buzzer.

Demonstrates how **embedded systems and sensor-based automation** can build affordable accessibility solutions.

---

## ✨ Features

- 🧭 Obstacle detection using Ultrasonic Sensor (HC-SR04)
- 🔊 Audio alert via buzzer on obstacle detection
- 🛑 Automatic motor stop when obstacle within 30cm
- ⚙️ Dual motor control via L298N Motor Driver
- 🔌 Arduino-based embedded system design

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

1. Ultrasonic sensor continuously measures distance to objects ahead
2. Distance value sent to Arduino for processing
3. **Obstacle ≤ 30cm** → motors stop + buzzer activates
4. **No obstacle** → wheelchair continues moving forward
5. Cycle repeats every 100ms for real-time responsiveness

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

## 💻 Code

**File:** `AccessibleWheelchair.ino`

```cpp
#define TRIG_PIN 9
#define ECHO_PIN 10
#define BUZZER   8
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
  pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT); pinMode(ENB, OUTPUT);
  digitalWrite(ENA, HIGH);
  digitalWrite(ENB, HIGH);
  Serial.begin(9600);
}

void loop() {
  // Trigger ultrasonic pulse
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // Calculate distance
  duration = pulseIn(ECHO_PIN, HIGH);
  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance > 0 && distance <= 30) {
    stopWheelchair();
    digitalWrite(BUZZER, HIGH);
  } else {
    moveForward();
    digitalWrite(BUZZER, LOW);
  }

  delay(100);
}

void moveForward() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}

void stopWheelchair() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, LOW);
}
```

---

## 🚀 How to Run

1. Assemble hardware per the pin configuration table
2. Open **Arduino IDE** and load `AccessibleWheelchair.ino`
3. Upload to Arduino board
4. Connect power supply to Arduino and motor driver
5. Place an object within 30cm of the sensor to test obstacle detection

---

## 🔮 Future Improvements

- [ ] Voice navigation assistance
- [ ] Multiple ultrasonic sensors for 360° obstacle detection
- [ ] GPS tracking for outdoor navigation
- [ ] Bluetooth / WiFi mobile app control
- [ ] AI-based navigation assistance

---

## 📷 Project Preview

> Add project images or demo video links here.
