# Server Statistics

## Server Statistics using logwatch

Since 3.3.3 there is a logwatch example configuration bundled, can be found here: https://github.com/Kozea/Radicale/tree/master/contrib/logwatch

## Server Statistics using logwatch on Fedora/Enterprise Linux

A sub-package named "radicale3-logwatch" is avaiable and works out-of-the-box after installation

## Server Statistics using logwatch in a manual way

Preconditions:
* Perl is installed on a Linux system
* Logfile is available on a Linux system

```
cat /tmp/radicale.log | LOGWATCH_DETAIL_LEVEL=10 perl /usr/share/logwatch/scripts/services/radicale
```





