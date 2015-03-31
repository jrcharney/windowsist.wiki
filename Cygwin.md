**Cygwin** is a set of tools for doing Linux stuff on Windows.  It is not a way to get Linux binaries to run on Windows.  If you want a Linux program to run on Windows in Cygwin, you'll need to compile it from source.  Considering not every mirror for Cygwin binaries is up to date, compiling software from source is recommended, but I'll provide a list of stuff you should compile from source in Cygwin and some things you should just download as binaries later in this article.

## First some questions to answer
### What happened to using the Windows version of stuff to work with Cygwin?
I'll admit, I really _REALLY_ wanted to get [[Strawberry Perl|Perl]], [[Python]], [[Ruby]], and [[Vim]] to work for Cygwin without needing to install it again for Cygwin.  I'm no fan of installing packages from Binaries as the distributors never seem to update their as repositories promptly as they should.  Cygwin still has Perl 5.14.  Perl 5.20 is the latest stable release.

### Why not use a wrapper?
Tried that. It didn't work. Especially in a 64-bit machine.  It still stalls doing nothing.

### Why Cygwin instead of MSYS?
Everything breaks in MSYS.  There's always something that never seems to work right.

### Why Cygwin over a [[Virtual Machine]]?
A VM is OK. But I'm still new to the concept.  That and at the time of this writing, I don't have any spare storaage devices to actually place with VM stuff. (Blame it on the people in the computing industry who though toxic glues would be lighter than using screws and that 64GB is the most amount of storage anyone will ever need on a quad core computer.  They must have been high on that glue!)

I'll eventually get back into VM and [[Portable Apps]] later.

### I installed the Windows version of GitHub. Should I have done that?
My opinion: No.  What a pain in the neck that is! It runs MSYS. It doesn't have anything that Cygwin has like Perl, Python, or Vim. The GUI SUCKS! (Really, guys?!) You're better off doing everything in text mode, espeically with all things `git`.

### Why isn't gvim part of the binaries section?
Mice are for cats. Fingers are for keyboards.  Vim is full of command line stuff you should use, you ought to use, and that you ought to know.  There are some things I want to add to Vim to make Vim so awesome, you'll want to dig up the corpse of Douglas Engelbart, the inventor of the mouse, and punch him in the face for creating such a stupid device!

Vim can do auto completion, spell checking.  On the other hand, if you have a computer that crashes, Notepad++ is OK, but Vim can be set up to do periodic backups like Notepad++.

### Should I install SPF13?
**ABSOLUTELY NOT!** Use Vim plugins as they should be used! Don't let SPF13 F--- up Vim!  Especially with that awful Solarized theme! ([Perfect Dark](https://github.com/vim-scripts/Perfect-Dark) is way cooler!)

There's plenty of good stuff in SPF13, except SPF13 itself.

### Powerline/Airline looks wrong! FIX IT!
No! You fix it! Download the Powerline fonts.  If that doesn't fix it, talk to the Powerline or Airline guys.

### Why WeeChat?
For a couple of reasons.

1. Hexchat sucks as bad as Xchat.
2. IRSSI is fine, but WeeChat has more features, and you can program plugins in more than just Perl.

### Why rxvt-unicode?
Several reasons.

1. I like it.
2. Weechat likes it.
3. Vim looks marvelous with it. (256 color mode!)
4. Tmux looks marvelous with it. (Same reason.)
5. Powerline (or Airline) looks marvelous with it. (Unicode character support with the Powerline fonts!)
6. I hope it looks just as marvelous running inside of ConEmu because mintty which is Cygwin's default terminal emulator looks crappy.
7. I hope transparency is available. (If not, nothing a little ricing can't fix, which I don't want to do yet because Windows 10 is coming out soon, assuming it isn't already here.)

On the other hand, something about getting the X server set up, I'll have to look into that.

### Vim isn't acting right! How do I fix it?
Probably because `~/.vimrc` (or as Windows probably calls it `~/_vimrc`) wasn't created yet.  I have a file you can use to set it up and fix some of the most common problems. I also want to set up the auto complete because Notepad++ has it enabled as well as incremental backups like Notepad++ does. (Heaven forbid Microsoft ever make a version of Windows that does not crash.)

I have a good `.vimrc` file to use for Vim for starting out from my Lunarize project. Download that. (I'll post one in this repo later.)

```
cd ~
curl -SL https://raw.githubusercontent.com/jrcharney/lunarize/master/vimrc -o .vimrc
```

### OK, I've installed Weechat, so how do I connect to IRC?
I'm working on that too.

### Where do I put my Vim plugins? What about Vim themes? AUGH! I CAN'T DO IT! IT'S TOO MUCH WORK!
Firstly, in response to that last part, watch this video featuring former tennis champion [Shuzo Matsuoka](https://www.youtube.com/watch?v=KxGRhd_iWuE).

Secondly, This should ve easy as putting it the `~/.vim` directory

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
10. When the installation is complete press finish. Avoid making repeated desktop shortcuts.


### Find a Good Mirror (for real this time)
Considering that Cygwin was designed to compile GNU/Linux applications to run on windows, and that GCC, the GNU Compiler Collection, is used for just about everything, you need to find a mirror that has the latest version of GCC as a binary. Check the [GCC website](https://gcc.gnu.org/) and look in the "Release Series and Status" section.  As of this writing, GCC 4.9.2 is the latest stable release.  Cygwin should have a binary 4.9.2-3 or something like that in the mirrors repository (or repo).  If the repo has 4.8 or less, don't download it.

We need to get GCC from binary in this case because it is either impossible to compile GCC without GCC, or I haven't quite figure out the order of operations yet that makes everything work.

### Install these from Binary
TODO: Figure out the heirarchy of these packages, that is which packages depend on which packages.

* `_autorebase` - (Base) Incremental autorebase script
* `alternatives` - (Base) A tool for managing package conflicts
* `bash-completion` - (Shells) Bash completion enhancements
* `base-cygwin` - (Base) Initial base installation helper script
* `base-files` - (Base) A set of important system configuration and setup files.
* `bash` - (Base, Shells) The GNU Bourne Again SHell
* `binutils` - (Devel) GNU assembler, linker, and similar utilities
* `bzip2` - (Archive) BZip file de/compressor
* `ca-certificates` - (Net) CA root certificates
* `cmake` - (Devel) Cross-platform makefile generation system
* `coreutils` - (Base) GNU core utilies (includes fileutils, sh-utils, and textutils)
* `csih` - (Utils) Provides support for installing cygwin services
* `curl` - (Net) Multi-protocol file transfer tool
* `cygrunsrv` - (Admin) NT/W2K service initiator
* `cygutils` - (Base) A collection of simple utilies (core collection)
* `cygwin` - (Base) The UNIX emulation engine
* `cygwin-devel` - (Devel) Core development files
* `dash` - (Base, Shells) Dash shell
* `diffutils` - (Utils) A GNU collection of diff utilities
* `editrights` - (Base) Alter Windows user rights and privileges from command line.
* `file` - (Base) A utility for determining file types
* `findutils` - (Base) Utilities for finding files--find, xargs, locate, updatedb
* `gamin` - (Libs) File Alteration Monitor system (daemon)
* `gawk` - (Base, Interpreters) GNU awk, a pattern scanning and preocessing language
* `gcc-core` - (Devel) GNU Compiler Collection (C, OpenMP)
* `getent` - (Base) Get entries from Name Service Switch libraries
* `git` - (Devel) Distributed version control system
* `git-completion` (Devel) Bash completion for Git version control system
* `grep` - (Base) Search for regular expression matches in text files
* `groff` - (Text) GNU roff formatter
* `gsetting-desktop-schemas` - (GNOME) GNOME desktop GSetting schemas
* `gzip` - (Base) The GNU copression utility
* `hostname` - (Base) Show host name, domain name, or network address
* `info` - (Base) GNU documentation viewer
* `ipc-utils` - (Base) XSI IPC maintainance utilities
* `less` - (Text) A file pager program, similar to more(1)
* `libarchive13` - (Archive) Multiple-format archive and compression library
* `libargp` - (Devel, Libs) Interface for parsing command line arguments
* `libaspell15` - (Libs, Text) A spell checker designed to eventually replace Ispell (runtime)
* `libatomic1` - (Libs) GCC C11/C++11 locked atomics runtime library
* `libattr1` - (Admin, Libs, System) Shared lib for managing filesystem extended attributes
* `libblkid1` - (Libs) Block device ID library (runtime)
* `libbz2_1` - (Archive) BZip file de/compressor
* `libcloog-isl4` - (Devel, Libs) CLooG Chunky Loop Generator (runtime)
* `libcom_err2` - (System) Common error description libary (runtime)
* `libcrypt0` - (Libs) Encryption/Decription utilty and library
* `libcurl4` - (Libs) Multi-protocol file transfer library (runtime)
* `libdb5.3` - (Database) Oracle Berkeley DB
* `libedit0` - (Libs) The NetBSD Editline library (runtime)
* `libevent2.0_5` - (Libs) Event notification library
* `libexpat1` - (Libs) Expat XML parser library (shared library)
* `libfam0` - (Libs) File Alteration Monitory system (runtime library)
* `libffi6` - (Libs) Portable foreign function interface library
* `libfontconfig1` - (Libs) Font configuration library
* `libfreetype6` - (Libs) FreeType font engine
* `libgcc1` - (Libs) GCC C runtime library
* `libgcrypt11` (Libs) GnuPG cryptography library
* `libgdbm4` - (Libs) GNU dbm implementation
* `libgdk_pixbuf2.0_0` - (Libs) GNOME image loading library (runtime)
* `libglib2.0_0` - (Libs) GNOME core C function library (runtime)
* `libgmp10` - (Libs, Math) Library for arbitrary precision arithmetic (C runtime)
* `libgnutls28` - (Lib, Net) Library implementing TLS 1.0 and SSL 3.0 protocols (runtime)
* `libgomp1` - (Libs) GCC OpenMP runtime library
* `libgpg-error0` - (Libs) GnuPG error code library
* `libgssapi_krb5_2` - (Libs) Kerberos reference implementation GSS-API library
* `libguile17` - (Interpreters) GNU Scheme interpreter library
* `libhogweed2` - (Libs) A cryptographical library that is designed to fit easily into more or less any context (hogweed runtime)
* `libiconv` - (Libs) Unicode iconv() implementation
* `libiconv2` - (Libs) Unicode iconv() implementation
* `libidn11` - (Libs) International Domain Name library (runtime)
* `libintl8` - (Libs) GNU Internationalization runtime library
* `libisl10` - (Libs) Integer Set Library (runtime)
* `libjasper1` - (Graphics, Libs) JPEG-2000 codec library (runtime)
* `libjbig2` - (Libs) JBIG1 codec
* `libjpeg8` - (Libs) JPEG library with SIMD acceleration
* `libk5crypto3` - (Libs) Kerberos reference implementation crypto library
* `libkrb5_3` - (Libs) Kerberos reference implementation library
* `libkrb5support0` - (Libs) Kerberos reference implementation support library
* `libltd7` - (Devel) Libtool dynamic library loader (runtime)
* `liblzma5` - (Libs) LZMA de/compressor library (runtime)
* `liblzo2_2` - (Libs) LZO data compression library (runtime)
* `libmetalink3` - (Libs) Metalink XML parser library
* `libmpc3` - (Libs, Math) C library for multiple-precision floating-point computations with exact rounding (runtime)
* `libmpc4` - (Libs, Math) A library for multiple-precision floating-point arithmetic with exact rounding (runtime)
* `libncursesw10` - (Libs) Terminal display library
* `libnettle4` - (Libs) A cryptographic library that is designed to fit easily in more or less any context (libnettle runtime)
* `libopenldap2_4_2` - (Libs, Net) Lightweight Directory Access Protocol suite (runtime)
* `libopenssl100` - (Base, Libs) A general purporse cryptography library with TLS implementation
* `libp11-kit0` - (Libs) PKCS#11 module library
* `libpcre1` - (Libs) Perl Compatible Regular Expression UTF-8 runtime
* `libpipeline1` - (Libs) C library for manipulating pipelines of subprocesses - runtime.
* `libpng-doc` - (Libs) PNG library
* `libpng16` - (Libs) PNG library
* `libquadmath0` - (Libs) GCC Quad-Precision Math runtime library
* `libreadline7` - (Base, Libs) GNU readline and history libraries (runtime)
* `libsasl2_3` - (Utils) The Cyrus SASL API implementation (Runtime library and Daemon)
* `libsmartcols1` - (Libs) Tabular data formatting library (runtime)
* `libsqlite3_0` - (Database, Libs) An embeddable SQL database engine (library)
* `libssh2_1` - (Net) SSH2 protocol library
* `libssp0` - (Libs) GCC Stack-Smashing Protection runtime library
* `libstartup-notification1_0` - (X11) X11 program startup notification library
* `libstdc++6` - (Libs) GCC C++ runtime library
* `libtasn1_6` - (Libs, Net) ASN.1 library (runtime)
* `libtiff6` - (Libs) TIFF image library
* `libuuid-devel` - (Libs) Universally Unique ID library (development)
* `libuuid1` - (Libs) Universally Unique ID library (runtime)
* `libX11-xcb1` - (Libs) X.Org X11 XCB interface (runtime)
* `libX11_6` - (Libs) X.Org X11 core library (runtime)
* `libXau6` - (X11) X.Org Xauthority library
* `libxcb-util1` - (X11) XCB utility library
* `libxcb1` - (Libs) X Protocol C-Language Bindings (core runtime)
* `libXdmcp6` - (Libs) X.Org Display Manager Control Protocol library
* `libXft2` - (Libs) X.Org X Freetype library
* `libXrender1` - (X11) X.Org Xrender library
* `libxml2` - (Libs) GNOME XML library (runtime)
* `login` - (Base) Sign on to a system
* `lynx` - (Web) A text-based Web Browser
* `make` - (Devel) The GNU version of the 'make' utility
* `man-db` - (Base) Man page viewer
* `mintty` - (Base, Shells) Terminal emulator with native Windows look and feel
* `ncurses` - (Utils) Terminal display utilities
* `openssh` - (Net) The OpenSSH server and client programs
* `openssl` - (Base, Net) Utilities from the general purpose cryptography library with TLS implementation
* `perl` - (Perl, Interpreters) Perl programming language interpreter (I know it is 5.14-4.3. Cygwin's git wants it. You can still install Why not 5.20.2 from source without problems.)
* `perl-Error` - (Perl) Perl distribution Error
* `perl_autorebase` - (Interpreters) Perl programming language interpreter
* `perl_base - (Perl) Perl programming language interpreter
* `pk11-kit` - (Libs) PKS#11 module tool
* `pk11-kit-trust` - (Libs) PKS#11 module library
* `popt` - (Libs) Library for parsing cmdline parameters - docs and development
* `python` - (Python, Interpreters) Python language interpretor (Sorry, 2.7.8-1. I can't get 2.7.9 set up. And I don't know how to patch 3.4.3. yet.)
* `rebase` - (Base, System, Utils) Utilities for rebasing DLLs to load at alternate addresses
* `rsync` - (Net) Fast remote transfere program (can use existing data to minimize transfer)
* `run` - (Base) Launch cmdline programs with hidden console
* `rxvt-unicode` - (Shells) An improved version of rxvt with Unicode support. (Cygwin has 9.20, but the latest version is 9.21.  Weechat, powerline (or airline) prefer this terminal emulator because of Unicode support.)
* `sed` - (Base) The GNU sed stream editor
* `shared-mime-info` - (X11) Shared MIME info database
* `tar` - (Base) A GNU file archiving program
* `terminfo` - (Base) Terminal capability database
* `tmux` - (Utils) Terminal multiplexer (Technically this is up to date.)
* `tzcode` - (Base, System) Time Zone Database
* `util-linux` - (Base) Collection of basic system utilities
* `vim-minimal` - (Base) Minimal Vi text editor (This isn't the Vim editor!)
* `vim` - (Editors) Vi IMproved - enhanced vi editor (This is! And it should be the latest version of version 7.4.) 
* `vim-common` - (Editors) Vi IMproved - enhanced vi editor (common runtime) (This should match the version of `vim`)
* `w32api-headers` - (Devel) MinGW-w64 Windows API headers for Cygwin
* `w32api-runtime` - (Devel) MinGW-w64 Windows API import libraries for Cygwin
* `weechat` - (Net) Fast, light and extensible chat client (IRC/XMPP) (This is up to date!)
* `weechat-perl` - (Net) Perl scripting plugin for WeeChat
* `weechat-python` - (Net) Python scripting plugin for WeeChat
* `which` - (Base) Prints out full path of executables
* `windows-default-manifest` - Default Windows application manifest
* `xxd` - (Editors) Hexdump utility (This should match the version of `vim`)
* `xz` - (Archive) LZMA de/compressor
* `zlib0` - (Libs) Gzip de/compression library (runtime)

Remember, GCC should be installed from binary.

One of the things I couldn't believe was not selected by default was the `make` program.  This is important for the next section.

We really have not choice with the vim-minimal package. But you can install vim from source.

### Install these from Source
I put all of these files into a directory inside Cygwin system, `~/Software`. So `mkdir Software` if this folder does not exist then `cd Software`.

There are a few commands I like to use to download and install things:
* `curl -SLO $url_of_package` - Download the package
* `curl -SL $url_of_file -o new_file_name` - Download a file but with a different name.
* `tar -xv${c}f $package` - where `${c}` is one of three common options based on the file extension that the `$package` uses: `z` for `.tar.gz` or `.tgz`, `j` for `.tar.bz2` or `tbz2`, or `J` for `.tar.xz`.
* `unzip $package` if a `$package` ends with `.zip`
* `curl -SL $url_of_package | xv${c}` is a combo of the first two commands.  This type of combo is called a pipe.
* `curl -SL $url_of_package | unzip` should do the first and third commands together.
* `./configure && make && make install` - The general sequence for installing software from source in a `$package`'s extracted directory.  This varies now because of new software like CMake and sometimes people not following the rules. On Linux, the `make install` part would be `sudo make install` as it would require administrator access to install the software in the `/usr/local` directory.  Not so with Cygwin.

If it does install from source, that's good. Perl should do this.

If it won't install from source, don't try to fight to get the absolute latest version to work. Eat your peas and check `setup-x86_64` for the binary, but keep an eye on the version numbers when you select it. Sometimes a binary will have more than one version available for download. It's up to you which version of that you want to use.

With all that said, we now know the rules of the game.

In this section, there is an order on how to do this.  Start from the beginning, then go downward.

#### Perl 5.20
"Wait I just installed Perl 5.14? Why am I installing Perl 5.20?"  Because the Cygwin guys are daft.  Installing Perl 5.20 doesn't hurt. And is certainly recommended.

Since my plan of installing Strawberry Perl didn't work out as well as I had planned, here are the instructions for installing Perl 5.20.

```
cd ~/Software
curl -SL http://www.cpan.org/src/5.0/perl-5.20.2.tar.gz | tar xvz
cd perl-5.20.1
./Configure -des -Dprefix=/usr/local
make && make test && sudo make install
cd ..
```

#### Pipe Viewer
**Pipe Viewer** (`pv`) isn't really mandatory, but is is convenient to have.  `pv` lets you use a progress bar in leu of some other method to view the progress of a task, but it must be piped between two processes.

```
cd ~/Software
curl -SL http://www.ivarch.com/programs/sources/pv-1.6.0.tar.bz2 | tar xvj
cd pv-1.6.0
./configure && make && make install
cd ..
```

#### Powerline (or Airline)
TODO: I really want to set this up.

My initial thoughts were to install SPF13 for Vim. But that is reckless.  There are things from SPF13 we should install, like Powerline...or is it Airline.  Whichever works with Vim AND Tmux.

#### Python
TODO: This item is still being worked on.

You can install Python 2.7.8 with Cygwin, but the latest version of Python 2 is 2.7.9, and the Python guys recommend installing Python 3.4.3 now.

**Python 3.4.3** - As much as the Python guys are trying to drag folks kicking and screaming away from Python 2.7.9, most Linux distros are still stuck in Python 2.  But the better books on Python are written about Python 2.  Why the books for Python 3 aren't written as nice is either bad editing or bad guidance.  Python has some bugs that need to be addressed with Cygwin. Which is probably why it's not higher up on the list.  (It could be.)

```
cd ~/Software
curl -SL https://www.python.org/ftp/python/3.4.3/Python-3.4.3.tar.xz | tar xvJ
cd Python-3.4.3
./configure
make
# If you ran into this error, `recipe for target 'Modules/signalmodule.o' failed`, you'll need to patch it.
 && `make test && make install`
```

#### Ruby
TODO: This is in the works.

The version of ruby that cygwin has is very old!

## Future sections
* OCAML
* Haxe, Haxeflixel
* Haskell


## External Links
* https://cygwin.com/
* https://gcc.gnu.org/
* https://www.perl.org/get.html
* http://perldoc.perl.org/perlcygwin.html
* http://www.cmake.org/
* https://weechat.org/download/
* http://www.ivarch.com/programs/pv.shtml
* https://www.python.org/downloads/source/
* https://www.hartmutpfarr.de/wiki/cygwin_python_3_4