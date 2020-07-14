I only have the vaguest notion of what I'm doing...  Most of the design and code came from the following sources;

# GIT
I got started with git using this;
https://projects.raspberrypi.org/en/projects/getting-started-with-git/4

Wiki markdown hints are here;
https://help.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax

Removing the need to enter username & password every time I push;
https://stackoverflow.com/questions/8588768/how-do-i-avoid-the-specification-of-the-username-and-password-at-every-git-push

If you follow those instructions, don't forget to change the URL of the repo to a form that accepts SSH.  This is described in part 3 of the recommended answer.

Adding some kind of version number to the program; https://softwareengineering.stackexchange.com/questions/141973/how-do-you-achieve-a-numeric-versioning-scheme-with-git

# Hardware
The I/O part of the project is based on AB Electronics boards, for example this;
https://www.abelectronics.co.uk/p/54/io-pi-plus
This leads to pages on how to build their opto-isolator input board and relay output board

# tkInter
How to create multiple forms on a single tkInter window
https://stackoverflow.com/questions/7546050/switch-between-two-frames-in-tkinter
I used Brian Oakley's original answer and not the destroy/replace version proposed by Stevoisiak.  This is because I want to keep all the pages running and just select which one is displayed; I don't want only one to be working (the others being destroyed).

Implementing the scroll bar on the row I/O page is totally taken from here;
https://stackoverflow.com/questions/16188420/tkinter-scrollbar-for-frame

The colour names that tkInter allows can be viewed quite nicely here;
http://www.science.smith.edu/dftwiki/index.php/Color_Charts_for_TKinter

Getting text widget row count;
https://stackoverflow.com/questions/4609382/getting-the-total-number-of-lines-in-a-tkinter-text-widget

The pop up menu was based on this;
https://stackoverflow.com/questions/12014210/tkinter-app-adding-a-right-click-context-menu

# TCP/IP
The TCP/IP interface ideas came from a lot of places and experience from previous projects.  Here's the ones that I can find/remember;
* The basic idea of running a TCP server came from here;
https://pymotw.com/2/socket/tcp.html

* The idea for using ".after" to check if there's anything going on came from here;
https://stackoverflow.com/questions/459083/how-do-you-run-your-own-code-alongside-tkinters-event-loop

* The problem of checking the difference between no data and a client that closes was described and resolved using this;
https://stackoverflow.com/questions/16745409/what-does-pythons-socket-recv-return-for-non-blocking-sockets-if-no-data-is-r

* The problem of reusing the same TCP port directly after closing it was (basically) fixed using this;
https://stackoverflow.com/questions/6380057/python-binding-socket-address-already-in-use

  - The above only fixes the problem when a client disconnects...  There is a problem remaining regarding a naughty server that does not disconnect before I stop the program.  I fixed this in two parts but the basic idea is to get the server to close the connection with the client when the program is going to shut down...  Firstly you have to invoke a tkInter protocol when the program is going to close, then within that protocol you have to close all the open connections.  There is actually two key bits of information in that credit I quoted... Yes, do the REUSE thing _but_ also make sure you do it before you bind.

* The problem of accept blocking was fixed using this;
https://stackoverflow.com/questions/5308080/python-socket-accept-nonblocking
But note that I didn't use the select method...  I just plonked a setblocking () in the code before the accept.

  - This does not fix another problem that following an accept, the actual receive blocks.  I fixed that by just playing with the same technique above on the object created when the accept happens.

# General
I make extensive use of Xming which is [here](http://www.straightrunning.com/XmingNotes/) and on the same site are the instructions for loading up a RPi headless [here](http://www.straightrunning.com/XmingNotes/pixming.php)

There was a problem with setting locale which I fixed using [this](https://unix.stackexchange.com/questions/269159/problem-of-cant-set-locale-make-sure-lc-and-lang-are-correct)

https://learn.sparkfun.com/tutorials/how-to-run-a-raspberry-pi-program-on-startup#method-2-autostart

