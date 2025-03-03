# General

* Source: https://inf-it.com/open-source/clients/infcloud/
* Installation instructions: https://inf-it.com/infcloud/readme.txt

# Precondition

* Radicale is running behind same reverse proxy as "InfCloud" is served and `/radicale` is forwarded from reverse proxy to local server port

# Download

```bash
## Example for version 0.13.1
# Download to temporary directory
wget -P /tmp/ https://inf-it.com/open-source/download/InfCloud_0.13.1.zip
```

# Install

## Fedora/Enterprise Linux

```bash
## Example for version 0.13.1
# Take from temporary directory
# Extract into public accessible web server directory
unzip -d /var/www/html/ /tmp/InfCloud_0.13.1.zip
```


# Configuration

## Configuration InfCloud

Adjust `config.js` related to 

```javascript
var globalNetworkCheckSettings={
        href: location.protocol+'//'+location.hostname+
                (location.port ? ':'+location.port: '')+
                location.pathname.replace(RegExp('/+[^/]+/*(index\.html)?$'),'')+
                '/caldav.php/',
        timeOut: 90000,
        lockTimeOut: 10000,
        checkContentType: true,
        settingsAccount: true,
        delegation: true,
        additionalResources: [],
        hrefLabel: null,
        forceReadOnly: null,
        ignoreAlarms: false,
        backgroundCalendars: []
}
```

like

```diff
--- /var/www/html/infcloud/config.js	2015-09-22 15:30:10.000000000 +0200
+++ /var/www/html/infcloud/config.js	2025-03-02 08:15:11.632058206 +0100
@@ -335,11 +335,11 @@
 	href: location.protocol+'//'+location.hostname+
 		(location.port ? ':'+location.port: '')+
 		location.pathname.replace(RegExp('/+[^/]+/*(index\.html)?$'),'')+
-		'/caldav.php/',
+		'/radicale/',
 	timeOut: 90000,
 	lockTimeOut: 10000,
 	checkContentType: true,
-	settingsAccount: true,
+	settingsAccount: false,
 	delegation: true,
 	additionalResources: [],
 	hrefLabel: null,
```

## Configuration Radicale "rights"

```
# Allow reading base of user collections
[base]
user: .+
collection:
permissions: R

# Allow reading and writing principal collection (same as username)
[principal]
user: .+
collection: {user}
permissions: RW

# Allow reading and writing calendars and address books that are direct
# children of the principal collection
[children]
user: .+
collection: {user}/[^/]+
permissions: rw
```