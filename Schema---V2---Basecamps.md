For basecamps set up on worlds for prospecting. For the hardened prospectors and scientist types.

# Full Listing URL

http://ed-materializer-env.elasticbeanstalk.com/api/v2/basecamps

NOTE: This is a GET index url only. No other actions available.

# World Nested URL

To create a basecamp you must have a world to place it on. Therefore use this URL to access the full spectrum of HTTP verbs and actions. 

Sample with filtering:

http://ed-materializer-env.elasticbeanstalk.com/api/v2/worlds/1/basecamps

This will show all basecamps for the world of id 1. See (Worlds)[Schema---V2---Basecamps] for a full catalog of worlds.

Currently basecamps are imported from the "Monster" Distant Worlds spreadsheet [Surveys](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=574066838) page.

## Index Filters

* page
* name
* updater
* updated_before
* updated_after

(when accessing through Worlds nested url you are of course filtering on world too)

## Notes / Updates

* GET Index access only available for unnested access. It's just there for downloading purposes.
* This route will nest out to the (Site Survey)[Schema---V2---Site-Surveys] when they're implemented