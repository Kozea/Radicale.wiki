To use Fail2Ban with radicale change Logging to `INFO`

Configs for fail2ban

filter http/https:

```
[INCLUDES]
before = common.conf

[Definition]
failregex = ^.*\sfor\s\'\/\'\sreceived\sfrom\s\'<HOST>\'.*\n^^.*Failed\slogin\sattempt:\s
ignoreregex =

[Init]
maxlines = 4
```

filter webdav:

```
[INCLUDES]
before = common.conf

[Definition]
failregex = ^.*Failed\slogin\sattempt.*\n^.*\n^.*\s\'\/.well\-known.*\sfrom\s\'<HOST>\'
ignoreregex =

[Init]
maxlines = 3

```

jail:
```
[radicale]
enabled = true
port = 80,443
filter = radicale
action = iptables-allports[name=radicale]
logpath = /var/log/remotelogs/192.168.50.115/radicale-logins.log
maxretry = 2
bantime = -1
ignoreip = 192.168.50.0/24
findtime = 14400
```
