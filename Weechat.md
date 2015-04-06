**Weechat** is an texual IRC client much like [[IRSSI]] but with a few more features that IRSSI doesn't have, like the ablity to write plugins in other languages other than [[Perl]]. On windows, it will only work in [[Cygwin]], which shouldn't be that big of an issue.

## Installing Weechat
The latest version of Weechat can be downloaded from the Cygwin Setup program. (Shocking, right?! An up to date version of a piece of software as a binary download on Cygwin! But enough snark.)

Just download the Cygwin binary packages, then run `weechat-curses` or `weechat` in the Bash shell.

## Running Weechat for the first time.
Weechat has conviently set up some settings for the Freenode network.  For other networks, I'll need to get back to you on that.

The most basic settings to set up should be

```
/set irc.server.freenode.addresses chat.freenode.net/7000
/set irc.server.freenode.username {your freenode username}
/set irc.server.freenode.realname {your real name (first name is OK)}
/set irc.server.freenode.password {your freenode password}
/set irc.server.freenode.autoconnect on
/set irc.server.freenode.nicks {your username followed by a comma separated list of alternate usernames}
/set irc.server.freenode.sasl_username {your freenode username}
/set irc.server.freenode.sasl_password {your freenode password}
/set irc.server.freenode.ssl on
/set irc.server.freenode.ssl_dhkey_size 1024
```

## Weechat Cygwin SSL fix

You've pretty much set up your profile for the Freenode network using these commands.

You think you have Weechat set up. But when you run `/connect freenode` you run into this.

```
...
15:11:28 freenode =!= | gnutls: peer's certificate is NOT trusted
15:11:28 freenode =!= | gnutls: peer's certificate issuer is unknown
15:11:28 freenode =!= | irc: TLS handshake failed
15:11:28 freenode =!= | irc: error: Error in the certificate.
...
```

You've run into the SSL Certification Error problem.  It stems from this setting.

```
weechat.network.gnutls_ca_file = "/etc/ssl/certs/ca-certificates.crt"
```

Of which there is no `/etc/ssl/certs/ca-certificates.crt`.  There is a `/etc/ssl/certs/ca-bundle.crt` though.

The folks using OSX have this problem, but there solution is a bit more complex. For Cygwin it's this easy.

In Weechat

```
/set weechat.network.gnutls_ca_file "/etc/ssl/certs/ca-bundle.crt"
/quit
```

Then start Weechat up again in bash.

```
weechat-curses
```

### The OSX way
The OSX way also works for Cygwin.

Assuming you have [[tmux]] installed (which you should), open another frame (`^b "`)or window (`^b n`).

Before we start, be sure that you have the `perl-LWP-MediaTypes` and `perl-LWP_Protocol-https` Perl modules installed.  Check the Cygwin installer for these.  There may be other components, but this is from the experience I had. You can install that even with Cygwin running.

In the bash shell run these commands.

```
cd ~/Software
git clone https://github.com/badger/curl.git		# We will download this, but not install it.
cd curl/lib
./mk-ca-bundle.pl					# generates ca-bundle.crt
mkdir /usr/share/curl
mv ca-bundle.crt /usr/share/curl
```

Now run this in Weechat.

```
/set weechat.network.gnutls_ca_file "/usr/share/curl/ca-bundle.crt"
/quit
```

Open Weechat again. (`weechat-curses`)  Weechat should work now.

## Weechat is better than IRSSI
Where in IRSSI you had to use the command `/win prev` or `/win next` to move between windows, `F5` and `F6` are used!

There are more features I will find as I go along but that one seems most important.

## See also
* [[Hexchat]]
* [[IRSSI]]

## External links
* https://weechat.org/files/doc/devel/weechat_quickstart.en.html
* https://gist.github.com/1stvamp/2158128 - The Original OSX hack for Weechat SSL
* https://github.com/af/dotfiles/tree/master/weechat
* https://weechat.org/files/doc/weechat_faq.en.html#irc_ssl_connection
* http://aaronfranks.com/posts/weechat-on-osx/
