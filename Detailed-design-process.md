# Physical Architecture & Skeleton Blueprint (Design 3)

## 1. Chassis Specifications
* **Shape:** D-Shape (Flat front for edge cleaning, curved rear for zero-radius turning)
* **Total Width:** 340 mm (Accommodates 300 mm roller brush + bearings/mounts)
* **Total Length:** 360 mm
* **Ground Clearance:** 15 mm (Optimal for brush contact and low center of gravity)
* **Deck Structure:** 2-Tier system (Bottom: Mechanical & Plumbing | Top: Electronics & ESP32)

## 2. Structural Materials
* **Base Plate & Top Deck:** 4 mm transparent cast acrylic (Rigid, drillable)
* **Side Skirting/Enclosure:** 3 mm PVC Sunboard (Water-resistant, easy to cut)
* **Structural Pillars:** 50 mm M3 Aluminum Hex Standoffs (Separates tiers)
* **Mounts & Brackets:** Custom 3D Printed PLA/PETG (For sensors and brush ends)

## 3. Drive Train & Mobility
* **Drive Motors:** 2 x 12V Center Shaft DC Geared Motors (150 RPM)
* **Drive Wheels:** 2 x 80 mm Rubber-grip wheels (Mounted exactly on the 180 mm center axis)
* **Support Wheel:** 1 x 40 mm Nylon/Metal Swivel Caster Wheel (Mounted at the rear curve)

## 4. Weight Distribution & Center of Gravity (CG)
* **Battery Placement:** Bottom tier, dead center between the two main drive wheels to maximize traction.
* **Water Tank Placement:** Bottom tier, slightly behind the center axis to ensure the rear caster stays planted as the water drains.
* **Electronics:** Top tier, isolated from water and motor EMI.

---

## 🛑 TEAM MEMBER WORK ZONES (To Be Filled)

### Circuitry & Logic (Assignee: [Name])
* **Microcontroller:** ESP32 Dev Kit
* **Motor Drivers:** 
* **Sensor Wiring & Pin Mapping:** 
* **Relays/Solenoid Control:** 

### Power Ratings & Distribution (Assignee: [Name])
* **Battery Pack Specs:** 12V Li-ion (3S config, [X] mAh)
* **Voltage Regulation:** (e.g., LM2596 buck converters for 5V rail)
* **BMS & Safety Fuses:** 
* **Total Current Draw (Peak vs. Continuous):** 

### Cleaning Subsystems (Assignee: [Name])
* **Wet System:** Water tank capacity, drip mechanism, microfiber pad mount.
* **Dry System:** Front roller brush motor type and transmission.
# Component Layout & Integration Strategy

## 1. Front Stage: Dry Cleaning System
* **Round Rotating Brush:** Mounted at the flat leading edge. Driven by a dedicated 12V BO motor (side-mounted).
* **Vacuum Suction:** 12V DC Centrifugal Blower Fan mounted above a compact dustbin. Positioned immediately behind the roller brush to capture kicked-up dust.

## 2. Rear Stage: Wet Cleaning System
* **Water Tank:** Positioned centrally on the bottom tier over the drive axis.
* **Spray Nozzle / Dispenser:** 5V Mini DC Water Pump feeding a perforated PVC "drip bar" mounted just behind the drive wheels.
* **Absorbent Roll:** Free-spinning microfiber-wrapped cylinder mounted at the rear curved edge to wipe the sprayed water.

## 3. Sensor & Control Array
* **Obstacle Detection:** 2 x HC-SR04 Ultrasonic Sensors mounted on the front bumper (Left and Right for angled wall detection).
* **Water Level Monitoring:** Magnetic Float Switch installed inside the water tank. Triggers a hardware interrupt on the ESP32 when the tank is empty.
* **User Controls:** Top-deck SPST Main Power Switch + Tactile push buttons for Start/Stop/Mode selection.
# Electrical Architecture & ESP32 Pin Mapping

## 1. Power Distribution (High-Current vs. Logic)
* **12V High-Current Rail:** Routed from the battery through an SPST Main Switch. Directly powers the L298N Motor Driver (for drive wheels) and the Relay Module COM ports (for the 12V vacuum blower).
* **5V Logic Rail:** Routed through an LM2596 Buck Converter (stepped down from 12V to exactly 5.0V). Powers the ESP32 (via `VIN`), HC-SR04 sensors (`VCC`), Relay module logic (`VCC`), and the 5V water pump.
* **COMMON GROUND:** The Battery, LM2596, ESP32, L298N, and all sensors MUST share a single connected `GND` circuit.

## 2. ESP32 Pin Assignments
| Component | Pin | Purpose |
| :--- | :--- | :--- |
| **Left Drive Motor** | `GPIO 14` (ENA), `GPIO 26` (IN1), `GPIO 27` (IN2) | PWM Speed & Direction Control |
| **Right Drive Motor** | `GPIO 25` (ENB), `GPIO 32` (IN3), `GPIO 33` (IN4) | PWM Speed & Direction Control |
| **Water Pump Relay** | `GPIO 13` | Switches 5V Wet Drip System |
| **Vacuum/Brush Relay** | `GPIO 22` | Switches 12V Dry Sweep System |
| **Left HC-SR04** | `GPIO 5` (Trig), `GPIO 18` (Echo) | Left Obstacle Detection |
| **Right HC-SR04** | `GPIO 19` (Trig), `GPIO 21` (Echo) | Right Obstacle Detection |
| **Tank Float Switch** | `GPIO 23` | Water Level Alert (Use `INPUT_PULLUP`) |

## 3. ⚠️ CRITICAL HARDWARE SAFEGUARDS (For Circuitry Team)
1. **L298N 5V Jumper:** Keep the `5V-EN` jumper IN. Do not connect anything to the 5V terminal on the L298N.
2. **Logic Level Shifting (ESP32 Safety):** The HC-SR04 `ECHO` pins output a 5V signal, which will fry the ESP32's 3.3V GPIO pins. **You must use a voltage divider** (1kΩ resistor in series, 2kΩ to Ground) on GPIO 18 and GPIO 21 to safely step the 5V signal down to 3.3V.
3. **Relay Isolation:** Remove the `JD-VCC` jumper on the relay module. Power `JD-VCC` from the LM2596 5V rail, and `VCC` from the ESP32 3.3V pin to optically isolate the microcontroller from motor noise.
