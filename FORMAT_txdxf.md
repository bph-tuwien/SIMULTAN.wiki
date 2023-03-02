### Content

- [Info](#info)
- [Entities](#entities)
  - [SimTaxonomy](#simtaxonomy)
  - [SimTaxonomyEntry](#simtaxonomyentry)

# Info

File contains a `TAXONOMY_SECTION` containing multiple [SimTaxonomy](#simtaxonomy) entities.

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section)
* 0 (`ENTITY_START`, type=string)\
  Value: `SECTION`
* 2 (`ENTITY_NAME`, type=string)\
  Value: `TAXONOMY_SECTION`
* Multiple [SimTaxonomy](#simtaxonomy) entities
* 0 (`ENTITY_START`, type=string)\
  Value: `ENDSEC`
* EOF Section (`EOF`)

# Entities

## SimTaxonomy

`SimTaxonomy` is a complex entity.

* 0 (`ENTITY_START`, type=string)\
  Value: `TAXONOMY`
* 899 (`ENTITY_GLOBAL_ID`, type=GUID)\
  see [SimId](FORMAT_dxf#simid)\
  _Remarks_: Not included in taxonomy export
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)\
  _Remarks_: Not included in taxonomy export
* 22004 (`TAXONOMY_KEY`, type=string)\
  Value: Key of the taxonomy
* 2 (`ENTITIY_NAME`, type=string)\
  Value: Name of the taxonomy
* 22002 (`TAXONOMY_DESCRIPTION`, type=string)\
  Value: Description of the taxonomy, can be empty
* 22005 (`TAXONOMY_IS_READONLY`, type=bool, optional)\
  Value: If the taxonomy is readonly, used for default taxonomies
* 22006 (`TAXONOMY_IS_DELETABLE`, type=bool, optional)\
  Value: If the taxonomy is deletable, used for default taxonomies
* 22001 (`TAXONOMY_ENTRIES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of contained taxonomy entries. _Remarks_: Contains all taxonomy entries stored in `SimTaxonomy.Entries`.
  * [SimTaxonomyEntry](#simtaxonomyentry)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`

## SimTaxonomyEntry

`SimTaxonomyEntry` is a complex entity.

* 0 (`ENTITY_START`, type=string)\
  Value: `TAXONOMY_ENTRY`
* 22003 (`TAXONOMY_ENTRY_KEY`, type=string)\
  Value: key of the entry
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  Value: local id of the entry. See [SimId](FORMAT_dxf#simid) \
  _Remarks_: Not included in taxonomy export
* 2 (`ENTITY_NAME`, type=string)\
  Value: Name of the Taxonomy Entry
* 22002 (`TAXONOMY_DESCRIPTION`, type=string)\
  Value: Description of the Taxonomy Entry
* 22001 (`TAXONOMY_ENTRIES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of contained taxonomy entries. _Remarks_: Contains all taxonomy entries stored in `SimTaxonomy.Children`.
  * [SimTaxonomyEntry](#simtaxonomyentry)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`