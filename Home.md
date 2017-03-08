## Home

While comprehensive documentation and many other documents are mandated by the capstone program, this wiki serves an entirely different purpose: a brief introduction to the hardware (and the hardware only) of the Solens project, as well as information on key components and features.

#### Design Overview

The Solens hardware design consists of two subsystems, as detailed below.

* Maximum power point tracking solar battery charger and power management
  * Solar panel charges a 6 V SLA battery via a maximum power point controller
  * Fuel gauge monitors battery health
  * Low quiescent current buck regulator for system supply rail.
* Data acquisition system
  * Microcontroller captures images from CMOS image sensor
  * Data is sent out (to external server) via a WiFi chipset
  * Other peripherals for timekeeping and environmental sensing

#### Rev. A PCB

![Rev. A top](https://raw.githubusercontent.com/wiki/fluffylogiccu/solenshardware/images/Solens.Rev.A.PCB.3D.top.png)

![Rev. A bottom](https://raw.githubusercontent.com/wiki/fluffylogiccu/solenshardware/images/Solens.Rev.A.PCB.3D.bot.png)



#### Hardware Brief

See the Solens schematic (for the first hardware revision) at [solenshardware/Altium/Solens/Project Outputs for Solens/Solens_Schematic.pdf @ rev.A-EV1](https://github.com/fluffylogiccu/solenshardware/blob/rev.A-EV1/Altium/Solens/Project%20Outputs%20for%20Solens/Solens_Schematic.pdf).

**Maximum power point controller/battery charger**

We use a [Linear Tech LT3652](https://cds.linear.com/docs/en/datasheet/3652fe.pdf) which provides flexible input and output voltage tracking. The input voltage tracking is used for photovoltaic panel maximum power point tracking; the output voltage tracking is used to compensate for the temperature coefficient inherent in sealed lead-acid float voltage, for reliable charging. The LT3652 handles input voltages of 5 - 32 V and a charge current up to 2 A.

**Fuel gauge**

We use a [Linear Tech LTC2943](http://cds.linear.com/docs/en/datasheet/2943fa.pdf) for battery telemetry, it measures battery charge, voltage, and current; as well as local temperature. 

**Primary voltage regulator**

We use a [Linear Tech LT8608](http://cds.linear.com/docs/en/datasheet/8608fa.pdf) for regulating the 3.3 V needed by the rest of the system. The LT8608 is selected for its very low quiescent current of 2.5 uA and wide input voltage range (should the battery voltage change).

