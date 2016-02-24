http://ed-materializer-env.elasticbeanstalk.com/api/v2/stars/

Currently stars are imported from the "Monster" Distant Worlds spreadsheet using an assumption that the primary star is "" for single star systems or "A" for multi-star systems.

Only one record is kept per star, the record is shared by commanders. The last commander to update is the "updater" field. If it's imported from the monster spread sheet it'll be "DW Spreadsheet"

## Notes

* Renamed `star_type` to `spectral_class` 
* Renamed `subclass` to `spectral_subclass`
* Adding spectral_subclass, chz_min_au and chz_max_au because the monster sheet has it. The CHZ fields are read only because they're calculated.