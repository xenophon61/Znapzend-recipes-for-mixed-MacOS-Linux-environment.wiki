The key issue revolves around the "casesensitivity" feature, which is NOT compatible with MacOS ― the pool is mounted as "HFS+ (case-sensitive)" and is essentially unusable.

Creating a pool in MacOS (using spinning disks) should resemble this:

`zpool create -o ashift=12 -O casesensitivity=insensitive -O normalization=formD -O checksum=edonr -O compression=lz4 -O atime=off [pool name] /dev/diskX`