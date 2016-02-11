# General

As the freeDSP project grew further, some layout guidelines were defined for those who want to support the project and create their own main or expansion boards. If you want your design to be published within the freeDSP project, please make sure to comply with all recommended layout guidelines on this page.

There're restrictions on the PCB board size, the power supply and a also a standard freeDSP expansion connector is defined.

[//]: # (Comment)

# PCB size

The board size complies with the Eurocard PCB format, therefore the PCB width is specified to be 100 mm. The length should then be n x 10 mm, with n beeing a natural number. The following list shows some examples of recommended PCB sizes:

**Standard Eurocard formats:**

1. 100 mm x 80 mm
2. 100 mm x 100 mm
2. 100 mm x 120 mm
2. 100 mm x 160 mm
3. 100 mm x 220 mm

# Clearance

A 2.5 mm keepout should be provided from the long edge of the board (the edge which is NOT fixed to be 100 mm). No components should be closer than 2.5 mm to the board's edge there. There's no keepout required at the short edge (the edge which is always 100 mm).

The keepout is required  to provide insertion in some of the possible cases & PCB guide rails.

# Mounting holes

* The board should provide mounting holes in all four corners at 5 mm distance to the corresponding board edges. 
* Mounting holes for M3 screw - 3.1 mm diameter (after plating). (More general info about [mounting holes](https://blogs.mentor.com/tom-hausherr/blog/tag/pcb-mounting-holes/)).

# Power supply

The freeDSP main-boards and expansions have a main power supply of +12 V DC. A converter / regulator generates the required on-board voltages of 3.3 V, 5 V etc. Altough some current designs use linear regulators to supply these voltages, future designs should always use switching regulators for efficiency improvement.

The freeDSP main-boards will always have a power input for +12V DC and also provide this voltage on each **standard freeDSP expansion connector** output to supply connected expansion boards. 

The expansion boards can either be supplied with +12 V DC via the **standard freeDSP expansion connector**, or get their own power input for +12 V DC. (A jumper / switch can be applied on the expansion board to select the power source).

# MCLK distribution

All main-boards and slave boards need to be synchronous to a common master clock (MCLK). Therefore future freeDSP main-boards must feature a MCLK distribution circuit, which provides several synchronous but independant MCLK outputs. These will supply a MCLK to the onboard DSP and also to each expansion board via the **standard freeDSP expansion connector**.

* freeDSP main-boards provide MCLK
* freeDSPx expansions receive MCLK via **standard freeDSP expansion connector**


# Standard freeDSP expansion connector

To connect freeDSP main-boards with expansion boards a **standard freeDSP expansion connector** was defined.

The freeDSP main-board is the **Master**, the freeDSPx expansion board is the **Slave**. The connector layout is identical for Master and Slave, but care must be taken to connect the appropriate signals to each pin.

The connector features a 8 x 2 pinheader with 2.54 mm spacing.

![Standard freeDSP expansion connector](https://github.com/freeDSP/WIKI-AND-GENERAL-TOPICS/blob/master/Images/Wiki/standard_freeDSP_expansion_header.PNG)

Pin definitions:

* +12V - main power supplied from Master to slave
* MDI - Master Data In / I2S Data In of Master DSP / I2S Data Out of Slave
* MDO - Master Data Out / I2S Data Out of Master DSP / I2S Data In of Slave
* BCLK - Bit Clock / I2S BCLK - provided by Master
* LRCLK - Left-Right Clock / I2S LRCLK - provided by Master
* SDA/SCL - I2C Interface for control purposes
* MCLK - Master Clock / provided by MCLK distribution circuit on Master to supply Slave with MCLK

***

**Recommended features (not mandatory)**

* Rounded corners - this eases insertion into enclosures, and looks nice too
* Plated mounting holes at audio connectors edge - to provide correct ground path. More info [here](http://audioxpress.com/assets/upload/files/grounding_tutorial.pdf)

**Suitable enclosures**

AKG 105 from http://www.fischerelektronik.de

1455 Series from Hammond Mfg. http://www.hammondmfg.com/1455.htm

Galaxy series from Modushop.biz