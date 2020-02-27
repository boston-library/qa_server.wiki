# Geomash API
The endpoints below return data supplied by [Geomash](https://github.com/samvera-labs/geomash/), a geographic parsing library. Rather than requiring this gem in multiple projects, we can use this API to supply structured geographic data to BPLDC applications on-demand without the need to maintain an additional dependency.

path | returns
-------|-----------
`/geomash/tgn/:id` | Comprehensive data for [TGN](http://vocab.getty.edu/tgn) vocabulary terms, including preferred label, coordinates, and parent hierarchy.
`/geomash/geonames/:id` | Comprehensive data for [GeoNames](https://www.geonames.org/) vocabulary terms, including preferred label, coordinates, bounding box, and parent hierarchy.
`/geomash/parse?term=:term` | Parses strings passed in the `term` param and returns structured geographic data, including TGN and GeoNames ids.
`/geomash/state_town_lookup?state_key=MA&term=:term` | When a valid Massachusetts city name (`term`) is passed, returns the corresponding TGN id.