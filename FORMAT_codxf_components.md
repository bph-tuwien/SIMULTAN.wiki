**Content**

- [Entities](#entities)
  - [SimComponent](#simcomponent)
  - [SimDoubleParameter (Previously: SimParameter)](#simdoubleparameter-previously-simparameter)
  - [SimIntegerParameter](#simintegerparameter)
  - [SimBoolParameter](#simboolparameter)
  - [SimStringParameter](#simstringparameter)
  - [SimEnumParameter](#simenumparameter)
  - [MultiValuePointer](#multivaluepointer)
  - [SimComponentReference](#simcomponentreference)
  - [SimCalculation](#simcalculation)
  - [CalculatorMapping](#calculatormapping)
  - [SimChatItem](#simchatitem)
  - [SimComponentInstance](#simcomponentinstance)
  - [SimInstancePlacement](#siminstanceplacement)
    - [SimInstancePlacementNetwork](#siminstanceplacementnetwork)
    - [SimInstancePlacementSimNetwork](#siminstanceplacementsimnetwork)
    - [SimInstancePlacementGeometry](#siminstanceplacementgeometry)
  - [SimAccessProfileEntry](#simaccessprofileentry)
- [Special Types](#special-types)
  - [SimSlot](#simslot)

# Entities

## SimComponent

SimComponents are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `COMPONENT`
- 904 (`ENTITY_KEY`, type=SimSlot)\
  Value: The slot for child components. See [SimSlot](#simslot). _Remarks_: Only present for child components
- 100 (`CLASS_NAME`)\
  Value: `SIMULTAN.Data.Components.SimComponent`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1401 (`NAME`, type=string)\
  see `SimComponent.Name`
- 1402 (`DESCRIPTION`, type=[string/multiline](FORMAT_dxf#string-multiline))\
  see `SimComponent.Description`
- 1415 (`GENERATED_AUTOMATICALLY`, type=bool)\
  see `SimComponent.IsAutomaticallyGenerated`
- 1403 (`CATEGORY`, type=uint32/enum)\
  see `SimComponent.Category` and [SimCategory](FORMAT_codxf_enum#simcategory)
- 1431 (`ACCESS_STATE`, type=uint32/enum)\
  See [SimComponentValidity](FORMAT_codxf_enum#simcomponentvalidity)
- 1432 (`PROFILE`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimAccessProfileEntry](#simaccessprofileentry)
- 1406 (`MAIN_SLOT`, type=string)\
  see `SimComponent.CurrrentSlot` and [SimSlot](#simslot). _Remarks_: Contains only a slot base string.
- 1420 (`COLOR`, type=[color](FORMAT_dxf#color))\
  see `SimComponent.ComponentColor`
- 1407 (`CONTAINED_COMPONENTS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of contained components. _Remarks_: Contains all components stored in `SimComponent.Components` where the Target is not null.
  - [SimComponent](#simcomponent)
- 1408 (`CONTAINED_COMPONENT_SLOTS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of component placeholders.
  - 909 (`STRING_VALUE`, type=[SimSlot](#simslot))\
    Value: The slot of the placeholder
- 1409 (`REFERENCED_COMPONENTS`, type=[int32/array](FORMAT_dxf#arrays))
  - [SimComponentReference](#simcomponentreference)
- 1410 (`CONTAINED_PARAMETERS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of parameters. _Remarks_: Contains all parameters stored in `SimComponent.Parameters`.
  - [SimParameter](#simparameter)
- 1411 (`CONTAINED_CALCULATIONS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of calculations, see `SimComponent.Calculations`.
  - [SimCalculation](#simcalculation)
- 1422 (`SLOTS`, type=[long/array](FORMAT_dxf#arrays))
  - [SimTaxonomyEntry](#simtaxonomyentry)
    Values: The LocalIDs of the [SimTaxonomyEntry](#simtaxonomyentry)
- 1428 (`INSTANCE_TYPE`, type=uint32/enum)\
  Value: See [SimInstanceType](#siminstancetype)

* 1414 (`INSTANCES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimComponentInstance](#simcomponentinstance)
* 1416 (`CALCULATOR_MAPPINGS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [CalculatorMapping](#calculatormapping)
* 8101 (`CONVERSATION`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimChatItem](#simchatitem)
* 1419 (`VISIBILTY`, type=uint32/enum)\
  see [SimComponentVisibility](FORMAT_codxf_enum#simcomponentvisibility)

- 1421 (`SORTING_TYPE`, type=uint32/enum)\
  see [SimComponentContentSorting](FORMAT_codxf_enum#simcomponentcontentsorting)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
In version 25 the slot system for components were reworked. The following changes were made: 
  </summary>

- Before version 25, `1406 MAIN_SLOT` was called `1406 CURRENT_SLOT`
- `1406 MAIN_SLOT` has only value in child components, representing the SLOT of their parent container, the See [SimComponent](#simcomponent)
- `1422 SLOTS` were added, containing the slots of the componnet. [SimTaxonomyEntry](#simtaxonomyentry).

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 21, an additional entity sequence 1418 (MAPPINGS_TO_EXCEL_TOOLS) was included
  </summary>

Before Version 21, an additional entity sequence `1418 (MAPPINGS_TO_EXCEL_TOOLS)` was included after `1416 (CALCULATOR_MAPPINGS)`. The sequence had the following specification:

- 1418 (`MAPPINGS_TO_EXCEL_TOOLS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [ExcelComponentMapping](#excelcomponentmapping)

**ExcelComponentMapping**

- 0 (`ENTITY_START`, type=string)\
  Value: `EXCEL_MAPPING`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Excel.ExcelComponentMapping`
- 6201 (`MAP_PATH`, type=[int32/array](FORMAT_dxf#arrays))
  Value: Number of Pathes in the mapping
  - 910 (`X_VALUE`, type=int64)\
    Local Id, see [SimId](FORMAT_dxf#simid)
  - 920 (`Y_VALUE`, type=guid)\
    Global Id, see [SimId](FORMAT_dxf#simid)
- 6202 (`MAP_TOOL_NAME`, type=string)\
  Value: see `ExcelComponentMapping.ToolName`
- 6204 (`MAP_RULE_NAME`, type=string)\
  Value: see `ExcelComponentMapping.RuleName`
- 6205 (`MAP_RULE_INDEX`, type=int32)\
  Value: see `ExcelComponentMapping.RuleIndexInTool`

  <details>
    <summary>
    <img align=top src="./icons/version_hint.png" />
    The global id in the path is only available starting from Version 12
    </summary>

  The global id (920, `Y_VALUE`) in 6201 (`MAP_PATH`) is only available starting from Version 12

  </details>

  <details>
    <summary>
    <img align=top src="./icons/dxf_example.png" />
    ExcelComponentMapping
    </summary>

```
0
EXCEL_MAPPING
100
SIMULTAN.Excel.ExcelComponentMapping
6201
2
910
5566
920
00000000-0000-0000-0000-000000000000
910
9876
920
00000000-0000-0000-0000-000000000000
6202
ExcelTool
6204
ExcelRule
6205
1
```

  </details>

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 12, the Access Profile related codes Codes were wrapped inside an entity.
  </summary>

Before Version 12, the Access Profile related codes Codes were wrapped inside an entity starting with `0 (ENTITY_START), ACCESS_PROFILE`. No special end tag is supplied.

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 12, the Color was stored as an entity sequence
  </summary>

Before Version 12, the Color was stored as an entity sequence with entity `BYTE_COLOR` and keys `950, 960, 970, 980` for A, R, G, B

Example:

```
1420
1
0
ENTSEQ
0
BYTE_COLOR
950
255
960
3255
970
0
980
0
0
SEQEND
0
ENTCTN
```

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 11, the Slot contained the extension string
  </summary>

Before Version 11, the Slot (1406, `CURRENT_SLOT`) may also contained the slot extension in the format `[SlotBase]_0[Extension]`

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 11, some entity sequences store start and end even if empty
  </summary>

Before Version 11, 1418, `MAPPINGS_TO_EXCEL_TOOLS` and 8101, `CONVERSATION` stored entity sequence start and end even if empty.

Example:

```
1418
0
0
ENTSEQ
0
SEQEND
0
ENTCTN
```

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 11, the entity sequence of the access profile had no start tag
  </summary>

Before Version 11, the entity sequence 1432, `PROFILE` had no start tag (0, `SEQENT`)

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  In several version, (X - 11), the color and the sorting type were wrongly interleaved.
  </summary>

The entitiy sequence count of the color was before the sorting type while the sequence body was afterwards.

Example:

```
1420   // Color Count
1
1421   // Sorting
0
0      // Color sequence
ENTSEQ
0
BYTE_COLOR
950
255
960
3255
970
0
980
0
0
SEQEND
0
ENTCTN
```

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 11, the InstancePropagation has been stored
<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  In Version 0, an additional method for serializing MultiValuePointer exists.
  </summary>

Instead of Codes 1214-1219, the following codes were used:

- 1009 (`VALUE_FIELD_REF`, type=int64)\
  Value: Local id of the value field
- 1201 (`CELL_INDEX_X`, type=int)\
  Value: SimMultiValueBigTable: The row, SimMultiValueField3D: X-Axis position, SimMultiValueFunction: Index of the Graph
- 1202 (`CELL_INDEX_Y`, type=int)\
  Value: SimMultiValueBigTable: The column, SimMultiValueField3D: Y-Axis position, SimMultiValueFunction: always empty
- 1203 (`CELL_INDEX_Z`, type=int)\
  Value: SimMultiValueBigTable: always empty, SimMultiValueField3D: Z-Axis position, SimMultiValueFunction: always empty

</details>

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  Parameter without Value Pointer
  </summary>

```
0
PARAMETER
100
SIMULTAN.Data.Components.SimParameter
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
-12.30000000
1006
+∞
1007
45.67000000
1010
text value with spaces
1012
3
1013
1
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Parameter with Value Pointer
  </summary>

```
0
PARAMETER
100
SIMULTAN.Data.Components.SimParameter
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
-12.30000000
1006
+∞
1007
6.00000000
1010
text value with spaces
1012
3
1013
1
1219
00000000-0000-0000-0000-000000000000
1218
2255
1215
1.00000000
1216
2.00000000
1217
0.00000000
1214

```

</details>
<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  In Version 0, an additional method for serializing MultiValuePointer exists.
  </summary>

Instead of Codes 1214-1219, the following codes were used:

- 1009 (`VALUE_FIELD_REF`, type=int64)\
  Value: Local id of the value field
- 1201 (`CELL_INDEX_X`, type=int)\
  Value: SimMultiValueBigTable: The row, SimMultiValueField3D: X-Axis position, SimMultiValueFunction: Index of the Graph
- 1202 (`CELL_INDEX_Y`, type=int)\
  Value: SimMultiValueBigTable: The column, SimMultiValueField3D: Y-Axis position, SimMultiValueFunction: always empty
- 1203 (`CELL_INDEX_Z`, type=int)\
  Value: SimMultiValueBigTable: always empty, SimMultiValueField3D: Z-Axis position, SimMultiValueFunction: always empty

</details>

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  Parameter without Value Pointer
  </summary>

```
0
PARAMETER
100
SIMULTAN.Data.Components.SimParameter
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
-12.30000000
1006
+∞
1007
45.67000000
1010
text value with spaces
1012
3
1013
1
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Parameter with Value Pointer
  </summary>

```
0
PARAMETER
100
SIMULTAN.Data.Components.SimParameter
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
-12.30000000
1006
+∞
1007
6.00000000
1010
text value with spaces
1012
3
1013
1
1219
00000000-0000-0000-0000-000000000000
1218
2255
1215
1.00000000
1216
2.00000000
1217
0.00000000
1214

```

</details>	 as a parameter with name `▼`.
  </summary>
  
   Before Version 11, the InstancePropagation has been stored as a parameter with name `▼`. A value of 0 means that `SimComponentInstance.PropagateParameterChanges` should be set to False, all other values mean that the property should be set to 1. When reading old files, the propagation parameter should be deleted.

   </details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" /> 
  Before Version 7, all components contained a default instance which stored all instance type related data.
  </summary>
  
  Before Version 7, all components contained a default instance which stored all instance type related data.
  Code `1428 (INSTANCE_TYPE)` isn't present and the InstanceType needs to be taken from the first instance. If the first and only instance has the following characteristics, it should be removed in Version >= 7:
 -  IsRealized is False
 -   Placements contain only a single placement, one of 
     -   `SimInstancePlacementGeometry` where the GeometryId is MaxValue or
     -   `SimInstancePlacementNetwork` where LoadingNetworkElementId is -1

</details>

## SimDoubleParameter (Previously: SimParameter)

- 0 (`ENTITY_START`, type=string)\
  Value: `PARAMETER`
- 1034 (`PARAMTYPE`, type=int)\
  Value: 0 (Double - 0, Integer - 1, Bool - 2, String - 3, Enum - 4)
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimDoubleParameter`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1001 (`NAME`, type=string)\
  Value: See `SimDoubleParameter.Name`
- 1002 (`UNIT`, type=string)\
  Value: See `SimDoubleParameter.Unit`
- 1003 (`CATEGORY`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simcategory)
- 1004 (`PROPAGATION`, type=uint32/enum)\
  Value: See [SimInfoFlow](FORMAT_codxf_enum#siminfoflow)
- 1014 (`INSTANCE_PROPAGATION`, type=uint32/enum)\
  Value: See [SimParameterInstancePropagation](FORMAT_codxf_enum#simParameterinstancepropagation)
- 1005 (`VALUE_MIN`, type=double)\
  Value: See `SimDoubleParameter.ValueMin`
- 1006 (`VALUE_MAX`, type=double)\
  Value: See `SimDoubleParameter.ValueMax`
- 1007 (`VALUE_CURRENT`, type=double)\
  Value: See `SimDoubleParameter.Value`
- 1010 (`VALUE_TEXT`, type=string)\
  Value: See `SimDoubleParameter.Description`
- 1012 (`ALLOWED_OPERATIONS`, type=uint32/enum)\
  Value: See [SimParameterOperations](FORMAT_codxf_enum#simparameteroperations)
- 1013 (`IS_AUTOGENERATED`, type=bool)\
  Value: See `SimDoubleParameter.IsAutomaticallyGenerated`
- 1219 (`MVPTR_GLOBALID`, type=guid)\
  Value: The global Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1218 (`MVPTR_LOCALID`, type=int64)\
  Value: The local Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1215 (`MVPTR_AXIS_X`, type=double)\
  Value: X-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1216 (`MVPTR_AXIS_Y`, type=double)\
  Value: Y-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1217 (`MVPTR_AXIS_Z`, type=double)\
  Value: Z-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1214 (`MVPTR_GRAPHNAME`, type=string)\
  Value: Graph name value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1220 (`GEOSRC_PROPERTY`, type=uint32/enum)\
  Value: See [SimGeometrySourceProperty](FORMAT_codxf_enum#simgeometrysourceproperty). Only present when a SimGeometryParameterSource is attached.

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  In Version 0, an additional method for serializing MultiValuePointer exists.
  </summary>

Instead of Codes 1214-1219, the following codes were used:

- 1009 (`VALUE_FIELD_REF`, type=int64)\
  Value: Local id of the value field
- 1201 (`CELL_INDEX_X`, type=int)\
  Value: SimMultiValueBigTable: The row, SimMultiValueField3D: X-Axis position, SimMultiValueFunction: Index of the Graph
- 1202 (`CELL_INDEX_Y`, type=int)\
  Value: SimMultiValueBigTable: The column, SimMultiValueField3D: Y-Axis position, SimMultiValueFunction: always empty
- 1203 (`CELL_INDEX_Z`, type=int)\
  Value: SimMultiValueBigTable: always empty, SimMultiValueField3D: Z-Axis position, SimMultiValueFunction: always empty

</details>

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  SimDoubleParameter without Value Pointer
  </summary>

```
0
PARAMETER
1034
0
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
-12.30000000
1006
+∞
1007
45.67000000
1010
text value with spaces
1012
3
1013
1
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimDoubleParameter with Value Pointer
</summary>

```
0
PARAMETER
1034
0
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
-12.30000000
1006
+∞
1007
4.00000000
1010
text value with spaces
1012
3
1013
1
1219
00000000-0000-0000-0000-000000000000
1218
2255
1215
3.00000000
1216
1.00000000
1217
0.00000000
1214


```

</details>

## SimIntegerParameter

- 0 (`ENTITY_START`, type=string)\
  Value: `PARAMETER`
- 1034 (`PARAMTYPE`, type=int)\
  Value: 1 (Double - 0, Integer - 1, Bool - 2, String - 3, Enum - 4)
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimIntegerParameter`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1001 (`NAME`, type=string)\
  Value: See `SimIntegerParameter.Name`
- 1002 (`UNIT`, type=string)\
  Value: See `SimIntegerParameter.Unit`
- 1003 (`CATEGORY`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simcategory)
- 1004 (`PROPAGATION`, type=uint32/enum)\
  Value: See [SimInfoFlow](FORMAT_codxf_enum#siminfoflow)
- 1014 (`INSTANCE_PROPAGATION`, type=uint32/enum)\
  Value: See [SimParameterInstancePropagation](FORMAT_codxf_enum#simParameterinstancepropagation)
- 1005 (`VALUE_MIN`, type=int)\
  Value: See `SimIntegerParameter.ValueMin`
- 1006 (`VALUE_MAX`, type=int)\
  Value: See `SimIntegerParameter.ValueMax`
- 1007 (`VALUE_CURRENT`, type=int)\
  Value: See `SimIntegerParameter.Value`
- 1010 (`VALUE_TEXT`, type=string)\
  Value: See `SimIntegerParameter.Description`
- 1012 (`ALLOWED_OPERATIONS`, type=uint32/enum)\
  Value: See [SimParameterOperations](FORMAT_codxf_enum#simparameteroperations)
- 1013 (`IS_AUTOGENERATED`, type=bool)\
  Value: See `SimIntegerParameter.IsAutomaticallyGenerated`
- 1219 (`MVPTR_GLOBALID`, type=guid)\
  Value: The global Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1218 (`MVPTR_LOCALID`, type=int64)\
  Value: The local Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1215 (`MVPTR_AXIS_X`, type=double)\
  Value: X-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1216 (`MVPTR_AXIS_Y`, type=double)\
  Value: Y-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1217 (`MVPTR_AXIS_Z`, type=double)\
  Value: Z-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1214 (`MVPTR_GRAPHNAME`, type=string)\
  Value: Graph name value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1220 (`GEOSRC_PROPERTY`, type=uint32/enum)\
  Value: See [SimGeometrySourceProperty](FORMAT_codxf_enum#simgeometrysourceproperty). Only present when a SimGeometryParameterSource is attached.

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  SimIntegerParameter without Value Pointer
  </summary>

```
0
PARAMETER
1034
1
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
12
1006
2147483647
1007
45
1010
text value with spaces
1012
3
1013
1
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimIntegerParameter with Value Pointer
</summary>

```
0
PARAMETER
1034
1
900
99
1001
Parameter X
1002
Unit
1003
66592
1004
1
1014
2
1005
12
1006
2147483647
1007
2
1010
text value with spaces
1012
3
1013
1
1219
00000000-0000-0000-0000-000000000000
1218
2255
1215
1.00000000
1216
0.00000000
1217
0.00000000
1214


```

</details>

## SimBoolParameter

- 0 (`ENTITY_START`, type=string)\
  Value: `PARAMETER`
- 1034 (`PARAMTYPE`, type=int)\
  Value: 2 (Double - 0, Integer - 1, Bool - 2, String - 3, Enum - 4)
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimBoolParameter`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1001 (`NAME`, type=string)\
  Value: See `SimBoolParameter.Name`
- 1003 (`CATEGORY`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simcategory)
- 1004 (`PROPAGATION`, type=uint32/enum)\
  Value: See [SimInfoFlow](FORMAT_codxf_enum#siminfoflow)
- 1014 (`INSTANCE_PROPAGATION`, type=uint32/enum)\
  Value: See [SimParameterInstancePropagation](FORMAT_codxf_enum#simParameterinstancepropagation)
- 1007 (`VALUE_CURRENT`, type=bool)\
  Value: See `SimBoolParameter.Value`
- 1010 (`VALUE_TEXT`, type=string)\
  Value: See `SimBoolParameter.Description`
- 1012 (`ALLOWED_OPERATIONS`, type=uint32/enum)\
  Value: See [SimParameterOperations](FORMAT_codxf_enum#simparameteroperations)
- 1013 (`IS_AUTOGENERATED`, type=bool)\
  Value: See `SimBoolParameter.IsAutomaticallyGenerated`
- 1219 (`MVPTR_GLOBALID`, type=guid)\
  Value: The global Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1218 (`MVPTR_LOCALID`, type=int64)\
  Value: The local Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1215 (`MVPTR_AXIS_X`, type=double)\
  Value: X-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1216 (`MVPTR_AXIS_Y`, type=double)\
  Value: Y-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1217 (`MVPTR_AXIS_Z`, type=double)\
  Value: Z-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1214 (`MVPTR_GRAPHNAME`, type=string)\
  Value: Graph name value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1220 (`GEOSRC_PROPERTY`, type=uint32/enum)\
  Value: See [SimGeometrySourceProperty](FORMAT_codxf_enum#simgeometrysourceproperty). Only present when a SimGeometryParameterSource is attached.

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  SimBoolParameter without Value Pointer
  </summary>

```
0
PARAMETER
1034
2
900
99
1001
Parameter X
1003
66592
1004
1
1014
2
1007
1
1010
text value with spaces
1012
3
1013
1
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimBoolParameter with Value Pointer
</summary>

```
0
PARAMETER
1034
2
900
99
1001
Parameter X
1003
66592
1004
1
1014
2
1007
1
1010
text value with spaces
1012
3
1013
1
1219
00000000-0000-0000-0000-000000000000
1218
2255
1215
2.00000000
1216
0.00000000
1217
0.00000000
1214



```

</details>
  ## SimStringParameter

- 0 (`ENTITY_START`, type=string)\
  Value: `PARAMETER`
- 1034 (`PARAMTYPE`, type=int)\
  Value: 3 (Double - 0, Integer - 1, Bool - 2, String - 3, Enum - 4)
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimStringParameter`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1001 (`NAME`, type=string)\
  Value: See `SimStringParameter.Name`
- 1003 (`CATEGORY`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simcategory)
- 1004 (`PROPAGATION`, type=uint32/enum)\
  Value: See [SimInfoFlow](FORMAT_codxf_enum#siminfoflow)
- 1014 (`INSTANCE_PROPAGATION`, type=uint32/enum)\
  Value: See [SimParameterInstancePropagation](FORMAT_codxf_enum#simParameterinstancepropagation)
- 1007 (`VALUE_CURRENT`, type=string)\
  Value: See `SimStringParameter.Value`
- 1010 (`VALUE_TEXT`, type=string)\
  Value: See `SimStringParameter.Description`
- 1012 (`ALLOWED_OPERATIONS`, type=uint32/enum)\
  Value: See [SimParameterOperations](FORMAT_codxf_enum#simparameteroperations)
- 1013 (`IS_AUTOGENERATED`, type=bool)\
  Value: See `SimStringParameter.IsAutomaticallyGenerated`
- 1219 (`MVPTR_GLOBALID`, type=guid)\
  Value: The global Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1218 (`MVPTR_LOCALID`, type=int64)\
  Value: The local Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1215 (`MVPTR_AXIS_X`, type=double)\
  Value: X-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1216 (`MVPTR_AXIS_Y`, type=double)\
  Value: Y-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1217 (`MVPTR_AXIS_Z`, type=double)\
  Value: Z-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1214 (`MVPTR_GRAPHNAME`, type=string)\
  Value: Graph name value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1220 (`GEOSRC_PROPERTY`, type=uint32/enum)\
 Value: See [SimGeometrySourceProperty](FORMAT_codxf_enum#simgeometrysourceproperty). Only present when a SimGeometryParameterSource is attached.
<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  SimStringParameter without Value Pointer
  </summary>

```

0
PARAMETER
1034
3
900
99
1001
Parameter X
1003
66592
1004
1
1014
2
1007
test string
1010
text value with spaces
1012
3
1013
1

```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimStringParameter with Value Pointer
</summary>

```
0
PARAMETER
1034
3
900
99
1001
Parameter X
1003
66592
1004
1
1014
2
1007
abc
1010
text value with spaces
1012
3
1013
1
1219
00000000-0000-0000-0000-000000000000
1218
2255
1215
4.00000000
1216
0.00000000
1217
0.00000000
1214


```

</details>

## SimEnumParameter

- 0 (`ENTITY_START`, type=string)\
  Value: `PARAMETER`
- 1034 (`PARAMTYPE`, type=int)\
  Value: 4 (Double - 0, Integer - 1, Bool - 2, String - 3, Enum - 4)
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimEnumParameter`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1001 (`NAME`, type=string)\
  Value: See `SimEnumParameter.Name`
- 1003 (`CATEGORY`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simcategory)
- 1004 (`PROPAGATION`, type=uint32/enum)\
  Value: See [SimInfoFlow](FORMAT_codxf_enum#siminfoflow)
- 1014 (`INSTANCE_PROPAGATION`, type=uint32/enum)\
  Value: See [SimParameterInstancePropagation](FORMAT_codxf_enum#simParameterinstancepropagation)
- 1010 (`VALUE_TEXT`, type=string)\
  Value: See `SimEnumParameter.Description`
- 1012 (`ALLOWED_OPERATIONS`, type=uint32/enum)\
  Value: See [SimParameterOperations](FORMAT_codxf_enum#simparameteroperations)
- 1013 (`IS_AUTOGENERATED`, type=bool)\
  Value: See `SimEnumParameter.IsAutomaticallyGenerated`
- 1219 (`MVPTR_GLOBALID`, type=guid)\
  Value: The global Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1218 (`MVPTR_LOCALID`, type=int64)\
  Value: The local Id of the referenced MultiValue. Only present when a MultiValueSource is attached. See [SimId](FORMAT_dxf#simid)
- 1215 (`MVPTR_AXIS_X`, type=double)\
  Value: X-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1216 (`MVPTR_AXIS_Y`, type=double)\
  Value: Y-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1217 (`MVPTR_AXIS_Z`, type=double)\
  Value: Z-Axis value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1214 (`MVPTR_GRAPHNAME`, type=string)\
  Value: Graph name value of the ValuePointer. Only present when a MultiValueSource is attached. See [MultiValuePointer](#multivaluepointer)
- 1220 (`GEOSRC_PROPERTY`, type=uint32/enum)\
  Value: See [SimGeometrySourceProperty](FORMAT_codxf_enum#simgeometrysourceproperty). Only present when a SimGeometryParameterSource is attached.
- 1030 (`ENUMPARAM_TAXONOMYENTRY_VALUE_LOCALID`, type=long)\
  Value: The current value, used instead of VALUE_CURRENT
- 1031 (`ENUMPARAM_TAXOMYENTRY_VALUE_GLOBALID`, type=guid)\
  Value: The current value, used instead of VALUE_CURRENT
- 1032 (`ENUMPARAM_PARENT_TAXONOMYENTRY_LOCALID`, type=long)\
  Value: Parent SimTaxonomyEntry which contains the possible values as children
- 1033 (`ENUMPARAM_PARENT_TAXONOMYENTRY_GLOBALID`, type=guid)\
  Value: Parent SimTaxonomyEntry which contains the possible values as children

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  SimEnumParameter without Value Pointer
  </summary>

```
0
PARAMETER
1034
4
900
99
1001
Parameter X
1003
66592
1004
1
1014
2
1010
text value with spaces
1012
3
1013
1
1030
0
1031
00000000-0000-0000-0000-000000000000
1032
0
1033
00000000-0000-0000-0000-000000000000
```

</details>

## MultiValuePointer

Always consists of the same four entries. Usage of the entries depends on the type of the MultiValue.

- 1215 (`MVPTR_AXIS_X`, type=double)\
  Value: SimMultiValueBigTable: The column, SimMultiValueField3D: X-Axis position, SimMultiValueFunction: X-Axis position on the Graph
- 1216 (`MVPTR_AXIS_Y`, type=double)\
  Value: SimMultiValueBigTable: The row, SimMultiValueField3D: Y-Axis position, SimMultiValueFunction: Y-Axis position on the Graph
- 1217 (`MVPTR_AXIS_Z`, type=double)\
  Value: SimMultiValueBigTable: always 0, SimMultiValueField3D: Z-Axis position, SimMultiValueFunction: always 0
- 1214 (`MVPTR_GRAPHNAME`, type=string)\
  Value: SimMultiValueBigTable: always empty, SimMultiValueField3D: always empty, SimMultiValueFunction: Name of the graph

## SimComponentReference

- 909 (`STRING_VALUE`, type=[SimSlot](#simslot))\
  Value: See `SimComponentReference.Slot`
- 910 (`X_VALUE`, type=guid)\
  Value: Local Id of the referenced SimComponent, see [SimId](FORMAT_dxf#simid)
- 920 (`Y_VALUE`, type=int64)\
  Value: Global Id of the referenced SimComponent, see [SimId](FORMAT_dxf#simid)

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimComponentReference
  </summary>

```
909
Anschluss_00
910
0
920
00000000-0000-0000-0000-000000000000
```

</details>

## SimCalculation

- 0 (`ENTITY_START`, type=string)\
  Value: `CALCULATION`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimCalculation`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1301 (`NAME`, type=string)\
  see `SimCalculation.Name`
- 1302 (`EXPRESSION`, type=string)\
  see `SimCalculation.Expression`
- 1303 (`PARAMS_INPUT`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: The number of input parameters
  - 909 (`STRING_VALUE`, type=string)\
    Value: The variable name in the expression
  - 904 (`ENTITY_KEY`, type=guid)\
    Value: The global id of the referenced parameter, see [SimId](FORMAT_dxf#simid)\
  - 903 (`ENTITY_REF`, type=int64)\
    Value: The local id of the referenced parameter, see [SimId](FORMAT_dxf#simid)
- 1304 (`PARAMS_OUTPUT`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: The number of input parameters
  - 909 (`STRING_VALUE`, type=string)\
    Value: The variable name in the expression
  - 904 (`ENTITY_KEY`, type=guid)\
    Value: The global id of the referenced parameter, see [SimId](FORMAT_dxf#simid)\
  - 903 (`ENTITY_REF`, type=int64)\
    Value: The local id of the referenced parameter, see [SimId](FORMAT_dxf#simid)
- 1307 (`VECTOR_CALC_OPERATIONS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of vector calculation operations\
  _Remarks_: Only available when the Calculation is a MultiValueCalculationm and there is at least one operation
  - 910 (`X_VALUE`, type=uint32/enum)\
    see [MultiValueCalculationBinaryOperation](FORMAT_codxf_enum#multivaluecalculationbinaryoperation)
- 1308 (`VECTOR_CALC_RANGES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of range definitions for input parameters\
  _Remarks_: Only available when the Calculation is a MultiValueCalculation and there is at least one input parameter
  - 950 (`V5_VALUE`, type=string)\
    Value: The variable name in the expression. _Remarks_: For Version <= 3, the id of the referenced parameter has been stored.
  - 910 (`X_VALUE`, type=int32)\
    Value: The starting row of the range. _Remarks_: For Version <= 3, the value has been stored 1-based.
  - 920 (`Y_VALUE`, type=int32)\
    Value: The row count of the range. _Remarks_: For Version <= 3, the value contained the 1-based index of the last row
  - 930 (`Z_VALUE`, type=int32)\
    Value: The starting column of the range. _Remarks_: For Version <= 3, the value has been stored 1-based.
  - 940 (`W_VALUE`, type=int32)\
    Value: The column count of the range. _Remarks_: For Version <= 3, the value contained the 1-based index of the last column
- 1311 (`VECTOR_CALC_RANDOM`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of randomization definitions for input parameters\
  _Remarks_: Only available when the Calculation is a MultiValueCalculationm and there is at least one input parameter
  - 950 (`V5_VALUE`, type=string)\
    Value: The variable name in the expression. _Remarks_: For Version <= 3, the id of the referenced parameter has been stored.
  - 910 (`X_VALUE`, type=double)\
    Value: Relative mean (`CalculationParameterMetaData.RandomizeRelativeMean`)
  - 920 (`Y_VALUE`, type=double)\
    Value: Standard deviation mean (`CalculationParameterMetaData.RandomizeDeviation`)
  - 930 (`Z_VALUE`, type=uint32/enum)\
    Value: The deviation mode, see [DeviationModeType](FORMAT_codxf_enum#deviationmodetype)
  - 940 (`W_VALUE`, type=bool)\
    See `CalculationParameterMetaData.IsRandomized`
  - 960 (`V6_VALUE`, type=bool)\
    See `CalculationParameterMetaData.RandomizeIsClamping`
  - 970 (`V7_VALUE`, type=double)\
    See `CalculationParameterMetaData.RandomizeClampDeviation`
- 1309 (`VECTOR_CALC_ITERATION_COUNT`, type=int32)\
  Value: Number of iterations for vector calculations, see `SimCalculation.IterationCount`
- 1310 (`VECTOR_CALC_AGGREGATION`, type=uint32/enum)\
  See `SimCalculation.ResultAggregation` and [SimResultAggregationMethod](FORMAT_codxf_enum#simresultaggregationmethod)
- 1312 (`VECTOR_CALC_OVERRIDE`, type=bool)\
  See `SimCalculation.OverrideResult`

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  The global Ids are only present starting from Version 12
  </summary>

The global Ids (904) in 1303 (`PARAMS_INPUT`) and 1304 (`PARAMS_OUTPUT` are only present starting from Version 12

</details>

<details>
  <summary>
  <img align=top  src="./icons/version_hint.png" />
  Before Version 12, the local Id contained NULL instead of 0
  </summary>

Before Version 12, the local Ids (903) in 1303 (`PARAMS_INPUT`) and 1304 (`PARAMS_OUTPUT` store the string `NULL` instead of the number 0.

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Scalar Calculation
  </summary>

```
0
CALCULATION
100
SIMULTAN.Data.Components.SimCalculation
900
34
1301
My Calculation
1302
x+y*z
1303
3
909
x
904
00000000-0000-0000-0000-000000000000
903
6667
909
y
904
da7d8f7c-8eec-423b-b127-9d6e17f52522
903
6668
909
z
904
00000000-0000-0000-0000-000000000000
903
0
1304
3
909
r1
904
00000000-0000-0000-0000-000000000000
903
6669
909
r2
904
da7d8f7c-8eec-423b-b127-9d6e17f52522
903
6670
909
r3
904
00000000-0000-0000-0000-000000000000
903
0
1309
1
1310
1
1312
1
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Vector Calculation
  </summary>

```
0
CALCULATION
100
SIMULTAN.Data.Components.SimCalculation
900
34
1301
My Calculation
1302
x+y*z
1303
3
909
x
904
00000000-0000-0000-0000-000000000000
903
6667
909
y
904
da7d8f7c-8eec-423b-b127-9d6e17f52522
903
6668
909
z
904
00000000-0000-0000-0000-000000000000
903
0
1304
3
909
r1
904
00000000-0000-0000-0000-000000000000
903
6669
909
r2
904
da7d8f7c-8eec-423b-b127-9d6e17f52522
903
6670
909
r3
904
00000000-0000-0000-0000-000000000000
903
0
1307
2
910
20
910
7
1308
3
950
x
910
1
920
2
930
3
940
1
950
y
910
0
920
2147483647
930
0
940
2147483647
950
z
910
0
920
2147483647
930
0
940
2147483647
1311
3
950
x
910
23.50000000
920
17.30000000
930
1
940
1
960
1
970
9.10000000
950
y
910
1.00000000
920
1.00000000
930
0
940
0
960
0
970
1.00000000
950
z
910
1.00000000
920
1.00000000
930
0
940
0
960
0
970
1.00000000
1309
24
1310
0
1312
0

```

</details>

## CalculatorMapping

- 0 (`ENTITY_START`, type=string)\
  Value: `MAPPING2COMPONENT`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.CalculatorMapping`
- 1701 (`NAME`, type=string)\
  Value: See `CalculatorMapping.Name`
- 1702 (`CALCULATOR_LOCALID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1709 (`CALCULATOR_GLOBALID`, type=guid)\
  see [SimId](FORMAT_dxf#simid)
- 1703 (`INPUT_MAPPING`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of Input Mappings
  - 1704 (`INPUT_DATAPARAMETER_LOCALID`, type=int64)\
    see [SimId](FORMAT_dxf#simid)
  - 1710 (`INPUT_DATAPARAMETER_GLOBALID`, type=guid)\
    see [SimId](FORMAT_dxf#simid)
  - 1705 (`INPUT_CALCULATORPARAMETER_LOCALID`, type=int64)\
    see [SimId](FORMAT_dxf#simid)
  - 1711 (`INPUT_CALCULATORPARAMETER_GLOBALID`, type=guid)\
    see [SimId](FORMAT_dxf#simid)
- 1706 (`OUTPUT_MAPPING`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of Output Mappings
  - 1707 (`OUTPUT_DATAPARAMETER_LOCALID`, type=int64)\
    see [SimId](FORMAT_dxf#simid)
  - 1712 (`OUTPUT_DATAPARAMETER_GLOBALID`, type=guid)\
    see [SimId](FORMAT_dxf#simid)
  - 1708 (`OUTPUT_CALCULATORPARAMETER_LOCALID`, type=int64)\
    see [SimId](FORMAT_dxf#simid)
  - 1713 (`OUTPUT_CALCULATORPARAMETER_GLOBALID`, type=guid)\
    see [SimId](FORMAT_dxf#simid)

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, only the local Ids of all referenced objects were stored.
  </summary>

Before Version 12, only the local Ids of all referenced objects were stored. 1709-1713 are only present starting from Version 12.

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions >= 1 and <= 11, the code 1702 contains global and localId.
  </summary>

In Versions >= 1 and <= 11, the code 1702 contains global and localId in the format `{globalId}: {localId}`.

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Calculator Mapping
  </summary>

```
0
MAPPING2COMPONENT
100
SIMULTAN.Data.Components.CalculatorMapping
1701
My Custom Mapping
1702
123
1709
00000000-0000-0000-0000-000000000000
1703
1
1704
202
1710
00000000-0000-0000-0000-000000000000
1705
200
1711
00000000-0000-0000-0000-000000000000
1706
1
1707
203
1712
00000000-0000-0000-0000-000000000000
1708
201
1713
00000000-0000-0000-0000-000000000000

```

</details>

## SimChatItem

SimChatItems are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `CHAT_ITEM`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimChatItem`
- 8001 (`TYPE`, type=uint32/enum)\
  see [SimChatItemType](FORMAT_codxf_enum#simchatitemtype)
- 8002 (`AUTHOR`, type=uint32/enum)\
  see [SimUserRole](FORMAT_codxf_enum#simuserrole)
- 8003 (`VR_ADDRESS`, type=string)\
  see `SimChatItem.VotingRegistration_Address`
- 8004 (`VR_PASSWORD`, type=string)\
  see `SimChatItem.VotingRegistration_Password`
- 8005 (`GIT_COMMIT`, type=string)\
  see `SimChatItem.GitCommitKey`
- 8006 (`TIMESTAMP`, type=[DateTime](FORMAT_dxf#datetime))\
  see `SimChatItem.TimeStamp`
- 8007 (`MESSAGE`, type=string)\
  see `SimChatItem.Message`
- 8008 (`STATE`, type=uint32/enum)\
  see [SimChatItemState](FORMAT_codxf_enum#simchatitemstate)
- 8009 (`EXPECTED_REACTIONS_FROM`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of SimUserRoles that should react
  - 910 (`X_VALUE`, type=uint32/enum)\
    see [SimUserRole](FORMAT_codxf_enum#simuserrole)
- 8010 (`CHILDREN`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimChatItem](#simchatitem)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, see [Complex Entities](FORMAT_dxf#complex-entity)

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Single Chat Item
  </summary>

```
0
CHAT_ITEM
100
SIMULTAN.Data.Components.SimChatItem
8001
1
8002
8
8003
0xEA8e38626b5D4fad44B974ee3538241b04c6B4D6
8004
bdbe91dd450d2bd134a5c429eaa731aa66980dac0629effb8ec025a4403ac63f
8005

8006
626970240000000000
8007
This is the message
8008
0
8009
2
910
1
910
2
8010
0
0
SEQEND
```

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  Nested Chat Items
  </summary>

```
0
CHAT_ITEM
100
SIMULTAN.Data.Components.SimChatItem
8001
1
8002
8
8003
0xEA8e38626b5D4fad44B974ee3538241b04c6B4D6
8004
bdbe91dd450d2bd134a5c429eaa731aa66980dac0629effb8ec025a4403ac63f
8005

8006
626970240000000000
8007
This is the message
8008
0
8009
2
910
1
910
2
8010
2
0
ENTSEQ
0
CHAT_ITEM
100
SIMULTAN.Data.Components.SimChatItem
8001
0
8002
8
8003
0xEA8e38626b5D4fad44B974ee3538241b04c6B4D6
8004
bdbe91dd450d2bd134a5c429eaa731aa66980dac0629effb8ec025a4403ac63f
8005

8006
626971104000000000
8007
This is the better question
8008
0
8009
1
910
1
8010
0
0
SEQEND
0
CHAT_ITEM
100
SIMULTAN.Data.Components.SimChatItem
8001
3
8002
8
8003
0xEA8e38626b5D4fad44B974ee3538241b04c6B4D6
8004
bdbe91dd450d2bd134a5c429eaa731aa66980dac0629effb8ec025a4403ac63f
8005

8006
626971968000000000
8007
Rejected!
8008
1
8009
0
8010
0
0
SEQEND
0
SEQEND
0
ENTCTN
0
SEQEND

```

</details>

## SimComponentInstance

- 0 (`ENTITY_START`, type=string)\
  Value: `GEOM_RELATIONSHIP`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimComponentInstance`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 1601 (`NAME`, type=string)\
  see `SimComponentInstance.Name`
- 1609 (`STATE_ISREALIZED`, type=bool)\
  see `SimComponentInstance.State.IsRealized`
- 1665 (`STATE_CONNECTION_STATE`, type=uint32/enum)\
  see [SimInstanceConnectionState](FORMAT_codxf_enum#siminstanceconnectionstate)
- 1670 (`INST_PLACEMENTS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimInstancePlacement](#simInstanceplacement)
- 1619 (`INST_ROTATION`, type=[Quaternion](FORMAT_dxf#quaternion))
- 1620 (`INST_SIZE`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Always `6`. Items are given in the following order: Min.X, Min.Y, Min.Z, Max.X, Max.Y, Max.Z
  - 910 (`X_VALUE`, type=double)\
    See Value order in the array definition
- 1640 (`INST_SIZE_TRANSFERSETTINGS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Always `6`. Items are given in the following order: Min.X, Min.Y, Min.Z, Max.X, Max.Y, Max.Z
  - 1641 (`INST_SIZE_TS_SOURCE`, type=uint32/enum)\
    See [SimInstanceSizeTransferSource](FORMAT_codxf_enum#siminstancesizetransfersource)
  - 1643 (`INST_SIZE_TS_PARAMETER_LOCALID`, type=int64)\
    Value: Local Id of the referenced parameter. Only present when `INST_SIZE_TS_SOURCE` is `1` (Parameter). See [SimId](FORMAT_dxf#simid)
  - 1645 (`INST_SIZE_TS_PARAMETER_GLOBALID`, type=guid)\
    Value: Local Id of the referenced parameter. Only present when `INST_SIZE_TS_SOURCE` is `1` (Parameter). See [SimId](FORMAT_dxf#simid)
  - 1644 (`INST_SIZE_TS_ADDEND`, type=double)\
    Value: See `SimInstanceSizeTransferDefinitionItem.Addend`
- 1650 (`INST_PARAMS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of instance parameters
  - 1651 (`INST_PARAM_ID`, type=int64)\
    Value: Id of the parameter
  - 1034 (`PARAMTYPE`, type=int)\
    Value: Type of the parameter (Double - 0, Integer - 1, Bool - 2, String - 3, Enum - 4)
  - 1652 (`INST_PARAM_VAL`, type=depends on the `PARAMTYPE`)\
    Value: The instance value of the parameter
- 1667 (`INST_PROPAGATE_PARAM_CHANGES`, type=bool)\
  Value: See `SimComponentInstance.PropagateParameterChanges`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
    Before Version 27, an additional field 1602 INSTANCE_TYPE was present.
  </summary>

  - 1602 (`INSTANCE_TYPE`, type=uint32/enum)\
    see [SimInstanceType](FORMAT_codxf_enum#siminstancetype)

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
    Before Version 21, an additional array 1623 INST_PATH was present.
  </summary>

Before Version 21, an additional array `1623 (INST_PATH)` was present before `1650 (INST_PARAMS)`.

- 1623 (`INST_PATH`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of path points
  - 910 (`X_VALUE`, type=double)\
    Value: X-Coordinate of the Point
  - 920 (`Y_VALUE`, type=double)\
    Value: Y-Coordinate of the Point
  - 930 (`Z_VALUE`, type=double)\
    Value: Z-Coordinate of the Point

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, only a single geometry placement and a single network placement were stored.
  </summary>

Before Version 12, only a single geometry placement and a single network placement were stored. Code 1670 (`INST_PLACEMENTS`) and all contained items are only availabe starting from Version 12, before that the following entries were used directly in the instance:

- 1663 (`GEOM_REF_FILE`, type=int32)\
  Value: The resource key of the geometry file
- 1664 (`GEOM_REF_ID`, type=uint64)\
  Value: The Id of the referenced geometry in the geometry file.
- 1621 (`INST_NETWORKELEMENT_ID`, type=int64)\
  Value: The local Id of the referenced network element. See [SimId](FORMAT_dxf#simid)
- 1666 (`INST_NETWORKELEMENT_LOCATION`, type=guid)\
  Value: The global Id of the referenced network element. See [SimId](FORMAT_dxf#simid). Note, that in some old version there has been a bug where the global id was set to Empty although it should have been the project Id.

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  The size transfer stores the global Id only starting from Version 12
  </summary>

For size transfer settings 1640 (`INST_SIZE_TRANSFERSETTINGS`), the global id is only stored after Version 12. Before Version 8, the name of the parameter was stored instead of the Id.

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 4, the size transfer contained an additional element 1642
  </summary>

Before Version 4, the size transfer contained an additional element 1642 after 1641

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 8, the instance parameter value stored the name of the parameter
  </summary>

Before Version 8, the instance parameter value 1651 (`INST_PARAM_ID`) stored the name of the parameter instead of the Id

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 7, the path contained an additional item at index 0.
  </summary>

Before Version 7, the path contained an additional (now unused) item at index 0.

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimComponentInstance
  </summary>

```
0
GEOM_RELATIONSHIP
100
SIMULTAN.Data.Components.SimComponentInstance
900
3669
1601
Custom Instance
1602
5
1609
1
1665
0
1670
3
0
ENTSEQ
0
INSTANCE_PLACEMENT_GEOMETRY
100
SIMULTAN.Data.Components.SimInstancePlacementGeometry
1663
3
1664
58
0
SEQEND
0
INSTANCE_PLACEMENT_NETWORK
100
SIMULTAN.Data.Components.SimInstancePlacementNetwork
1621
123
1666
00000000-0000-0000-0000-000000000000
0
SEQEND
0
INSTANCE_PLACEMENT_NETWORK
100
SIMULTAN.Data.Components.SimInstancePlacementNetwork
1621
124
1666
da7d8f7c-8eec-423b-b127-9d6e17f52522
0
SEQEND
0
SEQEND
0
ENTCTN
1619
1,2,3,4
1620
6
910
-1.00000000
910
-2.00000000
910
-3.00000000
910
0.00000000
910
4.00000000
910
6.00000000
1640
6
1641
0
1644
0.00000000
1641
1
1643
336
1645
00000000-0000-0000-0000-000000000000
1644
12.50000000
1641
1
1643
337
1645
da7d8f7c-8eec-423b-b127-9d6e17f52522
1644
13.50000000
1641
2
1644
0.00000000
1641
0
1644
0.00000000
1641
0
1644
0.00000000
1623
1
910
0.17500000
920
0.00000000
930
0.18000000
1650
1
1651
336
1652
6677.88000000
1667
0
```

</details>

## SimInstancePlacement

### SimInstancePlacementNetwork

SimInstancePlacementNetworks are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `INSTANCE_PLACEMENT_NETWORK`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimInstancePlacementNetwork`
- 1621 (`INST_NETWORKELEMENT_ID`, type=int64)\
  Value: The local Id of the referenced network element. See [SimId](FORMAT_dxf#simid)
- 1666 (`INST_NETWORKELEMENT_LOCATION`, type=guid)\
  Value: The global Id of the referenced network element. See [SimId](FORMAT_dxf#simid)
- 1673 (`PLACEMENT_INSTANCE_TYPE`, type=uint32/enum)\
  See [SimInstanceType](FORMAT_codxf_enum#siminstancetype)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### SimInstancePlacementSimNetwork

SimInstancePlacementSimNetwork are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `INSTANCE_PLACEMENT_SIMNETWORK`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimInstancePlacementSimNetwork`
- 1621 (`INST_NETWORKELEMENT_ID`, type=int64)\
  Value: The local Id of the referenced network element. See [SimId](FORMAT_dxf#simid)
- 1666 (`INST_NETWORKELEMENT_LOCATION`, type=guid)\
  Value: The global Id of the referenced network element. See [SimId](FORMAT_dxf#simid)
- 1673 (`PLACEMENT_INSTANCE_TYPE`, type=uint32/enum)\
  See [SimInstanceType](FORMAT_codxf_enum#siminstancetype)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

### SimInstancePlacementGeometry

SimInstancePlacementGeometries are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `INSTANCE_PLACEMENT_GEOMETRY`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimInstancePlacementGeometry`
- 1663 (`GEOM_REF_FILE`, type=int32)\
  Value: The resource key of the geometry file
- 1664 (`GEOM_REF_ID`, type=uint64)\
  Value: The Id of the referenced geometry in the geometry file.
- 1672 (`PLACEMENT_STATE`, type=uint32/enum)\
  See [SimInstancePlacementState](FORMAT_codxf_enum#siminstanceplacementstate)
- 1673 (`PLACEMENT_INSTANCE_TYPE`, type=uint32/enum)\
  See [SimInstanceType](FORMAT_codxf_enum#siminstancetype)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Key 1673 (`PLACEMENT_INSTANCE_TYPE`) is only available when Version >= 27
  </summary>

Key 1673 (`PLACEMENT_INSTANCE_TYPE`) is only available when Version >= 27. Before Version 27, the instance type has only been stored in the 

</details>

## SimAccessProfileEntry

- 0 (`ENTITY_START`, type=string)\
  Value: `ACCESS_TRACKER`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.Components.SimAccessProfileEntry`
- 904 (`ENTITY_KEY`, type=uint32/enum)\
  See [SimUserRole](FORMAT_codxf_enum#simuserrole)
- 1421 (`FLAGS`, type=uint32/enum)\
  See [SimComponentAccessPrivilege](FORMAT_codxf_enum#simcomponentaccessprivilege)
- 1423 (`WRITE_LAST`, type=[int64/DateTime](FORMAT_dxf#datetime))\
  See `SimAccessProfileEntry.LastAccessWrite`
- 1425 (`SUPERVIZE_LAST`, type=[int64/DateTime](FORMAT_dxf#datetime))\
  See `SimAccessProfileEntry.LastAccessSupervize`
- 1427 (`RELEASE_LAST`, type=[int64/DateTime](FORMAT_dxf#datetime))\
  See `SimAccessProfileEntry.LastAccessRelease`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Key 100 (`CLASS_NAME`) is only available when Version >= 12
  </summary>

Key 100 (`CLASS_NAME`) is only available when Version >= 12

</details>

<details>
  <summary>
  <img align=top src="./icons/dxf_example.png" />
  SimAccessProfileEntry
  </summary>

```
0
ACCESS_TRACKER
100
SIMULTAN.Data.Components.SimAccessProfileEntry
904
6
1421
5
1423
637557696000000000
1425
637584480000000000
1427
637586208000000000
```

</details>

# Special Types

## SimSlot

Consists of a slot name and an extension string, for serialization the two parts are connected with a separator string `_0`. For example, the slot `Import` with extension `23` is serialized as `Import_023`.
