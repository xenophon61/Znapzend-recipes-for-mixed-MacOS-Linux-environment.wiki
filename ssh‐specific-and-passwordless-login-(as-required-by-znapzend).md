It seems that MacOS clients only accept ssh keys of the **25519** type (apparently higher security than plain rsa). For this reason, one must set up passwordless login using such a key, as follows:

`ssh-keygen -t ed25519`

`ssh-copy-id -i ~/.ssh/id_ed25519 [username]@[MacOS remote hostname].local`

`ssh-copy-id -i ~/.ssh/id_ed25519 root@[MacOS remote hostname]`


... and then test the connection using ssh (add the `-v` flag to verify which key was used).


**References**
- a Medium article detailing the procedure to obtain an [25519](https://medium.com/risan/upgrade-your-ssh-key-to-ed25519-c6e8d60d3c54) key