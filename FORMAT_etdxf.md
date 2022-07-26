**Content**

- [Info](#info)
- [Sections](#sections)
- [Entities](#entities)
  - [ExcelTool](#exceltool)
  - [ExcelMappingNode](#excelmappingnode)
  - [ExcelMappedData](#excelmappeddata)
  - [ExcelUnmappingRule](#excelunmappingrule)
- [Enumerations](#enumerations)
  - [MappingSubject](#mappingsubject)
  - [ExcelMappingRange](#excelmappingrange)
  - [TraversalStrategy](#traversalstrategy)
- [Special Types](#special-types)
  - [ExcelMappingFilter](#excelmappingfilter)

# Info

ETDXF files store Excel Tools and their mapping/unmapping rules

# Sections

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section), only present if Version >= 12
* Excel Tool Section (`EXCEL_TOOLS`)\
  Contains the [Excel Tools](#exceltool)

# Entities

## ExcelTool

ExcelTools are [Complex Entities](FORMAT_dxf#complex-entity).

* 0 (`ENTITY_START`, type=string)\
  Value: `EXCEL_TOOL`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Excel.ExcelTool`
* 6101 (`TOOL_NAME`, type=string)\
  Value: See `ExcelTool.Name`
* 6103 (`TOOL_INPUTRULES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of rules. ExcelTool have a default empty rule at location 0 which is not serialized and needs to be skipped.
  * [ExcelMappingNode](#excelmappingnode)
* 6102 (`TOOL_MACRO_NAME`, type=string)\
  Value: See `ExcelTool.MacroName`
* 6105 (`TOOL_OUTPUTRANGERULES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [ExcelMappedData](#excelmappeddata)
* 6106 (`TOOL_OUTPUTRULES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [ExcelUnmappingRule](#excelunmappingrule)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## ExcelMappingNode

ExcelMappingNodes are [Complex Entities](FORMAT_dxf#complex-entity).


* 0 (`ENTITY_START`, type=string)\
  Value: `EXCEL_RULE`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Excel.ExcelMappingNode`
* 6001 (`RULE_NODE_NAME`, type=string)\
  Value: Name of the node
* 6002 (`RULE_SHEET_NAME`, type=string)\
  Value: See `ExcelMappingNode.SheetName`
* 6003 (`RULE_OFFSET_FROM_PARENT_X`, type=int32)\
  Value: See `ExcelMappingNode.OffsetFromParent.X`
* 6004 (`RULE_OFFSET_FROM_PARENT_Y`, type=int32)\
  Value: See `ExcelMappingNode.OffsetFromParent.Y
* 6005 (`RULE_SUBJECT`, type=uint32/enum)\
  [MappingSubject](#mappingsubject)
* 6006  (`RULE_PROPERTIES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of mapped properties
  * 909 (`STRING_VALUE`, type=string)\
  Value: See `ExcelMappingNode.Properties`
  * 1000 (`V10_VALUE`, type=string)\
  Value: See `ExcelMappingNode.Properties`
* 6007 (`RULE_MAPPINGRANGE`, type=uint32/enum)\
  Value: See [ExcelMappingRange](#excelmappingrange)
* 6008 (`RULE_ORDER_HORIZONTALLY`, type=bool)\
  Value: See `ExcelMappingNode.OrderHorizontally`
* 6010 (`RULE_FILTER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: NUmber of filter
  * 1000 (`V10_VALUE`, type=string)\
  Value: See [Filter](#excelmappingfilter)
  * 909 (`STRING_VALUE`, type=string)\
  Name of the property to filter
* 6011 (`RULE_OFFSET_BTW_APPLICATIONS_X`, type=)\
  Value: See `ExcelMappingNode.OffsetBtwApplications.X`
* 6012 (`RULE_OFFSET_BTW_APPLICATIONS_Y`)\
  Value: See `ExcelMappingNode.OffsetBtwApplications.Y`
* 6013 (`RULE_CHILDREN`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of child rules
  * [ExcelMappingNode](#excelmappingnode)
* 6009 (`RULE_PREPEND_CONTENT_TO_CHILDREN`, type=bool)\
  Value: See `ExcelMappingNode.PrependContentToChildren`
* 6601 (`TRAVERSE_MAX_ELEM`, type=int32)\
  Value: See `ExcelMappingNode.MaxElementsToMap`
* 6602 (`TRAVERSE_MAX_LEVELS`, type=int32)\
  Value: See `ExcelMappingNode.MaxHierarchyLevelsToTraverse`
* 6603 (`TRAVERSE_STRATEGY`, type=int32/enum)\
  Value: [TraversalStrategy](#traversalstrategy)
* 6604 (`TRAVERSAL_ACTIVATED`, type=bool)\
  Value: See `ExcelMappingNode.NodeIsActive`
* 6701 (`VERSION`, type=int32)\
  Value: See `ExcelMappingNode.Version`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions < 7, the following filter entries need to be replaced
  </summary>

  In Versions < 7, the following filter entries need to be replaced when the subject is `MappingSubject.Component`:

  * `IsBoundInNW` -> `IsBoundInNetwork`
  * `GeometryRelationState` -> `InstanceState`
  * `LastChangeToSave` -> Remove

  In case the filter type is string and the filter text starts with `ERROR` and ends with `!`, the filter also needs to be removed

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions < 7, the following property entries need to be replaced
  </summary>

  In Versions < 7, the following property entries need to be replaced:

  * `IsBoundInNW` -> (`IsBoundInNetwork`, bool)
  * `InstanceParamValues` -> (`InstanceParameterValuesTemporary`, SimInstanceParameterCollection)
  * `InstanceParameterValuesPersistent` -> (`InstanceParameterValuesPersistent`, SimInstanceParameterCollection)

In addition, `LastChangeToSave` needs to be removed when the subject is `MappingSubject.Component`.

</details>

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  Example
  </summary>

```
0
EXCEL_RULE
100
SIMULTAN.Excel.ExcelMappingNode
6001
Root Rule
6002
Sheet A
6003
1
6004
2
6005
0
6006
1
909
IsBoundInNetwork
1000
System.Boolean
6007
0
6008
1
6010
2
1000
NameFilterText_|_System.String
909
Name
1000
1602_|_DESCRIBES_2DorLESS_|_1609_|_1_|_ParameterStructure.Instances.InstanceState
909
InstanceState
6011
3
6012
4
6013
2
0
ENTSEQ
0
EXCEL_RULE
100
SIMULTAN.Excel.ExcelMappingNode
6001
Child Rule 1
6002
Sheet A
6003
1
6004
2
6005
1
6006
1
909
Name
1000
System.String
6007
0
6008
1
6010
0
6011
3
6012
4
6013
0
6009
1
6601
20
6602
4
6603
2
6604
1
6701
1
0
SEQEND
0
EXCEL_RULE
100
SIMULTAN.Excel.ExcelMappingNode
6001
Child Rule 2
6002
Sheet A
6003
1
6004
2
6005
1
6006
1
909
Name
1000
System.String
6007
0
6008
1
6010
0
6011
3
6012
4
6013
0
6009
1
6601
20
6602
4
6603
2
6604
1
6701
1
0
SEQEND
0
SEQEND
0
ENTCTN
6009
0
6601
20
6602
4
6603
2
6604
1
6701
1
0
SEQEND
```
</details>



## ExcelMappedData

* 0 (`ENTITY_START`, type=string)\
  Value: `EXCEL_RESULT`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Excel.ExcelMappedData`
* 6501 (`DATA_MAP_SHEET_NAME`, type=string)\
  Value: See `ExcelMappedData.SheetName`
* 6502 (`DATA_MAP_RANGE_X`, type=int)\
  Value: See `ExcelMappedData.Range.X`
* 6503 (`DATA_MAP_RANGE_Y`, type=int)\
  Value: See `ExcelMappedData.Range.Y`
* 6504 (`DATA_MAP_RANGE_Z`, type=int)\
  Value: See `ExcelMappedData.Range.Z`
* 6505 (`DATA_MAP_RANGE_W`, type=int)\
  Value: See `ExcelMappedData.Range.W`
* 6506 (`DATA_MAP_TYPE`, type=string)\
  Value: Fullname of the data type

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions < 12, the range entries contained doubles
  </summary>

  In Versions < 12, the range entries contained doubles, but only the integer part was used.

</details>

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  Example
  </summary>

```
0
EXCEL_RESULT
100
SIMULTAN.Excel.ExcelMappedData
6501
Sheet A
6502
1
6503
2
6504
3
6505
4
6506
System.Double
```
</details>


## ExcelUnmappingRule

ExcelUnmappingRules are [Complex Entities](FORMAT_dxf#complex-entity).

* 0 (`ENTITY_START`, type=string)\
  Value: `EXCEL_UN_MAPPING`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Excel.ExcelUnmappingRule`
* 6001 (`RULE_NODE_NAME`, type=string)\
  Value: See `ExcelUnmappingRule.NodeName`
* 6528 (`UNMAP_DATA`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Always `1`
  * [ExcelMappedData](#excelmappeddata)
* 6521 (`UNMAP_FILTER_SWITCH`, type=bool)\
  Value: `ExcelUnmappingRule.UnmapByFilter`
* 6524 (`UNMAP_FILTER_COMP`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: NUmber of filter
  * 1000 (`V10_VALUE`, type=string)\
  Value: See [Filter](#excelmappingfilter)
  * 909 (`STRING_VALUE`, type=string)\
  Name of the property to filter
* 6525 (`UNMAP_FILTER_PARAM`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of filter
  * 1000 (`V10_VALUE`, type=string)\
  Value: See [Filter](#excelmappingfilter)
  * 909 (`STRING_VALUE`, type=string)\
* 6522 (`UNMAP_TARGET_COMP_ID`, type=int64)\
  Value: Local Id of the component, or -1 when no component is bound
* 6529 (`UNMAP_TARGET_COMP_LOCATION`, type=Guid)\
  Value: Global Id of the component, or -1 when no component is bound
* 6523 (`UNMAP_TARGET_PARAM`, type=int64)\
  Value: Local Id of the parameter, or -1 when no component is bound
* 6526 (`UNMAP_PARAM_POINTER_X`, type=int32)\
  Value: `ExcelUnmappingRule.TargetPointer.X`
* 6527 (`UNMAP_PARAM_POINTER_Y`, type=int32)\
  Value: `ExcelUnmappingRule.TargetPointer.Y`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

<details>
  <summary>
  <img align=top  src="./icons/dxf_example.png" />
  Example
  </summary>

```
0
EXCEL_UN_MAPPING
100
SIMULTAN.Excel.ExcelUnmappingRule
6001
Unmap Rule A
6528
1
0
ENTSEQ
0
EXCEL_RESULT
100
SIMULTAN.Excel.ExcelMappedData
6501
Sheet X
6502
1
6503
2
6504
3
6505
4
6506
System.Double
0
SEQEND
0
ENTCTN
6521
0
6524
2
1000
NameFilterText_|_System.String
909
Name
1000
1602_|_DESCRIBES_2DorLESS_|_1609_|_1_|_ParameterStructure.Instances.InstanceState
909
InstanceState
6525
1
1000
ParamName_|_System.String
909
Name
6522
123
6529
00000000-0000-0000-0000-000000000000
6523
124
6526
17
6527
18
```
</details>

# Enumerations

## MappingSubject

- 0: `MappingSubject.Component`
- 1: `MappingSubject.Parameter`
- 2: `MappingSubject.Geometry`
- 3: `MappingSubject.GeometryPoint`
- 4: `MappingSubject.GeometryArea`
- 5: `MappingSubject.GeometricOrientation`
- 6: `MappingSubject.GeometricIncline`
- 7: `MappingSubject.Instance`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before version 12, the enumeration was serialized as a char
  </summary>

- `COMPONENT`: `MappingSubject.Component`
- `PARAMETER`: `MappingSubject.Parameter`
- `GEOMETRY`: `MappingSubject.Geometry`
- `GEOMETRY_POINT`: `MappingSubject.GeometryPoint`
- `GEOMETRY_AREA`: `MappingSubject.GeometryArea`
- `GEOMETRY_ORIENTATION`: `MappingSubject.GeometricOrientation`
- `GEOMETRY_INCLINE`: `MappingSubject.GeometricIncline`
- `INSTANCE`: `MappingSubject.Instance`

</details>

## ExcelMappingRange

- 0: `ExcelMappingRange.SingleValue`
- 1: `ExcelMappingRange.VectorValues`
- 2: `ExcelMappingRange.MatrixValues`

## TraversalStrategy

- 0: `TraversalStrategy.SUBTREE_ONLY`
- 1: `TraversalStrategy.REFERENCES_ONLY`
- 2: `TraversalStrategy.SUBTREE_AND_REFERENCES`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before version 12, the enumeration was serialized as a char
  </summary>

- `SUBTREE_ONLY`: `TraversalStrategy.SUBTREE_ONLY`
- `REFERENCES_ONLY`: `TraversalStrategy.REFERENCES_ONLY`
- `SUBTREE_AND_REFERENCES`: `TraversalStrategy.SUBTREE_AND_REFERENCES`

</details>

# Special Types

## ExcelMappingFilter

**String**

Format: `[StringValue]_|_System.String`

**Int32**

Format: `[IntValue]_|_System.Int32`

**Int64**

Format: `[IntValue]_|_System.Int64`

**Double**

Format: `[DoubleValue]_|_System.Double`

**Bool**

Format: `[True]_|_System.Boolean` or `[False]_|_System.Boolean`

**SimCategory**

Format: `[EnumText]_|_ParameterStructure.Component.Category`

**SimInfoFlow**

Format: `[EnumText]_|_ParameterStructure.Component.InfoFlow`

**InstanceStateFilter**

Format: `1602_|_[SimInstanceType]_|_1609_|_[IsRealized]_|_ParameterStructure.Instances.InstanceState`
* [SimInstanceType](Format_codxf_enum#siminstancetype) is given in the pre-V12 text serialization
* IsRealized contains "1" for True and "0" for False