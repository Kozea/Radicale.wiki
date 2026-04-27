# Supported Features

**work-in-progress**

| Client | Type | Autodetect Addressbooks | Autodetect Calendars |
|-|-|-|-|
| [Thunderbird](../wiki/Client-Thunderbird) | Program | no (tested on 128.x) <br> yes (>= 137.x) (a) | yes (at least 128.x) |
| [Thunderbird](../wiki/Client-Thunderbird) | Program with "CardBook" AddOn | (need to be checked) | n/a |
| DAVx<sup>5</sup> | App | yes | yes |
| [InfCloud](../wiki/Client-InfCloud) | WebUI | yes | yes |
| [pimsync](../wiki/Client-pimsync) | CLI | yes | yes |
| Calendar on macOS | Program | N/A | yes |
| Contacts on macOS | Program | yes | no |

(a) https://github.com/Kozea/Radicale/discussions/1581

# Hints

## MacOS 

- OS prevents sending credentials if connection is not protected by TLS (HTTPS)