# Aerosense Communication Unit 

This report looks at the Aerosense system's communication unit and future optimizations for such units. 

## First Version 

The node-to-gateway connection is done using the Low Energy Bluetooth (BLE) protocol. BLE provides a low-energy communication line for long-range (up to 400 m) node-to-node connections. However, BLE works in relatively low bandwidth (BW) ranges (up to 2 Mhz of BW). 
<br>
After several runtime tests with the Aerosense system, it turned out that 0.6 Mhz is the stable BW to deploy BLE. Further, theoretically, a single BLE-based device can act as a master to 7 other slave devices; however, the maximum number of nodes connected to a single BLE-based GW is 5 in the context of the Aerosense, thus, in the scalable scenarios for a farm wind turbine, each 5 Aerosense node requires a master GW which adds complexity and cost to the whole system. Another main limitation of the current system is that due to the unique design of the Aerosense node, at a specific time _**t**_, only one node can communicate to the GW, whereas multiple communications would crash the system. 

### Advantages: 
Following, we go through some advantages of having BLE in the Aerosense system:

1. Low Energy Consumption 
2. Embedded in the Wireless SoC domain of the MCU, e.g., CC2652
3. Low cost

However, the main disadvantage of the BLE for the current version of Aerosense is the data throughput, which is limited to less than 1 Mbps. 

In the following, we look into other possible options to replace the current communication unit of the system: 

