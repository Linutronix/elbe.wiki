# Welcome to the elbe wiki!

## ELBE QUICK START GUIDE

### init-vm setup

The next step is to generate the init virtual-machine:

`% elbe init --directory elbe-init-vm init.xml`

`% cd elbe-init-vm`

`% make`


### Start the init vm

To start the init-vm that includes the web-gui use the run-con make target:

`% make run-con &`

`Login: root`

`Password: root`

### Copy XML to init vm and build it

The following commands should be executed in the init-vm:

`root@elbe-daemon % scp 10.0.2.2:/usr/share/elbe-doc/examples/beaglebone-black.xml .`

`root@elbe-daemon % elbe buildchroot --target=beagle --output=beagle.log beaglebone-black.xml`

`root@elbe-daemon % scp beagle/sdcard.img 10.0.2.2:/tmp`

### Flash the Image to an SDCard

The following commands should be executed in the host system:

`% sudo dd if=/tmp/sdcard.img of=/dev/mmcblk0 bs=5M`