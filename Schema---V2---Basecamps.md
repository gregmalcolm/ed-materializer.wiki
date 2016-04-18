Basecamps can optionally be added to worlds and be referenced by Surveys (using basecamp_id). They provide some details about the locations of surveys and the kind of terrain at the start point. More useful to scientific prospectors.

## Full Listing URL

http://api.edmaterializer.com/api/v2/basecamps

## World Nested URL

To create a basecamp you must have a world to place it on. For convenience you can nest the basecamp route off of the worlds "show" route.

http://api.edmaterializer.com/api/v2/worlds/1/basecamps

This will show all basecamps for the world of id 1. See (Worlds)[Schema---V2---Basecamps] for a full catalog of worlds.

## Tree view

When listing a basecamp by it's id a tree view is now provided which lists all child site_surveys:

http://api.edmaterializer.com/api/v2/basecamps/825

## Import details

Currently basecamps are imported from the "Monster" Distant Worlds spreadsheet [Surveys](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=574066838) page.

## Index Filters

Add filters on the GET "index" round as querystring params in the url:

(eg http://example.com/things/?filter1=a&filter2=b)

* page
* world_id
* name
* updater
* updated_before
* updated_after

(when accessing through Worlds nested url you are of course filtering on world too)

## Sorting

Use `sort` (column name) and `direction` (asc or desc). Eg:

`?sort=created_at&direction=desc`

## Notes / Updates

* This route can be nested out from the worlds route
* Site Surveys can be nested out from this unnested version of this route
* Application users (EDDiscovery) must submit a "user" root level param so we can discern if the request is legal for updates or deletes.