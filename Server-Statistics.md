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

### Example output as of 3.5.10

```
 **Loglevel counters**
 Loglevel           |     cnt | ratio |
 --------------------------------------
 CRITICAL           |       5 |    0% |
 INFO               |    5082 |   98% |
 WARNING            |      49 |    0% |
 --------------------------------------
                    |    5136 |  100% |
 
 **Request counters (D=<depth>)**
 Request            |     cnt | ratio |
 --------------------------------------
 GET                |      98 |    5% |
 OPTIONS            |       6 |    0% |
 PROPFIND:D=0       |     837 |   49% |
 PROPFIND:D=1       |     117 |    6% |
 PUT                |     112 |    6% |
 REPORT             |      19 |    1% |
 REPORT:D=1         |     488 |   29% |
 --------------------------------------
                    |    1677 |  100% |
 
 **Response result counters ((D=<depth> R=<result>)**
 Response           |     cnt | ratio |
 --------------------------------------
 GET:R=200          |      98 |    6% |
 OPTIONS:R=200      |       6 |    0% |
 PROPFIND:D=0:R=207 |     837 |   51% |
 PROPFIND:D=1:R=207 |     117 |    7% |
 PUT:R=201          |       4 |    0% |
 PUT:R=204          |      10 |    0% |
 PUT:R=412          |      49 |    3% |
 REPORT:D=1:R=207   |     488 |   29% |
 REPORT:R=207       |      19 |    1% |
 --------------------------------------
                    |    1628 |  100% |
 
 **Successful login counters**
 Login               |     cnt | ratio |
 ---------------------------------------
 user1               |     345 |   22% |
 user2               |      62 |    4% |
 user3               |     221 |   14% |
 user4               |      56 |    3% |
 user5               |     225 |   14% |
 user6               |     623 |   40% |
 ---------------------------------------
                     |    1532 |  100% |
 
 **Response timings (counts, seconds) (D=<depth> R=<result> F=<flags>)**
 *  Flags: ST:sync-token SC:sync-collection GCT:getctag GET:getetag
 Response                    |     cnt |     min |     max |     avg |
 ---------------------------------------------------------------------
 GET:R=200                   |      98 |   0.001 |   0.585 |   0.014 |
 OPTIONS:R=200               |       6 |   0.020 |   0.040 |   0.028 |
 PROPFIND:D=0:R=207          |      20 |   0.027 |   0.102 |   0.051 |
 PROPFIND:D=0:R=207:F=GCT    |       6 |   0.243 |   0.588 |   0.349 |
 PROPFIND:D=0:R=207:F=ST,GCT |     811 |   0.139 |  32.800 |   2.823 |
 PROPFIND:D=1:R=207          |      57 |   0.153 |   4.611 |   2.369 |
 PROPFIND:D=1:R=207:F=GET    |      60 |   1.676 |   8.089 |   3.971 |
 PUT:R=201                   |       4 |   0.816 |   8.772 |   2.835 |
 PUT:R=204                   |      10 |   0.414 |   8.968 |   1.512 |
 PUT:R=412                   |      49 |   0.109 |   2.168 |   0.291 |
 REPORT:D=1:R=207            |     136 |   0.092 |   9.778 |   1.505 |
 REPORT:D=1:R=207:F=GET      |     276 |   0.092 |  12.138 |   1.865 |
 REPORT:D=1:R=207:F=SC,GET   |      76 |   0.199 |  13.387 |   2.163 |
 REPORT:R=207                |       1 |   0.156 |   0.156 |   0.156 |
 REPORT:R=207:F=GET          |      18 |   0.102 |   0.323 |   0.155 |
 ---------------------------------------------------------------------
 
 **Response sizes (counts, bytes: gzip) (D=<depth> R=<result>)**
 Response           |     cnt |       min |       max |       avg |
 ------------------------------------------------------------------
 PROPFIND:D=0:R=207 |     837 |       185 |       538 |       471 |
 PROPFIND:D=1:R=207 |      70 |       557 |      9703 |      3911 |
 PUT:R=412          |      49 |        40 |        40 |        40 |
 REPORT:D=1:R=207   |     140 |       175 |     19863 |      3946 |
 REPORT:R=207       |      19 |       732 |      1422 |       891 |
 ------------------------------------------------------------------
 
 **Response sizes (counts, bytes: plain) (D=<depth> R=<result>)**
 Response           |     cnt |       min |       max |       avg |
 ------------------------------------------------------------------
 GET:R=200          |      98 |      9386 |     29371 |      9793 |
 PROPFIND:D=1:R=207 |      47 |     61589 |     61589 |     61589 |
 REPORT:D=1:R=207   |     348 |       332 |    345930 |     83838 |
 ------------------------------------------------------------------

 **Other Events**
 Profiling data per request PROPFIND: 60 Time(s)
 Profiling data per request REPORT: 9 Time(s)
 Radicale server started: 2 Time(s)
 Radicale server stopped: 4 Time(s)
 Successful login: 1532 Time(s)
 
 **Unmatched Entries**
 Failed to start Radicale CalDAV and CardDAV server.: 2 Time(s)
 Started Radicale CalDAV and CardDAV server.: 7 Time(s)
 Starting Radicale CalDAV and CardDAV server...: 7 Time(s)
 Stopped Radicale CalDAV and CardDAV server.: 7 Time(s)
```




