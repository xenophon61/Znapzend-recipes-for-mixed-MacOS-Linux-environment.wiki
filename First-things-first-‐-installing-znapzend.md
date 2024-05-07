MacOS running Sonoma 14.4.1
- [OpenZFSonOSX](https://openzfsonosx.org) version 2.2.2

## Homebrew install
- [znapzend](https://github.com/oetiker/znapzend) installed via [Homebrew](https://brew.sh) with a simple
`brew install znapzend`
- apply the fix for the homebrew.mxcl.znapzend.plist, as outlined [here](https://github.com/oetiker/znapzend/issues/638)*


Useful commands:
- restarting the znapzend daemon (the "kill -HUP" doesn't work in MacOS)

`sudo brew services restart znapzend`
- the error log can be found at

`tail /usr/local/var/log/znapzend.err.log`
- checking the state of the daemon:

`sudo launchctl list | grep znap`

should return a status of "0"

`41833	0	homebrew.mxcl.znapzend`

## Alternative (and better) installation option: straight from the znapzend Github

Download the git to your home folder, and then issue a `sudo su`

`249  ZNAPVER=0.22.1
  251  ./configure --prefix=/opt/znapzend-${ZNAPVER}
  252  make
  253  make install
  254  ls -la /opt
  255  znapzend -v
  256  for x in /opt/znapzend-${ZNAPVER}/bin/*; do ln -fs ../../../$x /usr/local/bin/; done
  258  znapzend --version`
