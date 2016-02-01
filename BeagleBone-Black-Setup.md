### Table of Contents
* [[SD card image|BeagleBone-Black-Setup#sd-card-image]]
* [[Connectivity|BeagleBone-Black-Setup#connectivity]]
* [[VNC setup|BeagleBone-Black-Setup#vnc-setup]]
* [[Device Tree config|BeagleBone-Black-Setup#device-tree-config]]
* [[Troubleshooting|BeagleBone-Black-Setup#troubleshooting]]

---

*Note: This documentation applies to the BeagleBone* Black/Green*, not the original BeagleBone.*

## SD card image

The BeagleBone Black (BBB) can be booted from an external micro SD card, or the internal eMMC (4GB on current models, 2GB on older models). The default distro is Angstrom (installed on the eMMC), but we are going to use Debian instead. [This](http://beagleboard.org/latest-images) is the official page with images for SD cards. There are two different types of images; the "flasher" type is only used to flash an image onto the eMMC (the only actual difference is in a script somewhere). We will be booting off of the SD card, so don't use a flasher image.

**All Debian images for the BBB are maintained [here](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Debian_Releases).** (Note: That wiki page also lists many common differences between the Debian and Anstrom distros, which are useful for troubleshooting.) Use the latest release for BBB which is not a flasher image. Also note that Michael's BBB is an older version with 2GB of eMMC, so if you ever need to flash an image to it (which you shouldn't), don't use a 4GB (rev C) version.

To load an image onto a micro SD card, you will need to image the card. On Windows this can be done with [WinDiskImager](http://sourceforge.net/projects/win32diskimager/).

In order to boot from the SD card, hold down the button next to the SD card slot while powering on the BBB. (It also *seems* like you don't need to do that and it will still work, but most documentation mentions that you should hold it down.) If you are using a flasher image, the image is done flashing when all four LEDs are on solid (should take only a minute or two, more on the older revs). **The official instructions for flashing to the eMMC are [here](http://www.crashcourse.ca/wiki/index.php/BBB_software_update_process#How_to_update).**

## Connectivity

*Note: The internet sharing part of this section is Windows only--I have no clue how it works on any other OS. Sorry.*

When you SSH into the BBB, the default IP address is **192.168.7.2**. The default username:password is **debian:temppwd**.

To share the network connection of your PC with the BBB, go to your **Network Connections > Adapter Settings**. (On Windows 8/8.1/10 this can be accessed via `Win+X, W`.) Find the adapter which does have internet access (typically a wi-fi adapter), view **Properties**, and change **Sharing** permissions to allow internet sharing. From the drop-down menu choose the USB adapter for the BBB (this shows up as an Ethernet adapter--"Linux USB Ethernet/RNDIS Gadget"). This will force a change of the static IP of your PC, so go ahead and change that back (192.168.7.1 is default).

Optional step: change the network the BBB is on from 192.168.7.0 (/30) to 192.168.1.0 (/24). The latter network is the standard /24 LAN network, and it may be expected by certain routers. To do this, edit the `/etc/network/interfaces` file and change the `iface usb0 inet static` block to have the lines `address 192.168.1.2`, `netmask 255.255.255.0`, and `gateway 192.168.1.1`. After you restart the networking service (or restart the BBB), you will need to change the IP of your Virtual Ethernet Conenction to the BBB to 192.168.1.1.

Before the BBB can use this connection, it must have its default gateway configured. This is done with the command `sudo route add default gateway 192.168.7.1 usb0`. This command needs to be run every time the BBB restarts; see [Troubleshooting](BeagleBone-Black-Setup#troubleshooting) for details. (Note that the IP address of `192.168.7.1` can be swapped out if you decide to change the subnet of the BBB. I have it set to `192.168.1.1`, and my BBB's IP address is `192.168.1.1` with a /24 subnet mask.) Then, DNS needs to be set up. Open the file `/etc/resolv.conf`, and add two lines: `nameserver 8.8.8.8` and `nameserver 8.8.4.4`. These are the addresses of the Google DNS servers.

After restarting your networking service or your BBB, you should be able to `ping google.com`.

## VNC setup

*Note: This section was mostly taken from [this guide](http://inspire.logicsupply.com/p/vnc-connection.html).

Setting up VNC on the BBB allows us to access the desktop of the BBB remotely. This is more of a novelty since our workflow should be set up to debug through Visual Studio / Xamarin Studio itself, and not require directly interacting with the BBB.

Run `sudo apt-get install x11vnc` to install the VNC server on the BBB, and each time you want to start the VNC server, run:

`x11vnc -bg -o %HOME/.x11vnc.log.%VNCDISPLAY -auth /var/run/lightdm/root/:0 -forever`

You may want to make this a script and run it on startup, or just place it in an easily accessible directory (i.e. `~`) and run it when needed. The default port for VNC is **5900**, and this is the port a VNC viewer (i.e. UltraVNC) should connect to. (The IP is whatever the BBB was configured to; the default is **192.168.7.2** and the recommended is **192.168.1.2**. Do note: You *will* be able to connect to the BBB through (S)FTP by default. The IP addresses are the same as those listed above, the port is **22**, and the username:password is `debian:temppwd`.

## Device Tree config

In order to use GPIO on the BBB, you need to set up a *device tree* file. This is a file loaded on startup which defines what mode pins run in, as well as which ones are available for the system to use. Although [this](http://kilobaser.com/blog/2014-07-28-beaglebone-black-devicetreeoverlay-generator) is a wonderful website which will generate arbitrary device trees for the BBB, we will be using a "universal" device tree which exposes all of the pins on the BBB.

The device tree we will be using is [this one](https://github.com/cdsteinkuehler/beaglebone-universal-io), which also comes with a handy `config-pin` utility. In order to use it, download and `make` it (this should produce a number of `.dtbo` files. These are compiled versions of the corresponding `.dts` files. Copy these into the `/lib/firmware/` directory. Next, go to `/sys/devices/bone_capemgr.*/` (usually `8` or `9` depending on the BBB), and `echo` the name of the desired `.dtbo` file to `slots`. In our case, we will use `echo cape-universaln > slots`.

To get the device tree to load on startup, the `uEnv.txt` file needs to have a `capemgr.enable_partno=` line appended. To do this, execute the following list of commands, and after opening `uEnv.txt` add `capemgr.enable_partno=cape-universaln` to the end of the file (on the last line, *not* on a new line).

    mkdir /mnt/boot
    mount /dev/mmcblk0p1 /mnt/boot
    nano /mnt/boot/uEnv.txt

Just this alone, however, will cause an error with debian images. (See [here](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Loading_custom_capes).) In order to fix this, there is a startup script which enables custom device trees. Open `/etc/default/capemgr`, and modify it to include `CAPE=cape-universaln`.

---

## Troubleshooting

+ If on the Mac you can't see the BeagleBone when you plug it in via USB, you may have to add it manually in Network Preferences. To do that (may vary depending on model), go to Preferences > Network. Then, under the list on the left, click the +. Choose "Thunderbolt Bridge" as the Interface, and name it something sensible. Once you have the new service, set the "Configure IPv4" to "Manually", with IP address 192.168.7.1 and Subnet Mask 255.255.255.0. Click apply and pray to the deity of your choice.

+ For some reason it seems like `sudo route add default gw 192.168.X.1 usb0` needs to be run every time the BBB is restarted, even thought the `/etc/network/interfaces` file has been persistently modified.

+ On Windows, if you are connecting to the BBB not for the first time, you may need to change your IP from 192.168.1.1 to something else and back again to get DNS(?) to work.

+ There is no way to have time & date settings persist (a startup script to sync with a time server is necessary), because of this, websites with SSL certificates will all be marked as suspicious.

+ Debian distros do not come with `sudo` by default. You will have to `su root` and install `sudo`, but internet connectivity is needed for this.

+ Running `sudo apt-get update` once the internet works is probably a good idea.