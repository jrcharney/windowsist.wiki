**Cygwin** is a set of tools for doing Linux stuff on Windows.  It is not a way to get Linux binaries to run on Windows.  If you want a Linux program to run on Windows in Cygwin, you'll need to compile it from source.  Considering not every mirror for Cygwin binaries is up to date, compiling software from source is recommended, but I'll provide a list of stuff you should compile from source in Cygwin and some things you should just download as binaries later in this article.

## What happened to using the Windows version of stuff to work with Cygwin?
I'll admit, I really _REALLY_ wanted to get [[Strawberry Perl|Perl]], [[Python]], [[Ruby]], and [[Vim]] to work for Cygwin without needing to install it again for Cygwin.  I'm no fan of installing packages from Binaries as the distributors never seem to update their as repositories promptly as they should.  Cygwin still has Perl 5.14.  Perl 5.20 is the latest stable release.

## Why not use a wrapper?
Tried that. It didn't work. Especially in a 64-bit machine.  It still stalls doing nothing.

## Why Cygwin instead of MSYS?
Everything breaks in MSYS.  There's always something that never seems to work right.

## Why Cygwin over a [[Virtual Machine]]?
A VM is OK. But I'm still new to the concept.  That and at the time of this writing, I don't have any spare storaage devices to actually place with VM stuff. (Blame it on the people in the computing industry who though toxic glues would be lighter than using screws and that 64GB is the most amount of storage anyone will ever need on a quad core computer.  They must have been high on that glue!)

I'll eventually get back into VM and [[Portable Apps]] later.

## Getting Started

### Download the Cygwin Installer
The first step to this process is to download the Cygwin installer.  If you have a 32 bit machine, download [setup-x86.exe](https://cygwin.com/setup-x86.exe) or if you have a 64-bit system, download [setup-x86_64.exe](https://cygwin.com/setup-x86_64.exe).  For the sake of this article, I'll just talk about the `setup-x86_64.exe` program.  The same instructions should work for `setup-x86.exe`. YMMV.

If you are not sure which System type you have, you can view the system information by pressing `Window + Pause/Break` and then looking at the "System type" in the System section.  It will tell you if you have a 32-bit or 64-bit operating system.

Save it to your Downloads directory.

### Keep the installer handy
You'll need to use the Cygwin installer plenty of times when you need to download new binaries or upgrade existing ones.  Open up the File Explorer and go to the Downloads directory.  From there, right click on the Cygwin `setup-x86_64.exe` installer.

Create a desktop shortcut to the `setup-x86_64` installer. Right click on the icon, select `Send to...` then select `Send to Destktop (create shortcut)`.

### Find a good mirror
Let's get some quick steps out of the way:

1. Open `setup-x86_64.exe` using that desktop shortcut.  User Account Control will prompt you if you want to let `setup-x86_64.exe` run.  Say Yes.
2. The next screen is a splash screen explaining what Cygwin is. If this is your first time using Cygwin, read it.  Press Next.
3. Choose A Download Source. Select "Install from the internet".  Always do this if you are downloading binaries. Press Next.
4. Select the root install directory. Cygwin will be installed at `C:\cygwin` (32-bit) or `C:\cygwin64` (64-bit).  Unless you have an alternative drive to store Cygwin on, you'll want to install it here.  Cygwin isn't a portable application, so it is recommended to install it on the `C:` drive.  I prefer to install it at the default location, thus I'm going to leave it as `C:\cygwin64`.  While it is highly recommended that you install for `all users`, you can install Cygwin for just yourself (`Just Me`).  Since I'm the only user on this computer, I will select `all users` and then press Next.
5. Select local package directory.  This directory is where Cygwin will download the installation files for the binary programs. You should keep them on your harddrive so that Cygwin can track your software binaries.  The default location is your Downloads directory (`C:\Users\%USERNAME%\Downloads`).  I recommend leaving it as is. Press Next.
6. Select your Internet connection.  Unless you have some special setup, selecting the default option `Direct Connection` should be fine. Press Next.
7. Chose a download site.  Here you are presented with a list of mirror, websites where the binary and source packages are held.  I would recommend a website that starts with `http:` rather than `ftp:`.  Up until recently, I had used the Georgia Tech server for a mirror, but I recently saw a prompt saying that Cygwin wasn't using that one anymore.  If that happens, use a different mirror.  I'm using `http://mirrors.go-parts.com/`.  You should try to use the same mirror every time.  You learn why quick when your Download directory is full of folders like `http%3a%2f%2fmirrors.go-parts.com%2fcygwin%2f`, which are created whenever you use a new mirror.  But it doesn't hurt to browse around and find the right mirror.  I'll explain after this list is complete.  Select the mirror you want to use and press Next.
8. First time installers will find several items already selected for them.  In the "Install these from Binary" section, I have the initial list of things you should and should not install.  You can pick other packages if you want. But as a personal preference, I like to install some things from source, especially since most mirrors will not have the most up to date binaries for other things.  Remember, with Cygwin, you can install Linux software FROM SOURCE, but there is an order on how to do this.  I'll explain some of that order in the "Install these from Source" section.  Select the times in the "Install these from Binary", then press Next.
9. If another prompt shows up telling you should install more packages that the items you've selected rely on, browse through the list.  If any of them are in the "Install these from Source" sections, you have two options, press Back to cancel the operation, or press Next and install slightly older version of the binary.
10. When the installation is complete


### Find a Good Mirror (for real this time)
Considering that Cygwin was designed to compile GNU/Linux applications to run on windows, and that GCC, the GNU Compiler Collection, is used for just about everything, you need to find a mirror that has the latest version of GCC as a binary. Check the [GCC website](https://gcc.gnu.org/) and look in the "Release Series and Status" section.  As of this writing, GCC 4.9.2 is the latest stable release.  Cygwin should have a binary 4.9.2-3 or something like that in the mirrors repository (or repo).  If the repo has 4.8 or less, don't download it.

We need to get GCC from binary in this case because it is either impossible to compile GCC without GCC, or I haven't quite figure out the order of operations yet that makes everything work.

### Install these from Binary
TODO: Figure out the heirarchy of these packages, that is which packages depend on which packages.

* `_autorebase` - (Base) Incremental autorebase script
* `alternatives` - (Base) A tool for managing package conflicts
* `base-cygwin` - (Base) Initial base installation helper script
* `base-files` - (Base) A set of important system configuration and setup files.
* `bash` - (Base, Shells) The GNU Bourne Again SHell
* `binutils` - (Devel) GNU assembler, linker, and similar utilities
* `bzip2` - (Archive) BZip file de/compressor
* `ca-certificates` - (Net) CA root certificates
* `coreutils` - (Base) GNU core utilies (includes fileutils, sh-utils, and textutils)
* `curl` - (Net) Multi-protocol file transfer tool
* `cygutils` - (Base) A collection of simple utilies (core collection)
* `cygwin` - (Base) The UNIX emulation engine
* `cygwin-devel` - (Devel) Core development files
* `dash` - (Base, Shells) Dash shell
* `editrights` - (Base) Alter Windows user rights and privileges from command line.
* `file` - (Base) A utility for determining file types
* `findutils` - (Base) Utilities for finding files--find, xargs, locate, updatedb
* `gawk` - (Base, Interpreters) GNU awk, a pattern scanning and preocessing language
* `gcc-core` - (Devel) GNU Compiler Collection (C, OpenMP)
* `getent` - (Base) Get entries from Name Service Switch libraries
* `grep` - (Base) Search for regular expression matches in text files
* `groff` - (Text) GNU roff formatter
* `gzip` - (Base) The GNU copression utility
* `hostname` - (Base) Show host name, domain name, or network address
* `info` - (Base) GNU documentation viewer
* `ipc-utils` - (Base) XSI IPC maintainance utilities
* `less` - (Text) A file pager program, similar to more(1)
* `libargp` - (Devel, Libs) Interface for parsing command line arguments
* `libatomic1` - (Libs) GCC C11/C++11 locked atomics runtime library
* `libattr1` - (Admin, Libs, System) Shared lib for managing filesystem extended attributes
* `libblkid1` - (Libs) Block device ID library (runtime)
* `libbz2_1` - (Archive) BZip file de/compressor
* `libcloog-isl4` - (Devel, Libs) CLooG Chunky Loop Generator (runtime)
* `libcom_err2` - (System) Common error description libary (runtime)
* `libcrypt0` - (Libs) Encryption/Decription utilty and library
* `libcurl4` - (Libs) Multi-protocol file transfer library (runtime)
* `libdb5.3` - (Database) Oracle Berkeley DB
* `libexpat1` - (Libs) Expat XML parser library (shared library)
* `libffi6` - (Libs) Portable foreign function interface library
* `libgcc1` - (Libs) GCC C runtime library
* `libgdbm4` - (Libs) GNU dbm implementation
* `libgmp10` - (Libs, Math) Library for arbitrary precision arithmetic (C runtime)
* `libgomp1` - (Libs) GCC OpenMP runtime library
* `libgssapi_krb5_2` - (Libs) Kerberos reference implementation GSS-API library
* `libguile17` - (Interpreters) GNU Scheme interpreter library
* `libiconv` - (Libs) Unicode iconv() implementation
* `libiconv2` - (Libs) Unicode iconv() implementation
* `libidn11` - (Libs) International Domain Name library (runtime)
* `libintl8` - (Libs) GNU Internationalization runtime library
* `libisl10` - (Libs) Integer Set Library (runtime)
* `libk5crypto3` - (Libs) Kerberos reference implementation crypto library
* `libkrb5_3` - (Libs) Kerberos reference implementation library
* `libkrb5support0` - (Libs) Kerberos reference implementation support library
* `libltd7` - (Devel) Libtool dynamic library loader (runtime)
* `liblzma5` - (Libs) LZMA de/compressor library (runtime)
* `libmetalink3` - (Libs) Metalink XML parser library
* `libmpc3` - (Libs, Math) C library for multiple-precision floating-point computations with exact rounding (runtime)
* `libmpc4` - (Libs, Math) A library for multiple-precision floating-point arithmetic with exact rounding (runtime)
* `libcursesw10` - (Libs) Terminal display library
* `libopenldap2_4_2` - (Libs, Net) Lightweight Directory Access Protocol suite (runtime)
* `libopenssl100` - (Base, Libs) A general purporse cryptography library with TLS implementation
* `libp11-kit0` - (Libs) PKCS#11 module library
* `libpcre1` - (Libs) Perl Compatible Regular Expression UTF-8 runtime
* `libpipeline1` - (Libs) C library for manipulating pipelines of subprocesses - runtime.
* `libquadmath0` - (Libs) GCC Quad-Precision Math runtime library
* `libreadline7` - (Base, Libs) GNU readline and history libraries (runtime)
* `libsasl2_3` - (Utils) The Cyrus SASL API implementation (Runtime library and Daemon)
* `libsmartcols1` - (Libs) Tabular data formatting library (runtime)
* `libssh2_1` - (Net) SSH2 protocol library
* `libssp0` - (Libs) GCC Stack-Smashing Protection runtime library
* `libstdc++6` - (Libs) GCC C++ runtime library
* `libtasn1_6` - (Libs, Net) ASN.1 library (runtime)
* `libuuid1` - (Libs) Universally Unique ID library (runtime)
* `login` - (Base) Sign on to a system
* `lynx` - (Web) A text-based Web Browser
* `make` - (Devel) The GNU version of the 'make' utility
* `man-db` - (Base) Man page viewer
* `mintty` - (Base, Shells) Terminal emulator with native Windows look and feel
* `openssl` - (Base, Net) Utilities from the general purpose cryptography library with TLS implementation
* `pk11-kit` - (Libs) PKS#11 module tool
* `pk11-kit-trust` - (Libs) PKS#11 module library
* `popt` - (Libs) Library for parsing cmdline parameters - docs and development
* `rebase` - (Base, System, Utils) Utilities for rebasing DLLs to load at alternate addresses
* `run` - (Base) Launch cmdline programs with hidden console
* `sed` - (Base) The GNU sed stream editor
* `tar` - (Base) A GNU file archiving program
* `terminfo` - (Base) Terminal capability database
* `tzcode` - (Base, System) Time Zone Database
* `util-linux` - (Base) Collection of basic system utilities
* `vim-minimal` - (Base) Minimal Vi text editor
* `w32api-headers` - (Devel) MinGW-w64 Windows API headers for Cygwin
* `w32api-runtime` - (Devel) MinGW-w64 Windows API import libraries for Cygwin
* `which` - (Base) Prints out full path of executables
* `windows-default-manifest` - Default Windows application manifest
* `xz` - (Archive) LZMA de/compressor
* `zlib0` - (Libs) Gzip de/compression library (runtime)

Remeber, GCC should be installed from binary.

One of the things I couldn't believe was not selected by default was the `make` program.  This is important for the next section.

We really have not choice with the vim-miminal package. But you can install vim from source.

### Install these from Source
I put all of these files into a directory inside Cygwin system, `~/Software`. So `mkdir Software` if this folder does not exist then `cd Software`.

There are a few commands I like to use to download and install things:
* `curl -SLO $url_of_package` - Download the package
* `tar -xv${c}f $package` - where `${c}` is one of three common options based on the file extension that the `$package` uses: `z` for `.tar.gz` or `.tgz`, `j` for `.tar.bz2` or `tbz2`, or `J` for `.tar.xz`.
* `unzip $package` if a `$package` ends with `.zip`
* `curl -SL $url_of_package | xv${c}` is a combo of the first two commands.  This type of combo is called a pipe.
* `curl -SL $url_of_package | unzip` should do the first and third commands together.
* `./configure && make && make install` - The general sequence for installing software from source in a `$package`'s extracted directory.  This varies now because of new software like CMake and sometimes people not following the rules. On Linux, the `make install` part would be `sudo make install` as it would require adminstrator access to installl the software in the `/usr/local` directory.  Not so with Cygwin.

With all that said, we should know the rules of the game.

In this section, there is an order on how to do this.  Start from the beginning, then go downward.
* **Perl 5.20** - Since my plan of installing Strawberry Perl didn't work out as well as I had planned, here are the instructions for installing Perl 5.20
  1. `cd ~/Software`
  2. `curl -SL http://www.cpan.org/src/5.0/perl-5.20.2.tar.gz | tar xvz`
  3. `cd perl-5.20.1`
  4. `./Configure -des -Dprefix=/usr/local`
  5. `make && make test && sudo make install`
  6. `cd ..`
* **Pipe Viewer** (`pv`) isn't really mandatory, but is is convenient to have.  `pv` lets you use a progress bar in leu of some other method to view the progress of a task, but it must be piped between two processes.
  1. `cd ~/Software`
  2. `curl -SL http://www.ivarch.com/programs/sources/pv-1.6.0.tar.bz2 | tar xvj`
  3. `cd pv-1.6.0`
  4. `./configure && make && make install`
  5. `cd ..`

TODO: Things didn't go so well for this part. Working the bugs out.

* **tmux** is must have!  It is a terminal multiplexer.  You need to download `libevents` and `ncurses` to get it to work. This item is higher up on this list so that while something is installing you can use `tmux` to do something else.
  1. `cd ~/Software`
  2. `curl -SL http://downloads.sourceforge.net/project/levent/libevent/libevent-2.0/libevent-2.0.22-stable.tar.gz | tar xzv`
  3. `curl -SL http://invisible-island.net/datafiles/release/ncurses.tar.gz | tar xzv`
  4. `curl -SL http://downloads.sourceforge.net/tmux/tmux-1.9a.tar.gz | tar xzv`
  5. `cd libevent-2.0.22-stable/`
  6. `./configure && make && sudo make install`
  7. `cd ../ncurses-5.9/`
  8. `./configure && make && sudo make install`
  9. `cd ../tmux-1.9a/`
  10. `./configure && make && sudo make install`
  11. `cd ..`
* **cmake** is another `make` program, only instead of `./configure && make && make install`, `cmake` wants you to do this in a directory called `build` that is, you need to `mkdir build && cd build; ../configure && make && make install` when compiling.  `cmake` requires the `ncurses` library, thus installing `tmux` first would be ideal.  I don't know why it wan't a FORTRAN compiler.  I'd like to forgo that if I can. (Who still uses FORTRAN?!)
  1. `curl -SL http://www.cmake.org/files/v3.2/cmake-3.2.1.tar.gz | tar xvz`
  2. `cd cmake-3.2.1`
  3. `./configure && make && make install

* **weechat**, IRC client. Basically Tech Support during daylight hours (in America).  Hexchat sucks as bad as Xchat.  Alternatively, you could install IRSSI, but weechat has a few more features.  We will use `weechat-ncurses`, so it probably would be smart to install `tmux` first.  Weechat also needs `cmake`.
  1. `cd ~/Software`
  2. `curl -SL https://weechat.org/files/src/weechat-1.1.1.tar.bz2 | tar xvj`
  3. `cd weechat-1.1.1`
  4. `./configure && make && make install`
  5. `cd ..`

TODO: This item is still being worked on.

* **Python 3.4.3** - As much as the Python guys are trying to drag folks kicking and screaming away from Python 2.7.9, most Linux distros are still stuck in Python 2.  But the better books on Python are written about Python 2.  Why the books for Python 3 aren't written as nice is either bad editing or bad guidance.  Python has some bugs that need to be addressed with Cygwin. Which is probably why it's not higher up on the list.  (It could be.)
  1. `cd ~/Software`
  2. `curl -SL https://www.python.org/ftp/python/3.4.3/Python-3.4.3.tar.xz | tar xvJ`
  3. `cd Python-3.4.3`
  4. `./configure`
  5. `make`
  6. If you ran into this error, `recipe for target 'Modules/signalmodule.o' failed`, you'll need to patch it.
 && `make test && make install`


## External Links
* https://cygwin.com/
* https://gcc.gnu.org/
* https://www.perl.org/get.html
* http://perldoc.perl.org/perlcygwin.html
* http://tmux.sourceforge.net/
* http://libevent.org/

* http://www.cmake.org/
* https://weechat.org/download/
* http://www.ivarch.com/programs/pv.shtml
* https://www.python.org/downloads/source/
* https://www.hartmutpfarr.de/wiki/cygwin_python_3_4