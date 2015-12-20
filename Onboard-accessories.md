There is an electronics cabinet mounted to the tow carriage that houses various accessories and provides connections for 120 and 240 VAC power outlets, Ethernet data network, and Internet. All cables are run through the cable carrier on the far side of the tank, shown in Figure 1. 

![Cable carrier connection](http://i.imgur.com/KA5qcAT.jpg)

**Figure 1:** Cable carrier connection at the carriage.

![Power disconnects](https://cloud.githubusercontent.com/assets/4604869/11914327/a12b186a-a64b-11e5-84ce-a35d23ee1d53.png)

**Figure 2:** Power disconnects.


## AC power outlets

The onboard AC power capacities are:

| Voltage | Amperage | 
|---------|----------|
| 120 VAC (single-phase) | 45 amps |
| 240 VAC (single-phase) | 20 amps |

These outlets are protected by GFCI breakers located inside the cabinet. Disconnects for these outlets are located on the far tank wall at the wave maker end, shown in Figure 2.


## Ethernet jacks

[{{ :tow_tank:technical_info:onboard_cabinet.jpg?direct&200|Figure 3: On-board electronics cabinet.}}]

| Label | Description |
|-------|:------------|
| EtherCAT | This jack is routed to the service port on the AKD drive inside the cabinet. |
| Ethernet 1 | Connects the NI 9188 data acquisition chassis directly to the main PC on the control platform. |
| Ethernet 2 | Is connected to the router at the control platform, running through a switch in the tow controller cabinet (which needs to be on to connect). This jack is normally used for the Ethernet-serial server. |


## Jog pendant

There is a jog pendant connected to the cabinet that allows an operator to move the carriage while on-board. The pendant can be activated from the //Tow// application, or by running buffer 5 in the motion controller. Instructions are detailed in [[tow_tank:operation:tow_system|tow system operation]].


### Wiring

_TODO: Put a table here for the wires coming from the jog pendant and their respective terminals in the cabinet._


## On-board servo drive

There is a Kollmorgen AKD (AKD-P02406-NAEC) servo drive inside the on-board electronics cabinet meant for controlling turbine shaft RPM, which has a 1 kW regeneration capacity thanks to an external resistor. The axis is defined in the main motion controller as `turbine`.


### Emulated encoder output

The "Encoder" D-sub connector on the side of the cabinet runs to the X9 connector on the AKD servo drive. The drive is programmed to output an emulated A quad B encoder signal to allow external measurements of servo position. This output is generally used to measure turbine angular position using the NI 9411 module in the DAQ cube. 


## On-board stepper drive

There is a 2-axis stepper drive inside the on-board electronics cabinet intended for driving the [[YZ traverse]] carriage's stepper motors. These axes are defined as `y` and `z` in the tank's motion controller.