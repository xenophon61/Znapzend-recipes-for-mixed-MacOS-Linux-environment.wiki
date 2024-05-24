**Installing the wake-on-lan shell command**
This is necessary, in order to wake remote servers

- opted for `wakeonlan` which has an easy syntax and can be installed by [Homebrew](https://formulae.brew.sh/formula/wakeonlan#default):

`wakeonlan [MAC address]`

In scripts running under MacOS, including the znapzend setups, this is the command to add:

`/usr/local/bin/wakeonlan [target MAC address]`


**Caffeinating the commands (znapzend and rsync)**

- this is not necessary
- if the ssh connection (initiated by znapzend) times out for any reason, one can simply edit the `.ssh/config` file and include (under Host *), as [per](https://carrollgroup.wordpress.com/2019/06/12/caffeinate-your-ssh/) here

`PermitLocalCommand yes`

`LocalCommand caffeinate -w $PPID &`


**Trouble with MacOS targets (OpenZFSonOSX)**
As of this writing, there are reports of stability issues with OpenZFS in OS X (currently [version](https://openzfsonosx.org/wiki/Downloads) 2.2.2 for Sonoma), that may cause severe trouble, as outlined below

- user space [freezes and slowdowns](https://openzfsonosx.org/forum/viewtopic.php?f=26&t=3757&start=30)
- [kernel panics](https://github.com/openzfsonosx/openzfs/issues/127) during large zfs send/receive operations

I've been running OpenZFSonOSX for > 9 years, and never encountered instability up until now, and this only under specific circumstances. ZFS sending to a Linux server (one of znapzend's destinations) proceeds without issue.

More specifically, only a target MacOS machine is affected (the host sending snapshots, also running MacOS, is fine, but znapzend obviously fails). A workaround is to set the cache to none, as follows, on the target (i.e. backup) OS X zpool:

`zfs set primarycache=none <pool>`

`zfs set secondarycache=none <zpool>`

(the default is "all" for both)


**Addendum 26-Apr-24**
Was NOT able to resolve the instability with OpenZFSonOSX 2.2.2 at the receiving machine: znapzend transfers would freeze (hanged `zfs recv -F` process) and the Finder / Time Machine would become unresponsive.
Shutdown also did not work (had to force shutdown with the power button) and the ensuing startup issued a `watchdog` process kernel panic.

Downgrading to OpenZFSonOSX 2.2.0 (from the "Sonoma repack.dmg" [here](https://openzfsonosx.org/w/images/c/c2/OpenZFS_on_OS_X_2.2.0.REPACK.dmg)) resolved all issues! Things couldn't be smoother, and reverted to the default `zfs primary/secondarycache=all`.

Hope this helps, and perhaps the upcoming 2.2.3 release will be OK.

**Addendum, 7-May-24**
- it appears that instability declares itself when Spotlight indexing on the source dataset is enabled (and brought over to the target)
- one must disable Spotlight, as outlined in the OpenZFSonOSX [wiki](https://openzfsonosx.org/wiki/Stopping_Spotlight_etc._from_changing_ZFS_without_permission)
- If Spotlight is enabled on the target, L2ARC balloons and zpool iostat numbers plummet, eventually leading to a system freeze/hang/kernel panic (`org.openzfsonosx.zfs` panics within the `mds_stores` process)
- I've installed the release candidate of OpenZFSonOSX 2.2.3rc4, in both source and target machines, released the primary and secondary caches (both set to their default "all")
- disabled OpenCore Legacy Patcher at some point, so I'm not sure if this was contributing
- things appear to be running smoothly with these changes, which supercede the above advice