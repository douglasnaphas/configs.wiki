This output from `brew upgrade` has some possibly relevant output.

```
  [ -s "/usr/local/opt/nvm/etc/bash_completion.d/nvm" ] && . "/usr/local/opt/nvm/etc/bash_completion.d/nvm"  # This loads nvm bash_completion                                                                                        [262/450]

You can set $NVM_DIR to any location, but leaving it unchanged from
/usr/local/opt/nvm will destroy any nvm-installed Node installations
upon upgrade/reinstall.

Type `nvm help` for further information.

Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
🍺  /usr/local/Cellar/nvm/0.35.2: 7 files, 148.2KB, built in 3 seconds
Removing: /usr/local/Cellar/nvm/0.34.0... (7 files, 141.7KB)
==> Upgrading libgcrypt
==> Downloading https://homebrew.bintray.com/bottles/libgcrypt-1.8.5.catalina.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/7e/7e81e6735f8eb849e26ae30a01ca6aa42c32ab53cace7a2a1867d7148abbb5fd?__gda__=exp=1580582299~hmac=ff696f9ca8ebb429754c8f46b7c8b851c992309ca19669c993b7008f9f3d089c&response-content-disposition=
######################################################################## 100.0%
==> Pouring libgcrypt-1.8.5.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libgcrypt/1.8.5: 22 files, 2.6MB
Removing: /usr/local/Cellar/libgcrypt/1.8.4... (21 files, 2.6MB)
==> Upgrading tmux
==> Installing dependencies for tmux: libevent
==> Installing tmux dependency: libevent
==> Downloading https://homebrew.bintray.com/bottles/libevent-2.1.11_1.catalina.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/9d/9d262f9ffb2268340a89c713826d8ca068bcac06c30baf49e6184ab4660d977a?__gda__=exp=1580582309~hmac=b14bd0c00de223fba5ba3cac2c52803020accb801be7e4216a0a44f17ab4126d&response-content-disposition=
######################################################################## 100.0%
==> Pouring libevent-2.1.11_1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libevent/2.1.11_1: 1,063 files, 5MB
==> Installing tmux
==> Downloading https://homebrew.bintray.com/bottles/tmux-3.0a.catalina.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/3d/3d29caf7e2b87c9f1af575b4ec10af3e29c5de6979a8bd884153d9e8e1b69f20?__gda__=exp=1580582313~hmac=22ca279067ab441c92d90981afd383ca5c33e0c03feb3dc414ec7e09aba54685&response-content-disposition=
######################################################################## 100.0%
==> Pouring tmux-3.0a.catalina.bottle.tar.gz
==> Caveats
Example configuration has been installed to:
  /usr/local/opt/tmux/share/tmux

Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
🍺  /usr/local/Cellar/tmux/3.0a: 9 files, 802.6KB
Removing: /usr/local/Cellar/tmux/2.9a... (10 files, 748.5KB)
==> Upgrading libtasn1
==> Downloading https://homebrew.bintray.com/bottles/libtasn1-4.15.0.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Pouring libtasn1-4.15.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libtasn1/4.15.0: 60 files, 413KB
Removing: /usr/local/Cellar/libtasn1/4.13... (59 files, 436KB)
==> Upgrading oniguruma
==> Downloading https://homebrew.bintray.com/bottles/oniguruma-6.9.4.catalina.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/05/05e25bc53db0cf338a7f765da76c66260972d6b4e259be415bc17807a8b60fe9?__gda__=exp=1580582318~hmac=c691f9a9f556d99287da8ff11a3d9de8c8a2eb3a9f044d3ecd65fd49b2fcfd82&response-content-disposition=
######################################################################## 100.0%
==> Pouring oniguruma-6.9.4.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/oniguruma/6.9.4: 17 files, 1.3MB
Removing: /usr/local/Cellar/oniguruma/6.9.3... (17 files, 1.3MB)
Removing: /usr/local/Cellar/libevent/2.1.10... (857 files, 2.2MB)
Removing: /usr/local/Cellar/node/12.5.0... (4,505 files, 52.9MB)
Removing: /usr/local/Cellar/node/12.9.1... (4,629 files, 53.4MB)
```

All of a sudden when I run `tmux` it fails immediately, and `Ctrl-b c` no longer creates a new window.

I don't know if my tmux config file has to be updated.

**Resolution**: this seems to have been either because I had tmux 2.9 still running when I started trying to use tmux 3, or because I replaced my `.tmux.conf` file with the suggested example. I stopped all my tmux 2.9 sessions, and make sure tmux wasn't running, and put my old `.tmux.conf` file back in place, and tmux is working as normal now.