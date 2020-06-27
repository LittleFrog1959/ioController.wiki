# Introduction
This section assumes that you wish to take a brand new RPi4 with its associated SD-Card and load up the operating system, applications and then configure for automated and unattended operation.  There are two versions of this process described below.  The first is "the old way" I used to use before I found [this way](http://www.straightrunning.com/XmingNotes/pixming.php).  The second method works "headless" and might be useful to you if you have a RPi pre-configured.

Once you've got the Operating System loaded and basically set up, there's a final bit of configuration required which is common to both method 1 and 2.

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

# Method 2:  "Headless"
## You will need
1. A built IO Controller including a RPi and SD-Card
1. (Optional) An account on GitHub
1. An internet connection
1. A RPi already running Rasbian
1. An SD Card reader that you can plug into the RPi
1. (Optional) Windows 10 computer with an SD-Card formatter app already loaded

# RPi OS customisation

## Static IP address

## Enable SSH

## Stop screen time out (if you want to!)

# Getting GitHub running

# Auto start the application on boot
