# Running a script on the destination, to check (and return) a condition

This is relevant to the presendcmdfail feature, allowing the znapzend backup plan to check for a condition and, depending on the result, proceed or abort the transfer.

Here's a sample excerpt

```zfs
dst_b=username@destinationserver:zpoolname/dataset
dst_b_mbuffer=off
dst_b_mbuffer_size=1G
dst_b_plan=1weeks=>1days,1months=>1days
dst_b_precmd=/usr/bin/ssh -A username@destinationserver "/Users/username/DontZEND.sh"
dst_b_pstcmd=off
```