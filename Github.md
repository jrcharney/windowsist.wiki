There is a version of Github available for Windows 7, 8, and 8.1.  Here would probably be a good place to start.

## Installation
### GUI program for Windows
1. Go to: https://windows.github.com/
2. Download GithubSetup.exe
3. Open GithubStep.exe
4. Click Install
5. When it's done downloading, it may take a minutes or two for it to boot up.  When It does, fill out your GitHub username and password and click Login.
6. Unless you need to use different credentials, leave the username and password the same on the configure page and click Continue.
7. The next page may say you don't have any local repositories.  Click on the Dashboard link to create or clone a repo.

### CLI Program for Windows

Chances are you'll want to use something a little more hands on.  By default, Git for windows will use `posh-git` (Powershell Git).  A pox on anyone who likes using Powershell!

So how do be fix this shameful problem, which is set set automatically by default, and use our beloved Bash Shell?  Git made a version of MSYS for windows called __MSYSGIT__.  Here the rightful order is restored.

Open the Github app, click on the Options gear, and on the lower right is a setting for selecting which default shell.  Select `Git Bash` and click the `Update` button.

You can close this and open the `Git Shell` app.  This will open a bash shell using MSYS.

Everything is awesome, right?  WRONG!

While we have fixed this problem, now there is a new problem: MSYS doesn't recongize the [Strawberry Perl](Perl) if you install it.  It will recognize gcc and g++ that came with Strawberry Perl, but  it will use it's older version of perl that came with msysgit.  But it won't recongize the newer version.

The same goes for [Vim](vim) if you've installed it.  It won't use the better newer version.  It will use the older version.

It will recognize [Ruby](Ruby) if you've installed it. (Punch in `irb` and a Ruby REPL shows up.)

So what should we do about this problem?

TODO: That is something we'll need to figure out.

## See Also
* [BitBucket](Bitbucket)
* [Mercurial](Mercurial)

## External links
* https://windows.github.com/
* https://msysgit.github.io/
* http://www.mingw.org/wiki/MSYS