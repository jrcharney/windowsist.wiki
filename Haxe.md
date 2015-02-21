__Haxe__ (Pronounced "haze") is an open source toolkit that allows you to easily build cross-platform tools and applications that target many mainstream platforms.  Haxe is used for making games.  Of course it does help to know a programming language first.  Why not [Python](Python) or [Ruby](Ruby)?

The Haxe toolkit includes:

* __The Haxe programming language__, a modern, high-level, strictly-typed programming language
* __The Haxe cross-compiler__, a state-of-the-art, lightning-speed compiler for many targets
* __The Haxe standard library__, a complete, cross-platform library of common functionality

Haxe allows you to compile for the following targets:

* [C++](GNU Compiler Collection)
* C#
* Flash
* [Java](Java)
* JavaScript (via [Node.js](Node))
* NekoVM (included with Haxe)
* PHP

## Haxe, OpenFL, and HaxeFlixel
When programming in Haxe, we will want to get these three main parts.
1. __Haxe__ - An open source toolkit that allows you to easily build cross-platform tools and applications that target many mainstream platforms.
2. __OpenFL__ - The "Open Flash Library" for fast 2D development.
3. __HaxeFlixel__ - A free, cross-platform 2D game engine powered by Haxe and OpenFL.

## Installation instructions
1. Go to http://haxe.org/download/file/3.1.3/haxe-3.1.3-win.exe to download the Haxe installer for Windows.
2. Open the installer.
3. Press Next
4. Select the software to install. Select both Haxe, Neko, and anything else. Press Next. 
5. The software will install at `C:\HaxeToolkit\` and press Install.
6. The software should install. Press Finish.
7. Open `cmd.exe`.  The `%PATH%` should now have the paths `C:\HaxeToolkit\haxe\` and `C:\HaxeToolkit\neko` appended to it.
8. Download the OpenFL installer by running `haxelib install openfl`
9. Install OpenFL by running `haxelib run openfl setup`. This will download `lime`, `hxcpp`, `openfl-samples`, `box2d`, `actuate`, `layout`, and `swf`.  This will take some time.
10. Verify that OpenFL was installed by running `openfl`.  It will show an ASCII art logo and close.
11. Download and install HaxeFlixel using `haxelib install flixel`. Downloads HaxelFlixel (`flixel`).  We could have done this and it would have installed `lime` and `openfl`.
12. Follow the steps in [this project](https://github.com/SeiferTim/flixius).  You have already completed Step 1.

## HaxeFlixel Alternatives?
So while looking for stuff on Github, I ran into a couple of things that look like alternatives to HaxeFlixel.
* [FlashPunk](http://useflashpunk.net/) - A free ActionScript 3 library designed for developing 2D Flash games.
* [HaxePunk](http://haxepunk.com/) a fork of FlashPunk.

But give HaxeFlixel a chance first.  Especially since it works with so many other languages.

## External Links
* http://try.haxe.org/ - Try out Haxe!
* http://haxe.org/
  * https://github.com/haxefoundation
  * https://github.com/HaxeFoundation/haxe
  * https://github.com/HaxeFoundation/hxcpp
  * http://nekovm.org/ - Neko Virtual Machine and Programming Language
  * https://github.com/HaxeFoundation/neko
* http://www.openfl.org/
  * https://github.com/openfl
  * https://github.com/openfl/openfl
  * https://github.com/openfl/lime
  * https://github.com/openfl/box2d
  * https://github.com/openfl/actuate
  * https://github.com/openfl/layout
  * https://github.com/openfl/swf
* http://haxeflixel.com/download/
  * https://github.com/HaxeFlixel/
  * https://github.com/HaxeFlixel/flixel
  * http://haxeflixel.com/documentation/getting-started/
* http://www.flixel.org/
  * https://github.com/AdamAtomic/flixel/