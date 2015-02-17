__Perl__ is a family of high-level, general-purpose, interpreted, dynamic programming languages. Perl was originally developed by Larry Wall in 1987 as a general-purpose Unix scripting language to make report processing easier.

The Perl languages borrow features from other programming languages including C, shell scripting (sh), AWK, and sed. They provide powerful text processing facilities without the arbitrary data-length limits of many contemporary Unix command line tools, facilitating easy manipulation of text files. Perl 5 gained widespread popularity in the late 1990s as a CGI scripting language, in part due to its unsurpassed regular expression and string parsing abilities.

## Strawberry Perl
__Strawberry Perl__ is a distribution of Perl 5 that is completely open source and works with Windows.

Strawberry Perl isn't just a great way to install Perl but also the open source compilers C and C++!  This software is know as the __GNU Compiler Collection__ (GCC).

When Strawberry Perl is installed, it adds to the `%PATH%` variable the path `C:\Strawberry\c\bin`, where `gcc` (the C compiler) and `g++` (the C++ compiler) are installed.

TODO: How would In install OpenGL libraries or drivers? (Perhaps installing Padre will help?)

## Padre
__Padre__, or the Perl Application Development and Refactoring Environment, is a PERL Interactive Development Environment (IDE).  Ideally it was made for PERL just as IDLE is made for [Python](Python).  Personally, I prefere to let [Vim](Vim) do everything, but having Padre is a chance to add one more tool to our toolbox.

### Installing padre
We want to install packages from source not binaries.  Binary packages don't factor in your machines specific architecture or chipset as well as compiling from source.  They will also fail needlessly because they will run the test steps.  Although you don't need to run the `dmake test` steps, we do it anyway so that we can figure out why they do that later down the road if we want to.  It also doesn't let you take a look and see what packages are missing before you go through the make process.  This process may take longer but things will work better.

For the following instructions assume the following four lines mean this:
* `C:\>` is a command that happened in `cmd.exe`
* `$` is a command that happnes in perl shell.  The command prompt will really look more like it does, only the path will be changed for that specific package.  Do not change directories when you are here as the `exit` command leaves the perl shell, not `cmd.exe`.
* `>` is a command to type in when the `perl Makefile.PL` script asks questions.
* `#` and the text following it is a comment. Don't type it.

With that said, let's make this!

```
C:\> cpanm --verbose --look Alien::wxWidgets  # We add --verbose to see what is going on!
$ perl Makefile.PL		# start by answering some questions
> yes				# Do you want to build from source
> 3.0.0				# what version
> tar.bz2			# which type of package to download
> yes				# I forget what this one was for, but say yes to it.
> yes				# Yes to installing OpenGL support
$ dmake				# This will take a while.  Go watch a movie on Netflix.  Something to keep the computer awake.
$ dmake test			# quick!
$ dmake install			# also quick
$ exit
C:\> cpanm --verbose --look Wx
$ perl Makefile.PL		# No questions this time
$ dmake				# About 10-20 minutes
$ dmake test			# Here's where things go wrong. at "t/14_eh_die.t ......... 1/6" a window pops open with the title "X" where it does nothing. Close it. It's not going to do anything anyway.
$ dmake install			# let's wrap this up
$ exit
C:\> cpanm --verbose --look Padre
$ perl Makefile.PL		# "Warning: prerequisite Module::Starter 1.60 not found." still, everything looks good.
$ dmake				# It will take a few minutes for it to fire up.
$ dmake test			# This will fail but at least it completes the test phase.
$ dmake install			# This will take a few minutes to fire up but it should install when it's done.
$ exit				# DONE!
C:\> padre			# A window should open!
```

## See Also

* [Java](Java)
* [Node](Node)
* [Python](Python)
* [Ruby](Ruby)

## External Link

* [Perl (official website)](http://www.perl.org/)
* [CPAN](http://www.cpan.org/)
* [cpanm](http://search.cpan.org/~miyagawa/App-cpanminus-1.7027/bin/cpanm) - manual info
* [Strawberry Perl](http://strawberryperl.com/) - Perl for Windows. Larry Wall approved!
* [Strawberry Perl on Github](https://github.com/StrawberryPerl)
* [Padre](http://padre.perlide.org/) - PERL IDE
* [Padre Installation instructions for Strawberry Perl](http://padre.perlide.org/download/strawberryperl.html) - use verbose options, or the Command Prompt will look like it is doing nothing.
* [GNU Compiler Collection](https://gcc.gnu.org/) - included with Strawberry Perl!
