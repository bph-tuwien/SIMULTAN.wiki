**Content**

- [Entities](#entities)
  - [SimNetwork](#simnetwork)
  - [SimNetworkBlock](#simnetworkblock)
  - [SimNetworkPort](#simnetworkport)
  - [SimNetworkConnector](#simnetworkconnector)
- [Enumerations](#enumerations)
  - [PortType](#porttype)

# Entities

## SimNetwork

SimNetworks are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `SIMNETWORK`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.SimNetworks.SimNetwork`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 2 (`ENTITY_NAME`, type=string)\
  Value: Name of the network
- 9503 (`POSITION_X`, type=double)\
  Value: X-Position of the element
- 9504 (`POSITION_Y`, type=double)\
  Value: Y-Position of the element
- 9519 (`WIDTH`, type=double)\
  Value: Width of the element
- 9520 (`HEIGHT`, type=double)\
  Value: Height of the element
- 9518 (`COLOR`, type=[color](FORMAT_dxf#color))\
  Value: Color of the element
- 9514 (`GEOM_REP_FILE_KEY`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9515 (`GEOM_REP_GEOM_ID`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9515 (`GEOM_REP_INDEX`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9505 (`PORTS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimNetworkPort](#simnetworkport)
- 9001 (`BLOCKS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimNetworkBlock](#simnetworkblock)
- 9509 (`SUBNETWORKS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimNetwork](#simnetwork)
- 9513 (`CONNECTORS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimNetworkConnector](#simnetworkconnector)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).

## SimNetworkBlock

SimNetworkBlocks are [Complex Entities](FORMAT_dxf#complex-entity).

- 0 (`ENTITY_START`, type=string)\
  Value: `SIMNETWORK_BLOCK`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.SimNetworks.SimNetworkBlock`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 2 (`ENTITY_NAME`, type=string)\
  Value: Name of the Block
- 9518 (`COLOR`, type=[color](FORMAT_dxf#color))\
  Value: Color of the element
- 9503 (`POSITION_X`, type=double)\
  Value: X-Position of the element
- 9504 (`POSITION_Y`, type=double)\
  Value: Y-Position of the element
- 9519 (`WIDTH`, type=double)\
  Value: Width of the element
- 9520 (`HEIGHT`, type=double)\
  Value: Height of the element
- 9505 (`PORTS`, type=int32/[Entity Sequence](FORMAT_dxf#entity-sequence))
  - [SimNetworkPort](#simnetworkport)
- 0 (`ENTITY_START`, type=string)\
  Value: `SEQEND`, See [Complex Entity](FORMAT_dxf#complex-entity).
- 9514 (`GEOM_REP_FILE_KEY`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9515 (`GEOM_REP_GEOM_ID`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)

## SimNetworkPort

- 0 (`ENTITY_START`, type=string)\
  Value: `SIMNETWORK_PORT`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.SimNetworks.SimNetworkPort`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 2 (`ENTITY_NAME`, type=string)\
  Value: Name of the Port
- 9506 (`PORT_TYPE`, type=type=uint32/enum)\
  See [PortType](#porttype)
- 9518 (`COLOR`, type=[color](FORMAT_dxf#color))\
  Value: Color of the element
- 9503 (`POSITION_X`, type=double)\
  Value: X-Position of the element
- 9504 (`POSITION_Y`, type=double)\
  Value: Y-Position of the element
- 9514 (`GEOM_REP_FILE_KEY`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9515 (`GEOM_REP_GEOM_ID`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)

## SimNetworkConnector

- 0 (`ENTITY_START`, type=string)\
  Value: `SIMNETWORK_CONNECTOR`
- 100 (`CLASS_NAME`, type=string)\
  Value: `SIMULTAN.Data.SimNetworks.SimNetworkConnector`
- 900 (`ENTITY_LOCAL_ID`, type=int64)\
  see [SimId](FORMAT_dxf#simid)
- 2 (`ENTITY_NAME`, type=string)\
  Value: Name of the Connector
- 9511 (`SOURCE_PORT`, type=int64)\
  Value: Id of the source port
- 9512 (`TARGET_PORT`, type=int64)\
  Value: Id of the target port
- 9518 (`COLOR`, type=[color](FORMAT_dxf#color))\
  Value: Color of the element
- 9514 (`GEOM_REP_FILE_KEY`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9515 (`GEOM_REP_GEOM_ID`, type=type=uint32/enum)\
  See [GeometricReference](#geometricreference)
- 9521 (`CONTROL_POINTS`, type=[int32/array](FORMAT_dxf#arrays))\
  Value: Number of control points
  - 9503 (`POSITION_X`, type=double)\
    Value: X-Position of the control point
  - 9504 (`POSITION_Y`, type=double)\
    Value: Y-Position of the control point

# Enumerations

## PortType

- 0: `PortType.Input`
- 1: `PortType.Output`
