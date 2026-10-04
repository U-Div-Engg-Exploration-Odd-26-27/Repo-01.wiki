## Product Architecture (ED-4)

### Activity 2.1 & 2.2: Subsystem Clustering and List

| Subsystem | Functions Included |
| :--- | :--- |
| **Subsystem 1** | Dirt removal, Water dispensing, Cleaning action, Dirty water collection |
| **Subsystem 2** | Movement, Direction control, Stability, Speed control |
| **Subsystem 3** | Obstacle detection, Floor detection, Path planning, Position tracking |
| **Subsystem 4** | Water level detection, Tank indication, Auto shut-off, Refill alert |
| **Subsystem 5** | User interface, Power management, Motor control, Operation mode |
| **Subsystem 6** | Waste collection, Dirty water tank, Filter system, Easy emptying |

---

### Activity 3: Interaction Details Matrix

| Subsystem | Interaction Type | Functions / Details |
| :--- | :--- | :--- |
| **Subsystem 1** | **Spatial** <br>**Material** | Physical connection/positioning <br>Dirt and water transfer |
| **Subsystem 2** | **Spatial** <br>**Data** | Physical connection and positioning of movement parts <br>Control signals for direction, stability and speed |
| **Subsystem 3** | **Spatial** <br>**Data** | Sensors positioned around the cleaner <br>Sensor data guides navigation and obstacle avoidance |
| **Subsystem 4** | **Spatial** <br>**Data** <br>**Material** | Sensors connected to the water tank <br>Water-level signals trigger alerts and shut-off <br>Water flows into/out of the tank |
| **Subsystem 5** | **Spatial** <br>**Material** | Components are physically connected <br>Electrical power flows to the components |
| **Subsystem 6** | **Spatial** <br>**Data** <br>**Material** | Collection parts are physically connected <br>No direct data exchange <br>Waste and dirty water flow through the system |