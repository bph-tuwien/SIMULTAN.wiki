**Content**

- [Entities](#entities)
  - [SimFlowNetwork](#simflownetwork)
  - [SimFlowNetworkNode](#simflownetworknode)
  - [SimFlowNetworkEdge](#simflownetworkedge)

# Entities

## SimFlowNetwork

SimFlowNetworks are [Complex Entities](FORMAT_dxf#complex-entity).

* 0 (`ENTITY_START`, type=string)\
  Value: `FLOWNETWORK`
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
* 1507 (`NAME`, type=string)\
  Value: Name of the network
* 1508 (`DESCRIPTION`, type=string)\
  Value: See `SimFlowNetwork.Description`
* 1502 (`IS_VALID`, type=bool)\
  Value: See `SimFlowNetwork.IsValid`
* 1531 (`GEOM_REP_FILE_KEY`, type=int)\
  Value: Key of the resource in which the geometry can be found
* 1532 (`GEOM_REP_GEOM_ID`, type=uint64)\
  Value: The Geometry Id inside the geometry file
* 1503 (`POSITION_X`, type=double)\
  Value: See `SimFlowNetwork.Position`
* 1504 (`POSITION_Y`, type=double)\
  Value: See `SimFlowNetwork.Position`
* 1516 (`CALC_RULES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of Calculation Rules
  * 1517 (`CALC_RULE_SUFFIX_OPERANDS`, type=string)\
    Value: `SimFlowNetworkCalcRule.Suffix_Operands`
  * 1518 (`CALC_RULE_SUFFIX_RESULT`, type=string)\
    Value: `SimFlowNetworkCalcRule.Suffix_Result`
  * 1519 (`CALC_RULE_DIRECTION`, type=uint32/enum)\
    See [SimFlowNetworkCalcDirection](FORMAT_codxf_enum#simflownetworkcalcdirection)
  * 1520 (`CALC_RULE_OPERATOR`, type=uint32/enum)\
    See [SimFlowNetworkOperator](FORMAT_codxf_enum#simflownetworkoperator)
* 1509 (`MANAGER`, type=uint32/enum)\
  See [SimUserRole](Format_codxf_enum#simuserrole)
* 1521 (`GEOM_REP`, type=int32)\
  See `SimFlowNetwork.IndexOfGeometricRepFile`
* 1511 (`CONTAINED_NODES`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [SimFlowNetworkNode](#simflownetworknode)
* 1513 (`CONTAINED_NETWORKS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [SimFlowNetwork](#simflownetwork)
* 1512 (`CONTAINED_EDGES`, , type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  * [SimFlowNetworkEdge](#simflownetworkedge)
* 1514 (`NODE_SOURCE`, type=int64)\
  Value: See `SimFlowNetwork.NodeStart_ID`
* 1515 (`NODE_SINK`, type=int64)\
  Value: See `SimFlowNetwork.NodeEnd_ID`
* 1533 (`IS_DIRECTED`, type=bool)\
  Value: See `SimFlowNetwork.IsDirected`
* 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## SimFlowNetworkNode

* 0 (`ENTITY_START`, type=string)\
  Value: `FLOWNETWORK_NODE`
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
* 1507 (`NAME`, type=string)\
  Value: Name of the network
* 1508 (`DESCRIPTION`, type=string)\
  Value: See `SimFlowNetworkNode.Description`
* 1502 (`IS_VALID`, type=bool)\
  Value: See `SimFlowNetworkNode.IsValid`
* 1531 (`GEOM_REP_FILE_KEY`, type=int)\
  Value: Key of the resource in which the geometry can be found
* 1532 (`GEOM_REP_GEOM_ID`, type=uint64)\
  Value: The Geometry Id inside the geometry file
* 1503 (`POSITION_X`, type=double)\
  Value: See `SimFlowNetwork.Position`
* 1504 (`POSITION_Y`, type=double)\
  Value: See `SimFlowNetwork.Position`
* 1516 (`CALC_RULES`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of Calculation Rules
  * 1517 (`CALC_RULE_SUFFIX_OPERANDS`, type=string)\
    Value: `SimFlowNetworkCalcRule.Suffix_Operands`
  * 1518 (`CALC_RULE_SUFFIX_RESULT`, type=string)\
    Value: `SimFlowNetworkCalcRule.Suffix_Result`
  * 1519 (`CALC_RULE_DIRECTION`, type=uint32/enum)\
    See [SimFlowNetworkCalcDirection](FORMAT_codxf_enum#simflownetworkcalcdirection)
  * 1520 (`CALC_RULE_OPERATOR`, type=uint32/enum)\
    See [SimFlowNetworkOperator](FORMAT_codxf_enum#simflownetworkoperator)

## SimFlowNetworkEdge


* 0 (`ENTITY_START`, type=string)\
  Value: `FLOWNETWORK_EDGE`
* 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
* 1507 (`NAME`, type=string)\
  Value: Name of the network
* 1508 (`DESCRIPTION`, type=string)\
  Value: See `SimFlowNetworkNode.Description`
* 1502 (`IS_VALID`, type=bool)\
  Value: See `SimFlowNetworkNode.IsValid`
* 1531 (`GEOM_REP_FILE_KEY`, type=int)\
  Value: Key of the resource in which the geometry can be found
* 1532 (`GEOM_REP_GEOM_ID`, type=uint64)\
  Value: The Geometry Id inside the geometry file
* 1505 (`START_NODE_LOCALID`, type=long)\
  Value: Local Id of the start node
* 1535 (`START_NODE_GLOBALID`, type=guid)\
  Value: Global Id of the start node
* 1506 (`END_NODE`, type=long)\
  Value: Local Id of the end node
* 1536 (`END_NODE_GLOBALID`, type=guid)\
  Value: Global Id of the end node

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  In Versions <= 11, the code 1505 und 1506 contained global and localId.
  </summary>
  In Versions <= 11, the code 1505 und 1506 contained either only the local id or global and localId in the format `{globalId}: {localId}`. Codes 1535 and 1536 are only present starting from Version 12.
</details>