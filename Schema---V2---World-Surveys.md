**NOTE: I'm planning on changing this up a log shortly!**

Details on what materials have been found on each world per commander

http://ed-materializer-env.elasticbeanstalk.com/api/v2/world_surveys

Sample with filtering:

http://ed-materializer-env.elasticbeanstalk.com/api/v2/world_surveys?commander=marlon%20blake

Currently worlds materials are imported from the "Monster" Distant Worlds spreadsheet [Surveys](https://docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=574066838) page.

This data supplements the Worlds interface with a list of which materials have been found on a world. Ideal for Jumpium Hunter type prospectors who want to just log the basics quickly. It is NOT required that a commander logs into the Worlds Table first.

## Filters

Add filters on the GET "index" round as querystring params in the url:

(eg http://example.com/things/?filter1=a&filter2=b)

* page
* system
* world
* commander
* updated_before
* updated_after

## Notes / Updates

* Right now v1 and v2 World Survey is using the same table on the server. V2 just limits the fields exposed to the world basics plus materials. V1 World Survey is deprecated so the extra columns will be deleted eventually.
* **NOTE:** Going to change it so World Surveys using world_ids and the record is shared between commanders.