#summary Step-by-step guide to using your Somagic EasyCAP DC60 under Linux

= Prerequisites =

  * GNU/Linux with the following programs and libraries installed: wine, git, make, gcc, libusb-1.0-0 (and development headers), libgcrypt11 (and development headers), mplayer, lsusb (optional). If you are running Debian or Ubuntu, that can all be installed by running the following command as root: `apt-get install wine git build-essential libusb-1.0-0-dev libgcrypt11-dev mplayer lsusb`
  * USB 2.0 capable USB port. USB 1.1 will not work (it's too slow).
  * Somagic variant of the EasyCAP. To determine that: plug in the EasyCAP, run `lsusb`, and verify "1c88:0007 Somagic, Inc."
  * _EasyCAP Capture USB 2.0 Video Adapter with Audio_ installation CD-ROM, model no. DC60-2021, version 3.1.

= Downloading git sources =

Go to the directory where you want the source tree, then run `git clone https://code.google.com/p/easycap-somagic-linux/`. To update it in the future, use `git fetch`.

= Extracting firmware =

  # Using wine, run `Drivers/Setup.exe`, on the EasyCAP installation CD. This should create a file named `SmiUsbGrabber3C.sys`, located in the `Program Files/Common Files/Somagic/SmiUsbGrabber3C/xp/` directory. 
  # Change to the `easycap-somagic-linux/tools/extract-somagic-firmware` directory.
  # Run `make`
  # Run `cp ~/.wine/drive_c/Program\ Files/Common\ Files/Somagic/SmiUsbGrabber3C/xp/SmiUsbGrabber3C.sys .`
  # Run `sudo ./extract-somagic-firmware SmiUsbGrabber3C.sys`, to create `/lib/firmware/somagic_firmware.bin`.

= Compiling user space programs =

  # Change to the `easycap-somagic-linux/user` directory.
  # Run `make && sudo make install`.

= Performing user space capture = 
  
  # Plug in the EasyCAP device.
  # Run `somagic-init` to initialize the EasyCAP device, which changes its USB id. If there is no output, initialization was successful. However, to manually verify whether initialization was successful, re-run `somagic-init` or check `lsusb` for the new id "1c88:003c Somagic, Inc".
  # Activate your video source and ensure video is connected, either via CVBS (composite) or S-VIDEO.
  # Choose and run a usage example from `man somagic-capture`