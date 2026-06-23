# Digital Logic Motion Sensor

## Project Overview

This project demonstrates a motion sensing system developed using an IR Transmitter-Receiver pair, LM358 comparator, CD4017 decade counter, BC547 transistor, and SPDT relay.

The system detects the presence of motion through infrared reflection. When motion is detected, the generated signal is processed by the LM358 comparator and applied to the clock input of the CD4017 decade counter. The output is then amplified through a BC547 transistor to drive a relay and activate an external load.

---

## Objectives

- Understand motion sensing using IR technology.
- Study practical applications of digital logic circuits.
- Interface sensors with counters and relay circuits.
- Develop a low-cost automation and security solution.

---

## Components Used

| Component | Quantity |
|------------|------------|
| IR Transmitter-Receiver Pair | 1 |
| LM358 IC | 1 |
| CD4017 IC | 1 |
| BC547 Transistor | 1 |
| 5V SPDT Relay | 1 |
| 10k Trimpot | 1 |
| 100µF Capacitor | 1 |
| 1000µF Capacitor | 1 |
| Resistors (10kΩ, 220Ω) | Multiple |
| LEDs | 2 |
| 9V Battery | 1 |
| Zero PCB | 1 |

---

## Working Principle

1. IR transmitter continuously emits infrared radiation.
2. Reflected IR is detected by the receiver.
3. LM358 converts the sensor signal into a digital pulse.
4. The pulse advances the CD4017 counter output.
5. BC547 transistor amplifies the output current.
6. Relay gets energized.
7. Connected load or LED is activated.

---


## Applications

- Smart Home Automation
- Motion Activated Lighting
- Security Systems
- Occupancy Detection
- Energy Efficient Control Systems

---

## Results

The circuit successfully detected motion and activated the relay and indicator LED as expected. Experimental testing confirmed reliable operation of the complete system.

---

## Future Scope

- IoT Integration using ESP32
- Wireless Monitoring
- Mobile App Control
- PIR Sensor Upgrade
- Smart Building Applications

---

## Authors

**Swapnil Saraswat**  
B.Tech Electronics & Communication Engineering  
Gati Shakti Vishwavidyalaya

**Amisha Singh**
B.Tech Electronics & Communication Engineering  
Gati Shakti Vishwavidyalaya


## Project Report

The complete project report is included in this repository.
