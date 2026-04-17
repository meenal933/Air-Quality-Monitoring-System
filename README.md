# Air Quality Monitoring System using MQ135 & Arduino

##  Overview

This project is an **Air Quality Monitoring and Alert System** built using an MQ135 gas sensor and Arduino UNO. It measures air quality in **PPM (parts per million)** and displays real-time values on a 16x2 LCD.

If the air quality exceeds a predefined threshold, a **buzzer and LED alert** are triggered.

---

##  Features

*  Real-time air quality monitoring (PPM)
*  LCD display output (16x2)
*  Alert system using LED & buzzer
*  Simple and low-cost hardware setup
*  Threshold-based decision system

---

##  Components Used

* Arduino UNO
* MQ135 Air Quality Sensor
* 16x2 LCD Display
* Potentiometer (10kΩ)
* LED
* Buzzer
* Resistor (220Ω)
* Breadboard & Jumper wires

---

##  Circuit Connections

###  LCD (16x2)

| LCD Pin | Arduino       |
| ------- | ------------- |
| RS      | 12            |
| E       | 11            |
| D4      | 5             |
| D5      | 4             |
| D6      | 3             |
| D7      | 2             |
| VSS     | GND           |
| VDD     | +5V           |
| VO      | Potentiometer |
| A       | +5V           |
| K       | GND           |

---

###  MQ135 Sensor

| MQ135 Pin | Arduino |
| --------- | ------- |
| VCC       | +5V     |
| GND       | GND     |
| AOUT      | A0      |

---

###  LED

| Component      | Connection              |
| -------------- | ----------------------- |
| LED            | Pin 8                   |
| Other terminal | GND (via 220Ω resistor) |

---

###  Buzzer

| Component      | Connection |
| -------------- | ---------- |
| Buzzer         | Pin 9      |
| Other terminal | GND        |

---

##  Working Principle

1. MQ135 sensor detects gases and outputs analog voltage.
2. Arduino reads analog value from **A0**.
3. The value is converted into **PPM**.
4. LCD displays air quality level.
5. If PPM > threshold:

   * LED turns ON
   * Buzzer activates
6. Otherwise:

   * System remains normal

---

## Output

* Displays air quality in **PPM**
* Shows alert message when pollution is high

---

##  How to Run

1. Connect all components as per circuit diagram.
2. Open the `.ino` file in Arduino IDE.
3. Select:

   * Board: Arduino UNO
   * Port: COM (your device)
4. Upload the code.
5. Open Serial Monitor (optional).
6. Observe readings on LCD.

---

##  Applications

* Indoor air quality monitoring
* Smart homes
* Industrial safety systems
* Environmental monitoring

---

##  Future Improvements

* IoT integration (ThingSpeak / Firebase)
* Mobile app alerts
* Data logging & analytics
* WiFi-enabled monitoring

---

##  Project Structure

```
├── hirentailor_mq135_AirQuality.ino
├── README.md
├── MQ135_Block_Diagram_Flow_Chart.docx
├── hirentailor_mq135_AirQuality_Image.jpg
```

---

##  Author

**Meenal Hirwani**

---

##  License

This project is for educational purposes.
