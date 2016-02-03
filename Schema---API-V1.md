## API Version 1

### What was the objective?

Facilitate bare bones prospecting with basic Jumponium hunters as the most obvious user. Designed for use with EDDiscovery as the client initially.

### api v1 GET schema

### Data

#### World Surveys

ed-materializer-env.elasticbeanstalk.com/api/v1/world_surveys/

Combines world data and materials surveying. Uniqueness is based on System + World + Commander

ed-materializer-env.elasticbeanstalk.com/api/v1/star_surveys/

Combines world data and materials surveying. Uniqueness is based on System + Star

### Data Import

Data is harvested regullary from the Distant Worlds "monster" prospecting spreadsheet:
docs.google.com/spreadsheets/d/1LgMaX9n6Yp8DQKq-u-eF1HH2xQ-_aUgSfSJna6mTuLs/edit#gid=0

It takes data from Systems, Surveys, Logs and Worlds

### Shortcomings

* Very basic first implementation. Doesn't cater well to people wanting to move from the spreadsheet to a proper system. 
* Dependency on Commander only makes sense for materials
* Need to make it easier to add users so other people can post data if they want to. Currently only EDDiscovery has been given that access.

### Next Phase

V2 will have more tables and include most of the important parts from the spreadsheet that are not covered by EDDB/EDSM.
