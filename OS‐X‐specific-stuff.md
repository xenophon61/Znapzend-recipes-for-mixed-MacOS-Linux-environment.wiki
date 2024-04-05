**Installing the wake-on-lan shell command**
This is necessary, in order to wake remote servers

- opted for `wakeonlan` which has an easy syntax and can be installed by [Homebrew](https://formulae.brew.sh/formula/wakeonlan#default):

`wakeonlan [MAC address]`

**Caffeinating the commands (znapzend and rsync)**

**Trouble with MacOS targets (OpenZFSonOSX)**
As of this writing, there are some issues with OpenZFS in OS X (currently [version](https://openzfsonosx.org/wiki/Downloads) 2.2.2 for Sonoma), that may cause severe trouble, as outlined below

- user space [freezes and slowdowns](https://openzfsonosx.org/forum/viewtopic.php?f=26&t=3757&start=30)
- [kernel panics](https://github.com/openzfsonosx/openzfs/issues/127) during large zfs send/receive operations

In my case, the target MacOS machine is affected (znapzend on the host trying to run gets stuck). A workaround is to set the cache to none, as follows:

`zfs set primarycache=none <pool>`

`zfs set secondarycache=none <zpool>`