## Product Architecture (ED-4)

### Activity 2.1 & 2.2: Subsystem Clustering and List

| SL. No. | Subsystem | Functions Included |
| :---: | :--- | :--- |
| **1** | clean the floor unit | Dirt removal, Water dispensing, Cleaning action, Dirty water collection |
| **2** | move the cleaner unit | Movement, Direction control, Stability, Speed control |
| **3** | detect and avoid unit | Obstacle detection, Floor detection, Path planning, Position tracking |
| **4** | Monitor water level unit | Water level detection, Tank indication, Auto shut-off, Refill alert |
| **5** | control the system unit | User interface, Power management, Motor control, Operation mode |
| **6** | collect and store unit | Waste collection, Dirty water tank, Filter system, Easy emptying |

---

### Activity 3: Interaction Details Matrix

| Subsystem | Interaction Type | Functions / Details |
| :--- | :--- | :--- |
| **1. clean the floor unit** | **Spatial** <br>**Material** | Physical connection/positioning <br>Dirt and water transfer |
| **2. move the cleaner unit** | **Spatial** <br>**Data** | Physical connection and positioning of movement parts <br>Control signals for direction, stability and speed |
| **3. detect and avoid unit** | **Spatial** <br>**Data** | Sensors positioned around the cleaner <br>Sensor data guides navigation and obstacle avoidance |
| **4. Monitor water level unit** | **Spatial** <br>**Data** <br>**Material** | Sensors connected to the water tank <br>Water-level signals trigger alerts and shut-off <br>Water flows into/out of the tank |
| **5. control the system unit** | **Spatial** <br>**Material** | Components are physically connected <br>Electrical power flows to the components |
| **6. collect and store unit** | **Spatial** <br>**Data** <br>**Material** | Collection parts are physically connected <br>No direct data exchange <br>Waste and dirty water flow through the system |


<img width="1600" height="624" alt="WhatsApp Image 2026-10-04 at 09 23 51" src="https://github.com/user-attachments/assets/75e2caa4-7765-464b-b28e-a99d4b7cc4d5" />
