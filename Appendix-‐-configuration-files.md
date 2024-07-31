(as of late July, 2024)

# MacOS source machine
## the znapzend daemon at /Library/LaunchDaemons:
```
> cat /Library/LaunchDaemons/org.znapzend.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>EnvironmentVariables</key>
	<dict>
		<key>PATH</key>
		<string>/usr/local/zfs/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
	</dict>
	<key>KeepAlive</key>
	<dict>
		<key>Crashed</key>
		<false/>
	</dict>
	<key>Label</key>
	<string>org.znapzend</string>
	<key>ProgramArguments</key>
	<array>
		<string>/opt/znapzend-0.22.1/bin/znapzend</string>
		<string>--connectTimeout=512</string>
		<string>--features=oracleMode,compressed</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/var/log/org.znapzend.stderr</string>
	<key>StandardOutPath</key>
	<string>/var/log/org.znapzend.stdout</string>
	<key>ThrottleInterval</key>
	<integer>30</integer>
</dict>
</plist>
```

Commands to invoke and stop the daemon

```
sudo launchctl load -w /Library/LaunchDaemons/org.znapzend.plist
> sudo launchctl list | grep znap
49960	0	org.znapzend
sudo launchctl unload /Library/LaunchDaemons/org.znapzend.plist
```

Note: after startup, the znapzend daemon fails to load properly (launchctl error code 255). Have not been able to figure out the cause, and resorted to manually running the commands to load it.


# Linux source machine (Proxmox VE)

# MacOS target machine