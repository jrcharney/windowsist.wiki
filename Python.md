__Python__ is a widely used general-purpose, high-level programming language designed by Guido van Rossum. Its design philosophy emphasizes code readability, and its syntax allows programmers to express concepts in fewer lines of code than would be possible in languages such as C++ or Java. The language provides constructs intended to enable clear programs on both a small and large scale.

## Perks and Pitfalls
### The Biggest Perk of Python: A good place to start programming
Eric S. Raymond, a widely know software developer and author, suggested that if anyone wanted to get into programming, Python would be the ideal language to use.

He's right. Python is designed for code readability and with support for multiple programming paradigms, including object-oriented, imperative and functional programming or procedural styles, as well as a dynamic type system and automatic memory management and a large and comprehensive standard library, learning how to use Python should be very easy.

### The Biggest Pitfall of Python: Two Versions
Having two versions of a program is common. Generally, you want an older stable version for people to use and a newer version for yourself and other developers to work out the bugs.

Python has a reputation of releasing both version, which screws with any new programmer wanting to learn how to program or use Linux.  Until there is a Python 4 in which we can merge both versions 2 and 3 into one nice package, Python as a project will continue to have schizophrenia.

Lately, a lot of programmers have had this bad habit of suggesting that both the Python 2 and Python 3 be installed.  Ether they program some things in 2 and some things in 3, or they just couldn't decide which version to tell people to download.

## Installation
TODO: I was going to write on how to install using the Python for Windows installer, hopefully I can find something.

You will need to install both [Python 2.7.9](https://www.python.org/downloads/release/python-279/) (which we will refer to as Python 2) and [Python 3.4.2](https://www.python.org/downloads/release/python-342/) (which we will refer to as Python 3). 

Scroll down to the bottom of the page and select the MSI installer according to your computer hardware architecture.  If you don't know what that is, here's how you find that out:
1. Open the `System information` (`Control Pannel > System Security > System`) using `Win` + `Pause`.
2. In the `System` section, if your `System type:` value starts with `64-bit Operating System`, your computer is using a 64-bit operating system.  You can also Google the information about the 'Processor:` if you are still skeptical.

Thus for both Python 2 and 3, Click on `Windows x86-64 MSI installer` if you have a 64-bit system so that you can download these two files:
* https://www.python.org/ftp/python/2.7.9/python-2.7.9.amd64.msi
* https://www.python.org/ftp/python/3.4.2/python-3.4.2.amd64.msi

Install Python 2 first, then Python 3.  Follow the instructions.  If possible, avoid installing any translations unless you don't speak English as a first language.

If you are successful, you should be able to go to the next section.

### Add Python to your `%PATH%`
OK, you're all fired up.  You have `cmd.exe` running. You type in `python` hoping to run a Python shell and you are greeted with

```
'python' is not recongnized as an internal or external command,
operable program or batch file.
```

Drat!  So what should you do?  Well for this part, your going to have to get your hands dirty.  In the old days we could have just used a `set` command in `cmd.exe` to add `C:\Python27` to the `%PATH%` variable.  These days, things are much more complicated.

In addition, it was called to by attention that adding `C:\Python27\Scripts` should be done also so that when we download an additional software for python we can use that too.

1. Open the `System information` (`Control Pannel > System Security > System`) using `Win` + `Pause`.
2. Click on `Advanced system setting`.  This will open the System Properties window in the Advanded tab.
3. Click on `Environemnt Variables...`. This will open the Environment Variables window.
4. In the `System Variables` section (NOT `User variables`), select `Path` and click `Edit...`.
5. In the variable value DO NOT DELETE ANYTHING THAT IS THERE!  Be very careful and append to the end of the string `;C:\Python27;C:\Python27\Scripts` for Python 2 or `;C:\Python34;C:\Python34\Scripts` for Python 3.  I still like using Python 2.  Press OK.
6. Press OK
7. Press OK
8. Close the System information window.
9. Close any open instance of `cmd.exe` or MSYS Bash Shell or PowerShell you have open.  Ideally these changes will occur on restart, but you can use them right now by opening a new console or shell once this is done.

## See Also
* [C](Perl)
* [C++](Perl)
* [Node](Node)
* [Perl](Perl)
* [Ruby](Ruby)
* [Django](Django) - I'm not a fan of it, but I'll write a page about it anyway.

## External Links
* https://www.python.org/
* https://www.python.org/downloads/windows/
* http://www.scipy.org/
* http://www.catb.org/esr/faqs/hacker-howto.html#skills1
* http://docs.python-guide.org/en/latest/starting/install/win/
* http://learnpythonthehardway.org/book/ex0.html