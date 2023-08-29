**Content**

- [Info](#info)
- [Sections](#sections)
- [Entities](#entities)
  - [SimDataMappingTool](#simdatamappingtool)
  - [DataMapping Rules](#datamapping-rules)
    - [SimDataMappingRuleComponent](#simdatamappingrulecomponent)
    - [SimDataMappingRuleParameter](#simdatamappingruleparameter)
    - [SimDataMappingRuleInstance](#simdatamappingruleinstance)
    - [SimDataMappingRuleFace](#simdatamappingruleface)
  - [DataMappingReadRule](#datamappingreadrule)
  - [ExcelTool](#exceltool)
  - [ExcelMappingNode](#excelmappingnode)
  - [ExcelMappedData](#excelmappeddata)
  - [ExcelUnmappingRule](#excelunmappingrule)
- [Enumerations](#enumerations)
  - [DataMapping Filter Properties](#datamapping-filter-properties)
    - [SimDataMappingParameterRange](#simdatamappingparameterrange)
    - [SimDataMappingComponentFilterProperties](#simdatamappingcomponentfilterproperties)
    - [SimDataMappingParameterFilterProperties](#simdatamappingparameterfilterproperties)
    - [SimDataMappingInstanceFilterProperties](#simdatamappinginstancefilterproperties)
    - [SimDataMappingFaceFilterProperties](#simdatamappingfacefilterproperties)
  - [DataMapping Properties](#datamapping-properties)
    - [SimDataMappingComponentMappingProperties](#simdatamappingcomponentmappingproperties)
    - [SimDataMappingParameterMappingProperties](#simdatamappingparametermappingproperties)
    - [SimDataMappingInstanceMappingProperties](#simdatamappinginstancemappingproperties)
    - [SimDataMappingFaceMappingProperties](#simdatamappingfacemappingproperties)
  - [SimDataMappingFilterType](#simdatamappingfiltertype)
  - [SimDataMappingDirection](#simdatamappingdirection)
  - [SimDataMappingReferencePoint](#simdatamappingreferencepoint)
  - [SimDataMappingRuleTraversalStrategy](#simdatamappingruletraversalstrategy)
  - [SimDataMappingFaceType](#simdatamappingfacetype)
  - [MappingSubject](#mappingsubject)
  - [ExcelMappingRange](#excelmappingrange)
  - [TraversalStrategy](#traversalstrategy)
- [Special Types](#special-types)
  - [Data Mapping Filter](#data-mapping-filter)
  - [OLD ExcelMappingFilter](#old-excelmappingfilter)

# Info

ETDXF files store Excel Tools and their mapping/unmapping rules

# Sections

* Version Section\
  see [DXF Documentation - Version Section](FORMAT_dxf#version-section), only present if Version >= 12
* Excel Tool Section (`EXCEL_TOOLS`)\
  Contains the [Excel Tools](#exceltool)
* DataMapping Tool Section (`DATAMAPPING_TOOLS`)
  Contains the [DataMapping Tools](#simdatamappingtool)

# Entities

## SimDataMappingTool 

* 0 (`ENTITY_START`, type=string)\
  Value: `DATAMAPPING_TOOL`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.DataMapping.SimDataMappingTool`
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
* 6101 (`TOOL_NAME`, type=string)\
  Value: See `SimDataMappingTool.Name`
* 6102 (`TOOL_MACRO_NAME`, type=string)\
  Value: See `SimDataMappingTool.MacroName`
* 6103 (`TOOL_MAPPINGRULES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of rules.
  * [DataMappingRule](#datamapping-rule)
* 6106 (`TOOL_OUTPUTRULES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of read rules
  * [DataMappingReadRule](#datamappingreadrule)
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## DataMapping Rules

All rules have a common structure.

* 0 (`ENTITY_START`, type=string)\
  Value: Entity name of the specific rule type. See rule specializations
* 100 (`CLASS_NAME`, type=string)\
  Value: Typename of the specific rule. See rule specializations
* 6001 (`RULE_NAME`, type=string)\
  Name of the rule
* 6002 (`RULE_SHEETNAME`, type=string)\
  Name of the excel worksheet
* 6003 (`RULE_OFFSETPARENT_X`, type=int32)\
  see `ISimDataMappingRuleBase.OffsetParent.X`
* 6004 (`RULE_OFFSETPARENT_Y`, type=int32)\
  see `ISimDataMappingRuleBase.OffsetParent.Y`
* 6011 (`RULE_OFFSETCONSECUTIVE_X`, type=int32)\
  see `ISimDataMappingRuleBase.OffsetConsecutive.X`
* 6012 (`RULE_OFFSETCONSECUTIVE_Y`, type=int32)\
  see `ISimDataMappingRuleBase.OffsetConsecutive.Y`
* 6601 (`RULE_MAXMATCHES`, type=int32)\
  see `ISimDataMappingRuleBase.MaxMatches`
* 6602 (`RULE_MAXDEPTH`, type=int32)\
  see `ISimDataMappingRuleBase.MaxDepth`
* 6014 (`RULE_DIRECTION`, uint32/enum)\
  see [SimDataMappingDirection](#simdatamappingdirection)
* 6015 (`RULE_REFERENCEPOSITION`, uint32/enum)\
  see [SimDataMappingReferencePoint](#simdatamappingreferencepoint)
* 6027 (`RULE_REFERENCEPOSITION`, uint32/enum)\
  see [SimDataMappingReferencePoint](#simdatamappingreferencepoint)
* Type specific properties, see subsections
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).


### SimDataMappingRuleComponent

Entity name: `DATAMAPPING_RULE_COMPONENT`\
Typename: `SIMULTAN.DataMapping.SimDataMappingRuleComponent`

* 6603 (`RULE_TRAVERSE_STRATEGY`, type=uint32/enum)\
  See [SimDataMappingRuleTraversalStrategy](#simdatamappingruletraversalstrategy)
* 6006 (`RULE_PROPERTIES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of properties
  * 910 (`X_VALUE`, type=int32/enum)\
    See [SimDataMappingComponentMappingProperties](#simdatamappingcomponentmappingproperties)
* 6010 (`RULE_FILTER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of filter
  * 6016 (`RULE_FILTER_PROPERTY`, type=uint32/enum)\
    See [SimDataMappingComponentFilterProperties](#simdatamappingcomponentfilterproperties)
  * 6017 (`RULE_FILTER_TYPE`, type=uint32/enum)\
    See [SimDataMappingFilterType](#simdatamappingfiltertype)
  * 6019 (`RULE_FILTER_VALUE2`, optional)\
    See [Data Mapping Filter](#data-mapping-filter)
  * 6018 (`RULE_FILTER_VALUE`)\
    See [Data Mapping Filter](#data-mapping-filter)
* 6020 (`RULE_MAPPED_COMPONENTS`, type=[int32/array](FORMAT_dxf#arrays))
  Contains the components mapped to this rule. May only contain elements when the rule is a top-level rule
  * 910 (`X_VALUE`, type=int64)
    Local Id of the mapped component. See [SimId](FORMAT_dxf#simid)
  * 920 (`Y_VALUE`, type=guid)
    Global Id of the mapped component. See [SimId](FORMAT_dxf#simid)
* 6013 (`RULE_CHILDREN`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of child rules\
  May contain:
  *  [SimDataMappingRuleComponent](#simdatamappingrulecomponent)
  *  [SimDataMappingRuleParameter](#simdatamappingruleparameter)
  *  [SimDataMappingRuleInstance](#simdatamappingruleinstance)
  *  [SimDataMappingRuleFace](#simdatamappingruleface)

### SimDataMappingRuleParameter

Entity name: `DATAMAPPING_RULE_PARAMETER`\
Typename: `SIMULTAN.DataMapping.SimDataMappingRuleParameter`

* 6007 (`RULE_MAPPINGRANGE`, type=uint32/enum)\
  See [SimDataMappingParameterRange](simdatamappingparameterrange)
* 6006 (`RULE_PROPERTIES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of properties
  * 910 (`X_VALUE`, type=int32/enum)\
    See [SimDataMappingParameterMappingProperties](#simdatamappingparametermappingproperties)
* 6010 (`RULE_FILTER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of filter
  * 6016 (`RULE_FILTER_PROPERTY`, type=uint32/enum)\
    See [SimDataMappingParameterFilterProperties](#simdatamappingparameterfilterproperties)
  * 6017 (`RULE_FILTER_TYPE`, type=uint32/enum)\
    See [SimDataMappingFilterType](#simdatamappingfiltertype)
  * 6019 (`RULE_FILTER_VALUE2`, optional)\
    See [Data Mapping Filter](#data-mapping-filter)
  * 6018 (`RULE_FILTER_VALUE`)\
    See [Data Mapping Filter](#data-mapping-filter)

### SimDataMappingRuleInstance

Entity name: `DATAMAPPING_RULE_INSTANCE`\
Typename: `SIMULTAN.DataMapping.SimDataMappingRuleInstance`

* 6006 (`RULE_PROPERTIES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of properties
  * 910 (`X_VALUE`, type=int32/enum)\
    See [SimDataMappingInstanceMappingProperties](#simdatamappinginstancemappingproperties)
* 6010 (`RULE_FILTER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of filter
  * 6016 (`RULE_FILTER_PROPERTY`, type=uint32/enum)\
    See [SimDataMappingInstanceFilterProperties](#simdatamappinginstancefilterproperties)
  * 6017 (`RULE_FILTER_TYPE`, type=uint32/enum)\
    See [SimDataMappingFilterType](#simdatamappingfiltertype)
  * 6019 (`RULE_FILTER_VALUE2`, optional)\
    See [Data Mapping Filter](#data-mapping-filter)
  * 6018 (`RULE_FILTER_VALUE`)\
    See [Data Mapping Filter](#data-mapping-filter)
* 6013 (`RULE_CHILDREN`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of child rules\
  May contain:
  * [SimDataMappingRuleComponent](#simdatamappingrulecomponent)
  * [SimDataMappingRuleParameter](#SimDataMappingRuleParameter)
  * [SimDataMappingRuleFace](#simdatamappingruleface)

### SimDataMappingRuleFace

Entity name: `DATAMAPPING_RULE_FACE`\
Typename: `SIMULTAN.DataMapping.SimDataMappingRuleFace`

* 6006 (`RULE_PROPERTIES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of properties
  * 910 (`X_VALUE`, type=int32/enum)\
    See [SimDataMappingFaceMappingProperties](#simdatamappingfacemappingproperties)
* 6010 (`RULE_FILTER`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of filter
  * 6016 (`RULE_FILTER_PROPERTY`, type=uint32/enum)\
    See [SimDataMappingFaceFilterProperties](#simdatamappingfacefilterproperties)
  * 6017 (`RULE_FILTER_TYPE`, type=uint32/enum)\
    See [SimDataMappingFilterType](#simdatamappingfiltertype)
  * 6019 (`RULE_FILTER_VALUE2`, optional)\
    See [Data Mapping Filter](#data-mapping-filter)
  * 6018 (`RULE_FILTER_VALUE`)\
    See [Data Mapping Filter](#data-mapping-filter)
* 6013 (`RULE_CHILDREN`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))\
  Value: Number of child rules\
  May contain:
  * [SimDataMappingRuleComponent](#simdatamappingrulecomponent)
  * [SimDataMappingRuleInstance](#simdatamappingruleinstance)
  * [SimDataMappingRuleFace](#simdatamappingruleface)

## DataMappingReadRule

* 0 (`ENTITY_START`, type=string)\
  Value: `DATAMAPPING_RULE_READ`
* 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.DataMapping.SimDataMappingReadRule`
* 6021 (`RULE_PARAMETER_GLOBALID`, type=guid)\
  Value: Global Id of the referenced parameter. See [SimId](FORMAT_dxf#simid)
* 6022 (`RULE_PARAMETER_LOCALID`, type=int64)\
  Value: Local Id of the referenced parameter. See [SimId](FORMAT_dxf#simid)
* 6002 (`RULE_SHEETNAME`, type=string)\
  Value: Name of the Excel sheet
* 6023 (`RULE_RANGE_COLUMNSTART`, type=int32)\
  Value: 0-based index of the start column
* 6024 (`RULE_RANGE_ROWSTART`, type=int32)\
  Value: 0-based index of the start row
* 6025 (`RULE_RANGE_COLUMNCOUNT`, type=int32)\
  Value: Column count
* 6026 (`RULE_RANGE_ROWCOUNT`, type=int32)\
  Value: Row count
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).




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

## DataMapping Filter Properties

### SimDataMappingParameterRange

- 0: `SimDataMappingParameterRange.SingleValue`
- 1: `SimDataMappingParameterRange.CurrentRow`
- 2: `SimDataMappingParameterRange.CurrentColumn`
- 3: `SimDataMappingParameterRange.Table`

### SimDataMappingComponentFilterProperties

- 0: `SimDataMappingComponentFilterProperties.Name`
- 1: `SimDataMappingComponentFilterProperties.Slot`
- 2: `SimDataMappingComponentFilterProperties.InstanceIsRealized`
- 3: `SimDataMappingComponentFilterProperties.InstanceType`

### SimDataMappingParameterFilterProperties

- 0: `SimDataMappingParameterFilterProperties.Name`
- 1: `SimDataMappingParameterFilterProperties.Unit`
- 2: `SimDataMappingParameterFilterProperties.Propagation`
- 3: `SimDataMappingParameterFilterProperties.Category`

### SimDataMappingInstanceFilterProperties

- 0: `SimDataMappingInstanceFilterProperties.Name`
- 1: `SimDataMappingInstanceFilterProperties.InstanceType`

### SimDataMappingFaceFilterProperties

- 0: `SimDataMappingFaceFilterProperties.Name`
- 1: `SimDataMappingFaceFilterProperties.FaceType`
- 2: `SimDataMappingFaceFilterProperties.FileKey`

## DataMapping Properties

### SimDataMappingComponentMappingProperties

- 0: `SimDataMappingComponentMappingProperties.Name`
- 1: `SimDataMappingComponentMappingProperties.Slot`
- 2: `SimDataMappingComponentMappingProperties.Id`

### SimDataMappingParameterMappingProperties

- 0: `SimDataMappingParameterMappingProperties.Name`
- 1: `SimDataMappingParameterMappingProperties.Id`
- 2: `SimDataMappingParameterMappingProperties.Value`
- 3: `SimDataMappingParameterMappingProperties.TextValue`
- 4: `SimDataMappingParameterMappingProperties.Unit`
- 5: `SimDataMappingParameterMappingProperties.Min`
- 6: `SimDataMappingParameterMappingProperties.Max`

### SimDataMappingInstanceMappingProperties

- 0: `SimDataMappingComponentMappingProperties.Name`
- 1: `SimDataMappingComponentMappingProperties.Id`

### SimDataMappingFaceMappingProperties

- 0: `SimDataMappingFaceMappingProperties.Name`
- 1: `SimDataMappingFaceMappingProperties.Id`
- 2: `SimDataMappingFaceMappingProperties.Area`
- 3: `SimDataMappingFaceMappingProperties.Incline`
- 4: `SimDataMappingFaceMappingProperties.Orientation`


## SimDataMappingFilterType

- 0: `SimDataMappingFilterType.String`
- 1: `SimDataMappingFilterType.Regex`
- 2: `SimDataMappingFilterType.TaxonomyEntry`
- 3: `SimDataMappingFilterType.Slot`
- 4: `SimDataMappingFilterType.InstanceType`
- 5: `SimDataMappingFilterType.Boolean`
- 6: `SimDataMappingFilterType.InfoFlow`
- 7: `SimDataMappingFilterType.Category`
- 8: `SimDataMappingFilterType.Integer`
- 9: `SimDataMappingFilterType.WallType`


## SimDataMappingDirection

- 0: `SimDataMappingDirection.Horizontal`
- 1: `SimDataMappingDirection.Vertical`

## SimDataMappingReferencePoint

- 0: `SimDataMappingReferencePoint.BottomLeft`
- 1: `SimDataMappingReferencePoint.TopRight`

## SimDataMappingRuleTraversalStrategy

- 1: `SimDataMappingRuleTraversalStrategy.Subtree`
- 2: `SimDataMappingRuleTraversalStrategy.References`
- 3: `SimDataMappingRuleTraversalStrategy.SubtreeAndReferences`

## SimDataMappingFaceType

- 0: `SimDataMappingFaceType.Wall`
- 1: `SimDataMappingFaceType.Floor`
- 2: `SimDataMappingFaceType.Ceiling`
- 3: `SimDataMappingFaceType.FloorOrCeiling`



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

## Data Mapping Filter

**String**

* 6018 (`RULE_FILTER_VALUE`, type=string)\
  Value: The string

**Integer**

* 6018 (`RULE_FILTER_VALUE`, type=int32)\
  Value: The Integer

**Regex**

* 6018 (`RULE_FILTER_VALUE`, type=string)\
  Value: The regular expression

**TaxonomyEntry**

* 6018 (`RULE_FILTER_VALUE`, type=int64)\
  Value: Local Id of the Taxonomy Entry

**Slot**

* 6019 (`RULE_FILTER_VALUE2`, type=string)\
  Value: Slot Extension
* 6018 (`RULE_FILTER_VALUE`, type=int64)\
  Value: Local Id of the Base Taxonomy Entry

**InstanceType**

* 6018 (`RULE_FILTER_VALUE`, type=uint32/enum)\
  Value: See [SimInstanceType](FORMAT_codxf_enum#SimInstanceType)

**Boolean**

* 6018 (`RULE_FILTER_VALUE`, type=bool)\
  Value: The boolean

**SimInfoFlow**

* 6018 (`RULE_FILTER_VALUE`, type=uint32/enum)\
  Value: See [SimInfoFlow](FORMAT_codxf_enum#siminfoflow)

**SimCategory**

* 6018 (`RULE_FILTER_VALUE`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simcategory)

**SimDataMappingFaceType**

* 6018 (`RULE_FILTER_VALUE`, type=uint32/enum)\
  Value: See [SimCategory](FORMAT_codxf_enum#simdatamappingfacetype)






## OLD ExcelMappingFilter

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