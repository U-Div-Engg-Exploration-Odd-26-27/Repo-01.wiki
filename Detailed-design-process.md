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
