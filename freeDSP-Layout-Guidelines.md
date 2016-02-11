# General

As the freeDSP project grew further, some layout guidelines were defined for those who want to support the project and create their own main or expansion boards. If you want your design to be published within the freeDSP project, please make sure to comply with all recommended layout guidelines on this page.

There're restrictions on the PCB board size, the power supply and a also a standard freeDSP expansion connector is defined.

[//]: # (Comment)

[//]: # (As discussed at meeting 4.12.2015, the Eurocard PCB format seems to fit very well to our needs. PCB width is specified to be 100mm, lenght starts at 100mm and is increased in 60mm increments. I would propose that we introduce two smallest Eurocards:)

**Standard Eurocard formats:**

1. 100mm x 100mm
2. 100mm x 160mm
3. 100mm x 220mm

## Specification of standard board

* Board width - 100mm
* At lest 2.5mm keepout from long edge of the board - it's required  to provide insertion in some of the possible cases & PCB guide rails
* Mounting holes in all four corners - 5mm from longer edge of the board
* Mounting hole for M3 screw - 3.1mm diameter(after plating) works nice. More info [here](https://blogs.mentor.com/tom-hausherr/blog/tag/pcb-mounting-holes/)


**Recommended features (not mandatory)**

* Although arbitrary board depth is certainly possible, it's beneficial to stick to standard eurocard depth - 100mm and 160mm. Another popular depth among enclosure manufacturers seems to be 120mm
* Rounded corners - this eases insertion into enclosures, and looks nice too
* Mounting hole distance from 100mm edge 5mm
* Plated mounting holes at audio connectors edge - to provide correct ground path. More info [here](http://audioxpress.com/assets/upload/files/grounding_tutorial.pdf)


**Suitable enclosures**

AKG 105 from http://www.fischerelektronik.de

1455 Series from Hammond Mfg. http://www.hammondmfg.com/1455.htm

Galaxy series from Modushop.biz

**Update 3.1.2016 Pitrsek**

It seems that 100mm long Eurocard is too short for me, but 160mm seems unreasonable long. What size of pcb do you think you will use? Please do let me know, Pitrsek