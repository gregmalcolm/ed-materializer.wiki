Details on each world being prospected

http://api.edmaterializer.com/api/v2/worlds/

With filtering:

http://api.edmaterializer.com/api/v2/worlds?system=achenar

Currently worlds are imported from the "Monster" Distant Worlds spreadsheet [World](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=728822980) page.

Only one record is kept per world, the record is shared by commanders. The last commander to update is the "updater" field. If it's imported from the monster spread sheet it'll be "DW Spreadsheet"

The world's id is used as a foreign key (world_id) for Basecamps, Surveys and World Surveys

Delete requests will only be honoured when received from the original creator and only if there are no dependent surveys, world surveys or basecamps linked.

## Tree view

When listing a world by it's id a tree view is now provided which lists all depend information including world_surveys, basecamps and site_surveys:

http://api.edmaterializer.com/api/v2/worlds/825

## Filters

Add filters on the GET "index" round as querystring params in the url:

(eg http://example.com/things/?filter1=a&filter2=b)

* page
* system
* world
* updater
* updated_before
* updated_after

## Sorting

Use `sort` (column name) and `direction` (asc or desc). Eg:

`?sort=created_at&direction=desc`

## Notes / Updates

* Querying is slightly different from v1. No longer enclosing queries in "q". so ?system=Sol would filter on Sol 
* No materials data is included in this table
* Added image_url for attaching images from external sites like imgur
* Now includes child tables in the json when listed as a GET #show route
* Application users (EDDiscovery) must submit a "user" root level param so we can discern if the request is legal for updates or deletes.
* System name changes (other than case changes) are not supported. To change a system name apply the change to the the new parent system resource.