TODO: This page is still a work in progress...a really hard work in progress. Tcl/Tk is also having trouble.

**Ruby** is a dynamic, reflective, object-oriented, general-purpose programming language. It was designed and developed in the mid-1990s by Yukihiro "Matz" Matsumoto in Japan. According to its authors, Ruby was influenced by Perl, Smalltalk, Eiffel, Ada, and Lisp.

## Install Ruby
My advice: **Install [[Cygwin]]. Then install Ruby from source using [RVM.io](https://rvm.io/).**  Follow the instructions on the [Rigel Wiki](https://github.com/jrcharney/rigel/wiki/Ruby).

```
curl -L http://get.rvm.io | bash stable
# there is some other command that goes here to activate rvm for the first time
rvm install ruby
```

If you do it the Cygwin way, make sure you have `curl` and `gpg` (via the `gnupg` package) binaries installed.  You will also need to install Tcl/Tk.  You can either do that by installing Tcl/Tk from the [Tcl/Tk website](http://www.tcl.tk/) (which I never tried but would like to read how that turned out) or look up the `tcl-tk` package (which I did).  Tcl/Tk is an important part of the Ruby installation otherwise RVM will not install Ruby.

Alternatively, if you prefer Windows command line or the PowerShell, try the instructions below.

As tempting as it is to go to RailsInstaller.org to install Ruby and Rails, your better off just going to [RubyInstaller.org](http://rubyinstaller.org/) and installing rails seperately or not at all.  If you'd like to use Rails, install it using the **gem** program.

TODO: The steps for this process need to be reconsidered as RailsInstaller.org DOES NOT have the latest stable release (2.2.0) of Ruby!

OK, I realize installing Ruby using the RubyInstaller was a bad idea.  Stay tuned, I'll try to do something.

## gem
__gem__ is the program for ruby that installs `.gem` extensions.  This includes Ruby on Rails, JRuby, and others.

To see what gems you have that are available, run `gem list`.  A list of `LOCAL GEMS` will appear.

## irb

__irb__ (Interactive Ruby Shell) is the Ruby REPL. Practice your Ruby code here.

## JRuby

__JRuby__

### Install jruby
There are two ways to install jruby.  One is the hard way, going to the JRuby website and installing a separate executable.  The other way is the smarter way: **Use the `gem` program!**

Be sure that you have [Java](Java) installed first.  Install the current version (1.7.19 as of this writing), not the preview (9.0.0.0).

```
gem install jruby-jars
```

## Ruby on Rails

__Ruby on Rails__, or __Rails__

### Install Rails
Install the gem.

```
gem install rails
```

## See Also
* [Java](Java)
* [Perl](Perl)
* [Python](Python)
* [Node](Node)

## External Links
* https://www.ruby-lang.org/
* http://rubyonrails.org/
* http://jruby.org/
* https://www.ruby-lang.org/en/downloads/
* http://rubyonrails.org/download/
* http://jruby.org/download
* http://rubyinstaller.org/
* http://railsinstaller.org/
* https://rubygems.org/
* https://github.com/jruby/jruby
* https://rubygems.org/gems/jruby-jars
* [Tcl/Tk website](http://www.tcl.tk/)