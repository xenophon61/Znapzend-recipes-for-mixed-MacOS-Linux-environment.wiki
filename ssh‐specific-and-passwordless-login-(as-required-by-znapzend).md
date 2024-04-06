It seems that MacOS clients only accept ssh keys of the **25519** type (apparently higher security than plain rsa). For this reason, one must set up passwordless login using such a key, as follows:

`ssh-keygen -t ed25519`

`ssh-copy-id -i ~/.ssh/id_ed25519 [username]@[MacOS remote hostname].local`

`ssh-copy-id -i ~/.ssh/id_ed25519 root@[MacOS remote hostname]`


... and then test the connection using ssh (add the `-v` flag to verify which key was used).

**An empiric obvervation**

Say you have been connecting all along with plain rsa keys, and now using the 25519 key. A situation may arise where `~/.ssh/knownhosts` has multiple keys and the znapzend daemon throws "Permission denied (publickey,password,keyboard-interactive)" errors.

It's probably best to clean things up, by removing the keys. This should be done both at your user .ssh directory and after issuing a `sudo su`, for the root directory, as follows:


`ssh-keygen -f ~/.ssh/known_hosts -R [localhostname]`

Then, recreate the key, say as root, but also under the user running znapzend:


`sh-3.2# ssh-keygen -t ed25519`

`sh-3.2# ssh-copy-id -i ~/.ssh/id_ed25519.pub [username]@[remotehost]`


This procedure works nicely in MacOS Sonoma, for a remote Sonoma host.


**References**
- a Medium article detailing the procedure to obtain an [25519](https://medium.com/risan/upgrade-your-ssh-key-to-ed25519-c6e8d60d3c54) key