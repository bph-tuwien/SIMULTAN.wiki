### Content

- [Info](#info)
- [Entities](#entities)
  - [GeometryRelationFileMapping](#geometryrelationfilemapping)

# Info

This file is used to export resource file Id to resource path mappings for the geometry with relations export, so that the linked file Ids can be propery restored on import.
File contains a `GEOMETRY_RELATION_FILE_MAPPING_SECTION` containing multiple [GeometryRelation](#geometryrelation) entities.

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section)
* 0 (`ENTITY_START`, type=string)\
  Value: `SECTION`
* 2 (`ENTITY_NAME`, type=string)\
  Value: `GEOMETRY_RELATION_FILE_MAPPING_SECTION`
* Single [GeometryRelationFileMapping](#geometryrelationfilemapping) entities
* 0 (`ENTITY_START`, type=string)\
  Value: `ENDSEC`
* EOF Section (`EOF`)

# Entities

## GeometryRelationFileMapping

* 0 (`ENTITY_START`, type=string)\
  Value: `GEOMETRY_RELATION_FILE_MAPPING`
* 23101 (`GEOMETRY_RELATION_FILE_MAPPINGS`, type=array)\
  Value: Array element count
  * 23102 (`GEOMETRY_RELATION_FILE_MAPPING_FILE_ID`, type=int32)\
    Value: Resource file Id of the geometry file
  * 23103 (`GEOMETRY_RELATION_FILE_MAPPING_MAPPING_PATH`, type=string)\
    Value: Relative resource file path the geometry file