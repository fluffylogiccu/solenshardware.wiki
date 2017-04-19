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

#### Hardware Brief

See the Solens schematic (for the second hardware revision) at [solenshardware/Altium/Solens/Project Outputs for Solens/Solens_Schematic.pdf @ rev.B-EV2](https://github.com/fluffylogiccu/solenshardware/blob/rev.B-EV2/Altium/Solens/Project%20Outputs%20for%20Solens/Solens_Schematic.pdf).

**Microcontroller**

The primary processor is an [STMicroelectronics STM32F429ZIT6](http://www.st.com/content/st_com/en/products/microcontrollers/stm32-32-bit-arm-cortex-mcus/stm32f4-series/stm32f429-439/stm32f429zi.html) ARM Cortex-M4 microcontroller, with a [16 Mbit SDRAM (ISSI IS42S16400J-7TLI)](http://www.issi.com/WW/pdf/42-45S16400J.pdf) for storing captured images. The microcontroller has a digital camera interface (DCMI) that makes it easy to interface with parallel CMOS sensors, and an easy-to-use flexible memory controller (FMC).

**Camera**

The board is designed for an [Arducam OV5642 camera module](http://www.arducam.com/camera-modules/5mp-ov5642/) but can support other similar parallel interface camera interfaces with minimal firmware changes as long as the modules are electrically compatible. This is an inexpensive, high-resolution camera module with a wide-angle lens, and is easy to buy in small quantities.

**Maximum power point controller/battery charger**

We use a [Linear Tech LT3652](https://cds.linear.com/docs/en/datasheet/3652fe.pdf) which provides flexible input and output voltage tracking. The input voltage tracking is used for photovoltaic panel maximum power point tracking and is set by a potentiometer for compatibility with a wide range of panels; the output voltage tracking can be used to compensate for the temperature coefficient inherent in sealed lead-acid float voltage, for reliable charging. The LT3652 circuit is designed to charge 6 V sealed lead-acid batteries, and handles input voltages of 10 - 32 V and a charge current up to 2 A.

**Fuel gauge**

We use a [Linear Tech LTC2943](http://cds.linear.com/docs/en/datasheet/2943fa.pdf) for battery telemetry, it measures battery charge, voltage, and current; as well as local temperature. 

**Primary voltage regulator**

We use a [Linear Tech LT8608](http://cds.linear.com/docs/en/datasheet/8608fa.pdf) for regulating the 3.3 V needed by the rest of the system. The LT8608 is selected for its very low quiescent current of 2.5 uA and wide input voltage range (should the battery voltage change).

#### Rev. B PCB

![Rev. B top](https://raw.githubusercontent.com/wiki/fluffylogiccu/solenshardware/images/Solens.Rev.B.PCB.3D.top.png)

![Rev. B bottom](https://raw.githubusercontent.com/wiki/fluffylogiccu/solenshardware/images/Solens.Rev.B.PCB.3D.bot.png)

#### Rev. A PCB

![Rev. A top](https://raw.githubusercontent.com/wiki/fluffylogiccu/solenshardware/images/Solens.Rev.A.PCB.3D.top.png)

![Rev. A bottom](https://raw.githubusercontent.com/wiki/fluffylogiccu/solenshardware/images/Solens.Rev.A.PCB.3D.bot.png)
