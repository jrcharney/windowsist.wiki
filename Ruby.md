TODO: This page is still a work in progress

__Ruby__

## Install Ruby
As tempinting as it is to go to RailsInstaller.org to install Ruby and Rails, your better off just going to [RubyInstaller.org](http://rubyinstaller.org/) and installing rails seperately or not at all.  If you'd like to use Rails, install it using the **gem** program.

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