MacOS running Sonoma 14.4.1
- [OpenZFSonOSX](https://openzfsonosx.org) version 2.2.2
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


* here's what the daemon should look like:

`~ % cat /usr/local/Cellar/znapzend/0.21.2/homebrew.mxcl.znapzend.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>EnvironmentVariables</key>
	<dict>
		<key>PATH</key>
		<string>/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/zfs/bin</string>
	</dict>
	<key>KeepAlive</key>
	<true/>
	<key>Label</key>
	<string>homebrew.mxcl.znapzend</string>
	<key>LimitLoadToSessionType</key>
	<array>
		<string>Aqua</string>
		<string>Background</string>
		<string>LoginWindow</string>
		<string>StandardIO</string>
		<string>System</string>
	</array>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/opt/znapzend/bin/znapzend</string>
		<string>--connectTimeout=120</string>
		<string>--features=compressed,skipIntermediates</string>
		<string>--logto=/usr/local/var/log/znapzend/znapzend.log</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/usr/local/var/log/znapzend.err.log</string>
	<key>StandardOutPath</key>
	<string>/usr/local/var/log/znapzend.out.log</string>
	<key>WorkingDirectory</key>
	<string>/usr/local/var/run/znapzend</string>
</dict>
</plist>`


~ % cat /usr/local/Cellar/znapzend/0.21.2/homebrew.mxcl.znapzend.plist

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>EnvironmentVariables</key>
	<dict>
		<key>PATH</key>
		<string>/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/zfs/bin</string>
	</dict>
	<key>KeepAlive</key>
	<true/>
	<key>Label</key>
	<string>homebrew.mxcl.znapzend</string>
	<key>LimitLoadToSessionType</key>
	<array>
		<string>Aqua</string>
		<string>Background</string>
		<string>LoginWindow</string>
		<string>StandardIO</string>
		<string>System</string>
	</array>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/opt/znapzend/bin/znapzend</string>
		<string>--connectTimeout=120</string>
		<string>--features=compressed,skipIntermediates</string>
		<string>--logto=/usr/local/var/log/znapzend/znapzend.log</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/usr/local/var/log/znapzend.err.log</string>
	<key>StandardOutPath</key>
	<string>/usr/local/var/log/znapzend.out.log</string>
	<key>WorkingDirectory</key>
	<string>/usr/local/var/run/znapzend</string>
</dict>
</plist>
