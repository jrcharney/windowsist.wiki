# Welcome to the new Windowist Repository!

This repository has been re-purposed to take advantage of Ubuntu for Windows 10.

I highly, highly recommend you use this repository, not just because I made it, but because there are some important things you should know before you install all the windows versions of most of the software which will likely use the same software over and over again.

With Ubuntu for Windows you only have to install the Linux stuff **ONCE!** and save a ton of space on your hard drive.

I recommend using Ubuntu for Windows over Cygwin or MSYS because, as much as it pains the GNU folks who want us to use be totally committed to Free and Open-Source Software (FOSS), sometimes you just have to use a Windows or Mac.

If you are still commited to using the Windows versions of some open source software, which would be ideal if you are using any FOSS that uses a graphical user interface (GUI), I would recommend using [Chocolatey](https://chocolatey.org/) to install that stuff, and use the Windows Powershell. (Yes, I know. You still love `CMD.EXE`, and that is perfectly fine, but come on. It's the late 2010s. It's time for an upgrade.)

## Who is My Audience?
The audience I am speaking to in this should have Windows 10. It can be Home or Professional.  If you are using anything lower than that, I'm sorry, but our story ends here.

You do not need to install Cygwin or MSYS. I recommend that you don't, but if you have, that's no big deal.

You should not install any program that you want to use in the command line but has a GUI.  I know, you database fanatics are like "But I like using MySQL Workbench" or "I like using whatever that thing PostGRESQL uses." Trust me, you will get a lot farther using the command line or at very least a textual user interface.

Alternatively, you could use a Virtual Machine like [VirtualBox](https://www.virtualbox.org/) to establish a Linux environment, but it would not be part of the Windows environment. That is, nothing in the VM would be able to get out of the VM unless you probably made like a Dropbox in the VM and linked it to a Dropbox outside the VM.  I'm sure Oracle though about this, especially since you can copy and paste text between the outside environment and the inside VM.

There is also [Docker](https://www.docker.com/), but I'm still new to to that.  I guess it works like a VM but images are stored in the cloud?

## What Are My Goals?
* To use Linux naturally as you would on Windows.
* To eliminate the need for using a GUI in software that can, and does things, more effectively in a command line interface (CLI) or textual user interface (TUI).  "Hacker wizard magic": It get's the job done! :highfive:
* Make scripts that set up stuff painless, fun, and full of features!  Start here, and make it anywhere!
* Provide the kitchen sink.


***
If you want to read the old home page, see [[Old Home]]