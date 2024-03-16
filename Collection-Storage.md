# Radicale >= 3.0.0

Collection on storage is always a directory containing

## Files: *.ics / *.vcf

| **Collection Type** | **Files** |
|-|-|
| VCALENDAR | *.ics |
| VADDRESSBOOK | *.vcf |

## File: .Radicale.props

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

## Directory: .Radicale.cache

### Directory: .Radicale.cache/history

(TODO)

### Directory: .Radicale.cache/item

(TODO)

### Directory: .Radicale.cache/sync-token

(TODO)


