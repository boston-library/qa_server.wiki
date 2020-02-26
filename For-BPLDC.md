# BPLDC-related functionality

## Authorities
The endpoints below return information about authorities, including name, base URL, and code.

path | returns
-------|-----------
`/bpldc/authorities` | All supported authorities (`Curator::ControlledTerms::Authority`).
`/bpldc/authorities/subjects` | All supported subject authorities.
`/bpldc/authorities/genres` | All supported genre authorities.
`/bpldc/authorities/names` | All supported name authorities.
`/bpldc/authorities/geographics` | All supported geographic authorities.

## Nomenclature controlled values
Several of the fields in BPLDC MODS records (`<resourceType>`, `<genre type="basic">`, etc.) require a value drawn from a controlled list of values. The endpoints below provide all possible values for each field, including label, id from the source authority, and authority code.

By re-creating these in this app, we have a local (faster!) source for the data that has been standardized for straightforward consumption by BPLDC applications.

path | returns
-------|-----------
`/bpldc/resource_types` | All supported values for `Curator::ControlledTerms::ResourceType`; from [Resource Types Scheme](http://id.loc.gov/vocabulary/resourceTypes).
`/bpldc/basic_genres` | All supported values for `Curator::ControlledTerms::Genre` (where `basic: true`); from [Thesaurus for Graphic Materials](http://id.loc.gov/vocabulary/graphicMaterials), and [Genre/Form Terms](http://id.loc.gov/authorities/genreForms).
`/bpldc/roles` | All supported values for `Curator::ControlledTerms::Role`; from [MARC Relators Scheme](http://id.loc.gov/vocabulary/relators).
`/bpldc/languages` | All supported values for `Curator::ControlledTerms::Language`; drawn from [ISO639-2 Languages](http://id.loc.gov/vocabulary/iso639-2).
`/bpldc/licenses` | All supported values for `Curator::ControlledTerms::License`; mix of local and [Creative Commons](https://creativecommons.org/licenses/).

## Geomash API
The endpoints below return data supplied by [Geomash](https://github.com/samvera-labs/geomash/), a geographic parsing library. Rather than requiring this gem in multiple projects, we can use this API to supply structured geographic data to BPLDC applications on-demand without the need for maintaining an additional dependency.

path | returns
-------|-----------
`/geomash/tgn/:id` | Comprehensive data for [TGN](http://vocab.getty.edu/tgn) vocabulary terms, including preferred label, coordinates, and parent hierarchy.
`/geomash/geonames/:id` | Comprehensive data for [GeoNames](https://www.geonames.org/) vocabulary terms, including preferred label, coordinates, bounding box, and parent hierarchy.
`/geomash/parse?term=:term` | Parses strings passed in the `term` param and returns structured geographic data, including TGN and GeoNames ids.
`/geomash/state_town_lookup?state_key=MA&term=:term` | When a valid Massachusetts city name (`term`) is passed, returns the corresponding TGN id.

## Get label for id
QA Server provides a central endpoint for most vocabularies used by BPLDC to retrieve the label for a term if the  id from the source authority is passed. In some cases, these can either be retrieved from the [LD4L-Labs cache] or directly from the vocabulary host itself.

(_Further testing needed on which source is faster._)

authority | URL pattern
-------|-----------
lcsh (direct) | `/authorities/show/linked_data/loc/subjects/:id`
lcsh (LD4L cache) | `"/authorities/fetch/linked_data/locsubjects_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2Fsubjects%2F#{:id}"`
naf (direct) | `/authorities/show/linked_data/loc/names/:id`
naf (LD4L cache) | `"/authorities/fetch/linked_data/locnames_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2Fnames%2F#{:id}"`
lcgft (direct) | `/authorities/show/linked_data/loc/genre/:id`
lcgft (LD4L cache) | `"/authorities/fetch/linked_data/locgenres_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2FgenreForms%2F#{:id}"`