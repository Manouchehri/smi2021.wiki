#summary Step-by-step guide to using your Somagic EasyCAP DC60 under Linux

= Prerequisites =

  * GNU/Linux with the following programs and libraries installed: wine, git, make, gcc, libusb-1.0-0 (and development headers), libgcrypt11 (and development headers), mplayer, lsusb (optional). If you are running Debian or Ubuntu, all dependencies can be installed by running the following command as root: "`apt-get install git build-essential libusb-1.0-0-dev libgcrypt11-dev wine mplayer usbutils`". For package building, additionally run as root: "`apt-get install devscripts debhelper`".
  * USB 2.0 capable USB port. USB 1.1 will not work (it's too slow).
  * Somagic variant of the EasyCAP. To determine that: plug in the EasyCAP, run "`lsusb`", and verify "`1c88:0007 Somagic, Inc.`"
  * _EasyCAP USB 2.0 Video Adapter with Audio_ or _EasyCAP002 4-Channel USB 2.0 DVR_ installation CD-ROM.

= Downloading and installing official releases =
Go to the [http://code.google.com/p/easycap-somagic-linux/downloads/list Downloads] tab, and select the appropriate file for your system. Install Debian packages with "`dpkg -i FILENAME.deb`". Or, unpack, build, and install source packages with "`tar xvf FILENAME.tar.gz`", then change to the source directory and run "`make && sudo make install`". See the README file for additional instructions.

= Downloading git sources =

Go to the directory where you want the source tree, then run "`git clone https://code.google.com/p/easycap-somagic-linux/`". To update the git tree in the future, use "`git pull"`.

= Extracting firmware =

  # Using wine, run "`Drivers/Setup.exe`", on the EasyCAP installation CD. This should create a file named either "`Program Files/Common Files/Somagic/SmiUsbGrabber3C/xp/SmiUsbGrabber3C.sys`" for the EasyCAP DC60 or "`Program Files/Common Files/Somagic/SmiUsbGrabber3E/xp/SmiUsbGrabber3E.sys`" for the EasyCAP002. 
  # For the EasyCAP DC60, run "`cp ~/.wine/drive_c/Program\ Files/Common\ Files/Somagic/SmiUsbGrabber3C/xp/SmiUsbGrabber3C.sys SmiUsbGrabber.sys`" or for the EasyCAP002, run "`cp ~/.wine/drive_c/Program\ Files/Common\ Files/Somagic/SmiUsbGrabber3E/xp/SmiUsbGrabber3E.sys SmiUsbGrabber.sys`"
  # Run "`sudo somagic-extract-firmware SmiUsbGrabber.sys`", to create "`/lib/firmware/somagic_firmware.bin`".

= Performing user space capture = 
  
  # Plug in the EasyCAP device.
  # Run "`somagic-init`" to initialize the EasyCAP device, which changes its USB id. If there is no output, initialization was successful. However, to manually verify whether initialization was successful, re-run "`somagic-init`" or check "`lsusb`" for the new id "`1c88:003c Somagic, Inc`" (EasyCAP DC60) or "`1c88:003e Somagic, Inc`" (EasyCAP002).
  # Activate your video source and ensure video is connected, either via CVBS (composite) or S-VIDEO (EasyCAP DC60), or via "2" (EasyCAP002).
  # Choose and run a usage example from "`man somagic-capture`".