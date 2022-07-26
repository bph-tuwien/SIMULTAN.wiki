**Content**

- [Entities](#entities)
  - [AssetManager](#assetmanager)
  - [ResourceEntry](#resourceentry)
    - [ResourceDirectoryEntry](#resourcedirectoryentry)
    - [ContainedResourceFileEntry](#containedresourcefileentry)
    - [LinkedResourceFileEntry](#linkedresourcefileentry)
  - [Asset](#asset)
    - [DocumentAsset](#documentasset)
    - [Geometric Asset](#geometric-asset)

# Entities

## AssetManager

The AssetManager is a  [Complex Entities](Format_dxf#complex-entity).

* 0 (`ENTITY_START`, type=string)\
  Value: `ASSET_MANAGER`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Assets.AssetManager`
* 7101 (`APATH_COLLECTION`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [ResourceEntry](#resourceentry)
* 7111 (`ASSET_COLLECTION`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [Asset](#asset)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## ResourceEntry

All ResourceEntries are [Complex Entities](Format_dxf#complex-entity).

### ResourceDirectoryEntry

* 0 (`ENTITY_START`, type=string)\
  Value: `RESOURCE_DIRECTORY`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Assets.ResourceDirectoryEntry`
* 7201 (`RESOURCE_USER`, type=uint32/enum)\
  See [SimUserRole](FORMAT_codxf_enum#simuserrole)
* 7202 (`RESOURCE_KEY`, type=int32)\
  See `ResourceEntry.Key`
* 7204 (`RESOURCE_RELATIVE_PATH`, type=string)\
  See `ResourceEntry.CurrentRelativePath`
* 7212 (`RESOURCE_VISIBILITY`, type=uint32/enum)\
  See [SimComponentVisibility](FORMAT_codxf_enum#simcomponentvisibility)
* 7207 (`RESOURCE_CHILDREN`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [ResourceEntry](#resourceentry)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### ContainedResourceFileEntry

* 0 (`ENTITY_START`, type=string)\
  Value: `RESOURCE_CONTAINED_FILE`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Assets.ContainedResourceFileEntry`
* 7201 (`RESOURCE_USER`, type=uint32/enum)\
  See [SimUserRole](FORMAT_codxf_enum#simuserrole)
* 7202 (`RESOURCE_KEY`, type=int32)\
  See `ResourceEntry.Key`
* 7204 (`RESOURCE_RELATIVE_PATH`, type=string)\
  See `ResourceEntry.CurrentRelativePath`
* 7212 (`RESOURCE_VISIBILITY`, type=uint32/enum)\
  See [SimComponentVisibility](FORMAT_codxf_enum#simcomponentvisibility)

### LinkedResourceFileEntry

* 0 (`ENTITY_START`, type=string)\
  Value: `RESOURCE_LINKED_FILE`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Assets.LinkedResourceFileEntry`
* 7201 (`RESOURCE_USER`, type=uint32/enum)\
  See [SimUserRole](FORMAT_codxf_enum#simuserrole)
* 7202 (`RESOURCE_KEY`, type=int32)\
  See `ResourceEntry.Key`
* 7204 (`RESOURCE_RELATIVE_PATH`, type=string)\
  See `ResourceEntry.CurrentRelativePath`
* 7212 (`RESOURCE_VISIBILITY`, type=uint32/enum)\
  See [SimComponentVisibility](FORMAT_codxf_enum#simcomponentvisibility)

## Asset

### DocumentAsset

* 0 (`ENTITY_START`, type=string)\
  Value: `ASSET_DOCUMENT`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Assets.DocumentAsset`
* 7001 (`RESOURCE_KEY`, type=int32)\
  Value: Key of the referenced resource
* 7002 (`CONTENT`, type=string)\
  See `Asset.ContainedObjectId`
* 7003 (`REFERENCE_COL`, type=[int32/array](FORMAT_dxf#arrays))\
  Number of Components referencing this asset
  * 7004 (`REFERENCE_LOCALID`, type=int64)\
    See [SimId](FORMAT_dxf#simid)
  * 7005 (`REFERENCE_GLOBALID`, type=guid)\
    See [SimId](FORMAT_dxf#simid)

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  The global id is only available starting from Version 12
  </summary>

  The global id (7005, `REFERENCE_GLOBALID`) is only available starting from Version 12
</details>

### Geometric Asset

* 0 (`ENTITY_START`, type=string)\
  Value: `ASSET_GEOMETRIC`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Assets.GeometricAsset`
* 7001 (`RESOURCE_KEY`, type=int32)\
  Value: Key of the referenced resource
* 7002 (`CONTENT`, type=string)\
  See `Asset.ContainedObjectId`
* 7003 (`REFERENCE_COL`, type=[int32/array](FORMAT_dxf#arrays))\
  Number of Components referencing this asset
  * 7004 (`REFERENCE_LOCALID`, type=int64)\
    See [SimId](FORMAT_dxf#simid)
  * 7005 (`REFERENCE_GLOBALID`, type=guid)\
    See [SimId](FORMAT_dxf#simid)

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  The global id is only available starting from Version 12
  </summary>

  The global id (7005, `REFERENCE_GLOBALID`) is only available starting from Version 12
</details>