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