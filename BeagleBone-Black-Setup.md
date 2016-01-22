### Table of Contents
* [[SD card image|BeagleBone-Black-Setup#sd-card-image]]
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

## VNC setup

Setting up VNC on the BBB allows us to access the desktop of the BBB remotely. This is more of a novelty since our workflow should be set up to debug through Visual Studio / Xamarin Studio itself, and not require directly interacting with the BBB.

**[This](http://inspire.logicsupply.com/p/vnc-connection.html) is a good guide for setting up VNC** on the BBB. UltraVNC Viewer has been tested and is known to work.

## Device Tree config

In order to use GPIO on the BeagleBone Black, there needs to be a device tree file set up on the BeagleBone. This is a file loaded on startup which defines what mode pins run in, as well as which ones are available to use later.

## Troubleshooting

If on the Mac you can't see the BeagleBone when you plug it in via USB, you may have to add it manually in Network Preferences. To do that (may vary depending on model), go to Preferences > Network. Then, under the list on the left, click the +. Choose "Thunderbolt Bridge" as the Interface, and name it something sensible. Once you have the new service, set the "Configure IPv4" to "Manually", with IP address 192.168.7.1 and Subnet Mask 255.255.255.0. Click apply and pray to the deity of your choice.