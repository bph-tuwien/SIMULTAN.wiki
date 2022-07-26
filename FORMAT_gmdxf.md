### Content

- [Entities](#Entities)
  - [GeoMap](#GeoMap)

# Entities

## GeoMap

* 0 (`ENTITY_START`, type=string)\
  Value: `SECTION`
* 2 (`ENTITY_NAME`, type=string)\
  Value: `GEOMAPS`
* 0 (`ENTITY_START`, type=string)\
  Value: `GEOMAP`
* 10001 (`MAP_PATH`, type=ResourceReference)\
  see `GeoMap.MapImageRes`, can be empty
* 10002 (`GEOREFS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Array count, see `GeoMap.GeoReferences`
  * 10003 (`IMAGEPOS_X`, type=double)\
    see `ImageGeoReference.ImagePosition.X`
  * 10004 (`IMAGEPOS_Y`, type=double)\
    see `ImageGeoReference.ImagePosition.Y`
  * 10005 (`LONGITUDE`, type=double)\
    see `ImageGeoReference.ReferencePoint.X`
  * 10006 (`LATITUDE`, type=double)\
    see `ImageGeoReference.ReferencePoint.Y`
  * 10007 (`HEIGHT`, type=double)\
    see `ImageGeoReference.ReferencePoint.Z`
* 0 (`ENTITY_START`, type=string)\
  Value: `ENDSEC`