Three pieces of software that look good:
1. __Haxe__
2. __OpenFl__
3. __HaxeFlixel

## Installation instructions
1. Go to http://haxe.org/download/file/3.1.3/haxe-3.1.3-win.exe to download the Haxe installer for Windows.
2. Open the installer.
3. Press Next
4. Select the software to install. Select both Haxe, Neko, and anything else. Press Next. 
5. The software will install at `C:\HaxeToolkit\` and press Install.
6. The software should install. Press Finish.
7. Open `cmd.exe`.  The `%PATH%` should now have the paths `C:\HaxeToolkit\haxe\` and `C:\HaxeToolkit\neko` appended to it.
8. Download the OpenFL installer by running `haxelib install openfl`
9. Install OpenFL by running 'haxelib run openfl setup`. This will download `lime`, `hxcpp`, `openfl-samples`, `box2d`, `actuate`, `layout`, and `swf`.  This will take some time.
10. Verify that OpenFL was installed by running `openfl`.  It will show an ASCII art logo and close.
11. Download and install HaxeFlixel using `haxelib install flixel`. Downloads HaxelFlixel (`flixel`).  We could have done this and it would have installed lime and openfl.

## HaxeFlixel Alternatives?
So while looking for stuff on Github, I ran into a couple of things that look like alternatives to HaxeFlixel.
* [FlashPunk](http://useflashpunk.net/) - A free ActionScript 3 library designed for developing 2D Flash games.
* [HaxePunk](http://haxepunk.com/) a fork of FlashPunk.

But give HaxeFlixel a chance first.  Especially since it works with so many other languages.

## External Links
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