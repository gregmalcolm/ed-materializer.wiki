http://ed-materializer-env.elasticbeanstalk.com/api/v2/stars/

Currently stars are imported from the "Monster" Distant Worlds spreadsheet using an assumption that the primary star is "" for single star systems or "A" for multi-star systems.

Only one record is kept per star, the record is shared by commanders. The last commander to update is the "updater" field. If it's imported from the monster spread sheet it'll be "DW Spreadsheet"

## Notes

* Querying is slightly different from v1. No longer enclosing queries in "q". so ?system=Sol would filter on Sol 
* Renamed `star_type` to `spectral_class` 
* Renamed `subclass` to `spectral_subclass`