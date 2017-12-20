# Getting Started

There are a few things you should do when you get started:

1. Install [Chocolatey](https://chocolatey.org/) use this to install any Free and Open Source Software (FOSS) that requires a Graphical User Interface (GUI) for Windows.  Open [[Windows Powershell]] (not the "x86" version") as an Adminstrator and run this line.

```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

2. Add the optional features of installing Window for Ubuntu.  You will need to do more than just go to the Microsoft App Store to get the app. You also need to use Powershell as an Administrator to run this line.

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```
There is another way where you can do that by going into the Settings, but using the command line is more straightforward.

3. Restart your computer.  If you don't any you do the next steps, you may get a `0x80070003` error.

4. Go to the Microsoft Store App and in the search bar type "Ubuntu".  There should be an orange icon and the developer should be the creators of the Ubuntu Linux distribution Canonical Group Limited.  Anyone else is a fraud.

5. Install the Ubuntu app.

6. Open the app.  The first time you open it you will be asked a few questions, of which you should answer them with the information you already have.

7. First question may ask if you understand the terms of service. Type `y` for yes. and press Enter.
8. Second question will ask you to choose a UNIX user name.  I highly recommend using the username that appear as part of your `C:\Users\%USERNAME%` path.  You can use `CMD.EXE` and enter `echo %USERNAME%` to find it.  Use that as your username.
9. Third and final question will ask you to choose a password. I highly recommend using the password you use to log in to Windows with.  However, if you are paranoid, you may use a different password.  Just be sure to remember that password.  You will be asked to enter your password twice, the second time to confirm the first time.

10. Upgrade and Update your distribution.  Take note of what the name is of the distribution. When I wrote this page, it was Xenial.

```
sudo apt update && sudo apt upgrade
```

11. Clone this repo!
```
mkdir /mnt/c/Users/$username/Repositories/jrcharney
cd /mnt/c/Users/$username/Repositories/jrcharney
git clone https://github.com/jrcharney/windowsist
```

TODO: finish this area

## Things you should always do
* **If you install software with [[Chocolatety]], ALWAYS do it as an Administrator.** You will need to use Powershell as an Administrator so you can install any FOSS with Chocolate.

## Things you should NOT do
* **Do NOT join Windows Insider.** In 2016, if you wanted to use Ubuntu for Windows, you needed to sign up for Windows Insider which meant using the beta version of Windows 10, and being hassled every few days to upgrade Windows as well as putting up with bug.  As of 2017, YOU DO NOT NEED TO DO THAT ANYMORE!  Windows Insider is more for bleeding edge developers, and even though I am a programmer, I don't use Microsoft Visual Code/Studio/whatever-they-call-themselves-now.