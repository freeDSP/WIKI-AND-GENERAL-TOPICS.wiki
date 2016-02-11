This page is still in progress. It holds some additional information / discussion about future design choices etc.


# Opamps related
**Interesting OpAmps for 5V supply**

1. OPA4830
2. OPA1644
3. OPA1664
4. ADA4851-4

# Power supply related

Cheap low noise LDO - NCP3337. Seems like a good replacement for LM317

Ultra low noise, very high performance LDO - TPS7A47, its quite pricey.

Nice buck converter - L6986

What makes this suitable?
* PMOSFET - which means no BOOST pin - less switching noise
* current mode control
* high SW frequency, adjustable too
* Low noise mode
* soft start & sequencing 

**Input polarity protection**

Mosfet replacement for pass diode

[Link 1](http://www.ti.com/lit/an/slva139/slva139.pdf)

[Link 2](https://www.maximintegrated.com/en/app-notes/index.mvp/id/636)

## Passive components 

FD2W225 - smallest 2u2 polypropylene capacitor that was found