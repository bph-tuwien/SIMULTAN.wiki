**Content**

- [Info](#info)
- [Entities](#entities)
  - [MultiLink](#multilink)

# Info

simlinks files store MultiLinks. The file consists of two sections:

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section)
* MultiLinks Section (`MULTI_LINKS`)\
  Contains the MultiLinks, see [Entities](#entities)

# Entities

## MultiLink

* 0 (`ENTITY_START`, type=string)\
  Value: `MULTI_LINK`
* 901 (`NUMBER_OF`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of Representations
  * 10 (`COORDS_X`, type=int32)\
  Value: Key of the representation
  * 20 (`COORD_Y`, type=string)\
  Value: Value of the representation