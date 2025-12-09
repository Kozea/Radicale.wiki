# Server Statistics

## Server Statistics using logwatch

Since 3.3.3 there is a logwatch example configuration bundled, can be found here: https://github.com/Kozea/Radicale/tree/master/contrib/logwatch

### Server Statistics using logwatch on Fedora/Enterprise Linux

A sub-package named "radicale3-logwatch" is available and works out-of-the-box after installation

### Server Statistics using logwatch in a manual way

Preconditions on a Linux system:
* Perl is installed
* Logwatch service file is available
* Radicale logfile to analyze is available

Examples:
```bash
## service file is stored in default logwatch directory
# source: logfile
cat radicale.log | LOGWATCH_DETAIL_LEVEL=10 perl /usr/share/logwatch/scripts/services/radicale
# source: journald since last boot
journalctl -b 0 -u radicale | LOGWATCH_DETAIL_LEVEL=10 perl /usr/share/logwatch/scripts/services/radicale

## service file used from Radicale repository
# source: logfile
cat radicale.log | LOGWATCH_DETAIL_LEVEL=10 perl contrib/logwatch/radicale
# source: journald since last boot
journalctl -b 0 -u radicale | LOGWATCH_DETAIL_LEVEL=10 perl contrib/logwatch/radicale
```

### Example output as of 3.5.9

```
**Loglevel counters**
Loglevel           |     cnt | ratio |
--------------------------------------
INFO               |   12575 |   98% |
WARNING            |     134 |    1% |
--------------------------------------
                   |   12709 |  100% |

**Request counters (D=<depth>)**
Request            |     cnt | ratio |
--------------------------------------
DELETE             |       4 |    0% |
GET                |     225 |    5% |
OPTIONS            |      23 |    0% |
PROPFIND:D=0       |    1769 |   40% |
PROPFIND:D=1       |     282 |    6% |
PUT                |     298 |    6% |
REPORT             |      53 |    1% |
REPORT:D=0         |       2 |    0% |
REPORT:D=1         |    1720 |   39% |
--------------------------------------
                   |    4376 |  100% |

**Response result counters ((D=<depth> R=<result>)**
Response           |     cnt | ratio |
--------------------------------------
DELETE:R=200       |       4 |    0% |
GET:R=200          |     225 |    5% |
OPTIONS:R=200      |      23 |    0% |
PROPFIND:D=0:R=207 |    1769 |   41% |
PROPFIND:D=1:R=207 |     282 |    6% |
PUT:R=201          |      13 |    0% |
PUT:R=204          |      17 |    0% |
PUT:R=412          |     134 |    3% |
REPORT:D=0:R=207   |       2 |    0% |
REPORT:D=1:R=207   |    1720 |   40% |
REPORT:R=207       |      53 |    1% |
--------------------------------------
                   |    4242 |  100% |

**Successful login counters**
Login               |     cnt | ratio |
---------------------------------------
user1               |     737 |   18% |
user2               |     161 |    4% |
user3               |      72 |    1% |
user4               |     367 |    9% |
user5               |     111 |    2% |
user6               |    1211 |   30% |
user7               |    1362 |   33% |
---------------------------------------
                    |    4021 |  100% |

**Response timings (counts, seconds) (D=<depth> R=<result>)**
Response           |     cnt |     min |     max |     avg |
------------------------------------------------------------
DELETE:R=200       |       4 |   0.688 |   0.688 |   0.457 |
GET:R=200          |     225 |   0.003 |   0.556 |   0.011 |
OPTIONS:R=200      |      23 |   0.020 |   0.074 |   0.024 |
PROPFIND:D=0:R=207 |    1769 |   3.541 |  18.925 |   1.963 |
PROPFIND:D=1:R=207 |     282 |   5.887 |  39.226 |   9.595 |
PUT:R=201          |      13 |   0.696 |  17.813 |   2.479 |
PUT:R=204          |      17 |   1.485 |   5.764 |   1.116 |
PUT:R=412          |     134 |   0.120 |  16.072 |   0.303 |
REPORT:D=0:R=207   |       2 |   0.193 |   0.419 |   0.306 |
REPORT:D=1:R=207   |    1720 |   9.108 |  17.606 |   1.192 |
REPORT:R=207       |      53 |   0.152 |   0.202 |   0.108 |
------------------------------------------------------------

**Response sizes (counts, bytes: gzip) (D=<depth> R=<result>)**
Response           |     cnt |       min |       max |       avg |
------------------------------------------------------------------
DELETE:R=200       |       4 |       189 |       195 |       191 |
PROPFIND:D=0:R=207 |    1769 |       185 |       538 |       482 |
PROPFIND:D=1:R=207 |      83 |       557 |     39794 |      3656 |
PUT:R=412          |     134 |        40 |        40 |        40 |
REPORT:D=0:R=207   |       2 |       176 |       176 |       176 |
REPORT:D=1:R=207   |     280 |       175 |     19336 |      4366 |
REPORT:R=207       |      53 |       632 |      1191 |       821 |
------------------------------------------------------------------

**Response sizes (counts, bytes: plain) (D=<depth> R=<result>)**
Response           |     cnt |       min |       max |       avg |
------------------------------------------------------------------
GET:R=200          |     225 |      9386 |     29371 |      9741 |
PROPFIND:D=1:R=207 |     199 |     17638 |    156654 |    103423 |
REPORT:D=1:R=207   |    1440 |       331 |    341882 |     83132 |
------------------------------------------------------------------

**Other Events**
Radicale server started: 2 Time(s)
Radicale server stopped: 4 Time(s)
Successful login: 4021 Time(s)

**Unmatched Entries**
Dec 03 07:12:33 server systemd[1]: Starting Radicale CalDAV and CardDAV server...: 1 Time(s)
Dec 03 07:12:34 server systemd[1]: Started Radicale CalDAV and CardDAV server.: 1 Time(s)
Dec 05 16:41:09 server systemd[1]: Started Radicale CalDAV and CardDAV server.: 1 Time(s)
Dec 05 16:41:09 server systemd[1]: Starting Radicale CalDAV and CardDAV server...: 1 Time(s)
Dec 05 16:41:09 server systemd[1]: Stopped Radicale CalDAV and CardDAV server.: 1 Time(s)
Dec 05 16:41:09 server systemd[1]: radicale.service: Consumed 21min 16.170s CPU time.: 1 Time(s)
Dec 05 16:41:09 server systemd[1]: radicale.service: Deactivated successfully.: 1 Time(s)
Dec 05 16:41:14 server systemd[1]: Stopped Radicale CalDAV and CardDAV server.: 1 Time(s)
Dec 05 16:41:14 server systemd[1]: radicale.service: Deactivated successfully.: 1 Time(s)

```




