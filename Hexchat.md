__Hexchat__ is an [IRC](IRC) client that is a fork of X-chat.  I had initially wanted to use [WeeChat](WeeChat), but considering that I would need to have installed Cygwin and installed a bunch of other stuff,  someone suggested that I use this instead.  I could have also gone with [IRSSI](IRSSI), but like WeeChat, Linux seems to be where it thrives.

Unlike X-chat, it is not Shareware on Windows.

## My advice
**Install [[Cygwin]]. Then install [[Weechat]].** For some reason, Hexchat wants you to install [[Python]] before you can use Hexchat.  On Linux that would be OK (considering Python is practically standard with GCC and Perl]], but on Windows where you likely have triplicate of everything somewhere, don't.

Setting up the colors on Hexchat was also terrible, especially since I couldn't find the setting to see what I just typed.

## prerequirements
You'll want to have installed before hand

* [Perl](Perl) - Install [Strawberry Perl](http://strawberryperl.com/) to also get the GNU C Compiler Collection!
* [Python](Python) - [Both versions 2 and 3](https://www.python.org/downloads/windows/).  Also, you will need to add Python to your `%PATH%` variable.  See the Python page for how to do that.
* [Visual C++ 2013 Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=40784) - I hope to fork Hexchat so such terrible things aren't used.
* You don't need to install the spell checking dictionaries, you can get them in the installer.
* You should install everything that comes with it except the `Translations`. Deselect that one.
  * Actually, I take that back.  Also deselect the Perl and Python interfaces.  Get Perl and Python from the sites I mentioned.

The only thing you should download from the Hexchat Downloads Page is the Hexchat installer. NOTHING ELSE!  Get everything else from their respective websites.

## Things to do afterwords
### Change colors
Don't burn your eyes out. These are the old default colors

```
		Foreground	Background
Regular:	#252A2B		#FAFAF8
Selected:	#D3D7CF		#204A87

Interface Colors
New data:	#3465A4		Marker line:	#8F3902
New message:	#CE5C00		Away user:	#888A85
Highlight:	#4E9A06		Spell checker:	#A40000
```

Personally, I want to change the colors to whatever Vim's colors by default.  (Solarized sucks!)

1. Click on Settings -> Preferences.
2. In the interface section, click Colors

```
		Foreground	Background
Regular:	#EFEFEF		#000000
Selected:	#000000		#FFFF88

Interface Colors
New data:	#0088CC		Marker line:	#CC0000
New message:	#EECC44		Away user:	#CDCDCD
Highlight:	#CCFF00		Spell checker:	#EE0000
```

### Disable color stripping
On the Colors panel in the Preferences, uncheck all the color stripping boxes.

## Questions

### Why isn't GCC used instead of Microsoft Visual C++?
I'm not sure if Strawberry Perl recently started including GCC, but someone filed a bug a ***few years ago*** claiming that Strawberry Perl was compiled with some older Visual C++ program than Python.  Whatever the case, it might be worth looking into forking Hexchat with WeeChat to make something open source and to determine if Visual anything was involved. (Hopefully not.)

### Why would you want to use WeeChat if you could?
Support for plugins. Not just Perl like IRSSI but C, C++, Lua, Python, Ruby, heck even a bash script.

Also, I can't stand working in GUIs. You can't have as much fun with the `/exec` command.

## See Also
* [IRC](IRC)
* [WeeChat](WeeChat)
* [IRSSI](IRSSI)

## External Links
* https://hexchat.github.io/
* https://hexchat.github.io/downloads.html