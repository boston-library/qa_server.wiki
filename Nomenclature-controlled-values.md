Several of the fields in BPLDC MODS records (`<resourceType>`, `<genre type="basic">`, etc.) require a value drawn from a controlled list of values. The endpoints below provide all possible values for each field, including label, id from the source authority, and authority code.

By re-creating these in this app, we have a local (faster!) source for the data that has been standardized for easy consumption by BPLDC applications to seed a database table or constant.

path | returns
-------|-----------
`/bpldc/resource_types` | All supported values for `Curator::ControlledTerms::ResourceType`; from [Resource Types Scheme](http://id.loc.gov/vocabulary/resourceTypes).
`/bpldc/basic_genres` | All supported values for `Curator::ControlledTerms::Genre` (where `basic: true`); from [Thesaurus for Graphic Materials](http://id.loc.gov/vocabulary/graphicMaterials), and [Genre/Form Terms](http://id.loc.gov/authorities/genreForms).
`/bpldc/roles` | All supported values for `Curator::ControlledTerms::Role`; from [MARC Relators Scheme](http://id.loc.gov/vocabulary/relators).
`/bpldc/languages` | All supported values for `Curator::ControlledTerms::Language`; drawn from [ISO639-2 Languages](http://id.loc.gov/vocabulary/iso639-2).
`/bpldc/licenses` | All supported values for `Curator::ControlledTerms::License`; mix of local and [Creative Commons](https://creativecommons.org/licenses/).