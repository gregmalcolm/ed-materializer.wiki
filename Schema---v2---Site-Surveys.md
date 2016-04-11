For basecamps set up on worlds for prospecting. For the hardened prospectors and scientist types.

## Full Listing URL

http://api.edmaterializer.com/api/v2/site_surveys?commander=Marlon%20Blake

## Basecamp Nested URL

To create a Site Survey you must have a "Basecamp" to place it on. For convenience you can nest the basecamp route off of the basecamps unnested "show" route.

Example:

http://api.edmaterializer.com/api/v2/basecamps/1/site_surveys

This will show all basecamps for the basecamps of id 1. See (Basecamps)[Schema---V2---Basecamps] for a full catalog of basecamps.

## Other details

Currently site_surveys are imported from the "Monster" Distant Worlds spreadsheet [Logs](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=0) page.

Site Surveys differ from World Surveys in that they require a basecamp and are stored on a per commander basis. It's ideal for the serious scientist/researcher type.

## Index Filters

Add filters on the GET "index" round as querystring params in the url:

(eg http://example.com/things/?filter1=a&filter2=b)

* page
* world_id
* basecamp_id
* resource
* commander
* updated_before
* updated_after

## Sorting

Use `sort` (column name) and `direction` (asc or desc). Eg:

`?sort=created_at&direction=desc`

(when accessing through Basecamps nested url you are of course filtering on basecamp too)

## Notes / Updates

* Trying to build a Site Survey off of a nested basecamp url will not work. The "worlds" part becomes irrelevant when you have a basecamp.