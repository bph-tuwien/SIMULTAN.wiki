# Info

metadxf files store metadata about a project. The file consists of two sections:

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section)
* Meta Data Section (`METADATA`)\
  Contains a single HierarchicProjectMetaData, see [Entities](#entities)

# Entities

## HierarchicProjectMetaData

* 0 (`ENTITY_START`, type=string)\
  Value: `PROJECT_METADATA`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Projects.HierarchicProjectMetaData`
* 200001 (`PROJECT_ID`, type=guid)\
  Value: The global Id of the project
* 200004 (`NR_OF_CHILD_PROJECTS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Always `0`. Items are undefined, but reserved for future versions