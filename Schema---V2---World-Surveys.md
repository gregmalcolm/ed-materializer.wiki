Details on what materials have been found on each world per commander

This data supplements the Worlds interface with a list of which materials have been found on a world. Ideal for Jumpium Hunter type prospectors who want to just log the basics quickly. It is NOT required that a commander logs into the Worlds Table first. For more detailed numerical logging see (Site Surveys)[Schema---V2---Site-Surveys]

Delete requests will only be honoured when received from the original creator.

## Full Listing URL

Example with filtering:

http://api.edmaterializer.com/api/v2/world_surveys?commander=marlon%20blake

## World Nested URL

You can also access World Surveys by nesting off of a Worlds route:

http://api.edmaterializer.com/api/v2/worlds/200/world_surveys

This will show all the worlds_surveys for the world of id 200.

## Other details

Currently worlds materials are imported from the "Monster" Distant Worlds spreadsheet [Surveys](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=574066838) page.

## Filters

Add filters on the GET "index" round as querystring params in the url:

(eg http://example.com/things/?filter1=a&filter2=b)

* page
* system
* world
* commander
* updated_before
* updated_after

## Sorting

Use `sort` (column name) and `direction` (asc or desc). Eg:

`?sort=created_at&direction=desc`

## Notes / Updates

* Right now v1 and v2 World Survey is using the same table on the server. V2 just limits the fields exposed to the world basics plus materials. V1 World Survey is deprecated so the extra columns will be deleted eventually.
* **NOTE:** Going to change it so World Surveys using world_ids and the record is shared between commanders.
* Application users (EDDiscovery) must submit a "user" root level param so we can discern if the request is legal for updates or deletes.