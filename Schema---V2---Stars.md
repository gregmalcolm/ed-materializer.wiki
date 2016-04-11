http://api.edmaterializer.com/api/v2/stars/

With filtering:

http://api.edmaterializer.com/api/v2/stars/?system=HIP%2098020

Currently stars are imported from the "Monster" Distant Worlds spreadsheet's [Systems](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=2126209210) page using an assumption that the primary star is "" for single star systems or "A" for multi-star systems.

Only one record is kept per star, the record is shared by commanders. The last commander to update is the "updater" field. If it's imported from the monster spread sheet it'll be "DW Spreadsheet"

Delete requests will only be accepted when received from the original creator.

## Filters

Add filters on the GET "index" round as querystring params in the url:

(eg http://example.com/things/?filter1=a&filter2=b)

* page
* system
* star
* updater
* updated_before
* updated_after

## Sorting

Use `sort` (column name) and `direction` (asc or desc). Eg:

`?sort=created_at&direction=desc`

## Notes / Updates

* Querying is slightly different from v1. No longer enclosing queries in "q". so ?system=Sol would filter on Sol 
* Renamed `star_type` to `spectral_class` 
* Renamed `subclass` to `spectral_subclass`
* Renamed `note` to `notes`
* Added image_url for attaching images from external sites like imgur
* Application users (EDDiscovery) must submit a "user" root level param so we can descern if the request is legal for updates or deletes.
* System name changes (other than case changes) are not supported. To change a system name apply the change to the the new parent system resource.