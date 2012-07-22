#summary Firmware details and analysis for DC60
#labels avr,assembly,firmware

= Ripping =

The easiest method for obtaining the DC60 firmware can be found here: [GettingStarted#Extracting_firmware]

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

= Disassembly =

After ripping the 3C firmware, you should have a binary of 7502 bytes.
This file is an AVR binary, and can be disassembled with the following:
{{{
avr-objdump -b binary -m avr -EL -D somagic_firmware.bin > somagic_firmware.asm
}}}

= AVR Notes =

|| AVR 16-bit register || Value ||
|| X || r27:r26 ||
|| Y || r29:r28 ||
|| Z || r31:r30 ||
|| Stack pointer || 0x3e:0x3d ||

= Analysis =

The first 4 bytes are an AVR `JMP` instruction that jumps to 0x19c.
Then there is a lot of padding, and an unreachable `JMP` instruction, followed by more padding.

The data area starts at offset 0x60.

At 0x84 there is a struct that contains the whole USB device description. This is the info displayed by `lsusb`  after the firmware is uploaded to the device.
The last part of this struct is 3 USB String descriptors, and the whole struct ends at 0x155.

The main firmware program starts at 0x19c. Program description:

|| Start || End || Description ||
|| 0x19c || 0x1a3 || Set the stack pointer to memory address 0x0fff. ||
|| 0x1a4 || 0x1ab || Set contents of memory address 0x0fbf to 0xaa. ||
|| 0x1ac || 0x1bd || Zero contents of memory addresses 0x019c to 0x02f2. ||
|| 0x1be || 0x1bf || Set contents of memory address 0x02f3 to 0xaa. ||
|| 0x1c0 || 0x1d7 || Copy the firmware data area from firmware offsets 0x60 to 0x19b into device SRAM memory addresses 0x60 to 0x19b. ||
|| 0x1d8 || 0x1db || Subroutine call to offset 0x866. ||
|| 0x1dc || 0x1dd || Tight loop. Due to an endless loop at 0x8aa to 0x91d, the code at 0x91e to 0x921 that returns from the 0x866 subroutine is unreachable, thus this code is also unreachable. ||

= Unreachable Code =
  _I've not looked to deep into this, but i don't think all this is unreachable parts of the code. I know some of the functions are interrupt handlers, and some of the infinite loops are waiting for data or other hardware related actions
  -jonarne July 20. 2012_ 

There appear to be several blocks of unreachable code:
|| Start || End ||
|| 0x2c || 0x2f ||
|| 0x1dc || 0x1dd ||
|| 0x884 || 0x885 ||
|| 0x91e || 0x921 ||
|| 0x9e8 || 0xa01 ||
|| 0xa50 || 0xa6f ||
|| 0xccc || 0xce3 ||
|| 0x1212 || 0x1215 ||
|| 0x122e || 0x1279 ||
|| 0x12da || 0x12fd ||
|| 0x1c62 || 0x1c69 ||
|| 0x1c9e || 0x1ca3 ||
|| 0x1d08 || 0x1d25 ||

= A smal example of what the firmware does upon receiving usb data =
_This is based on the disassembly of the firmware for the DC60 Firmware_

Let's assume the we send this usb packet from the host computer:

(This is part of a Wireshark capture, we send theese two bytes to the device just before we start capturing video)
<pre>
   URB setup
        bmRequestType: 0x40
            0... .... = Direction: Host-to-device
            .10. .... = Type: Vendor (0x02)
            ...0 0000 = Recipient: Device (0x00)
        bRequest: 1
        wValue: 0x0001
        wIndex: 0
        wLength: 2
    Leftover Capture Data: 0105

 0000  00 4f a0 7f 00 88 ff ff 53 02 00 4e 02 00 00 00   .O......S..N....
0010  e8 78 dc 4e 00 00 00 00 ce 6d 01 00 8d ff ff ff   .x.N.....m......
0020  02 00 00 00 02 00 00 00 40 01 01 00 00 00 02 00   ........@.......
0030  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00   ................
0040  01 05
</pre>

The `URB Setup` is a defined standard of the USB Protocol

=== Mainloop ===
In my research, I've come to the conclusion that the main event loop of the device is looping from *0x8aa* to *0x91d*.
In this loop at *0x8ca* we find "`call 0xdde`".

=== 0xdde ===
*0xdde* seems to be the basic usb handler in the device.

The usb handler function seems to be operating like a _state-machine_, and the current state is stored in *0x0073*.
Upon receiving our usb packet, we assume this state to be *0x00*.

The current state is checked at *0xdf7* if the current state is *0x00*, the device will jump to *0xdfc*. Here the device does the first actual check to see if it has received any usb data. This is done by checking *Bit 7* of *Port 0x1518*. If this bit is *CLEAR*, the function will return to the mainloop after some cleanup.

Now, after we have sent our data, this bit will be *SET*, and the device will continue at *0xe04*. After loading register *`r16`*,*`r17`* with the magic number _0x0008_, and register *`r18`*,*`r19`* with _0x02d8_ we call function *0x1116*.

=== 0x1116 ===
This function takes the two 16 bit numbers as arguments, and copy *`r16`*,*`r17`*(_8_) bytes of data from address *0x2000* to the address pointed at by *`r18`*,*`r19`* (_0x02d8_).

The data we are copying is the whole `URB Setup` struct that we received from the host, so a part of the device memory should look like this when this function returns:
||`bmRequestType`||`bRequest`||`wValue(LOW)`||`wValue(HIGH)`||`wIndex(LOW)`||`wIndex(HIGH)`||`wLength(LOW)`||`wLength(HIGH)`||
||0x02d8||0x02d9||0x02da||0x02db||0x02dc||0x02dd||0x02de||0x02df||
||  0x40||  0x01||  0x01||  0x00||  0x00||  0x00||  0x02||  0x00||

  _notice that there are several 16Bit numbers in this struct_

Back at the usb handler function at *0xe0e*, we *CLEAR Bit 7* of *Port 0x1518* to notify the usb controller that we have handled the request.

I'm not sure what to make of the data between *0xe18* and *0xe29*, we check the value in *0x02e9*, and if it's _1_, we *CLEAR Bit 7* of *Port 0x151C*. I do suspect that *0x151C`[7]`* is USB-OUT Data Register, and by *CLEARING* it, we tell the hardware that there is no valid data on the bus.

Anyhow, at *0xe2a* we begin to parse the received `URB Setup` struct.
At this point, we can only rely on the two first bytes of this struct. The remaining 6 bytes might have different meanings depending of what kind of usb message this is.

The firmware first looks at the bmRequestType which is a bit-map. First we mask *Bit 5 & Bit 6*, this tells us what type of request this is.
The possible values are:
||Standard||Class||Vendor||Reserved||
||00||01||10||11||

The message we send from the host, is - as we can clearly see - of type "`Vendor`". This causes the firmware to skip the break instruction at *0xe32*, and continue executing at *0xe34*.

We now check *Bit 7* to see if the host is trying to send data to the device, or if the host is asking the device to send data back. If the bit is *SET*, the message is of type "Device to Host", and if it's *CLEAR* the message is "Host to Device". We can again see in the printout above that this message is of type "`Host-to-Device`", and this causes the firmware to take the jump at *0xe3a*, and we will end up at *0xe42* with a call to a function at *0x3c2*.

=== 0x3c2 ===
This is a rather short function, which spans only 20 lines of assembly, and return at *0x3fe*.

The function is used to setup some internal structs for the further processing of the received URB.
It will:
  * Load *0x02ec* & *0x02ed* as pointer to the address _0x01c5_, this address will later contain the main data part of the URB recieved from the host.
  * Load *0x02f0* & *0x02f1* with the "`wLength`" value of the `URB Setup` struct. That is, the value currently stored in *0x02de* & *0x02df*, and is the size of the data expected to be loaded into *0x01c5*
  * Load *0x02ee* & *0x02ef* with _0x0000_. (I've not figured out why yet.)
  * Load *0x0072* with _0x00_. (Don't know why this is either.)
  * Finaly, it will change *0x0073* (which is the current state of the URB parser function) to _0x02_, telling the parser that it's parsing a "Host-to-Device" URB

When the function returns, the firmware will execute the jump instruction at *0xe46* and jump to *0xece* to check if the current state is _0x05_ (I'm not sure what this state is, but i suspect it is set if the device needs more data from the host before it can continue).

Well, as we just set the state to _0x02_, we can assume that the firmware will take the jump at *0xed4*, and we will end up at *0xeec*.
Here we check to see if the state is _0x04_ which is only set if there is something wrong. If the state was _0x04_ the function would do some cleanup, and then return.

Well, we are still at state _0x02_, so we will take the jump at *0xef2*, and get to the check at *0xefa*. Here we check if the state is _0x01_, which we know it's not, so we end up at *0x1012*. We see that the state is _0x02_, and this takes us to *0x101c*.

  22. July 2012
  To be continued
  --Jonarne