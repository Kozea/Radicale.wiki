# Radicale >= 3.0.0

## Example for a storage layout incl. shared calendar/addressbook
* `[d]`: directory
* `[f]`: file
* `[l]`: softlink

```
[d] /var
└─[d] /lib
  └─[d] /radicale
    └─[d] /collections
      └─[d] /collection-root
        ├─[d] USER1
        │ ├─[d] MyCalendar (Collection)
        │ │ ├─[d] .Radicale.cache (automatic generated)
        │ │ ├─[f] .Radicale.props (set: VEVENT)
        │ │ ├─[f] schedule1.ics
        │ │ ├...
        │ │ └─[f] scheduleX.ics
        │ ├─[d] MyAddressbook (Collection)
        │ │ ├─[d] .Radicale.cache (automatic generated)
        │ │ ├─[f] .Radicale.props (set: VJOURNAL)
        │ │ ├─[f] contact1.vcf
        │ │ ├...
        │ │ └─[f] contactX.vcf
        │ ├─[l] GroupAddressbook1 -> ../SHARED/GroupAddressbook1
        │ └─[l] GroupCalendar1 -> ../SHARED/GroupCalendar1
        │
        ├─[d] USER2
        │ ├ ...
        │ ├─[l] GroupAddressbook2 -> ../SHARED/GroupAddressbook2
        │ └─[l] GroupCalendar2 -> ../SHARED/GroupCalendar2
        │
        └─[d] SHARED
          ├─[d] GroupCalendar1 (Collection)
          │ ├─[d] .Radicale.cache (automatic generated)
          │ ├─[f] .Radicale.props (set: VEVENT)
          │ ├─[f] sharedschedule1.ics
          │ ├─[f] ...
          │ └─[f] sharedscheduleX.ics
          ├─[d] GroupCalendar2 (Collection)
          ...
          ├─[d] GroupAddressbook1 (Collection)
          │ ├─[d] .Radicale.cache (automatic generated)
          │ ├─[f] .Radicale.props (set: VJOURNAL)
          │ ├─[f] sharedcontact1.vcf
          │ ├─[f] ...
          │ └─[f] sharedcontactX.vcf
          ├─[d] GroupAddressbook2 (Collection)
          ...
```

## Collection

Collection on storage is always a directory containing

### Files: *.ics / *.vcf

| **Collection Type** | **Files** |
|-|-|
| VCALENDAR | *.ics |
| VADDRESSBOOK | *.vcf |

### File: .Radicale.props

Property file of collection

Example using `jq` for pretty-print

```
jq . .Radicale.props 
{
  "C:calendar-description": "Schedules",
  "C:supported-calendar-component-set": "VEVENT,VJOURNAL,VTODO",
  "D:displayname": "Schedules",
  "ICAL:calendar-color": "#ffc000ff",
  "tag": "VCALENDAR"
}
```

### Directory: .Radicale.cache

#### Directory: .Radicale.cache/history

(TODO)

#### Directory: .Radicale.cache/item

(TODO)

#### Directory: .Radicale.cache/sync-token

(TODO)


