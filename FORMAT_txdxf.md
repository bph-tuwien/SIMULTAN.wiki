### Content

- [Info](#info)
- [Entities](#entities)
  - [SimTaxonomy](#simtaxonomy)
  - [SimTaxonomyEntry](#simtaxonomyentry)
- [Structs](#structs)
  - [SimTaxonomyLocalizationEntry](#simtaxonomylocalizationentry)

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
* 22005 (`TAXONOMY_IS_READONLY`, type=bool, optional)\
  Value: If the taxonomy is readonly, used for default taxonomies
* 22006 (`TAXONOMY_IS_DELETABLE`, type=bool, optional)\
  Value: If the taxonomy is deletable, used for default taxonomies
* 22100 (`TAXONOMY_SUPPORTED_LANGUAGES`, type=[CultureInfo/array](FORMAT_dxf#arrays))\
  Value: Number of supported languages. Min version `23`.
  * 22101 (`STRING_VALUE`, type=[CultureInfo](FORMAT_dxf#cultureinfo))\
    Value: The culture of the language
* 22102 (`TAXONOMY_LOCALIZATIONS`, type=[SimTaxonomyLocalizationEntry/array](#simtaxonomylocalizationentry))\
  Value: Number of supported languages. Min version `23`.
  * See [SimTaxonomyLocalizationEntry](#simtaxonomylocalizationentry)
* 22001 (`TAXONOMY_ENTRIES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of contained taxonomy entries. _Remarks_: Contains all taxonomy entries stored in `SimTaxonomy.Entries`.
  * [SimTaxonomyEntry](#simtaxonomyentry)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before version 23 Taxonomies included the name and description directly. With 23 localization was introduced.
  </summary>
It included:

* 2 (`ENTITIY_NAME`, type=string)\
  Value: Name of the taxonomy
* 22002 (`TAXONOMY_DESCRIPTION`, type=string)\
  Value: Description of the taxonomy, can be empty
</details>

## SimTaxonomyEntry

`SimTaxonomyEntry` is a complex entity.

* 0 (`ENTITY_START`, type=string)\
  Value: `TAXONOMY_ENTRY`
* 22003 (`TAXONOMY_ENTRY_KEY`, type=string)\
  Value: key of the entry
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  Value: local id of the entry. See [SimId](FORMAT_dxf#simid) \
  _Remarks_: Not included in taxonomy export
* 22102 (`TAXONOMY_LOCALIZATIONS`, type=[SimTaxonomyLocalizationEntry/array](#simtaxonomylocalizationentry))\
  Value: Number of supported languages. Min version `23`.
  * See [SimTaxonomyLocalizationEntry](#simtaxonomylocalizationentry)
* 22001 (`TAXONOMY_ENTRIES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of contained taxonomy entries. _Remarks_: Contains all taxonomy entries stored in `SimTaxonomy.Children`.
  * [SimTaxonomyEntry](#simtaxonomyentry)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before version 23 Taxonomy Entries included the name and description directly. With 23 localization was introduced.
  </summary>
It included:

* 2 (`ENTITIY_NAME`, type=string)\
  Value: Name of the taxonomy
* 22002 (`TAXONOMY_DESCRIPTION`, type=string)\
  Value: Description of the taxonomy, can be empty
</details>

# Structs

## SimTaxonomyLocalizationEntry

Entry for a SimTaxonomyLocalization used by taxonomies and entries.

* 22103 (`TAXONOMY_LOCALIZATION_CULTURE`, type=[CultureInfo](FORMAT_dxf#cultureinfo))\
  Value: Country code as string. See [CultureInfo](FORMAT_dxf#cultureinfo).
* 22104 (`TAXONOMY_LOCALIZATION_NAME`, type=string)\
  Value: The localized name.
* 22105 (`TAXONOMY_LOCALIZATION_DESCRIPTION`, type=string)\
  Value: The localized description.