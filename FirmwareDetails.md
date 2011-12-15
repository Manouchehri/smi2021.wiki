#summary some details I've discovered about the firmware
#labels avr,assembly,firmware

= Introduction =

The firmware can be ripped from any USB logfile, by using the information provided in the FirmwareUpload page.

After ripping the firmware, you should have a binary of 7502 bytes.
This file is an AVR binary, and can be disassembled with the following:
{{{
avr-objdump -b binary -m avr -EL -D somagic_firmware.bin > somagic_firmware.asm
}}}

The first 4 bytes is an AVR `JMP` instruction, that jumps to 0x19c.
Then there is a lot of padding, and another `JMP` instruction, followed by more padding.

The variables, start at offset 0x60.

At 0x84 there is a struct that contains the whole USB device description. This is the info displayed by `lsusb`  after the firmware is uploaded to the device,
The last part of this struct is 3 Usb String descriptors, and the whole struct ends at 0x155

The firmware program starts at 0x19a, and the first instruction is a `NOP`.

The jump instruction at offset 0x00, actualy points to the instruction after this `NOP`.

----

I don't know much about AVR, but it seems like the first parts of this code is setup code-added by the compiler.

For example, the code between 0x1c0 and 0x1d7 is code to copy the variable part of the firmware into sdram. (Copy from 0x60 to 0x160, and paste into device sdram at 0x60 to 0x160).