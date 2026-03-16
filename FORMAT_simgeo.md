## General

* In PlainText format, all numbers end with ;
* Bool = 1 byte, 0 = False, else True
* String: `int32;string`. Example: `4;asdf`

## Versions

* Version 18 (not released):
  * Added Generators and GeneratedBy
* Version 17:
  * Added mirror normal to ProxyGeometry

## Format

### HEADER

| Name                 | Size Plaintext |    Version | Description                            |
| :------------------- | -------------: | ---------: | :------------------------------------- |
| FormatType           |    char(UTF16) |            | Either B for binary or T for Plaintext |
| Version              |         string |            |                                        |
| ModelID              |         string | >= 8, < 12 | Guid in N format                       |
| ModelID              |          ulong |      [5-7] |                                        |
| ModelPermissions     |          ulong |       >= 6 | Flags                                  |
| GeometryPermissions  |          ulong |       >= 6 | Flags                                  |
| LayerPermissions     |          ulong |       >= 6 | Flags                                  |
| CleanupTolerance     |         double |      >= 13 |                                        |
| LayerCount           |          int32 |            |                                        |
| VertexCount          |          int32 |            |                                        |
| EdgeCount            |          int32 |            |                                        |
| EdgeLoopCount        |          int32 |            |                                        |
| PolylineCount        |          int32 |       >= 3 |                                        |
| FaceCount            |          int32 |            |                                        |
| VolumeCount          |          int32 |            |                                        |
| LinkedModelCount     |          int32 |       >= 2 |                                        |
| ProxyGeometriesCount |          int32 |       >= 4 |                                        |
| GeoRefCount          |          int32 |       >= 7 |                                        |
| ValueMappingCount    |          int32 |      >= 11 |                                        |
| GeneratorsCount      |          int32 |       >=17 |                                        |
| GeneratedByCount     |          int32 |       >=17 |                                        |
| NextUsabelId         |          ulong |      >= 10 | The next usable Id for BaseGeometries. |

### Content

| Name      | Size Plaintext | Version | Description |
| :-------- | -------------: | ------: | :---------- |
| ModelName |         string |         |             |
| IsVisible |           bool |         |             |

The following Content segments are arrays of structs. They start with a count and then followed by the struct contents.

#### Layers (# LayerCount [int])

| Name            | Size Plaintext | Version | Description                      |
| :-------------- | -------------: | ------: | :------------------------------- |
| ID              |          ulong |         |                                  |
| ParentID        |          ulong |         | (or empty when no parent exists) |
| Name            |         string |         |                                  |
| IsVisible       |           bool |         |                                  |
| ColorR          |           byte |         |                                  |
| ColorG          |           byte |         |                                  |
| ColorB          |           byte |         |                                  |
| ColorA          |           byte |         |                                  |
| ColorFromParent |           bool |         |                                  |

#### Vertices (# VertexCount [int])

| Name             | Size Plaintext | Version | Description                                    |
| :--------------- | -------------: | ------: | :--------------------------------------------- |
| ID               |          ulong |         |                                                |
| Name             |         string |         |                                                |
| LayerID          |          ulong |         |                                                |
| IsVisible        |           bool |         |                                                |
| HasParent        |           bool |    >= 5 |                                                |
| ParentModelID    |          ulong |   [5-7] | only when HasParent is not 0                   |
| ParentModelID    |         string |    >= 8 | Guid in N format, only when HasParent is not 0 |
| ParentGeometryID |          ulong |    >= 5 | only when HasParent is not 0                   |
| ParentName       |          ulong |    >= 5 | only when HasParent is not 0                   |
| PositionX        |         double |         |                                                |
| PositionY        |         double |         |                                                |
| PositionZ        |         double |         |                                                |
| ColorR           |           byte |         |                                                |
| ColorG           |           byte |         |                                                |
| ColorB           |           byte |         |                                                |
| ColorA           |           byte |         |                                                |
| ColorFromParent  |           bool |         |                                                |

#### Edges (# EdgeCount [int])

| Name             | Size Plaintext | Version | Description                                    |
| :--------------- | -------------: | ------: | :--------------------------------------------- |
| ID               |          ulong |         |                                                |
| Name             |         string |         |                                                |
| LayerID          |          ulong |         |                                                |
| IsVisible        |           bool |         |                                                |
| HasParent        |           bool |    >= 5 |                                                |
| ParentModelID    |          ulong |   [5-7] | only when HasParent is not 0                   |
| ParentModelID    |         string |    >= 8 | Guid in N format, only when HasParent is not 0 |
| ParentGeometryID |          ulong |    >= 5 | only when HasParent is not 0                   |
| ParentName       |          ulong |    >= 5 | only when HasParent is not 0                   |
| Vertex1          |          ulong |         |                                                |
| Vertex2          |          ulong |         |                                                |
| ColorR           |           byte |         |                                                |
| ColorG           |           byte |         |                                                |
| ColorB           |           byte |         |                                                |
| ColorA           |           byte |         |                                                |
| ColorFromParent  |           bool |         |                                                |

#### EdgeLoops (EdgeLoopCount [int])

| Name                 |       Size Plaintext | Version | Description                                    |
| :------------------- | -------------------: | ------: | :--------------------------------------------- |
| ID                   |                ulong |         |                                                |
| Name                 |               string |         |                                                |
| LayerID              |                ulong |         |                                                |
| IsVisible            |                 bool |         |                                                |
| HasParent            |                 bool |    >= 5 |                                                |
| ParentModelID        |                ulong |   [5-7] | only when HasParent is not 0                   |
| ParentModelID        |               string |    >= 8 | Guid in N format, only when HasParent is not 0 |
| ParentGeometryID     |                ulong |    >= 5 | only when HasParent is not 0                   |
| ParentName           |                ulong |    >= 5 | only when HasParent is not 0                   |
| BaseEdgeID           |                ulong |   >= 16 |                                                |
| BaseEdge Orientation |                 byte |   >= 16 | GeometricOrientation Flag                      |
| EdgeCount            |                int32 |         |                                                |
| EdgeIDs[]            | ulong  (# EdgeCount) |         |                                                |
| ColorR               |                 byte |         |                                                |
| ColorG               |                 byte |         |                                                |
| ColorB               |                 byte |         |                                                |
| ColorA               |                 byte |         |                                                |
| ColorFromParent      |                 bool |         |                                                |

#### Polylines (PolylineCount [int])

| Name             |      Size Plaintext | Version | Description                                    |
| :--------------- | ------------------: | ------: | :--------------------------------------------- |
| ID               |               ulong |         |                                                |
| Name             |              string |         |                                                |
| LayerID          |               ulong |         |                                                |
| IsVisible        |                bool |         |                                                |
| HasParent        |                bool |    >= 5 |                                                |
| ParentModelID    |               ulong |   [5-7] | only when HasParent is not 0                   |
| ParentModelID    |              string |    >= 8 | Guid in N format, only when HasParent is not 0 |
| ParentGeometryID |               ulong |    >= 5 | only when HasParent is not 0                   |
| ParentName       |               ulong |    >= 5 | only when HasParent is not 0                   |
| EdgeCount        |               int32 |         |                                                |
| EdgeIDs[]        | ulong (# EdgeCount) |         |                                                |
| ColorR           |                byte |         |                                                |
| ColorG           |                byte |         |                                                |
| ColorB           |                byte |         |                                                |
| ColorA           |                byte |         |                                                |
| ColorFromParent  |                bool |         |                                                |

#### Faces (FaceCount [int])

| Name                  |      Size Plaintext |    Version | Description                                    |
| :-------------------- | ------------------: | ---------: | :--------------------------------------------- |
| ID                    |               ulong |            |                                                |
| Name                  |              string |            |                                                |
| LayerID               |               ulong |            |                                                |
| IsVisible             |                bool |            |                                                |
| HasParent             |                bool |       >= 5 |                                                |
| ParentModelID         |               ulong |      [5-7] | only when HasParent is not 0                   |
| ParentModelID         |              string |       >= 8 | Guid in N format, only when HasParent is not 0 |
| ParentGeometryIDulong |                     |       >= 5 | only when HasParent is not 0                   |
| ParentName            |               ulong |       >= 5 | only when HasParent is not 0                   |
| BoundaryID            |               ulong |            |                                                |
| BaseEdgeID            |               ulong | only in 15 |                                                |
| HoleCount             |               int32 |            |                                                |
| HoleIDs[]             | ulong (# HoleCount) |            |                                                |
| Orientation           |                byte |            |                                                |
| ColorR                |                byte |            |                                                |
| ColorG                |                byte |            |                                                |
| ColorB                |                byte |            |                                                |
| ColorA                |                byte |            |                                                |
| ColorFromParent       |                bool |            |                                                |

#### Volumes (VolumeCount [int])

| Name             |      Size Plaintext | Version | Description                                          |
| :--------------- | ------------------: | ------: | :--------------------------------------------------- |
| ID               |               ulong |         |                                                      |
| Name             |              string |         |                                                      |
| LayerID          |               ulong |         |                                                      |
| IsVisible        |                bool |         |                                                      |
| HasParent        |                bool |    >= 5 |                                                      |
| ParentModelID    |               ulong |   [5-7] | only when HasParent is not 0                         |
| ParentModelID    |              string |    >= 8 | Guid in N format, only when HasParent is not 0       |
| ParentGeometryID |               ulong |    >= 5 | only when HasParent is not 0                         |
| ParentName       |               nlong |    >= 5 | only when HasParent is not 0                         |
| FaceCount        |               int32 |         |                                                      |
| FaceIDs[]        | ulong (# FaceCount) |         | Version >= 14: Hole faces are also added to the list |
| ColorR           |                byte |         |                                                      |
| ColorG           |                byte |         |                                                      |
| ColorB           |                byte |         |                                                      |
| ColorA           |                byte |         |                                                      |
| ColorFromParent  |                bool |         |                                                      |

#### ProxyGeoemtry (ProxyGeometryCount [int])

| Name                  |        Size Plaintext | Version | Description                                    |
| :-------------------- | --------------------: | ------: | :--------------------------------------------- |
| ID                    |                 ulong |         |                                                |
| Name                  |                string |         |                                                |
| LayerID               |                 ulong |         |                                                |
| IsVisible             |                  bool |         |                                                |
| HasParent             |                  bool |    >= 5 |                                                |
| ParentModelID         |                 ulong |   [5-7] | only when HasParent is not 0                   |
| ParentModelID         |                string |    >= 8 | Guid in N format, only when HasParent is not 0 |
| ParentGeometryIDulong |                       |    >= 5 | only when HasParent is not 0                   |
| ParentName            |                 ulong |    >= 5 | only when HasParent is not 0                   |
| VertexID              |                 ulong |         |                                                |
| SizeX                 |                double |         |                                                |
| SizeY                 |                double |         |                                                |
| SizeZ                 |                double |         |                                                |
| RotationX             |                double |    >= 9 |                                                |
| RotationY             |                double |    >= 9 |                                                |
| RotationZ             |                double |    >= 9 |                                                |
| RotationW             |                double |    >= 9 |                                                |
| MirrorNormalX         |                double |   >= 18 |                                                |
| MirrorNormalY         |                double |   >= 18 |                                                |
| MirrorNormalZ         |                double |   >= 18 |                                                |
| PositionCount         |                 int32 |         |                                                |
| *(# PositionCount) {* |                       |         |                                                |
| PosX                  |                double |         |                                                |
| PosY                  |                double |         |                                                |
| PosZ                  |                double |         |                                                |
| *}*                   |                       |         |                                                |
| NormalCount           |                 int32 |         |                                                |
| *(# NormalCount) {*   |                       |         |                                                |
| NormalX               |                double |         |                                                |
| NormalY               |                double |         |                                                |
| NormalZ               |                double |         |                                                |
| *}*                   |                       |         |                                                |
| IndicesCount          |                 int32 |         |                                                |
| Index[]               | int32 (#IndicesCount) |         |                                                |
| ColorR                |                  byte |         |                                                |
| ColorG                |                  byte |         |                                                |
| ColorB                |                  byte |         |                                                |
| ColorA                |                  byte |         |                                                |
| ColorFromParent       |                  bool |         |                                                |

#### GeoReferences (GeoRefCount [int])

| Name          | Size Plaintext | Version | Description |
| :------------ | -------------: | ------: | :---------- |
| VertexID      |          ulong |         |             |
| ReferencePosX |         double |         |             |
| ReferencePosY |         double |         |             |
| ReferencePosZ |         double |         |             |


#### ValueMappings [Version >= 11]

| Name                       | Size Plaintext | Version | Description |
| :------------------------- | -------------: | ------: | :---------- |
| ValueMappingsCount         |          int32 |    >=11 |             |
| *(# ValueMappingsCount) {* |                |         |             |
| ValueMappingLocalId        |           long |   >= 11 |             |
| *}*                        |                |         |             |
| ActiveValueMappingLocalId  |           long |   >= 11 |             |

#### LinkedModels (# LinkedModelCount)

| Name   | Size Plaintext | Version | Description                         |
| :----- | -------------: | ------: | :---------------------------------- |
| Path   |         string |   <  12 | Path relative to current file       |
| FileId |          int32 |   >= 12 | Resource file Id of the linked file |

#### GeometryGeneratorReference (# GeneratorsCount) [Version >= 17]

| Name    | Size Plaintext | Version | Description       |
| :------ | -------------: | ------: | :---------------- |
| Name    |         string |   >= 17 |                   |
| Id      |         string |   >= 17 | GUID in N format  |
| Version |         string |   >= 17 | Version formatted |

#### GeneratedByReference (# GeneratedByCount) [Verison >= 17]


| Name    | Size Plaintext | Version | Description       |
| :------ | -------------: | ------: | :---------------- |
| Name    |         string |   >= 17 |                   |
| Id      |         string |   >= 17 | GUID in N format  |
| Version |         string |   >= 17 | Version formatted |