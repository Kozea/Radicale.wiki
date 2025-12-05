# Server Statistics

## Server Statistics using logwatch

Since 3.3.3 there is a logwatch example configuration bundled, can be found here: https://github.com/Kozea/Radicale/tree/master/contrib/logwatch

## Server Statistics using logwatch on Fedora/Enterprise Linux

A sub-package named "radicale3-logwatch" is avaiable and works out-of-the-box after installation

## Server Statistics using logwatch in a manual way

Preconditions on a Linux system:
* Perl is installed
* Logwatch service file is available
* Radicale logfile to analyze is available
```
## service file is stored in default logwatch directory
cat radicale.log | LOGWATCH_DETAIL_LEVEL=10 perl /usr/share/logwatch/scripts/services/radicale

## service file used from Radicale repository
cat radicale.log | LOGWATCH_DETAIL_LEVEL=10 perl contrib/logwatch/radicale
```





