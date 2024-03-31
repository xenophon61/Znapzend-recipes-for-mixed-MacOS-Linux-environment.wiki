Interoperability between MacOS machines with cross-platform-compatible zpools (i.e. non-case-sensitive) is very smooth. Znapzend can transfer data without difficulty, backing up to local zfs storage that is fully accessible. It also backs up to Proxmox.

A sample znapzendzetup is as follows:


`dst_a=root@sekeri-5.local:Sekeri5/eAtreio-backup/eAtreio`

`dst_a_plan=1months=>1days`

`dst_b=xenophoncosteas@uganda.local:uganda/eAtreio`

`dst_b_plan=1months=>1days`

`enabled=on`

`mbuffer=off`

`mbuffer_size=1G`

`post_znap_cmd=off`

`pre_znap_cmd=/usr/local/bin/wakeonlan a8:a1:59:be:79:b1`

`recursive=on`

`src=eAtreio`

`src_plan=1weeks=>30minutes,1months=>1days`

`tsformat=%Y-%m-%d-%H%M%S`

`zend_delay=0`


`dst_a=root@sekeri-5.local:Sekeri5/eAtreio-backup/eAtreio
dst_a_plan=1months=>1days
dst_b=xenophoncosteas@uganda.local:uganda/eAtreio
dst_b_plan=1months=>1days
enabled=on
mbuffer=off
mbuffer_size=1G
post_znap_cmd=off
pre_znap_cmd=/usr/local/bin/wakeonlan a8:a1:59:be:79:b1
recursive=on
src=eAtreio
src_plan=1weeks=>30minutes,1months=>1days
tsformat=%Y-%m-%d-%H%M%S
zend_delay=0`

For the case-sensitive zpools under Proxmox, one has to opt for `rsync`ing to the MacOS clients for backup.