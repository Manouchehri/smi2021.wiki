#summary some details I've discovered about the firmware
#labels avr,assembly,firmware

= Ripping =

The firmware can be ripped from any USB logfile, by using the information provided in the FirmwareUpload page.

If you are using the usbsnoop log in the repository, these commands will rip out the firmware for you. (The `sed` command removes the first two lines, if you got your log from somewhere else, you will have to check usbsnoop_firmware.log, to see that every 4th line starts with 05 ff, and maybe skip the `sed` step)
{{{
#> grep --extended-regexp --only-matching --regexp="([0-9a-f]{2} ){15}[0-9a-f]{2}" usbsnoop.log > usbsnoop_firmware.log

# This is optional
#> sed -i '1,2d' usb_firmware.log

# Remove the leading 05 ff
#> sed -i "s/^05 ff //g" usbsnoop_firmware.log

#> wc usbsnoop_firmware.log
484  7502 22506 usbsnoop_firmware.log
}}}

And now you have a text file with 7502 hex numbers.
You will have to convert this to a binary.
I've made a small program to handle this, it's in the tools folder, called text2bin.

To get this file to work with text2bin, you will have to run one more sed command:
{{{
sed -e "s/\([0-9a-f]\{2\}\)/0x\1/g" -e "s/$/,/g" -e "s/ /,/g" -i usbsnoop_firmware.log
}}}

Now, just follow the instructions in the text2bin README file!

If anyone knows of a simpler way to do this, please step up!

= Disassembly =

After ripping the firmware, you should have a binary of 7502 bytes.
This file is an AVR binary, and can be disassembled with the following:
{{{
avr-objdump -b binary -m avr -EL -D somagic_firmware.bin > somagic_firmware.asm
}}}

The first 4 bytes is an AVR `JMP` instruction, that jumps to 0x19c.
Then there is a lot of padding, and another `JMP` instruction, followed by more padding.

The variables, start at offset 0x60.

At 0x84 there is a struct that contains the whole USB device description. This is the info displayed by `lsusb`  after the firmware is uploaded to the device,
The last part of this struct is 3 USB String descriptors, and the whole struct ends at 0x155

The firmware program starts at 0x19a, and the first instruction is a `NOP`.

The jump instruction at offset 0x00, actually points to the instruction after this `NOP`.

----

I don't know much about AVR, but it seems like the first parts of this code is setup code-added by the compiler.

For example, the code between 0x1c0 and 0x1d7 is code to copy the variable part of the firmware into sram. (Copy from 0x60 to 0x160, and paste into device sram at 0x60 to 0x160).