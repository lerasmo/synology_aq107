
# Aquantia driver for AQC107 for Synology Kernel 4.4.302 version 7.2+

I wanted to use a cheap 10G network card for my Synology DS1522+ like the Marvell AQuantia AQ107 with ID 1d6a:87b1

The source of this is from Marvell: https://www.marvell.com/content/dam/marvell/en/drivers/07-18-24_Marvell_Linux_2.5.12.zip
you can download from the link or the public driver downloads page:  https://www.marvell.com/support/downloads.html


The only change was to comment the already defined functions aq_compat.h atomic_read().


thanks to Jim3ma for the guide to buildit https://github.com/jim3ma/synology-igc/
a script is needed to load the module and bring up the interface after boot

A prebuilt module is in the release section, but only for r1000 and DSM 7.2 and up
The source code of Marvell indicates this driver is compatible with these devices
 - AQC-100,
 - AQC-107,  (Tested, and working)
 - AQC-108,
 - AQC-109,
 - AQC-111,
 - AQC-112,
 - AQC-113.
 
## Build in Synology develop enviroment
My linux machine is using Debian 13 and the target is for Synology r1000 with DSM 7.2. Adjust the enviroment as needed

### 1) Setup develop envirmoment: Refer: https://help.synology.com/developer-guide/getting_started/prepare_environment.html
I was using platform=r1000, version=7.2, working directory is /aquantia

Enter chroot:

``chroot aquantia/toolkit/build_env/ds.r1000-7.2``

copy the source code from this git or from the original code from the zip

```
cd /usr/src/
git clone https://github.com/lerasmo/synology_aq107.git
```

### 2) Build the module:
   
   Here tested with r1000 and DSM 7.2, adjust as needed

   ```   
   cd synology_aq107
   make -C /usr/local/x86_64-pc-linux-gnu/x86_64-pc-linux-gnu/sys-root/usr/lib/modules/DSM-7.2/build M=$PWD modules
   ```

### 4) Load the module
   copy the module atlantic.ko to the NAS device, I renamed to atlantic_syno_7.2.ko and copied to my synology in /lib/modules/
   (you must enable ssh and root to config the NAS)
   unload the default module:

   ```
   rmmod atlantic
   insmod /lib/modules/atlantic_syno_7.2.ko debug=16
   ip link set up eth5
   ```
   
   you can get the new eth device with `ifconfig -a`, mine was eth5, check the 
     

   after a few seconds you can setup the interface from GUI

   also, you can write a file and copy over /etc/sysconfig/network-scripts/ifcfg-eth5
   
   This file is created after a reboot, but you can copy over with another file after that
   I do:
   ```
   cp /volume1/homes/Erasmo/drivers/aquantia_AQ107/ifcfg-eth5 /etc/sysconfig/network-scripts/
   ```
   the file contains:
   
   ```
   BOOTPROTO=dhcp
   DEVICE=eth5
   ONBOOT=yes
   ```

   
   a full guide to make an startup script is in:
   [https://www.reddit.com/r/synology/comments/k4a5px/how_i_got_a_generic_cheap_aqc107_card_wor](https://www.reddit.com/r/synology/comments/k4a5px/how_i_got_a_generic_cheap_aqc107_card_working_on/)

   my script to load the this module and igc.ko is:
   ``/usr/local/etc/rc.d/load-modules.sh``
   contents:
   ```
   #!/bin/sh
   case $1 in
   start)
   echo "Loading custom kernel modules..."
   insmod /lib/modules/igc.ko debug=16
   echo igc > /sys/bus/pci/devices/0000:01:00.0/driver_override
   echo 0000:01:00.0 > /sys/bus/pci/drivers_probe
   ip link set up eth4
   rmmod atlantic
   insmod /lib/modules/atlantic_syno_7.2.ko debug=16
   cp /volume1/homes/Erasmo/drivers/aquantia_AQ107/ifcfg-eth5 /etc/sysconfig/network-scripts/ifcfg-eth5
   ip link set up eth5
   ;;
   stop)
   echo "Unloading custom kernel modules..."
   rmmod  igc.co
   rmmod  atlantic
   ;;
   *)
   echo "Usage: $0 {start|stop}"
   exit 1
   ;;
   esac
   exit
   ```



   
   











