### **Getting Started with BeagleBone Black**

This tutorial will show you how to:

**1. Talk to BBB through USB in Windows 7**

**2. Use VirtualBox with Ubuntu 14.04 with BBB**

**3. Install toolchain and Cross-Compiler for Eclipse**

**4. Workarounds**

## 1. Talk to BBB through USB in Windows 7

Connect your BBB to USB. The BBB have a static ip-adress of:
192.168.7.2 Port:22 (default)
You should be able to "ssh" into it using Putty (for example)

Log in as root and hit enter for blank password. Type following:
route add default gw 192.168.7.1
To connect through your PC, then:
echo "nameserver 8.8.8.8" >> /etc/resolv.conf

Go to Windows -> Network and sharing -> Adapter settings
Properties on your adapter to internet, and "Allow sharing.."

Now you should be able to use internet from your BBB.

## 2. Use VirtualBox with Ubuntu 14.04 for BBB

Install VirtualBox and download the image for Ubuntu 14.04.
You can follow this link:
http://www.wikihow.com/Install-Ubuntu-on-VirtualBox

After it is up and running, make sure to install the guest addition by:
Selecting Devices -> Install Guest Additions
or: sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11
(This will also help you to resize the virtual box window.)

And extension-pack from:
https://www.virtualbox.org/wiki/Downloads

Use filter for your BBB on USB to use it in VB, from VB main page:
Settings -> USB -> Add filter (choose your BBB)

If you can't see any USB devices, find corr. USB/COM connection in device manager
and create a new filter with following information (it's enough).
Supply-ID
Product
Version

Add yourself to the usergroup vboxsf or vboxuser by:
sudo usermod -a -G vboxusers $USER

Now you should be able to use BBB on your virtual machine!
ssh root@192.168.7.2

Use a ethernet cable if you can't get internet trough your BBB -> VB -> PC!!!

## 3. Install Toolchain and Cross-Compiler for Eclipse

Make sure you have g++ installed on BBB.
It should be enough with g++ and gcc latest versions.

Install your toolchain in Ubuntu:
$ sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf

Note: Use hard-float due to existing FPU on BBB.

To install Eclipse CDT to cross-compile i suggest you follow the video:
https://www.youtube.com/watch?v=vFv_-ykLppo

It will guide you all the way from setting up Eclipse, open a SSH
from it, compiling your program locally and copy over the executable to target.
This works pretty neat.

## 4. Workarounds

- I didn't got the USB working at first on my VB, I tried all the possible ways, 
and finally I found that I had to delete a specific REGISTER_KEY in Windows
that seemed to block my connection, see:
https://forums.virtualbox.org/viewtopic.php?f=6&t=39104

- Update to todays date:
ntpdate -b -s -u pool.ntp.org  / confirm by uname -a

- Unmount USB from media/usb
If VB claims it's already mounted when you plug it.

- Turn on/off your LEDS by:
echo 1 > /sys/class/leds/beaglebone::usr3/brightness
echo 0 > /sys/class/leds/beaglebone::usr3/brightness
And more interesting things under "sys/.."

- Place boot scripts in
etc/init.d/rc.local

- To share internet connections in Linux
sudo su
// where wlan0 is internet facing interface, eth5 is the BeagleBone USB connection
ifconfig eth5 192.168.7.1
iptables --table nat --append POSTROUTING --out-interface wlan0 -j MASQUERADE
iptables --append FORWARD --in-interface eth5 -j ACCEPT
echo 1 > /proc/sys/net/ipv4/ip_forward

- To flash your BBB
http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Flashing_eMMC