#summary This page contains some general information about stuff we have descovered about the device.

= Somagic SMI2021CBE =

The Somagic SMI2021CBE Chip is handling all usb transfers between the device and the host computer.

This chip is programmed with AVR assembly.

We have tried to disassemble the firmware to get a better idea about the inner workings of this chip.

== AVR - Ports ==
Several ports are mentioned in the firmware, and this is a list of the ports we have figured out.

_the numbers in parenthesis is the ram address of the port_

*AVR PortA* - The SAA7113 Seems to be attached to this Port.
 * PortA Data direction register = 0x1a (0x3a)
 * PortA Data register = 0x1b (0x3b)

*AVR PortC* - The CS5340 Seems to be attached to this Port.
 * PortC Data direction register = 0x14 (0x34)
 * PortC Data register = 0x15 (0x35)



