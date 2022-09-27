- [Entities](#entities)
  - [SimValueMapping](#simvaluemapping)
  - [ColorMaps](#colormaps)
    - [SimThresholdColorMap](#simthresholdcolormap)
    - [SimLinearGradientColorMap](#simlineargradientcolormap)
  - [Prefilters](#prefilters)
    - [SimDefaultPrefilter](#simdefaultprefilter)
    - [SimMaximumPrefilter](#simmaximumprefilter)
    - [SimMinimumPrefilter](#simminimumprefilter)
    - [SimAveragePrefilter](#simaverageprefilter)
- [Enumerations](#enumerations)
  - [ComponentIndexUsage](#componentindexusage)

# Entities

## SimValueMapping

* 0 (`ENTITY_START`, type=string)\
  Value: `VALUEMAPPING`
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
* 11018 (`VALUE_MAPPING_NAME`, type=string)\
  see `SimValueMapping.Name`
* 11020 (`VALUE_MAPPING_TABLE_GLOBALID`, type=Guid)\
  see `ValueMappingAssociation.Parameters.ValueTable.GlobalId`
* 11015 (`VALUE_MAPPING_TABLE_LOCALID`, type=long)\
  see `ValueMappingAssociation.Parameters.ValueTable.LocalId`
* 11010 (`VALUE_MAPPING_INDEX_USAGE`, type=int32/enum)\
    see `ValueMappingAssociation.Parameters.ComponentIndexUsage`
* 11025 (`VALUE_MAPPING_COLOR_MAP`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence)) \
  Value: Color Map count, **currently always 1**, Can be one of different complex entities representing `Data.Siteplanner.IValueToColorMap`
  * [MultiThresholdColorMap](#simthresholdcolormap)
  * [MultiLinearGradientColorMap](#simlineargradientcolormap)
* 11026 (`VALUE_MAPPING_PREFILTER`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence)) \
  Value: Prefilter count, **currently always 1**, Can be one of different complex entities representing `Data.Siteplanner.IValuePrefilter`
  * [SimDefaultPrefilter](#simdefaultprefilter)
  * [MaximumPrefilter](#simmaximumprefilter)
  * [MinimumPrefilter](#simminimumprefilter)
  * [AveragePrefilter](#simaverageprefilter)

## ColorMaps

These are the [Entity Sequence](FORMAT_dxf#entity-sequence) representing different implementations of `SIMULTAN.Data.ValueMappings.SimColorMap`

### SimThresholdColorMap

* 0 (`ENTITY_START`, type=string)\
  Value: `COLOR_MAP_MULTI_THRESHOLD`
* 11027 (`VALUE_MAPPING_COLOR_MAP_MARKER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Marker count, see `MarkerColorMapParameters.Markers`
  * 11028 (`VALUE_MAPPING_COLOR_MAP_MARKER_VALUE`, type=double)\
    Value: Value of the Marker
  * 11029 (`VALUE_MAPPING_COLOR_MAP_MARKER_Color`, type=Color)\
    Value: [Color](FORMAT_dxf#color) of the Marker 
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### SimLinearGradientColorMap

* 0 (`ENTITY_START`, type=string)\
  Value: `COLOR_MAP_MULTI_LINEAR_GRADIENT`
* 11027 (`VALUE_MAPPING_COLOR_MAP_MARKER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Marker count, see `MarkerColorMapParameters.Markers`
  * 11028 (`VALUE_MAPPING_COLOR_MAP_MARKER_VALUE`, type=double)\
    Value: Value of the Marker
  * 11029 (`VALUE_MAPPING_COLOR_MAP_MARKER_Color`, type=Color)\
    Value: [Color](FORMAT_dxf#color) of the Marker 
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## Prefilters

These are the complex entities representing different implementations of `Data.Siteplanner.IValuePrefilter`

### SimDefaultPrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_DEFAULT`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### SimMaximumPrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_MAXIMUM`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### SimMinimumPrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_MINIMUM`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### SimAveragePrefilter

* 0 (`ENTITY_START`, type=string)\
  Value: `PREFILTER_AVERAGE`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

# Enumerations

## ComponentIndexUsage

* 0: `ComponentIndexUsage.Row`
* 1: `ComponentIndexUsage.Column`