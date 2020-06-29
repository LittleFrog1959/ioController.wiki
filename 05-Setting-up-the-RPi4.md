# Introduction
This section assumes that you wish to take a brand new RPi4 with its associated SD-Card and load up the operating system, applications and then configure for automated and unattended operation.  There are three versions of this process described below.
* The first is "the old way" I used to use before I found [this way](http://www.straightrunning.com/XmingNotes/pixming.php).
* The second method works "headless" and might be useful to you if you have a RPi pre-configured.

Once you've got the Operating System loaded and basically set up, there's a final bit of configuration required which is common to both method 1 and 2.

* Finally I've included a third option which saves on download time because it simply copies one SD-Card to another...  So it's only any use when you have used one of the other methods first.  I got this method from [here](https://computers.tutsplus.com/articles/how-to-clone-your-raspberry-pi-sd-cards-with-windows--mac-59294) and you might want to check that out if you can't understand my short-form way of writing.

# Method 1:  The old way...
This is the method I used for years before I figured out how to do it "smarter".

## You will need
1. A built IO Controller including a RPi and SD-Card
1. (Optional) An account on GitHub
1. An internet connection
1. A PC running Windows 10.  It must have an SD Card slot.  You can use Linux but I don't know some of the commands to use.
1. SD-Card formatter
1. Win32 Disk Imager
1. A USB keyboard and mouse

## Setting up the SD-Card
1. Pop the SD-Card into the PC
1. Format the SD-Card using the formatter
1. Get Raspberry Pi OS.  I got it from [here](https://www.raspberrypi.org/downloads/raspberry-pi-os/)  There are a number of versions...  I simply got the biggest which seemed to have everything a young person could want from an operating system.
1. Unzip the file you just got and save to the desktop. This should be a .IMG file.
1. Copy the .IMG file to the SD-Card using the Disk Imager
1. Remove the SD-Card

## RPi OS basic set up
1. Connect the USB keyboard and mouse to the RPi4
1. Pop the SD-Card into the RPi4 and power up
1. Follow the on-screen prompts to configure the basic settings.  I didn't bother with WiFi but you can if you wish.
1. Please make sure that you allow the operating system to complete all it's updates
1. Once this is complete, you need to move to the section below titled 'RPi Customisation'

# Method 2:  "Headless"
## You will need
1. A built IO Controller including a RPi and SD-Card
1. (Optional) An account on GitHub
1. An internet connection
1. A RPi already running Rasbian
1. An SD Card reader that you can plug into the RPi
1. (Optional) Windows 10 computer with an SD-Card formatter app already loaded

I need to declare that this is a total copy of [this](http://www.straightrunning.com/XmingNotes/pixming.php).  All errors and omissions are my fault :).

## Format the SD-Card
The first step is optional.  You might want to format the SD-Card before starting the process.  I do this using a Windows 10 computer which is equipped with an SD-Card reader.  Insert the card and fire up Windows File Explorer.  Right click the SD-Card (it's drive F: on my machine) and then select "Format".  Make sure you select "FAT32" as the file system then proceed with the format operation.  You are selected FAT32 simply so the device is ease to spot later in the process.  Once the format is complete, you can leave the Windows 10 computer alone.

## Get the Operating System
Turning to an existing RPi, start up your browser and get hold of the Operating System you want to use.  I get mine from HERE and I simply pick the biggest one which is not very clever!

Once it's loaded, you should have a file in your Download directory called something like;
```
2019-07-10-raspbian-buster-full.zip
```
Using a command line session, create a directory to work from and then expand the zip file as follows;
```
cd ~
mkdir os
cd os
cp ~/Downloads/2019-07-10-raspbian-buster-full.zip .
unzip 2019-07-10-raspbian-buster-full.zip
```
This takes a few minutes.

## Copy the OS to the SD-Card
Now you need to connect your SD-Card reader to a USB port on the RPi.  Once it's connected, find out what device it got loaded as using the following;
```
sudo fdisk -l
```
Look for an entry like this;
```
Disk /dev/sdb: 29.7 GiB, 31914983424 bytes, 62333952 sectors
Disk model: MassStorageClass
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x500a0dff
```
The important bit is "/dev/sdb".  Notice how the type is "dos"...  If it's not, then you've got the wrong device.  Be careful here because you could destroy your existing RPi configuration if you get it wrong.

Or if you are using a brand new San-Disk I sometimes see this;
```
Device     Boot Start       End   Sectors   Size Id Type
/dev/sdb1       32768 249737215 249704448 119.1G  7 HPFS/NTFS/exFAT
```
Again the important bit is to see something like /dev/sdb1 or maybe /dev/sdc1.

Just in case the SD-Card is mounted, un-mount the it as follows;
```
sudo umount /dev/sdb
```
This might error with "...not mounted" but don't worry.

Now load the Operating System using the following;
```
sudo dd bs=4M if=2019-07-10-raspbian-buster-full.img of=/dev/sdb
```
This will take about 15 minutes and should complete with a statement like this;
```
1534+0 records in
1534+0 records out
6434062336 bytes (6.4 GB, 6.0 GiB) copied, 425.321 s, 15.1 MB/s
```
Now issue the following command;
```
sync
```

_It's really important to disconnect the card reader and reconnect it._

## Setting the IP address and host name
The next bit only needs to be completed once.  You're going to mount different parts of the Operating System.  This requires a directory called /media/external.  It's likely that 'media' already exists, but you will have to create 'external' using the following;
```
sudo mkdir /media/external
```
Then mount the main Operating System partition using the following;
```
sudo mount -t ext4 /dev/sdb2 /media/external
```
And move to the correct directory using;
```
cd /media/external/etc
```
We need to edit a couple of files as follows;
```
sudo nano dhcpcd.conf
```
The following table explains host names and IP addresses used in my network, you'll have to change this to match your environment;
|Host name|IP Address|
|----|----|
|ioController1|192.168.1.61|
|ioController2|192.168.1.62|
|ioController3|192.168.1.63|
|ioController4|192.168.1.64|
|testController|192.168.1.65|

Add this to the bottom of the file;
```
interface eth0
static ip_address=192.168.1.61/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
```

Save the file and exit the editor (^X Y <RETURN>for me)

Now fix the host name in two places as follows;
```
sudo nano hosts
```
Change this line;
```
127.0.1.1      raspberrypi
```
To look like this;
```
192.168.1.61    ioController1
[Change IP address and host name as per the table above]
```
Save and exit.

Now we need to do a simple change;
```
sudo nano hostname
```
Delete the contents of the file and replace with;
```
ioController1
[Change the host name as per the table above]
```
Save and exit.

OK, we're done with that partition so un-mount it as follows;
```
cd ~
sudo umount /media/external
```

## Enable SSH
We can simply enable SSH here (repeated below just in case you don't do it now).
```
sudo mount -t vfat -o umask=000 /dev/sdb1 /media/external
cd /media/external
sudo touch ssh
```
Get back to safety and un-mount the boot partition as follows;
```
cd ~
sudo umount /media/external
```
That's it!  Remove the SD-Card reader and pop the SD-Card into the new RPi4.

## Updating the OS
Power up and let the RPi boot. You should be able to ping it and also use puTTY to get an SSH session with it.

Assuming that you have the Touch Screen connected, you will see the X Desktop and a warning message about SSH / passwords.  Ignore this.

Use puTTY to start a command line session with the new machine.  You need to log in as 'pi' with a password of 'raspberry'.

Update and upgrade your software using the following;
```
sudo apt-get update
sudo apt-get upgrade
```
## Fixing the locales
This is just such a pain.  Without this step, I get loads of locale errors...  It's a fiddle, but worth doing.

Edit the enabled locales using the following;
```
sudo nano /etc/locale.gen
```
Remove the leading '#' from the following lines;
```
en_GB ISO-8859-1
en_GB.UTF-8 UTF-8
en_US ISO-8859-1
en_US.UTF-8 UTF-8
```
Save and exit.  Then run the following;
```
sudo locale-gen
```
## Configuring the OS
We need to tweak some standard settings.  Enter;
```
sudo raspi-config
```
Go through the following set up actions;
* Change the user password (I used 'pi')
* Localisation options, change keyboard layout DOES NOT WORK!!!
* Interfacing options, enable I2C
* Advanced options, Expand file system
* Update
* Finish

Now reboot the computer using;
```
sudo reboot
```

## Loading and configuring the X display manager
Now load the X display manager using;
```
sudo apt-get install xdm
```
During installation you need to select 'xdm' as the display manager

Now you need to amend a couple of X configuration files as follows;
```
sudo nano /etc/X11/xdm/xdm-config
```
Then search (using ^W) for the following text;
```
DisplayManager.requestPort:
```
And insert a leading '!' so the line looks like this;
```
!DisplayManager.requestPort:    0
```
Save and exit

Now use this command line to update the other file;
```
sudo nano /etc/X11/xdm/Xaccess
```
Search for the following text
```
#any host can get a login window
```
And add a '#' to the start of the line so it looks like this;
```
#*                                      #any host can get a login window
```
Save and exit.

Now enter the following;
```
sudo service xdm start
sudo apt-get install x11-apps
```
Finally enter the following to create a new file;
```
nano ~/.Xdefaults
```
And add this to it
```
*customization:-color
```
Save and exit.

Now copy that file to the root home directory using;
```
sudo cp .Xdefaults /root
```

That's the basic process complete.

# RPi OS customisation
Some of these steps have already been covered if you used 'Method 2' but are repeated here just in case you need to use them some time after the initial installation.

## Static IP address
We need to edit a couple of files as follows;
```
sudo nano dhcpcd.conf
```
The following table explains host names and IP addresses used in my network, you'll have to change this to match your environment;
|Host name|IP Address|
|----|----|
|ioController1|192.168.1.61|
|ioController2|192.168.1.62|
|ioController3|192.168.1.63|
|ioController4|192.168.1.64|
|testController|192.168.1.65|

Add this to the bottom of the file;
```
interface eth0
static ip_address=192.168.1.61/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
```

Save the file and exit the editor (^X Y <RETURN>for me)

Now fix the host name in two places as follows;
```
sudo nano hosts
```
Change this line;
```
127.0.1.1      raspberrypi
```
To look like this;
```
192.168.1.61    ioController1
[Change IP address and host name as per the table above]
```
Save and exit.

Now we need to do a simple change;
```
sudo nano hostname
```
Delete the contents of the file and replace with;
```
ioController1
[Change the host name as per the table above]
```
Save and exit.

## Enable SSH
Enter the following from a command line session;
```
sudo raspi-config
```
Then select;
* Interfacing options
* Enable SSH
* Finish

## Stop screen time out (if you want to!)
Fire up a command line interface (like puTTY) and enter the following;
```
sudo nano /etc/xdg/lxsession/LXDE/autostart
```
Add the following to the bottom of the file;
```
@xset s noblank
@xset s off
@xset -dpms
```
Save and exit.

The change takes effect once the machine is re-booted so enter the following if you want to do that now;
```
sudo reboot
```
# Getting GitHub running
Git comes pre-loaded with the Operating System which makes things a little easier....  That said, there is plenty to go wrong so hang on to your hat...

There are two scenarios described below;
Loading up a development environment.  You only need this if you're actually going to be changing the code
Cloning the code from Git.  You need this if you're just going to be loading and using the software

## Development environment

## Clone
This is fairly simple...  Start up a Command Line Interface and enter the following;
```
cd ~
git clone https://github.com/LittleFrog1959/ioController.git
```
That should complete without error.

Then you can make the ioController program run using the following;
```
cd ioController
python3 ioController.py
```
You might want to make python 3 the default version of python...  To do that, use the instructions below.  If you do this, then just enter the following to start the program;
```
cd ioController
python ioController.py
```
# Making Python 3 the default version
The ioController program is written in Python 3 but Python 2 is the default.  To change this over, follow these instructions.

Start a Command Line Interface and enter the following;
```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10
```

# Auto start the application on boot
Start a Command Line Interface and enter the following;
```
cd ~
mkdir .config/autostart
nano .config/autostart/ioController.desktop

Copy in the following text into the file;
```
[Desktop Entry]
Type=Application
Name=ioController
Exec=/usr/bin/python ~/ioController/ioController.py
```
# Method 3:  Cloning SD-Cards
Once you have a working SD-Card, it's an easy matter to clone them.  You'll need;
1. A built IO Controller including a RPi and SD-Card
1. A PC running Windows 10.  It must have an SD Card slot.  You can use Linux but I don't know some of the commands to use.
1. Win32 Disk Imager

## Formatting the SD-Card

