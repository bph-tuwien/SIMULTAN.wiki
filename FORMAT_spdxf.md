### Content

- [Entities](#entities)
  - [Siteplanner](#siteplanner)
  - [ColorMaps](#colormaps)
    - [MultiThresholdColorMap](#multithresholdcolormap)
    - [MultiLinearGradientColorMap](#multilineargradientcolormap)
  - [Prefilters](#prefilters)
    - [TimelinePrefilter](#timelineprefilter)
    - [MaximumPrefilter](#maximumprefilter)
    - [MinimumPrefilter](#minimumprefilter)
    - [AveragePrefilter](#averageprefilter)
- [Enumerations](#enumerations)
  - [ComponentIndexUsage](#componentindexusage)

# Entities

## Siteplanner

* 0 (`ENTITY_START`, type=string)\
  Value: `SECTION`
* 2 (`ENTITY_NAME`, type=string)\
  Value: `SITEPLANNER`
* 0 (`ENTITY_START`, type=string)\
  Value: `SITEPLANNER`
* 11001 (`GEOMAPS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Array count, see `Siteplanner.Maps`
  * 11021 (`GEOMAP_PROJECT_ID`, type=GUID)\
    Value: Project ID of the `SitePlannerMap.GeoMapRes`
  * 11022 (`GEOMAP_RESOURCE_ID`, type=long)\
    Value: Resource ID of the `SitePlannerMap.GeoMapRes`
  * 11008 (`ELEVATION_PROVIDER_TYPE`, tpye=Type)\
    see `SitePlannerMap.ElevationProvider.GetType()`, can be empty
  * 11009 (`GRID_CELL_SIZE`, type=int32)\
    see `SitePlannerMap.GridCellSize`
* 11003 (`BUILDINGS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Array count, see `Siteplanner.Buildings`
  * 11007 (`BUILDING_ID`, type=int64)\
    see `SitePlannerBuilding.ID`
  * 11021 (`BUILDING_GEOMETRYMODEL_PROJECT_ID`, type=GUID)\
    Value: Project ID of the `SitePlannerBuilding.GeometryModelRes`
  * 11022 (`BUILDING_GEOMETRYMODEL_RESOURCE_ID`, type=long)\
    Value: Resource ID of the `SitePlannerBuilding.GeometryModelRes`
  * 11006 (`BUILDING_CUSTOM_COLOR`, type=Windows.Media.Color)\
    [Color](FORMAT_dxf.md/#a-name"color"colora), see `SitePlannerBuilding.CustomColor`\
    _Pre version 12:_ Formatted with RGB values separated by a whitespace like `R G B`
* 11016 (`VALUE_MAPPING_ASSOCIATIONS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Array count, see `Siteplanner.ValueMappings`
  * 11031 (`VALUE_MAPPING_GLOBAL_ID`, type=GUID)\
  Value: Global Id of the ValueMapping
  * 11032 (`VALUE_MAPPING_LOCAL_ID`, type=long)\
  Value: Global Id of the ValueMapping
* 11019 (`VALUE_MAPPING_ACTIVE_ASSOCIATION_INDEX`, type=int32)\[optional\]\
  Value: `Siteplanner.ActiveValueMapping`, an index into the `VALUE_MAPPING_ASSOCIATIONS` array
* 0 (`ENTITY_START`, type=string)\
  Value: `ENDSEC`

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
Before Vesion 13 the `VALUE_MAPPING_ASSOCIATIONS` contained the full data for the value mappings.
  </summary>

Before Vesion 13 the VALUE_MAPPING_ASSOCIATIONS contained the full data for the value mappings. Starting from 13, value mappings (`SimValueMapping`) are global SimObjects and only their Id is referenced.

The old definition was:

* 11016 (`VALUE_MAPPING_ASSOCIATIONS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Array count, see `Siteplanner.ValueMap.ParametersAssociations`
  * 11018 (`VALUE_MAPPING_NAME`, type=string)\
    see `ValueMappingAssociation.Name`
  * 11020 (`VALUE_MAPPING_VALUE_TABLE_GLOBALID`, type=Guid)\
    see `ValueMappingAssociation.Parameters.ValueTable.GlobalId`
  * 11015 (`VALUE_MAPPING_VALUE_TABLE_LOCALID`, type=long)\
    see `ValueMappingAssociation.Parameters.ValueTable.LocalId`
  * 11010 (`VALUE_MAPPING_INDEX_USAGE`, type=int32/enum)\
    see `ValueMappingAssociation.Parameters.ComponentIndexUsage`
  * 11025 (`VALUE_MAPPING_COLOR_MAP`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence)) \
    Value: Color Map count, **currently always 1**, Can be one of different complex entities representing `Data.Siteplanner.IValueToColorMap`
    * [MultiThresholdColorMap](#multithresholdcolormap)
    * [MultiLinearGradientColorMap](#multilineargradientcolormap)
  * 11026 (`VALUE_MAPPING_PREFILTER`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence)) \
    Value: Prefilter count, **currently always 1**, Can be one of different complex entities representing `Data.Siteplanner.IValuePrefilter`
    * [TimelinePrefilter](#timelineprefilter)
    * [MaximumPrefilter](#maximumprefilter)
    * [MinimumPrefilter](#minimumprefilter)
    * [AveragePrefilter](#averageprefilter)

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
Before Vesion 12 the GeoMaps contained the map resource (11002 'GEOMAP_PATH') in a single entry.
  </summary>
Before Vesion 12 the GeoMaps contained the map resource (11002 'GEOMAP_PATH') in a single entry as it's GlobalId separated with the Resource index.

Single GeoMap entry:

```
11002
a5ef2c5d-9519-4335-9ac2-4beb0a597326 12
11008

11009
100
```
</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
Before Vesion 12 the SiteplannerBuildings and ValueMappingAssociations contained and index into their respective arrays which is no longer needed in version 12.
  </summary>
Before Vesion 12 the SiteplannerBuildings and ValueMappingAssociations contained and index into their respective arrays which is no longer needed in version 12.

Their Ids were (11004 `BUILDING_INDEX`) and (11017 `VALUE_MAPPING_ASSOCIATION_INDEX`)

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
Before Vesion 12 the SiteplannerBuildings contained the building geometry resource (11005 'BUILDING_GEOMETRYMODEL_PATH') in a single entry.
  </summary>
Before Vesion 12 the SiteplannerBuildings contained the building geometry resource (11005 'BUILDING_GEOMETRYMODEL_PATH') in a single entry as it's GlobalId separated with the Resource index.

Single Building entry:

```
11007
2
11005
a5ef2c5d-9519-4335-9ac2-4beb0a597326 5
11006
0 128 255
```
</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
Before Vesion 12 ValueToColorMapParameters and ValuePrefilterParameters all had their own serialization into a single line depending on their actual type, this is now split up into entities.
  </summary>
Before Vesion 12 ValueToColorMapParameters and ValuePrefilterParameters all had their own serialization into a single line depending on their actual type, this is now split up into entities.

ValueToColorMapParameters were separated into a type (11011 `VALUE_MAPPING_COLOR_MAP_TYPE`) and a single line serialization (11012 `VALUE_MAPPING_COLOR_MAP_PARAMS`).

ValuePrefilterParameters were separated into a type (11013 `VALUE_MAPPING_PREFILTER_TYPE`) and a single line serialization (11014 `VALUE_MAPPING_PREFILTER_PARAMS`).

MultiThresholdColorMap and TimelinePrefilter:

```
11017
0
11018
Test1
11020
a5ef2c5d-9519-4335-9ac2-4beb0a597326
11015
2151483658
11010
Column
11011
SIMULTAN.Data.SitePlanner.MultiThresholdColorMap
11012
0|#FF3FFF00;3.5|#FFFFFFFF;100|#12345678
11013
SIMULTAN.Data.SitePlanner.TimelinePrefilter
11014
1
```

MultiLinearGradientColorMap and MinimumPrefilter:

```
11017
1
11018
Test2
11020
a5ef2c5d-9519-4335-9ac2-4beb0a597326
11015
2151483658
11010
Row
11011
SIMULTAN.Data.SitePlanner.MultiLinearGradientColorMap
11012
0|#FF3FFF00;33|#FFFFFFFF;100|#FFFFFFFF
11013
SIMULTAN.Data.SitePlanner.MinimumPrefilter
11014

```

MaximumPrefilter:

```
11013
SIMULTAN.Data.SitePlanner.MaximumPrefilter
11014

```

AveragePrefilter:

```
11013
SIMULTAN.Data.SitePlanner.AveragePrefilter
11014

```
</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Siteplanner - Empty
  </summary>

```
0
SECTION
2
VERSION_SECTION
0
FILE_VERSION
10
12
0
ENDSEC
0
SECTION
2
SITEPLANNER
0
SITEPLANNER
11001
0
11003
0
11016
0
0
ENDSEC
0
EOF
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Siteplanner - With GeoMaps
  </summary>

```
0
SECTION
2
VERSION_SECTION
0
FILE_VERSION
10
12
0
ENDSEC
0
SECTION
2
SITEPLANNER
0
SITEPLANNER
11001
2
11021
00000000-0000-0000-0000-000000000000
11022
12
11008

11009
100
11021
a5ef2c5d-9519-4335-9ac2-4beb0a597327
11022
13
11008
S3ElevationProviderGtiff
11009
123
11003
0
11016
0
0
ENDSEC
0
EOF
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Siteplanner - With Buildings
  </summary>

```
0
SECTION
2
VERSION_SECTION
0
FILE_VERSION
10
12
0
ENDSEC
0
SECTION
2
SITEPLANNER
0
SITEPLANNER
11001
0
11003
2
11007
2
11023
00000000-0000-0000-0000-000000000000
11024
5
11006
#FF0080FF
11007
3
11023
a5ef2c5d-9519-4335-9ac2-4beb0a597327
11024
6
11006
#FF800020
11016
0
0
ENDSEC
0
EOF

```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Siteplanner - With Associations
  </summary>

```
0
SECTION
2
VERSION_SECTION
0
FILE_VERSION
10
12
0
ENDSEC
0
SECTION
2
SITEPLANNER
0
SITEPLANNER
11001
0
11003
0
11016
4
11018
Test1
11020
00000000-0000-0000-0000-000000000000
11015
2151483658
11010
1
11025
1
0
ENTSEQ
0
COLOR_MAP_MULTI_THRESHOLD
11027
3
11028
0.00000000
11029
#FF3FFF00
11028
3.50000000
11029
#FFFFFFFF
11028
100.00000000
11029
#12345678
0
SEQEND
0
SEQEND
0
ENTCTN
11026
1
0
ENTSEQ
0
PREFILTER_TIMELINE
11030
1
0
SEQEND
0
SEQEND
0
ENTCTN
11018
Test2
11020
a5ef2c5d-9519-4335-9ac2-4beb0a597327
11015
2151483659
11010
0
11025
1
0
ENTSEQ
0
COLOR_MAP_MULTI_LINEAR_GRADIENT
11027
3
11028
0.00000000
11029
#FF3FFF00
11028
33.00000000
11029
#FFFFFFFF
11028
100.00000000
11029
#FFFFFFFF
0
SEQEND
0
SEQEND
0
ENTCTN
11026
1
0
ENTSEQ
0
PREFILTER_MINIMUM
0
SEQEND
0
SEQEND
0
ENTCTN
11018
Test3
11020
a5ef2c5d-9519-4335-9ac2-4beb0a597327
11015
2151483659
11010
0
11025
1
0
ENTSEQ
0
COLOR_MAP_MULTI_LINEAR_GRADIENT
11027
3
11028
0.00000000
11029
#FF3FFF00
11028
33.00000000
11029
#FFFFFFFF
11028
100.00000000
11029
#FFFFFFFF
0
SEQEND
0
SEQEND
0
ENTCTN
11026
1
0
ENTSEQ
0
PREFILTER_MAXIMUM
0
SEQEND
0
SEQEND
0
ENTCTN
11018
Test4
11020
a5ef2c5d-9519-4335-9ac2-4beb0a597327
11015
2151483659
11010
0
11025
1
0
ENTSEQ
0
COLOR_MAP_MULTI_LINEAR_GRADIENT
11027
3
11028
0.00000000
11029
#FF3FFF00
11028
33.00000000
11029
#FFFFFFFF
11028
100.00000000
11029
#FFFFFFFF
0
SEQEND
0
SEQEND
0
ENTCTN
11026
1
0
ENTSEQ
0
PREFILTER_AVERAGE
0
SEQEND
0
SEQEND
0
ENTCTN
11019
1
0
ENDSEC
0
EOF
```

</details>

## ColorMaps

These are the [Entity Sequence](FORMAT_dxf#entity-sequence) representing different implementations of `Data.Siteplanner.IValueToColorMap`

### MultiThresholdColorMap

* 0 (`ENTITY_START`, type=string)\
  Value: `COLOR_MAP_MULTI_THRESHOLD`
* 11027 (`VALUE_MAPPING_COLOR_MAP_MARKER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Marker count, see `MarkerColorMapParameters.Markers`
  * 11028 (`VALUE_MAPPING_COLOR_MAP_MARKER_VALUE`, type=double)\
    Value: Value of the Marker
  * 11029 (`VALUE_MAPPING_COLOR_MAP_MARKER_Color`, type=Color)\
    Value: [Color](FORMAT_dxf.md/#a-name"color"colora) of the Marker 
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### MultiLinearGradientColorMap

* 0 (`ENTITY_START`, type=string)\
  Value: `COLOR_MAP_MULTI_LINEAR_GRADIENT`
* 11027 (`VALUE_MAPPING_COLOR_MAP_MARKER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Marker count, see `MarkerColorMapParameters.Markers`
  * 11028 (`VALUE_MAPPING_COLOR_MAP_MARKER_VALUE`, type=double)\
    Value: Value of the Marker
  * 11029 (`VALUE_MAPPING_COLOR_MAP_MARKER_Color`, type=Color)\
    Value: [Color](FORMAT_dxf.md/#a-name"color"colora) of the Marker 
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## Prefilters

These are the complex entities representing different implementations of `Data.Siteplanner.IValuePrefilter`

### TimelinePrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_TIMELINE`
* 11030 (`VALUE_MAPPING_PREFILTER_TIMELINE_CURRENT`, type=int32)\
  Value: Current Value of the TimelineParameter, see `TimelinePrefilterParameters.Current`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### MaximumPrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_MAXIMUM`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### MinimumPrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_MINIMUM`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### AveragePrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_AVERAGE`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

# Enumerations

## ComponentIndexUsage

* 0: `ComponentIndexUsage.Row`
* 1: `ComponentIndexUsage.Column`

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
Before Vesion 12 different values were used
  </summary>
Before Version 12, the following values were used

* Row: `ComponentIndexUsage.Row`
* Column: `ComponentIndexUsage.Column`

</details>
