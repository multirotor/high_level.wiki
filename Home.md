### **Getting Started with BeagleBone Black**

This tutorial will show you how to:

``# 1. Talk to BBB through USB in Windows 7

``# 2. Use VirtualBox with Ubuntu 14.04 with BBB

``# 3. Install toolchain and Cross-Compiler for Eclipse

``# 4. Program Hello World

## 1. Talk to BBB through USB in Windows 7

Connect your BBB to USB. The BBB have a static ip-adress of:
192.168.7.2 Port:22 (default)
You should be able to "ssh" into it using Putty, download it from:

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

And extension-pack from:
https://www.virtualbox.org/wiki/Downloads

Use filter for your BBB on USB to use it in VB, from VB main page:
Settings -> USB -> Add filter (choose your BBB)

Add yourself to the usergroup vboxsf or vboxuser by:
sudo usermod -a -G vboxusers $USER

Now you should be able to use BBB on your virtual machine!
ssh root@192.168.7.2

``# 3. Install Toolchain and Cross-Compiler for Eclipse

Make sure to have a proper toolchain for your BBB.

Install your toolchain:
$ sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf

Note: Use hard-float due to the internal FPU besides the CPU.

You may also need:
binutils-arm-linux-gnueabi or binutils-arm-linux-gnueabihf

Install eclipse:
sudo apt-get install eclipse eclipse-cdt






Guest addition by using 