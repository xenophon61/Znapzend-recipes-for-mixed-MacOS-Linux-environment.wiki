**Installing the wake-on-lan shell command**
This is necessary, in order to wake remote servers

- opted for `wakeonlan` which has an easy syntax and can be installed by [Homebrew](https://formulae.brew.sh/formula/wakeonlan#default):

`wakeonlan [MAC address]`

In scripts running under MacOS, including the znapzend setups, this is the command to add:

`/usr/local/bin/wakeonlan [target MAC address]`


**Caffeinating the commands (znapzend and rsync)**

- this is not strictly necessary
- if the ssh connection (initiated by znapzend) times out for any reason, one can simply edit the `.ssh/config` file and include (under Host *), as [per](https://carrollgroup.wordpress.com/2019/06/12/caffeinate-your-ssh/) here

`PermitLocalCommand yes`

`LocalCommand caffeinate -w $PPID &`

**Applescript to automate clone creation**
The rationale for this is as follows: znapzend can only update `readonly` zfs datasets on a live MacOS target (i.e. not strictly a backup server). To allow for actual editing, one must first create a clone.

The easiest way to do this is via an Applescript, with an embedded shell script.

```console
$ cat Clone.sh
```

