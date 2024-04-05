# First Version 

The node-to-gateway connection is done using the Low Energy Bluetooth (BLE) protocol. BLE provides a low-energy communication line for long-range (up to 400 m) node-to-node connections. However, BLE works in relatively low bandwidth (BW) ranges (up to 2 Mhz of BW). 
<br>
After several runtime tests with the Aerosense system, it turned out that 0.6 Mhz is the stable BW to deploy BLE. Further, theoretically, a single BLE-based device can act as a master to 7 other slave devices; however, the maximum number of nodes connected to a single BLE-based GW is 5 in the context of the Aerosense, thus, in the scalable scenarios for a farm wind turbine, each 5 Aerosense node requires a master GW which adds complexity and cost to the whole system. Another main limitation of the current system is that due to the unique design of the Aerosense node, at a specific time _**t**_, only one node can communicate to the GW, whereas multiple communications would crash the system. 

### Advantages: 
Following, we go through some advantages of having BLE in the Aerosense system:

1. Low Energy Consumption 
2. Embedded in the Wireless SoC domain of the MCU, e.g., CC2652
3. Low cost

However, the main disadvantage of the BLE for the current version of Aerosense is the data throughput, which is limited to less than 1 Mbps. 

In the following section, we look into other options for replacing the current communication unit of the system. 

## Ultra WideBand 

Ultra Wideband (UWB) uses radio waves to enable devices to talk to each other. As the name suggests, it uses a broader frequency range, i.e., between 3.1 and 10.6 GHz.
A UWB transmitter sends billions of radio pulses across the wide spectrum frequency, and a UWB receiver then translates the pulses into data. In the same way, bats use echolocation to sense their environment, UWB pulses can be used to sense distances between two transmitters.  

What makes UWB so unique? It transmits data across short distances and precisely determines location by measuring how long it takes for a radio pulse to travel between devices. 


### Features 
1. Reach a relative position of the other devices in the line of sight up to 200m. 
2. Low Energy Consumption (range of BLE)


### Main Application: 
1. Accurate Indoor location & positioning (Location-Based Services)
2. Real-time device-to-device applications 
3. Hands-Free Access Control 






## Final Comparison

| Protocols         | Battery           | Range             | Accuracy         | Cost             | Application      |
| :---------------: | :---------------: | :---------------: |:---------------: |:---------------: |:---------------: |
| BLE               | Low   (<49.5 mW)  | up to 400 m       | maximum a meter  | low    | Row 1, Cell 1    |
| UWB               | Low    (<50 mW)   | up to 200 m       | 10 cm            | low    | Row 2, Cell 3    |
| ZigBee            | Low (<143.55mW)   | up to 300 m       | N.A.             | Low    | M2M communication    |
| WiFi              | Row 3, Cell 2     | Row 3, Cell 3     | Row 2, Cell 1    | Row 2, Cell 2    | Row 2, Cell 3    |
| GPS               | Row 3, Cell 2     | Row 3, Cell 3     | Row 2, Cell 1    | Row 2, Cell 2    | Row 2, Cell 3    |


