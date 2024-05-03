**Notes in reverse chronological order, trying to streamline znapzend deployment and eliminate hiccups**

May 3, 2024
- removed OpenCore Legacy Patcher
- upgraded to OpenZFSonOSX 2.2.3 release candidate 4 (the Catalina .pkg)
- edited the znapzend daemon .plist (see the procedure for the HomeBrew package here or here), to include these features

`<key>ProgramArguments</key>`

`	<array>`

`		<string>/usr/local/opt/znapzend/bin/znapzend</string>`

`		<string>--connectTimeout=120</string>`

`		<string>--features=compressed,skipIntermediates</string>`

`		<string>--logto=/usr/local/var/log/znapzend/znapzend.log</string>`

`</array>`


- did a "service" run to update all datasets, using the --runonce command:

`znapzend --features=compressed,skipIntermediates --runonce=<zfs dataset`