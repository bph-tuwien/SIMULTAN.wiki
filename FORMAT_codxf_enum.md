- [Enumerations](#enumerations)
  - [SimCategory](#simcategory)
  - [SimInfoFlow](#siminfoflow)
  - [SimParameterInstancePropagation](#simparameterinstancepropagation)
  - [SimParameterOperations](#simparameteroperations)
  - [MultiValueCalculationBinaryOperation](#multivaluecalculationbinaryoperation)
  - [DeviationModeType](#deviationmodetype)
  - [SimResultAggregationMethod](#simresultaggregationmethod)
  - [SimInstanceType](#siminstancetype)
  - [SimInstanceConnectionState](#siminstanceconnectionstate)
  - [SimInstanceSizeTransferSource](#siminstancesizetransfersource)
  - [SimComponentValidity](#simcomponentvalidity)
  - [SimUserRole](#simuserrole)
  - [SimComponentAccessPrivilege](#simcomponentaccessprivilege)
  - [SimChatItemType](#simchatitemtype)
  - [SimChatItemState](#simchatitemstate)
  - [SimComponentVisibility](#simcomponentvisibility)
  - [SimComponentContentSorting](#simcomponentcontentsorting)
  - [SimFlowNetworkCalcDirection](#simflownetworkcalcdirection)
  - [SimFlowNetworkOperator](#simflownetworkoperator)
  - [SimGeometryParameterSource](#simgeometryparametersource)
  - [SimInstancePlacementState](#siminstanceplacementstate)

# Enumerations

## SimCategory

Flags, serialized as uint32.

- 0: `SimCategory.None`
- 1: `SimCategory.General`
- 2: `SimCategory.Geometry`
- 4: `SimCategory.Costs`
- 8: `SimCategory.Regulations`
- 16: `SimCategory.Heating`
- 32: `SimCategory.Cooling`
- 64: `SimCategory.Humidity`
- 128: `SimCategory.Air`
- 256: `SimCategory.Acoustics`
- 512: `SimCategory.Light_Natural`
- 1024: `SimCategory.Light_Artificial`
- 2048: `SimCategory.Water`
- 4096: `SimCategory.Waste`
- 8192: `SimCategory.Electricity`
- 16384: `SimCategory.FireSafety`
- 32768: `SimCategory.MSR`
- 65536: `SimCategory.Communication` 

_Remarks_: Before version 12, the enumeration was serialized as a string containing the letters from `a`-`q`. Capital letters indicate that the flag is set, lower case letter means that the flag is not set.
The order is the same as in the list above, starting with `a` for `SimCategory.General`. Example: `bcdefghIjklMnopq` means `Acoustics|Waste`.

## SimInfoFlow

- 0: `SimInfoFlow.Input`
- 1: `SimInfoFlow.Output`
- 2: `SimInfoFlow.Mixed`
- 3: `SimInfoFlow.FromReference`
- 4: `SimInfoFlow.Automatic`
- 6: `SimInfoFlow.FromExternal`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before version 12, the enumeration was serialized as a char
  </summary>

- `!`: `SimInfoFlow.Input`
- `?`: `SimInfoFlow.Output`
- `@`: `SimInfoFlow.Mixed`
- `"`: `SimInfoFlow.FromReference`
- `&`: `SimInfoFlow.Automatic`
- `/`: `SimInfoFlow.FromExternal`

</details>

## SimParameterInstancePropagation

- 0: `SimParameterInstancePropagation.PropagateIfInstance`
- 1: `SimParameterInstancePropagation.PropagateNever`
- 2: `SimParameterInstancePropagation.PropagateAlways`

## SimParameterOperations

Flags, serialized as uint32.

- 0: `SimParameterOperations.None`
- 1: `SimParameterOperations.EditValue`
- 2: `SimParameterOperations.EditName`
- 4: `SimParameterOperations.Move`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `None`: `SimParameterOperations.None`
- `EditValue`: `SimParameterOperations.EditValue`
- `EditName`: `SimParameterOperations.EditName`
- `Move`: `SimParameterOperations.Move`
- `All`: Combination of all of the flags above

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  For Version <= 0, Move has to be added to the loaded value
  </summary>

  For Version <= 0, `SimParameterOperations.Move` has to be added to the loaded value

</details>

## MultiValueCalculationBinaryOperation

- 0: `MultiValueCalculationBinaryOperation.INNER_PRODUCT`
- 1: `MultiValueCalculationBinaryOperation.OUTER_PRODUCT`
- 2: `MultiValueCalculationBinaryOperation.OUTER_PRODUCT_FLAT`
- 3: `MultiValueCalculationBinaryOperation.MATRIX_PRODUCT_PERELEMENT`
- 4: `MultiValueCalculationBinaryOperation.COLUMN_SELECTION`
- 5: `MultiValueCalculationBinaryOperation.VECTOR_SUM`
- 6: `MultiValueCalculationBinaryOperation.MATRIX_SUM_REPEAT_COLUMN`
- 7: `MultiValueCalculationBinaryOperation.MATRIX_PRODUCT`
- 8: `MultiValueCalculationBinaryOperation.MATRIX_SCALAR_PRODUCT`
- 9: `MultiValueCalculationBinaryOperation.MATRIX_SCALAR_SUM`
- 10: `MultiValueCalculationBinaryOperation.COLUMN_SELECTION_AS_MATRIX`
- 11: `MultiValueCalculationBinaryOperation.MATRIX_PRODUCT_PERELEMENT_REPEAT`
- 12: `MultiValueCalculationBinaryOperation.MATRIX_SUM_REPEAT_ROWCOLUMN`
- 13: `MultiValueCalculationBinaryOperation.CATEGORY_SUM`
- 14: `MultiValueCalculationBinaryOperation.CATEGORY_AVERAGE`
- 15: `MultiValueCalculationBinaryOperation.CATEGORY_MIN`
- 16: `MultiValueCalculationBinaryOperation.CATEGORY_MAX`
- 17: `MultiValueCalculationBinaryOperation.EXTREME_MIN_OF_MATRIX`
- 18: `MultiValueCalculationBinaryOperation.EXTREME_MAX_OF_MATRIX`
- 19: `MultiValueCalculationBinaryOperation.COLUMN_SELECTION_AS_DIAGONAL`
- 20: `MultiValueCalculationBinaryOperation.MATRIX_SUM`

## DeviationModeType

 - 0: `DeviationModeType.Absolute`
 - 1: `DeviationModeType.Absolute`

## SimResultAggregationMethod

 - 0: `SimResultAggregationMethod.Separate`
 - 1: `SimResultAggregationMethod.Separate`

## SimInstanceType

- 0 (0b): `SimInstanceType.None`
- 1 (1b << 0): `SimInstanceType.Entity3D`
- 2 (1b << 1): `SimInstanceType.AttributesFace`
- 4 (1b << 2): `SimInstanceType.NetworkNode`
- 8 (1b << 3): `SimInstanceType.NetworkEdge`
- 16 (1b << 4): `SimInstanceType.Group`
- 32 (1b << 5): `SimInstanceType.BuiltStructure`
- 64 (1b << 6): `SimInstanceType.InPort`
- 128 (1b << 7): `SimInstanceType.OutPort`
- 256 (1b << 8): `SimInstanceType.AttributesEdge`
- 512 (1b << 9): `SimInstanceType.AttributesPoint`
- 1024 (1b << 10): `SimInstanceType.SimNetworkBlock`
- 1073741824 (1b << 30): `SimInstanceType.GeometricSurface`
- 2147483648 (1b << 31): `SimInstanceType.GeometricVolume`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 27, the following uint32 values where used
  </summary>

  - 0: `SimInstanceType.None`
  - 1: `SimInstanceType.Entity3D`
  - 2: `SimInstanceType.GeometricVolume`
  - 3: `SimInstanceType.GeometricSurface`
  - 4: `SimInstanceType.AttributesFace`
  - 5: `SimInstanceType.NetworkNode`
  - 6: `SimInstanceType.NetworkEdge`
  - 7: `SimInstanceType.Group`
  - 8: `SimInstanceType.BuiltStructure`
  - 9: `SimInstanceType.InPort`
  - 10: `SimInstanceType.OutPort`
  - 11: `SimInstanceType.AttributesEdge`
  - 12: `SimInstanceType.AttributesPoint`
  - 13: `SimInstanceType.SimNetworkBlock`

</details>

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `NONE`: `SimInstanceType.None`
- `DESCRIBES`: `SimInstanceType.Entity3D`
- `DESCRIBES_3D`: `SimInstanceType.GeometricVolume`
- `DESCRIBES_2DorLESS`: `SimInstanceType.GeometricSurface`
- `ALIGNED_WITH`: `SimInstanceType.AttributesFace`
- `CONTAINED_IN`: `SimInstanceType.NetworkNode`
- `CONNECTS`: `SimInstanceType.NetworkEdge`
- `GROUPS`: `SimInstanceType.Group`
- `PARAMETERIZES`: `SimInstanceType.BuiltStructure`
- `ATTRIBUTES_EDGE`: `SimInstanceType.AttributesEdge`
- `ATTRIBUTES_POINT`: `SimInstanceType.AttributesPoint`

</details>

## SimInstanceConnectionState

- 0: `SimInstanceConnectionState.Ok`
- 1: `SimInstanceConnectionState.GeometryDeleted`
- 2: `SimInstanceConnectionState.GeometryNotFound`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  _Remarks_: Before Version 12, the following string values where used.
  </summary>

  _Remarks_: Before Version 12, the following string values where used. There was a bug from Version 9 to 11, where wrong values where serialized, thus several strings are valid for each value.

  - `OK`: `SimInstanceConnectionState.Ok`
  - `Ok`: `SimInstanceConnectionState.Ok`
  - `GEOMETRY_DELETED`: `SimInstanceConnectionState.GeometryDeleted`
  - `GeometryDeleted`: `SimInstanceConnectionState.GeometryDeleted`
  - `GEOMETRY_NOT_FOUND`: `SimInstanceConnectionState.GeometryNotFound`
  - `GeometryNotFound`: `SimInstanceConnectionState.GeometryNotFound`

</details>


## SimInstanceSizeTransferSource

- 0: `SimInstanceSizeTransferSource.User`
- 1: `SimInstanceSizeTransferSource.Parameter`
- 2: `SimInstanceSizeTransferSource.Path`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `USER`: `SimInstanceSizeTransferSource.User`
- `PARAMETER`: `SimInstanceSizeTransferSource.Parameter`
- `PATH`: `SimInstanceSizeTransferSource.Path`

</details>

## SimComponentValidity

- 1: `SimComponentValidity.WriteAfterSupervize`
- 2: `SimComponentValidity.WriteAfterRelease`
- 3: `SimComponentValidity.SupervizeAfterRelease`
- 4: `SimComponentValidity.Valid`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `WRITE_AFTER_SUPERVIZE`: `SimComponentValidity.WriteAfterSupervize`
- `WRITE_AFTER_RELEASE`: `SimComponentValidity.WriteAfterRelease`
- `SUPERVIZE_AFTER_RELEASE`: `SimComponentValidity.SupervizeAfterRelease`
- `VALID`: `SimComponentValidity.Valid`

</details>

## SimUserRole

- 0: `SimUserRole.ADMINISTRATOR`
- 1: `SimUserRole.MODERATOR`
- 2: `SimUserRole.ENERGY_NETWORK_OPERATOR`
- 3: `SimUserRole.ENERGY_SUPPLIER`
- 4: `SimUserRole.BUILDING_DEVELOPER`
- 5: `SimUserRole.BUILDING_OPERATOR`
- 6: `SimUserRole.ARCHITECTURE`
- 7: `SimUserRole.FIRE_SAFETY`
- 8: `SimUserRole.BUILDING_PHYSICS`
- 9: `SimUserRole.MEP_HVAC`
- 10: `SimUserRole.PROCESS_MEASURING_CONTROL`
- 11: `SimUserRole.BUILDING_CONTRACTOR`
- 12: `SimUserRole.GUEST`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `@`: `SimUserRole.ADMINISTRATOR`
- `A`: `SimUserRole.MODERATOR`
- `B`: `SimUserRole.ENERGY_NETWORK_OPERATOR`
- `C`: `SimUserRole.ENERGY_SUPPLIER`
- `D`: `SimUserRole.BUILDING_DEVELOPER`
- `E`: `SimUserRole.BUILDING_OPERATOR`
- `F`: `SimUserRole.ARCHITECTURE`
- `G`: `SimUserRole.FIRE_SAFETY`
- `H`: `SimUserRole.BUILDING_PHYSICS`
- `I`: `SimUserRole.MEP_HVAC`
- `J`: `SimUserRole.PROCESS_MEASURING_CONTROL`
- `K`: `SimUserRole.BUILDING_CONTRACTOR`
- `L`: `SimUserRole.GUEST`

</details>

## SimComponentAccessPrivilege

Flags, serialized as uint32.

- 0: `SimComponentAccessPrivilege.None`
- 1: `SimComponentAccessPrivilege.Read`
- 2: `SimComponentAccessPrivilege.Write`
- 4: `SimComponentAccessPrivilege.Supervize`
- 8: `SimComponentAccessPrivilege.Release`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before version 12, the enumeration was serialized as a string
  </summary>

  Before version 12, the enumeration was serialized as a string containing the letters from `w`-`z`. Capital letters indicate that the flag is set, lower case letter means that the flag is not set.
  The order is the same as in the list above, starting with `w` for `Read`. Example: `wXyZ` means `Write|Release`.

</details>

## SimChatItemType

- 0: `SimChatItemType.QUESTION`
- 1: `SimChatItemType.ANSWER`
- 2: `SimChatItemType.ANSWER_ACCEPT`
- 3: `SimChatItemType.ANSWER_REJECT`
- 4: `SimChatItemType.VOTING_SESSION`
- 5: `SimChatItemType.VOTE_ACCEPT`
- 6: `SimChatItemType.VOTE_REJECT`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `QUESTION`: `SimChatItemType.QUESTION`
- `ANSWER`: `SimChatItemType.ANSWER`
- `ANSWER_ACCEPT`: `SimChatItemType.ANSWER_ACCEPT`
- `ANSWER_REJECT`: `SimChatItemType.ANSWER_REJECT`
- `VOTING_SESSION`: `SimChatItemType.VOTING_SESSION`
- `VOTE_ACCEPT`: `SimChatItemType.VOTE_ACCEPT`
- `VOTE_REJECT`: `SimChatItemType.VOTE_REJECT`

</details>

## SimChatItemState

- 0: `SimChatItemState.OPEN`
- 1: `SimChatItemState.CLOSED`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `OPEN`: `SimChatItemState.OPEN`
- `CLOSED`: `SimChatItemState.CLOSED`

</details>

## SimComponentVisibility

- 0: `SimComponentVisibility.AlwaysVisible`
- 1: `SimComponentVisibility.VisibleInProject`
- 2: `SimComponentVisibility.Hidden`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `AlwaysVisible`: `SimComponentVisibility.AlwaysVisible`
- `VISIBLE_ALWAYS`: `SimComponentVisibility.AlwaysVisible`
- `VisibleInProject`: `SimComponentVisibility.VisibleInProject`
- `VISIBLE_IN_PROJECT`: `SimComponentVisibility.VisibleInProject`
- `Hidden`: `SimComponentVisibility.Hidden`
- `HIDDEN`: `SimComponentVisibility.Hidden`

</details>

## SimComponentContentSorting

- 0: `SimComponentContentSorting.ByName`
- 1: `SimComponentContentSorting.BySlot`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `ByName`: `SimComponentContentSorting.ByName`
- `BY_NAME`: `SimComponentContentSorting.ByName`
- `BySlot`: `SimComponentContentSorting.BySlot`
- `BY_SLOT`: `SimComponentContentSorting.BySlot`

</details>

## SimFlowNetworkCalcDirection

- 0: `SimFlowNetworkCalcDirection.Forward`
- 1: `SimFlowNetworkCalcDirection.Backward`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following values where used
  </summary>

- 1: `SimFlowNetworkCalcDirection.Forward`
- 0: `SimFlowNetworkCalcDirection.Backward`

</details>

## SimFlowNetworkOperator

- 0: `SimFlowNetworkOperator.Addition`
- 1: `SimFlowNetworkOperator.Subtraction`
- 2: `SimFlowNetworkOperator.Multiplication`
- 3: `SimFlowNetworkOperator.Division`
- 4: `SimFlowNetworkOperator.Minimum`
- 5: `SimFlowNetworkOperator.Maximum`
- 6: `SimFlowNetworkOperator.Assignment`

<details>
  <summary>
  <img align=top src="./icons/version_hint.png" />
  Before Version 12, the following string values where used
  </summary>

- `+`: `SimFlowNetworkOperator.Addition`
- `-`: `SimFlowNetworkOperator.Subtraction`
- `*`: `SimFlowNetworkOperator.Multiplication`
- `/`: `SimFlowNetworkOperator.Division`
- `Min`: `SimFlowNetworkOperator.Minimum`
- `Max`: `SimFlowNetworkOperator.Maximum`
- `:=`: `SimFlowNetworkOperator.Assignment`

</details>

## SimGeometryParameterSource

- 0: `SimGeometryParameterSource.Invalid`
- 1: `SimGeometryParameterSource.FaceArea`
## SimInstancePlacementState

- 0: `SimInstancePlacementState.Valid`
- 1: `SimInstancePlacementState.InstanceTargetMissing`