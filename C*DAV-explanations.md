(i) work in progress, for more see related RFCs
* [RFC3744: Web Distributed Authoring and Versioning (WebDAV) Access Control Protocol](https://www.rfc-editor.org/rfc/rfc3744)
* [RFC4791: Calendaring Extensions to WebDAV (CalDAV)](https://www.rfc-editor.org/rfc/rfc4791)
* [RFC5545: Internet Calendaring and Scheduling Core Object Specification (iCalendar)](https://www.rfc-editor.org/info/rfc5545)
* [RFC6350: vCard Format Specification](https://www.rfc-editor.org/rfc/rfc6350)
* [RFC6352: CardDAV: vCard Extensions to Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc6352)
* [RFC6578: CardDAV: Collection Synchronization for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc6578)

# Calls by clients

| Request | Condition | Return Code |
|-|-|-|
| PUT | new item | 201 Created |
| PUT | updating existing item | 204 No Content |
| GET | (download item or folder) | 200 |
| REPORT | (query for items) | 207 Multi-Status |
| PROPFIND | (find property of items) | 207 Multi-Status |

# Statistics

Example of a _logwatch_ output of a normal day on a personal server serving 7 users, counter values strongly depends on configured intervals on each client.

```
**Request counters (D=<depth>)**
 Request            |     cnt | ratio |
 --------------------------------------
 GET                |      98 |    7% |
 OPTIONS            |      12 |    0% |
 PROPFIND:D=0       |     791 |   63% |
 PROPFIND:D=1       |      58 |    4% |
 PUT                |      10 |    0% |
 REPORT             |      19 |    1% |
 REPORT:D=1         |     257 |   20% |
 --------------------------------------
                    |    1245 |  100% |
 
 **Response result counters ((D=<depth> R=<result>)**
 Response           |     cnt | ratio |
 --------------------------------------
 GET:R=200          |      98 |    7% |
 OPTIONS:R=200      |      12 |    0% |
 PROPFIND:D=0:R=207 |     791 |   63% |
 PROPFIND:D=1:R=207 |      58 |    4% |
 PUT:R=201          |      10 |    0% |
 REPORT:D=1:R=207   |     257 |   20% |
 REPORT:R=207       |      19 |    1% |
 --------------------------------------
                    |    1245 |  100% |

**Successful login counters**
 Login               |     cnt | ratio |
 ---------------------------------------
 user1               |     244 |   21% |
 user2               |      55 |    4% |
 user3               |      27 |    2% |
 user4               |     121 |   10% |
 user5               |      35 |    3% |
 user6               |     310 |   26% |
 user7               |     357 |   31% |
 ---------------------------------------
                     |    1149 |  100% |
 
 **Response timings (counts, seconds) (D=<depth> R=<result>)**
 Response           |     cnt |     min |     max |     avg |
 ------------------------------------------------------------
 GET:R=200          |      98 |   0.007 |   0.415 |   0.012 |
 OPTIONS:R=200      |      12 |   0.107 |   0.248 |   0.134 |
 PROPFIND:D=0:R=207 |     791 |   1.538 |  44.883 |   4.735 |
 PROPFIND:D=1:R=207 |      58 |   8.694 | 136.654 |  27.395 |
 PUT:R=201          |      10 |   1.285 |   2.024 |   1.487 |
 REPORT:D=1:R=207   |     257 |   0.845 |  33.798 |   1.451 |
 REPORT:R=207       |      19 |   0.282 |   0.393 |   0.333 |
 ------------------------------------------------------------
```