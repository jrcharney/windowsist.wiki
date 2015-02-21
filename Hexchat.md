__Hexchat__ is an [IRC](IRC) client that is a fork of X-chat.  I had initially wanted to use [WeeChat](WeeChat), but considering that I would need to have installed Cygwin and installed a bunch of other stuff,  someone suggested that I use this instead.  I could have also gone with [IRSSI](IRSSI), but like WeeChat, Linux seems to be where it thrives.

Unlike X-chat, it is not Shareware on Windows.

## Prerequirements
You'll want to have installed before hand

* [Perl](Perl) - Hint: Install Strawberry Perl to also get the GNU C Compiler Collection!
* [Python](Python) - Both versions 2 and 3
* [Visual C++ 2013 Redistributable](http://www.visualstudio.com/downloads/download-visual-studio-vs) - PROTIP: I noticed this installed when I installed *League of Legends*.  Install some game that uses it.  I hope to fork Hexchat so such terrible things aren't used.
* You don't need to install the spell checking dictionaries, you can get them in the installer.
* You should install everything that comes with it except the `Translations`. Deselect that one.
  * Actually, I take that back.  Also deselect the Perl and Python interfaces.  Get Perl and Python from the sites I mentioned.

The only thing you should download from the Hexchat Downloads Page is the Hexchat installer. NOTHING ELSE!  Get everything else from their respective websites.

## Things to do afterwords
### Change colors
Don't burn your eyes out.

These are the old default colors
```
		Foreground	Background
Regular:	#252A2B		#FAFAF8
Selected:	#D3D7CF		#204A87

Interface Colors
New data:	#3465A4		Marker line:	#8F3902
New message:	#CE5C00		Away user:	#888A85
Highlight:	#4E9A06		Spell checker:	#A40000
```

I want to change the colors to whatever Vim's colors by default.  (Solarized sucks!)

TODO: Post the colors that I did change it to. I though I had posted that.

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