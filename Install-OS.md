
Choose one of these methods to install OS:
- [Quick Install using shell script](#install-raspberrypi-os-using-shell-script)
- [Step-by-step method using command line](#step-by-step-guide-to-install-raspberrypi-os-using-command-line)


---
**Requirements**

1. [Raspberry Pi Imager](https://downloads.raspberrypi.org/imager/)
2. [Raspberry Pi OS Lite (64-bit)](https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz)
3. Micro-SD card reader

---
## **Install RaspberryPi OS using shell script**

1. Download [Raspberry Pi OS Lite (64-bit)](https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz) image file.
2. Connect the Micro-SD card.
3. Create an environment variables file:
   ```bash
   NEW_HOSTNAME=''
   SD_CARD=''
   SSH_PUB_KEY_FILE=''
   TIMEZONE=''
   OS_IMAGE_FILE=''
   WIFI_SSID=''
   WIFI_PASSWORD=''
   WIFI_COUNTRY=''
   ```
4. Run the OS installer script **`installOS.sh`**.
   ```bash
   sudo bash installOS.sh
   ```
   <details>
   <summary>installOS.sh output</summary>
   
   ```
   [sudo] password for CURRENTUSER: 

   ##############################################
      Removing all partitions on the SD card
   ##############################################

   sudo dd if=/dev/zero of=${SD_CARD} bs=512 count=1 conv=notrunc
   1+0 records in
   1+0 records out
   512 bytes copied, 0.00835881 s, 61.3 kB/s

   ##############################################
      Installing OS using rpi-imager
   ##############################################

   sudo rpi-imager --cli --disable-verify ${OS_IMAGE_FILE} ${SD_CARD}
   Writing: [-------------------->] 100 %  
   Write successful.                         

   ##############################################
      Remounting the Boot partition
   ##############################################

   sudo mount ${SD_CARD}1 ${SD_BOOT_PATH} -o rw,nosuid,nodev,relatime,uid=${UID},gid=${GID}

   ##############################################
      Updating the /boot/cmdline.txt file
   ##############################################

   cat >${SD_BOOT_PATH}/cmdline.txt<<CMDOF
   console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 fsck.repair=yes rootwait quiet init=/usr/lib/raspberrypi-sys-mods/firstboot systemd.run=/boot/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target
   CMDOF

   ##############################################
      Updating /boot/firstrun.sh script
   ##############################################


   ##############################################
   Raspberry Pi OS installed! Unmount the SD card
   ##############################################

   ```
   </details>

---
## **Step-by-step guide to install RaspberryPi OS using command line**
1. Install [Raspberry Pi Imager](https://downloads.raspberrypi.org/imager/) and verify if the installer is successfully installed.
   ```bash
   rpi-imager --version
   rpi-imager --help
   ```
2. Download [Raspberry Pi OS Lite (64-bit)](https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz) image file.
   ```bash
   curl -o ~/Downloads/2022-09-22-raspios-bullseye-arm64-lite.img.xz https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz
   export OS_IMAGE_FILE='~/Downloads/2022-09-22-raspios-bullseye-arm64-lite.img.xz'
   ```
3. Connect a Card reader with Micro-SD card and use `lsblk` command to find the disk path.
   ```bash
   lsblk | grep disk
   ```
4. Set the `SD_CARD` environment variable to the path of the SD card that needs to be formated and installed with new Raspberry Pi OS.
   ```bash
   export SD_CARD='/dev/sdb'
   ``` 
5. Format the SD Card using `dd` command. This step may take a while to finish.
   ```bash
   sudo dd if=/dev/zero of=${SD_CARD} bs=512 count=1 conv=notrunc
   ```
6. Now, install the Raspberry Pi OS with `rpi-imager`.
   ```bash
   sudo rpi-imager --cli ${OS_IMAGE_FILE} ${SD_CARD}
   ```
7. OS is now installed on the micro SD card, with new partitions created. Mount the **Boot** partition of the SD card.
   ```bash
   sudo umount ${SD_CARD}1
   sudo umount ${SD_CARD}2
   sudo mkdir -p /media/boot
   sudo mount ${SD_CARD}1 /media/boot
   ```
8. Update the cmdline.txt in the boot directory:
   ```
   cat >$/media/boot/cmdline.txt<<CMDOF
   console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 fsck.repair=yes rootwait quiet init=/usr/lib/raspberrypi-sys-mods/firstboot systemd.run=/boot/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target
   CMDOF
   ```
9. ***cmdline.txt*** file will execute the ***/boot/firstrun.sh*** shell script on the first boot. Update the ***firstrun.template*** file in this repository and copy it to the boot partition of the SD card.  
   This shell script will:
      - set the hostname
      - set timezone
      - set WiFi credentials and Country, and then 
      - add the ssh public key to user ***pi*** authorized_keys file
      - update the ***/boot/config.txt***
      - enable i2c and setup speed to 100khz
      - create ***secondrun.sh*** shell script
      - update ***/etc/rc.local*** file
      - disable IPv6
      - reboot the OS

> **SD card is now ready for use!**   

