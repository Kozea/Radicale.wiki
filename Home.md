**(info) contributions are very welcome!**

# Radicale Major Versions

|**Major Version**|**Support Status**|**Duration/Latest Release**|**Documentation**|
|-|-|-|-|
| 3 | active | 2020-05 -> current | https://radicale.org/v3.html |
| 2 | expired | 2017-05 -> 2020-05 (2.1.12) | https://radicale.org/v2.html |
| 1 | expired | 2016-02 -> 2020-05 (1.1.7) | https://radicale.org/v1.html |

## Upgrade instructions
- 1->2: https://radicale.org/v2.html#migration-from-1xx-to-2xx
- 2->3: https://github.com/Kozea/Radicale/blob/3.0.0/NEWS.md#upgrade-checklist

# Radicale Requirements

## Radicale Major Version 3

### Tested Python Versions

| **Python Version** |**3.9**|**3.10**|**3.11**|**3.12**|**3.13**|**3.14**|**3.15**|**3.16**|
|-|-|-|-|-|-|-|-|-|
| **Python EOSL** | 2024-10<br>EL/LTS | 2025-10 | 2026-10 | 2027-10<br>EL/LTS | 2028-10 | 2029-10 | 2030-10 | 2031-10 | 2032-10 |
| **Radicale Version** |3.1.0 -> |3.1.0 -> |3.1.9 -> |3.1.9 -> |3.2.3 -> |3.3.2 -> |3.7.5 -> |TBD |

See also
- https://devguide.python.org/versions/

#### Linux LTS Support

| **Linux LTS** | **EOSL** | **Systemd<br>2026-12-06** | **Python Version<br>"base"<br>EL: RP** | **Python Version<br>"stream/available"<br>EL: RA** |
|-|-|-|-|-|
| Enterprise Linux 8 | 2029-05 | 239 | 3.6 -> 2029-05 | 3.8 -> 2023-05 (EoSL)<br>3.9 -> 2025-11 (EoSL)<br>3.11 -> 2026-05 (EoSL)<br>3.12 -> 2029-05 (LTS) (*8)<br> |
| Enterprise Linux 9 | 2032-05 | 252 | 3.9 -> 2032-05 (LTS) (*) | 3.11 -> 2026-05 (EoSL)<br>3.12 -> 2027-04 |
| Enterprise Linux 10 | 2032-05 | 257 | 3.12 -> 2035-05 (LTS) (*) | |
| Ubuntu 22.04 LTS | 2032-05 (U) | ? | 3.8 (UP) | 3.9 (UP) |
| Ubuntu 24.04 LTS | 2034-05 (U) | ? | 3.10 (UP) | 3.11 (UP) |
| Ubuntu 26.04 LTS | 2036-05 ? | ? | ?? | ?? |

(RP) https://access.redhat.com/solutions/6879401 (requires a valid subscription to access)

(RA) https://access.redhat.com/support/policy/updates/rhel-app-streams-life-cycle

(LTS) Long-Term-Support by Red Hat

(U) https://ubuntu.com/about/release-cycle

(UP) https://ubuntu.com/developers/docs/reference/availability/python/

(*) Currently used for EPEL builds

(8) Selected for EPEL builds since 3.5.7-3

### External Modules

(work-in-progress)

| **Module** | **Version** | **URL** | **Comment** | **Dependencies** | **Radicale<br>Version** |
|-|-|-|-|-|-|
| vobject | >= 0.9.6 | https://pypi.org/project/vobject/ | Github: https://github.com/py-vobject/vobject<br>_(successor of https://github.com/eventable/vobject)_  | | < 3.9.4 |
| vobject | >= 0.9.8<br>< 1.0.0 | https://pypi.org/project/vobject/ | Github: https://github.com/py-vobject/vobject<br>_(successor of https://github.com/eventable/vobject)_  | | >= 3.9.4 |
| pytz | | https://pypi.org/project/pytz/ | required for timezone conversion by vobject | | |
| defusedxml | >= 0.6.0 | https://pypi.org/project/defusedxml/ | | |
| passlib(original) | >= 1.7.2 | https://pypi.org/project/passlib/ | https://foss.heptapod.net/python-libs/passlib<br>_(stale since 2020 but still supported)_ | bcrypt < 5.0.0 | < 3.6.0 | 
| passlib(libpass) | >= 1.9.3 | https://pypi.org/project/libpass/ | Github: https://github.com/notypecheck/passlib | bcrypt >= 5.0.0 | >= 3.6.0 |
| passlib(takeover) | >= 1.9.6 | https://pypi.org/project/passlib/ | Github: https://github.com/notypecheck/passlib | bcrypt >= 5.0.0 | >= 3.9.3 |
| bcrypt | >= 4.0.0<br>< 5.0.0 | https://pypi.org/project/bcrypt/ | required in case of `htpasswd` file using authentication using _bcrypt_ hashes | (1) | |
| bcrypt | >= 5.0.0 | https://pypi.org/project/bcrypt/ | required in case of `htpasswd` file user authentication using _bcrypt_ hashes |  passlib(libpass) >= 1.9.3 | >= 3.6.0 |
| argon2-cffi | >= 21.3.0 ??? | https://pypi.org/project/argon2-cffi/ | required in case of `htpasswd` file user authentication using _argon2_ hashes | | >= 3.5.3 |
| pika | >= 1.1.0 | https://pypi.org/project/pika/ | required for RabbitMQ hook support | | >= 3.2.0 |
| ldap3 | >= ? | https://pypi.org/project/ldap3/ | required for user authentication via LDAP | | >= 3.3.0 |
| pam | >= 2.0.2 | https://pypi.org/project/python-pam/ | required for user authentication via PAM | | >= 3.4.2 |
| packaging | | https://pypi.org/project/packaging/ | required for module version checks | | >= 3.6.0 |
| requests | | https://pypi.org/project/requests/ | required for user authentication via OAUTH2 | | >= 3.5.0 |
| datetime|  | https://pypi.org/project/pytz/ | required for timezone conversion | | |
| datetime| >=2.7.0 | https://pypi.org/project/pytz/ | required for timezone conversion | | >= 3.9.5 |
| hypercorn | >= 0.17 | https://pypi.org/project/hypercorn/ | alternative internal webserver | | >= 3.9.0 |
| cheroot | >= 8.5.0 | https://pypi.org/project/cheroot/ | alternative internal webserver | | >= 3.9.0  |

(1) in case bcrypt < 5.0.0 and radicale >= 3.6.0 is used one can downgrade/revert dependency change by
```
sed -i 's|libpass[^"]*|passlib|' pyproject.toml
sed -i 's|libpass[^"]*|passlib|' setup.py.legacy
```

# Radicale Installation

- [[Simple installation]].
- [[Production-ready installation]].
- [[Installing on OpenBSD]]
- [[Installing on Debian or Ubuntu Linux]]
- [[Installing on Docker]]

# Server configuration

- [[Server Diagnostics - Troubleshooting]]
- [[Performance Tuning]]

## Authentication

- [[LDAP authentication]]

## Storage

- [[Collection Storage]]
- [[Sharing Collections]]

## Reverse Proxy

- [[Reverse Proxy Hints]]
- [[Reverse Proxy Diagnostics Troubleshooting]]

# Clients

- [[Client Status]]

# Extensions/Helpers (external)

- [Calendar portal for Radicale](https://github.com/lianergoist/caldav)
- [Radicale UI and admin backend (alternative)](https://github.com/Cosmekaili-creator/RadUI)