# Get label for vocabulary id
QA Server provides a central endpoint for most vocabularies used by BPLDC to retrieve the label for a term if the  id from the source authority is passed. In some cases, these can either be retrieved from the [LD4L-Labs cache](http://services.ld4l.org/ld4l_services/index.jsp) or directly from the vocabulary host itself.

(_Further testing needed on which source is faster._)

### AAT
source | URL pattern
-------|-----------
direct | n/a
LD4L cache | `"/authorities/fetch/linked_data/getty_aat_ld4l_cache?uri=http%3A%2F%2Fvocab%2Egetty%2Eedu%2Faat%2F#{:id}"`

### GeoNames
source | URL pattern
-------|-----------
direct | `"authorities/fetch/linked_data/geonames_direct?uri=https%3A%2F%2Fsws%2Egeonames%2Eorg%2F#{:id}%2F"`
LD4L cache | `"/authorities/fetch/linked_data/geonames_ld4l_cache?uri=http%3A%2F%2Fsws%2Egeonames%2Eorg%2F#{:id}%2F"`

### ISO639-2
source | URL pattern
-------|-----------
direct | n/a (these are pre-populated in BPLDC apps using the [BPLDC Nomenclature API])

### LCGFT
source | URL pattern
-------|-----------
direct | `/authorities/show/linked_data/loc/genre/:id`
LD4L cache | `"/authorities/fetch/linked_data/locgenres_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2FgenreForms%2F#{:id}"`

### LCSH

source | URL pattern
-------|-----------
direct | `/authorities/show/linked_data/loc/subjects/:id`
LD4L cache | `"/authorities/fetch/linked_data/locsubjects_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2Fsubjects%2F#{:id}"`

### NAF
source | URL pattern
-------|-----------
direct | `/authorities/show/linked_data/loc/names/:id`
LD4L cache | `"/authorities/fetch/linked_data/locnames_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2Fnames%2F#{:id}"`

### Relators
source | URL pattern
-------|-----------
direct | n/a (these are pre-populated in BPLDC apps using the [BPLDC Nomenclature API])

### ResourceTypes
source | URL pattern
-------|-----------
direct | n/a (these are pre-populated in BPLDC apps using the [BPLDC Nomenclature API])

### TGN
source | URL pattern
-------|-----------
direct | use [Geomash TGN API]
LD4L cache | `"/authorities/fetch/linked_data/getty_tgn_ld4l_cache?uri=http%3A%2F%2Fvocab%2Egetty%2Eedu%2Ftgn%2F#{:id}"`

### ULAN
source | URL pattern
-------|-----------
direct | n/a
LD4L cache | `"/authorities/fetch/linked_data/getty_ulan_ld4l_cache?uri=http%3A%2F%2Fvocab%2Egetty%2Eedu%2Fulan%2F#{:id}"`