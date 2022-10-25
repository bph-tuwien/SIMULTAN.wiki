# > This page is a work in progress <

### Content

# Entities

## SimTaxonomy

`SimTaxonomy` is a complex entity.

* 0 (`ENTITY_START`, type=string)\
  Value: `SECTION`
* 2 (`ENTITY_NAME`, type=string)\
  Value: `TAXONOMY_SECTION`
* 0 (`ENTITY_START`, type=string)\
  Value: `TAXONOMY`
* 899 (`ENTITY_GLOBAL_ID`, type=GUID)\
  see [SimId](FORMAT_dxf#simid)
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
* 22004 (`TAXONOMY_KEY`, type=string)\
  Value: Key of the taxonomy
* 2 (`ENTITIY_NAME`, type=string)\
  Value: Name of the taxonomy
* 22002 (`TAXONOMY_DESCRIPTION`, type=string)\
  Value: Description of the taxonomy, can be empty
* 22005 (`TAXONOMY_IS_READONLY`, type=bool)\
  Value: If the taxonomy is readonly, used for default taxonomies
* 22001 (`TAXONOMY_ENTRIES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of contained taxonomy entries. _Remarks_: Contains all taxonomy entries stored in `SimTaxonomy.Entries`.
  * [SimTaxonomyEntry](#simtaxonomyentry)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`
* 0 (`ENTITY_START`, type=string)\
  Value: `ENDSEC`

## SimTaxonomyEntry